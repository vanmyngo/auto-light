```mermaid
flowchart LR
    subgraph UNO["Arduino Uno"]
        TRIG["Trigger detect<br/>R1"] --> HOLD["Hold timer<br/>R2"]
        LIGHT["Light state<br/>Day / Dusk / Dark"] --> COLOR["Pick LED color<br/>R3, R4, R5"]
        HOLD --> COLOR
    end
    TMP["TMP36<br/>temp sensor"] --> TRIG
    LDR["Photocell<br/>light sensor"] --> LIGHT
    USB["USB<br/>power"] -.-> UNO
    COLOR --> LED["RGB LED"]
```