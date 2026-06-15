This repo has some basic superconducting qubit designs made using Qiskit Metal. All files are Jupyter notebooks (.ipynb).

Files

single_qubit_implementation - a single transmon qubit design

meander_implementation - a CPW meander (used as a resonator/transmission line)

four_qubit_implementation - four qubits, each connected to its own meander


What is a Transmon Qubit?

A transmon is the most common type of superconducting qubit. It's basically a small circuit made of a Josephson junction (a non-linear inductor) connected in parallel with a capacitor (usually shaped like a cross or pads on the chip). This combination acts like an artificial atom with two energy levels (0 and 1) that we can use as a qubit.

What is CPW?

CPW stands for Coplanar Waveguide. It's basically a metal trace (conductor) with ground planes on either side of it, all on the same layer of the chip. It's used to carry microwave signals to/from the qubits.

What is a Meander?

A meander is just a CPW line that's been folded/zig-zagged (like a snake pattern) so it takes up less space on the chip while still having a long total length. Useful for making resonators with specific frequencies without needing a huge chip area.

Setup

pip install qiskit-metal will install qiskit-metal in your device but some packages are still misssing so doing ' pip install "quantum-metal[full]" ' will install all packages . If some packages are still missing you can download them manually.

How to run

Open the notebooks in Jupyter/VS Code and run cells in order. The GUI window will open separately .
