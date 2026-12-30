---
title: uflosc
subtitle: "One way to run every machine and every cloud"  # quoted: a tagline may contain a colon; new-project refuses " and \
version: 0.12
status: Draft
---

> [!NOTE]
> Written anew on 2026-12-30 after the whitepaper rule of falkoss/starterpack (docs/practices.md, "The whitepaper"): why
> and where to, not how far. The former version (0.10) is in this repository's history; what it said about the design, the
> security and the plan is in the main repository (docs/concept.md, docs/design.md, docs/roadmap.md). Notes like this one
> and the section "Open points" stay in the Markdown only – the PDF leaves them out. Statements that are not verified yet
> are marked **OPEN**.

*This paper says why uflosc exists and what it wants to become. What it can do today is in the
[main repository](https://github.com/uflosc/uflosc).*

## 1. The problem

A town keeps its registers, a clinic its appointments, a school its timetable, a bakery its orders, a family its photos.
Not long ago these things lay on a computer somewhere in the building, or in a cabinet. Today they are often in "the
cloud", which is a friendly word for computers that belong to somebody else.

There are good reasons for that. Nobody has to replace a broken disk at night. A new machine is there in a minute and
gone again when it is no longer needed. Hardly anybody wants to go back to the server in the broom cupboard, and nobody
should have to.

But along with the work, something else was handed over: the decision. Four questions make it visible.

- **Could you leave?** Suppose the price doubles, or the provider drops the service you depend on. How long would it
  take to be somewhere else, and would everything still work there?
- **Who can reach what is yours?** Not according to the brochure, but according to the law that the provider has to
  obey.
- **What happens when they have a bad day?** One mistake in one place can reach a great many people who have never heard
  of each other.
- **What about the computers you already have?** The one under the desk may well be faster than what one rents, and
  it is paid for. Why does it take no part?

### Leaving is allowed, and still hard

The large clouds offer much the same foundation: machines, disks, networks, rules for who may talk to whom. Each has its
own names for these things, its own controls and its own idea of rights. What was built in one has to be built again in
the next. That is nobody's conspiracy. It is simply not in any single provider's interest to change it.

How narrow the exit can be shows in small print. Amazon has a service of its own for taking a virtual machine out of
its cloud. According to its documentation it exports no machine that runs Windows, none whose disks are encrypted, and
none that was made from an image of Amazon's marketplace [1]. And a machine alone is not yet a home. The networks, the
rules, the names and the backups have to be rebuilt at the destination by hand.

So people stay. Not because they are content, but because leaving would be a project, and there is always a more urgent
one.

### Somebody else's law

Three American companies hold about 70 percent of the European cloud market. The share of European providers had fallen
from 29 percent in 2017 to 15 percent in 2022 and has stayed there, although their revenue more than tripled between
2017 and 2024 [2].

American law obliges a provider to hand over data in its possession when ordered to in due form, "regardless of whether"
it is stored inside or outside the United States [3]. In June 2025, a committee of the French Senate asked a legal
representative of Microsoft France whether they could guarantee that data of French public bodies would never be passed
on to the American government without the consent of the French authorities. They could not guarantee it under oath.
They added that such a case had never occurred, that unfounded requests are refused, and that formally correct ones have
to be followed [4].

That is an honest answer, and it describes the situation better than any slogan. The question is not whether an American
company is trustworthy. The question is whether a continent, a town or a doctor wants to depend on a decision that is
made elsewhere, under laws they have no vote on. The same question would arise with a provider from any other country.

### Many eggs, few baskets

On 19 October 2025, two automatic processes in one of Amazon's regions got in each other's way, and the address of a
central service vanished from the directory. It took more than fourteen hours until everything there worked again.
Machines could not be started, sign-ins and other services failed along with it [5]. Systems of this size fail now and
then, however good the people are who run them. What makes it a problem for society is how much depends on the same few places, and how
few people have a second one prepared.

A computer on one's own shelf fails too, and probably more often. The answer to a large basket is not a small one. It
is being able to have two.

## 2. How it came to this

The dream is older than the internet. In 1961, at the hundredth anniversary of the Massachusetts Institute of
Technology, the computer scientist John McCarthy said that computing "may someday be organized as a public utility"
[6]. He compared it with the telephone network. Electricity is a good picture, too: it comes out of the wall, one pays
for what one uses, and one does not need a power station in the garden.

Forty-five years later it came true. In 2006 Amazon began to rent out storage and computers over the internet [7]. A
student could suddenly use the same technology as a corporation. It is hard to overstate how much was built because of
that.

One part of the comparison was lost on the way, however. With electricity, the socket is the same throughout a
country. Whoever changes the supplier does not have to rewire the house and buy new lamps. The cloud became a utility
without a common socket.

There have been attempts to change this:

- **Building it oneself, together.** In 2010 NASA and the provider Rackspace started OpenStack, free software for
  running a whole cloud [8]. It is made for the resources of a whole data centre. For a school or a workshop that is a
  size too big.
- **Speaking the language of the leader.** Eucalyptus rebuilt Amazon's interface as free software, so that the same
  tools would work in one's own house. The company behind it was bought in 2014, and its successor stopped development
  in 2017 [9].
- **Packing everything the same way.** In 2014 Google released Kubernetes as free software [10]. It runs programs in
  containers, in the same way at almost every provider, and comes closest to a common socket so far. But it begins one
  floor higher. It takes for granted the machines, networks and disks underneath, and that somebody has the time to
  learn and look after it.
- **Making a law.** In the European Union, the Data Act has applied since September 2025 [11]. Contracts have to allow a
  change of provider, and from 12 January 2027 no charges may be made for it [12]. But the law gives the right and not
  the means: providers have to support a move with reasonable measures, but need not develop new technology for it [13].
  In June 2026 the European Commission proposed a further law, with graded requirements for how independent a cloud for
  public bodies has to be [14].

The will is there, then, and part of the law as well. What is missing is a tool that turns the right to leave into
something one can do on a Tuesday afternoon.

## 3. What there is today

A great deal of what is needed exists, separately and often done very well.

**The large clouds** are reliable, offer hundreds of services, and are run by people who know their trade. Whoever needs
computing power on five continents tomorrow will find it there. uflosc does not want to talk anyone out of them. It
wants to make them a choice that can be reversed.

**They reach out themselves**, too. With Azure Arc, Microsoft lets people manage servers in their own building, or at
another provider, from within Azure [15]. The convenience is real. But the machines come under the roof of one
provider, and whoever wants to leave it has one more thing to untie.

**Proxmox VE** is, for many, the first step to machines of their own: open-source software that joins virtual machines,
containers, storage and networks in one interface [16]. It sets the standard for how simple this can be. Its Datacenter
Manager oversees many installations at once, as long as they are Proxmox [17]; accounts at other providers are not among
what it manages. The packages recommended for serious use come with a paid subscription, while the documentation advises
against the free ones on production servers [18].

**Incus** manages containers and virtual machines, from a single computer to a full rack, with one clear interface, and
is carried on by its community [19]. It looks after what runs on its own machines.

**OpenStack** and **OpenNebula** build private clouds. OpenStack calls itself an operating system for large pools of
resources [20], and its own guide makes plain that even the smallest installation, two computers, is meant for learning
and not for operation [21]. OpenNebula can extend a cloud to rented machines at providers such as AWS and Scaleway [22].
Both are made for organisations that run a cloud as a task of its own.

**OpenTofu** describes machines at almost any provider in text files and shows a plan before it changes anything [23].
That is one of the best ideas in this field, and uflosc takes it over. But the text speaks each provider's language. A
description written for one cloud does not fit the next. **Crossplane** goes in a similar direction and corrects
deviations by itself; it is built on Kubernetes, a system one has to master first [24].

**Cloudpods** comes closest. "A cloud on clouds" is what it calls itself: one interface for one's own machines and for a
long list of public clouds, as free software [25]. It proves that the approach works. The clouds it lists are mainly
American and Chinese; no European provider is among them [25]. It needs Kubernetes underneath [26] and a computer with
at least four cores and 8 GB of memory [27], and it is itself the bridge between the clouds, rather than a language that
providers could learn to speak.

**SECA**, the Sovereign European Cloud API, is meant to be that language. It is an open description of how clouds are
controlled, sponsored by the European providers Aruba and IONOS [28]. That is good news, and uflosc wants to understand
it. It speaks to providers. The computer under the desk does not appear in it, nor does the family or the association
that wants to run something itself.

Each of them holds a piece. What we have not found is all of it together: small enough for a shelf, open to the
machines one has and to the providers one rents from, European ones included, and made so that moving is an everyday
matter.

### What happens when the owner changes

There is one more lesson, and it is not about technology.

*Mist* was an open platform for many clouds. In December 2023 Dell bought the company. According to the project itself,
the paid edition has since been discontinued and the free one has not been maintained, apart from a few security fixes
from the community [29]. *Terraform*, a widely used tool for describing infrastructure, received a licence in August
2023 that is no longer free; the community had to carry it on under a new name, as OpenTofu [30]. *VMware*, for many
years the foundation of company data centres, went to Broadcom. An association of European cloud providers speaks of
price increases for its members of 800 to 1,500 percent; Broadcom firmly rejects the accusations [31].

Whoever chooses a foundation for their machines therefore does not only choose software. They choose who will own it in
ten years.

## 4. The idea

**One way to run every machine and every cloud.** uflosc puts one description above all of them and carries it out,
wherever the machines are.

A description is something simple: *three machines, this large, in one network, only this door open to the outside, with
these names.* It says what should be and not which buttons to press. An architect's plan does the same, and the house
can be built from it by any good builder.

Everything else follows from that. If the plan is yours and does not belong to the provider, then the place becomes a
detail that can be changed.

### Every machine may join

There are three ways in, because there are three kinds of machines:

- **An empty computer** gets uflosc as its system. A single machine is then already a complete small cloud. uflosc
  does not build this system from nothing. It rests on the virtualisation of Linux and on NixOS, a system that is
  itself made from a description. The whole system can therefore be renewed in one step, and set back to the state
  before.
- **A computer that has a system already**, such as a Mac on a shelf or a server that is in use, gets a small helper
  that connects it.
- **A cloud that belongs to someone else** is reached through an interpreter that translates the common description into
  its language. Anyone can write such an interpreter.

To those who use it, all three look the same. The machine in the basement stands beside the rented one, and where
something runs becomes a question of cost, speed and trust. Whether it is an ordinary PC, an energy-saving ARM board or
a computer with the open RISC-V architecture should not matter either.

### Moving is a plan one can read

Moving is the touchstone. Whoever can leave at any time is a guest and not a captive, even if they stay for twenty
years. That is why moving is not an additional function in uflosc, but the centre.

A move begins with a comparison: what does this environment need, and what does the new place offer? The answer is a
plan in plain words. This moves along. This is replaced. This does not exist there. It takes about this long and costs
about this much. Only when a person has agreed does anything happen, and the old place stays as it was until the new
one has proven itself. There is an interruption, and there is a point after which new data exists only at the new
place. From then on, going back is a move of its own. uflosc says so before that point, not after it.

This includes an uncomfortable honesty. Clouds are not all the same, and some of their services exist only once. uflosc
does not want to forbid them or hide them. It wants to say at the moment of choosing: *this you will not be able to take
along.*

### A language that belongs to everybody

Interpreters are a beginning. The aim is a common language that providers speak themselves: the socket that was missing.
Standards of this kind often fail because providers wait for customers and customers wait for providers. Interpreters
break the circle, since uflosc is useful even if no provider lifts a finger.

What may call itself compatible is to be decided by a public test and not by a friendship, and the test applies to
falkOSS's own software, too. Changes are discussed in public, and no provider is to have a majority, falkOSS included.

### One layer, not everything

In everyday speech, “cloud” means two things: the machines, and what people do on them. uflosc takes care of the
first, of machines, networks, disks and names. A mail server or a calendar is, to uflosc, something that runs on a
machine.

For the rest there are neighbours, published by falkOSS as well, and it is clear which stands on which:

- **[kernoid](https://kernoid.org) runs on top.** It is the foundation for what concerns people: accounts, mail,
  calendars and files. uflosc can provide the machines for it. The machines do not need it in order to run. People can
  sign in to uflosc with their kernoid account, and if kernoid is ever down, uflosc can still be operated at the
  computer it runs on.
- **[plektaro](https://plektaro.org) runs on top as well.** It is a home for source code and for other works that
  several people create.
- **[omaflake](https://omaflake.app) stands beside it.** It runs virtual machines on the computer one has at hand, a
  Mac included, and needs no uflosc for that. Where uflosc is present, it can include these machines. They are then a
  third source, beside its own system on bare hardware and the machines rented from a provider. plektaro is meant to
  use omaflake directly, too, for the machines that do its automated work.

They are meant to fit together without being welded together. Whoever wants different mail runs different mail.

### Ask, do not surprise

A tool that controls every machine is powerful, and therefore it has to behave well:

- **It reports and asks.** If reality differs from the plan because someone changed something by hand, uflosc says so
  and asks which of the two is right. It does not silently "repair" anything.
- **It remembers.** Every change is kept, with who and when. The history of a cloud is also its explanation.
- **It keeps out of the way.** If the control centre fails, the machines continue to run. If one interpreter is faulty,
  the others are not affected.
- **It limits itself.** One place from which everything can be controlled is also one place to attack. The helpers on
  the machines therefore know only a fixed list of tasks and do not carry out arbitrary commands. For dangerous steps,
  such as deleting data, the machines are meant to check for themselves whether the right people have signed. Then
  even a control centre that has been taken over cannot order it alone. With a rented cloud this does not work,
  because the provider checks only its own key. There, narrow rights and backups out of reach have to limit the
  damage.

What uflosc cannot do should be said as well. Whoever owns the hardware can, in the end, look inside. No software
changes that; it can only make it easy to choose hardware whose owner one trusts, one's own included.

## 5. The vision

A small association rents next to nothing. On a shelf in the club room there is a quiet little computer that does not
need more power than a lamp. On it runs what the association needs: the web site, the mail, the calendar, the photos
of the summer party. Only the front door stands elsewhere, a tiny rented machine through which the internet finds its
way in. It passes everything on and cannot read it. One evening the computer was set up from a stick, by someone who
is no expert. A copy lies, encrypted, with a friendly association in the next town, and theirs lies here.

The association grows, and the shelf becomes too small. Someone opens the plan, chooses a provider in the region, reads
what will happen, and agrees. The next morning everything is there. No member has noticed anything, except that it has
become faster. Two years later the provider raises its prices, and it goes on to the next one, or back to the shelf. No
consultant was needed for it.

In a clinic, the patients' files are on machines in its own basement, and in the same picture beside them are rented
ones for the public web site. Those who look after them learned one way of doing things. When they move to another
hospital, they can start on the first day.

A small software workshop has a Mac on a shelf, a server in the cellar and a few rented machines. All of them are in
one picture. When somebody proposes a change, a fresh machine appears on whichever of them suits, tests the change and
disappears again. Nobody asks any more whose computer it was.

A municipal utility has room in its building and good fibre lines. It offers cloud to the businesses in town, with the
same software as the club, every function included. It does not have to invent an interface or to lure anyone into a
cage, because its customers can come from anywhere and go anywhere. It competes with what it is good at: being near,
answering the telephone, using the waste heat for the swimming pool. There are hundreds like it, large and small, from
many countries. If one has a bad day, others are there.

A minister who is asked whether the state could go on working if a contract ended tomorrow does not need to have a study
written. The move was rehearsed in the spring.

And at home, one day, the same plan covers what surrounds the machines: a router that keeps guests, family and the
talkative television apart from each other, the heating, the camera at the front door whose pictures stay in the house.

That is the aim: **a cloud that belongs to those who use it, in which staying is a decision and never a trap.** Not one
more large provider, and not Europe's answer to a corporation, but a common way in which thousands of places, from the
shelf to the data centre, can work together and replace one another.

### Why it begins in Europe

uflosc begins in Europe because the need is easy to see here, because the law gives people the right to switch, and
because there are many good smaller providers who gain from a common language. It should not end there. Whoever wants
independence for themselves has no reason to deny it to others. A school in Nairobi and a cooperative in Oregon have the
same questions, and they will find the same software, without having to ask anybody.

## 6. Why free and open

Software that promises independence and makes people dependent on itself would be a bad joke. Whoever builds their
machines on uflosc must be able to keep running it, change it and pass it on, even if those who make it stop, go astray
or are bought. Whatever uflosc exports must be readable without uflosc. The way out has to apply to us first.

uflosc is therefore published by falkOSS under AGPL-3.0-or-later. Whoever improves it and offers it to others as a
service has to share the improvements. The common language is meant to be freer still: its description under CC BY 4.0
and the tools for interpreters under MIT, so that any provider can take part, with whatever licence they use themselves.

There is one edition. The household and the provider with ten thousand customers get the same, with every function.
Anybody may earn money with it, by operating, helping and building, and not by unlocking something that is already
there. There is no telemetry, since a tool with a view into every machine has no business telling anybody about it.

A free licence alone does not suffice, as the example of Mist shows: the code remained free, and the work on it
stopped. It also depends on who looks after it. [falkOSS](https://falkoss.org) is being founded to work for the common
good and measures itself against its [manifesto](https://github.com/falkoss/manifesto). In the long run it is to
belong to a foundation, which has no owners who could sell it. And should there be an independent body one day that
can protect the common language better, the language can pass to it.

And because so much would depend on it, trust has to be earned before it is asked for. A cloud for strangers who share a
machine, a router that stands between a home and the internet: such things belong into use only after independent
experts have examined them.

## 7. The name

*uflosc* stands for **U**niversal **F**ree **L**ibre **O**pen **S**ource **C**loud, spoken “you-flosk”. *Universal* is
the promise: the same cloud on any hardware, so that moving from one provider to another stays easy. The command is
`ufl`.

*Free* and *libre* are there together on purpose. In English, “free” can also mean that something costs nothing.
“Libre” leaves no doubt that freedom is meant.

The mark is a U, spoken like “you”: it is your own cloud. It is related to the signs of container software, such as
Docker's whale [32], which carries its boxes on its back. Here the boxes are not carried but held. The U closes around
them like a hand, and like a horseshoe, which is said to bring luck. It shelters more than boxes, too: above are the
virtual machines and containers, and below them the hardware itself, on which uflosc can be the system.

## Sources

Web pages retrieved on 2026-12-30.

[1] Amazon Web Services, *VM Import/Export – Considerations for instance export*,
<https://docs.aws.amazon.com/vm-import/latest/userguide/vmexport-limits.html>, and *for image export*,
<https://docs.aws.amazon.com/vm-import/latest/userguide/limits-image-export.html>

[2] Synergy Research Group, *European Cloud Providers' Local Market Share Now Holds Steady at 15%*, 24 July 2025.
<https://www.srgresearch.com/articles/european-cloud-providers-local-market-share-now-holds-steady-at-15>

[3] United States Code, title 18, section 2713 (from the CLOUD Act). <https://www.law.cornell.edu/uscode/text/18/2713>

[4] heise online on the hearing of 10 June 2025, 21 July 2025. <https://heise.de/-10494789>

[5] Amazon Web Services, summary of the disruption in the region us-east-1 on 19 and 20 October 2025.
<https://aws.amazon.com/message/101925/>

[6] Multicians, *Project MAC*. <https://multicians.org/project-mac.html>

[7] Amazon Web Services, *Our Origins*. <https://aws.amazon.com/about-aws/our-origins/>

[8] Wikipedia, *OpenStack*. <https://en.wikipedia.org/wiki/OpenStack>

[9] Wikipedia, *Eucalyptus (software)*. <https://en.wikipedia.org/wiki/Eucalyptus_(software)>

[10] Kubernetes, documentation, overview. <https://kubernetes.io/docs/concepts/overview/>

[11] European Commission, *Data Act*. <https://digital-strategy.ec.europa.eu/en/policies/data-act>

[12] European Commission, *Data Act explained*.
<https://digital-strategy.ec.europa.eu/en/factpages/data-act-explained>

[13] Regulation (EU) 2023/2854 (Data Act), Article 30, in the reprint at
<https://www.eu-data-act.com/Data_Act_Article_30.html>

[14] Lawfare, *The EU Cloud and AI Development Act*, 2026.
<https://www.lawfaremedia.org/article/the-eu-cloud-and-ai-development-act>

[15] Microsoft, *Azure Arc overview*. <https://learn.microsoft.com/en-us/azure/azure-arc/overview>

[16] Proxmox, *Proxmox Virtual Environment – Overview*.
<https://www.proxmox.com/en/products/proxmox-virtual-environment/overview>

[17] Proxmox Datacenter Manager, documentation, introduction. <https://pdm.proxmox.com/docs/introduction.html>

[18] Proxmox VE Administration Guide, package repositories.
<https://pve.proxmox.com/pve-docs/chapter-sysadmin.html>

[19] Incus, README. <https://github.com/lxc/incus>

[20] OpenStack, *Software*. <https://www.openstack.org/software/>

[21] OpenStack, installation guide, overview. <https://docs.openstack.org/install-guide/overview.html>

[22] OpenNebula, *Discover OpenNebula*. <https://opennebula.io/discover/>

[23] OpenTofu, documentation, introduction. <https://opentofu.org/docs/intro/>

[24] Crossplane, documentation, *What's Crossplane?*. <https://docs.crossplane.io/latest/whats-crossplane/>

[25] Cloudpods, README. <https://github.com/yunionio/cloudpods>

[26] Cloudpods, website. <https://www.cloudpods.org/en>

[27] Cloudpods, installer *ocboot*, README (in Chinese). <https://github.com/yunionio/ocboot>

[28] SECA – Sovereign European Cloud API, specification, README. <https://github.com/eu-sovereign-cloud/spec>

[29] Mist Community Edition, README. <https://github.com/mistio/mist-ce>

[30] OpenTofu, *Manifesto*. <https://opentofu.org/manifesto/>

[31] heise online on the lawsuit of the association CISPE, July 2025. <https://heise.de/-10499054>

[32] Docker, *Media resources*, on its logo.
<https://www.docker.com/company/newsroom/media-resources/>

---

## Open points

- OPEN: try Cloudpods, to confirm the differences in use; the text rests on its README, website and installer.
- OPEN: which providers implement SECA, and whether moving and exporting are part of it.
- OPEN: the state of the lawsuit against the approval of Broadcom's purchase of VMware, and of the Commission's proposal [14].
- OPEN: who pays for independent reviews; the vision depends on them.
- OPEN: name and licences of the protocol's repository (proposed: `uflosc/protocol`, specification CC BY 4.0, kit for
  adapters MIT).
