# ⚛️ Applied Quantum Computing: Teleportation Algorithm

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)]
[![Framework: Qiskit](https://img.shields.io/badge/IBM-Qiskit-purple)](https://qiskit.org/)

## 📌 Project Overview
This project steps beyond classical computing and explores the bleeding-edge field of **Quantum Information Science**. It demonstrates the programmatic implementation of the **Quantum Teleportation Protocol** using IBM's Qiskit open-source SDK.

The algorithm does not physically transport matter; rather, it transmits the exact quantum state (the quantum information) of a source qubit from a sender (Alice) to a receiver (Bob) utilizing **Quantum Entanglement (Bell States)** and classical communication channels.

## 🛠️ Core Concepts & Technologies Demonstrated
* **Quantum Computing Frameworks:** Orchestrating sub-atomic logic using **IBM Qiskit** and the `qiskit_aer` simulation engine.
* **Quantum Logic Gates:** Programmatic deployment of unitary matrices, including:
  * **Hadamard Gates (H):** Forcing qubits into states of quantum superposition.
  * **CNOT Gates (CX):** Reversing target states based on control qubits to create mathematical entanglement.
  * **Pauli-X & Pauli-Z Gates:** Utilizing phase and bit flips for state correction.
* **Measurement & Collapse:** Executing irreversible measurement operations to collapse superposed quantum states into classical registers (`0` or `1`).
* **Conditional Quantum Execution:** Implementing dynamic circuits (`c_if` operations) where Bob applies specific quantum gates *only* if Alice's classical measurement results dictate it.

## 🏗️ The Circuit Architecture
The circuit uses 3 Qubits and 2 Classical Bits:
1. **State Preparation:** Qubit 0 (Alice's message) is placed into a specific superposition state.
2. **Entanglement:** Qubit 1 (Alice) and Qubit 2 (Bob) are entangled to create an Einstein-Podolsky-Rosen (EPR) pair.
3. **Bell Measurement:** Alice performs a CNOT and Hadamard operation on her two qubits, entangling the message with the EPR pair, and then measures them, destroying her copy of the quantum state.
4. **Correction:** Bob receives Alice's classical measurement data. Based on those classical bits, he dynamically applies Pauli-X and/or Pauli-Z gates to his entangled qubit, forcing it to perfectly reconstruct Alice's original message.

## 🚀 How to Run the Simulation
1. Open a blank environment within **Google Colab**.
2. Run the `!pip install` command to configure the Linux environment with IBM Qiskit and the Aer high-performance simulator.
3. Execute the script. The notebook will automatically render a highly detailed, professional schematic of the quantum circuit mapping out the gates, barriers, and classical registers.
4. The Aer simulator will then execute the teleportation protocol 1,000 times, plotting a histogram to mathematically prove the quantum state was successfully transferred to the receiving qubit.
