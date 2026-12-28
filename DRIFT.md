# Metadata schema drift report

- **Generated:** 2026-12-28T22:51:51+00:00
- **Schema:** bundled Vyges metadata schema (vendored at `schema/vyges-metadata.schema.json`)
- **Total IP metadata files:** 162
- **Failing schema validation:** 58/162
- **Passing:** 104/162

> Report-only. This check never fails the build; it is a periodic drift signal.

## Error counts by category

| Category | Count |
| --- | ---: |
| additional_property | 753 |
| enum_violation | 112 |
| pattern_violation | 31 |
| unknown_top_level_property | 18 |
| type_violation | 7 |
| missing_required | 4 |

## Failing IPs

| IP metadata file | Error count |
| --- | ---: |
| `opentitan-keymgr-dpe.json` | 91 |
| `opentitan-spi-device.json` | 83 |
| `opentitan-dma.json` | 68 |
| `opentitan-kmac.json` | 65 |
| `opentitan-usbdev.json` | 65 |
| `opentitan-hmac.json` | 64 |
| `opentitan-entropy-src.json` | 57 |
| `opentitan-csrng.json` | 48 |
| `opentitan-sysrst-ctrl.json` | 46 |
| `opentitan-aes.json` | 38 |
| `opentitan-i2c.json` | 36 |
| `opentitan-adc-ctrl.json` | 34 |
| `opentitan-edn.json` | 22 |
| `opentitan-rom-ctrl.json` | 20 |
| `opentitan-otbn.json` | 19 |
| `opentitan-aon-timer.json` | 18 |
| `opentitan-spi-host.json` | 17 |
| `opentitan-sram-ctrl.json` | 17 |
| `opentitan-uart.json` | 17 |
| `opentitan-pattgen.json` | 14 |
| `opentitan-rv-timer.json` | 12 |
| `vyges-pinmux-lite.json` | 9 |
| `opentitan-prim-xilinx.json` | 8 |
| `vexriscv.json` | 7 |
| `usb-cdc.json` | 4 |
| `wrapped-wb-hyperram.json` | 4 |
| `cf-sram-1024x32.json` | 3 |
| `cf-sram-4096x32.json` | 3 |
| `riscduino-pwm.json` | 3 |
| `coralnpu-core.json` | 2 |
| `opentitan-otp-macro.json` | 2 |
| `pwm-controller.json` | 2 |
| `vyges-rv-dbg-tlul.json` | 2 |
| `caliptra-csrng.json` | 1 |
| `cf-ip-util.json` | 1 |
| `cva6.json` | 1 |
| `egorxe-gf180mcu-re-efuse.json` | 1 |
| `fast-fourier-transform-ip.json` | 1 |
| `mferuscomelo-tt-trng.json` | 1 |
| `opentitan-ascon.json` | 1 |
| `opentitan-flash-ctrl.json` | 1 |
| `opentitan-lc-ctrl.json` | 1 |
| `opentitan-lowrisc-ibex.json` | 1 |
| `opentitan-mbx.json` | 1 |
| `opentitan-otp-ctrl.json` | 1 |
| `opentitan-prim-asap7.json` | 1 |
| `opentitan-prim-generic.json` | 1 |
| `opentitan-prim-xilinx-ultrascale.json` | 1 |
| `opentitan-prim.json` | 1 |
| `opentitan-pulp-riscv-dbg.json` | 1 |
| `opentitan-rv-core-ibex.json` | 1 |
| `opentitan-rv-dm.json` | 1 |
| `opentitan-soc-dbg-ctrl.json` | 1 |
| `opentitan-tlul.json` | 1 |
| `pulp-riscv-dbg.json` | 1 |
| `tech_cells_generic.json` | 1 |
| `vyges-rv-plic-lite.json` | 1 |
| `vyges-spi-host-lite.json` | 1 |

<details><summary>Per-IP error detail</summary>

### `opentitan-keymgr-dpe.json` (91)

