# soundsweep

Independent security researcher — **zero-knowledge soundness** and **cryptographic-protocol correctness**.

I review ZK systems for the one question that matters most: *can a prover make a
verifier accept an execution that never happened?* My method is
threat-model-driven — one concrete forge hypothesis per systemic class, each
pushed until it breaks or terminates at a named, source-cited defense. A "clean"
result is a map of where the soundness lives, not a shrug.

### Work

- **[audits](https://github.com/soundsweep/audits)** — soundness reviews and comparative analyses.
  - zkSync Airbender zkVM — STARK/FRI RISC-V proof-system soundness (9 forge classes → defenses)
  - KZG vs WHIR — the on-chain "last mile" trade-off across two zkVMs
  - Salvium — a latent, non-local inflation path in RingCT conservation
- **[zkuc](https://github.com/soundsweep/zkuc)** — SMT-based under-constraint checker for AIR circuits.

### Focus

`zk-soundness` · `zkVM` · STARK / FRI · Plonk / KZG · transparent PCS (WHIR, sumcheck, LogUp) · AIR / constraint systems · Rust · Monero / RingCT / FCMP · BitVM · formal methods / SMT

### Coverage

STARK/FRI zkVMs and their KZG and transparent proof layers · Monero-family
privacy (RingCT, FCMP++, confidential-asset conservation) · Bitcoin / BitVM
circuit soundness.
