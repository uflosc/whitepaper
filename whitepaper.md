---
title: uflosc
subtitle: "One way to run every machine and every cloud"  # quoted: a tagline may contain a colon; new-project refuses " and \
version: 0.10
status: Draft
---

> [!NOTE]
> v0.10, 2026-12-24: the network at home as a later goal (section 3.7, step 8 of the roadmap). Decided: the goal, that the
> cloud comes first, and that uflosc is the router itself, on NixOS. Proposed, to be confirmed: the rest of section 3.7.
> The state of hypervisor, agent on a host and networks is that of 2026-12-24; RISC-V is a requirement (decided 2026-12-24).
> v0.9, 2026-12-23: every section drafted, with the maintainer's decisions of that day. Notes like this one and the
> section "Open points" stay in the Markdown only – the PDF leaves them out. Statements that are not verified yet are
> marked **OPEN**.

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

The cloud comes first. Later the same description is to cover the network around the machines as well: router, separate
networks, sensors and cameras at home or in an office (section 3.7).

uflosc is at its beginning. A first management layer exists, with a visual designer. It makes and starts virtual machines, on a
hypervisor of its own or through an agent on an existing system, and connects them in private networks. This has been tried on
a few machines and is not ready for daily use. The adapters, moving and the protocol described here are planned.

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
| **Hardware** | x86-64 (runs); arm64 and RISC-V (required, in preparation) | what the system runs on | the provider's |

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

### 3.7 Later: the network at home

Whoever runs machines at home or in a small office also runs a network there: a router, Wi-Fi, a printer, cameras, sensors,
a heating control. Systems such as UniFi show how convenient it is to see all of it in one place. uflosc is to offer this too,
as free software and for devices of different makers. **This is a goal for later and none of it is built; the cloud comes
first.**

- **uflosc as the router.** A machine with uflosc connects the home to the internet and keeps its networks apart, for example
  one for people, one for guests and one for devices that should not reach the others. The system is the one the hypervisor uses,
  NixOS, so there is one interface and one way to update and to go back. It can run next to virtual machines or on a small computer
  of its own.
- **Wi-Fi and existing devices through adapters.** Access points with OpenWrt or from UniFi keep their own system. An adapter
  gives them the names, passwords and networks of the description.
- **Sensors through the agent.** A sensor on the pins of a Raspberry Pi, for example, is read by the agent there, and its values
  appear in the management layer. At first the agent only reads. Switching something is an order, and for orders the fixed list of
  tasks applies (section 4.3).
- **Smart home and cameras with what exists.** Programs such as Home Assistant and Frigate already know a great many devices. uflosc
  does not write them again; it runs them as virtual machines and keeps the devices in a network of their own.

In the protocol all of this belongs to the optional level (section 3.4): a cloud provider does not need to know what a sensor
is.

A home is also more private than a server. Pictures of cameras and values of sensors stay in the user's own installation, and
nothing in it needs a service of falkOSS. A router faces the internet directly, and a mistake in it exposes everything
behind it. uflosc should therefore first be used behind an existing router, and take its place only after an independent review.

**OPEN:** which small computers are suitable, the Raspberry Pi 5 among them; how long values of sensors are kept.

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
| **Management layer** | holds the description, plans, gives orders, asks people | a first version exists: it plans, and has machines made, started and stopped |
| **Agent in a virtual machine** | makes the machine known and applies its settings | exists, for SSH keys |
| **Agent on a host** | runs virtual machines on an existing system | a first version exists, with omaflake; tried on a Mac |
| **Hypervisor** | is the system of a bare machine and runs virtual machines | a first version runs on one mini PC (x86-64) |
| **Adapter** | translates between the uflosc protocol and a provider's interface | planned |

The management layer decides what should be; the connections know how it is done in their place. It does not need to know
whether a virtual machine runs on a mini PC or at a provider. It asks each connection what it can do and gives all of them
the same kind of order.

Management layer and agents are written in Rust and share code; on the hypervisor the same agent runs the virtual machines itself. Each
is a single program that needs no runtime environment and, so far, no database. This keeps an agent small enough for any machine and lets the
management layer run on a small rented one. It also lets uflosc use the signatures and the journal of kernoid, another falkOSS
project, directly.

### 4.2 The description and its journal

A cloud is the sum of its changes. Every change – a new network, a larger disk, another host – is one signed entry in a
journal, and reading the journal from the start gives the current description. This answers who changed what and when, and
it makes a copy of the journal, together with the cloud's key, a complete backup of the description. The disks need backups
of their own.

