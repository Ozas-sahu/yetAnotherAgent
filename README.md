# yetAnotherAgent

## Overview

**yetAnotherAgent** is a specialized system crafted to securely analyze highly confidential tender documents. It leverages an innovative multi-agent architecture that ensures both granular document comprehension and agent-based analytical rigor, with privacy at its core.

## Motivation

In large procurement, government, and enterprise bids, tender documents are often lengthy, sensitive, and require meticulous analysis. Manually extracting deviations and technical requirements is inefficient and error-prone. This project automates those tasks while enforcing high security standards around confidential data.

## Architecture

yetAnotherAgent uses a two-stage architecture:

### 1. Mind Map Creation (Index Building)

- **Purpose:**  
  First, the system processes the tender document to build a *mind map* — essentially a hierarchical index of contents, sections, key topics, and requirements. This serves as a foundational graph for downstream analysis.

- **Features:**  
  - Parses structured/unstructured documents
  - Identifies major sections (e.g., Terms and Conditions, Technical Specifications, Commercials)
  - Creates a navigable outline for efficient targeted analysis

### 2. Multi-Agent Reflective Analysis

- **Design Pattern:**  
  Utilizes a **multi-agent, reflection-driven** design where two AI agents collaborate in a loop:
  
  1. **Actor Agent:**  
     - Performs focused information extraction or analysis tasks on document portions, e.g., locating T&C deviations, extracting specifications.

  2. **Reflector Agent:**  
     - Reviews Actor’s outputs, critiques findings, identifies gaps or errors, and suggests new prompts/tasks.
     - Refines directions for the Actor iteratively, resulting in more robust and nuanced outputs.

- **Benefits:**  
  - Reduces hallucination by reflective review
  - Handles ambiguous or incomplete context via iterative prompting
  - Scales well for complex and nested document scenarios

## Use Cases

### 1. Terms and Conditions Deviation Identification

**Goal:**  
Automatically detect where the customer’s tender document Terms and Conditions deviate from an organization’s standard policies.

**Flow:**  
- Mind map identifies all T&C-related passages.
- Actor agent matches clauses against a reference T&C set.
- Reflector scrutinizes mismatched clauses, flags ambiguities, and recommends clarifications or negotiation points.

**Sample Output:**
```
- Tender Clause 5.3: "Payment within 120 days"  
  *Deviation:* Standard is 30 days; flag for negotiation.

- Tender Clause 9.2: "Supplier liable for consequential damages"  
  *Deviation:* Org policy excludes consequential damages; legal review needed.
```

### 2. Product Specifications Extraction

**Goal:**  
Extract structured product and technical requirement information for engineering/sales review.

**Flow:**  
- Mind map indexes all technical specification sections.
- Actor extracts key specifications (parameters, standards, quantities).
- Reflector checks for missing/incomplete data, cross-validates with prior tenders/spec libraries.

**Sample Output:**
| Parameter         | Value       | Remarks                  |
|-------------------|-------------|--------------------------|
| RAM               | 32 GB ECC   | Matches standard         |
| Power Supply      | 230V ±10%   | Clarify voltage range    |
| Network Protocol  | TCP/IP v4/v6| Confirm IPv6 compliance  |

---

## Architectural Diagram

Below is a textual architectural diagram for reference:

```mermaid
flowchart TD
    A[Tender Document] --> B{Mind Map / Index Creation}
    B --> C1[Section: Terms & Conditions]
    B --> C2[Section: Specifications]
    C1 --> D1(Actor Agent analyzes T&C)
    D1 --> E1(Reflector Agent reviews / proposes refinements)
    E1 --> F1[Iterative T&C analysis output]
    C2 --> D2(Actor Agent extracts Specs)
    D2 --> E2(Reflector Agent reviews / proposes refinements)
    E2 --> F2[Iterative Specs extraction output]
```
*The above flow demonstrates that each content area can be individually processed by Actor/Reflector pairs, enabling modular and reliable multi-pass analysis.*

---

## Security & Confidentiality

- No sensitive data is used outside secure environments
- Processing happens in-memory or in secure enclaves
- Logging and outputs are sanitized for compliance

## Extensibility

- New agents can be introduced (e.g., for risk, legal, pricing analysis)
- Mind map/indexing is modular for integration with other document types

---

## Summary

yetAnotherAgent brings powerful AI-driven, agent-based analysis to the world of confidential documents, with careful architectural design to ensure both accuracy and information security.