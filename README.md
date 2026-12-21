# PhysicsVerse 3D — HSC Physics Learning Platform

A React + TypeScript + Vite starter for a Bangla/English HSC Physics learning platform.

## Run locally
1. Install Node.js 20+.
2. Extract this project folder.
3. Open a terminal in the folder.
4. Run `npm install`.
5. Run `npm run dev`.
6. Open the local URL printed by Vite.

## Included in this first build
- Responsive dark interface and light-mode toggle.
- Bangla / English interface toggle.
- Searchable HSC chapter index (10 chapters per paper).
- Interactive Three.js torque model with orbit, zoom and live calculation.
- Torque formula: τ = rF sin θ, with force, lever-arm and angle controls.
- Initial formula/simulation catalogue for Torque, Projectile Motion, Ohm's Law, KCL and KVL.

## Important scope note
This is the first runnable foundation, not yet the complete textbook-wide product. The chapter index and simulation catalogue are scaffolding. Each additional formula lesson must be checked against the current NCTB textbook/edition, and each simulation needs its own validated physics model, explanatory lesson, worked example and tests. Do not treat the catalogue entries as finished simulations.

## Next development milestones
1. Verify the exact NCTB chapter/formula inventory and map each formula to its chapter.
2. Implement Projectile Motion, Ohm's Law, KCL and KVL as separate validated simulations.
3. Add formula detail pages: symbols, SI units, dimensions, derivation, example, graph and exam notes.
4. Add practice/MCQ/board-question modules and persistent progress storage.
5. Add accessibility, low-end-device performance tests and deployment.
