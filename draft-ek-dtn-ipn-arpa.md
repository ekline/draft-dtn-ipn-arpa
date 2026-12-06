---
title: "The bp7.arpa Zone and SVCB Discovery for IPN Nodes"
abbrev: "BPv7 IPN Discovery with SVCB"
category: std

docname: draft-ek-dtn-ipn-arpa-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date:
v: 3
area: ""
workgroup: "Delay/Disruption Tolerant Networking"
keyword:
 - DTN
 - BP
 - IPN
 - DNS
 - SVCB
venue:
  group: "Delay/Disruption Tolerant Networking"
  type: ""
  mail: "dtn@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/dtn/"
  github: "ekline/draft-dtn-ipn-arpa"
  latest: "https://ekline.github.io/draft-dtn-ipn-arpa/draft-ek-dtn-ipn-arpa.html"

author:
 -
    fullname: Erik Kline
    organization: Aalyria Technologies, LLC
    email: ek.ietf@gmail.com

normative:
  RFC1034:
  RFC3172:
  RFC3629:
  RFC3986:
  RFC4035:
  RFC6672:
  RFC8552:
  RFC9171:
  RFC9364:
  RFC9460:
  RFC9758:
  TCPCL: RFC9174

informative:
  RFC1918:
  RFC2308:
  RFC6116:
  RFC6303:
  RFC6840:
  RFC7116:
  RFC8126:
  RFC8375:
  RFC8767:
  RFC9076:
  RFC9461:
  RFC9520:
  QBCL: I-D.ek-dtn-qubicle
  BIND-ARM:
    title: "BIND 9 Administrator Reference Manual"
    author:
      - org: Internet Systems Consortium
    date: false
    target: https://bind9.readthedocs.io/en/latest/chapter3.html
  IANA-NS-REQS:
    title: "Technical requirements for authoritative name servers"
    author:
      - org: IANA
    date: false
    target: https://www.iana.org/help/nameserver-requirements


--- abstract

This individual draft proposes bp7.arpa, a DNS namespace for discovery
using Bundle Protocol version 7 identifiers.  It defines one mapping:
a BP Agent that knows an IPN destination can query a Service Binding
(SVCB) record set for an ingress willing to receive bundles for that
node.  The ingress can be the node itself or a relay.  The draft
proposes a service parameter to advertise the TCP Convergence-Layer
Protocol version 4 (TCPCLv4) and another to name the BP peer expected
at an offered endpoint.  Discovery does not change the bundle's
destination or establish a route to it.

--- middle

# Introduction

A Bundle Protocol Agent (BP Agent) using version 7 (BPv7) {{RFC9171}}
can know a destination endpoint identifier (EID) without knowing a
network host or an allocator's DNS domain.  This draft develops one
option for working group discussion: a common starting point in
`bp7.arpa.` and one scheme-specific DNS question.  It defines only
the IPN mapping.

An eligible Allocator Identifier A has one optional parent-zone
configuration at `A.bp7.arpa.` for all schemes.  Beneath it,
`X.A.bp7.arpa.` is a shared numeric suffix.  X has no scheme-independent
meaning.  An NS delegation at that suffix delegates all its scheme
children.  Neither a separate zone per number nor a separate zone per
scheme is required.

For IPN, X is a Node Number.  A future specification might define
`_imc.X.A.bp7.arpa.` or `_iac.X.A.bp7.arpa.`.  This draft defines
neither name and assumes no correspondence among their groups or with
an IPN node.  IPN discovery does not query another scheme.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

An ipn URI contains a Fully Qualified Node Number (FQNN) and a Service
Number {{RFC9758}}.  The FQNN is the pair (Allocator Identifier, Node
Number), written (A,N).  Each component is a 32-bit unsigned integer.
The Service Number identifies a service on the node.  It is not a
transport port.

An *ingress* is a convergence-layer (CL) endpoint willing to receive
bundles for the identified IPN node.  It can be on that node or on a
relay that forwards toward it.  One Service Binding (SVCB) resource
record set (RRset) can advertise several ingresses.  It does not
advertise an individual BP application, a route, or a contact plan.

