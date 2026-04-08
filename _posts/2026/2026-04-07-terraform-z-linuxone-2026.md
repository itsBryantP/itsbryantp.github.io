---
title: "Terraform on IBM Z and LinuxONE: What You Need to Know in 2026"
classes: wide
categories:
  - Blog
tags:
  - Terraform
  - IBM Z
  - LinuxONE
  - Ansible
  - Automation
  - Infrastructure as Code
  - z/OS
---

If you've been watching the IBM Z automation space, you know the story for the past several years has been Ansible. That's still true — but quietly, since mid-2025, a real Terraform ecosystem for IBM Z and LinuxONE has taken shape. It's not complete, it's not for everyone, and it comes with meaningful prerequisites. But it's legitimate, and if you're thinking about infrastructure-as-code for your Z environment, you need an accurate picture of what's actually there.

This is that picture.

---

## The Three Tiers of IBM Z Terraform

There isn't one provider. There are three distinct tiers, each targeting a different layer of the stack.

### Tier 1: `ibm-z-linuxone` — On-Premises HMC Management

This is the flagship provider for managing on-prem IBM Z infrastructure. It GA'd in June 2025 and is currently at v1.2 (December 2025). It connects directly to the Hardware Management Console via the HMC Web Services API — no agent on z/OS required.

What it manages today: LPARs, FICON connections, and OSA adapters. FICON and OSA support arrived in v1.2.

Two things worth understanding about the operational model. First, the provider uses Terraform's `import` block to bring existing LPARs under management rather than creating net-new ones from scratch. That reflects how mainframe shops actually work — you're not spinning up LPARs the way you spin up cloud VMs. You're codifying and controlling what already exists.

Second, v1.2 introduced the **IODF Transformer**, a standalone utility that reads your existing IODF (I/O Definition File) and generates Terraform configuration from it. This is the practical on-ramp for most shops: you have years of existing configuration, and rewriting it from scratch in HCL is not realistic. The IODF Transformer lets you start where you are.

One hard prerequisite: this provider is distributed through a **private Terraform registry** and requires both a **Terraform Enterprise license** and an **IBM product license**. It is not on the public Terraform Registry. If your organization isn't already running Terraform Enterprise, this is a meaningful barrier.

### Tier 2: `IBM/ode` — z/OS Dev/Test Environments

The ODE (On-Demand Environments) provider is publicly available on the Terraform Registry (v1.0.1) and targets a specific use case: provisioning z/OS emulated instances for development and testing via IBM Test Accelerator for Z.

The resource model is straightforward — `ode_instance` for the z/OS instance itself, `ode_ipl_target` for the deployment target server, and an `ode_image` data source to query available z/OS images. This is the right tool if your team is building a self-service dev/test pipeline and wants z/OS environments on demand without touching production hardware.

### Tier 3: OpenStack via ICIC — Linux Guests on Z

For provisioning Linux virtual machines on IBM Z — RHEL or SLES on s390x, running on z/VM or KVM — you don't need an IBM-specific Terraform provider. IBM Cloud Infrastructure Center (ICIC) exposes an OpenStack-compatible API, so the standard community `terraform-provider-openstack/openstack` provider works directly. Point it at your ICIC endpoint, and you're managing Linux guests with the same resources (`openstack_compute_instance_v2`, `openstack_images_image_v2`, etc.) you'd use anywhere else OpenStack is deployed.

---

## The Terraform + Ansible Boundary

This is the question I hear most often: will Terraform eventually manage z/OS data sets, JCL jobs, RACF profiles?

No — and that's the right answer.

There are no `ibm_zos_dataset`, `ibm_zos_job`, or RACF resources in any IBM Z Terraform provider, and I don't expect that to change. Terraform's model is declarative state management. You define desired state, Terraform diffs against actual state, and converges. That model works well for infrastructure: LPARs, adapters, network ports, VM instances. It works poorly for z/OS operational tasks — submitting a JCL job, running a TSO command, modifying a data set — because those are inherently imperative and often context-dependent in ways that don't map cleanly to idempotent state declarations.

That layer belongs to Ansible, specifically the **Red Hat Ansible Certified Content for IBM Z** — a suite of certified collections available on Ansible Automation Hub (with IBM and Red Hat support) and Ansible Galaxy. The collections cover the full stack:

