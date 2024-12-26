# States

```mermaid
stateDiagram-v2
    [*] --> Draft : Newly created license
    [*] --> Active: Newly created - directly activated license

    Draft --> Active : License is activated/issued
    Draft --> Cancelled : Cancel before activation

    Active --> Returned : User returns or early return
    Active --> Expired : Reaches end date or loan period
    Active --> Revoked : Admin revokes

    Returned --> [*]
    Expired --> [*]
    Revoked --> [*]
    Cancelled --> [*]

```