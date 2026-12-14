# nornDocs

The public documentation of nornRTOS: what a user of the system needs, independent of
which module the text happens to describe. The sources live in the nornRTOS tree
(https://github.com/NornRTOS/nornRTOS, with nornCore, nornNET, nornWIFI, nornHTTP,
nornSHELL and nornStore as submodules); each repository keeps its own README for layout,
build and status. The material of the development itself (plans, step by step progress,
audits, measurements, what is left per module) is in the internal repository
nornInternal, next to this one. What is for using the system is here.

## Where to start

1. **Build and run an example.** The nornRTOS README: `make APP=hello BOARD=esp32`,
   the application directory (app.mk, rtos_config.h), the boards (boards/esp32,
   boards/esp32s3, boards/pico2w, boards/avr).
2. **Configure the kernel.** The nornCore README has the three measured configurations
   to start from (UNO, Mega 2560, ESP32), the primitives and the timing tables;
   config/rtos_config.template.h in nornCore lists every option.
3. **Understand the model.** [design.md](design.md): scheduling, the priority ceiling
   protocol, time, memory, failure, the task life cycle, and what is absent on purpose.
4. **Read the user guide.** `make guide` builds guide/nornRTOS-UserGuide.pdf (needs
   TeX Live with pgfplots, listings and latexmk). It is the one document that covers the
   whole system: concepts, configuration, how to use each primitive, the API, nornNET
   and nornWIFI, the measurements as graphs, and the test suite.
5. **The API.** `make api` generates the reference from kernel/rtos.h, the HAL
   headers, nornHTTP's norn_http.h, nornSHELL's nosh.h and nornStore's store.h into api/html (doxygen 1.9 or later; the nornRTOS checkout is expected next
   to this one, or NORNRTOS=path).
6. **Networking, WiFi and HTTP.** Chapter 8 of the user guide; the nornNET README
   ("Using it in a nornOS application"), the nornWIFI README ("Using it") and the
   nornHTTP README for the details that are still only there.
7. **Looking into a running system, and keeping a configuration.** Chapter 6 of the
   user guide: "A console into the system: nosh" (the shell module, its commands, how
   an application enables it) and "Configuration that survives a reset: nornStore" (the
   store, its format, the `config` command); the nornSHELL and nornStore READMEs for the
   modules themselves.
8. **A new CPU or board.** [porting.md](porting.md): the port interface, the interrupt
   model, the context switch, the make fragment, bringing it up; what a port must have to
   count as one, and what it may add, is the contract in nornCore's port/CONTRACT.md
   (porting.md section 0 has the summary).
9. **Is X there?** [scope.md](scope.md): TLS, BLE, IPv6, a file system, OTA, secure boot,
   low power, the radio binaries: what is here, what is left out on purpose and what is
   coming with its prerequisite.

## Documents

| File | What |
|---|---|
| guide/ | The user guide (LaTeX): concepts, configuration, the primitives, the API reference, networking, measurements with graphs, the tests; `make guide` builds the PDF, `make data` refreshes the graph data from nornInternal's measurements |
| scope.md | What nornRTOS has, leaves out on purpose, and plans: TCP/IP, TLS, BLE, storage, OTA and secure boot, low power, the radio binaries |
| design.md | How the kernel works and why: the contract an application can rely on |
| porting.md | Porting nornCore to a new architecture |
| Doxyfile, Makefile | The API reference, generated from the sources |
| LICENSE.md | Creative Commons Attribution 4.0 International (CC BY 4.0) |

## Licence

The documentation: Creative Commons Attribution 4.0 International (CC BY 4.0),
LICENSE.md, Tenforward AB. The sources it describes: Apache License 2.0, LICENSE.md in
each source repository.