What is and what should be are kept apart. The journal holds what should be. What is comes from the connections, which
report it regularly. If the two differ and uflosc did not cause it, it reports the difference and asks (section 3.3).

### 4.3 Connecting a machine

A machine joins with an **invite**, one line that is copied into it. Virtual machines
and hosts join in the same way:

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

It is built on two things that exist: KVM, the virtualisation of the Linux kernel, and NixOS as the system around it. NixOS is
itself built from a description, as an environment in uflosc is: the whole system can be updated in one step and set back to
the state before. omaflake, which runs the virtual machines of the prototype, builds on it too. The goal is that
nobody needs to know NixOS to install uflosc: the installer asks a few questions, and everything else happens in uflosc.

A first version exists and runs on one mini PC with an AMD processor. It is installed from a stick, starts its virtual machines
again after a restart, and goes back to the system before if an update fails. To set it up today, a few lines of Nix are still
needed. Moving, backups and other hardware are missing.

**Three architectures are required: x86-64, arm64 and RISC-V.** They are at different points:

- **x86-64** runs on real hardware.
- **arm64** is supported by NixOS with images of its own [19]. The code of uflosc provides for it, but it has not been tried.
- **RISC-V** is in preparation. NixOS does not support it officially and counts it as experimental [20], so uflosc has to build and
  test more itself. Hardware that can do it is on sale: independent reports describe virtual machines with KVM on boards with
  the SpacemiT K3 [21]. In the official Linux kernel its support for PCIe, and with it for NVMe disks, was still in review in
  December 2026 [22].

**OPEN:** how far KVM on RISC-V hardware that can be bought today is ready for daily use.

### 4.5 Adapters

An adapter does three things: it states what the provider offers, reports what exists there, and carries out orders through
the provider's interface. It runs as a program of its own, apart from the management layer, with only the key for its own
provider. An error in one adapter then does not stop the others, and an adapter can be written in any language.

When an account is connected for the first time, uflosc only reads. It shows what is there, and the user chooses what
becomes part of the description. Everything else stays untouched. A company can therefore start with an account that has
grown over years, without rebuilding it.

### 4.6 The private network

Virtual machines of one environment should reach each other by name, wherever they run. Between hypervisors this exists: an
encrypted network between the hosts, built on WireGuard, with the virtual networks of the description on top. The management
layer hands out the addresses and the public keys, but the traffic goes directly between the hosts where possible. It continues when the management
layer is away. Machines on other systems, such as a Mac, are to follow.

Two cases need more than that. The first is machines behind home routers, which often cannot reach each other directly. They
need a machine in between. Today this is a gateway, a small rented machine of the same cloud that also takes web addresses and
names of DNS. The connections are encrypted to it and from it, so the gateway itself could read what it passes on. The aim is a
relay that cannot. Every installation of uflosc brings its own. There is no central relay at
falkOSS, so no installation depends on falkOSS, and falkOSS does not learn which machines talk to each other. Connections
through it stop when its machine is down; direct ones do not. Whoever runs
everything at home without an address that can be reached from outside needs a small rented machine for it.

The second case is a provider's own networks: they can be used within that provider, with a gateway to the rest. **OPEN:** the
technique of a relay that cannot read, the gateway to a provider's networks, and the way into the network for macOS guests.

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

## 5. Security

One place to manage everything is also one place to attack. Whoever takes over the management layer reaches every machine and
every provider connected to it. This section says how uflosc is meant to limit that, and where the limits are.

### 5.1 Keys of providers

Adapters do not exist yet. These are the rules they are to be built by:

- **As few rights as possible.** Every adapter states which rights it needs and for what, and brings a template for the
  provider's rights system. A key that can only read is enough to look around and to plan a move. If a provider offers only
  full access, uflosc says so before the key is entered.
- **Kept encrypted, never shown.** Keys of providers are encrypted where they are stored. They can be replaced but not read
  back, and they never appear in an export, in the journal or in the interface.
- **One adapter, one key.** An adapter runs as a program of its own, receives only the key of its own provider and may
  connect only to that provider.
- **Known adapters.** Anyone can write an adapter, so an installation has to be a deliberate choice: adapters are signed,
  their version is fixed, and an update that asks for more rights has to be approved again.

After a restart, the management layer can continue on its own or wait until somebody unlocks the keys. Continuing is the
default, because a cloud should not stand still at night. Where the hardware has a security chip (TPM), the keys are bound to
it, so that a copied disk is not enough to read them. Unlocking by hand is available for those who need more. In both cases
the machines keep running.

