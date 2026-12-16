# OCI Environment — Quick Reference

**Last verified:** 2026-12-16 (Costa Rica)  
**Purpose:** Locate the GnSys resources in the OCI Console without having to reconstruct the original environment details.

## Console context

| Parameter | Value |
|---|---|
| Cloud account / tenancy name | `cramoscr506` |
| Home region | US East (Ashburn) |
| Region identifier | `us-ashburn-1` |
| Project compartment | `GnSys-CMP` |
| Other subscribed region visible in Console | US West (Phoenix), `us-phoenix-1` |

Console: https://cloud.oracle.com/

The tenancy name is not the IAM sign-in username. The username and authentication secrets are not recorded in this public repository.

## Locating project resources

1. Sign in to the correct OCI tenancy.
2. In the region selector, choose **US East (Ashburn)**.
3. Open the required service (for example, Compute → Instances).
4. Set the **Compartment** filter to **GnSys-CMP**, not the root compartment.
5. If a service appears empty, verify both the region and compartment before assuming resources were removed. Resource Explorer is useful for finding resources across compartments.

On 2026-12-16, the resources initially appeared to be missing because the wrong region and compartment were selected. They were subsequently located in the correct context.

## Resource inventory

Observed in the OCI Console on 2026-12-16:

| Resource | Type | Observed state | Configuration |
|---|---|---|---|
| `GnSys-VM-WEB-01` | Compute | Running | VM.Standard.A1.Flex; 1 OCPU; 6 GB RAM |
| `GnSys-VM-WEB-02` | Compute | Running | VM.Standard.A1.Flex; 1 OCPU; 6 GB RAM |
| `GnSys-VM-APP-01` | Compute | Stopped | VM.Standard.A1.Flex; 1 OCPU; 6 GB RAM |
| `GnSys-ADB-01` | Autonomous AI Database | Located; operational state pending verification | Originally provisioned as Always Free |
| `GnSys-LB-HTTP-01` | Load Balancer | Located; state not verified | — |
| `OBJ-GnSys-LABS-01` | Object Storage bucket | Located; state not verified | — |
| `GnSys-NSG-APP-01` | Network Security Group | Located; state not verified | — |

This is a snapshot, not live monitoring. The database's current service tier, availability and connectivity must be checked before reuse.

## Database integration

The original [Sprint 02 documentation](../epics/epic-01-enterprise-web-application/sprint-02-autonomous-database/README.md) records the use of Oracle Wallet, the application schema `GNSYS_APP` and the Python Oracle driver in Thin mode.

The Fabrícamelo Alexa/Oracle PoC may reuse `GnSys-ADB-01` after confirming its availability, capacity, service tier and access controls. Use an independent test schema and synthetic data; do not modify the GnSys application schema or production Fabrícamelo resources.

## Security

Do not commit passwords, wallets, private keys, access tokens, OCIDs, IP addresses or administrative login details to this public repository. Keep authentication information in a private credential manager.
