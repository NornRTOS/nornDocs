# Porting nornOS to a new architecture

The kernel never touches hardware. Everything it needs comes from `port/<arch>/port.h`,
which every kernel file includes through `rtos.h`. A port is three or four files plus a
make fragment; the AVR port (`port/avr/`) is the smallest complete example, the host port
(`port/host/`) shows the minimum that makes the kernel run at all, and the Xtensa port
(`port/xtensa/`) shows a CPU with register windows, a lazy FPU and a ROM loader.

## 0. The contract

What a port must have to count as one, and how it proves it, is nornCore's
`port/CONTRACT.md`; this guide is how the pieces are built. In short:

- **Base**, required: the port interface below (sections 1 to 4), the board HAL (console,
  the application timer, the cycle counter where there is one, the flash blocks
  nornStore uses), the make fragment and a section in `tools/test_all.sh`. It is proven
  by tc01 to tc05, tc08, tc10 to tc14 and tc13+rr (dynamic tasks and round robin slots,
  which are kernel code but lean on the port's switch and stacks).
- **Capabilities**, each optional and claimed whole: FPU (tc06), tickless sleep (tc16),
  a hardware stack guard (tc18), SMP (tc17, tc17+rr, tc20, tc21; section 4b), AMP (tc07,
  tc23), deep and light sleep (tc19, tc24), updates over the air (the OTA tests), code in
  external flash (tc09), an emulator in test_all.sh.
- **Rules for every level**: a claim is a test test_all.sh runs and passes; what is off
  costs nothing and the other boards' images stay byte-identical; an option the port
  cannot provide is a compile error, never a silent no-op; the kernel is not changed for
  one port; the figures are measured.

The ESP32 is the reference port; the contract's last table shows where each port stands.

## 1. What `port.h` must define

| Name | Meaning |
|---|---|
| `RTOS_PORT_MIN_STACK` | Smallest task stack the port accepts: interrupt frame plus one switch frame plus some calls. Measure it with applications/tc11 (stack left by a task that only blocks, by one woken from an interrupt, by one interrupted while running) and leave room for a frame or two of the task's own. |
| `RTOS_PORT_STACK_ALIGN` | Alignment of stack frames in the ABI (1 on AVR, 16 on Xtensa). |
| `RTOS_PORT_DEFAULT_STACK`, `RTOS_PORT_LARGE_STACK` | Recommended starting sizes for an ordinary and for a complex task (README "Stacks"), neither an upper bound; exported as RTOS_STACK_DEFAULT / RTOS_STACK_LARGE. |
| `RTOS_PORT_STACK_WARN` | Margin in bytes below which the idle stack monitor warns: about what the next interrupt or nested call needs. |
| `RTOS_PORT_WEAK` | Attribute for overridable functions, normally `__attribute__((weak))`. |
| `RTOS_PORT_NOINIT` | Attribute placing data where a reset does not clear it (the panic record). |
| `RTOS_PORT_STR(s)` | String literal in program memory (`PSTR` on AVR, identity elsewhere). |
| `RTOS_PORT_RUNTIME_HZ` | Frequency of the run time counter. |
| `rtos_port_ctx_t` | Saved context of a task, the first field of the TCB; a stack pointer on every port. |
| `rtos_port_cs_t` | What `rtos_port_enterCritical` returns and `rtos_port_exitCritical` takes back. |
| `rtos_port_runtime_t` | Width of run time counts, 32 or 64 bits. |
| `RTOS_ISR(name)` | Defines the body of an interrupt handler the kernel may switch tasks after. Keep the two level macro so that `name` can itself be a macro. |
| `RTOS_PORT_HIGHEST_BIT(m)` | Optional: index of the highest set bit when the CPU has an instruction for it. |

Functions, inline or not:

| Function | Contract |
|---|---|
| `rtos_port_enterCritical` / `rtos_port_exitCritical` | Mask every interrupt that may call the kernel; nestable; the saved state is restored exactly. |
| `rtos_port_enableInterrupts` | Unmask unconditionally; called when a task starts and when the idle task begins. |
| `rtos_port_idleSleep` | Wait for the next interrupt; may be a no-op. |
| `rtos_port_halt` | Stop forever with interrupts off; `noreturn`. |
| `rtos_port_reset` | Reset the system; `noreturn`. |
| `rtos_port_getResetCause` | One of `RTOS_RESET_*` for the last reset. |
| `rtos_port_switchContext` | Called with interrupts masked, in task or interrupt context: save what the ABI says a callee preserves plus the stack pointer into `rtos_pCurrent->ctx`, set `rtos_pCurrent = rtos_pNext`, load its stack pointer and return into it. |
| `RTOS_PORT_SWITCH_HOOK(pNext)` | Optional, for a port with a hardware stack guard (`RTOS_CFG_STACK_GUARD`): expanded by the kernel right before every `rtos_port_switchContext`, with the TCB of the task about to run; the port arms its guard on `pNext->pStackArea` (needs `RTOS_CFG_STACK_CHECK`). The Xtensa port writes data breakpoint 0 (32 bytes, store) and reports the hit from the debug vector as `RTOS_PANIC_STACK_OVERFLOW` with the PC in arg2; a NULL area (the idle task) disarms. Measured 8 cycles per switch on the ESP32. |
| `RTOS_PORT_INLINE_SCHEDULE` | Optional, define as 1 to inline the scheduler into the blocking path (one call level and frame less per blocking call; worth it on Xtensa, not on the AVR). The interrupt epilogue may likewise call `rtos_kernel_isrTailInline` instead of `rtos_isrTail` to switch from its own frame. |
| `rtos_port_initStack(area, size, entry)` | Prepare a stack so that the first switch into it starts `entry` (always `rtos_taskTrampoline`) with interrupts masked; the trampoline enables them. Return the initial `ctx`. A port whose frames are expensive may instead run the three start steps itself (`rtos_kernel_taskStarting`, `rtos_kernel_taskStartArg`, `rtos_kernel_taskExit` in rtos_kernel.h) from a frameless stub. |
| `rtos_port_startTimer` | Start the tick at `RTOS_CFG_TICK_HZ`; the interrupt calls `rtos_tickFromIsr` and then the ISR tail. |
| `rtos_port_getRunTimeCounter` | Free running time at `RTOS_PORT_RUNTIME_HZ`; interrupts are masked by the caller. |
| `rtos_getTimeUs` | Microseconds since start (public API, but port implemented). |
| `rtos_port_wdtStart(ms)` / `rtos_port_wdtKick` | Hardware watchdog in reset mode, when `RTOS_CFG_WATCHDOG` is used. |

## 2. The interrupt model

Every interrupt that may wake a task runs with the kernel's interrupts masked, calls its
`RTOS_ISR` body, then `rtos_isrTail()`. The tail switches context if the body made a
higher priority task ready. The switch happens on the interrupted task's stack, so the
interrupt frame must be fully restorable after other tasks have run; nothing may live on
an interrupt stack across the tail. On the AVR the wrapper in `port.h` does this in inline
assembler around the body; on Xtensa one assembler entry (`port_context.S`) serves every
level 1 interrupt and a C dispatcher finds the handler.

A port that routes interrupts through a table exposes `rtos_port_attachInterrupt` or
similar; the kernel does not care how a body gets called.

**What the mask covers.** A critical section masks the interrupts that may call the
kernel, and nothing says it must mask more. On a CPU with priority levels the port picks
the level: everything at or below it may use the FromIsr functions and `RTOS_ISR`, and
pays the kernel's interrupt latency (the longest critical section, the context switch,
measured by tc10 and tc12); everything above it is never masked by the kernel, so its
latency is the hardware's alone, and in return it may not call the kernel at all, not
even a FromIsr function, nor touch a variable a task guards with a critical section. Such
a handler signals the kernel side through a peripheral or by raising a lower level
interrupt of its own. The AVR has one level, so the whole latency figure applies to every
source; the Xtensa port masks PS.INTLEVEL 1 to 3 (`PORT_INTLEVEL_CRITICAL`, every kernel
and module source is level 1) and leaves 4, 5 and the NMI to assembler handlers that
never enter the kernel.

