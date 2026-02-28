# README getting started

- **Date**: 2026-01-18 13:29 UTC
- **Mode**: agent
- **Model**: default
- **Composer ID**: `18d83d15-747e-4935-9fe0-cd9e7d988a55`

---

## User

@README.md:6-7  where should we get started

---

## Assistant

Checking lines 6-7 in README.md.

---

## Assistant

Lines 6-7: line 6 is empty; line 7 starts "## What does Navarch solve".

A brief "Getting Started" section could go there, or a short overview before the problem statement. The "Quick Start" is at line 85, so this could be a high-level intro.

Here are a few options for what could go on lines 6-7:

**Option 1: Add a brief "Getting Started" section**
```markdown
## Getting Started

## What does Navarch solve
```

**Option 2: Add a brief overview paragraph**
```markdown
Navarch provides a unified interface for managing GPU fleets across multiple cloud providers, handling provisioning, health monitoring, and automatic remediation.

## What does Navarch solve
```

**Option 3: Keep it minimal (current structure)**
The empty line provides visual separation, which is fine. The flow from intro → problem statement → solution works.

Given the structure, Option 2 (a brief overview) would bridge the intro and the problem statement. Should I draft a specific version for those lines?

---

## User

lets start implementing the mvp. where should we start?

---

## Assistant

Reviewing the codebase to identify what's implemented and what's missing for the MVP.

---

## Assistant

## Current State

**What exists:**
- Interface definitions (Provider, Scheduler, HealthCheck, Remediator, Notifier)
- Skeleton implementations (placeholders)
- Basic main.go files (just "Hello World")
- Empty proto file (needs gRPC definitions)

**What's missing:**
- gRPC API definitions and service implementation
- Control plane server logic
- Working provider implementations (AWS/GCP return "not implemented")
- CLI command structure
- Node daemon that communicates with control plane
- State management (tracking provisioned nodes)

## Recommended MVP Implementation Order

### 1. **gRPC API definitions** (proto/navarch.proto)
Foundation for control plane ↔ CLI ↔ node communication. Define:
- `ProvisionRequest`, `ProvisionResponse`
- `ListNodesRequest`, `ListNodesResponse`
- `TerminateNodeRequest`, `TerminateNodeResponse`
- `HealthReportRequest`, `HealthReportResponse` (for node daemon)

### 2. **Control plane server** (cmd/control-plane/main.go + pkg/api/)
- gRPC server setup
- Basic state store (in-memory map for MVP)
- Wire up provider, scheduler, health checks

### 3. **One working provider** (GCP recommended first)
- Implement `Provision()` using GCP Compute API
- Implement `List()` and `Terminate()`
- This unblocks end-to-end provisioning

### 4. **Basic CLI commands** (cmd/navarch/main.go)
- `navarch up` - provision nodes
- `navarch down` - terminate nodes
- `navarch status` - list nodes
- gRPC client to talk to control plane

### 5. **Node daemon** (cmd/node/main.go)
- Connect to control plane via gRPC
- Run health checks periodically
- Report health back to control plane

Start with #1 (gRPC API definitions), then #2 (control plane server). This establishes the communication layer and core orchestration.

Should I start with the gRPC API definitions?

---

## User

lets start with the protos. lets keep them organized logically by service. lets start with one service

---

## Assistant

Starting with the protobuf definitions. Organizing by service and beginning with the control plane service, which the CLI uses.

---

## Assistant

Creating the control plane service proto definitions:

---

## Assistant

Checking for linting errors and verifying the proto file is valid:

---
