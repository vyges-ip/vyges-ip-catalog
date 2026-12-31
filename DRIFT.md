# Metadata schema drift report

- **Generated:** 2026-12-31T04:59:49+00:00
- **Schema:** bundled Vyges metadata schema (vendored at `schema/vyges-metadata.schema.json`)
- **Total IP metadata files:** 162
- **Failing schema validation:** 18/162
- **Passing:** 144/162

> Report-only. This check never fails the build; it is a periodic drift signal.

## Error counts by category

| Category | Count |
| --- | ---: |
| enum_violation | 29 |
| type_violation | 7 |
| unknown_top_level_property | 5 |
| missing_required | 4 |
| pattern_violation | 1 |

## Failing IPs

| IP metadata file | Error count |
| --- | ---: |
| `opentitan-prim-xilinx.json` | 7 |
| `vexriscv.json` | 7 |
| `usb-cdc.json` | 4 |
| `wrapped-wb-hyperram.json` | 4 |
| `cf-sram-1024x32.json` | 3 |
| `cf-sram-4096x32.json` | 3 |
| `riscduino-pwm.json` | 3 |
| `coralnpu-core.json` | 2 |
| `pwm-controller.json` | 2 |
| `vyges-pinmux-lite.json` | 2 |
| `vyges-rv-dbg-tlul.json` | 2 |
| `caliptra-csrng.json` | 1 |
| `cf-ip-util.json` | 1 |
| `cva6.json` | 1 |
| `opentitan-otp-macro.json` | 1 |
| `opentitan-spi-device.json` | 1 |
| `pulp-riscv-dbg.json` | 1 |
| `tech_cells_generic.json` | 1 |

<details><summary>Per-IP error detail</summary>

### `opentitan-prim-xilinx.json` (7)

- [interfaces/0/type] 'inout' is not one of ['bus', 'clock', 'reset', 'interrupt', 'custom', 'control', 'signal', 'data', 'io', 'status', 'analog', 'gpio', 'digital', 'serial', 'audio', 'debug', 'packet', 'jtag', 'tieoff', 'entropy', 'keyvault', 'power', 'alert', 'sideload', 'register', 'trace', 'ground', 'chiplet', 'lifecycle', 'rng', 'pcr_vault', 'memory']
- [interfaces/1/type] 'output' is not one of ['bus', 'clock', 'reset', 'interrupt', 'custom', 'control', 'signal', 'data', 'io', 'status', 'analog', 'gpio', 'digital', 'serial', 'audio', 'debug', 'packet', 'jtag', 'tieoff', 'entropy', 'keyvault', 'power', 'alert', 'sideload', 'register', 'trace', 'ground', 'chiplet', 'lifecycle', 'rng', 'pcr_vault', 'memory']
- [interfaces/2/type] 'output' is not one of ['bus', 'clock', 'reset', 'interrupt', 'custom', 'control', 'signal', 'data', 'io', 'status', 'analog', 'gpio', 'digital', 'serial', 'audio', 'debug', 'packet', 'jtag', 'tieoff', 'entropy', 'keyvault', 'power', 'alert', 'sideload', 'register', 'trace', 'ground', 'chiplet', 'lifecycle', 'rng', 'pcr_vault', 'memory']
- [interfaces/3/type] 'input' is not one of ['bus', 'clock', 'reset', 'interrupt', 'custom', 'control', 'signal', 'data', 'io', 'status', 'analog', 'gpio', 'digital', 'serial', 'audio', 'debug', 'packet', 'jtag', 'tieoff', 'entropy', 'keyvault', 'power', 'alert', 'sideload', 'register', 'trace', 'ground', 'chiplet', 'lifecycle', 'rng', 'pcr_vault', 'memory']
- [interfaces/4/type] 'input' is not one of ['bus', 'clock', 'reset', 'interrupt', 'custom', 'control', 'signal', 'data', 'io', 'status', 'analog', 'gpio', 'digital', 'serial', 'audio', 'debug', 'packet', 'jtag', 'tieoff', 'entropy', 'keyvault', 'power', 'alert', 'sideload', 'register', 'trace', 'ground', 'chiplet', 'lifecycle', 'rng', 'pcr_vault', 'memory']
- [interfaces/5/type] 'input' is not one of ['bus', 'clock', 'reset', 'interrupt', 'custom', 'control', 'signal', 'data', 'io', 'status', 'analog', 'gpio', 'digital', 'serial', 'audio', 'debug', 'packet', 'jtag', 'tieoff', 'entropy', 'keyvault', 'power', 'alert', 'sideload', 'register', 'trace', 'ground', 'chiplet', 'lifecycle', 'rng', 'pcr_vault', 'memory']
- [interfaces/6/type] 'input' is not one of ['bus', 'clock', 'reset', 'interrupt', 'custom', 'control', 'signal', 'data', 'io', 'status', 'analog', 'gpio', 'digital', 'serial', 'audio', 'debug', 'packet', 'jtag', 'tieoff', 'entropy', 'keyvault', 'power', 'alert', 'sideload', 'register', 'trace', 'ground', 'chiplet', 'lifecycle', 'rng', 'pcr_vault', 'memory']

