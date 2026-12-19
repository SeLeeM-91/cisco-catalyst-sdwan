# Topic 3: Certificates

**Source for this note:** Cisco documentation only.


## What a certificate is doing here

Not encryption of user traffic - that is IPsec, and it has its own keys. Certificates do
**identity**: they are how each control component and each edge proves to the other that
it belongs to this fabric and not to somebody else's.

Every control connection in the fabric is a mutually authenticated DTLS or TLS session.
Both sides present a certificate, both sides check the other's signature against a root
certificate they trust, and both sides check that the identity in the certificate is
allowed to be here. Get any of those three wrong and the control connection never comes
up - which is why certificates are the first thing to check when a device will not join.

From topic 2, the onboarding flow starts with the edge talking to the Validator. That
conversation is exactly this: two certificates, a root both sides trust, and a list of who
is allowed.

## The two certificate jobs in a fabric

There are two separate certificate problems in Catalyst SD-WAN, and they are solved by
different people at different times:

| | Control components | WAN edges |
| --- | --- | --- |
| Who needs one | Manager, Controller, Validator | Every edge router |
| Who signs it | Cisco PKI, or my enterprise CA | Cisco PKI, my enterprise CA, or it ships from the factory |
| How it gets there | Generated in Manager, signed, installed by Manager | Factory-installed, or installed from Manager |
| What can go wrong | Wrong root chain, expired, wrong org name | Missing root, expired, not in the authorized serial list |

![the root CA signing the control certificates, and the edge trusting the same root](../diagrams/03-certificate-jobs.png)

[Open the Excalidraw source](../diagrams/03-certificate-jobs.excalidraw)

The single sentence version: **everything in the fabric has to chain back to the same
root, and every device has to be on the list of who is allowed to join.**

## The root chain

- **Cisco PKI:** the Cisco root certificate is bundled into the software on newer
 releases. On IOS XE from 17.2.2 onwards, and on vEdge from 18.4.6, 19.2.4, 20.1.2 and
 20.3.2 onwards. On anything older it has to be loaded by hand, or delivered by Plug and
 Play.
- **Enterprise CA:** I upload the full root chain to Manager once, and Manager distributes
 it to the Validator and the Controller automatically. Cisco notes that any later change
 or deletion of the root chain is propagated the same way.

The catch with Cisco PKI is worth writing down: if the control components use Cisco PKI
certificates and the edge does not have the Cisco root certificate, authentication fails
and the edge never joins. That is the same failure as a wrong organization name, from the
other direction.

*(Cisco docs - Control Components Certificates and Authorized Serial Number File
Prescriptive Deployment Guide, "Choosing a Method")*

## How the control components get their certificates

Three supported methods. All three end the same way: each control component holds a root
chain and a signed certificate, and Manager installs it.

| Method | How it works | What I need | Notes |
| --- | --- | --- | --- |
| 1. Automated Cisco PKI (recommended) | Manager generates a CSR per component and submits it to Cisco PKI; the signed certificate is fetched and installed with no manual step | Smart Account credentials, DNS and TCP 443 to Cisco, Manager 19.1 or later | The simplest path, and the one Cisco recommends |
| 2. Manual Cisco PKI | I generate CSRs in Manager, submit each one at the PnP Connect portal, download the signed certificate, upload it back | A CCO account with access to the Smart Account | For a Manager with no internet access |
| 3. Enterprise CA | Upload the enterprise root chain first, generate a CSR per component, sign each at my own CA, upload the certificates back; Manager installs each on the right component | My own CA | SCEP enrollment is **not** supported for control components, so it is manual |

![CSR to signed certificate through Cisco PKI, PnP Connect or an enterprise CA](../diagrams/03-csr-flow.png)

[Open the Excalidraw source](../diagrams/03-csr-flow.excalidraw)

### The CSR fields, because they cause real failures

In Manager: **Administration > Settings > Controller Certificate Authorization > Edit >
Enterprise Root Certificate > Set CSR Properties**.

| Field | What I need to know |
| --- | --- |
| Domain Name | Network domain name, **maximum 17 characters** |
| Organizational Unit | Not editable. Auto-filled with the organization name from Administration > Settings > Organization Name |
| Secondary Organizational Unit | Optional, from 20.1.x onwards. If set, it is applied to every controller and edge |
| Organization | Max 64 characters. From 20.11.1 it can be any name, not only the Viptela/Cisco names |
| City, State, Email, 2-letter country | Standard X.509 subject fields |
| SAN DNS names and SAN URIs | Optional, for host names sharing one certificate |

