---
name: dsp-digital-twin-builder
description: "This skill should be used when building a Simulink digital twin simulation model from an existing embedded DSP C codebase (e.g., TI C2000 series) and associated hardware documentation. It covers source code analysis, module decomposition, MATLAB Function block code generation, communication timing modeling, EPWM signal generation, and the critical boundary between what an agent can automate versus what requires human judgment. Trigger phrases include 搭建仿真模型, 数字孪生, DSP 代码转 simulink, 等效模型, digital twin from DSP code."
agent_created: true
---

# DSP Digital Twin Builder

## Overview

This skill guides the process of creating Simulink MATLAB Function module code files
that faithfully reproduce the behavior of an existing embedded DSP control program.
The agent's output is limited to `.m` code files for individual MATLAB Function blocks.
The user assembles, connects, and tests the Simulink model themselves.

The core principle: **the simulation code is a faithful reproduction of the DSP source
code, not an idealized version.** Do not simplify, optimize, or "improve" the control
logic — every deviation from the source creates a maintenance burden when syncing
algorithm changes back to the DSP.

## What the Agent Can and Cannot Do

### Agent CAN:
- Read and analyze DSP C source code completely
- Identify all functions, structs, globals, constants, and their relationships
- Write `.m` code files for individual MATLAB Function blocks
- Extract EPWM configuration from source code
- Write documentation mapping source code to model modules

### Agent CANNOT (must hand off to human):
- **Build or generate Simulink models (.slx)**: The agent must not write build scripts
  that programmatically create models, add blocks, draw connections, or configure
  solvers. MATLAB/Simulink's nested logic is too complex for reliable AI automation.
  The agent can only write the code that goes *inside* MATLAB Function blocks.
- **Build plant/power electronics models**: AI agents lack reliable power electronics
  domain knowledge (topology selection, filter design, switching dynamics, thermal
  modeling). The user must build the main circuit model themselves.
- **Convert file encodings**: See Phase 0 below.
- **Verify external circuit topology**: See Phase 4 below.

## Workflow

### Phase 0: Pre-Processing

Before reading any source files, check for encoding issues:

1. If the DSP codebase contains Chinese comments, the files may be encoded in
   ANSI/GBK (common for Chinese engineering projects) rather than UTF-8. Mixed
   encoding can cause garbled text when read by tools.

2. **Do not attempt automatic encoding conversion.** Some agent tools that "fix"
   encoding can silently corrupt or destroy file contents. Instead:
   - Detect the encoding (e.g., check BOM, or try reading and look for garbled characters)
   - If conversion is needed, **warn the user to back up the original files first**
   - Recommend the user manually convert encoding (e.g., using a text editor's
     "Save As" function with UTF-8 encoding) before the agent proceeds
   - Do not proceed with analysis until the user confirms encoding is handled

### Phase 1: Source Code Analysis

3. Read the DSP source code completely before writing any model code.
   Identify:
   - ISR entry points and their trigger sources (timer, external interrupt, etc.)
   - Main loop content (runs between ISRs)
   - All global variables and their initial values
   - All struct typedefs and their initialization macros
   - All function signatures and their call sites
   - All hardware register interactions (PWM, ADC, GPIO, Trip Zone, communication)

4. Read hardware documentation (PDF schematics, manuals) to extract:
   - Power topology, filter parameters, sensor scaling
   - Protection thresholds (hardware comparators, software limits)
   - Communication interface parameters

5. Determine the control loop timing:
   - ISR frequency (from timer configuration registers)
   - Main loop timing (asynchronous, runs between ISRs)
   - Communication update rate (from delay counters or timers in source)
   - Any secondary periodic tasks (e.g., N-sample averaging for display/protection)

6. **Label the functional source** of each piece of code. Every code section in the
   generated MATLAB file must have a comment indicating:
   - Which source file it comes from (e.g., `main.c`, `user_ctrl.c`)
   - Which function it corresponds to (e.g., `EPwm1ISR()`, `Protect()`)
   - Whether it is ISR content or main-loop content
   - The line number range in the source (if available)

7. **Prompt the user about the ISR period.** The agent should calculate and report
   the ISR frequency from the timer configuration, and ask the user to confirm
   this is the correct sample time for the MATLAB Function block.

8. Create a source-to-module mapping table before coding. Example:

   | Source function | Simulink module | Source file | ISR/Main |
   |---|---|---|---|
   | Communication parsing | `panel_processing.m` | `main.c` | Main loop |
   | ISR entry | `controller_isr.m` | `main.c` | ISR |
   | ADC reading | (input mapping) | `main.c` | ISR |
   | Protection | (nested in ISR) | `main.c` | ISR + Main loop |
   | Control algorithm | (nested in ISR) | `main.c` / `ctrl.c` | ISR |

