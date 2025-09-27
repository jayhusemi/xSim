# xSim

A distributed, multi-resolution data-center scale co-simulation with AI-driven tuning.

---

## 1. Architecture

**Top-level architecture (single truth for time, distributed execution)**

- **Orchestrator**: SystemC/TLM-2.0 kernel as the global event scheduler (temporal decoupling + configurable global quantum).
- **Federates (nodes)**: CPU/GPU/QPU machines, switches/NICs, and services.  
  Each federate is a process (possibly remote) hosting one or more models at chosen abstraction levels.
- **Transport**: gRPC (protobuf) or ZeroMQ for command/telemetry; time sync via conservative PDES (lookahead) or HLA/FMI-3.0 Co-Sim semantics.

**Model backends per domain (swappable):**

- **System level**: SystemC/TLM, gem5 (CPU), Accel-Sim/GPGPU-Sim (GPU), QPU simulator (e.g., Qiskit Aer/Cirq).
- **Packet/network**: ns-3 for Ethernet/TCP/IP; TLM bridge at NIC boundary.
- **RTL**: Verilator (open) or vendor simulators via DPI-C/SCE-MI; wrapped as TLM targets/initiators.
- **Analog/PHY**: SystemC-AMS + CppSim/VppSim for PLL/CDR/SerDes; IBIS-AMI for channels; Spice for sign-off.
- **Math models**: Octave/MATLAB/Python adapters for analytic/macromodels.

---

## 2. Multi-resolution ladder (per component)

| Component | Math (Py/MATLAB/Octave) | System | RTL | AMS/Spice |
|-----------|--------------------------|--------|-----|-----------|
| CPU       | perf envelopes           | SystemC TLM / gem5 | RTL slices | — |
| GPU       | throughput model         | Accel-Sim bridge | RTL kernels | — |
| QPU       | circuit/noise model      | task-level TLM | — | device-level analog |
| NIC/MAC   | pkt latency model        | TLM NIC + ns-3 | Verilated MAC/queues | — |
| SerDes/PHY| phase/noise macromodel   | SC-AMS | Verilog-AMS | transistor Spice |
| PLL/CDR/DLL | phase-domain           | SC-AMS/CppSim | — | transistor Spice |

At runtime, each node declares its current level.  
Example: GPU detailed, CPU fast, NIC RTL, SerDes phase.

---

## 3. Time, Sync, and Accuracy

- **Temporal decoupling**: Global quantum (e.g., 100 ns) + per-federate local quantum; flush on I/O or deadlines.
- **Conservative PDES**: Each federate advances to `t + lookahead`. No rollback.

**Bridges:**
- SystemC ↔ ns-3: packets become TLM payloads with timestamp extensions.
- SystemC ↔ RTL: N RTL cycles per quantum; flush at sync points.
- SystemC ↔ AMS/CppSim: exchange real-valued phase/period; sample/hold at agreed `dt`.

---

## 4. Distributed Transport Contracts

**Protobuf sketch:**
```proto
message SimHello { string federate_id = 1; string version = 2; }
message TimeGrant { double t_grant = 1; }

message Packet {
  bytes data = 1;
  uint64 len = 2;
  double t_ingress = 3;
  double t_deadline = 4;
  uint32 port = 5; 
  uint32 qid = 6; 
  uint64 flow_id = 7;
}

message TlmTxn {
  uint64 addr = 1; 
  uint32 len = 2; 
  bool is_write = 3;
  double t_req = 4; 
  uint32 qos = 5; 
  bytes ext = 6; // e.g., CXL/PCIe tags
}

service Federate {
  rpc Register(SimHello) returns (TimeGrant);
  rpc PushPacket(Packet) returns (TimeGrant);
  rpc DoTxn(TlmTxn) returns (TimeGrant);
}



## 5. Node Composition & Adapters

Each node = one process with:

- **Adapter layer (C++)**: TLM sockets + protobuf stubs  
- **Backend model**: chosen level of abstraction  
- **Scheduler shim**: converts time grants ⇄ backend steps  

**Example:**  
Verilated NIC wrapped in SystemC; packets arrive over gRPC → TLM `b_transport` → AXI-Stream pins → RTL cycles → completion → return `TimeGrant`.

---

## 6. Parameters & AI Optimization (RL/Auto-tuning)

- **Parameter registry**: Every model exposes a typed dictionary (e.g., `pll.kvco`, `serdes.eq.ctle`, `nic.queue_depth`, `cpu.dvfs_state`) with valid ranges and side-effects.
- **Metrics tap**: Standardized counters (latency P50/P99/P999, throughput, drop rate, BER, RMS jitter, energy).

**Optimization loop (Python):**
- **RL**: Ray RLlib (or CleanRL) with environment API that advances the orchestrator to scenario completion and returns reward:  
  `−(w1·P99 + w2·BER + w3·J) + w4·Throughput − w5·Power`
- **BO/Grid**: Ax/Optuna for low-dimensional continuous knobs.
- **Safety rails**: Constraints as penalties or feasibility checks; store goldens to prevent drift.

**Minimal RL environment sketch:**
```python
class DatacenterEnv(gym.Env):
    def __init__(self, rpc):
        self.rpc = rpc
        self.action_space = ...   # concat of normalized knobs
        self.observation_space = ...

    def reset(self, seed=None, options=None):
        self.rpc.reset_scenario(options)
        return self.rpc.observe()

    def step(self, action):
        self.rpc.apply_knobs(action)     # pushes param set to federates
        self.rpc.run_until(t_end=options["horizon"])
        obs = self.rpc.observe()         # KPIs snapshot
        reward = compute_reward(obs)
        terminated = True
        return obs, reward, terminated, False, {}



