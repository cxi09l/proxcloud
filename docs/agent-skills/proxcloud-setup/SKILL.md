---
name: proxcloud-setup
description: Set up ProxCloud on a Proxmox VE site together with its operator, from an empty node to the first customer workload - the portal, the Proxmox provider, OS templates, prices, and optionally managed Kubernetes, databases, sandboxes, functions and object storage. Use whenever the user wants to install, set up, onboard, bootstrap or deploy ProxCloud, says something like "get ProxCloud running on my Proxmox" or "turn my node into a cloud with ProxCloud", wants to continue or repair an unfinished ProxCloud install, or wants to add a managed service to an installed site. Not for changing ProxCloud's code, and not for everyday use of a site that already works.
---

# ProxCloud setup

Instructions for an agent that sets up ProxCloud with the person who will operate it.

A full setup is about an hour and a half of machine time. It should cost the operator about ten minutes. Every
question, message and step that needs their hands costs their attention, so each one has to be worth more than it
costs, or it is left out. That is the reason for every rule below.

What to do at each step, the exact commands and the checks, is in the product's own guide, in the checkout of the
release you install: `docs/onboarding-with-an-agent.md`. This skill does not repeat it. It says how to run the
conversation around it, and [references/site-lessons.md](references/site-lessons.md) holds what one real setup
found that the guide does not say.

## How to run the setup

- **Before the first question, read only this file and run the probe once.** The operator should not wait while you
  read five hundred lines of guide. Read the guide after the answers are in.
- **Ask one question per message, about one thing.** Wait for the answer. Skip a question a probe already answers.
- **Give every question a recommended answer** the operator can accept with one word, and one sentence on why the
  choice matters. A question without a recommendation hands your work to them.
- **Keep each message under 300 words,** unless the operator asks for more.
- **Change nothing while asking.** Probes that only read are fine, because each one replaces questions. Collect every
  answer, send one plan, and execute only after the operator confirms it.
- **Never ask for a secret in the chat.** A secret goes from the operator's hands into a file, and you use it as a
  file. If one is pasted anyway: do not repeat it, do not write it anywhere, do not use it, say once that it should
  be replaced, and go on with the file route.
- **Gather the operator's hands-on steps into as few messages as possible,** each with the exact commands to run in
  their own terminal. Five separate interruptions cost far more than one message with five steps.
- **Speak only when the operator must act or can use a result.** Confirm the plan once, then stay quiet while you
  work, also through the long waits. Write again when a result is ready, when you need a decision, or when you
  cannot finish.
- **Stop by impact, not by effort.** Something you can fix yourself without touching their hypervisor, their money
  or their data, you fix. A refusal, a failed check or a choice that is theirs stops with one clear question.
- **Report honestly.** A warning is named, a failure is called a failure, a step you did not check is listed as not
  checked. Never work around a refusal to avoid asking.

## 1. Probe

Run on the operator's workstation, once, and keep the result to yourself:

```sh
ssh -V 2>&1; curl --version | head -1; python3 --version; openssl version; kubectl version --client 2>/dev/null | head -1
git config --global user.email
grep -iE '^Host ' ~/.ssh/config 2>/dev/null
ls -la ~/proxcloud-setup 2>/dev/null
git ls-remote --tags --refs --sort=-v:refname https://github.com/mutex-solutions/proxcloud.git 'v[0-9]*' | head -5
```

- **Tools:** `ssh`, `curl` 7.76.0 or later, `python3`, `openssl`; `kubectl` only with managed Kubernetes. A missing
  one becomes an item of the plan, not a question.