### Phase 2: Module Decomposition

9. Split the model into MATLAB Function blocks that mirror the source code's
   functional boundaries. Do not merge unrelated functions into a single block.

10. For each module, define:
    - Input/output port widths and physical meanings
    - Sample time (ISR rate, main loop rate, or communication rate)
    - Which source functions it corresponds to

11. Keep hardware-dependent and algorithm-dependent code in separate modules.

### Phase 3: Code Generation Rules

12. **Variable naming and definition order**: Use the same names as the DSP source
    code. Do not invent abbreviations. The **order of variable definitions and
    function appearances** in the generated code should match the source code as
    closely as possible — not just the execution order, but the textual layout.
    This makes it easier for the user to diff the model against the source.

13. **persistent for state**: All C global variables, static variables, and
    hardware registers become `persistent` variables in the MATLAB Function block.
    Constants from `#define` macros also become `persistent` (initialized once in
    the `isempty` block). Do not expose constants as model inputs unless the source
    code allows runtime modification.

14. **struct and nested functions**: MATLAB Function blocks support `struct` with
    dot notation and nested subfunctions. Use them to mirror the source code's
    data structures and function decomposition:
    - C structs → MATLAB `struct()`
    - C functions that modify globals → MATLAB nested functions (share parent's
      `persistent` variables)
    - C functions that take struct pointers and return → MATLAB subfunctions
      (take struct, return struct)

    See `references/module_template_guide.md` for concrete code patterns.

15. **Data types — double boundary**: MATLAB Function block inputs and outputs
    are always `double` (Simulink limitation). Inside the module, however, match
    the source code's integer types where they carry semantic meaning:
    - If the source uses a 16-bit register with bitwise operations, define it
      as `int16` internally and use `bitor`/`bitand`.
    - Convert to `double` only when outputting to ports (e.g., `double(Fault1)`).

16. **int16 overflow workaround**: MATLAB `int16` saturates at 32767 on overflow;
    it does **not** wrap to negative values like C's `uint16`/`int16` overflow.
    For hex constants where the MSB is 1 (values above 0x7FFF), use the **signed
    decimal equivalent** and annotate with the hex value in a comment:

    ```matlab
    Fault1 = bitand(Fault1, int16(-4097));  % 0xEFFF: clear bit 12
    Fault1 = bitand(Fault1, int16(-2));     % 0xFFFE: clear bit 0
    Fault1 = bitand(Fault1, int16(-8193));  % 0xDFFF: clear bit 13
    ```

    Do NOT write `int16(0xEFFF)` — this saturates to 32767, not -4097.

17. **Execution order**: Follow the source code's ISR execution order exactly.
    Do not reorder function calls for "readability" or "efficiency".

18. **Do not invent logic**: If the source code does not have a feature, do not
    add it. If the source code has a feature, reproduce it exactly — including
    thresholds and the direction (set/clear).

19. **Single-response (pulse) behavior**: DSP code often has flags that are set
    once and cleared after processing (e.g., communication frame-received flag,
    protection status flag). In MATLAB, a naive translation might set the flag
    every cycle. The agent must:
    - Identify all flags and one-time operations in the source
    - Reproduce the exact set/clear mechanism from the source
    - If the source uses an explicit flag (e.g., `Rx_Flag = 1` then `Rx_Flag = 0`),
      reproduce the same flag logic — do NOT replace it with a "compare this
      cycle's input to last cycle's input" approach unless the source does this
    - List all operations that execute once in the DSP but might execute every
      cycle in MATLAB (e.g., initialization that happens in `main()` before the
      `while(1)` loop, but in MATLAB might run in the `isempty` block which is
      correct, or might accidentally run every cycle)

20. **Communication timing**: If the source code has a communication delay
    mechanism (e.g., a counter that must exceed a threshold before processing a
    frame), model it with an internal counter inside the module. Do not simply
    change the module's sample time — this changes the effective pulse width of
    output signals and may cause the downstream module to misread data edges.

### Phase 4: External Interfaces

21. DSP code interacts with external hardware through:
    - GPIO outputs (relay control, enable signals, fault reset)
    - GPIO inputs (external status, jumper settings)
    - ADC inputs (sensors with external signal conditioning)
    - PWM outputs (through driver ICs, possibly CPLD/FPGA)
    - Communication interfaces (SCI, SPI, CAN)