## 7. Calibration & Validation

- **Golden traces per abstraction level**  
  Latency curves, jitter spectra, eye diagrams, IPC/throughput.

- **Continuous tests**  
  CI compares federate KPIs vs. goldens with tolerances; fail fast when a model swap breaks contract.

- **Cross-checks**  
  - ns-3 native vs. co-sim  
  - gem5 standalone vs. wrapped  
  - CppSim/VppSim spectra vs. IBIS-AMI/Spice points  

---

## 8. Performance Levers

- **Start TLM everywhere, then zoom**  
  - Swap hotspot NIC to RTL  
  - SerDes to phase-model  
  - PLL to phase-domain only when investigating jitter/BER  

- **Partitioning**  
  Per-rack federates on separate hosts; keep inter-federate links sparse to scale.

- **Sampling**  
  Record/replay stimuli at boundaries for repeatable deep-dives without re-running full datacenter.

- **Quanta tuning**  
  Larger globally; smaller near high-rate links (25/100/400 GbE) and tight feedback loops.

---

## 9. Security & Reproducibility

- Proto versioning; deterministic seeds per run.  
- Run manifests (YAML) capture build hashes, model levels, parameters, topology.  
- Save result bundles (Parquet/CSV + plots) per experiment ID.  

---

## 10. Minimal Repo Layout (suggested)

sim/
├─ orchestrator/ # SystemC kernel, time service, grpc server
├─ federates/
│ ├─ cpu_gem5/
│ ├─ gpu_accelsim/
│ ├─ qpu_adapter/
│ ├─ nic_rtl_verilated/
│ └─ phy_serdes_scams_cppsim/
├─ adapters/
│ ├─ tlm_grpc/
│ └─ ns3_bridge/
├─ proto/ # .proto and generated stubs
├─ scenarios/ # topologies, traffic, workloads
├─ rl/ # envs, trainers (Ray/Optuna)
├─ tools/ # record/replay, plot, validators
└─ ci/ # golden checks, perf gates



---

## 11. Quick Code Nuggets

**SystemC TLM extension for packets (C++)**
```cpp
struct PacketExt : tlm::tlm_extension<PacketExt> {
  double t_ingress{};
  uint64_t flow_id{};
  uint32_t qid{};
  void copy_from(tlm_extension_base const &ext) override {
    auto &e = static_cast<PacketExt const&>(ext);
    *this = e;
  }
  tlm_extension_base* clone() const override { return new PacketExt(*this); }
};
SC-AMS phase tick for a CppSim PLL (C++)

SCA_TDF_MODULE(pll_phase) {
  sca_tdf::sca_out<double> phase_out;
  double dt; PllCppSim pll;
  void set_attributes() { set_timestep(sca_core::sca_time(dt, SC_SEC)); }
  void processing() { pll.step(dt); phase_out.write(pll.phase()); }
};


ns-3 bridge idea (C++)

void Ns3ToTlmBridge::Rx(Ptr<Packet> p) {
  tlm::tlm_generic_payload gp;
  PacketExt *ext = new PacketExt();
  ext->t_ingress = Simulator::Now().GetSeconds();
  gp.set_extension(ext);
  // set data ptr/len...
  socket->b_transport(gp, sc_time(0, SC_NS));
}



How to Get Moving (Practical 4-Step Plan)



Bring-up
SystemC orchestrator + ns-3 bridge; CPU/GPU/NIC as TLM stubs; protobuf control plane.

Detail drop-in
Swap NIC to Verilated RTL; add SC-AMS PLL/SerDes macromodels.

Distributed
Split into 3–5 federates across hosts; enable conservative PDES time grants.

AI loop
Wire Ray RLlib to parameter registry; target a simple reward
(maximize throughput @ P99 < target & BER < target).

This gives you a scalable, modular co-sim where:

Each node can run anywhere, at whatever resolution you need.

RL can tune parameters end-to-end.