- [<root>] 'filesets' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'
- [registers/0] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/1] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/10] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/10/access] 'RW0C' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/11] Additional properties are not allowed ('fields', 'regwen', 'reset', 'shadowed', 'width' were unexpected)
- [registers/12] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/12/access] 'RW0C' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/13] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/14] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/14/access] 'RW0C' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/15] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/16] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/17] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/18] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/19] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/2] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/20] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/21] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/22] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/23] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/24] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/25] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/26] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/27] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/28] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/29] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/3] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/3/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/30] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/31] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/32] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/32/access] 'RW0C' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/33] Additional properties are not allowed ('fields', 'regwen', 'reset', 'shadowed', 'width' were unexpected)
- [registers/34] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/35] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/36] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/37] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/38] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/39] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/4] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/40] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/41] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/42] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/43] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/44] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/45] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/46] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/47] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/48] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/49] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/5] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/50] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/51] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/52] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/53] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/54] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/55] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/56] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/57] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/58] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/59] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/6] Additional properties are not allowed ('fields', 'regwen', 'reset', 'shadowed', 'width' were unexpected)
- [registers/60] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/61] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/62] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/63] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/64] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/65] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/66] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/67] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/68] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/69] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/7] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/70] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/71] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/72] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/73] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/74] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/75] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/76] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/77] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/78] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/78/access] 'RW0C' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/79] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/8] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/8/access] 'RW0C' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/80] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/81] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/82] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/9] Additional properties are not allowed ('fields', 'regwen', 'reset', 'shadowed', 'width' were unexpected)

### `opentitan-spi-device.json` (83)

- [<root>] 'filesets' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'
- [parameters/2/type] 'array' is not one of ['int', 'bool', 'string', 'real', 'bit', 'enum', 'float', 'int unsigned', 'logic']
- [registers/0] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/0/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/1] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/10] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/10/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/11] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/12] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/13] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/14] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/15] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/16] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/17] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/18] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/19] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/2] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/20] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/21] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/22] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/23] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/24] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/25] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/26] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/27] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/28] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/29] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/3] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/3/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/30] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/31] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/32] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/33] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/34] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/35] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/36] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/37] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/38] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/39] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/4] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/4/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/40] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/41] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/42] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/43] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/44] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/45] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/46] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/47] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/48] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/49] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/5] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/50] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/51] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/52] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/53] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/54] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/55] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/56] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/57] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/58] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/59] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/6] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/60] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/61] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/61/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/62] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/63] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/64] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/65] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/66] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/67] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/68] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/69] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/7] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/70] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/71] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/72] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/73] Additional properties are not allowed ('kind', 'size_bytes' were unexpected)
- [registers/74] Additional properties are not allowed ('kind', 'size_bytes' were unexpected)
- [registers/8] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/8/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/9] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)

### `opentitan-dma.json` (68)

- [<root>] 'filesets' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'
- [registers/0] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/1] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/10] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/11] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/12] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/12/access] 'RW0C' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/13] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/14] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/15] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/16] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/17] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/17/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/18] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/19] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/2] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/20] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/20/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/21] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/22] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/23] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/24] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/25] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/26] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/27] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/28] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/29] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/3] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/3/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/30] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/31] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/32] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/33] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/34] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/35] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/36] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/37] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/38] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/39] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/4] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/40] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/41] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/42] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/43] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/44] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/45] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/46] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/47] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/48] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/49] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/5] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/50] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/51] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/52] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/53] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/54] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/55] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/56] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/57] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/58] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/59] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/6] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/60] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/61] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/62] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/7] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/8] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/9] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)

### `opentitan-kmac.json` (65)

