# Week 8 — Model-Driven Programmability: YANG

Student: FAN CHENHAO  
Student ID (last 4 digits): `3161` (`NN = 61`)  
IPv4 Allocation: `10.61.0.0/16`  
IPv6 Allocation: `fd00:3161::/32`  

---

## Lab Wrap-up

### 1. Why is an interface's type an identityref, not an enumeration? What can IANA do without changing ietf-interfaces?
An enumeration freezes every legal value inside ietf-interfaces.yang at publication time. Making type an identityref lets external modules derive new identities from a shared base without touching RFC 8343. Running grep -n "identity ethernetCsmacd" located it at line 163 of iana-if-type.yang, which means IANA can register new media types there while ietf-interfaces.yang stays untouched.

### 2. Why is IPv4 added to interfaces by a separate module's augment, rather than written into ietf-interfaces?
Not every interface carries IP. Pure Layer 2 switch ports or specialized links still use ietf-interfaces, so ietf-ip uses augment /if:interfaces/if:interface: to bolt ipv4 and ipv6 onto the list only where needed. Splitting them also lets new address-family or vendor extensions plug into /interfaces/interface later without editing the core module.

### 3. interfaces.json is valid as configuration and invalid as a device's full data. What's missing, and who supplies it?
With -t config, yanglint checked interfaces.json and returned VALID. Dropping -t config treats the file as the full <operational> view, so yanglint immediately failed on eight missing mandatory state leaves across eth1 and lo0: admin-status, oper-status, if-index, and statistics/discontinuity-time. Those are config false nodes populated by the device itself at runtime, not by client configuration.

### 4. Which mistakes does pyang --strict find, and which only yanglint? Why can't pyang find the second kind?
pyang --strict audits the schema file itself: syntax, missing descriptions, broken imports, invalid XPath statements, and RFC 7950 style rules. Data errors only show up in yanglint: out-of-range prefix-length 33, unknown identity iana-if-type:ethernet, malformed IP 10.61.1.300, missing list key name, missing passphrase, or a dangling leafref to VLAN 99. pyang never parses runtime JSON or XML payloads, so it cannot catch bad instance data.

### 5. Which breaking change did --check-update-from miss? What would have caught it?
In Step 7, pyang --check-update-from caught adding mandatory true to passphrase and caught removing hidden, yet exited 0 when passphrase length narrowed from 8..63 to 12..63. Tightening a string length breaks existing valid configs with 8–11 character passphrases. Re-validating a saved corpus of previously valid JSON/XML data with yanglint against the new module, or running a schema check that flags narrowed ranges or lengths, would catch it.

---

## Assignment (G5) — Explain it

### 1. Which rules could you not express in YANG, or only awkwardly? Where should they live instead, and why there?
Testing 10.61.40.5/24 (host bits set) against wic2005-intent.yang via validate.py returned VALID, because inet:ipv4-prefix allows non-zero host bits and my pattern only constrains the 10.61. prefix and /16 to /32 mask length. Sending the exact same prefix to POST /api/v1/acl/entries on labapi.py returned 422 ("src must be a network in CIDR form, such as 10.0.10.0/24") from ipaddress.ip_network(v, strict=True).

Checking zero host bits across every /16 to /32 mask in YANG 1.1 would take an ugly regex enumeration per prefix length, and YANG also cannot check whether student_id_last4 matches the running server's --id or whether live switch state conflicts with an intent. Those belong in Python (sync.py's normalize_acl() with strict=True and the controller API), where real CIDR math and runtime state live.

### 2. Your address rule is about your own block. How would one model, shared by the whole class, express "addresses from the owner's block"?
A shared class module cannot hardcode 10.61. One clean approach is leaving the base model typed as inet:ipv4-prefix and having each student or site apply a small deviation (or an augmenting module) that adds their own 10.NN. pattern restriction. Alternatively, the intent container can carry an owner-block leaf and enforce matching prefixes via must, though general arbitrary-mask subnet containment is still cleaner in server-side policy than in XPath 1.0 string slicing.

### 3. In Week 7's lab API, which data would be config false if it had a YANG model? Name three things.
Looking at labapi.py, three clear read-only runtime datasets are device inventory entries from /api/v1/devices (name, site, model, mgmt_ip, os_version), which are discovered hardware attributes the client only reads; the server-assigned ACL entry id (next_acl) returned when creating a rule via POST /api/v1/acl/entries; and audit records from /api/v1/lab/audit (seq, time, method, path, status, change) along with per-token rate-limit bucket counters.

### 4. Week 7's API answered a bad VLAN with a 422. If the API validated against your model, what would that answer tell the client that it can't now?
Right now labapi.py returns a flat English string like {"error": "id must be a VLAN number from 1 to 4094"}. Validating against wic2005-intent.yang (such as RESTCONF ietf-restconf:errors backed by libyang) gives the client the exact schema path (/wic2005-intent:intent/vlan/id), a machine-readable error-tag, and the specific violated constraint (range 2..4094 vs pattern vs must error-message). Better yet, clients can read the YANG module upfront and fail locally, just like validate.py does, instead of discovering rules by hitting 422.

### 5. Which change in G4 would break your sync.py, or someone else's client — and why didn't yours?
Revision 2 adds an optional leaf log (type boolean) inside acl-entry, so pyang --check-update-from reports COMPATIBLE. sync.py ignores log when intent.yaml omits it, to_json() only emits log when present, and existing intents still validate cleanly. By contrast, my scratch test added mandatory true to log (flagged by pyang as "the mandatory node log is illegally added"). That change, or removing protocol, would immediately break sync.py at the validate() gate because none of the existing intent.yaml ACL entries include a log key.

### 6. Your network later gains a measured value for each entry, such as the round-trip time to a server. Is it configuration or state? How is that marked in YANG, and which NMDA datastore would you read it from?
Measured round-trip time is operational state because devices measure it and operators never configure it. In YANG it sits inside the entry list with config false. Under NMDA (RFC 8342), clients read it from <operational>, never from <running> or <candidate>.

---

## AI use

- **Level**: Level 3 (Open)
- **Tools**: Antigravity
- **Scope**: Assisted with code, troubleshooting and other guidance.
