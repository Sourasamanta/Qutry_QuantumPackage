# Qutry (Qubit Simulator V3)
## Java Quantum Circuit Simulator

Qutry is a lightweight **Qiskit-style quantum circuit simulator written in Java**. It lets you build multi-qubit circuits, apply gates, inspect the **statevector**, run **measurements** (single-shot and multi-shot), and visualize circuits in **ASCII** and **PNG** form.

---

## Highlights

- **Qiskit-like, readable API** for fast circuit authoring
- **Pure Java** (no native bindings)
- Designed for **learning, demos, assignments, and interviews**
- Clear separation of **circuit construction** vs **execution** (queued-gate model)

---

## Features

- **Statevector simulation** (pure states)
- **Measurements**
  - Single-shot: `measureAll()`
  - Multi-shot sampling: `measureShots(int shots)`
- **Circuit visualization**
  - ASCII diagram: `drawCircuit()`
  - PNG image: `drawCircuitImage()`
- Gate set includes **single-qubit**, **controlled**, and **multi-qubit** operations

---

## Requirements

- **Java 8+** (recommended: **Java 11+**)

---

## Project Layout

```text
your-project/
├─ Qutry.jar
├─ Main.java
└─ screenshots/
   ├─ quantum_circuit.png
   └─ QutryTestX.jpg
```

---

## Screenshots

### Demo / Test Output (JPG)

![Qutry Demo Output](https://raw.githubusercontent.com/Sourasamanta/ScreenShots/main/Qutry/QutryTestX.jpg)

### Circuit Render (PNG)

![Qutry Circuit Render](https://raw.githubusercontent.com/Sourasamanta/ScreenShots/main/Qutry/quantum_circuit.png)

---

## Quick Start

### Compile

**Windows**
```bash
javac -cp Qutry.jar Main.java
```

**Linux / macOS**
```bash
javac -cp Qutry.jar Main.java
```

### Run

**Windows**
```bash
java -cp .;Qutry.jar Main
```

**Linux / macOS**
```bash
java -cp .:Qutry.jar Main
```

> **Classpath note:** Windows uses `;` while Linux/macOS uses `:`.

---

## Basic Usage

```java
import java.util.Map;
import Qutry.*;

public class Main {
  public static void main(String[] args) {

    // Create a circuit with 3 qubits and 3 classical bits
    QuantumCircuit qc = new QuantumCircuit(3, 3);

    // Build the circuit (queued)
    qc.h(0);
    qc.cx(0, 1);

    // Execute all queued gates
    qc.applyAll();

    // Inspect statevector
    qc.printState();

    // Multi-shot measurement sampling
    Map<String, Integer> counts = qc.measureShots(1000);
    System.out.println(counts);

    // Visualize
    qc.drawCircuit();
    qc.drawCircuitImage();
  }
}
```

---

## Execution Model

Qutry follows a **queued-gate execution model**:

1. Gate calls (`h`, `cx`, etc.) are **queued**
2. `applyAll()` executes the queued operations
3. The quantum state updates **only after execution**
4. `reset()` clears circuit + state (fresh start)

This mirrors common quantum SDK ergonomics and keeps circuit construction clean.

---

## Supported Gates

### Single-Qubit Gates

- `h(int q)` — Hadamard  
- `x(int q)` — Pauli-X  
- `rx(double theta, int q)`  
- `ry(double theta, int q)`  
- `rz(double theta, int q)`  
- `s(int q)`  
- `t(int q)`  
- `i(int q)` — Identity  

### Controlled & Multi-Qubit Gates

- `cx(int control, int target)`  
- `ccx(int c1, int c2, int target)` — Toffoli  
- `cswap(int control, int q1, int q2)` — Controlled SWAP  
- `cy(int control, int target)`  
- `cz(int control, int target)`  

---

## Measurement & Output

- `measureAll()` — measures all qubits once  
- `measureShots(int shots)` — probabilistic sampling  
- `printClassicalRegister()` — prints classical bits  

Example counts output:
```text
{000=502, 111=498}
```

---

## Example Experiments

### Superposition

```java
qc.h(0);
qc.h(1);
qc.h(2);
qc.applyAll();
System.out.println(qc.measureShots(1000));
```

### Bell State

```java
qc.h(0);
qc.cx(0, 1);
qc.applyAll();
System.out.println(qc.measureShots(1000));
```

### Toffoli & Controlled SWAP

```java
qc.ccx(0, 1, 2);
qc.cswap(0, 1, 2);
qc.applyAll();
qc.printState();
```

---

## Visualization

- `drawCircuit()` → ASCII representation in console  
- `drawCircuitImage()` → PNG render (runtime/OS GUI support may affect image rendering)

---

## Notes

- Measurement is **probabilistic** — use higher shot counts (1000+) for stable distributions.
- Image rendering can depend on your Java runtime and OS graphics support.

---

## License

Add your preferred license (e.g., **MIT**, **Apache-2.0**, **GPL-3.0**) and include a `LICENSE` file.

---

## Contributing

Contributions are welcome. If you add new features (e.g., gates, optimizations, improved visualization):

1. Add a demo snippet in `Main.java`
2. Update this README with the new API/behavior
3. Keep changes small and reviewable

---

## Credits

- **Sourajit Samanta** — Backend / core simulator implementation  
- **Tanmay Mandal** — Image generation & package handling  

---

## Authors

**Sourajit Samanta**  
GitHub: https://github.com/Sourasamanta

**Tanmay Mandal**  
GitHub: https://github.com/Tanmandal
