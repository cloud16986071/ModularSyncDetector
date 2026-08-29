# ModularSyncDetector
ModularSyncDetector
Code and simulation artifacts accompanying the paper:
> R. Valeris and G. Matheus, "Algebraic Structure of Temporality in 5G NR: A
> Modular Arithmetic Framework for Numerology Analysis," submitted to the
> *Journal of Telecommunications and Information Technology (JTIT)*, 2026.
This repository contains the two implementations described in the paper:
`vhdl/ModularSyncDetector.vhd` — synthesizable VHDL description of the
Modular Synchronization Index (MSI) detector core (primes {2, 3, 5}),
targeting Xilinx Artix-7 devices.
`python/proto_msi.py` — Python prototype used to validate the MSI
formula's correctness (detection sensitivity to timing drift) and to
benchmark its operation count against a NumPy-based correlation baseline.
Repository structure
```
.
├── vhdl/
│   └── ModularSyncDetector.vhd   # MSI-core RTL (primes 2, 3, 5)
├── python/
│   └── proto_msi.py              # MSI validation + benchmark script
├── CITATION.cff                  # machine-readable citation metadata
├── LICENSE                       # MIT license
└── README.md
```
Running the Python prototype
Requires Python ≥ 3.8 and NumPy.
```bash
pip install numpy
python python/proto_msi.py
```
This reproduces:
Test 1: MSI response to synthetic timing drifts (Table "MSI response to
different temporal drift levels" in the paper).
Test 2: a 100,000-iteration timing comparison between the MSI's modular
arithmetic and a NumPy dot-product correlation, illustrating the O(1)
vs. O(N) operation-count difference discussed in the paper. This Python
timing reflects interpreter overhead and is not the hardware latency
figure reported in the paper (that figure comes from the VHDL clock-cycle
count below).
Simulating / synthesizing the VHDL core
`vhdl/ModularSyncDetector.vhd` is self-contained and can be simulated with
any standard VHDL-2008 simulator (e.g., GHDL, ModelSim/Questa) or synthesized
with Xilinx Vivado targeting an Artix-7 part (e.g., `xc7a35t`).
Example with GHDL:
```bash
ghdl -a vhdl/ModularSyncDetector.vhd
ghdl -e ModularSyncDetector
```
Resource estimates reported in the paper (~48 LUTs, 0 DSP blocks, 1-cycle
latency) come from architectural complexity analysis of this module; a
testbench and formal Vivado synthesis report are left as future work (see
"Limitations" in the paper).
Status relative to the paper
This code matches Appendices A and B of the manuscript as submitted. If the
paper is revised after acceptance, this repository will be updated and a new
Zenodo version/DOI will be minted; the version-specific DOI cited in the
paper always points to the exact code state referenced there.
Citing this repository
If you use this code, please cite it via the archived Zenodo record (DOI to
be added after the first release — see `CITATION.cff`), and cite the paper
above for the underlying method.
License
MIT License — see `LICENSE`.