- **`ibm.ibm_zhmc`** (v1.6.1, 48 modules) — HMC and platform resources: CPCs, partitions (DPM), LPARs (Classic), I/O adapters, NICs, storage groups. The natural Ansible complement to the `ibm-z-linuxone` Terraform provider.
- **`ibm.ibm_zos_core`** (v1.16.0, 28 modules) — the foundational z/OS collection. Data sets, JCL submission and querying, TSO and operator commands, USS files, script execution (REXX, Python, shell), started tasks, APF libraries. Most other collections depend on it.
- **`ibm.ibm_zos_cics`** (v1.1.0) — CICS Transaction Server automation via the CMCI REST API: resource definitions, region provisioning, CICSPlex SM, CSD, catalogs.
- **`ibm.ibm_zos_ims`** (v1.1.0) — IMS automation: DBD/PSB/ACB generation, Type-1/Type-2/DBRC command execution, catalog operations, DDL execution.
- **`ibm.ibm_zosmf`** (v3.0.0) — z/OSMF-based orchestration: workflow execution, software service provisioning for CICS, Db2, IMS, MQ, WebSphere Liberty, z/OS Connect.
- **`ibm.ibm_zos_sysauto`** (v1.1.0) — IBM Z System Automation: dynamic resource creation from SA policy templates, SA Operations REST API.

Terraform manages the hardware and virtualization layer. Ansible owns everything from the OS up. That's a clean, defensible boundary.

---

## The GitOps Pattern in Practice

When you put Terraform and Ansible together with proper tooling, the full loop looks like this:

A change is committed to Git → Terraform Enterprise detects it, applies the workspace plan → as part of the apply, the `ansible/aap` Terraform provider calls an AAP job template → AAP runs the appropriate Ansible playbook using the relevant certified collection → the system is configured.

The HCL to trigger AAP after an LPAR change looks like this:

```hcl
data "aap_job_template" "activate_lpar_profile" {
  name              = "z-activate-lpar-profile"
  organization_name = "Default"
}

resource "aap_job" "configure_lpar" {
  depends_on      = [ibm-z-linuxone_logical-partition.PROD_SYS-LPAR01]
  job_template_id = data.aap_job_template.activate_lpar_profile.id
  extra_vars = jsonencode({
    cpc_name    = ibm-z-linuxone_logical-partition.PROD_SYS-LPAR01.system_name
    target_lpar = ibm-z-linuxone_logical-partition.PROD_SYS-LPAR01.name
  })
}
```

Event-Driven Ansible adds the feedback loop: EDA rulebooks can listen for Terraform Enterprise workspace notifications and trigger AAP workflows automatically when infrastructure state changes — or when drift is detected.

---

## Honest Assessment

What's working well: the architectural pattern is sound. The boundary between Terraform (infrastructure state) and Ansible (configuration and operations) is clearly drawn and well-supported on both sides. The IODF Transformer is a practical, realistic on-ramp for shops with years of existing configuration. The ODE provider gives dev/test teams something genuinely useful today, with no enterprise licensing required.

What's still early: the `ibm-z-linuxone` provider's resource coverage is narrow. LPARs, FICON, and OSA is a meaningful start, but it's not yet the comprehensive infrastructure-as-code story for z/OS that some teams are waiting for. The Terraform Enterprise dependency is a real barrier — if you're running open-source Terraform or HCP Terraform, you're not in scope for the flagship provider today. And the import-first model, while appropriate, means this is infrastructure codification, not infrastructure provisioning in the cloud sense. Manage expectations accordingly.

---

## Where to Start

**Evaluating:** Download the IODF Transformer and run it against a non-production IODF. See what the generated Terraform configuration looks like and whether the mental model maps to how your team thinks about Z infrastructure. This costs nothing and tells you a lot.

**Piloting:** Start with the ODE provider for a dev/test pipeline. It's on the public registry, has no IBM product license requirement, and delivers real value. While that's running, scope the Terraform Enterprise and IBM product licensing conversation internally.

**Scaling:** Implement the full GitOps loop — TFE + `ibm-z-linuxone` + `ansible/aap` provider + AAP + EDA. Start with LPAR state management for a subset of your environment, validate the pattern, then expand coverage as the provider matures and adds resources.

The Terraform ecosystem for IBM Z is real. It's just earlier than the marketing suggests — so calibrate accordingly and start where the tooling is actually ready.