# IPN Ingress Discovery {#concept-of-operations}

## IPN SVCB Mapping {#discovery-model}

A BP Agent using this procedure MUST first parse and interpret the
destination EID according to {{RFC9758}}.  In the two-field text form,
the omitted Allocator Identifier is zero ({{Section 4 of RFC9758}}).
In the two-element CBOR scheme-specific part, the first integer
encodes both A and N ({{Section 6.2 of RFC9758}}).

The BP Agent MUST NOT perform DNS discovery for Null or LocalNode,
even in local DNS.  It tests the interpreted pair, not N alone:

* (0,0): `ipn:0.0.0` is Null.  If the Service Number is nonzero, the
  URI is invalid.  Treat it as Null ({{Section 3.4.1 of RFC9758}}).
* (0,4294967295): the EID denotes LocalNode.  {{Section 5.4 of RFC9758}}
  prohibits publishing LocalNode EIDs in node identification
  directories, including DNS.

Neither test matches the same N under a nonzero A.  For other EIDs,
the BP Agent MUST construct the initial question as follows:

~~~
QNAME: _ipn.N.A.bp7.arpa.    QCLASS: IN    QTYPE: SVCB (64)
~~~

Each of N and A MUST be a single unsigned decimal label in ASCII.
Use no padding, digit splitting, or leading zeroes; zero is `0`.
The initial query name does not include the destination's
Service Number.  There is no URI host to extract, port prefix to add,
or preliminary lookup at the numeric suffix.  No PTR query is needed.

| Destination ipn URI | Initial QNAME (IN SVCB) |
|---|---|
| `ipn:978879.2.345` | `_ipn.2.978879.bp7.arpa.` |
| `ipn:978879.2.0` | `_ipn.2.978879.bp7.arpa.` |
| `ipn:16384.345` | `_ipn.16384.0.bp7.arpa.` |
| `ipn:0.16384.345` | `_ipn.16384.0.bp7.arpa.` |
| `ipn:0.0.0` | No query (Null) |
| `ipn:!.345` | No query (LocalNode) |
{: title="Questions Derived from IPN EIDs"}

Equivalent encodings give the same question.  The two URI spellings
for node 16384 yield one QNAME, usable only in locally served DNS
({{locally-served}}).

| Mapping item | IPN ingress |
|---|---|
| Scheme; RR type | `ipn`; SVCB (64), not HTTPS (65) |
| Name prefix | `_ipn` on the numeric suffix |
| Client behavior | SVCB-reliant; no implicit host or CL |
| TCPCLv4 indication | `tcpclv4` present and listed in `mandatory` |
| Expected peer Node ID | Optional `bp-node-id` per ServiceMode record |
| Automatically mandatory for TCPCLv4 | `port`, if present |
| Default port | TCP 4556 for a TCPCLv4 offer only |
{: title="IPN SVCB Mapping Summary"}

This summary follows the format of {{Appendix A of RFC9461}}.  As in
{{Section 4.1 of RFC9461}}, a client needs an explicit indication of a
protocol it supports.

## Resolving the Service {#svcb-resolution}

The BP Agent follows CNAMEs as usual ({{Section 3 of RFC9460}}).
SvcPriority zero selects AliasMode, not a preferred endpoint.
Query the AliasMode TargetName for SVCB as written, without another
`_ipn` prefix.  Apply the alias, loop, and chain-length rules in
{{Section 2.4.2 of RFC9460}} and {{Section 3.1 of RFC9460}}.  If an
RRset contains an AliasMode record, ignore its ServiceMode records.

In AliasMode, TargetName `.` advises that the service is unavailable.
In ServiceMode (positive SvcPriority), `.` means the record's owner
name in the response ({{Section 2.5 of RFC9460}}).  It does not mean
the numeric suffix with the underscore label removed.

Each ServiceMode record advertises one endpoint with its own target
and parameters.  {{Section 2.2 of RFC9460}} requires rejection of the
whole RRset if any record is malformed on the wire.  If recognized
parameters are inconsistent, reject the record;
{{Section 2.4.3 of RFC9460}} also permits rejecting that RRset.