- [<root>] 'clock_domains', 'filesets' do not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'
- [registers/0] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/0/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/1] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/10] Additional properties are not allowed ('fields', 'regwen', 'reset', 'shadowed', 'width' were unexpected)
- [registers/10/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/11] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/12] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/13] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/14] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/15] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/16] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/17] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/18] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/19] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/2] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/20] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/21] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/22] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/23] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/24] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/25] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/26] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/27] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/28] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/29] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/3] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/3/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/30] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/31] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/32] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/33] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/34] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/35] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/36] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/37] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/38] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/39] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/4] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/40] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/41] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/42] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/43] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/44] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/45] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/46] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/47] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/48] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/49] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/5] Additional properties are not allowed ('fields', 'regwen', 'reset', 'shadowed', 'width' were unexpected)
- [registers/50] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/51] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/52] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/53] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/54] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/55] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/56] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/57] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/58] Additional properties are not allowed ('kind', 'size_bytes' were unexpected)
- [registers/59] Additional properties are not allowed ('kind', 'size_bytes' were unexpected)
- [registers/6] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/6/access] 'R0W1C' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/7] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/8] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/9] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)

### `opentitan-usbdev.json` (65)

- [<root>] 'filesets' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'
- [registers/0] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/0/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/1] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/10] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/11] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/12] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/12/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/13] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/14] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/15] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/16] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/17] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/17/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/18] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/18/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/19] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/19/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/2] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/20] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/20/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/21] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/21/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/22] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/22/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/23] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/23/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/24] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/24/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/25] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/25/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/26] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/26/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/27] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/27/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/28] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/28/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/29] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/3] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/3/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/30] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/31] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/32] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/33] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/34] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/35] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/36] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/37] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/38] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/39] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/39/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/4] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/4/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/40] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/40/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/41] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/41/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/42] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/42/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/43] Additional properties are not allowed ('kind', 'size_bytes' were unexpected)
- [registers/5] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/6] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/7] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/8] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/9] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)

### `opentitan-hmac.json` (64)

- [<root>] 'clock_domains', 'filesets' do not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'
- [registers/0] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/0/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/1] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/10] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/11] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/12] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/13] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/14] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/15] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/16] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/17] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/18] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/19] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/2] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/20] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/21] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/22] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/23] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/24] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/25] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/26] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/27] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/28] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/29] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/3] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/3/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/30] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/31] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/32] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/33] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/34] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/35] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/36] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/37] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/38] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/39] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/4] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/40] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/41] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/42] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/43] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/44] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/45] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/46] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/47] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/48] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/49] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/5] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/5/access] 'R0W1C' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/50] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/51] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/52] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/53] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/54] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/55] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/56] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/57] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/58] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/59] Additional properties are not allowed ('kind', 'size_bytes' were unexpected)
- [registers/6] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/7] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/8] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/9] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)

### `opentitan-entropy-src.json` (57)

- [<root>] 'clock_domains', 'filesets' do not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'
- [registers/0] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/1] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/10] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/11] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/12] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/13] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/14] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/15] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/16] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/17] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/18] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/19] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/2] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/20] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/21] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/22] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/23] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/24] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/25] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/26] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/27] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/28] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/29] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/3] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/3/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/30] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/31] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/32] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/33] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/34] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/35] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/36] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/37] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/38] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/39] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/4] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/4/access] 'RW0C' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/40] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/41] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/42] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/43] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/44] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/45] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/46] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/47] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/48] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/49] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/49/access] 'RW0C' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/5] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/50] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/51] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/52] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/6] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/7] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/8] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/9] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)

### `opentitan-csrng.json` (48)

- [<root>] 'clock_domains', 'filesets' do not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'
- [registers/0] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/1] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/10] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/11] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/12] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/13] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/14] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/14/access] 'RW0C' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/15] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/16] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/17] Additional properties are not allowed ('fields', 'hwext', 'regwen', 'reset', 'width' were unexpected)
- [registers/18] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/19] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/2] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/20] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/20/access] 'RW0C' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/21] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/22] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/23] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/24] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/25] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/26] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/27] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/27/access] 'RW0C' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/28] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/28/access] 'RW0C' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/29] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/3] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/3/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/30] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/31] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/32] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/32/access] 'RW0C' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/33] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/34] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/34/access] 'RW0C' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/35] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/36] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/37] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/38] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/4] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/4/access] 'RW0C' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/5] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/6] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/7] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/8] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/9] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)

### `opentitan-sysrst-ctrl.json` (46)

