# VPN Session Behaviour Grouping – Assessment Report

Sessions: **4000** · Gateways: **12** · Sessions with ≥1 critical/high finding: **2352** · Min group size: 40

## Metrics: proposed vs baseline

| Metric | Proposed (kmeans k=8 + behavioural refinement) | Baseline (cipher-suite string) |
|---|---:|---:|
| Groups | 15 | 55 |
| Groups ≥ min size | 15 | 25 |
| Silhouette | 0.461 | -0.1282 |
| Purity (vs config class) | 0.9447 | 0.8518 |
| Inverse purity | 0.8025 | 0.3275 |
| NMI | 0.8578 | 0.6495 |
| ARI | 0.7764 | 0.3553 |
| Coverage | 0.9945 | 0.196 |
| Weak-session coverage | 0.952 | 0.6837 |
| Systemic groups | 11 | 14 |

## Session groups and weakness profiles

### G1 — IKEv1 · Aggressive · AES-128-CBC · DH2 · PSK+XAUTH · no-PFS · no-MFA
- Sessions: 413 (10.3%) · Mean risk: 88.4 (**Critical**) · Gateways: 7 · Distinct cipher strings: 19
- Distinguishing traits: higher aggressive mode (z=2.92), higher failed auth attempts (z=1.91), lower AEAD usage (z=-1.35), lower integrity strength (z=-1.35)
- Systemic weaknesses (≥60% of sessions):
  - **W02** Weak DH group (< 2048-bit / group 1,2,5) — 97% → Require DH group 19/20/21 (ECP) or at least group 14; drop modp768/1024/1536.
  - **W03** SHA-1 / MD5 integrity or PRF — 98% → Use SHA-256/384 integrity and PRF, or an AEAD cipher (GCM/ChaCha20).
  - **W04** No Perfect Forward Secrecy — 97% → Enable PFS on child SAs / use ECDHE-only TLS suites.
  - **W05** IKEv1 Aggressive Mode (PSK hash exposure) — 98% → Disable aggressive mode; migrate remote access to IKEv2 with certificates/EAP.
  - **W06** Pre-shared key / password-only authentication — 98% → Replace PSKs with certificate auth; for users, enforce SAML/EAP with MFA.
  - **W10** No MFA on user session — 99% → Enforce MFA for all user-facing VPN profiles.
  - **W11** Split tunnelling without MFA — 96% → Disable split tunnelling for unmanaged/no-MFA profiles or force-tunnel sensitive routes.
  - **W12** Outdated VPN client (> 1 year) — 92% → Push client upgrades; block clients older than the supported baseline via posture checks.
  - **W13** Repeated failed authentication (>= 3) — 66% → Investigate brute-force/credential stuffing; add lockout and rate limiting.

### G5 — TLS-VPN · AES-128-CBC · TLS1.0 · PASSWORD · no-MFA
- Sessions: 348 (8.7%) · Mean risk: 86.0 (**Critical**) · Gateways: 5 · Distinct cipher strings: 2
- Distinguishing traits: lower TLS version (z=-3.11), lower DPD (z=-2.27), lower DH strength (z=-1.63), lower cert key strength (z=-1.58)
- Systemic weaknesses (≥60% of sessions):
  - **W03** SHA-1 / MD5 integrity or PRF — 100% → Use SHA-256/384 integrity and PRF, or an AEAD cipher (GCM/ChaCha20).
  - **W04** No Perfect Forward Secrecy — 98% → Enable PFS on child SAs / use ECDHE-only TLS suites.
  - **W06** Pre-shared key / password-only authentication — 100% → Replace PSKs with certificate auth; for users, enforce SAML/EAP with MFA.
  - **W07** Legacy TLS (1.0/1.1) for SSL-VPN — 100% → Set minimum TLS 1.2 (prefer 1.3) on the SSL-VPN portal and clients.
  - **W10** No MFA on user session — 99% → Enforce MFA for all user-facing VPN profiles.
  - **W11** Split tunnelling without MFA — 96% → Disable split tunnelling for unmanaged/no-MFA profiles or force-tunnel sensitive routes.
  - **W12** Outdated VPN client (> 1 year) — 100% → Push client upgrades; block clients older than the supported baseline via posture checks.
  - **W14** Excessive renegotiation (> 1/h, non-WireGuard) — 94% → Disable client-initiated renegotiation; check for flapping tunnels / DoS.
  - **W15** Dead Peer Detection disabled — 97% → Enable DPD/keepalives so orphaned SAs are torn down.