For well-formed, self-consistent offers, ignore unknown optional keys.
Skip an offer if a mandatory key or its value is unsupported, or if
there is no supported transport.  Continue with the other compatible
records ({{Section 8 of RFC9460}}).

Prefer smaller positive SvcPriority values among compatible records.
The BP Agent SHOULD randomly shuffle records tied at one priority
({{Section 2.4.1 of RFC9460}}).  It can try another compatible
endpoint if a connection fails.  There is no weight or guaranteed
traffic split; the RRset is not an instruction to send multiple copies.

This EID-derived procedure is SVCB-reliant: without a usable
ServiceMode result it supplies no candidate.  The BP Agent MUST NOT
substitute addresses at the numeric suffix or a bare AliasMode target,
a legacy SRV lookup, or another scheme as fallback for this procedure.
This does not change ordinary TCPCL configuration or SRV use elsewhere.

## TCPCLv4 Service Parameter {#tcpcl-binding}

The proposed SvcParamKey `tcpclv4` advertises {{TCPCL}} over TCP at
this ServiceMode record's effective TargetName and port.  Its canonical
presentation is the standalone key `tcpclv4`.  An explicitly empty
value (`tcpclv4=""`) has the same encoding.  The wire value is exactly
zero octets.  A nonempty value is malformed.  The key can appear only
once; the presentation and wire rules of {{Section 2.1 of RFC9460}}
and {{Section 2.2 of RFC9460}} apply.

A publisher offering this binding MUST include `tcpclv4` and list it
in `mandatory`.  The list can also contain other keys.  A BP Agent
MUST require both the marker and its membership in the list to select
a record for TCPCLv4.  When `mandatory` lists `tcpclv4`, a client
that does not recognize the key skips that record.  A bare target, a
port number, or an ALPN string alone does not advertise TCPCLv4.

For this binding, `port` is automatically mandatory if present
({{Section 7.2 of RFC9460}}; {{Section 8 of RFC9460}}).  The BP Agent
uses the specified TCP port in the range 1 through 65535.  It MUST NOT
connect to port zero; skip that offer rather than substituting a
default.  Only an omitted `port` selects TCP 4556
({{Section 8.1 of TCPCL}}).  Resolve the effective target's A and/or
AAAA records.  Publishers and clients can use `ipv4hint` and `ipv6hint`
as optional address hints under {{Section 7.3 of RFC9460}}.  Hints
are not peer identities.

Open TCP to the selected endpoint and exchange TCPCL Contact Headers.
Check the version and negotiate the use of TLS before the rest of
session establishment ({{Section 4 of TCPCL}}).  DNS does not
negotiate the session or start TLS before the Contact Headers.

A future specification can advertise another CL with an ALPN or a
different SvcParam in a separate ServiceMode record at the same owner.
That record must not assert `tcpclv4` unless it offers this binding.
The individual QBCL draft {{QBCL}} (work in progress) instead proposes
`_qbcl.<hostname>` for a known host and CL.  Neither lookup requires
the other.  This document defines no TCPCL ALPN or QBCL binding.

## Expected Peer Node ID {#bp-node-id}

The optional `bp-node-id` SvcParamKey names the peer expected at one
ServiceMode record's effective TargetName and port.  It neither selects
a CL nor triggers another lookup.  Do not take the ID from an AliasMode
record or a different offer.

Publish one concrete BP Node ID, not a list or an EID pattern
({{Section 4.2.5.2 of RFC9171}}).  Its scheme or allocator can differ
from the destination's.  The administrative EID is one choice; IPN
does not require Service Number zero ({{Section 5.3 of RFC9758}}).
Null and LocalNode MUST NOT be advertised as peer IDs.

