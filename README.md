# Bhavesh Thapar

I’m in the combined B.S./M.S. computer science program at the University of Maryland. I build distributed systems and storage engines, and I research machine learning for medical imaging at UMIACS.

## Keel

[Keel](https://github.com/BhaveshThapar/Keel) is a five-node Raft-replicated key-value store in Rust, built on an [LSM-tree storage engine](https://github.com/BhaveshThapar/LSM-Tree-Key-Value-Storage-Engine) I wrote from scratch. It supports exactly-once client sessions, linearizable reads through ReadIndex, and resumable snapshot transfers.

- **Correctness:** Checked linearizability with Porcupine on histories from network partition and crash tests. A deterministic simulator checked five Raft safety properties across 30,000 fault seeds and uncovered 14 documented implementation bugs.
- **Performance:** Sustained **125K 1 KB writes/sec at 4.2 ms p99 latency** on NVMe with group-commit fsync.

## Other projects

- **[LazerBook](https://github.com/BhaveshThapar/LazerBook)**: A C++23 limit-order-book matching engine. It replayed 5 million NASDAQ ITCH messages at **29.4M messages/sec** with **sub-250 ns p99 matching-path latency** in a pinned-core benchmark. I differential-tested its output against a reference engine.
- **[TerpAdvisor](https://github.com/BhaveshThapar/TerpAdvisor)**: A course planner for UMD students that tracks degree requirements, checks prerequisites, recommends courses, and generates conflict-free schedules with a constraint solver.

## Research at UMIACS

**Position Priors Confound Weakly Supervised CT Localization** · Research manuscript with Mohammad Nayeem Teli

In a preregistered study, we tested whether attention maps trained with scan-level labels could locate lesions in individual chest CT scans. On LIDC-IDRI, a baseline that used only location scored **0.854 whole-volume AUC**, compared with **0.825** for slot attention. Evaluating slot attention within the lung dropped its AUC to **0.556**. [Code and experiments](https://github.com/BhaveshThapar/SlotMIL)

**A Heterogeneous Ensemble for Multi-Center COVID-19 Classification from Chest CT Scans** · Co-first author, CVPR 2026 PHAROS-AIF-MIH Workshop

Our nine-model ensemble reached **0.928 macro F1** across four hospital centers, **3.1 points** above its best individual model. [Paper](https://arxiv.org/abs/2603.14621) · [Code](https://github.com/BhaveshThapar/Multi-Source-Covid-19-Detection)

## Experience

- **Visa · Software Engineering Intern, Summer 2026**: Built a Java/Spring Boot model router that reduced average model cost by **70%** compared with sending every document to Sonnet. Built a pipeline that converts **16+ financial document formats** to ISO 20022 using reusable mapping specifications.
- **Hack4Impact-UMD · Engineering Tech Lead**: Led a 10-person team that shipped a mobile app for Friends of the Mount Vernon Trail. In timed user tests, the app reduced task completion time by about two-thirds compared with the previous paper-and-email workflow. [Project](https://github.com/Hack4Impact-UMD/mount-vernon-trail)

[LinkedIn](https://www.linkedin.com/in/bhavesh-thapar/) · [Email](mailto:bthapar@terpmail.umd.edu)
