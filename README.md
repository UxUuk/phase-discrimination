# Distinguishing |+⟩ and |−⟩ with Qiskit

This project shows how a Hadamard gate distinguishes |+⟩ from |−⟩, and how phase-flip noise affects the result. I used a simulator (Qiskit Aer) and a real IBM quantum computer.

## Without noise

We cannot distinguish |+⟩ from |−⟩ by measuring them directly in the computational basis, because both give 0 and 1 with probability 1/2. The Hadamard gate changes |+⟩ to |0⟩ and |−⟩ to |1⟩. Therefore, we can identify the state by applying a Hadamard gate before measuring.

![Histogram of the four cases](images/histogram.png)

## With phase-flip noise

A Pauli Z gate is applied to the qubit with probability p as noise. The success rate is the fraction of shots in which the prepared state is identified correctly. As p increases, the success rate decreases as 1 − p. This is because the Z gate changes |+⟩ to |−⟩ and |−⟩ to |+⟩, so the measurement result is flipped.

![Success rate vs. phase-flip probability](images/noise.png)

## On real hardware

I ran the same circuit on a real quantum computer (ibm_kingston, qubit 144, 1000 shots per point) with a delay between the two Hadamard gates. Without an echo, the success rate oscillated and fell to 0.15 at 60 µs. This suggests that the phase rotated steadily, most likely because of a small frequency offset. Adding an X gate at the midpoint (a spin echo) removed the oscillation and raised the success rate at 200 µs from 0.41 to 0.78. The remaining decay is noise that the echo cannot cancel.

![Success rate vs. delay, with and without echo](images/hardware_echo.png)

## What I learned

I learned that the Hadamard gate works like both an encoder and a decoder: the first one encodes a bit as |+⟩ or |−⟩, and the second one turns it back into 0 or 1. I also learned that this decoder cannot correct errors, so a phase flip directly becomes a wrong answer.

## Files

- [Simulation notebook](phase_discrimination.ipynb)
- [Hardware notebook](hardware_experiment.ipynb)
- [Hand calculations](notes/hand_calculation.pdf)

## How to run

```
pip install -r requirements.txt
```

Then open `phase_discrimination.ipynb` and run all cells. The hardware notebook needs an IBM Quantum account; its saved outputs show my results.