**Cortex-M.** The same model maps onto BASEPRI, and port/arm (the RP2350 of the Raspberry
Pi Pico 2 W, Cortex-M33; QEMU's MPS2 AN505 as its bench) is built that way:
`rtos_port_enterCritical` writes BASEPRI to the port's kernel level
(`PORT_BASEPRI_CRITICAL`, shifted to the implemented priority bits: the RP2350 has four,
so level 8 is 0x80) and returns the old value, `exitCritical` restores it; interrupts of
higher urgency (a lower number) run unmasked and follow the rule above. Every kernel level
interrupt enters through one dispatcher (`port_irqEntry`, a table filled by
`rtos_port_attachInterrupt`) that calls the handler and then the tail; SysTick, a per
core exception outside the NVIC table, gets the same treatment through its own entry
(`port_sysTick`), including the lock and the switch epilogue of an SMP build (tc22). On one core the
tail's "switch" pends PendSV at the lowest priority; it runs when every other handler has
finished and makes the switch from its own frame, so no handler ever runs on another
task's stack and nesting among kernel level handlers is free. The solicited switch (a
blocking call) is SVC. In an SMP build there is no PendSV: the tail marks the task
switched out as not running and another core may pick it the moment the lock is let go,
so the switch is made in the same exception that asked for it, with the lock still held
(section 4b). The tick is an alarm of TIMER0, a microsecond timer that keeps running while
the core waits, not SysTick; tickless idle moves the alarm to the next deadline (section
4), and the application timer is another alarm of the same block. The stack guard is an
MPU region: `RTOS_PORT_SWITCH_HOOK` reprograms one region to no access over the lowest 32
bytes of the next task's stack, and the MemManage handler reports
`RTOS_PANIC_STACK_OVERFLOW` with the faulting PC; without an MPU the canary is what there
is, as on the AVR. Tasks are still not isolated from each other or from the kernel
(design.md, "What is deliberately absent"); the region is a guard, not protection. Three
things the bring-up taught, of the longer list in nornInternal: `wfi` is not woken by an
interrupt that BASEPRI masks, so a sleep that must wake on any interrupt is held closed by
PRIMASK with BASEPRI at 0; an inline assembler sequence that writes its output before it
reads its input needs an early clobber (`=&r`), or the compiler may give both the same
register and the mask written is the old value; and the crystal may be stopped when the
ROM restarts the chip into a new image, so the clock chain waits for the PLL to lock
before it leaves the ring oscillator.