- [<root>] 'filesets' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'
- [registers/0] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/1] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/10] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/11] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/12] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/13] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/14] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/15] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/16] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/17] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/18] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/19] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/2] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/20] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/21] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/22] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/23] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/24] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/25] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/26] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/27] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/28] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/29] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/3] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/3/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/30] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/31] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/32] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/33] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/34] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/35] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/36] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/37] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/38] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/39] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/4] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/4/access] 'RW0C' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/40] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/41] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/42] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/5] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/6] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/7] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/8] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/9] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)

### `opentitan-aes.json` (38)

- [<root>] 'clock_domains', 'filesets' do not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'
- [registers/0] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/0/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/1] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/10] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/11] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/12] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/13] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/14] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/15] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/16] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/17] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/18] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/19] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/2] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/20] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/21] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/22] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/23] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/24] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/25] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/26] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/27] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/28] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/29] Additional properties are not allowed ('fields', 'hwext', 'reset', 'shadowed', 'width' were unexpected)
- [registers/3] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/30] Additional properties are not allowed ('fields', 'regwen', 'reset', 'shadowed', 'width' were unexpected)
- [registers/31] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/31/access] 'RW0C' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/32] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/33] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/34] Additional properties are not allowed ('fields', 'hwext', 'reset', 'shadowed', 'width' were unexpected)
- [registers/4] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/5] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/6] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/7] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/8] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/9] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)

### `opentitan-i2c.json` (36)

- [<root>] 'clock_domains', 'filesets' do not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'
- [registers/0] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/0/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/1] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/10] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/11] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/12] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/13] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/14] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/15] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/16] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/17] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/18] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/19] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/2] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/20] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/21] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/22] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/23] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/24] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/25] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/26] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/27] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/27/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/28] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/29] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/3] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/3/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/30] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/31] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/4] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/5] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/6] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/7] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/8] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/9] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)

### `opentitan-adc-ctrl.json` (34)

- [<root>] 'filesets' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'
- [registers/0] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/1] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/10] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/11] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/12] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/13] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/14] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/15] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/16] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/17] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/18] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/19] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/2] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/20] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/21] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/22] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/23] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/24] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/25] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/26] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/27] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/28] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/29] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/3] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/3/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/30] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/31] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/4] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/5] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/6] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/7] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/8] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/9] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)

### `opentitan-edn.json` (22)

- [<root>] 'clock_domains', 'filesets' do not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'
- [registers/0] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/1] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/10] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/11] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/12] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/13] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/14] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/14/access] 'RW0C' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/15] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/16] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/17] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/2] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/3] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/3/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/4] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/4/access] 'RW0C' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/5] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/6] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/7] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/8] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/9] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)

### `opentitan-rom-ctrl.json` (20)

- [<root>] 'filesets' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'
- [registers/0] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/0/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/1] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/10] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/11] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/12] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/13] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/14] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/15] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/16] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/17] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/2] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/3] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/4] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/5] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/6] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/7] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/8] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/9] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)

### `opentitan-otbn.json` (19)

- [<root>] 'filesets' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'
- [registers/0] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/1] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/10] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/11] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/12] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/13] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/14] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/15] Additional properties are not allowed ('kind', 'size_bytes' were unexpected)
- [registers/16] Additional properties are not allowed ('kind', 'size_bytes' were unexpected)
- [registers/2] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/3] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/3/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/4] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/5] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/6] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/7] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/8] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/9] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)

### `opentitan-aon-timer.json` (18)

- [<root>] 'clock_domains', 'filesets' do not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'
- [registers/0] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/0/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/1] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/10] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/11] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/12] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/13] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/13/access] 'RW0C' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/2] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/3] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/4] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/5] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/6] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/6/access] 'RW0C' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/7] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/8] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/9] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)

### `opentitan-spi-host.json` (17)

- [<root>] 'clock_domains', 'filesets' do not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'
- [registers/0] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/0/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/1] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/10] Additional properties are not allowed ('kind', 'size_bytes' were unexpected)
- [registers/11] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/12] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/13] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/2] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/3] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/3/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/4] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/5] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/6] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/7] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/8] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/9] Additional properties are not allowed ('kind', 'size_bytes' were unexpected)