### G4 — IKEv1 · 3DES-CBC · DH2 · PSK · no-PFS
- Sessions: 385 (9.6%) · Mean risk: 82.4 (**Critical**) · Gateways: 5 · Distinct cipher strings: 8
- Distinguishing traits: lower cipher strength (z=-2.43), higher client age (z=1.93), higher traffic volume (z=1.89), higher session duration (z=1.79)
- Systemic weaknesses (≥60% of sessions):
  - **W01** Broken/legacy cipher (DES/3DES/RC4) — 100% → Move proposals to AES-256-GCM or ChaCha20-Poly1305; remove 3DES/DES from all proposal lists.
  - **W02** Weak DH group (< 2048-bit / group 1,2,5) — 98% → Require DH group 19/20/21 (ECP) or at least group 14; drop modp768/1024/1536.
  - **W03** SHA-1 / MD5 integrity or PRF — 100% → Use SHA-256/384 integrity and PRF, or an AEAD cipher (GCM/ChaCha20).
  - **W04** No Perfect Forward Secrecy — 98% → Enable PFS on child SAs / use ECDHE-only TLS suites.
  - **W06** Pre-shared key / password-only authentication — 100% → Replace PSKs with certificate auth; for users, enforce SAML/EAP with MFA.
  - **W09** Excessive SA lifetime (> 24h IKE or > 8h child SA) — 98% → Cap IKE SA at 24h and child SA at 8h (1h recommended) to bound key exposure.

### G8 — IKEv2 · AES-256-CBC · DH5 · PSK
- Sessions: 236 (5.9%) · Mean risk: 61.1 (**High**) · Gateways: 4 · Distinct cipher strings: 9
- Distinguishing traits: higher upload ratio (z=1.55), lower integrity strength (z=-1.37), lower AEAD usage (z=-1.37), higher session duration (z=1.19)
- Systemic weaknesses (≥60% of sessions):
  - **W02** Weak DH group (< 2048-bit / group 1,2,5) — 99% → Require DH group 19/20/21 (ECP) or at least group 14; drop modp768/1024/1536.
  - **W03** SHA-1 / MD5 integrity or PRF — 100% → Use SHA-256/384 integrity and PRF, or an AEAD cipher (GCM/ChaCha20).
  - **W06** Pre-shared key / password-only authentication — 100% → Replace PSKs with certificate auth; for users, enforce SAML/EAP with MFA.

### G11 — IKEv2 · AES-256-GCM · DH20 · RSA-CERT · no-PFS · no-MFA
- Sessions: 93 (2.3%) · Mean risk: 57.2 (**High**) · Gateways: 6 · Distinct cipher strings: 12
- Distinguishing traits: lower DPD (z=-2.35), higher split tunnelling (z=1.4), higher child SA lifetime (z=1.01), lower MFA (z=-0.92)
- Systemic weaknesses (≥60% of sessions):
  - **W04** No Perfect Forward Secrecy — 71% → Enable PFS on child SAs / use ECDHE-only TLS suites.
  - **W09** Excessive SA lifetime (> 24h IKE or > 8h child SA) — 96% → Cap IKE SA at 24h and child SA at 8h (1h recommended) to bound key exposure.
  - **W10** No MFA on user session — 100% → Enforce MFA for all user-facing VPN profiles.
  - **W11** Split tunnelling without MFA — 100% → Disable split tunnelling for unmanaged/no-MFA profiles or force-tunnel sensitive routes.
  - **W12** Outdated VPN client (> 1 year) — 84% → Push client upgrades; block clients older than the supported baseline via posture checks.
  - **W15** Dead Peer Detection disabled — 100% → Enable DPD/keepalives so orphaned SAs are torn down.

### G13 — IKEv2 · AES-256-GCM · DH19 · RSA-CERT · no-PFS · no-MFA
- Sessions: 52 (1.3%) · Mean risk: 52.1 (**High**) · Gateways: 7 · Distinct cipher strings: 14
- Distinguishing traits: lower DPD (z=-2.35), higher child SA lifetime (z=0.99), lower MFA (z=-0.92), higher IKE SA lifetime (z=0.87)
- Systemic weaknesses (≥60% of sessions):
  - **W04** No Perfect Forward Secrecy — 71% → Enable PFS on child SAs / use ECDHE-only TLS suites.
  - **W09** Excessive SA lifetime (> 24h IKE or > 8h child SA) — 96% → Cap IKE SA at 24h and child SA at 8h (1h recommended) to bound key exposure.
  - **W10** No MFA on user session — 98% → Enforce MFA for all user-facing VPN profiles.
  - **W12** Outdated VPN client (> 1 year) — 79% → Push client upgrades; block clients older than the supported baseline via posture checks.
  - **W15** Dead Peer Detection disabled — 100% → Enable DPD/keepalives so orphaned SAs are torn down.

### G10 — IKEv2 · AES-256-GCM · DH19 · RSA-CERT · no-MFA
- Sessions: 165 (4.1%) · Mean risk: 46.2 (**High**) · Gateways: 10 · Distinct cipher strings: 12
- Distinguishing traits: higher split tunnelling (z=1.4), lower MFA (z=-0.92), higher child SA lifetime (z=0.8), higher auth strength (z=0.78)
- Systemic weaknesses (≥60% of sessions):
  - **W10** No MFA on user session — 100% → Enforce MFA for all user-facing VPN profiles.
  - **W11** Split tunnelling without MFA — 100% → Disable split tunnelling for unmanaged/no-MFA profiles or force-tunnel sensitive routes.