The presentation value is one character-string
({{Section 2.1 of RFC9460}}).  After decoding it, the wire value is the
UTF-8 octets {{RFC3629}} of the URI {{RFC3986}}.  Preserve URI percent
escapes; add no inner length or terminator.  Thus
`bp-node-id="ipn:978879.101.0"` has a 16-octet value without quotes.
An empty value, invalid UTF-8, or invalid URI syntax is malformed
({{svcb-resolution}}).  A well-formed URI that the client cannot use
as a remote Node ID, including Null or LocalNode, cannot satisfy an
identity check.  An unsupported scheme alone is not a wire error.

To require the identity check, include `bp-node-id` in `mandatory`,
for example `mandatory=tcpclv4,bp-node-id`.  Only list a key present
in the record ({{Section 8 of RFC9460}}).  When the record or policy
requires the advertised check, the BP Agent MUST NOT forward based on
that offer unless the check succeeds ({{cl-peer-identity}}).  A
hostname match is no substitute.  Otherwise, policy can permit
hostname authentication without using this parameter.  Omission
supplies no expected ID.  A caller that needs one must have an
independent trusted expectation or skip the offer.

## Examples {#examples}

A fictional space agency operates two ingress relays with onward
routes to the mission operations center (node 1), mars-orbiter
(node 2), and lunar-lander (node 3).  The agency uses
one public DNS view; its internal routes and contact arrangements
need no DNS overrides.  The allocator identifiers here and in
{{managing-allocator-ranges}} are from the documentation Example
Range, not requests for public provisioning.  The excerpts use the
proposed `tcpclv4` and `bp-node-id` mnemonics and omit SOA, NS, and
DNSSEC records.