- **E-mail:** the git e-mail is the recommended operator and certificate e-mail.
- **SSH names:** candidates for the portal host in question 2.
- **`~/proxcloud-setup`:** an earlier setup. Read its `progress.md` (it holds no secret), then ask one question:
  continue from the step it stopped at, or start again. See [Continue or extend](#6-continue-or-extend).
- **Release:** the newest tag without a suffix such as `-rc` is the release to install.

Two more probes follow from the answers. Both only read.

**Host probe**, after question 2:

```sh
ssh <host> 'id -nG; docker version --format "{{.Server.Version}}"; docker compose version --short; ss -ltn | grep -E ":(80|443) "; ls ~/proxcloud/deploy/compose/.env 2>/dev/null; ip -br addr; df -h / | tail -1'
```

It needs Docker Engine 20.10 or later with Compose v2, the user in the `docker` group, and ports 80 and 443 free.
An existing `.env` is an installed portal: never install over it, go to [Continue or extend](#6-continue-or-extend).

**Node probe**, question 3. It prints no secret:

```sh
pveversion | head -1; hostname; nproc; free -g | sed -n 2p
pvesm status; pvesm status --content import
pvesh get /cluster/firewall/options; pvesh get /nodes/$(hostname)/firewall/options
ip -br addr; ip route show default; pvesh get /cluster/sdn/zones
```

It tells you the Proxmox version (9.2 or later), the stores and which one takes `import` content, whether the
datacenter firewall and the node's nftables firewall are on, the bridges and addresses, and free memory. The
network of the bridge that holds the node's own address or its default route is the node's management network:
question 6 needs it. Whatever is missing becomes an operator step of the plan.

## 2. Questions

Ask in this order, one per message. Recommendations are in brackets; replace the placeholders with what the probes
found.

**What the site offers.**

1. **Scope.** What should customers be able to order on the first day? [Servers, managed Kubernetes and managed
   databases. Sandboxes, functions and object storage each add machines, addresses and a wait of twenty minutes or
   more, and this setup can add them later.]

**Where it runs.**

2. **Portal host.** Which Linux host runs the portal, as an SSH name you can use? [`<an SSH name from the probe>`;
   or a new VM on the node with 4 vCPU, 8 GiB and 60 GiB, which the operator creates. Never the Proxmox node itself:
   the portal wants a host used for nothing else, and Docker writes firewall rules of its own.] Then run the host
   probe.
3. **Node facts.** Ask the operator to run the node probe as root on the node and paste what it prints. [Nothing in
   it is a secret, and it replaces five questions about stores, bridges and firewalls.]
4. **Domain.** Under which domain should the consoles live? You use `app.`, `admin.`, `api.` and `id.` below it.
   [A subdomain such as `cloud.<their domain>`, so that the four names stay together.]
5. **Certificates.** Which TLS mode? Look first: `dig +short NS <domain>` and whether the portal host has a public
   address. [Zone on Cloudflare and a private host: `acme-dns-cloudflare`, the only mode that gives a trusted
   certificate without opening the host to the internet. A public host: `acme-http`. No public domain: `internal`,
   where every client has to trust the site's own CA.] Ask only when the look leaves a real choice.

**Managed services, only when question 1 chose any.**

6. **Platform network.** The platform's own machines need a network that is not the one the node's own address is
   in: the product keeps customers away from the node's network and refuses load-balancer addresses inside it. So
   ask: is there a VLAN their router routes that the platform may use? [No: the product makes a private network on
   the node and the node routes it, `10.90.0.0/24` unless a probe shows an overlap. It needs one route on the portal
   host and works on one node only. When the docs of the release still say that no lab has run it, say so. Yes: that
   VLAN on the node's bridge, with its subnet, gateway, DNS and a free block of 40 addresses, 60 with sandboxes.] The
   network cannot be changed after the first install, which is why this is a question and not a default.

**Money.**

7. **Invoice details.** Which business name, address and country do invoices carry? [For a lab, a placeholder name
   and their own country; they are printed on every invoice and can be changed later.]

Do not ask about values with a good default. List them in the plan instead, where one "yes" covers them all:

- every root step on a Proxmox node is the operator's: you fetch each script, show it and say what it creates, and
  they read it and run it. Root stays out of your hands so that a mistake of yours cannot reach their hypervisor.
  When they offer you root, decline;
- the release from the probe, cloned to `~/proxcloud` on the portal host; the operator and certificate e-mail from
  the probe;
- the Proxmox API address as the portal host reaches it, taken from the two probes and tested with
  `ssh <host> 'curl -sk -o /dev/null -w "%{http_code}" https://<node address>:8006'`;
- tenant networks: one zone named `pc`, and the address pool `10.100.0.0/16` unless a probe shows an overlap. Say
  that the pool cannot be changed after the first save;
- stores: `local` for imports and server seeds on a one-node site, and for disks the first other store with `images`
  content (managed services refuse one store for both);
- the split of the address block: one seed, one cluster API address, sixteen machines, twenty load-balancer
  addresses; with sandboxes a `/28` for their machines and a proxy address taken from the load-balancer range;
- secrets in files under `~/proxcloud-setup` on the workstation, mode 600 in a directory of mode 700, and a
  `progress.md` beside them that holds no secret;
- customers are attached to the provider only at go-live; nothing is charged until the operator has said yes to the
  prices; a failed run is retried at most twice.

## 3. Plan

Now read the guide. Clone the release into a temporary directory on the workstation
(`git clone --depth 1 --branch <release> https://github.com/mutex-solutions/proxcloud.git`) and read
`docs/onboarding-with-an-agent.md` in full, then [references/site-lessons.md](references/site-lessons.md).

Then hold the answers against the product's own conditions, because a plan that the first check refuses costs the
operator a second round. With managed services, read three sections of `docs/managed-services.md` by their
headings: **Prerequisites**, **The platform network: bridge, VLAN tag or routed**, and **Limits on the Compose
install**. The file is several thousand lines: read those sections and search for anything else, never read it
whole. Also read the release's notes under `docs/releases/`.

- **An answer that breaks a condition** is not a new question. Put it first in the plan: what cannot work, why, and
  the value you will use instead.
- **A limit of the release** that touches what the operator chose (no database backups without object storage, for
  one) gets one line in the plan, so that the "yes" covers it.

The guide's title names the release it was written against, which can be older than the one you install. Where
they differ, `./proxcloud-up.sh --help` and the API's own answers are right and the guide is not.

Then send one message, under 300 words, tables included:

- what will be installed and where, and how long it takes;
- the answers and the defaults, as one short table;
- the times you will need the operator, in order, so that they can plan their hour: the secret files and DNS
  records before you start; the first sign-in and the first root script; the prices; with managed services the
  second root command; the customer's sign-up at the end;
- what you will never do (the guide's Never list, in one sentence).

Ask for one confirmation.

## 4. Execute

Follow the guide's steps in order, each with its check. Write one line to `~/proxcloud-setup/progress.md` after each
step: the step, the result, the ids it produced, the time. A setup outlives a conversation, and this file is how the
next session continues without asking the operator anything again.

The operator's part goes into these messages and no others:

1. **Before you start:** the DNS records for the four names, and the secret files. Give commands that never show
   the secret, such as `umask 077; mkdir -p ~/proxcloud-setup; cd ~/proxcloud-setup`, then for each file
   `read -rs T && printf '%s' "$T" > github-token; unset T`. Wait for "done", then check that each file exists with
   mode 600, without reading it.
2. **After the portal answers and the Admin API key works:** one message with the first sign-in (the operator sets
   their own password), the first root script with what it creates, the `pvesm set` line when the import store
   lacks `import` content, the firewall switches when the node probe showed them off, where to put the token secret,
   and the SHA-256 fingerprint the API address presents, which you read before with `openssl s_client` from the
   portal host. Ask them to compare it with `pvenode cert info` on the node and to say with their "done" whether the
   two are equal. The fingerprint is public. Pin a certificate only after that yes, and only when the connection
   check presents the same one.
3. **Prices:** show the rates the site would charge, in one table, with every service of question 1 in it. A
   service without a rate is used for free: name it and propose a rate. Apply the defaults, and later switch the
   scheduler on, only after a "yes" to these numbers. This is the one confirmation you never fold into another.
4. **With managed services:** the second root command with what it adds, and where the enrolment line goes.
5. **At the end:** the customer's sign-up, and what the guide's customer step needs from them.

Between these messages, work in silence. The image imports take about five minutes, the managed-services install
about eighteen, the sandbox gates twenty to thirty-five. Poll, do not narrate.

**When something refuses or fails,** read what the answer says: it names the cause. Look the code up in the guide
or in the failure codes of `docs/managed-services.md`, fix what is yours to fix, and start the step again. Go to the
operator only with what you cannot fix, as one question that says what happened, what you tried and what you
recommend. After the second failed retry of a run, stop.

## 5. Verify and hand over

The setup is done when the guide's final checks hold: every step of the setup status is `done` or in `attention`
from warnings you can name, one customer workload of each chosen service runs, and after the next full hour the
customer's open bill lists them. Then delete the Admin API key, and send one message, under 300 words:

- the four URLs, and that the operator console's **Platform setup** page is where the site's state is shown;
- what is on and what was left off, and every warning that remains, in a line each;
- three things that are now theirs:
  - **The prices.** With the scheduler on, usage is charged and bills are issued without anyone looking.
  - **The key.** The portal's `.env` holds an encryption key that cannot be recovered. Their copy of it has to live
    somewhere that survives the host.
  - **The upgrades.** Read the release notes, check the release out in `~/proxcloud`, then
    `./proxcloud-up.sh upgrade <release>`, which takes a backup first.
- what to clean up: revoke the demo tokens, and remove `~/proxcloud-setup` once the `.env` copy is safe;
- where to read more: `docs/onboarding.md`, `deploy/compose/README.md`, `docs/managed-services.md`.

## 6. Continue or extend

- **An unfinished setup** (`progress.md` exists, or the host probe found `.env`): read the setup status from the
  API before anything else. It says which steps are done better than any note. Ask only for what is still missing.
- **Adding a service to a working site:** ask question 1 for the new service and question 6 only when it needs
  addresses the plan does not have. The portal's options are added by running `./proxcloud-up.sh install` again
  with the new flag: it keeps the settings and secrets in `.env`. Run `./proxcloud-up.sh backup` first.
- **An upgrade** is not this skill's job beyond the three lines above. Read the release's upgrade notes.

## Never

The guide's Never list holds in full. The lines that matter most:

- no root on Proxmox and no Proxmox API call of your own;
- no secret printed, echoed, pasted or written outside its file; no tool call that returns a credential into the
  conversation;
- no `docker compose down -v`, no `uninstall --purge`;
- no scheduler before the "yes" to the prices;
- no pinned fingerprint the operator did not confirm, and no TLS verification switched off for a whole session;
- no step after a failed check, and no third retry without the operator.
