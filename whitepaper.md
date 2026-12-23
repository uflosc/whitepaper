---
title: uflosc
subtitle: "One way to run every machine and every cloud"  # quoted: a tagline may contain a colon; new-project refuses " and \
version: 0.3
status: Draft
---

> [!NOTE]
> v0.3, 2026-12-23: sections 1 to 4 written with the maintainer's decisions of that day; sections 5 to 7 are still the
> outline of v0.1. Notes like this one and the section "Open points" stay in the Markdown only – the PDF leaves them
> out. Statements that are not verified yet are marked **OPEN**.

## 1. Summary

uflosc is free software for running machines, wherever they are: a server in a rack, a Mac mini on a shelf, a virtual
machine rented from a provider. It brings them under one management layer, with one interface and one description of
what should run.

A machine or a cloud can be connected in three ways:

- **Hypervisor** – uflosc is installed on the bare machine and runs virtual machines on it.
- **Agent** – a small program on a system that already exists, such as macOS or Linux, connects it to uflosc.
- **Adapter** – a translator to the interface of another cloud, such as IONOS, AWS, Google Cloud or Azure. Anyone can
  write one.

The management layer runs on one of these machines or apart from them. One dedicated server can be the whole cloud; so
can a small rented machine that manages the computers on a desk. The interface is the same in every case.

Because an environment is a description and not a series of clicks, it can be exported and set up somewhere else, if the
destination has what it needs. A move from one provider to another becomes a plan that can be read before it is carried
out.

All connections are to speak one open protocol, the **uflosc protocol**. Adapters make it useful before any provider
supports it; a provider that speaks it needs no adapter.

uflosc is at its beginning. A first management layer exists, with a visual designer and an agent for virtual machines; it
plans machines and networks but does not start them yet. The hypervisor, the adapters, moving and the protocol described
here are planned.

uflosc is published by falkOSS under the AGPL-3.0-or-later: one edition, everything included, no telemetry.

## 2. The problem

### 2.1 Every cloud is its own world

The large clouds offer much the same foundation: virtual machines, disks, networks, firewall rules. Each has its own
names for them, its own interface and its own model of rights. Whoever uses two providers learns two systems and keeps two
sets of tools. What was built for one has to be built again for the next.

### 2.2 Your own machines stay outside

Many people and organisations already have computers that could do the work: a PC under a desk, a Mac mini, a server in the
basement. They are managed one by one, by hand or with separate tools, and they do not appear next to the rented ones.
Whether something runs at home or at a provider should be a matter of cost, speed and trust. Often it is decided by which
tool can reach the machine.

### 2.3 Leaving is allowed, but still work

In the European Union, the law is on the side of customers who want to leave. Under the Data Act, contracts have to allow
switching to another provider or to one's own infrastructure, and from 12 January 2027 providers may not charge for the
switch [1].

The right to leave does not do the work of leaving. Providers of infrastructure have to take reasonable measures to help,
but the regulation does not require them to develop new technologies for it [1]. How narrow the technical path can be shows
in the documentation of Amazon's own export service: it cannot export a virtual machine with more than one disk or more
than one network interface, nor one created from an image of the AWS Marketplace [2]. Networks, firewall rules and names
have to be rebuilt at the destination as well.

## 3. The idea

**One way to run every machine and every cloud.** uflosc puts one description above all of them, and one management layer
that carries it out.

### 3.1 Three ways to connect

| | Hypervisor | Agent | Adapter |
|---|---|---|---|
| **What it is** | uflosc as the system of the machine | a program on an existing system | a translator to another cloud's interface |
| **For** | dedicated servers, mini PCs | a Mac mini, a Linux server, a virtual machine | IONOS, AWS, Google Cloud, Azure and others |
| **Needs** | the whole machine | the right to install a program | a key for the provider's interface |
| **Hardware** | planned: x86-64, arm64, RISC-V | what the system runs on | the provider's |

