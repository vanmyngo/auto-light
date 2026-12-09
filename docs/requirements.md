# Requirements
Version: **0.3**

## Functional requirements
| ID | Requirement |
| --- | --- |
| R1 | Trigger when temperature rises &ge; 1&#176;C above the 60s baseline. |
| R2 | LED stays on for a hold time after the latest trigger (15s testing, TBD), then turns off. |
| R3 | Daylight = LED off regardless of trigger. |
| R4 | Dusk + triggered = bright white LED. |
| R5 | Dark + triggered = warm white LED. |

## Constraints
| ID | Requirement | Rationale |
| --- | --- | --- |
| C1 | Only parts included in Vilros Starter Kit or already have on hand | $0 budget |