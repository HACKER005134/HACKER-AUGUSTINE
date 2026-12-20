# AUGUSTINE VPN SECURITY & PRIVACY LAB

**Defensive Network Security · VPN Deployment · Connectivity Validation**

- **Project owner:** AUGUSTINE MURITHI
- **Date:** 20 December 2026
- **Environment:** Windows 10 (64-bit)
- **VPN client:** WireGuard for Windows
- **VPN provider:** Proton VPN
- **Profile:** US-FREE-53 (WireGuard)
- **Scope:** Personal device and authorized diagnostic testing

## Project overview

Configured a personal WireGuard VPN connection on Windows using a Proton VPN-generated configuration. Reviewed the tunnel routing settings, activated the connection, and used independent diagnostic websites to examine public IPv4 egress, DNS provider identification, and IPv6 connectivity/provider information.

This is a defensive configuration and validation exercise. It is not a penetration test, a full adversary simulation, or proof of complete anonymity or leak-free operation.

## Objectives

1. Install the official WireGuard Windows client and verify the installer signature.
2. Generate and securely store a Proton VPN WireGuard configuration.
3. Inspect full-tunnel IPv4 and IPv6 routing entries.
4. Activate the VPN tunnel and confirm client status.
5. Check public-facing IP and DNS provider information.
6. Investigate IPv6 connectivity and provider identification.
7. Document observations, limitations, and follow-up validation.

## Procedures performed

### 1. WireGuard installation and verification

- Downloaded the WireGuard Windows installer from the official WireGuard website.
- Verified the Authenticode signature using PowerShell.
- Observed signature status: **Valid**; signer: **WireGuard LLC**.
- Installed and launched the Windows client.

### 2. Proton VPN configuration

- Generated a WireGuard configuration for the **US-FREE-53** server.
- Downloaded **wg-US-FREE-53.conf**.
- Stored the file in a dedicated local folder:  
  Documents/VPN-Configurations/ProtonVPN.
- Imported the profile into WireGuard.

### 3. Routing configuration review

Inspected the configuration locally without exposing the private key. Confirmed that the AllowedIPs setting included:

    0.0.0.0/0
    ::/0

These entries configure default IPv4 and IPv6 routes through the WireGuard peer. This is a configuration-level observation; routing behaviour should also be checked during normal operation and failure conditions.

### 4. Tunnel activation and validation

- Activated the imported WireGuard tunnel.
- Confirmed the client displayed **Active**.
- Used [IP.me](https://ip.me/) to inspect the public-facing connection.
- The reported result identified a United States / Los Angeles location and ProtonVPN organization/ISP labeling.

### 5. DNS diagnostic

Used [DNSLeakTest.com](https://dnsleaktest.com/). The reported DNS provider was ProtonVPN, United States (Los Angeles). This is consistent with DNS resolution using the VPN provider during that test; it does not guarantee every DNS request is protected in every network or failure scenario.

### 6. IPv6 investigation

- Used [test-ipv6.com](https://test-ipv6.com/) to check IPv4/IPv6 connectivity. The reported connectivity tests completed successfully.
- Used [BrowserLeaks IP Test](https://browserleaks.com/ip) to inspect IPv4 and IPv6 provider information.
- The reported IPv6 result identified M247 Europe SRL / AS9009 and Los Angeles-area infrastructure.

The provider label is consistent with VPN infrastructure, but provider identification alone does not conclusively prove the complete packet route or rule out every leak path. A visible IPv6 address is not, by itself, evidence of a leak.

## Evidence register

| ID | Check | Observation |
|---|---|---|
| VPN-001 | Installer signature | Authenticode status reported as Valid |
| VPN-002 | Configuration file | wg-US-FREE-53.conf present in the local project folder |
| VPN-003 | Routing entries | 0.0.0.0/0 and ::/0 observed in AllowedIPs |
| VPN-004 | WireGuard status | Active |
| VPN-005 | Public IP lookup | ProtonVPN organization/ISP label; United States |
| VPN-006 | DNS diagnostic | ProtonVPN; United States |
| VPN-007 | IPv6 connectivity | IPv4 and IPv6 connectivity tests reported OK |
| VPN-008 | IPv6 provider lookup | M247 Europe SRL / AS9009 reported |

## Outstanding validation

The following checks were **not performed** during this project and remain future work:

- VPN disconnect and kill-switch behaviour.
- DNS behaviour when the tunnel is interrupted.
- IPv6 routing during tunnel interruption.
- Packet-level route validation.
- Long-duration tunnel stability and reconnection behaviour.

These checks are required before making a definitive claim that all traffic is protected under failure conditions.

## Tools and technologies

Windows 10 · WireGuard · Proton VPN · IPv4 · IPv6 · DNS · PowerShell · IP.me · DNSLeakTest · BrowserLeaks · test-ipv6.com

## Safe demonstration plan (8–10 minutes)

1. Show the WireGuard client and explain Active / Inactive tunnel status.
2. Explain the purpose of AllowedIPs and full-tunnel routing without displaying private key material.
3. Open IP.me and explain the observed VPN egress provider.
4. Open DNSLeakTest.com and explain what resolver identification can and cannot establish.
5. Show the IPv6 provider result and discuss why it requires careful interpretation.
6. Explain the outstanding disconnect, DNS fallback, IPv6 failure-mode, and packet-level tests.

**Presentation safety:** Use only your own device and account. Redact full IP addresses and account identifiers. Never display or publish private keys, credentials, recovery codes, or the complete WireGuard configuration.

## Portfolio summary

Configured a personal WireGuard VPN environment using Proton VPN on Windows 10. Performed practical validation of IPv4 egress, DNS resolver identification, and IPv6 connectivity using independent diagnostic services. Documented the configuration workflow, evidence, findings, and remaining validation requirements.

## Conclusion

The WireGuard tunnel was configured and activated. The observed public IPv4, DNS, and IPv6 provider results were consistent with VPN infrastructure. Additional disconnect, DNS fallback, IPv6 failure-mode, and packet-level tests are required before claiming comprehensive leak protection.

---

*Prepared for personal cybersecurity portfolio development and authorized peer demonstration.*
