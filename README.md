# Ambient Night Light
Temperature-triggered RGB light that adapts to daylight. Arduino Uno + Vilros kit parts.

Status: **v0.2**

## Behavior
| Daylight | Triggered? | LED |
|---|---|---|
| Sunlight | Yes | Off |
| Sunlight | No | Off |
| No sunlight | Yes | On |
| No sunlight | No | Off |

**Triggered:** when temperature sensor reading is above 90F *(see [requirements](docs/requirements.md) R1).*

## Docs
- [Requirements](docs/requirements.md)