### 5.2 People

People sign in through kernoid, another falkOSS project, or on the computer the management layer runs on. Three roles exist
today: a **viewer** sees the cloud, an **operator** also changes networks and machines, and an **admin** also changes hosts
and decides which agents belong to it. Rights for single networks or environments are planned.

Also planned: some actions need a confirmation that names what will happen – deleting data, carrying out a move, and anything
above a cost limit. Teams can require a second person for them.

### 5.3 The journal as evidence

The entries of the journal are signed and linked to each other. A changed entry, or one missing in the middle, is noticed when
the journal is read. Two limits remain today:

- **All entries are signed with the key of the cloud.** The journal names the person who made a change, but it is the
  management layer that says so.
- **A shortened journal** looks like an older one. Noticing this needs a copy, or a signed state, kept somewhere else.

### 5.4 If the management layer is taken over

An attacker who controls the running management layer can do what it is allowed to do. Confirmations do not stop them, because
the same management layer asks for them. What limits the damage is outside it: narrow rights at the provider, agents that only
know a fixed list of tasks, and backups that the management layer cannot delete.

The goal goes further for the hypervisor and for agents on hosts: **they check approvals themselves.** People sign risky
actions with keys of their own, and a host deletes a disk only if it sees the signatures its rules ask for. A management layer
that has been taken over can then no longer order this alone. plektaro, the forge of falkOSS, follows the same idea for
deployments. For a provider's cloud this does not work in the same way, since the provider only checks its own key. The first
prototype does not include it. **OPEN:** how people keep these keys, and what happens when one is lost.

### 5.5 Who shares a machine

uflosc is at first for machines whose users trust each other: a household, an association, a company. A provider that rents to
strangers needs much more, such as strict separation of virtual machines, networks and storage, limits for each customer, and
quick updates when a flaw in the virtualisation becomes known. This is a goal, and until it has been built and independently
reviewed, uflosc should not be used for it.

### 5.6 What uflosc protects against, and what it does not

| Situation | Protection |
|---|---|
| Somebody reads or changes messages between agent and cloud | changes are noticed, since both sides sign (exists); against reading, TLS or the private network is needed |
| A lost or stolen invite | works once and expires (exists); an agent that should not be there can be put out |
| A broken or malicious adapter | reaches only its own provider, with the rights of its key (planned) |
| A stolen disk of the management layer | keys encrypted and bound to the hardware (planned); today the key of the cloud lies in a file that only its user can read |
| A management layer that has been taken over | damage limited, not prevented (section 5.4) |
| A provider that reads the machines it hosts | none by uflosc; whoever runs the hardware has to be trusted |
| Flaws in uflosc itself | a reporting address, tests and an independent review before the first stable version – **OPEN:** who pays for the review |

## 6. Related work

Much of what uflosc needs has been done before, separately and often well. This section says what exists, what uflosc learns
from it and where it differs. It rests on the projects' own documentation, read on 2026-12-23.

| Project | What it is | In relation to uflosc |
|---|---|---|
| **Proxmox VE**, with Proxmox Datacenter Manager | a complete platform for virtual machines and containers on one's own servers; Datacenter Manager oversees several Proxmox installations [5][6] | the measure for the hypervisor: easy to install, everything in one place. It manages Proxmox systems, not the clouds of other providers. On arm64 it is officially supported on two NVIDIA platforms, elsewhere best effort [15] |
| **Incus** | a manager for system containers and virtual machines, from one machine to a cluster, under Apache 2.0 [7] | a model for a small, clear interface, and for many architectures. It also runs on RISC-V, but its documentation does not list RISC-V among the hosts for virtual machines [16]. Its server needs Linux [8] |
| **OpenNebula** | a platform for private clouds that can extend to providers such as AWS and Scaleway [9] | the closest among the classic private clouds; it extends an OpenNebula cloud onto rented machines |
| **OpenStack** | a cloud operating system for the resources of a whole data centre [10] | made for large installations; planned to be reached through an adapter |
| **OpenTofu** | describes infrastructure at many providers in text files and shows a plan before it changes anything [11] | the plan before the change is an idea uflosc takes over. The descriptions use each provider's own kinds of resources |
| **Crossplane** | a framework, based on Kubernetes, for building control planes; it corrects differences from the desired state by itself [12] | the desired state as the centre. uflosc asks before it corrects, and needs no Kubernetes |
| **Cloudpods** | “a cloud on clouds”: one interface for its own KVM machines, bare metal, VMware, Proxmox VE and many public clouds, under Apache 2.0 [13] | the closest to uflosc, see below |
| **SECA** | a specification for the interfaces of European clouds [3] | see section 3.6 |

