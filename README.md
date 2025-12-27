# srsRAN + Open5GS ZMQ Lab

This repository contains a reproducible lab setup for running
srsRAN gNB and UE using ZMQ RF, connected to an Open5GS 5G Core
running in Docker.

The repository acts as a **lab wrapper**:
- No srsRAN source code is committed
- Exact source versions are referenced via commit hashes
- Focus is on configuration and experimentation (HARQ, NTN)

---

## Repository Structure

srsran-open5gs-zmq-lab/
├── lab_cfg/        # gNB & UE configuration files (ZMQ)
├── docker/         # Open5GS docker-compose setup
├── versions/       # srsRAN commit references
├── .gitignore
└── README.md

---

## Components

- **srsRAN_Project**
  - gNB and UE
  - ZMQ-based RF simulation
- **Open5GS**
  - 5G Core (AMF, SMF, UPF, etc.)
  - Runs via Docker Compose

---

## Prerequisites

- Ubuntu 22.04 / 24.04
- Docker & docker-compose
- srsRAN built locally (Project + optional 4G)
- iproute2, iptables

---

## Status

- Baseline lab setup
- UE attach: under investigation
- Next step: HARQ timing experimentation (NTN-oriented)

---

## Notes

This repository is intended for experimentation and academic use.
Changes related to HARQ timing will be tracked in separate branches.
