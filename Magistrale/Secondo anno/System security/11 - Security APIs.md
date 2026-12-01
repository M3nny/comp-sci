In this chapter we're going to talk about how **security APIs** (the interfaces between a host machine and a trusted device such as an HSM, smart card or token) can be _misused even when the hardware is tamper resistant_.
>Two case studies follow, plus a proposed fix.

#### Case study: PIN verification in ATM networks
**Hardware Security Modules (HSMs)** are tamper-resistant devices used in the ATM bank network.

Their APIs manage keys, decrypt and re-encrypt PINs, and check PIN validity.
![[PIN verification infrastructure (old protocol).png|378]]

The PIN travels encrypted from the ATM to the acquiring bank, through the switches, to the issuing bank, and is re-encrypted under a different key at each hop ($k_1$ to $k_4$).

**How `PIN_V` works**
The call is `PIN_V(EPB, vdata, len, dectab, offset)`, where the _encrypted PIN block_ (EPB) holds the typed PIN.

The HSM:
- Decrypts the EPB and checks its format
- Encrypts `vdata` (the card data) with a PIN-derivation key
- Takes the leftmost `len` hex digits and decimalizes them via `dectab`, a table mapping hex digits to decimal ones
- Adds the `offset` digit by digit modulo 10, and compares the result to the typed PIN

**The decimalization attack**
The attacker is an insider who can call `PIN_V` with arbitrary parameters.

The attack runs in two steps:
- _Detect a digit_: changing one entry of `dectab` (for example, mapping 0 to 1) alters the computed PIN only if that digit occurred in the derived value, a change in the result (`true` becoming `false`) therefore reveals that the digit is present
- _Locate it_: by adjusting the `offset` to compensate for the change at a given position, the attacker sees whether `true` is restored, if it is, both the value and the position of the digit are known

**Impact**
- The attack works on real devices
- It needs on average about 14.5 calls for 4-digit PINs and 19.3 calls for 5-digit PINs
- Once a PIN is recovered, old (magstripe) cards can be cloned, so thousands of PINs could leak in a lunch break
- It remains relevant in countries where chip cards are not yet widespread

### Case study: PKCS#11
PKCS#11 is the standard API for cryptographic devices.

Keys have **attributes** (`sensitive`, `encrypt`, `decrypt`, `wrap`, `unwrap`, `extractable`, and so on) and are referenced through **handles**, so the application never sees the key itself.

`sensitive` keys _must never be readable in plaintext outside the device_, and all crypto operations happen inside it.
The threat scenario is a compromised host from which the attacker extracts keys and then clones the device.
![[Key management example.png|400]]

Keys can be created inside the token, exported encrypted under another key (`WrapKey`), and re-imported (`UnwrapKey`).

**The wrap-then-decrypt attack**
If one key has both `wrap` and `decrypt` set, the attacker can:
- Ask the device to wrap a sensitive key under that key
- Ask the device to decrypt the resulting ciphertext with the same key, which yields the sensitive key in the clear
![[Wrap-then-decrypt attack.png|424]]

**Real devices**
A formal-verification tool (_Cryptosense Analyzer_) works in four steps:
1. Reverse engineering the device
2. Model checking
3. Generating an attack
4. Executing it

![[Cryptosense analyzer.png|454]]

Applied to many commercial tokens and smartcards, it found attacks on a large share of them, including the RSA SecurID 800.
>PKCS#11 is still flawed after 20+ years.

## Fixes and the cloud HSM scenario
Existing fixes include the following.

**API changes**
Proposals exist in the literature but were never adopted in PKCS#11, proprietary fixes break standard compliance.

**Operational measures**
Offline key management, no key wrapping in production, and local monitoring or filtering of API calls.

**The `wrap_with_trusted` attribute**
Keys may only be _wrapped under trusted keys_ flagged by the Security Officer.
This is secure in principle, but the docs give no guidance on how to generate and manage trusted keys, or on what happens if a trusted key is also flagged `wrap` + `decrypt`.

Now, **why cloud HSMs make this worse?**
With HSMs offered as a service, standard APIs are required (no proprietary fixes), offline key management is not possible, and API-level filters are absent.
The new attacker model is that a vulnerability in a single application exposes the full (flawed) PKCS#11 API.

### A formally verified secure configuration
This is the first PKCS#11 configuration that stays fully API-compliant, implemented on a real cloud HSM and backed by a formal model with an automated proof.

**User roles**
- _Normal Users (NU)_: run production applications and have the full crypto API, but no attack should be possible through them
- _Key Managers (KM)_: create and manage candidate trusted keys
- _Security Officer (SO)_: an admin who cannot do crypto but marks keys as `trusted`
>KMs and the SO are used only by management apps or humans.

**Key sharing**
KMs generate candidate wrapping keys and share them with NUs.
NUs can use these keys but cannot change their attributes (for example, they cannot make them `decrypt` keys).
>Sharing is not part of PKCS#11 but can be added at the cloud/admin layer.

**The five rules**
1. _Sensitive keys_ generate with `wrap_with_trusted` set, or `extractable` unset
2. _Trusted keys_: the SO sets `trusted` only on candidate keys generated by KMs
3. _Roles of candidate keys_: they admit only `wrap` and `unwrap` for their whole lifetime
4. _Management of candidate keys_: generate with `extractable` unset, so they are never wrapped
5. _Freshness_: generate candidate keys inside the device

**Implementation**
_AWS CloudHSM_ provides the needed sharing capability (shared users can use a key but not change its attributes), so the configuration is straightforward to deploy.

The analysis assumes the worst case in which all keys are shared, other providers (Utimaco, Microsoft, Google at the time, IBM) lacked public documentation, PKCS#11 support, or the required form of key sharing.

**Formal analysis**
A significant subset of PKCS#11 was modelled in the _Tamarin prover_: symmetric crypto, wrapping, the `wrap_with_trusted` and `trusted` attributes, and user roles with key sharing.

Security is proved automatically for an _unbounded_ number of users, keys and sessions.

The key lemma, `SecrecyTrusted`, states that any key that is ever marked `trusted` is never learned by the attacker.

**Takeaway**
_Even tamper-resistant hardware is only as secure as its API_: flawed APIs allow PIN and key extraction, careful configuration plus formal verification can restore security without breaking standards.

