# What one real setup found

Notes from one complete setup: ProxCloud v0.16.0-rc.1, one Proxmox VE 9.3 node, the portal as a VM on that node, the
platform on a VLAN, certificates through Cloudflare DNS. Each note is something the product's guide does not say or
says differently. They are hints from one site, not rules: check each against the release you install before you
act on it. Addresses below are documentation examples.

Read this with the guide, before you send the plan.

## Contents

1. Network
2. Portal install
3. Provider, stores and templates
4. Prices
5. Managed services
6. Sandboxes and functions
7. Object storage
8. Customer steps
9. Working from an agent's shell

## 1. Network

- **The portal must reach the Proxmox API from its own network.** With the portal VM on a VLAN that the site's
  router does not route to the node's management address, no packet arrived. The fix was an address for the node on
  that VLAN (a root step, kept in a file under `/etc/network/interfaces.d/`). The provider's API address is then
  that address; the certificate fingerprint stays the same. Test the reach in the plan, not at the connect step.
- **An extra address for the node on the platform VLAN did not make that VLAN a management network.** The product
  counts as management only the network of the bridge that holds the node's cluster address or its default route,
  so load-balancer addresses on the VLAN were accepted.
- **The platform ran on a VLAN in bridge mode.** The other layout, a network the product makes and the node routes,
  is what the docs recommend for one node, and the docs of v0.16.0 say it was not verified on a lab. Tell the
  operator in the plan which of the two has been seen working.
- **A tagged NIC on a bridge that is not VLAN-aware worked here.** Proxmox made the `vmbr0v<tag>` bridge itself. The
  docs of v0.16.0 list this case as not verified on a lab.
- **Do not reload the node's whole network configuration** to apply one new file. `post-up` lines of the main file
  run again and duplicate their firewall rules. Bring up the one interface, and check the file with `ifquery`.
- **Tenants reach the platform through the node.** On a one-node site whose platform network is a VLAN, the product's
  tenant-path check was red until the node translated tenant traffic to the platform's load-balancer range. Where the
  node already had an address on the platform network, one source-NAT rule was enough, not the five commands of the
  guide. Wait for the check to be red before adding anything, and keep the rule in the same interfaces file.
- **After that rule, tenants arrive at a database with the node's address.** A customer who limits database access
  by address has to allow the node's platform address. The console only tells them to ask the operator, so give the
  operator that address.
- **Stopping one server cut the others' outbound traffic for about 45 seconds** on a tenant network, when the
  stopped server's port held the bridge's MAC address. `net.ipv4.conf.all.arp_notify=1` on the node removed the
  outage in a drill. Pull request #1125 proposes to document it and to set it from the installer; check the
  release's docs first, and treat the setting as a root step for the operator.

## 2. Portal install

- **Tenant clusters get load balancers only with a second flag.** `--managed-services` switches the platform on;
  `--cluster-gateway <an address of the portal host that the platform machines reach>` serves the listener their
  load-balancer controller calls. Pass both at the first install. The Kubernetes provider also needs its
  `config.cluster.loadBalancer`. Read `./proxcloud-up.sh --help` of the release.
- **The portal's API container must reach the platform network** (the seed and the cluster API address, port 6443),
  not only the Proxmox API.
- **Before choosing `--acme-dns-disable-ans-checks`,** test whether the portal host can ask the zone's own name
  servers: `dig +norecurse @<one authoritative name server> <domain> SOA`. `NOERROR` with the flag `aa` means the
  flag is not needed. Without `+norecurse` a network that answers DNS itself can look fine here and still refuse
  Traefik's look-up.
- **Copy `.env` to the workstation's secrets directory straight after the install,** with `scp`, without opening
  it. The operator then moves it somewhere durable.
- **`./proxcloud-up.sh install` writes `COMPOSE_FILE` in `.env` again.** An override file added there by hand is no
  longer used after it, and the line has to be put back.