A machine with an agent can take one of two parts. It can be a **host** that runs virtual machines, as a Mac mini does with
[omaflake](https://omaflake.app), or it can be managed itself, as a rented virtual machine is. Macs join
through the agent. The hypervisor may follow on Apple silicon if Linux becomes ready for it there, which the Asahi Linux
project works on [4]; without that, it will not.

With an adapter, daily work at a provider moves into uflosc: creating, changing and removing machines, networks and disks.
The contract, the invoice and the account itself remain with the provider.

### 3.2 The management layer goes where you want

- **All in one:** one dedicated server runs the hypervisor and the management layer.
- **Apart:** the management layer runs on a small rented virtual machine, while the machines doing the work are virtual
  machines on a MacBook Pro at home, connected through an encrypted private network.
- **Across clouds:** one management layer holds a company's own servers and its accounts at two providers.

These are the same software with the same interface, so growing from the first to the last does not mean starting again.
If the management layer fails, the machines keep running; only changes have to wait.

### 3.3 A description, not a series of clicks

Machines, networks, disks and rules are written down as one desired state. The visual designer, the command line and the
API all change that same description, and uflosc brings reality in line with it.

Sometimes reality changes first, for example when someone edits a machine directly in a provider's console. uflosc then
**reports the difference and asks**: take the change into the description, or undo it. It does neither silently.

### 3.4 What every cloud has, and what only one has

Clouds are not the same, and hiding that would only move the surprise to the day of the move. The uflosc protocol
therefore sorts what it describes into three levels:

| Level | Examples | In a move |
|---|---|---|
| **Core** – every connection must support it | virtual machines, images, disks, private networks, firewall rules, SSH keys, export and import | moves along |
| **Optional** – described in one way, offered by some | DNS, public IP addresses, snapshots, load balancers, object storage, Kubernetes, GPUs, live migration | moves along if the destination offers it |
| **Not portable** – a provider's own | AWS Lambda, a provider's own database services | shown before the move |

Every connection states which functions it has, which processor architectures it runs and how much capacity is free. A user
can still choose something that is not portable. The point is to know it at that moment, not years later.

### 3.5 Moving as a plan

An export holds the description and the images and disks that belong to it, in common formats that can be read without
uflosc. Anything else would be a lock-in of our own.

An environment fits a destination when capacity, architecture and functions match. A machine built for x86-64, for example,
does not simply run on an arm64 host. uflosc is meant to check this first and then show a plan: what moves, what does not,
how long it takes and, where the provider's prices are known, what it costs.

To move from IONOS to AWS, both accounts are connected through their adapters. The first version of a move includes an
interruption: stop, copy, start, check, then point the names to the new place. The old environment stays until the new one
is confirmed. Public IP addresses usually do not move along, which is why names matter. Where a provider does not hand out a
disk through its interface, an agent inside the virtual machine copies the data.

### 3.6 An open protocol

The aim is a standard that cloud providers support themselves. Standards of this kind have a problem at the start: providers
wait for users, and users wait for providers. Adapters are the way around it, because uflosc is useful with the interfaces
that exist today.

**Compatible means tested.** A public conformance test decides what may call itself compatible with uflosc, for adapters and
providers alike, including falkOSS's own software.

There is related work. The Sovereign European Cloud API (SECA) is an open specification for managing cloud infrastructure,
sponsored by Aruba and IONOS and published under Apache 2.0 [3]. It names “keeping API control with founding members” as one
of its advantages [3]. uflosc plans to support SECA through an adapter, and with it the providers that implement it. A
protocol of our own remains necessary for what uflosc adds, such as machines of one's own, export and moving, and because a
standard for all providers should not be controlled by some of them.

The same has to hold for falkOSS. Changes to the uflosc protocol are to be discussed and decided in public, no provider is
to hold a majority over it, and it is not for sale. In the long run falkOSS aims for a foundation of its own, which would then
be the home of uflosc and its protocol. If there is an independent body that can protect them better, they can pass to it.

## 4. How it works

### 4.1 The parts

```
        designer · command line · API
                      |
               management layer
       description · journal · planning
       |              |              |
   hypervisor       agent         adapter
       |              |              |
      bare         existing       another
     metal          system         cloud
```

| Part | Task | State |
|---|---|---|
| **Management layer** | holds the description, plans, gives orders, asks people | a first version exists: it plans, but starts nothing yet |
| **Agent in a virtual machine** | makes the machine known and applies its settings | exists, for SSH keys |
| **Agent on a host** | runs virtual machines on an existing system | planned, first with omaflake |
| **Hypervisor** | is the system of a bare machine and runs virtual machines | planned |
| **Adapter** | translates between the uflosc protocol and a provider's interface | planned |

The management layer decides what should be; the connections know how it is done in their place. It does not need to know
whether a virtual machine runs on a mini PC or at a provider. It asks each connection what it can do and gives all of them
the same kind of order.

### 4.2 The description and its journal

A cloud is the sum of its changes. Every change – a new network, a larger disk, another host – is one signed entry in a
journal, and reading the journal from the start gives the current description. This answers who changed what and when, and
it makes a copy of the journal, together with the cloud's key, a complete backup of the description. The disks need backups
of their own.

What is and what should be are kept apart. The journal holds what should be. What is comes from the connections, which
report it regularly. If the two differ and uflosc did not cause it, it reports the difference and asks (section 3.3).

### 4.3 Connecting a machine

A machine joins with an **invite**, one line that is copied into it. This part exists for virtual machines, and hosts are to
join in the same way:

1. The management layer issues an invite. It names the cloud and holds a secret, works once and expires after an hour unless
   set otherwise.
2. The agent makes a key of its own and proves that it has the secret, without sending it.
3. From then on both sides sign every message, with a classical and a post-quantum signature together (Ed25519 and
   ML-DSA-65).

**The agent asks; it does not listen.** It opens the connection to the management layer, so a machine at home needs no open
port and no fixed address. The management layer has to be reachable for its machines, not the other way round.

**Orders are not commands.** An agent has code for a fixed list of tasks and applies the settings for them. There is no way
to send it an arbitrary command. This limits what somebody can do who gains control of the management layer, but it does not
make that harmless: whoever may set SSH keys can log in.

### 4.4 The hypervisor

On a bare machine uflosc is the system itself: installed from an image, it starts, joins a cloud or founds a new one, and
runs virtual machines. If it also carries the management layer, one server is a whole cloud, and further machines can join
it later.

On Linux the base for this exists: KVM, the virtualisation of the Linux kernel. The obvious candidate for the system around
it is NixOS, because it is itself built from a description. **OPEN:** the decision for NixOS, and how far KVM on RISC-V
hardware that can be bought today is ready for daily use.

### 4.5 Adapters

An adapter does three things: it states what the provider offers, reports what exists there, and carries out orders through
the provider's interface. It runs as a program of its own, apart from the management layer, with only the key for its own
provider. An error in one adapter then does not stop the others, and an adapter can be written in any language.

When an account is connected for the first time, uflosc only reads. It shows what is there, and the user chooses what
becomes part of the description. Everything else stays untouched. A company can therefore start with an account that has
grown over years, without rebuilding it.

### 4.6 The private network

Virtual machines of one environment should reach each other by name, wherever they run. The plan is an encrypted network
between the machines, built on WireGuard, with the virtual networks of the description on top. The management layer hands
out keys and addresses, but the traffic goes directly between the machines where possible. It continues when the management
layer is away.

Two cases need more than that. Machines behind home routers often cannot reach each other directly and need a relay, which
passes on encrypted data it cannot read. And a provider's own networks can be used within that provider, with a gateway to
the rest. **OPEN:** the relay, the gateway, and the way into the network for macOS guests.

### 4.7 A move, step by step

A company moves an environment of three virtual machines from IONOS to AWS:

1. **Connect.** Both accounts are connected. For planning, a key that can only read is enough, if the provider offers one.
2. **Compare.** uflosc checks what the environment needs against what the destination offers: architecture, sizes, functions,
   free capacity.
3. **Plan.** The plan lists what moves, what is replaced – a public IP address, for example – and what has no equivalent. It
   estimates the interruption and the cost. Nothing has been changed so far.
4. **Prepare.** After approval, networks, firewall rules and empty machines are created at the destination.
5. **Copy.** The machines are stopped and their disks copied through the provider's export. Where that is not possible, only the
   services in the machine are stopped, and an agent inside it copies the data. Checksums show that the copy is complete.
6. **Check.** The machines start at the destination. People, or tests they have written, confirm that everything works.
7. **Switch.** The names are pointed to the new addresses.
8. **Clean up.** The old environment stays, stopped, until someone confirms its removal.

Until step 7, going back means starting the old machines again. After it, new data exists only at the destination, and going
back is a move of its own. uflosc says so before the switch.

A move between a server in the basement and a provider follows the same steps, as does one between two of your own machines.
Shorter interruptions, by copying most of the data while the machines still run, are a later step.

### 4.8 Where it starts

The first prototype joins two machines: a mini PC with an AMD processor, running a NixOS x86-64 virtual machine, and a Mac
with Apple silicon, running NixOS and macOS arm64 virtual machines. The virtual machines run on
[omaflake](https://omaflake.app), which can already build, start, export and import them. More on the state of the work is in
the [concept](https://github.com/uflosc/uflosc/blob/main/docs/concept.md).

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

## Sources

1. Regulation (EU) 2023/2854 (Data Act), Articles 25, 29 and 30. <https://eur-lex.europa.eu/eli/reg/2023/2854/oj>, retrieved 2026-12-23.
2. Amazon Web Services, *VM Import/Export – Considerations for instance export*. <https://docs.aws.amazon.com/vm-import/latest/userguide/vmexport-limits.html>, retrieved 2026-12-23.
3. SECA – Sovereign European Cloud API, repository of the specification (README, licence). <https://github.com/eu-sovereign-cloud/spec>, retrieved 2026-12-23.
4. Asahi Linux, *Linux on Apple Silicon* and its feature support. <https://asahilinux.org>, retrieved 2026-12-23.

---

## Open points

- OPEN: which providers implement SECA; whether
  DNS, export and moving are really missing there (not found in the list of resources on 2026-12-23).
- OPEN: name and licences of the protocol's repository (proposed: `uflosc/protocol`, specification CC BY 4.0, SDK for
  adapters MIT).
- OPEN: sections 5 to 7 follow the outline of v0.1 and have to be brought in line with sections 1 to 4 (governance,
  roadmap); sections on security (keys of providers) and related work are missing.
- OPEN: comparison with existing software, with sources.
- OPEN: storage and replication.
- OPEN: what Apple's licence terms allow for macOS guests.