Two traps in that table. The organization name in the certificate and the organization
name configured on the device have to match - that is the check in the onboarding
sequence. And from 20.12.1 the system organization name cannot contain a comma.

*(Cisco docs - Certificate Management Guide, "Use an enterprise certificate with SD-WAN
Control Components")*

## The two authorized lists

Certificates prove identity. They do not decide who is allowed in. That is a separate
mechanism, and there are two lists, both distributed by Manager.

![the two authorized lists and how they reach the control components](../diagrams/03-authorized-lists.png)

[Open the Excalidraw source](../diagrams/03-authorized-lists.excalidraw)

- **Authorized control component list.** Built from the certificate serial numbers of the
 components I add in Manager, and distributed to the control components. The Validator is
 the exception: it is *not* checked against this list, because it is the first thing a
 device talks to and it is reached by IP or DNS name from the configuration.
- **WAN Edge authorized serial number list.** A digitally signed list of the edge devices
 allowed to join, retrieved from the Plug and Play Connect portal. It can be uploaded by
 hand or synced by a CCO account with the right Smart Account and Virtual Account, and
 Manager then distributes it to all control components. Since Manager 20.3.1 an unsigned
 `.csv` serial list is also accepted, which avoids needing the PnP portal at all.

That second list is the piece I did not know about before this topic: buying the router is
not enough, its serial has to be in a file that Manager knows about.

*(Cisco docs - Prescriptive Deployment Guide, "Authorized List Model" and "Process 2:
Deploying the Signed WAN Edge Authorized Serial Number List")*

## Where an edge's own certificate comes from

| Platform | Identity | Root certificate |
| --- | --- | --- |
| Hardware IOS XE (Catalyst 8000, ISR, ASR) | Device certificate in the on-board SUDI chip, installed at manufacture. `show sdwan certificate installed` prints it as the "board-id certificate" | Pre-loaded at manufacture, loaded by hand, pushed by Manager, or installed during PnP |
| Virtual (CSR 1000v and similar) | No factory certificate. Manager issues a **one-time token (OTK)** to authenticate the device to the controllers | Same options as hardware |

A device is identified by its chassis ID and its certificate serial number. That pair is
what the Validator checks against the authorized serial number list during onboarding, in
the challenge/response exchange from topic 2.

Enterprise certificates on edges are the other path: sign a certificate for the edge with
my own CA and install it, which is what the enterprise deployment guides do when the
customer's policy requires it.

*(Cisco docs - Qualified Command Reference, `show sdwan certificate`; Prescriptive
Deployment Guide, "Manual Loading of Root Certificates")*

## What I check on a device, and what the output means

| Command | What I look for |
| --- | --- |
| `show sdwan certificate installed` | The certificate the device is actually using. On hardware this is the board-id certificate: issuer, serial, validity |
| `show sdwan certificate root-ca-cert` | The root it trusts. If the issuer here is not the CA that signed the controllers, nothing will connect |
| `show sdwan certificate validity` | One line: valid from, current date, valid until. Fastest way to spot an expired certificate |
| `show sdwan certificate serial` | The certificate serial number, which is what the authorized list matches against |
| `show sdwan certificate staged` | The certificate that is waiting to be installed. A failed install leaves it here rather than in `installed` |
| `show sdwan control local-properties` | The summary I actually read first: `root-ca-chain-status`, `certificate-status`, `certificate-validity`, `organization-name`, plus the `enterprise-cert-*` fields |

The CSR view is not an IOS XE command. The qualified command reference lists `installed`,
`root-ca-cert`, `serial`, `validity`, `staged` and `reverse-proxy`, and nothing called
`signing-request`. On vEdge the form is `show certificate signing-request`, without the
`sdwan` word, which is where the confusion comes from.

The control connection error to know: **CRTVERFL** (certificate verification failed). If it
is a local error on the router, the router could not verify the controller's certificate,
and the usual cause is that the router does not have the root certificate of the CA that
signed it.

One quirk worth remembering because it will waste my time one day: if an enterprise
certificate is configured for a Catalyst 8000V through Manager, the `enterprise-cert-*`
fields in `show sdwan control local-properties` show nothing. On hardware they populate
correctly.

*(Cisco docs - Qualified Command Reference; Support document "Troubleshoot Common SD-WAN
Control and Data Plane Issues", document ID 222302)*

## Time, before anything else

A certificate can be correct and still not work, because every certificate is checked
against the clock. Cisco's guidance is that all the control components and the edges have
their time synchronized, and that configuring NTP is strongly recommended.

One command answers whether that is happening:

```
Device# show ntp associations
```

No entries means no time source. The deployment guide's procedure then configures one, in
the older form it uses for control components:

```
config terminal
 system ntp server time.google.com
 commit and-quit
```

On an IOS XE edge the equivalent is an `ntp server` line under `config-transaction`, and
`show ntp associations` is the check on both. The point is the same either way: a clock that
is far enough off validates the chain against the wrong date, and the control connection
never comes up.

*(Cisco docs - Controller Certificate Deployment Guide, "Ensure NTP is enabled")*

## The end of Symantec and DigiCert

Cisco stopped sponsoring Symantec/DigiCert control component certificates on 31 March 2023.
Existing ones stayed valid until they expired, and at that point every control connection
in the fabric fails. The migration target is Cisco PKI or an enterprise CA. DigiCert
certificates bought directly from DigiCert can still be installed using the enterprise CA
method on 20.3.6, 20.6.4, 20.7.1 and later.

This is the kind of thing that would have caught me in a real job: the fabric works for
years and then one day it does not, because a certificate nobody was watching expired.

*(Cisco docs - Prescriptive Deployment Guide, opening note)*

## Renewal is the same procedure again

A certificate that expires takes the control connections with it: with no valid certificate
on the component, the control connections are disabled. Manager warns long before that. The
Dashboard carries certificate warnings, and Configuration > Certificates > Controllers marks
the expiry dates in yellow or red, months ahead.

Renewal is not a separate procedure. It is the initial deployment run again: generate the
CSR, get it signed, install it. The automated Cisco PKI path from the deployment guide:

1. Administration > Settings, next to Controller Certificate Authorization, click Edit.
2. Review the settings for accuracy, click Save.
3. Configuration > Certificates, Controllers tab.
4. On the far right of each component, select ... and Generate CSR.
5. Manager retrieves and installs the signed certificates. Verify they have been updated.

Two things to plan around. The control plane flaps briefly while certificates are replaced,
the data plane does not, and Cisco suggests a one hour maintenance window even though the
install itself takes minutes. And renew one component at a time, confirming that the control
connection dropped and reformed before starting the next, because while the change is in
progress a device with the new certificate cannot talk to a device with the old one.

*(Cisco docs - Controller Certificate Deployment Guide, "Renew control component
certificates")*

## Sources

Cisco, read 15 December 2026:

- [Cisco Catalyst SD-WAN Control Components Certificates and Authorized Serial Number File,
 Prescriptive Deployment Guide - the three signing methods, the authorized lists, root
 loading, renewal, the Symantec/DigiCert note](https://www.cisco.com/c/en/us/td/docs/solutions/CVD/SDWAN/cisco-sdwan-controller-cert-deploy-guide.html)
- [Cisco Catalyst SD-WAN Certificate Management Guide, "Use an enterprise certificate with
 SD-WAN Control Components" - the Manager menu path and the CSR fields](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/26x-later/certificate-management/certificate-mgmt-guide/enterprise-cert/enterprise-cert-config-cc.html)
- [Catalyst SD-WAN Getting Started Guide, "Establish PKI trust, install root certificates,
 and activate controller mutual authentication" - note that this page is an AI-written
 summary by Cisco, so I used it as a map and took the facts from the two documents above](https://www.cisco.com/c/en/us/customer-success/cisco-catalyst-sd-wan/getting-started-guide/establish-pki-trust--install-root-certificates--and-activate-con.html)
- [Cisco IOS XE Catalyst SD-WAN Qualified Command Reference, troubleshooting commands -
 `show sdwan certificate` variants, the SUDI and one-time-token explanation](https://www.cisco.com/c/en/us/td/docs/routers/sdwan/command/iosxe/qualified-cli-command-reference-guide/m-troubleshooting-commands.html)
- [Support, "Troubleshoot Common SD-WAN Control and Data Plane Issues", document ID 222302 -
 CRTVERFL and what to check first](https://www.cisco.com/c/en/us/support/docs/routers/sd-wan/222302-troubleshoot-common-sd-wan-control-and-d.html)
- [Support, "Install Manual Certificate for SD-WAN Controllers"](https://www.cisco.com/c/en/us/support/docs/routers/sd-wan/220383-install-manual-certificate-for-sd-wan-co.html)
- [Support, "Enable SDWAN Controllers Certificate Renewal via Manual Method"](https://www.cisco.com/c/en/us/support/docs/wan/dpt/220426-sd-wan-controllers-certificate-renewal-v.html)
