# EPWM Configuration Extraction Template

This template guides the extraction of PWM module configuration from DSP source code,
producing a documentation file that describes only the DSP-side behavior.

**Important**: Do not include any information about external circuits (CPLD, driver ICs,
switch topology) in the output document. Only document what the DSP configures and outputs.

## Extraction Steps

### 1. Duty Cycle Loading Macro

Find the macro or function that loads SVPWM duty cycle values into PWM compare registers
(usually in a header file, e.g., `*_defines.h`). Record the mapping:

```
duty_field_1 → EPwmX.CMPA
duty_field_2 → EPwmY.CMPA
...
```

Also record the period register value (e.g., `TBPRD = 2500`).

### 2. Time-Base Configuration

For each PWM module used in the loading macro, extract from the initialization function
(e.g., `InitEPwm()`):

| Parameter | Source field | Example |
|---|---|---|
| PWM clock frequency | Clock divider register | 200 MHz or 100 MHz |
| High-speed divider | `TBCTL.bit.HSPCLKDIV` | TB_DIV2 (divide by 2) |
| Clock divider | `TBCTL.bit.CLKDIV` | TB_DIV1 (no division) |
| Period register | `TBPRD` | 2500 |
| Count mode | `TBCTL.bit.CTRMODE` | 0x2 (up-down) |

Calculate:
- TBCLK = PWM_clock / (HSPCLKDIV × CLKDIV)
- Carrier period = 2 × TBPRD / TBCLK (for up-down mode)
- Carrier frequency = 1 / carrier period

### 3. Phase Synchronization

For each PWM module:

| Parameter | Source field | Meaning |
|---|---|---|
| Sync output select | `TBCTL.bit.SYNCOSEL` | When to output sync signal |
| Phase sync enable | `TBCTL.bit.PHSEN` | Master (disable) or slave (enable) |
| Phase value | `TBPHS.bit.TBPHS` | Phase offset |

Determine:
- Which module is the sync master
- Which modules are slaves
- Phase offset between modules

If all TBPHS = 0, all carriers are in phase (zero phase shift).

### 4. Action Qualifier

For each PWM module:

```
AQCTLA.bit.CAU = ?   (action when counter up-counts through CMPA)
AQCTLA.bit.CAD = ?   (action when counter down-counts through CMPA)
AQCSFRC.bit.CSFA = ? (software force on output A)
```

Common values:
- AQ_CLEAR (0x1): set output low
- AQ_SET (0x2): set output high

For modules with software force, the output is fixed and does not participate in
PWM modulation. Note these separately.

### 5. Dead-Band

For each PWM module with dead-band enabled:

```
DBCTL.bit.IN_MODE = ?    (input source)
DBCTL.bit.POLSEL = ?     (polarity selection)
DBCTL.bit.OUT_MODE = ?   (output enable)
DBRED.all = ?            (rising edge delay, in TBCLK counts)
DBFED.all = ?            (falling edge delay, in TBCLK counts)
```

Calculate dead-band time: DBRED / TBCLK.

### 6. Trip Zone

For each PWM module:

```
TZSEL.bit.OSHT1 = ?    (One-Shot Trip source 1 enable)
TZCTL.bit.TZA = ?      (Trip action on output A: force low, high, or hi-z)
TZCTL.bit.TZB = ?      (Trip action on output B)
```

Record which modules share the same trip source (same hardware comparator).

### 7. Interrupt and ADC Trigger

```
ETSEL.bit.INTEN = ?     (Interrupt enable)
ETSEL.bit.INTSEL = ?    (Interrupt event: period, zero, compare)
ETPS.bit.INTPRD = ?     (Interrupt rate: every event, every 2nd, etc.)
```

This determines the ISR frequency.

## Output Document Template

```markdown
# PWM Signal Generation (DSP-side only)

## Duty Cycle Sources
[Loading macro mapping table]

## Time-Base Configuration
[Parameters and calculated carrier frequency]

## Phase Synchronization
[Master/slave configuration, phase offsets, or "all in phase"]

## Action Qualifier
[Compare action settings and their meaning]

## Dead-Band
[Delay values, polarity]

## Trip Zone
[Trip sources, force actions]

## PWM Enable/Disable
[GPIO control of driver chip enable, if applicable]

## Simulink Implementation Guide
- Carrier: [frequency] Hz triangle wave, range [0, 1]
- Phase: [all in phase / specific offsets]
- Output A = (carrier < duty_cycle)  [or per AQ settings]
- Output B = ~Output A (with dead-band delay)
- Trip Zone: force all outputs low when fault active
- PWM Enable: gate all outputs with enable signal

## External Circuit Verification Required
The following DSP outputs connect to external circuits that the agent cannot verify:
- PWM outputs → [driver IC / CPLD / FPGA] → switch gates
- Trip Zone inputs ← hardware comparators with unknown thresholds
- GPIO enable signals → driver IC enable pins

The user must consult hardware schematics and external circuit documentation
to complete the signal chain from DSP output to physical switch behavior.
```

## Important: Do Not Include

- Switch tube numbering (S1, S2, etc.) — depends on external circuit
- CPLD or FPGA logic between PWM output and gate drivers
- Driver IC part numbers or internal configurations
- Actual switch gate signal timing (may differ from PWM output)
- Topology-specific conduction paths (diode freewheeling, clamp paths)
- Any assumption about how duty cycles map to physical switch states
