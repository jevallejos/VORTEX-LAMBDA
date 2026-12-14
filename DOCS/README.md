# VORTEX-LAMBDA — Paradigm Shift Quantitative Research & Execution Engine

Repositorio limpio para el salto de paradigma **VORTEX-LAMBDA** (reserva historica post-Gen 1..4 y VORTEX-ALFA-3/4).

## Invariantes Fundacionales (SCAR-LOCK + 4 Leyes D)
- **Fase 0 obligatoria ($0.00):** Falsacion determinista sobre 180 dias historicos reales (`120d Train -> 60d OOS`, 0 peeking, 0 listas negras por simbolo) antes de escribir codigo Rust de ejecucion.
- **Presupuesto estadistico heredado:** `M_cum >= 382` (`t_crit >= 4.205`, Holm-Bonferroni dos colas `alpha = 0.01`, Newey-West HAC).
- **4 Leyes D (cuando pase a Rust):** `i128 E8` (`drift == 0`), 0 allocs en hot path, 0 `.unwrap()/.expect()/panic!/unsafe`, `Cargo.toml <= 3 deps`, `src/**/*.rs <= 350` lineas.