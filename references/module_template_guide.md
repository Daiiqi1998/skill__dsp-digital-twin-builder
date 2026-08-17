# MATLAB Function Module Code Patterns

This reference shows code patterns for translating DSP C code into MATLAB Function
block code. All examples are generic — replace function names, variable names, and
constants with those from the actual source code being translated.

## 1. Persistent State Initialization

DSP global variables, static variables, and constants become `persistent`.
Initialize in an `isempty` block that mirrors the source's initialization sequence.

```matlab
persistent rs_time flg1 flg2 Fault1 Fault2
persistent pid_reg curr_adj svpwm
persistent threshold_table  % constants from #define

if isempty(rs_time)
    % --- Source: global variable initialization (e.g., main.c line ~248) ---
    rs_time = 0;
    flg1    = 0;
    flg2    = 0;
    Fault1  = int16(0x1000);   % use source's initial value
    Fault2  = int16(0x1000);

    % --- Source: struct initialization (e.g., *_DEFAULTS macros) ---
    pid_reg = struct('Ref',0.0, 'Fdb',0.0, 'Err',0.0, ...
        'Kp',0.1, 'Up',0.0, 'Ui',0.0, ...
        'OutPreSat',0.0, 'OutMax',3.0, 'OutMin',-5.0, ...
        'Out',0.0, 'Ki',0.0002, 'ErrMax',20.0, 'ErrMin',-20.0);

    % --- Source: main() function overrides DEFAULTS (e.g., main.c line ~318) ---
    pid_reg.Kp     = 1.0;
    pid_reg.Ki     = 0.0004;
    pid_reg.OutMax = 10.0;     % from source's limit variable
    pid_reg.OutMin = -10.0;

    % --- Source: #define constants (hardcoded, not model input) ---
    threshold_table = struct( ...
        'vac_Min1',-480.0, 'vac_Min2',60.0, ...
        'vac_Max1',260.0,  'vac_Max2',280.0, ...
        ...);
end
```

Key points:
- Follow the source's initialization order: DEFAULTS first, then main() overrides.
- Use `int16` for registers that use bitwise operations.
- Hardcode `#define` constants as struct fields, not model inputs.

## 2. Nested Functions for Global-Modifying C Functions

C functions declared `void` that modify global variables become nested functions.
Nested functions share the parent's `persistent` variables — no arguments needed.

```matlab
function [outputs] = controller_isr(inputs)
    %#codegen
    persistent Fault1 flg1 flg2  % shared with nested functions

    % ... main body calls nested functions ...
    Protect(1);
    ControlAlgorithm();
    if (flg2 ~= 0) && (Fault1 ~= 0)
        fault_action();
    end

    %% --- Nested: Protect (void in C, modifies Fault1) ---
    function Protect(s)
        switch s
            case 1
                % instantaneous protection — trace source's set/clear paths
                if some_input > threshold_table.max_value
                    Fault1 = bitor(Fault1, int16(0x0400));
                end
                % hysteresis clear — reproduce source's exact thresholds
                if (some_input < threshold_table.clear_value) && ...
                   (bitand(Fault1, int16(0x0400)) ~= 0)
                    Fault1 = bitand(Fault1, int16(0xFBFF));
                end
            case 4
                % averaged protection — different thresholds, different inputs
        end
        % Source may call fault_action at end of Protect
        if (flg2 ~= 0) && (Fault1 ~= 0)
            fault_action();
        end
    end

    %% --- Nested: fault_action ---
    function fault_action()
        flg1 = 0;
        flg2 = 0;
        Fault2 = Fault1;
    end
end  % main function end (required when nested functions exist)
```

## 3. Subfunctions for Pure Math Functions

C functions that take struct pointers and modify struct fields become subfunctions.
Subfunctions are defined after the main function's `end` and take/return structs.

```matlab
function [outputs] = controller_isr(inputs)
    %#codegen
    % ... main body ...
    clarke_struct = clarke_calc(clarke_struct);   % call subfunction
    pid_reg = pid_reg_calc(pid_reg);
end  % main function end

%% --- Subfunction: clarke_calc (source: ctrl_lib.c) ---
function v = clarke_calc(v)
    v.Valpha = v.AS;
    v.Vbeta  = (v.BS - v.CS) * 0.57735027;
end

%% --- Subfunction: pid_reg_calc (source: ctrl_lib.c) ---
function v = pid_reg_calc(v)
    v.Err = v.Ref - v.Fdb;
    if v.Err > v.ErrMax, v.Err = v.ErrMax; end
    if v.Err < v.ErrMin, v.Err = v.ErrMin; end
    v.Up = v.Kp * v.Err;
    v.Ui = v.Ui + v.Ki * v.Up;
    v.OutPreSat = v.Up + v.Ui;
    if v.OutPreSat > v.OutMax
        v.Out = v.OutMax;
        v.Ui  = v.OutMax - v.Up;   % anti-windup back-calculation
    elseif v.OutPreSat < v.OutMin
        v.Out = v.OutMin;
        v.Ui  = v.OutMin - v.Up;
    else
        v.Out = v.OutPreSat;
    end
end
```