The same port runs the STM32F401 of WeAct's Black Pill (Cortex-M4F, one core,
soc_stm32f4.c; QEMU's Netduino Plus 2 as its bench), and the M4 differs from the M33 in
little: the tick is a compare on TIM5, a 32 bit timer counting microseconds, again not
SysTick; the stack guard is an Armv7-M MPU region, base and a power of two size instead of
base and limit, read-only to privileged code so that the kernel can still read the
canary; the r0p1 core gets a `dsb` before every exception return (ARM's erratum 838869).
Its bring-up added three lessons: a board whose resistor holds D+ up across a reset
leaves the host talking to a device that is no longer there, so the port drives the pin
low itself before a reset and at every boot; a flat binary of an image that goes around a
reserved flash area writes zeros over the area; and an emulator's peripheral model is
worth checking before it is trusted (QEMU 8.2's STM32 timer arms its interrupt at the
current time plus an absolute one, so the bench runs every timed event off SysTick).

## 3. The context switch

A solicited switch (the task blocks) only needs the registers the ABI says a callee must
preserve, because the kernel called `rtos_port_switchContext` like any other function.
Preemption needs the rest too, and those were already saved by the interrupt entry. On a
CPU with register windows every live window must be spilled to the stack before the stack
pointer changes; see the comment block in `port/xtensa/port_context.S`.

Interrupts are masked throughout. The new task continues after its own call to
`rtos_port_switchContext`, with the interrupt mask it had there, which its critical section
then restores.

## 4. Time

The tick is a periodic interrupt; `rtos_tickFromIsr` does the kernel's bookkeeping. The
run time counter must be monotonic and consistent with the tick (take both from the same
hardware timer, or extend the tick with a cycle counter, as the Xtensa port does) because
`rtos_getCpuLoad` and `rtos_getTaskRunTime` take differences of it.

A port that offers tickless idle (`RTOS_CFG_TICKLESS`, `rtos_port_idleSleepTicks(n)`)
moves the tick compare out by `n` ticks and sleeps. The missed ticks must be counted
(`rtos_tickFromIsr` once each) at the entry of the interrupt that ends the sleep, before
that interrupt's handler runs: the handler may wake a task and the kernel switches to it
at the interrupt's tail, so a catch-up placed after the sleep instruction in the idle task
runs too late and the woken task computes its timeouts from a stale tick (they end at the
catch-up, up to the whole sleep too early; nornCore's tc16 shows it). The Xtensa port
keeps a flag set across `waiti` and counts in `rtos_port_exception`; the compare must be
written in the catch-up so that a pending tick is not counted twice. Bound the sleep so
that the catch-up's signed difference of counter values cannot overflow (the Xtensa port:
2^30 cycles), and never past half the watchdog timeout.

With several cores (RTOS_CFG_SMP) one core, core 0, counts the ticks, and its tickless
sleep must not hold the kernel lock: held, the other cores would spin on it until the
sleeper woke. So the sleeping core lets the lock go for the sleep instruction and takes
it again on waking, before the catch-up. The other cores then run while the count stands
still, and a task computing a timeout there would use a stale count. The kernel's rule
(rtos_kernel.h): the tick core sleeps past the next tick only while every other core is
idle (`rtos_kernel_tickSleepAllowed`, read under the lock, after the deadline has been
read again under it), and the interrupt entry of every other core calls
`rtos_kernel_coreWaking`, which marks the core awake and, if the tick core is in a long
sleep, interrupts it (`rtos_port_ipi(0)`) and waits with the lock released until the
ticks are counted. The port provides `rtos_port_spinHook()` for that wait: whatever a
core spinning masked without the lock has to answer (the Cortex-M port answers a stall
request there, see 4b). nornCore's tc21 checks it from both cores.

## 4b. Several cores (RTOS_CFG_SMP)

A port that offers SMP sets `RTOS_PORT_CORES` and `RTOS_PORT_SMP 1`, and provides:
`rtos_port_coreId()` (a register read: it is in every access to the current task),
`rtos_port_lockAcquire()` / `rtos_port_lockRelease()` (the one kernel lock, a spinlock;
keep its uncontended path short, it is paid by every critical section of the kernel: the
ESP32 inlines a test-and-set and leaves the line only to spin),
`rtos_port_startCore(core, entry)` (the core runs `entry`, the kernel's idle loop for it,
with its own stack, vectors and the IPI interrupt attached), `rtos_port_ipi(core)` (the
kernel's `rtos_port_ipiHandler` runs on that core in interrupt context), a run time
counter that is one clock for every core, `rtos_port_irqMask()` /
`rtos_port_irqRestore()` (the mask alone, for a read of this core's own state), and
`rtos_port_stallOtherCore()` / `rtos_port_resumeOtherCore()` (halt the other core for an
operation it must not run beside, such as a flash write with the cache off; called inside
a critical section, so that the halted core cannot hold the kernel lock: but it may be
waiting for it, masked, and a port that stops the core through an interrupt must answer
the request from that wait as well, as the Cortex-M port's `rtos_port_lockSpin` does;
the ESP32 stops the core in hardware). The ESP32 port
shows two things a second core may need that the first did not: its cache state after
reset (an invalid access flag to clear, an MMU table to zero) and the memory its ROM
start-up uses when the core is released (`RTOS_PORT_ROM_APP_CPU_END`), which nothing
may own across `rtos_start`.

The rule the kernel is built on: on every core, "interrupts masked" and "the lock held"
are the same state. A critical section entered with interrupts enabled takes the lock,
one entered masked is nested and takes nothing; the interrupt entry takes the lock after
the hardware has masked, and releases it when the interrupted context returns, however
late (the tail may have switched tasks in between: the lock is then released by the task
switched to, at its own critical section's end, and taken again by whoever switches back).
`rtos_port_enableInterrupts()` releases, and the boot code of every core takes the lock
before the kernel runs so that the first enable is balanced. The context switch does not
release: the task switched to continues inside its own critical section.

The current task is a per core entry read in two steps, the core and then the entry;
`rtos_kernel_current()` masks interrupts around them, since a migration between the steps
would read another task's entry. Nothing else in the kernel changes for a port: the
scheduler, the IPI handler and the per core idle tasks are the kernel's. The ESP32 port
(port/xtensa, RTOS_CFG_SMP) was the first; the Cortex-M port (port/arm, the RP2350: an SIO
spinlock as the lock, a doorbell as the IPI, no PendSV in SMP builds) the second. Their
measurements and open points are in nornInternal (nornCore/measurements/step15-smp.md,
nornCore/pico2w_plan.md).

## 5. The make fragment

`port/<arch>/arch.mk` maps each board of the architecture to MCU, clock and flashing
tool, sets `CC`, `CFLAGS`, `ASFLAGS`, `LDFLAGS`, `LDLIBS`, and provides the targets
`image`, `sim`, `upload` and `monitor`. One line in the top Makefile maps the board name
to the architecture. `hal/<arch>/` holds `hal_arch.h` (flash strings, delays),
`gpio_arch.h`, `uart.c` and `board.h` with the pin map and the application timer the
test applications use.

## 6. Bringing it up

1. `applications/hello` without the scheduler: startup, UART and GPIO.
2. tc01: tick, one interrupt source, semaphore from the interrupt, mutex, events.
3. tc02 and tc03: queues, mailbox, notifications, software timers.
4. tc04: the timing figures, into the README.
5. tc05: panic, reset, persistent record, watchdog.
6. tc08, tc11, tc13, tc13+rr, tc14, then tc10 and tc12 where the board has the cycle
   counter: with these the port has Base (`port/CONTRACT.md`).
7. The capabilities the chip has hardware for, one at a time, each with its test and its
   check that the other boards' images did not change: tc06 for the FPU, tc16 for
   tickless sleep, tc18 for a stack guard, then several cores, power and updates.

The host unit tests (`make host-test`) do not involve the port and should already pass;
they are the reference for what the kernel expects.