22. **For each external interface**, the agent must:
    - Identify it in the source code
    - Model it as a module input or output (not hardcoded)
    - Add a comment: "This signal corresponds to [GPIO/ADC/PWM]. The external
      circuit may include [driver/conditioning/CPLD]. Verify with hardware
      documentation."
    - If the external circuit is unknown or undocumented, **explicitly warn the
      user** and do not guess the behavior

23. **Do not guess external circuit topology.** If the path from DSP output to
    actual hardware is not fully documented (e.g., a CPLD with undocumented logic
    between EPWM output and switch gates), document only what the DSP outputs.
    Let the user handle the external circuit modeling.

### Phase 5: EPWM Configuration

24. Extract the EPWM configuration from the source code:
    - Time-base: clock frequency, period register, count mode
    - Sync: master/slave configuration, phase offset
    - Action Qualifier: compare action settings
    - Dead-band: rising/falling delay, polarity
    - Trip Zone: sources, force actions

25. The model should output duty cycles (0~1), not switch signals. The conversion
    from duty cycle to switch signal is a separate concern that depends on the
    external circuit.

26. See `references/epwm_documentation_template.md` for extraction steps.

### Phase 6: Documentation

27. For each MATLAB Function module, create a documentation section/file that includes:
    - Source code correspondence (file name, function name, line numbers)
    - Input/output port definitions
    - Sample time and which ISR/main-loop it corresponds to
    - Any deviations from the source code and the reason
    - List of external interfaces that need user verification

28. Create a list of "operations that execute once in DSP but might execute every
    cycle in MATLAB" for the user to review.

## What Requires Human Input

The following tasks involve judgment, proprietary information, or physical
verification that the agent cannot perform autonomously:

1. **File encoding conversion**: The agent must not auto-convert. Warn user to
   back up and manually convert.

2. **External circuit topology**: CPLD, FPGA, driver ICs between DSP and switches.
   The agent documents DSP-side behavior only.

3. **Hardware protection thresholds**: Comparators with resistor-divider thresholds
   not visible in DSP code. Model as external inputs.

4. **Sensor calibration**: ADC scaling and zero-calibration values may depend on
   physical measurements.

5. **Plant model**: Power electronics, filters, sources. The agent must not
   attempt to build plant models. AI agents lack reliable power electronics
   domain knowledge. This is entirely human work.

6. **Model assembly**: Connecting modules in Simulink GUI, setting sample times,
   configuring solvers. The agent writes `.m` code files only.

7. **Control loop tuning**: If source PI parameters cause instability in simulation,
   the agent must not "fix" them. Report instability, let user decide.

8. **Documentation contradictions**: If hardware docs contradict source code,
   report the contradiction and ask the user. Do not silently pick one.

## Common Pitfalls

1. **Inventing protection logic**: Do not add fault-clearing or auto-recovery that
   the source doesn't have. Trace each bit's set/clear path through the source.

2. **Merging functions called at different rates**: The source may call the same
   function with different arguments at different rates (e.g., instantaneous
   protection in ISR vs. averaged protection in main loop). Do not merge them.

3. **Treating communication as continuous signals**: Communication frames are
   discrete events. Use flags and counters, not level signals.

4. **Averaging modulation when switching detail matters**: If the user needs
   diode conduction, precharge dynamics, or nonlinear switching effects, output
   actual duty cycles — do not use average-value approximation.

5. **Guessing switch numbering or external topology**: Do not assign switch
   numbers based on EPWM channel order. External circuits may reorder or
   transform signals.

6. **Using double for internal bit registers**: Use `int16` with `bitor`/`bitand`
    internally. Convert to `double` only at output ports.

7. **int16 overflow**: `int16(0xEFFF)` saturates to 32767. Use signed decimal
   equivalents (e.g., `int16(-4097)`) with hex annotations in comments.

8. **Inlining all functions**: Use nested functions and subfunctions to preserve
   the source code's function decomposition.

9. **Renaming variables**: Use the exact source names. Abbreviations break
   traceability when syncing algorithm changes back to C.

10. **Writing build scripts**: Do not write `.m` scripts that programmatically
    create Simulink models (e.g., `new_system`, `add_block`, `add_line`). Only
    write the code that goes inside MATLAB Function blocks.

11. **Building plant models**: Do not attempt to write MATLAB code for power
    electronics circuits (LCL filters, converters, sources). This requires domain
    expertise the agent does not reliably possess.

## References

- `references/module_template_guide.md` — MATLAB Function code patterns
- `references/epwm_documentation_template.md` — EPWM configuration extraction
