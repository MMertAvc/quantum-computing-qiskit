# Quantum Computing with IBM Qiskit

A hands-on introduction to quantum computing using IBM Qiskit. Demonstrates 5 fundamental quantum concepts with circuit diagrams and measurement histograms, all runnable locally via Aer simulator — no IBM account required.

---

## English

### Concepts Demonstrated

| # | Concept | Gate(s) | Key Result |
|---|---------|---------|------------|
| 1 | **Superposition** | Hadamard (H) | ~50/50 probability for |0⟩ and |1⟩ |
| 2 | **Entanglement** | H + CNOT | Only |00⟩ and |11⟩ outcomes — always correlated |
| 3 | **Multi-Qubit Gates** | X, H, CNOT, T | Composite quantum state manipulation |
| 4 | **Quantum Teleportation** | H, CNOT, CZ + classical bits | Quantum state transferred via Bell pair |
| 5 | **Grover's Search** | Oracle + Diffuser | Target state amplified to ~100% in 1 iteration |

### Tech Stack

Python · Qiskit >= 1.0 · Qiskit Aer (local simulator) · Matplotlib · pylatexenc

> No IBM Quantum account needed — all circuits run on the local **AerSimulator**.

### How to Run

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/quantum-computing-qiskit
cd quantum-computing-qiskit

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open the notebook
jupyter notebook Quantum_Computing_Qiskit.ipynb
```

### Project Structure

```
├── Quantum_Computing_Qiskit.ipynb   # Main notebook (5 quantum algorithms)
├── requirements.txt
└── README.md
```

### Key Notes

- **Qiskit 1.x** changed the import structure significantly. `IBMQ` was removed — use `qiskit-ibm-runtime` for cloud access (not needed for local simulation).
- **AerSimulator** runs circuits locally with up to 30+ qubits.
- Each circuit is measured with **1024 shots** to build a probability distribution.

---

## Türkçe

### Gösterilen Kavramlar

| # | Kavram | Kapı(lar) | Temel Sonuç |
|---|--------|-----------|-------------|
| 1 | **Süperpozisyon** | Hadamard (H) | |0⟩ ve |1⟩ için ~%50/50 olasılık |
| 2 | **Dolanıklık** | H + CNOT | Sadece |00⟩ ve |11⟩ — her zaman korelasyonlu |
| 3 | **Çok-Kübitli Kapılar** | X, H, CNOT, T | Bileşik kuantum durum manipülasyonu |
| 4 | **Kuantum Işınlanması** | H, CNOT, CZ + klasik bitler | Bell çifti aracılığıyla kuantum durum aktarımı |
| 5 | **Grover Araması** | Oracle + Diffuser | Hedef durum 1 iterasyonda ~%100'e yükseltilir |

### Nasıl Çalıştırılır

```bash
# 1. Repoyu klonlayın
git clone https://github.com/YOUR_USERNAME/quantum-computing-qiskit
cd quantum-computing-qiskit

# 2. Bağımlılıkları yükleyin
pip install -r requirements.txt

# 3. Notebook'u açın
jupyter notebook Quantum_Computing_Qiskit.ipynb
```

> IBM hesabına gerek yok — tüm devreler yerel **AerSimulator** üzerinde çalışır.
