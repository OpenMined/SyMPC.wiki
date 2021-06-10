### Phase 1
Steps:
- Orchestrator defines a Session
- Session stores information regarding what would be run at the parties involved in the MPC
- The session is sent to the parties

![Phase 1](https://drive.google.com/uc?export=view&id=16z4Eu4IUtrVDXBfdwKhysLHhc0P9h6H6)

### Phase 2
Steps:
- Orchestrator can
  - 1. share a value with other parties involved in the computation
  - 2. share a remote value (a pointer) hold by one of the parties - it uses [PRZS] (TBD) for doing this
- The shares are:
  - 1. created at the orchestrator and distributed to the parties
  - 2. created directly on the parties using the already shared seeds

![Phase 2](https://drive.google.com/uc?export=view&id=1JoGz_TxSFK1abjFoVitw47KjeQuvykci)

### Phase 3
- Orchestrator can use different operations on the shares
- The operations are implemented at the `MPCTensor` level

![Phase 3](https://drive.google.com/uc?export=view&id=1LmU1SeoCJON2qM-aj8E0oSaeFp_wyxcG)