### 6.1 The closest: Cloudpods

Cloudpods already does a good part of what section 3 describes. It manages one's own servers and accounts at AWS, Azure,
Google Cloud and many other providers, hides their differences and offers one interface for all of them [13]. This shows that
the approach works, and it would be wrong to present it as new.

In the number of providers and services Cloudpods is far ahead, and uflosc does not try to catch up there. It differs in where
it begins and in what the description of Cloudpods does not name:

- **Europe first.** The public clouds Cloudpods lists are the large American ones and many Chinese ones, but none from Europe
  [13]. uflosc begins with IONOS, a European provider, and European law gives customers the right to switch that uflosc is meant
  to make practical (section 2.3).
- **A small foundation.** Cloudpods runs in Kubernetes [17], and its installer asks for at least four processor cores and 8 GB
  of memory [18]. The management layer of uflosc is one program.
- **An open protocol with a conformance test**, which providers can support themselves, instead of one program that knows all
  the others.
- **Moving as a central function**, with a check, a plan and a way back.
- **Machines that keep their own system**, such as a Mac mini with an agent.
- **Approvals that hosts check themselves** (section 5.4).

**OPEN:** a trial of Cloudpods, to confirm these differences in use, and whether its
library for other clouds, CloudMux, can help in building adapters.

### 6.2 What happens when the owner changes

Mist was another open platform for many clouds, with a free community edition and a paid enterprise edition. In December 2023
Dell Technologies acquired the company behind it. Since then, according to the project itself, the enterprise edition is no
longer available and the community edition has not been maintained, apart from some security fixes by the community [14].

The code stayed free, but the work on it stopped. This is why the home of uflosc matters as much as its licence: one edition,
an owner that does not sell it, and a protocol that others can carry on (sections 3.6 and 7).

## 7. Licences and governance

| What | Licence |
|---|---|
| uflosc: management layer, agents, hypervisor | AGPL-3.0-or-later |
| Specification of the uflosc protocol, this paper | CC BY 4.0 |
| Kit for writing adapters, conformance test (planned) | MIT |

The AGPL keeps the software free, also when somebody offers it as a service: whoever changes uflosc and lets others use it
over a network has to offer them the changed source. The protocol is deliberately more open. A provider can support it, and
anyone can write an adapter, under a licence of their own choice.

uflosc is published by falkOSS, a non-profit company in formation in Falkensee near Berlin. Its rules apply here as well:

- **One edition.** Everything is included, for a household as for a provider. Money is earned with work, such as operation,
  support and development, never with unlocking functions.
- **No telemetry.** uflosc connects only where it is technically necessary or where its users ask it to.
- **In the open.** Plans, reviews and decisions about the software and the protocol are public. Contributions are signed off
  under the Developer Certificate of Origin; there is no contributor agreement that hands over rights.

The name uflosc is not covered by these licences. Anyone may use, change and share the software, but “compatible with uflosc”
is to be said only of what passes the conformance test. How the protocol is protected from the interests of single owners,
falkOSS included, is described in section 3.6.

## 8. The name

*uflosc* stands for **U**niversal **F**ree **L**ibre **O**pen **S**ource **C**loud, spoken “you-flosk”. *Universal* is
the promise: the same cloud on any hardware, so that moving from one provider to another stays easy. The command is
`ufl`.

## 9. Roadmap

The first user of uflosc is falkOSS itself. The first goal is that falkOSS runs its own cloud with it, on its own machines;
after that, together with IONOS.

1. **Prototype.** Two machines with omaflake and an agent on each host, three virtual machines, one private network, one move
   with data.
2. **Hypervisor.** uflosc runs directly on a server, with the management layer on the same machine if wanted: first x86-64,
   then arm64 and RISC-V. All three are required; RISC-V is prepared in emulation until suitable hardware is ready. Begun: it runs
   on one x86-64 machine.
3. **falkOSS runs on it.** The services of falkOSS move to its own uflosc cloud, one after the other, beginning with those that
   may fail. Backups and a tested way back come first.
4. **IONOS.** The first adapter: at first it only reads, then it manages. falkOSS's own machines and its account at IONOS
   become one cloud.
