---
title: uflosc
subtitle: "One cloud on any hardware, from a single machine to a provider"  # quoted: a tagline may contain a colon; new-project refuses " and \
version: 0.1
status: Draft
---

> [!NOTE]
> Outline from falkoss/starterpack. Notes like this one and the section "Open points" stay in the Markdown only – the PDF
> leaves them out. Statements that are not verified yet are marked **OPEN**.

## 1. Summary

uflosc is planned as cloud software that runs on any hardware: a machine at home, a rack in a company, the servers of
a provider. It joins machines into one cloud with virtual machines, networks and DNS. Because everyone runs the same
free software, an environment can move from one cloud to another with its data.

This paper describes a plan. Nothing in it is built yet.

## 2. The problem

- **Moving is hard.** Each cloud has its own interfaces for machines, networks and rights. What is built for one has to
  be rebuilt for the next.
- **Own hardware stays alone.** A Mac mini, a PC and a rented server are three separate things to administer.
- **Running a cloud is a project of its own.** Software for it exists, but it is made for data centres first. **OPEN**:
  comparison with Incus, OpenNebula and OpenStack, with sources.

## 3. The idea

**The same cloud everywhere.** The environment is a description: machines, networks, DNS and rights are one desired
state. Every interface reads and changes that state, and an environment can be exported with its images and volumes.

**Compatible means tested.** A public conformance test decides what may call itself compatible with uflosc.

## 4. How it works

An agent on each machine compares the desired state with what runs there and closes the gap. A private network connects
the machines. The proposed parts, and what is still open, are in the
[concept](https://github.com/uflosc/uflosc/blob/main/docs/concept.md).

The first prototype joins two machines: a mini PC with an AMD processor, running a NixOS x86-64 virtual machine, and a
Mac with Apple Silicon, running NixOS and macOS arm64 virtual machines. The virtual machines run on omaflake.

## 5. Licences and governance

uflosc is free software under AGPL-3.0-or-later, published by falkOSS – everything included, no telemetry. There is one
edition: a provider runs the same software as everyone else.

## 6. The name

*uflosc* stands for **U**niversal **F**ree **L**ibre **O**pen **S**ource **C**loud, spoken “you-flosk”. *Universal* is
the promise: the same cloud on any hardware, so that moving from one provider to another stays easy. The command is
`ufl`.

## 7. Roadmap

1. **Prototype:** two machines, three virtual machines, one private network, one move with data.
2. **Move between clouds:** export an environment and import it into a separate installation.
3. **Designer:** the environment as a picture that can be edited.
4. **Providers:** isolation of untrusted customers, quotas, a conformance test.

The order is a proposal; there are no dates.

---

## Open points

- OPEN: check SECA before defining an interface of our own.
- OPEN: comparison with existing software, with sources.
- OPEN: storage and replication.
- OPEN: what Apple's licence terms allow for macOS guests.