### `vexriscv.json` (7)

- [parameters/0/type] 'plugin' is not one of ['int', 'bool', 'string', 'real', 'bit', 'enum', 'float', 'int unsigned', 'logic']
- [parameters/1/type] 'plugin' is not one of ['int', 'bool', 'string', 'real', 'bit', 'enum', 'float', 'int unsigned', 'logic']
- [parameters/2/type] 'plugin' is not one of ['int', 'bool', 'string', 'real', 'bit', 'enum', 'float', 'int unsigned', 'logic']
- [parameters/3/type] 'plugin' is not one of ['int', 'bool', 'string', 'real', 'bit', 'enum', 'float', 'int unsigned', 'logic']
- [parameters/4/type] 'plugin' is not one of ['int', 'bool', 'string', 'real', 'bit', 'enum', 'float', 'int unsigned', 'logic']
- [parameters/5/type] 'plugin' is not one of ['int', 'bool', 'string', 'real', 'bit', 'enum', 'float', 'int unsigned', 'logic']
- [test] 'status' is a required property

### `usb-cdc.json` (4)

- [<root>] 'notes', 'platforms' do not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'
- [categories/0] 'communication' is not of type 'object'
- [categories/1] 'usb' is not of type 'object'
- [interfaces/2/type] 'interface' is not one of ['bus', 'clock', 'reset', 'interrupt', 'custom', 'control', 'signal', 'data', 'io', 'status', 'analog', 'gpio', 'digital', 'serial', 'audio', 'debug', 'packet', 'jtag', 'tieoff', 'entropy', 'keyvault', 'power', 'alert', 'sideload', 'register', 'trace', 'ground', 'chiplet', 'lifecycle', 'rng', 'pcr_vault', 'memory']

### `wrapped-wb-hyperram.json` (4)

- [<root>] 'notes', 'platforms' do not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'
- [categories/0] 'memory-controller' is not of type 'object'
- [categories/1] 'external-interface' is not of type 'object'
- [interfaces/3/type] 'interface' is not one of ['bus', 'clock', 'reset', 'interrupt', 'custom', 'control', 'signal', 'data', 'io', 'status', 'analog', 'gpio', 'digital', 'serial', 'audio', 'debug', 'packet', 'jtag', 'tieoff', 'entropy', 'keyvault', 'power', 'alert', 'sideload', 'register', 'trace', 'ground', 'chiplet', 'lifecycle', 'rng', 'pcr_vault', 'memory']

### `cf-sram-1024x32.json` (3)

- [<root>] 'hardened_files', 'soc_integration' do not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'
- [categories/0/main_category] 'Memory' is not one of ['Analog & Mixed-Signal', 'Arithmetic Units', 'Base Libraries', 'Chiplet Integration', 'Control Logic', 'Converters', 'Interface Controllers', 'Memory Subsystems', 'Miscellaneous', 'Processing Cores', 'Security IP', 'Signal Processing', 'Timing & Clocking', 'Verification & Testing']
- [source/type] 'bundle' is not one of ['git', 'archive']

### `cf-sram-4096x32.json` (3)