5. **Moving.** Environments move between own hardware and IONOS in both directions, with a check, a plan and a way back.
6. **Protocol 1.0.** A second adapter, for another European provider or for SECA, shows whether the protocol holds beyond one cloud. Then
   it is fixed, together with its conformance test.
7. **Providers.** Separation of customers who do not trust each other, limits for each of them, and an independent review.
8. **The network at home.** uflosc as a router with separate networks, then sensors, Wi-Fi through adapters, smart home and cameras
   (section 3.7). Separate networks and firewall rules come earlier, because the cloud needs them too.

The protocol grows from the first step on and is published as a draft along the way. Step 3 decides whether uflosc is good
enough: software that falkOSS does not trust with its own services is not ready for others. There are no dates.

## Sources

1. Regulation (EU) 2023/2854 (Data Act), Articles 25, 29 and 30. <https://eur-lex.europa.eu/eli/reg/2023/2854/oj>, retrieved 2026-12-23.
2. Amazon Web Services, *VM Import/Export – Considerations for instance export*. <https://docs.aws.amazon.com/vm-import/latest/userguide/vmexport-limits.html>, retrieved 2026-12-23.
3. SECA – Sovereign European Cloud API, repository of the specification (README, licence). <https://github.com/eu-sovereign-cloud/spec>, retrieved 2026-12-23.
4. Asahi Linux, *Linux on Apple Silicon* and its feature support. <https://asahilinux.org>, retrieved 2026-12-23.
5. Proxmox, *Proxmox Virtual Environment – Overview*. <https://www.proxmox.com/en/products/proxmox-virtual-environment/overview>, retrieved 2026-12-23.
6. Proxmox, *Proxmox Datacenter Manager – Introduction*. <https://pdm.proxmox.com/docs/introduction.html>, retrieved 2026-12-23.
7. Incus, repository (README). <https://github.com/lxc/incus>, retrieved 2026-12-23.
8. Incus documentation, *Requirements*. <https://linuxcontainers.org/incus/docs/main/requirements/>, retrieved 2026-12-23.
9. OpenNebula, *Discover OpenNebula*. <https://opennebula.io/discover/>, retrieved 2026-12-23.
10. OpenStack, *Software*. <https://www.openstack.org/software/>, retrieved 2026-12-23.
11. OpenTofu, *Getting started*. <https://opentofu.org/docs/intro/>, retrieved 2026-12-23.
12. Crossplane, *What's Crossplane?*. <https://docs.crossplane.io/latest/whats-crossplane/>, retrieved 2026-12-23.
13. Cloudpods, repository (README, licence). <https://github.com/yunionio/cloudpods>, retrieved 2026-12-23.
14. Mist Community Edition, repository (README). <https://github.com/mistio/mist-ce>, retrieved 2026-12-23.
15. Proxmox VE Administration Guide, *Installing Proxmox VE*. <https://pve.proxmox.com/pve-docs/chapter-pve-installation.html>, retrieved 2026-12-23.
16. Incus documentation, *Architectures*. <https://linuxcontainers.org/incus/docs/main/architectures/>, retrieved 2026-12-23.
17. Cloudpods, website. <https://www.cloudpods.org/en>, retrieved 2026-12-23.
18. Cloudpods, *ocboot*, repository of the installer (README, in Chinese). <https://github.com/yunionio/ocboot>, retrieved 2026-12-23.
19. NixOS, *Download*. <https://nixos.org/download/>, retrieved 2026-12-23.
20. NixOS Wiki, *RISC-V*. <https://wiki.nixos.org/wiki/RISC-V>, retrieved 2026-12-23.
21. Open RISC-V, *KVM on the SpacemiT K3 Reaches Stock Distros*. <https://open-riscv.com/blog/kvm-stock-distros-spacemit-k3-ubuntu-fedora.html>, retrieved 2026-12-24.
22. SpacemiT, *Upstream Status*, wiki of its Linux repository. <https://github.com/spacemit-com/linux/wiki>, retrieved 2026-12-24.

---

## Open points

- OPEN: which providers implement SECA; whether DNS, export and moving are really missing there (not found in the list of
  resources on 2026-12-23).
- OPEN: name and licences of the protocol's repository (proposed: `uflosc/protocol`, specification CC BY 4.0, SDK for
  adapters MIT).
- OPEN: try Cloudpods; the licence of CloudMux.
- OPEN: storage and replication.
- OPEN: the network at home (section 3.7): confirm the proposal; KVM and the pins of a Raspberry Pi 5 under NixOS; place in the
  roadmap.
- OPEN: what Apple's licence terms allow for macOS guests.