### `opentitan-sram-ctrl.json` (17)

- [<root>] 'filesets' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'
- [registers/0] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/0/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/1] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/10] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/2] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/2/access] 'RW0C' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/3] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/4] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/4/access] 'RW0C' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/5] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/6] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/7] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/7/access] 'RW0C' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/8] Additional properties are not allowed ('fields', 'regwen', 'reset', 'width' were unexpected)
- [registers/9] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/9/access] 'RW0C' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']

### `opentitan-uart.json` (17)

- [<root>] 'clock_domains', 'filesets' do not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'
- [registers/0] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/0/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/1] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/10] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/11] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/12] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/2] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/3] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/3/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/4] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/5] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/6] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/7] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/8] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/8/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/9] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)

### `opentitan-pattgen.json` (14)

- [<root>] 'filesets' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'
- [registers/0] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/1] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/10] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/11] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/2] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/3] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/3/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/4] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/5] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/6] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/7] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/8] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/9] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)

### `opentitan-rv-timer.json` (12)

- [<root>] 'clock_domains', 'filesets' do not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'
- [registers/0] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/0/access] 'MIXED' is not one of ['RW', 'RO', 'WO', 'W1C', 'W1S', 'RC', 'RS', 'WC', 'WS', 'RW1C', 'RW1S']
- [registers/1] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/2] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/3] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/4] Additional properties are not allowed ('fields', 'hwext', 'reset', 'width' were unexpected)
- [registers/5] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/6] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/7] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/8] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)
- [registers/9] Additional properties are not allowed ('fields', 'reset', 'width' were unexpected)

### `vyges-pinmux-lite.json` (9)

- [interfaces/2/signals/0/type] 'tl_h2d_t' is not one of ['data', 'control', 'clock', 'reset', 'interrupt', 'status', 'address', 'bus']
- [interfaces/2/signals/1/type] 'tl_d2h_t' is not one of ['data', 'control', 'clock', 'reset', 'interrupt', 'status', 'address', 'bus']
- [registers/0] Additional properties are not allowed ('width' was unexpected)
- [registers/1] Additional properties are not allowed ('width' was unexpected)
- [registers/2] Additional properties are not allowed ('width' was unexpected)
- [registers/3] Additional properties are not allowed ('width' was unexpected)
- [registers/4] Additional properties are not allowed ('width' was unexpected)
- [registers/5] Additional properties are not allowed ('width' was unexpected)
- [registers/6] Additional properties are not allowed ('width' was unexpected)

### `opentitan-prim-xilinx.json` (8)