### G12 — IKEv2 · AES-256-GCM · DH14 · RSA-CERT · no-PFS
- Sessions: 56 (1.4%) · Mean risk: 35.9 (**Medium**) · Gateways: 9 · Distinct cipher strings: 12
- Distinguishing traits: lower DPD (z=-2.35), higher split tunnelling (z=1.4), higher MFA (z=1.09), higher child SA lifetime (z=0.98)
- Systemic weaknesses (≥60% of sessions):
  - **W04** No Perfect Forward Secrecy — 68% → Enable PFS on child SAs / use ECDHE-only TLS suites.
  - **W09** Excessive SA lifetime (> 24h IKE or > 8h child SA) — 89% → Cap IKE SA at 24h and child SA at 8h (1h recommended) to bound key exposure.
  - **W12** Outdated VPN client (> 1 year) — 86% → Push client upgrades; block clients older than the supported baseline via posture checks.
  - **W15** Dead Peer Detection disabled — 100% → Enable DPD/keepalives so orphaned SAs are torn down.

### G14 — IKEv2 · AES-256-GCM · DH20 · RSA-CERT · no-PFS
- Sessions: 40 (1.0%) · Mean risk: 33.8 (**Medium**) · Gateways: 9 · Distinct cipher strings: 11
- Distinguishing traits: lower DPD (z=-2.35), higher MFA (z=1.09), higher child SA lifetime (z=0.95), higher IKE SA lifetime (z=0.87)
- Systemic weaknesses (≥60% of sessions):
  - **W04** No Perfect Forward Secrecy — 68% → Enable PFS on child SAs / use ECDHE-only TLS suites.
  - **W09** Excessive SA lifetime (> 24h IKE or > 8h child SA) — 85% → Cap IKE SA at 24h and child SA at 8h (1h recommended) to bound key exposure.
  - **W12** Outdated VPN client (> 1 year) — 72% → Push client upgrades; block clients older than the supported baseline via posture checks.
  - **W15** Dead Peer Detection disabled — 100% → Enable DPD/keepalives so orphaned SAs are torn down.

### G6 — IKEv2 · AES-256-GCM · DH19 · PSK
- Sessions: 309 (7.7%) · Mean risk: 31.0 (**Medium**) · Gateways: 11 · Distinct cipher strings: 13
- Distinguishing traits: higher session duration (z=1.38), higher upload ratio (z=1.22), lower auth strength (z=-1.0), higher traffic volume (z=0.96)
- Systemic weaknesses (≥60% of sessions):
  - **W06** Pre-shared key / password-only authentication — 93% → Replace PSKs with certificate auth; for users, enforce SAML/EAP with MFA.

### G9 — IKEv2 · AES-256-GCM · DH20 · ECDSA-CERT · no-MFA
- Sessions: 173 (4.3%) · Mean risk: 28.2 (**Medium**) · Gateways: 10 · Distinct cipher strings: 14
- Distinguishing traits: higher cert key strength (z=0.96), lower MFA (z=-0.92), higher auth strength (z=0.84), higher AEAD usage (z=0.72)
- Systemic weaknesses (≥60% of sessions):
  - **W10** No MFA on user session — 100% → Enforce MFA for all user-facing VPN profiles.

### G7 — IKEv2 · AES-256-GCM · DH19 · ECDSA-CERT
- Sessions: 254 (6.3%) · Mean risk: 9.5 (**Low**) · Gateways: 10 · Distinct cipher strings: 13
- Distinguishing traits: higher split tunnelling (z=1.4), higher MFA (z=1.09), higher cert key strength (z=0.86), higher auth strength (z=0.84)
- No systemic weaknesses.

### G3 — IKEv2 · AES-256-GCM · DH20 · RSA-CERT
- Sessions: 405 (10.1%) · Mean risk: 4.3 (**Low**) · Gateways: 10 · Distinct cipher strings: 15
- Distinguishing traits: higher MFA (z=1.09), higher cert key strength (z=0.98), higher auth strength (z=0.83), higher AEAD usage (z=0.72)
- No systemic weaknesses.

### G0 — TLS-VPN · AES-256-GCM · TLS1.2 · SAML+CERT
- Sessions: 665 (16.6%) · Mean risk: 1.6 (**Low**) · Gateways: 6 · Distinct cipher strings: 4
- Distinguishing traits: lower child SA lifetime (z=-1.58), lower IKE SA lifetime (z=-1.58), higher MFA (z=1.05), lower client age (z=-0.85)
- No systemic weaknesses.

### G2 — WireGuard · CHACHA20-POLY1305 · X25519-KEY
- Sessions: 406 (10.2%) · Mean risk: 1.2 (**Low**) · Gateways: 3 · Distinct cipher strings: 1
- Distinguishing traits: higher rekey rate (z=2.95), higher renegotiation rate (z=2.63), higher MFA (z=1.04), higher cert key strength (z=1.01)
- No systemic weaknesses.
