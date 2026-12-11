# Requirements: tui-actions

Contract-level requirements. Measurement requirements follow the estate
measurement standard (MS-1..MS-12): every crate declares its blast-radius
tier, and "not measured" is only allowed when documented here.

## Measurement tier (MS-1)

| Crate | Tier | Why | N/A items |
|-------|------|-----|-----------|
| tui-actions | T2 | shared TUI input layer: keymap parsing, modal stacks | MS-5, MS-6, MS-7, MS-8, MS-12: no hot path, service, binary, numeric output or telemetry |