- [<root>] 'filesets' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'
- [interfaces/0/type] 'inout' is not one of ['bus', 'clock', 'reset', 'interrupt', 'custom', 'control', 'signal', 'data', 'io', 'status', 'analog', 'gpio', 'digital', 'serial', 'audio', 'debug', 'packet', 'jtag', 'tieoff', 'entropy', 'keyvault', 'power', 'alert', 'sideload', 'register', 'trace', 'ground', 'chiplet', 'lifecycle', 'rng', 'pcr_vault']
- [interfaces/1/type] 'output' is not one of ['bus', 'clock', 'reset', 'interrupt', 'custom', 'control', 'signal', 'data', 'io', 'status', 'analog', 'gpio', 'digital', 'serial', 'audio', 'debug', 'packet', 'jtag', 'tieoff', 'entropy', 'keyvault', 'power', 'alert', 'sideload', 'register', 'trace', 'ground', 'chiplet', 'lifecycle', 'rng', 'pcr_vault']
- [interfaces/2/type] 'output' is not one of ['bus', 'clock', 'reset', 'interrupt', 'custom', 'control', 'signal', 'data', 'io', 'status', 'analog', 'gpio', 'digital', 'serial', 'audio', 'debug', 'packet', 'jtag', 'tieoff', 'entropy', 'keyvault', 'power', 'alert', 'sideload', 'register', 'trace', 'ground', 'chiplet', 'lifecycle', 'rng', 'pcr_vault']
- [interfaces/3/type] 'input' is not one of ['bus', 'clock', 'reset', 'interrupt', 'custom', 'control', 'signal', 'data', 'io', 'status', 'analog', 'gpio', 'digital', 'serial', 'audio', 'debug', 'packet', 'jtag', 'tieoff', 'entropy', 'keyvault', 'power', 'alert', 'sideload', 'register', 'trace', 'ground', 'chiplet', 'lifecycle', 'rng', 'pcr_vault']
- [interfaces/4/type] 'input' is not one of ['bus', 'clock', 'reset', 'interrupt', 'custom', 'control', 'signal', 'data', 'io', 'status', 'analog', 'gpio', 'digital', 'serial', 'audio', 'debug', 'packet', 'jtag', 'tieoff', 'entropy', 'keyvault', 'power', 'alert', 'sideload', 'register', 'trace', 'ground', 'chiplet', 'lifecycle', 'rng', 'pcr_vault']
- [interfaces/5/type] 'input' is not one of ['bus', 'clock', 'reset', 'interrupt', 'custom', 'control', 'signal', 'data', 'io', 'status', 'analog', 'gpio', 'digital', 'serial', 'audio', 'debug', 'packet', 'jtag', 'tieoff', 'entropy', 'keyvault', 'power', 'alert', 'sideload', 'register', 'trace', 'ground', 'chiplet', 'lifecycle', 'rng', 'pcr_vault']
- [interfaces/6/type] 'input' is not one of ['bus', 'clock', 'reset', 'interrupt', 'custom', 'control', 'signal', 'data', 'io', 'status', 'analog', 'gpio', 'digital', 'serial', 'audio', 'debug', 'packet', 'jtag', 'tieoff', 'entropy', 'keyvault', 'power', 'alert', 'sideload', 'register', 'trace', 'ground', 'chiplet', 'lifecycle', 'rng', 'pcr_vault']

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
- [interfaces/2/type] 'interface' is not one of ['bus', 'clock', 'reset', 'interrupt', 'custom', 'control', 'signal', 'data', 'io', 'status', 'analog', 'gpio', 'digital', 'serial', 'audio', 'debug', 'packet', 'jtag', 'tieoff', 'entropy', 'keyvault', 'power', 'alert', 'sideload', 'register', 'trace', 'ground', 'chiplet', 'lifecycle', 'rng', 'pcr_vault']

### `wrapped-wb-hyperram.json` (4)

- [<root>] 'notes', 'platforms' do not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'
- [categories/0] 'memory-controller' is not of type 'object'
- [categories/1] 'external-interface' is not of type 'object'
- [interfaces/3/type] 'interface' is not one of ['bus', 'clock', 'reset', 'interrupt', 'custom', 'control', 'signal', 'data', 'io', 'status', 'analog', 'gpio', 'digital', 'serial', 'audio', 'debug', 'packet', 'jtag', 'tieoff', 'entropy', 'keyvault', 'power', 'alert', 'sideload', 'register', 'trace', 'ground', 'chiplet', 'lifecycle', 'rng', 'pcr_vault']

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

### `opentitan-otp-macro.json` (2)

- [<root>] 'filesets' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'
- [parameters/2/type] 'top_racl_pkg::racl_policy_sel_t' is not one of ['int', 'bool', 'string', 'real', 'bit', 'enum', 'float', 'int unsigned', 'logic']

### `pwm-controller.json` (2)

- [interfaces/10/type] 'output' is not one of ['bus', 'clock', 'reset', 'interrupt', 'custom', 'control', 'signal', 'data', 'io', 'status', 'analog', 'gpio', 'digital', 'serial', 'audio', 'debug', 'packet', 'jtag', 'tieoff', 'entropy', 'keyvault', 'power', 'alert', 'sideload', 'register', 'trace', 'ground', 'chiplet', 'lifecycle', 'rng', 'pcr_vault']
- [interfaces/11/type] 'output' is not one of ['bus', 'clock', 'reset', 'interrupt', 'custom', 'control', 'signal', 'data', 'io', 'status', 'analog', 'gpio', 'digital', 'serial', 'audio', 'debug', 'packet', 'jtag', 'tieoff', 'entropy', 'keyvault', 'power', 'alert', 'sideload', 'register', 'trace', 'ground', 'chiplet', 'lifecycle', 'rng', 'pcr_vault']

