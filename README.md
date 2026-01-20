# SystemVerilog DFF Verification Environment – README.md

This repository contains a **SystemVerilog class-based verification environment** for validating a **D Flip-Flop (DFF)** design using a lightweight, UVM-inspired architecture (without UVM).

---

## 📌 Overview

The testbench is built using the following verification components:

* **Transaction**
* **Generator**
* **Driver**
* **Monitor**
* **Scoreboard**
* **Environment**
* **Top-level Testbench (tb)**

Communication between components is achieved using **mailboxes** and **events**, ensuring synchronization and data integrity.

---

## 📁 Class-wise Documentation

---

## 1️⃣ `transaction` Class

### Purpose

Represents a single data packet exchanged between verification components.

### Key Members

* `rand bit din` – Randomized input stimulus
* `bit dout` – Output captured from DUT

### Methods

* `copy()` – Creates a deep copy of the transaction
* `display(tag)` – Prints transaction details with a label

### Role in TB

Acts as the **data carrier** between generator, driver, monitor, and scoreboard.

---

## 2️⃣ `generator` Class

### Purpose

Generates randomized stimulus and distributes it to:

* Driver (for DUT input)
* Scoreboard (as reference/golden data)

### Key Members

* `transaction tr`
* `mailbox mbx` – To driver
* `mailbox mbxref` – To scoreboard
* `event sconext` – Synchronization with scoreboard
* `event done` – Indicates completion
* `int count` – Number of transactions

### Operation

1. Randomizes `din`
2. Sends copies to driver and scoreboard
3. Waits for scoreboard acknowledgment
4. Triggers `done` after completion

---

## 3️⃣ `driver` Class

### Purpose

Drives stimulus onto the DUT interface.

### Key Members

* `mailbox mbx`
* `virtual dff_if vif`

### Tasks

* `reset()` – Applies synchronous reset
* `run()` – Drives `din` to DUT on clock edge

### Role

Acts as the **active stimulus driver** for the DUT.

---

## 4️⃣ `monitor` Class

### Purpose

Passively observes DUT outputs.

### Key Members

* `mailbox mbx`
* `virtual dff_if vif`
* `transaction tr`

### Operation

* Samples `dout` after two clock cycles
* Sends captured data to scoreboard

### Role

Acts as a **passive observer** (no DUT control).

---

## 5️⃣ `scoreboard` Class

### Purpose

Validates DUT output against expected behavior.

### Key Members

* `mailbox mbx` – From monitor
* `mailbox mbxref` – From generator
* `event sconext`

### Comparison Logic

```text
Expected = din
Observed = dout
```

### Outcome

* Prints **DATA MATCHED** or **DATA MISMATCHED**
* Signals generator to proceed

---

## 6️⃣ `environment` Class

### Purpose

Top-level container that connects and controls all components.

### Components

* Generator
* Driver
* Monitor
* Scoreboard

### Responsibilities

* Mailbox creation and connection
* Virtual interface binding
* Test sequencing:

  * `pre_test()` – Reset
  * `test()` – Parallel execution
  * `post_test()` – Graceful finish

---

## 7️⃣ `tb` Module (Top-Level Testbench)

### Purpose

Instantiates DUT, interface, and environment.

### Key Features

* Clock generation (`20 time units period`)
* DUT instantiation
* Environment execution
* Waveform dumping (`dump.vcd`)

### Configuration

```systemverilog
env.gen.count = 30;
```

---

## 🧪 DUT Assumption

The DUT is a **D Flip-Flop**:

```text
dout follows din after one clock edge
```

---

## 📊 Simulation Output

* Console logs from:

  * Generator
  * Driver
  * Monitor
  * Scoreboard
* Waveform dump for debugging

---

## ✅ Key Concepts Demonstrated

* Class-based verification
* Mailbox communication
* Event-based synchronization
* Transaction-level modeling
* Separation of concerns (GEN/DRV/MON/SCO)

---

## 📌 Notes

* UVM is **not used**
* Ideal for beginners learning:

  * SystemVerilog OOP
  * Verification architecture
  * Synchronization techniques

---