## 4. Communication Frame Modeling

When the source has a frame-received flag and a delay counter before processing,
model the delay with an internal counter. The `has_new` output must be true for
exactly one ISR cycle, matching the source's "process once, then clear flag" behavior.

```matlab
function cmd = panel_processing(raw)
    %#codegen
    persistent ack_val1 ack_val2 ack_val3
    persistent frame_pending delay_counter
    persistent pending_data

    if isempty(ack_val1)
        % Initialize acknowledged values to match DSP power-on defaults
        ack_val1 = 0; ack_val2 = 600; ack_val3 = 50;
        frame_pending = false;
        delay_counter = 0;
        pending_data = 0;
    end

    has_new = 0; data_type = 0; data_value = 0;

    if ~frame_pending
        % Detect input changes (priority order from source)
        val1 = double(raw(1) > 0.5);
        val2 = round(raw(2));
        val3 = round(raw(3));

        if val1 ~= ack_val1
            frame_pending = true; delay_counter = 0;
            data_type = 1; pending_data = val1;
        elseif val2 ~= ack_val2
            frame_pending = true; delay_counter = 0;
            data_type = 2; pending_data = val2;
        elseif val3 ~= ack_val3
            frame_pending = true; delay_counter = 0;
            data_type = 3; pending_data = val3;
        end
    else
        delay_counter = delay_counter + 1;
        if delay_counter > DELAY_THRESHOLD  % from source's delay constant
            has_new = 1;
            data_type = pending_type;
            data_value = pending_data;
            % Update acknowledged values (mirrors source's global variable write)
            switch pending_type
                case 1, ack_val1 = pending_data;
                case 2, ack_val2 = pending_data;
                case 3, ack_val3 = pending_data;
            end
            frame_pending = false;
            delay_counter = 0;
        end
    end

    cmd = [has_new, data_type, data_value];
end
```

**Critical**: Do NOT replace this flag+counter mechanism with "compare current input
to previous input" edge detection unless the source code does exactly that. The
source uses an explicit flag (`Rx_Flag`) that is set on frame reception and cleared
after processing — reproduce the same mechanism.

## 5. ISR + Main Loop Structure

Model both ISR content and main-loop content in a single MATLAB Function block,
in the order they execute (ISR first, then main loop between ISRs):

```matlab
function [outputs] = controller_isr(inputs)
    %#codegen
    % ... initialization ...

    % ===== ISR content (source: main.c ISR function) =====
    % ADC input mapping
    Protect(1);               % instantaneous protection
    ControlAlgorithm();        % Clarke/Park/PI/decoupling
    % Startup state machine
    % SVPWM duty cycle computation
    % Display parameter accumulation
    % Grid analysis
    Protect(grid_status);      % grid-related protection

    % ===== Main loop content (source: main.c while(1)) =====
    % Averaged protection (if status flag set by ISR)
    if bitand(status_reg, int16(0x01)) ~= 0
        Paramcalc2();
        Protect(4);
        status_reg = bitand(status_reg, int16(0xFFFE));
    end
    % Fault status update
    % Trip Zone flag checks
    % Communication processing

    % ===== Output assembly =====
    % ...
end
```

## 6. int16 Bit Operations for Registers

```matlab
% Setting a bit:
Fault1 = bitor(Fault1, int16(0x0400));    % set bit 10

% Clearing a bit (MSB=0, value fits in positive int16):
Fault1 = bitand(Fault1, int16(0xFBFF));   % clear bit 10

% Clearing a bit (MSB=1, value would overflow positive int16):
% 0xEFFF as int16 would saturate to 32767 — WRONG
% Use signed decimal equivalent instead:
Fault1 = bitand(Fault1, int16(-4097));    % 0xEFFF: clear bit 12
Fault1 = bitand(Fault1, int16(-2));       % 0xFFFE: clear bit 0
Fault1 = bitand(Fault1, int16(-8193));    % 0xDFFF: clear bit 13

% Checking a bit:
if bitand(Fault1, int16(0x0004)) ~= 0     % check bit 2
```

**Conversion table for common MSB=1 hex values:**

| Hex | Signed decimal | Purpose |
|---|---|---|
| 0x8000 | -32768 | bit 15 |
| 0xBFFF | -16385 | clear bit 14 |
| 0xDFFF | -8193 | clear bit 13 |
| 0xEFFF | -4097 | clear bit 12 |
| 0xF7FF | -2049 | clear bit 11 |
| 0xFBFF | -1025 | clear bit 10 |
| 0xFFFE | -2 | clear bit 0 |
| 0xFFFB | -5 | clear bit 2 |
| 0xFFDF | -33 | clear bit 5 |

## 7. double at I/O Boundary

MATLAB Function block inputs and outputs are always `double`. Convert internal
int16 variables to double at the output:

```matlab
% Internal: Fault1 is int16, used with bitor/bitand
% Output: convert to double
diag = [double(Work_State), double(Fault1), ...];
```

Do NOT use double for the internal logic of fault registers — the bitwise
operations and bit-level traceability to the C source are lost.