~~~ dns
$ORIGIN space-agency.example.
$TTL 3600
relay-a IN A    192.0.2.10
relay-a IN AAAA 2001:db8::10
relay-b IN A    192.0.2.11
relay-b IN AAAA 2001:db8::11
~~~
{: #relay-addresses title="Ingress Relay Addresses"}

### Direct ServiceMode Records

~~~ dns
$ORIGIN 978879.bp7.arpa.
$TTL 3600
; ipn:978879.2.345 -- mars-orbiter, via either relay
_ipn.2 IN SVCB 1 relay-a.space-agency.example. (
                   mandatory=tcpclv4 tcpclv4
                   bp-node-id="ipn:978879.101.0" )
_ipn.2 IN SVCB 1 relay-b.space-agency.example. (
                   mandatory=tcpclv4 tcpclv4 port=4556
                   bp-node-id="ipn:978879.102.0" )
~~~

For `ipn:978879.2.345`, the BP Agent queries `_ipn.2.978879.bp7.arpa.`
for SVCB.  Both records offer TCP port 4556, one by default and one
explicitly.  If the BP Agent selects relay-a, it can connect to
`[2001:db8::10]:4556` or `192.0.2.10:4556` ({{relay-addresses}}).
The relay forwards under agency policy.  A successful connection does
not show that the spacecraft is currently reachable.

### Shared Ingress via CNAME or AliasMode {#shared-ingress}

As an alternative to direct publication, the agency places a CNAME at
each complete service owner.  A CNAME at the numeric parent would not
redirect its children ({{Section 3.6.2 of RFC1034}}).  A CNAME and
an SVCB RRset cannot coexist at the same owner.

~~~ dns
$ORIGIN 978879.bp7.arpa.
$TTL 3600
; ipn:978879.1.345 -- mission operations center
_ipn.1 IN CNAME ipn-ingress.space-agency.example.
; ipn:978879.2.345 -- mars-orbiter
_ipn.2 IN CNAME ipn-ingress.space-agency.example.
; ipn:978879.3.345 -- lunar-lander
_ipn.3 IN CNAME ipn-ingress.space-agency.example.
~~~

The resolver follows the CNAME to the shared RRset.  The agency can
change relay selection for all three destinations in one place:

~~~ dns
$ORIGIN space-agency.example.
$TTL 3600
ipn-ingress IN SVCB 1 relay-a ( mandatory=tcpclv4 tcpclv4
    bp-node-id="ipn:978879.101.0" )
ipn-ingress IN SVCB 1 relay-b ( mandatory=tcpclv4 tcpclv4
    bp-node-id="ipn:978879.102.0" )
~~~

Instead of the CNAME for node 2, the agency can use this AliasMode
record.  The next SVCB question is for
`ipn-ingress.space-agency.example.` and returns the same relay pair
on TCP 4556.

~~~ dns
$ORIGIN 978879.bp7.arpa.
$TTL 3600
; ipn:978879.2.345 -- alternative to the CNAME
_ipn.2 IN SVCB 0 ipn-ingress.space-agency.example.
~~~

# Operational Considerations

## Discovery Results and Failures {#discovery-results}

A negative answer concerns the name at the end of any alias chain
({{Section 2 of RFC2308}}).  NXDOMAIN means that name does not exist.
NODATA means the lookup found no RRset of the requested type for that
name (response code NOERROR).  A positive SVCB answer can contain
offers that the BP Agent cannot use.
A timeout, SERVFAIL, or validation failure does not establish that the
service is absent ({{bpa-validation}}).

None of these outcomes invalidates the EID or requires bundle deletion.
Independent forwarding information, such as static routes and known CL
contacts, remains usable under the BP Agent's policy.  Discovery does
not guarantee acceptance or eventual delivery.  The bundle retains its
original destination EID when sent to a relay.

## Caching and Operation During Disruption {#caching}

Resolvers cache positive and negative answers and resolution failures
({{RFC1034}}; {{RFC2308}}; {{RFC9520}}).  A negative answer to a
refresh is a completed lookup, not a timeout.  For a retained
candidate, the earliest expiry among the alias, SVCB, and address
RRsets actually used limits its freshness.  Copying it into a
forwarding table does not refresh it.  TTL expiry does not require
closing an established CL session or deleting a bundle.

If refresh fails during disruption, explicit policy governs continued
use of an expired result.  Endpoints or administrative control may
have changed.  This differs from a resolver serving stale DNS data
under {{RFC8767}}.  A signature has its own validity period, which also
limits the TTL of authenticated data ({{Section 5.3.1 of RFC4035}};
{{Section 5.3.3 of RFC4035}}).  Retention does not extend that period.

## Locally Served Namespaces {#locally-served}

Local discovery for allocator zero or an Experimental Use Allocator
Identifier ({{publication-restrictions}}) requires explicit DNS
configuration.  A resolver can serve the subtree locally or send
queries to a configured server.  This draft requests neither automatic
resolver behavior nor additions to the IANA "Locally-Served DNS Zones"
registry {{RFC6303}}.

The signed public hierarchy can authenticate the absence of a public
name, not a conflicting local answer.  A validator can authenticate a
signed local zone with a configured local trust anchor
({{Section 7 of RFC6303}}; {{Section 5.10 of RFC6840}}).  Configure
trust where validation occurs, including at an independently validating
BP Agent.  Explicit policy can accept unsigned local data; that is not
successful DNSSEC validation.

Scope local trust and resolution to the relevant subtree, not all of
bp7.arpa.  Keep queries within that scope even if local resolution
fails.  Public fallback cannot supply local data and can disclose the
queried identifiers ({{RFC6303}}; {{privacy}}).  Partition DNS caches
by local network or flush them on network changes
({{Section 12 of RFC9460}}).  A retained local candidate is usable
only in the DNS view and trust context that produced it.

## Managing Allocator Ranges {#managing-allocator-ranges}

Each identifier in an allocator range has its own name beneath
`bp7.arpa.` ({{Section 3.2.1 of RFC9758}}).  In this example, the
agency requests one parent-side DNAME per identifier to keep both
subtrees in its existing zone ({{provisioning-alternatives}}):

~~~ dns
$ORIGIN bp7.arpa.
$TTL 3600
974848 IN DNAME 974848.space-agency.example.
974849 IN DNAME 974849.space-agency.example.
~~~

Neither target needs to be a zone cut.  Relay names are relative to
the agency's zone.  Here relay-a also listens on TCP port 4557.

~~~ dns
$ORIGIN space-agency.example.
$TTL 3600
; ipn:974848.2.345
_ipn.2.974848 IN SVCB 1 relay-a ( mandatory=tcpclv4 tcpclv4
    port=4557 bp-node-id="ipn:978879.101.0" )
_ipn.2.974848 IN SVCB 2 relay-b ( mandatory=tcpclv4 tcpclv4
    bp-node-id="ipn:978879.102.0" )
; ipn:974849.2.345
_ipn.2.974849 IN SVCB 1 relay-b ( mandatory=tcpclv4 tcpclv4
    bp-node-id="ipn:978879.102.0" )
_ipn.2.974849 IN SVCB 2 relay-a ( mandatory=tcpclv4 tcpclv4
    bp-node-id="ipn:978879.101.0" )
~~~

For `ipn:974848.2.345`, DNS redirects `_ipn.2.974848.bp7.arpa.` to
`_ipn.2.974848.space-agency.example.`.  Its preferred offer leads to
`relay-a.space-agency.example.` on TCP 4557 ({{relay-addresses}}).
DNAME redirects descendants, not its owner {{RFC6672}}.  Distinct
target names keep the two node-2 service owners distinct.

DNS has no numeric-range syntax.  Tools such as BIND's `$GENERATE`
directive {{BIND-ARM}} produce ordinary records.

# Security Considerations

## Ingress Selection and Peer Authentication {#forwarding-policy}

Before forwarding, the BP Agent MUST verify that the selected ingress
is authorized for the original IPN destination
({{Section 12 of RFC9460}}).
An alias changes where to look, not the service being authenticated
({{Section 2.3 of RFC9460}}).  The BP Agent also checks that the live
peer meets the CL's authentication requirements and configured policy.

Under configured forwarding policy, a validated discovery chain can
bind the original FQNN to a specific ingress.  Independent trusted
configuration can establish the same binding.
A certificate matching a host name or Node ID learned solely from
untrusted DNS does not establish authority for the destination.
Conversely, authenticating the DNS data does not authenticate the peer.

### TCPCLv4 Peer Identity {#cl-peer-identity}

In {{examples}}, the validated offer for relay-a binds destination
`ipn:978879.2.345` to the expected peer Node ID `ipn:978879.101.0`.
To use that binding, the BP Agent MUST perform both checks:

1. Compare the Node ID in the peer's SESS_INIT with `bp-node-id` in
   the selected record using the URI comparison rules in
   {{Section 4.4.1 of TCPCL}}.  For IPN, compare all three decoded
   components, including the Service Number
   ({{Section 6.4 of RFC9758}}).
2. Authenticate the Node ID from SESS_INIT against the peer's
   certificate under {{Section 4.4.4.3 of TCPCL}}.  The DNS value does
   not replace SESS_INIT as the certificate reference identifier.

A missing or different peer Node ID fails the first check even if the
certificate authenticates another ID.  If TCPCL permits the session
to continue with an unexpected ID, associate it with the ID received,
not the one expected ({{Section 4.6 of TCPCL}}).  A required TCPCL
certificate check that fails still terminates the session.

When policy calls for network-level authentication, the authorized
relay hostname supplies the DNS-ID reference identifier
({{Section 4.4.4.2 of TCPCL}}).  In this example, TLS server_name, if
sent, names `relay-a.space-agency.example`, not the underscored query
name ({{Section 4.4.3 of TCPCL}}).  An alias or address change does
not by itself change the expected Node ID or hostname.  Retrying
another offer does not relax TLS or peer checks.

## DNSSEC {#dnssec}

Forged discovery data can redirect connections and bundle transfers.
DNSSEC {{RFC9364}} authenticates data origin and integrity, not service
availability (see also {{Section 7.1 of RFC6116}} on ENUM).

Operators publishing public discovery data SHOULD provide DNSSEC
authentication of that data, including its chain of trust.  This
covers every RRset used: CNAME, DNAME, SVCB (in either mode), and
addresses, including data outside bp7.arpa.  Signing the parent does
not authenticate child or external zones.  Validating SVCB does not
authenticate accompanying address RRsets.  A CNAME synthesized from a
validated DNAME needs no signature of its own; the validator checks
the substitution ({{Section 5.3.1 of RFC6672}}).

### Validation by BP Agents {#bpa-validation}

BP Agents using public discovery SHOULD use DNSSEC validation, either
locally or through a trusted validating resolver.  The resolver and
the channel to it need to meet {{Section 4.9.3 of RFC4035}} when the
BP Agent relies on that resolver for validation.

{{Section 4.3 of RFC4035}} distinguishes secure, insecure, bogus, and
indeterminate RRsets.  An insecure result means the validator has
established that no chain reaches the RRset from any configured trust
anchor, for example at a proven unsigned delegation.  Signatures can
still be present.  Missing required signatures can make a result
bogus.  Indeterminate means the validator cannot tell whether to
expect signatures.

A missing authentication indication does not tell the BP Agent which
state applies.  Configured policy governs acceptance of insecure data
and results whose status is unknown to the application, subject to
{{forwarding-policy}}.  A known validation failure is a failure of
that discovery path; it is not a reason to accept the same data
without validation.  A BP Agent can retrieve data for independent
validation.  {{locally-served}} addresses local trust.

## Privacy and Resource Consumption {#privacy}

Public records link destinations to ingress addresses and, when
`bp-node-id` is present, to a relay's BP identity.  They need not
expose onward routes or contacts ({{examples}}).  Queries can reveal
which destinations a BP Agent tries to reach and when.  DNSSEC does
not provide confidentiality {{RFC9076}}.

Traffic for many distinct FQNNs can consume resolver, memory, and
connection resources.  Implementations SHOULD bound outstanding
discovery work, retained discovery state, and connection attempts.

# IAB Considerations

This document requests IAB approval under {{Section 3 of RFC3172}} for
`bp7.arpa.` as an infrastructure namespace for DNS discovery using
BPv7 identifiers under a shared allocator hierarchy.  This draft
defines its IPN mapping ({{discovery-model}}).  The precedent is
e164.arpa, where ENUM derives DNS names from E.164 numbers {{RFC6116}}.

# IANA Considerations

## Creation of bp7.arpa {#creation-of-bp7-arpa}

Following IAB approval under {{Section 3 of RFC3172}}, IANA is
requested to create `bp7.arpa.` in `arpa.` and add it to the .ARPA
Zone Management listing.  Its usage is DNS discovery for BPv7
identifiers under the shared allocator hierarchy; the reference is
this document.

IANA is requested to arrange ongoing administration, including request
processing ({{allocator-dns-provisioning}}), as approved by the IAB.
The bp7.arpa operator provisions and operates the zone; IANA need not
operate the authoritative servers itself.  The operator MUST sign the
public bp7.arpa zone with DNSSEC and maintain a chain of trust through
`arpa.`.  For the recommendation to other operators, see {{dnssec}}.

## Publication Restrictions {#publication-restrictions}

A populated `0.bp7.arpa.` subtree MUST NOT be published in the public
bp7.arpa hierarchy.  The same prohibition applies to each allocator
subtree for an Experimental Use Allocator Identifier.  It covers
records at or beneath the allocator name, NS delegations, and
redirections (including CNAME, DNAME, and SVCB AliasMode) that would
expose discovery data.  The public zone omits these names.  Queries
receive ordinary negative answers with normal DNSSEC processing.
This draft does not request an insecure delegation like that for
home.arpa ({{Section 6.2 of RFC8375}}; {{Section 7 of RFC8375}}).

These are discovery restrictions, not changes to {{RFC9758}} or to any
allocation.  Local DNS MAY serve the following subtrees within the
intended scope ({{locally-served}}):

* Zero is the Default Allocator.  The restriction covers assigned Node
  Numbers, Private Use Node Numbers 1 through 16383, and Node Numbers
  2097152 through 268435455 reserved for Private or Experimental Use
  ({{Section 9.2 of RFC9758}}; {{Section 3.2.1 of RFC7116}}).  Public
  support would need procedures for existing node allocations, private
  ranges, and local data.  Local service is analogous to reverse zones
  for {{RFC1918}} addresses ({{Section 4.1 of RFC6303}}).

* Experimental Use Allocator Identifiers are 1073741824 through
  2147483647 inclusive (0x40000000 through 0x7FFFFFFF;
  {{Section 9.1 of RFC9758}}).  Independent experiments can reuse them
  ({{Section 4.2 of RFC8126}}); no one public mapping represents them
  all.

## Allocator DNS Provisioning {#allocator-dns-provisioning}

IANA and the bp7.arpa operator are requested to maintain a procedure
that links each request for `A.bp7.arpa.` to A's entry in the "'ipn'
Scheme URI Allocator Identifiers" registry ({{Section 9.1 of RFC9758}}).
They determine the interface, storage format, and presentation.  DNS
provisioning is optional at assignment or later.  An assignment remains
valid without it.  Only identifiers assigned for operational use are
eligible for public provisioning.  The exclusions in
{{publication-restrictions}} apply.  Unassigned or reserved identifiers
and the Example Range (974848 through 978943) also do not qualify.

### Request Authorization {#request-authorization}

Requests to create, update, or remove NS, DNAME, or DS records for an
eligible Allocator Identifier are subject to the same administrative
authority and requester-verification procedures that IANA applies to
changes to the corresponding allocator registry entry.  This includes
conversion between NS delegation and DNAME redirection.  DNS changes
do not require a new review of the numeric allocation.

### Provisioning Alternatives {#provisioning-alternatives}

One request can cover several identifiers in the requester's
allocation.  For each identifier the requester specifies one parent
configuration:

NS delegation:
: The requester supplies the names of the authoritative servers,
  addresses needed for glue, and any DS records ({{ds-management}}).

DNAME redirection:
: The requester supplies the fully qualified target name
  ({{managing-allocator-ranges}}).

A parent-side DNAME cannot coexist with delegation NS or DS records at
the same name ({{Section 2.3 of RFC6672}}).

The allocator's authorized DNS administrators manage discovery
records and further delegations.  Neither IANA nor the bp7.arpa
operator provisions individual Node Numbers under these procedures.
The operator checks requests under its published technical procedures.
IANA's requirements for delegations {{IANA-NS-REQS}} provide
background for NS requests; {{RFC6672}} applies to DNAME redirection.

### DS Records for Delegated Allocator Zones {#ds-management}

The bp7.arpa operator MUST support authenticated requests to add,
update, and remove DS records for delegated allocator zones under
{{request-authorization}}.  The child operator coordinates signing-key
changes with any necessary parent DS updates.  This support does not
require every delegated zone to be signed.

DS management applies to NS delegations, not parent-side DNAMEs.
The bp7.arpa operator signs a DNAME as data in its own zone.
Authentication at the target depends on that namespace's chain of trust.

## Underscored DNS Node Name

IANA is requested to add this entry to "Underscored and Globally
Scoped DNS Node Names" ({{RFC8552}}; {{Section 11 of RFC9460}}).
The `ipn` URI scheme already exists.

| RR Type | `_NODE NAME` | Reference |
|---|---|---|
| SVCB | `_ipn` | This document, {{discovery-model}} |
{: title="Underscored Name Registration"}

## SVCB Service Parameter Keys

IANA is requested to assign a separate number to each of the following
entries in "DNS SVCB Service Parameter Keys (SvcParamKeys)"
({{Section 14.3 of RFC9460}}).

| Field | Value |
|---|---|
| Number | TBD by IANA |
| Name | `tcpclv4` |
| Meaning | Endpoint offers Bundle Protocol TCPCL version 4 over TCP |
| Change Controller | IETF |
| Reference | This document, {{tcpcl-binding}} |
{: title="TCPCLv4 Service Parameter Registration"}

| Field | Value |
|---|---|
| Number | TBD by IANA |
| Name | `bp-node-id` |
| Meaning | Expected Bundle Protocol Node ID of the peer at this endpoint |
| Change Controller | IETF |
| Reference | This document, {{bp-node-id}} |
{: title="Expected Peer Node ID Service Parameter Registration"}
