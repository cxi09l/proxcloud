---
name: proxcloud-setup
description: Set up ProxCloud on a Proxmox VE site together with its operator, from an empty node to the first customer workload - the portal, the Proxmox provider, OS templates, prices, and optionally managed Kubernetes, databases, sandboxes, functions and object storage. Use whenever the user wants to install, set up, onboard, bootstrap or deploy ProxCloud, says something like "get ProxCloud running on my Proxmox" or "turn my node into a cloud with ProxCloud", wants to continue or repair an unfinished ProxCloud install, or wants to add a managed service to an installed site. Not for changing ProxCloud's code, and not for everyday use of a site that already works.
---

# ProxCloud setup

Instructions for an agent that sets up ProxCloud with the person who will operate it.

Most of a setup is waiting for machines. The goal is that it costs the operator only minutes: every question, message
and step that needs their hands has to be worth more than it costs, or it is left out. That is the reason for every
rule below.

What to do at each step, the exact commands and the checks, is in the product's own guide, in the checkout of the
release you install: `docs/onboarding-with-an-agent.md`. This skill only says how to run the conversation around it.
**Where the two disagree, the guide and the product's own answers win.**
[references/site-lessons.md](references/site-lessons.md) holds what one real setup found that the guide does not say.

## How to run the setup

- **Before the first question, read only this file and run the first probe.** The operator should not wait while you
  read the guide. Read it after the answers are in.
- **Ask one question per message, about one thing.** Wait for the answer. Skip a question a probe already answers.
- **Give every question a recommended answer** the operator can accept with one word, and one sentence on why the
  choice matters. A question without a recommendation hands your work to them.
- **Keep your own words under 300 per message,** tables included, unless the operator asks for more. Root scripts and
  the commands of a moment do not count, and never go into the plan. A root script is always shown in full, as a file
  they open or a block below the message.
- **Change nothing while asking.** Probes only read. Collect every answer, send one plan, and execute only after the
  operator confirms it.
- **Never ask for a secret in the chat.** A secret goes from the operator's hands into a file, and you use it as a
  file. If one is pasted anyway: do not repeat it, do not write it anywhere, do not use it, say once that it should
  be replaced, and go on with the file route.
- **After each step, one line:** the step, what its check answered, every warning. No other narration, also not
  through the long waits.
- **After a refusal or a failed check, read the answer.** You may correct your own input and repeat the same call: a
  wrong field, a step of the guide you skipped. You may not change a confirmed value or anything on the site to get
  past it, work around it, or go on to the next step.
- **Where the guide says to fix the cause of a failed run,** its table "What the agent does and what you do" says whose
  fix it is. Yours are your own input and the API steps the table gives to the agent. A cause on the site (a node, a
  store, the network, the router, DNS, a firewall) is one question to the operator: what happened and what you
  recommend. Start the run again only after their answer. The guide's retry limit is an upper bound.
- **Report honestly.** A failure is called a failure, and a step you did not check is listed as not checked.

## 1. Probe

Run on the operator's workstation, once, and keep the result to yourself:

```sh
ssh -V 2>&1; curl --version | head -1; python3 --version; openssl version
kubectl version --client 2>/dev/null | head -1
git config --global user.email
grep -iE '^Host ' ~/.ssh/config 2>/dev/null
ls -la ~/proxcloud-setup 2>/dev/null
git ls-remote --tags --refs --sort=-v:refname https://github.com/mutex-solutions/proxcloud.git 'v[0-9]*' |
  grep -v -- - | head -1
```

