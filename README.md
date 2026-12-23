# Ocean FFT WGSL

![Ocean FFT WGSL](assets/banner.jpg)

Real-time Phillips spectrum and Tessendorf ocean wave FFT simulation in TypeScript and WGSL compute shaders, with a headless CPU reference synthesizer, Beaufort sea-state presets, and a Three.js `ShaderMaterial` adapter.

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![WebGPU](https://img.shields.io/badge/WebGPU-WGSL-cyan.svg)](https://w3.org/TR/webgpu/)
[![Vitest](https://img.shields.io/badge/Tested%20With-Vitest-green.svg)](https://vitest.dev/)

## Overview

Based on Jerry Tessendorf's *Simulating Ocean Water* (SIGGRAPH 2001):

1. **Phillips directional spectrum**: generates initial complex Fourier amplitudes $\tilde{h}_0(\mathbf{k})$ and conjugates $\tilde{h}_0^*(-\mathbf{k})$ with wind alignment and capillary damping.
2. **Time-domain dispersion**: evolves amplitudes with deep-water or finite-depth gravity wave dispersion $\omega(k)$.
3. **2D Radix-2 Cooley-Tukey FFT/IFFT**: computes vertical height and horizontal choppy displacement fields.
4. **Normals & Jacobian foam**: computes surface normals and Jacobian determinant foam masks from horizontal displacement derivatives.

## Install

```bash
npm install ocean-fft-wgsl
```

## API

Everything below is exported from `ocean-fft-wgsl`:

### Classes

- **`OceanSimulator(device?: GPUDevice | null, config?: Partial<OceanConfig>)`**
  - `updateSpectrum(newConfig?: Partial<OceanConfig>): void`
  - `packH0TextureBuffer(): Float32Array` (RGBA `N * N * 4`: `h0.r, h0.i, h0Conj.r, h0Conj.i`)
  - `buildSpectrumUniforms(time: number): Float32Array`
  - `buildFftUniforms(stage: number, direction: 0 | 1): Uint32Array`
  - `buildNormalUniforms(foamThreshold?: number): Float32Array`
- **`OceanSpectrum`** (static methods)
  - `GRAVITY` (`9.81`)
  - `gaussianRandom(): [number, number]`
  - `phillips(kx, kz, config): number`
  - `jonswapMultiplier(omega, omegaP, gamma?): number`
  - `dispersion(kx, kz, depth?): number`
  - `generateInitialSpectrum(config): SpectrumPoint[]`
  - `evaluateHeightAtTime(point, omega, t): Complex`
- **`FFT2D`** (static methods)
  - `bitReverse(x, log2N): number`
  - `computeButterflyStage(stage, n): ButterflyTwiddle[]`
  - `transform1D(real, imag, inverse?): void`
  - `transform2D(real, imag, n, inverse?): void`
- **`CPUReferenceOcean`** (static methods)
  - `synthesizeFrame(spectrum, config, time): OceanFrame`
- **`ThreeOceanMesh(config?: Partial<OceanConfig>, segments?: number)`**
  - `getShaderDefinition(): { vertexShader, fragmentShader, uniforms }`
  - `packMaterialUniforms(): Float32Array` (32-byte, 16-byte aligned)
- **`BeaufortScale`** (static members)
  - `TABLE: BeaufortState[]`
  - `classify(speedMs): BeaufortState`
  - `getSimulationPreset(scale): { amplitude, choppiness, windSpeed }`

### WGSL Shader Strings

- `oceanSpectrumShader` — time-domain spectrum evolution compute shader (`@compute @workgroup_size(16, 16)`)
- `oceanFftShader` — radix-2 IFFT butterfly compute shader (`@compute @workgroup_size(16, 16)`)
- `oceanNormalsShader` — surface normal and Jacobian foam compute shader (`@compute @workgroup_size(16, 16)`)

### Types & Defaults

- `DEFAULT_OCEAN_CONFIG`
- `OceanConfig`, `Complex`, `SpectrumPoint`, `OceanTelemetry`, `OceanFrame`, `ButterflyTwiddle`, `BeaufortState`

## Quick Start

### Pack GPU Spectrum & Uniforms

```typescript
import { OceanSimulator } from 'ocean-fft-wgsl';

const ocean = new OceanSimulator(device, {
  gridSize: 256,
  patchLength: 250.0,
  windSpeed: 14.0,
  windDirection: [0.8, 0.6],
  choppiness: 1.25,
});

const h0Buffer = ocean.packH0TextureBuffer();
const spectrumUniforms = ocean.buildSpectrumUniforms(1.0);
const fftUniforms = ocean.buildFftUniforms(0, 0);
const normalUniforms = ocean.buildNormalUniforms(0.8);
```

### Headless CPU Synthesis

```typescript
import { CPUReferenceOcean, DEFAULT_OCEAN_CONFIG, OceanSpectrum } from 'ocean-fft-wgsl';

const spectrum = OceanSpectrum.generateInitialSpectrum(DEFAULT_OCEAN_CONFIG);
const frame = CPUReferenceOcean.synthesizeFrame(spectrum, DEFAULT_OCEAN_CONFIG, 1.0);

console.log(frame.minHeight, frame.maxHeight);
```

### Three.js Shader Adapter

```typescript
import { ThreeOceanMesh } from 'ocean-fft-wgsl';

const adapter = new ThreeOceanMesh({ patchLength: 250.0, choppiness: 1.25 });
const { vertexShader, fragmentShader, uniforms } = adapter.getShaderDefinition();
```

## Example

```bash
npx serve .
# Open http://localhost:3000/examples/
```

## Development

```bash
npm test       # Vitest unit tests
npm run build  # TypeScript build to dist/
```

## License

Apache-2.0 — see [LICENSE](LICENSE) and [NOTICE](NOTICE).
