
## 3. `content/projects/automation/sample-ansible-lab.md`

```markdown
---
title: "TODO: Sample — Ansible baseline (replace)"
date: 2026-01-01
summary: "TODO: one sentence for cards."
categories: ["automation"]
tags: ["ansible"]
tools: ["Ansible", "Python"]
repo: ""
featured: false
draft: true
---

## Objective

TODO: Demonstrate an idempotent baseline configuration playbook against sanitized hosts.

## Topology

TODO: Describe control node + managed nodes.

```mermaid
graph LR
  C[Control node] --> M1[managed-01]
  C --> M2[managed-02]