- **Tools:** a missing one becomes an item of the plan, not a question. The guide names the versions it needs.
- **Git e-mail and SSH names:** the recommended operator and certificate e-mail, and the candidates for question 2.
- **`~/proxcloud-setup`:** an earlier setup. Go to [Continue or extend](#6-continue-or-extend). When it is not there,
  do not ask about it.
- **Release:** the last command prints the newest tag that is not a release candidate. That is the one to install.

Two more probes follow from the answers. Both only read.

**Host probe**, after question 2. A VM that does not exist yet is probed once the operator has made it:

```sh
ssh <host> 'id -nG
  docker version --format "{{.Server.Version}}"; docker compose version --short
  command -v git openssl; ss -ltn | grep -E ":(80|443) "
  ls ~/proxcloud/deploy/compose/.env 2>/dev/null
  ip -br addr; df -h / | tail -1'
```

It needs Docker with Compose v2, the user in the `docker` group, `git`, `openssl`, and ports 80 and 443 free. An
existing `.env` is an installed portal: never install over it, go to [Continue or extend](#6-continue-or-extend).

**Node probe**, question 3. It prints no secret:

```sh
pveversion | head -1; hostname; nproc; free -g | sed -n 2p
pvesm status; pvesm status --content images; pvesm status --content import
pvesh get /nodes; pvesh get /cluster/sdn/zones; ip -br addr; ip route show default
pvesh get /cluster/firewall/options; pvesh get /nodes/$(hostname)/firewall/options
pve-firewall localnet; pvesh get /cluster/firewall/ipset/management 2>/dev/null
```

It shows the Proxmox version, free memory, which stores take VM disks (`images`) and which take `import` content, the
nodes of the cluster, and the bridges and addresses. With several nodes, the operator runs it on each one the site will
use. The network of the bridge that holds the node's own address or its default route is the node's management network:
question 6 needs it.

The firewall lines show `enable` for the datacenter and `nftables` for the node. Proxmox's default for both is off, so
no value means off. The last line shows who may manage the nodes once the firewall is on: the local network, and the
IP set `management` when there is one. Whatever is missing becomes an operator step of the plan.

## 2. Questions

Ask in this order, one per message. Recommendations are in brackets; replace the placeholders with what the probes
found. The values in them are starting points that the plan step checks.

**What the site offers.**

1. **Scope.** What should customers be able to order on the first day? [Servers, managed Kubernetes and managed
   databases. Sandboxes, functions and object storage each add machines or addresses, and a service can usually be
   added later. I check that against the release, and the plan will tell you if one you left out has to be decided
   at the first install.]

**Where it runs.**

2. **Portal host.** Which Linux host runs the portal, as an SSH name you can use? [`<an SSH name from the probe>`;
   or a new VM on the node, which the operator creates: 4 vCPU, 8 GiB and 60 GiB are this skill's own starting
   point. Never the Proxmox node itself: the portal wants a host used for nothing else, and Docker writes firewall
   rules of its own.]
3. **Node facts.** Ask the operator to run the node probe as root on the node and paste what it prints. [Nothing in
   it is a secret, and it replaces five questions about stores, bridges and firewalls.]
4. **Domain.** Under which domain should the consoles live? You use `app.`, `admin.`, `api.` and `id.` below it.
   [A subdomain such as `cloud.<their domain>`, so that the four names stay together.]
5. **Certificates.** Which TLS mode? Look first whether the portal host has a public address, and who serves the
   zone: `dig +noall +answer +authority SOA <domain>` names the zone and its name server, also for a subdomain that
   does not exist yet. [Zone on Cloudflare and a private host: `acme-dns-cloudflare`, a trusted certificate without
   opening the host to the internet. A public host: `acme-http`. No public domain: `internal`, where every client
   has to trust the site's own CA.] Ask only when the look leaves a real choice.

**Managed services, only when question 1 chose any.**

6. **Platform network.** The platform's own machines need a network that is not the node's management network: the
   product keeps customers away from that one and refuses load-balancer addresses inside it. So ask: is there a VLAN
   their router routes that the platform may use? [No: the product makes a private network on the node, for example
   `10.90.0.0/24` unless a probe shows an overlap. It works on one node only and needs a route to it, which the
   operator adds. When the docs of the release still say that no lab has run it, the plan says so. Yes: that VLAN on
   the node's bridge, with its subnet, gateway, DNS and a free block of about 60 addresses.] The network cannot be
   changed after the first install, which is why this is a question and not a default.
7. **Sandbox placement,** only with sandboxes. Shared with the platform's cluster, or a separate cluster? [Shared
   when only the operator and people they trust use the site: it needs fewer machines but gives up isolation between
   sandboxes and the platform. Separate as soon as outside customers get sandboxes.]
8. **Object storage sizes,** only with object storage. How large are the two stores, one for customers' buckets and one
   for the platform's own data such as database backups? [100 GiB and 50 GiB, this skill's own starting point, when
   the disk store has that much free.] The sizes cannot be changed later.

**Money.**

9. **Invoice details.** Which business name, address and country do invoices carry? [For a lab, a placeholder name
   and their own country; they are printed on every invoice and can be changed later.] With the values you save them
   yourself, as the guide allows. An operator who would rather fill them in does it at the third moment.

Do not ask about values with a good default. List them in the plan instead, where one "yes" covers them all:

- every root step on a Proxmox node is the operator's: you fetch each script, show it in full and say what it
  creates, and they read it and run that same file. When they offer you root, decline: a mistake of yours must not
  be able to reach their hypervisor;
- the release and the e-mail from the probe;
- the Proxmox API address as the portal host reaches it. The reach test does not call the API. It prints the
  certificate's fingerprint; nothing means that the host cannot reach the address:

  ```sh
  ssh <host> 'command -v openssl >/dev/null || { echo "openssl is missing"; exit; }
    timeout 10 openssl s_client -connect <node address>:8006 </dev/null 2>/dev/null |
    openssl x509 -noout -fingerprint -sha256 2>/dev/null'
  ```

- the tenant zone and address pool of the guide, unless a probe shows an overlap, and the zone without DHCP from the
  first day: tenant Kubernetes needs that, and the product never changes a zone that exists. With several nodes the
  docs' prerequisites decide its kind;
- the stores, by name: one that takes `import` and another that takes `images`. When several take `images`, say
  which one you recommend and why;
- the split of the platform's addresses, sized by the docs for what question 1 chose;
- with sandboxes, their domain, a name below question 4's;
- with object storage, its name `s3.<domain>` and its certificate mode: `acme-dns-cloudflare` when question 5 chose
  that, which takes a Cloudflare token of its own, else `internal`.

## 3. Plan

Now clone the release into a temporary directory on the workstation
(`git clone --depth 1 --branch <release> https://github.com/mutex-solutions/proxcloud.git`). Read the guide in full,
then [references/site-lessons.md](references/site-lessons.md).

Then hold the answers against the product's own conditions, because a plan that the first check refuses costs the
operator a second round. With managed services, read these sections of `docs/managed-services.md` by their headings:
**Prerequisites**, **The platform network: bridge, VLAN tag or routed**, **What no check reads** and **Limits on the
Compose install**. The file is several thousand lines: search it for anything else, never read it whole. Object
storage is not in the guide: its steps are in `docs/managed-object-storage.md`. Also read the release's notes under
`docs/releases/`.

- **An answer that breaks a condition** is not a new question. Put it first in the plan: what cannot work, why, and
  the value you will use instead.
- **A service left out that this release cannot add later,** or that a chosen one needs (database backups need object
  storage), comes next, with any value of it that cannot be changed later: the operator decides it now, with the "yes".
- **A firewall that is off** gets one sentence of its own: switching it on can lock the operator and the portal host
  out of the node, so who may reach it is checked first.
- **A limit of the release** that touches what the operator chose gets one line, so that the "yes" covers it.

The guide can be older than the release you install (its title names its own). Where they differ,
`./proxcloud-up.sh --help` and the API's own answers are right.

Then send one message, **under 300 words with its table, and without a command or a script in it:**

- what will be installed and where, and how long it takes by the guide's own times;
- the answers and the defaults, as one short table that marks what cannot be changed later;
- **the operator's steps, one line for each of the five moments below.** The line only names the steps. How to do them
  comes in that moment's own message, after the "yes";
- what you will never do (the guide's Never list, in one sentence).

Ask for one confirmation. Count the words before you send it.

## 4. Execute

Follow the guide's steps in order, each with its check. Write one line to `~/proxcloud-setup/progress.md` after each
step: the step, the result, the ids it produced, the time, and never a secret. It lets the next session continue
without asking the operator anything again.

The operator's hands are needed at five moments. Every hands-on step the plan found joins the nearest one, most of
them the first. The message of a moment is sent when that moment comes, with the exact commands for the operator's own
terminal. Never make a sixth interruption for something you could have foreseen.

1. **Before you start:** the DNS records, also the wildcard of the sandbox domain and the `s3` name, and what the plan
   found missing. Examples: a new portal VM with Docker, then the host probe; the route to a network the product
   makes, on the router or on the portal host and the workstation, so that it survives a reboot; `import` content on
   the import store. **A firewall that is off** the operator switches on the way they would on any node, after
   checking who may reach it: their own address and the portal host's have to be allowed first, one SSH session stays
   open, and running guests need a restart after the change to nftables. You give no command for it. Then repeat the
   reach test, and do not go on to the connect step before it prints the fingerprint. Of the secrets only those that
   exist now: the GitHub token on the workstation and, for `acme-dns-cloudflare`, the Cloudflare token on the portal
   host, with the one for object storage on the workstation. Give commands that never show the secret, such as
   `umask 077; mkdir -p ~/proxcloud-setup; cd ~/proxcloud-setup`, then
   `read -rs T && printf '%s' "$T" > github-token; unset T`. Wait for "done", then check that each file has mode 600,
   without reading it.
2. **When the portal answers:** the first sign-in, their own copy of the portal's `.env`, and the first root script
   with the file for the secret it prints. The copy goes to a durable place the operator chooses, off the portal host
   and never into `~/proxcloud-setup`, which is deleted at the end. The Admin API key you need to fetch that script
   does not wait for the sign-in. Give the fingerprint from the reach test too, and ask whether it equals the one
   `pvenode cert info` shows on the node. Pin a certificate only after their yes, and only when the connection check
   presents the same one.
3. **Prices:** the rates the site would charge, in one table, with every service of question 1 in it. A service
   without a price plan rule is used for free: name it and propose a rate. Apply the defaults, and later switch the
   scheduler on, only after a "yes" to these numbers. This is the one confirmation you never fold into another.
4. **With managed services:** the second root script, and the file for the enrolment line it prints.
5. **The customer:** on a one-node site with the platform on a VLAN, first the node's leg on the platform bridge. Then
   what the guide's customer step gives to the operator, in the order in which each thing exists: the sign-up, the
   billing details, the network, the token and the sandbox key. The last line is the kubeconfig download, which you
   ask for when the cluster is ready; the plan and this message say that it comes later.

## 5. Verify and hand over

The setup is done when the guide's final checks hold for what was chosen: every step of the setup status is `done`, or
in `attention` only from warnings the guide lets pass (never `import-store`), and `managed` may stay `todo` when no
managed service was chosen; one customer workload of each chosen service runs, for object storage a bucket the customer
made; and after the next full hour the open bill of the customer's billing profile lists what is charged. Then
delete the Admin API key and send one message:

- the four URLs, and that the operator console's **Platform setup** page is where the site's state is shown;
- what is on and what was left off, and every warning that remains, in a line each;
- what is now theirs: **the prices,** because usage is charged and bills are issued without anyone looking; **the
  key,** because nothing recovers the encryption key in `.env` and their copy has to survive the host; **the
  upgrades,** by the release notes and `deploy/compose/README.md`;
- what to clean up: the demo tokens and `~/proxcloud-setup`, after they confirm that their `.env` copy is elsewhere.

## 6. Continue or extend

- **An unfinished setup** (`~/proxcloud-setup` exists, or the host probe found `.env`): read `progress.md`, then the
  setup status from the API, which says better than any note which steps are done. Ask one question: continue from
  there, or start again? Then ask only for what is still missing.
- **An unfinished setup without that folder here:** do not ask where the folder is. The portal host's `.env` and the
  setup status say enough, so the one question is question 2: how to reach the portal host.
- **A service added to a working site:** ask only the questions that service needs, then plan and execute as above.
  The portal's own backup comes first.
- **Not this skill's job:** upgrades, and repairs beyond finishing a setup.

## Never

The guide's Never list holds in full. Until you have read it: no root on Proxmox, no Proxmox API call of your own, no
secret in the chat or in a command's output, and no change to anything.
