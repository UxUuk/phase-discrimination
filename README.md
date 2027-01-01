# Distinguishing |+⟩ and |−⟩ with Qiskit

This project shows how a Hadamard gate distinguishes |+⟩ from |−⟩, and how phase-flip noise affects the result. All results come from a simulator (Qiskit Aer).

## Without noise

We cannot distinguish |+⟩ from |−⟩ by measuring them directly in the computational basis, because both give 0 and 1 with probability 1/2. The Hadamard gate changes |+⟩ to |0⟩ and |−⟩ to |1⟩. Therefore, we can identify the state by applying a Hadamard gate before measuring.

![Histogram of the four cases](images/histogram.png)

## With phase-flip noise

A Pauli Z gate is applied to the qubit with probability p as noise. The success rate is the fraction of shots in which the prepared state is identified correctly. As p increases, the success rate decreases as 1 − p. This is because the Z gate changes |+⟩ to |-⟩ and |−⟩ to |+⟩, so the measurement result is flipped.

![Success rate vs. phase-flip probability](images/noise.png)

## What I learned

I learned that the Hadamard gate works like both an encoder and a decoder: the first one encodes a bit as |+⟩ or |−⟩, and the second one turns it back into 0 or 1. I also learned that this decoder cannot correct errors, so a phase flip directly becomes a wrong answer.

## Files

- [Notebook](phase_discrimination.ipynb)
- [Hand calculations](notes/hand_calculation.pdf)

## How to run

```
pip install -r requirements.txt
```

Then open `phase_discrimination.ipynb` and run all cells.
