# Tagging Strategy for Data Products — Microsoft Fabric & Azure

## Guiding Principles

1. **Use the right mechanism for the job.** Not every metadata concern belongs in a tag. Fabric and Azure each have purpose-built features (domains, sensitivity labels, lineage views) that are more durable, enforceable, and discoverable than tags. Tags should fill gaps, not duplicate native capabilities.

2. **Tags are for categorization and filtering, not identity.** What something *is* belongs in the name. What *kind* of thing it is belongs in a tag.

3. **Keep the tag vocabulary controlled.** Tags only work when they're consistent. Tenant-level tags enforce cross-cutting standards; domain-level tags allow local flexibility. Free-text defeats the purpose.

4. **Minimize redundancy across planes.** Azure ARM tags and Fabric tags serve different audiences and enforcement models. Align naming where possible, but don't force identical taxonomies where they don't apply.

---

## Metadata Category Map: Where Each Concern Lives

Before defining tags, it's important to know which metadata categories are best served by tags and which are better handled by native platform mechanisms.

| Category | Azure Resources | Fabric Items | Purview | Notes |
|---|---|---|---|---|
| **Domain** | ARM tag | Native domain assignment | Inherited from Fabric domain | Don't duplicate as a Fabric tag — use native domains |
| **Subdomain** | ARM tag | Native subdomain assignment | Inherited from Fabric subdomain | Same — use native subdomains |
| **Environment** | ARM tag | Fabric tag (tenant-level) | N/A | Fabric has no native env concept; tags fill this gap |
| **FinOps / Cost Center** | ARM tag | Fabric tag (workspace-level) | N/A | Fabric billing is capacity-based; workspace-level cost center is the useful granularity |
| **Data Classification** | ARM tag (supplementary) | MIP Sensitivity Label | MIP Sensitivity Label | Sensitivity labels are the primary mechanism — they flow across Fabric, Purview, and M365. Tags can supplement for non-sensitivity classifications |
| **Lineage** | N/A | Native lineage view | Native lineage scanning | Tags are flat labels and cannot express relationships. Use a "Data Product" tag for grouping, but don't attempt lineage via tags |
| **Compliance** | ARM tag | Fabric tag (tenant-level) | Purview glossary / classification | Regulatory regime tagging (GDPR, HIPAA, ITAR) |
| **Ownership** | ARM tag | Workspace roles + contacts | Purview contacts | ARM tags for owner/team on Azure resources; Fabric uses workspace roles natively |
| **Data Product Identity** | ARM tag | Fabric tag (domain-level) | Purview glossary term | Groups all artifacts belonging to a single data product |
| **Lifecycle Stage** | ARM tag | Fabric endorsement + tag | N/A | Fabric endorsement (promoted/certified) covers quality gates; tags can add draft/deprecated states |

---

## Azure ARM Tags

These apply to Azure resources associated with data products (storage accounts, ML workspaces, Key Vaults, etc.).

| Tag Key | Example Values | Required | Purpose |
|---|---|---|---|
| `domain` | `finance`, `supply-chain`, `hr` | Yes | Business domain (mirrors Fabric domain name) |
| `subdomain` | `accounts-payable`, `procurement` | Yes | Business subdomain (mirrors Fabric subdomain name) |
| `data-product` | `invoice-analytics`, `demand-forecast` | Yes | Data product this resource belongs to |
| `environment` | `dev`, `test`, `prod` | Yes | Deployment stage |
| `cost-center` | `CC-4210`, `CC-5030` | Yes | FinOps chargeback/showback |
| `owner` | `team-data-platform`, `jane.doe@contoso.com` | Yes | Accountable team or individual |
| `compliance` | `gdpr`, `hipaa`, `itar`, `none` | Yes | Applicable regulatory framework |
| `data-classification` | `public`, `internal`, `confidential`, `restricted` | Recommended | Supplementary to MIP labels for ARM resources that don't support MIP |
| `managed-by` | `terraform`, `bicep`, `manual` | Recommended | IaC provenance for drift detection |

### Enforcement

- Use Azure Policy to enforce required tags at the resource group or subscription level.
- Tag values should use lowercase kebab-case for consistency.
- `domain` and `subdomain` values must match the Fabric domain/subdomain names exactly.

---

## Fabric Tags

Fabric tags are text labels (not key-value pairs). The naming convention must encode both the category and value in the label itself.

### Convention

Use the format: `category:value`

Examples: `env:prod`, `compliance:gdpr`, `data-product:invoice-analytics`

This is a convention, not enforced structure — Fabric treats the entire string as a flat label. But consistent prefixing enables meaningful filtering and Scanner API parsing.

### Tenant-Level Tags (Cross-Cutting)

Defined by Fabric admins. Available to all items across all domains.