- **The Cloudflare token file in the host's home is only an input.** The install keeps its own copy; delete the
  first one after the install.

## 3. Provider, stores and templates

- **Import store.** `local` with `import` content added is the simple choice. Do not pick a store that is exported
  to another system (a CI runner, another cluster) only because it already takes imports.
- **The first root script matched the docs** except for one line. Read it anyway; it takes a minute.
- **Expect warnings, not failures,** for GPU mapping rights when the site has no GPUs. Name them and go on.
- **Save the GitHub token before the first platform check.** Without it the check fails on a row about feature
  flags, which does not sound like a missing token.
- **Server backups need a shared backup store.** With a node-local one the console of this release still offered
  the button and the request was refused. Either set a shared store or tell the operator backups are off.

## 4. Prices

- **The default rates leave out managed databases and Kubernetes control planes.** They then run for free although
  the docs give them a price. Before the scheduler goes on, list the price rules and compare them with every service
  the site offers.
- **Sandboxes and functions need their per-minute rules added by hand,** as the guide says. A sandbox provider
  cannot go public without one.
- **Object storage needs its own rule** for stored data, added after the store is enabled.

## 5. Managed services

- **Give the platform its own boot store** when the check warns that the provider's import store is also the boot
  store. A separate store (a ZFS dataset and a store on it) cleared the warning. Rights granted on the old store
  stay behind and are removed by hand.
- **The node image is imported but not published by the install.** Kubernetes versions appear only after its smoke
  test and publish, as the guide says.
- **A seed backup is asked for by a warning** after the install. It is one `vzdump` of the seed VM, a root step.
- **Say the limits in the plan.** "Limits on the Compose install" in `docs/managed-services.md` has them. Two matter
  most: tenant clusters get no block volumes, and databases get no backups unless object storage is on.
- **A project made through the API alone is not provisioned.** The console calls an init request when a project is
  first opened; an API-only flow has to send it too.

## 6. Sandboxes and functions

- **With shared placement the proxy address must lie inside the load-balancer range,** not next to it. A save with
  an address outside is refused.
- **Without a public DNS zone for sandboxes,** a name of the form `<address with dashes>.sslip.io` and a self-signed
  certificate worked for a lab. Clients then need the sandbox CA.
- **The last release gate took 34 minutes** after the sandbox machine was built; the guide says about 21. Do not
  treat it as stuck before 45.

## 7. Object storage

- **On v0.16.0 and its release candidate, enabling object storage on an installed platform fails** with
  `object_store_preserved` (#1102): the run stops at the volume the platform's own etcd always has. Here the check
  before it had passed. Only object storage in the first apply got through. The fix (#1116) is on the release branch
  after v0.16.0. On those releases, put object storage into the first install or leave it out, and say why.
- **Never run Remove on a platform with object storage as part of a repair.** On v0.16.0 a Remove without the
  delete-data approval can be accepted and delete both stores (#1102; fixed after v0.16.0 by #1127). Check the
  release notes for what the release asks before it deletes.
- It needs one more DNS name and one more address from the load-balancer range.

## 8. Customer steps

- **A customer needs a network before the first server.** The guide says no customer tool creates one and the
  customer makes it in the console; look at the tool list of the release before you ask them to.
- **The first charge appears after the next full hour.** A check of the bill before that shows nothing and proves
  nothing.

## 9. Working from an agent's shell

- **zsh does not split unquoted variables into words,** and a here-document piped to `ssh` hands its input to the
  first command inside. Run multi-step logic with `bash <<'EOF'`, or copy a script file to the host and run that.
- **Each command may start in a fresh shell.** Start every command that writes into the secrets directory with the
  guide's `. ~/proxcloud-setup/env`, or the file gets the default mode.
- **Signed calls need their query parameters in sorted order,** as the guide says. A `401` on a call with two
  parameters is usually this.
- **Long waits:** poll a run every 30 seconds and a release gate every few minutes. Do not sleep in the foreground
  for longer than the shell's time limit.