### `vyges-rv-dbg-tlul.json` (2)

- [<root>] 'debug_spec', 'firmware_integration', 'memory_regions', 'schema_integration', 'soc_integration' do not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'
- [parameters/3/type] 'logic [31:0]' is not one of ['int', 'bool', 'string', 'real', 'bit', 'enum', 'float', 'int unsigned', 'logic']

### `caliptra-csrng.json` (1)

- [interfaces/2/type] 'application' is not one of ['bus', 'clock', 'reset', 'interrupt', 'custom', 'control', 'signal', 'data', 'io', 'status', 'analog', 'gpio', 'digital', 'serial', 'audio', 'debug', 'packet', 'jtag', 'tieoff', 'entropy', 'keyvault', 'power', 'alert', 'sideload', 'register', 'trace', 'ground', 'chiplet', 'lifecycle', 'rng', 'pcr_vault']

### `cf-ip-util.json` (1)

- [<root>] 'modules' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'

### `cva6.json` (1)

- [performance/area] '0.5mm^2' is not of type 'object'

### `egorxe-gf180mcu-re-efuse.json` (1)

- [<root>] 'filesets' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'

### `fast-fourier-transform-ip.json` (1)

- [<root>] 'clock_domain_relations', 'clock_domains' do not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'

### `mferuscomelo-tt-trng.json` (1)

- [<root>] 'filesets' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'

### `opentitan-ascon.json` (1)

- [<root>] 'filesets' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'

### `opentitan-flash-ctrl.json` (1)

- [<root>] 'filesets' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'

### `opentitan-lc-ctrl.json` (1)

- [<root>] 'filesets' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'

### `opentitan-lowrisc-ibex.json` (1)

- [<root>] 'filesets' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'

### `opentitan-mbx.json` (1)

- [<root>] 'filesets' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'

### `opentitan-otp-ctrl.json` (1)

- [<root>] 'filesets' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'

### `opentitan-prim-asap7.json` (1)

- [<root>] 'filesets' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'

### `opentitan-prim-generic.json` (1)

- [<root>] 'filesets' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'

### `opentitan-prim-xilinx-ultrascale.json` (1)

- [<root>] 'filesets' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'

### `opentitan-prim.json` (1)

- [<root>] 'filesets' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'

### `opentitan-pulp-riscv-dbg.json` (1)

- [<root>] 'filesets' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'

### `opentitan-rv-core-ibex.json` (1)

- [<root>] 'clock_domains', 'filesets', 'processor' do not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'

### `opentitan-rv-dm.json` (1)

- [<root>] 'filesets' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'

### `opentitan-soc-dbg-ctrl.json` (1)

- [<root>] 'filesets' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'

### `opentitan-tlul.json` (1)

- [<root>] 'filesets' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'

### `pulp-riscv-dbg.json` (1)

- [parameters/3/type] 'logic [NrHarts-1:0]' is not one of ['int', 'bool', 'string', 'real', 'bit', 'enum', 'float', 'int unsigned', 'logic']

### `tech_cells_generic.json` (1)

- [categories/0/main_category] 'Building Blocks' is not one of ['Analog & Mixed-Signal', 'Arithmetic Units', 'Base Libraries', 'Chiplet Integration', 'Control Logic', 'Converters', 'Interface Controllers', 'Memory Subsystems', 'Miscellaneous', 'Processing Cores', 'Security IP', 'Signal Processing', 'Timing & Clocking', 'Verification & Testing']

### `vyges-rv-plic-lite.json` (1)

- [<root>] 'clock_domains' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'

### `vyges-spi-host-lite.json` (1)

- [<root>] 'clock_domains' does not match any of the regexes: '^(architecture|artifacts|trust)$', '^\\$schema$', '^_', '^upstream$'

</details>