- [<root>] 'hardened_files', 'soc_integration' do not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'
- [categories/0/main_category] 'Memory' is not one of ['Analog & Mixed-Signal', 'Arithmetic Units', 'Base Libraries', 'Chiplet Integration', 'Control Logic', 'Converters', 'Interface Controllers', 'Memory Subsystems', 'Miscellaneous', 'Processing Cores', 'Security IP', 'Signal Processing', 'Timing & Clocking', 'Verification & Testing']
- [source/type] 'bundle' is not one of ['git', 'archive']

### `riscduino-pwm.json` (3)

- [parameters/0] 'name' is a required property
- [parameters/0] 'type' is a required property
- [test] 'status' is a required property

### `coralnpu-core.json` (2)

- [performance/area] '1.5mm^2' is not of type 'object'
- [performance/power] '1.2W' is not of type 'object'

### `pwm-controller.json` (2)

- [interfaces/10/type] 'output' is not one of ['bus', 'clock', 'reset', 'interrupt', 'custom', 'control', 'signal', 'data', 'io', 'status', 'analog', 'gpio', 'digital', 'serial', 'audio', 'debug', 'packet', 'jtag', 'tieoff', 'entropy', 'keyvault', 'power', 'alert', 'sideload', 'register', 'trace', 'ground', 'chiplet', 'lifecycle', 'rng', 'pcr_vault', 'memory']
- [interfaces/11/type] 'output' is not one of ['bus', 'clock', 'reset', 'interrupt', 'custom', 'control', 'signal', 'data', 'io', 'status', 'analog', 'gpio', 'digital', 'serial', 'audio', 'debug', 'packet', 'jtag', 'tieoff', 'entropy', 'keyvault', 'power', 'alert', 'sideload', 'register', 'trace', 'ground', 'chiplet', 'lifecycle', 'rng', 'pcr_vault', 'memory']

### `vyges-pinmux-lite.json` (2)

- [interfaces/2/signals/0/type] 'tl_h2d_t' is not one of ['data', 'control', 'clock', 'reset', 'interrupt', 'status', 'address', 'bus']
- [interfaces/2/signals/1/type] 'tl_d2h_t' is not one of ['data', 'control', 'clock', 'reset', 'interrupt', 'status', 'address', 'bus']

### `vyges-rv-dbg-tlul.json` (2)

- [<root>] 'debug_spec', 'firmware_integration', 'memory_regions', 'schema_integration', 'soc_integration' do not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'
- [parameters/3/type] 'logic [31:0]' is not one of ['int', 'bool', 'string', 'real', 'bit', 'enum', 'float', 'int unsigned', 'logic']

### `caliptra-csrng.json` (1)

- [interfaces/2/type] 'application' is not one of ['bus', 'clock', 'reset', 'interrupt', 'custom', 'control', 'signal', 'data', 'io', 'status', 'analog', 'gpio', 'digital', 'serial', 'audio', 'debug', 'packet', 'jtag', 'tieoff', 'entropy', 'keyvault', 'power', 'alert', 'sideload', 'register', 'trace', 'ground', 'chiplet', 'lifecycle', 'rng', 'pcr_vault', 'memory']

### `cf-ip-util.json` (1)

- [<root>] 'modules' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'

### `cva6.json` (1)

- [performance/area] '0.5mm^2' is not of type 'object'

### `opentitan-otp-macro.json` (1)

- [parameters/2/type] 'top_racl_pkg::racl_policy_sel_t' is not one of ['int', 'bool', 'string', 'real', 'bit', 'enum', 'float', 'int unsigned', 'logic']

### `opentitan-spi-device.json` (1)

- [parameters/2/type] 'array' is not one of ['int', 'bool', 'string', 'real', 'bit', 'enum', 'float', 'int unsigned', 'logic']

### `pulp-riscv-dbg.json` (1)

- [parameters/3/type] 'logic [NrHarts-1:0]' is not one of ['int', 'bool', 'string', 'real', 'bit', 'enum', 'float', 'int unsigned', 'logic']

### `tech_cells_generic.json` (1)

- [categories/0/main_category] 'Building Blocks' is not one of ['Analog & Mixed-Signal', 'Arithmetic Units', 'Base Libraries', 'Chiplet Integration', 'Control Logic', 'Converters', 'Interface Controllers', 'Memory Subsystems', 'Miscellaneous', 'Processing Cores', 'Security IP', 'Signal Processing', 'Timing & Clocking', 'Verification & Testing']

</details>

