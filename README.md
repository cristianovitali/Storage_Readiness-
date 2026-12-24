# Storage_Readiness-

## Project status — December 2026

Storage Readiness is a vendor-neutral, event-driven framework for storage availability, dependency management and automated recovery. An experimental implementation is being evaluated in a home lab. NFS and selective iSCSI connection recovery, standalone iSCSI target support and automatic event processing have been validated in the pilot. Coexistence with native recovery has been observed; exclusive attribution of automatic iSCSI reconnection was not established. Workload startup integration and full cold-start validation remain pending. The framework is designed not to interrupt running workloads or replace native HA authority.

A separate research track will investigate native Proxmox VE APIs as an alternative to SSH, with future platform-specific adapters considered only after the reference implementation is validated. The working lab deployment remains unchanged.

Source code, detailed protocol documentation and licensing terms are not yet published. No software license is granted by this project-status notice.
