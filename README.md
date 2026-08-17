# ThinkPad Server: Hardware Validation and Full-Disk Encryption

Provisioning and hardening a repurposed laptop into the always-on backbone of a home lab: OS install with LUKS full-disk encryption, a hardware validation pass before it went into production, and a documented gap between what a project log claimed was done and what was actually running.

> **Home lab / educational project.** Real hostnames and IP addresses have been replaced with placeholders. Published to document server provisioning and hardening methodology, not to disclose any real environment.

## Table of Contents

1. [Overview](#1-overview)
2. [Install and Encryption](#2-install-and-encryption)
3. [Hardware Validation](#3-hardware-validation)
4. [The Thermal Finding](#4-the-thermal-finding)
5. [Status Labels vs. Live State](#5-status-labels-vs-live-state)
6. [Current Services](#6-current-services)
7. [Related Work](#7-related-work)
8. [Appendices](#8-appendices)

## 1. Overview

The host is a repurposed Lenovo ThinkPad T490 (i7-8665U, 16GB RAM nominal, 512GB SSD nominal), reused hardware rather than new, which is why it got a validation pass before anything else went on it. It now runs Ubuntu 26.04 LTS with LUKS full-disk encryption, Docker, and a set of self-hosted services, reachable on the LAN and over a Tailscale mesh VPN with zero internet-facing ports.

## 2. Install and Encryption

Ubuntu 26.04 LTS installed via Rufus 4.15p, GPT partitioning, UEFI boot, with LUKS full-disk encryption enabled at install time rather than bolted on after. Storage is LVM on top of the LUKS volume, roughly 466GB usable out of the 512GB nominal drive.

This isn't a paper control. The Atlas RMF Evidence Collector (a separate project in this portfolio) polls this host hourly and reports the actual `blkid` and `crypttab` state for the SC-28 control, not an assumption that encryption is still in place. See [Related Work](#7-related-work).

## 3. Hardware Validation

Before any service went into production, the drive and CPU were validated directly rather than assumed healthy because the hardware was reused, not new:

- **smartctl**: drive at 4% wear, zero reallocated or pending sectors, overall SMART status PASSED.
- **stress-ng**: full CPU stress test, 8 of 8 logical cores passed.
- **inxi -Fxz**: full hardware profile captured as a baseline record before deployment.
- **memtest86+**: run as part of the same validation pass.

Only after this passed did the system move on to service deployment.

## 4. The Thermal Finding

The stress test surfaced a real thermal problem: with the lid closed, the CPU peaked at 97°C under load, dropping fast once the lid was opened. A closed lid on a laptop being used as a server is exactly the condition that traps heat, and the test caught it before the machine was left running unattended in that state.

Fix: `HandleLidSwitch=ignore` set in the systemd logind configuration, so the machine keeps running normally with the lid closed instead of suspending, combined with running it lid-open where practical to manage the thermal load directly rather than relying on the OS setting alone.

## 5. Status Labels vs. Live State

An earlier project log marked the reverse-proxy phase (TLS termination in front of the web services) as complete. A services snapshot pulled directly from `docker ps` and `docker inspect` on 2026-08-14, [`evidence/services-snapshot.md`](evidence/services-snapshot.md), shows otherwise: every web service is still plain HTTP, no reverse proxy, no certificate in front of any of them.

The gap wasn't a lie, it was a status label that stopped being checked against reality after it was written. The fix going forward is the same discipline used throughout this portfolio's other projects: pull live state directly (`docker ps`, `blkid`, an actual API query) before reporting something as done, rather than trusting a status line written days or weeks earlier. A stray listening port discovered during this same period (something open that hadn't been intentionally configured) got the same treatment: investigated against the live system, not assumed benign because nothing in a log flagged it.

## 6. Current Services

Full sanitized snapshot: [`evidence/services-snapshot.md`](evidence/services-snapshot.md). Summary: a documentation wiki, a dashboard, a password manager, file sync/storage with its backing database, and a media server, all containerized, all reachable only on the LAN or over Tailscale, none port-forwarded to the internet.

## 7. Related Work

This is the same host tracked as an active agent in [wazuh-siem-deployment](https://github.com/jwkrick/wazuh-siem-deployment) and as the target of [atlas-rmf-evidence-collector](https://github.com/jwkrick/atlas-rmf-evidence-collector), which reports this host's LUKS status as part of its hourly NIST 800-53 evidence collection (control SC-28). This repository documents how the host got built and validated in the first place; those two document how it's monitored and continuously assessed afterward.

## 8. Appendices

- **Appendix A**: Sanitized services snapshot, captured live: [`evidence/services-snapshot.md`](evidence/services-snapshot.md)

---

*Provisioning and documentation by J. Krick, 2026. Home lab project, no production data.*