| Tag | Applied To | Purpose |
|---|---|---|
| `env:dev` | Items + Workspaces | Environment stage |
| `env:test` | Items + Workspaces | Environment stage |
| `env:prod` | Items + Workspaces | Environment stage |
| `compliance:gdpr` | Items | Regulatory regime |
| `compliance:hipaa` | Items | Regulatory regime |
| `compliance:itar` | Items | Regulatory regime |
| `compliance:none` | Items | Explicitly no regulatory constraint |
| `lifecycle:draft` | Items | Not yet validated or endorsed |
| `lifecycle:active` | Items | In production use (pair with endorsement) |
| `lifecycle:deprecated` | Items | Scheduled for retirement |
| `cost-center:CC-4210` | Workspaces | FinOps allocation at workspace level |
| `cost-center:CC-5030` | Workspaces | FinOps allocation at workspace level |

### Domain-Level Tags (Domain-Specific)

Defined by domain admins. Only available to items in workspaces assigned to that domain.

| Tag | Applied To | Purpose |
|---|---|---|
| `data-product:<name>` | Items | Groups all artifacts belonging to a data product |
| `source-system:<name>` | Items | Origin system (e.g., `source-system:servicenow`) |
| `consumer:<audience>` | Semantic models, PBI reports | Intended consumer group (e.g., `consumer:finance-ops`) |
| `layer:bronze` | Lakehouses, Notebooks | Medallion layer designation |
| `layer:silver` | Lakehouses, Notebooks | Medallion layer designation |
| `layer:gold` | Lakehouses, Notebooks, Semantic models | Medallion layer designation |

### What NOT to Tag (Use Native Mechanisms Instead)

| Don't Tag For | Use Instead |
|---|---|
| Domain membership | Fabric domain assignment |
| Subdomain membership | Fabric subdomain assignment |
| Data sensitivity (PII, confidential) | MIP Sensitivity Labels |
| Quality endorsement | Fabric endorsement (promoted/certified) |
| Lineage relationships | Native Fabric lineage + Purview lineage scanning |
| Ownership | Workspace roles and Purview contacts |

---

## Purview Integration

Purview scans Fabric items and inherits domain assignments and sensitivity labels automatically. Tags are available via the Scanner API for custom governance solutions.

### What Purview Adds Beyond Tags

| Purview Capability | Use For |
|---|---|
| Glossary terms | Business definitions tied to data product entities (canonical model terms) |
| Classifications (auto + manual) | Column-level sensitivity detection (SSN, credit card, email) |
| Sensitivity labels (MIP) | Enforced access control and encryption policy |
| Data owner / steward contacts | Accountability metadata at asset level |
| Lineage | Cross-system data flow visualization |

### Scanner API Consideration

Fabric tags are exposed in the Scanner API as UUIDs. To resolve them to human-readable names, call the List Tags Admin REST API. If you're building downstream governance dashboards, plan for this resolution step.

---

## Summary: Tag Application by Resource Type

| Resource | Tags to Apply | Native Mechanisms to Use |
|---|---|---|
| **Azure Storage Account** | `domain`, `subdomain`, `data-product`, `environment`, `cost-center`, `owner`, `compliance`, `data-classification`, `managed-by` | Azure Policy enforcement |
| **Azure ML Workspace** | Same as Storage Account | Azure Policy enforcement |
| **Fabric Workspace** | `env:<stage>`, `cost-center:<code>` | Domain assignment, workspace roles |
| **Fabric Lakehouse** | `data-product:<name>`, `layer:<tier>`, `source-system:<name>`, `env:<stage>`, `compliance:<regime>` | Domain, sensitivity labels, endorsement, lineage |
| **Fabric Notebook** | `data-product:<name>`, `layer:<tier>`, `env:<stage>` | Domain, lineage |
| **Fabric Semantic Model** | `data-product:<name>`, `layer:gold`, `consumer:<audience>`, `compliance:<regime>` | Domain, sensitivity labels, endorsement |
| **Power BI Report** | `data-product:<name>`, `consumer:<audience>` | Domain, sensitivity labels, endorsement |

---

## Implementation Checklist

- [ ] Define and register tenant-level tags in Fabric Admin Portal before any domain-level tags
- [ ] Align `domain` and `subdomain` ARM tag values with Fabric domain/subdomain names
- [ ] Establish Azure Policy to enforce required ARM tags at resource group scope
- [ ] Define MIP sensitivity labels and publish label policies before relying on data classification tags
- [ ] Document the `category:value` naming convention and socialize with domain admins
- [ ] Build Scanner API integration to harvest Fabric tags into governance dashboards (resolve UUIDs via List Tags API)
- [ ] Set up Purview scans to inherit domain assignments and sensitivity labels from Fabric
- [ ] Review tag inventory quarterly — remove unused tags, consolidate synonyms
