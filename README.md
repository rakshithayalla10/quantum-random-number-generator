# Quantum Random Number Generator using Qiskit

## Project Overview

The Quantum Random Number Generator is a Python-based mini project that demonstrates the fundamentals of quantum computing through quantum circuit simulation.

It uses Hadamard gates to create superposition states and quantum measurement to generate random binary sequences (0s and 1s).

The project is implemented using Qiskit and Qiskit Aer in Google Colab.

## Objectives

- Understand the basic principles of quantum computing.
- Demonstrate quantum superposition using Hadamard gates.
- Generate binary measurement outcomes through a quantum circuit.
- Analyze the distribution of generated zeros and ones.
- Visualize measurement results using a bar graph.

## Technologies Used

- Python
- Qiskit
- Qiskit Aer
- Matplotlib
- Google Colab

## Algorithm

**Hadamard Gate-Based Quantum Random Number Generation**

1. Initialize an 8-qubit quantum circuit.
2. Apply Hadamard gates to all qubits.
3. Create an equal superposition of quantum states.
4. Measure all qubits.
5. Execute the circuit for 1024 shots.
6. Collect the binary measurement results.
7. Calculate the frequency of zeros and ones.
8. Visualize the results using a bar chart.

## Mathematical Concept

The Hadamard gate transforms the initial state |0⟩ into an equal superposition:

H|0⟩ = (|0⟩ + |1⟩) / √2

The measurement probabilities are:

- Probability of 0 = 50%
- Probability of 1 = 50%

## Installation

Install the required libraries:

```bash
pip install qiskit qiskit-aer matplotlib
```

## How to Run

1. Open Google Colab.
2. Create a new notebook.
3. Install the required libraries.
4. Execute the quantum circuit code.
5. Apply Hadamard gates to the qubits.
6. Run the circuit using Qiskit Aer.
7. View the generated binary sequence and measurement distribution graph.

## Expected Output

- An 8-qubit quantum circuit.
- A randomly generated 8-bit measurement sample.
- Measurement counts for different binary outcomes.
- Frequency distribution of zeros and ones.
- A bar chart representing the measurement results.

## Applications

- Understanding quantum randomness.
- Introduction to quantum computing.
- Educational quantum circuit simulations.
- Exploring quantum technologies in cybersecurity.

## Limitations

- The project uses a quantum simulator rather than actual quantum hardware.
- The generated results are simulated quantum measurements.
- It does not provide certified quantum randomness.
- It is an educational demonstration, not a production cryptographic random number generator.

## Future Enhancements

- Execute the circuit on real quantum hardware.
- Increase the number of qubits and measurement shots.
- Explore quantum random number generation for cybersecurity.
- Study randomness quality and statistical testing.

## Conclusion

This project demonstrates how quantum superposition and measurement can be used to generate random binary outcomes through a simulated quantum circuit. It provides a practical introduction to quantum computing using Python and Qiskit.

## Author

**Rakshitha Yalla**

GitHub: https://github.com/rakshithayalla10
