# AZ-900 Study Guide: Microsoft Certified: Azure Fundamentals

A free, open study guide for the **Microsoft Certified: Azure Fundamentals (AZ-900)** exam: revision notes for every domain, side-by-side comparisons of commonly confused services, a glossary, 20 worked sample questions, and the official syllabus as a checklist with a full lesson for every topic.

Maintained by [SaveMyCert](https://www.savemycert.com/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide), where a free account opens every lesson, with [explained practice questions](https://www.savemycert.com/practice/azure-fundamentals/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide) every day and one free 10-question timed mock. Unlimited practice and full-length [mock exams](https://www.savemycert.com/mocks/azure-fundamentals/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide) are a one-time paid upgrade.

## Contents

- [Exam at a glance](#exam-at-a-glance)
- [Exam domains](#exam-domains)
- [What is in this repo](#what-is-in-this-repo)
- [Syllabus checklist](#syllabus-checklist)
  - [Domain 1: Describe cloud concepts](#domain-1-describe-cloud-concepts)
  - [Domain 2: Describe Azure architecture and services](#domain-2-describe-azure-architecture-and-services)
  - [Domain 3: Describe Azure management and governance](#domain-3-describe-azure-management-and-governance)
- [How to study for AZ-900](#how-to-study-for-az-900)
- [Sample questions](sample-questions.md)
- [Free resources](#free-resources)

## Exam at a glance

| | |
|---|---|
| Exam code | AZ-900 |
| Level | Foundational |
| Questions | 40–60 |
| Time limit | 45 min |
| Passing score | 700 / 1000 |
| Format | Multiple choice & more |
| Exam fee | $99 (US; varies by country) |
| Valid for | Does not expire |

Exam details change. Always confirm them in the official [Microsoft AZ-900 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-900) from Microsoft Learn.

## Exam domains

| # | Domain | Weight | Topics |
|---|---|---|---|
| 1 | [Describe cloud concepts](#domain-1-describe-cloud-concepts) | 28% | 3 |
| 2 | [Describe Azure architecture and services](#domain-2-describe-azure-architecture-and-services) | 38% | 4 |
| 3 | [Describe Azure management and governance](#domain-3-describe-azure-management-and-governance) | 34% | 4 |

That is 3 domains and 11 topics. Spend your time in proportion to the weights: the heaviest domain decides more of your score than the lightest.

Microsoft publishes each weight as a range (for example 30–35%). The figures here fall within those ranges, adjusted to add up to 100%.

## What is in this repo

| File | What it gives you |
|---|---|
| [Domain 1 notes](notes/domain-1-describe-cloud-concepts.md) | Describe cloud concepts: condensed revision notes per topic |
| [Domain 2 notes](notes/domain-2-describe-azure-architecture-and-services.md) | Describe Azure architecture and services: condensed revision notes per topic |
| [Domain 3 notes](notes/domain-3-describe-azure-management-and-governance.md) | Describe Azure management and governance: condensed revision notes per topic |
| [Commonly confused services](comparisons.md) | Side-by-side tables of the services questions set against each other |
| [Glossary](glossary.md) | Every in-scope term and service in one sentence |
| [Sample questions](sample-questions.md) | 20 worked questions with answers and reasoning |
| [Exam-day guide](exam-day-guide.md) | Booking, testing options, scoring, results and retakes |

## Syllabus checklist

Tick each topic off once you can explain it without notes. The "Must know" facts are the ones questions turn on. Each lesson link goes to the full lesson. Lesson overviews are open to everyone, and a free account opens the complete notes.

### Domain 1: Describe cloud concepts

**Weight: 28%.** Cloud computing fundamentals: cloud models, the benefits of cloud services, and the IaaS/PaaS/SaaS service types.

📝 Revision notes: [Domain 1: Describe cloud concepts](notes/domain-1-describe-cloud-concepts.md)

- [ ] **Describe cloud computing**
  <br>Define cloud computing; the shared responsibility model; cloud models — public, private, and hybrid — and appropriate use cases for each; the consumption-based model; comparing cloud pricing models; serverless.
  - 📖 Lesson: [What Is Cloud Computing? An Azure AZ-900 Guide](https://www.savemycert.com/revision/azure-fundamentals/what-is-cloud-computing-azure/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)
  - Must know: Cloud computing is the on-demand delivery of compute, storage, and networking over the internet, paid for on a pay-as-you-go basis.
  - Must know: The consumption-based model means you pay only for the resources you use, with no large up-front purchase and no charge for capacity you have not requested.
- [ ] **Describe the benefits of using cloud services**
  <br>The benefits of high availability and scalability in the cloud; the benefits of reliability and predictability; the benefits of security and governance; the benefits of manageability in the cloud.
  - 📖 Lesson: [Benefits of Cloud Services: An Azure AZ-900 Guide](https://www.savemycert.com/revision/azure-fundamentals/benefits-of-cloud-services-azure/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)
  - Must know: High availability keeps applications running with minimal downtime through redundancy; an SLA states the provider's uptime commitment.
  - Must know: Read an SLA as allowed downtime: in a 30-day month 99.9% allows about 43 minutes, 99.95% about 22, and 99.99% about 4; each extra nine divides downtime by ten.
- [ ] **Describe cloud service types**
  <br>Infrastructure as a service (IaaS), platform as a service (PaaS), and software as a service (SaaS); identifying appropriate use cases for each cloud service type.
  - 📖 Lesson: [IaaS vs PaaS vs SaaS: Cloud Service Types Explained](https://www.savemycert.com/revision/azure-fundamentals/iaas-paas-saas-azure/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)
  - Must know: The three cloud service types are IaaS, PaaS, and SaaS; moving up the ladder the provider manages more, you manage less, and flexibility falls (IaaS most flexible, SaaS least flexible but easiest to start).
  - Must know: IaaS: the provider maintains hardware, connectivity and physical security; you own the OS, network and storage configuration, and everything above. Azure update tooling and scale sets do not change that.

### Domain 2: Describe Azure architecture and services

**Weight: 38%.** Azure's core architectural components and its compute, networking, storage, and identity/access/security services.

📝 Revision notes: [Domain 2: Describe Azure architecture and services](notes/domain-2-describe-azure-architecture-and-services.md)

- [ ] **Describe the core architectural components of Azure**
  <br>Azure regions, region pairs, and sovereign regions; availability zones; Azure datacenters; Azure resources and resource groups; subscriptions; management groups; the hierarchy of resource groups, subscriptions, and management groups.
  - 📖 Lesson: [Azure Regions, Availability Zones & Resource Hierarchy](https://www.savemycert.com/revision/azure-fundamentals/azure-regions-availability-zones-architecture/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)
  - Must know: Datacenters make up regions and regions make up geographies; the finest placement you can choose is a region plus, where offered, an availability zone, never a specific datacenter.
  - Must know: Regions differ in latency, service availability, price and compliance; some services, such as Microsoft Entra ID, Azure Traffic Manager and Azure DNS, are global and have no region.
- [ ] **Describe Azure compute and networking services**
  <br>Comparing compute types — containers, virtual machines, and functions; virtual machine options including Azure Virtual Machines, Virtual Machine Scale Sets, availability sets, and Azure Virtual Desktop; the resources required for virtual machines; application hosting options — web apps, containers, and virtual machines; virtual networking — the purpose of Azure virtual networks, subnets, peering, Azure DNS, Azure VPN Gateway, and ExpressRoute; public and private endpoints.
  - 📖 Lesson: [Azure Compute & Networking Services Explained](https://www.savemycert.com/revision/azure-fundamentals/azure-compute-networking-services/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)
  - Must know: Compute options trade control for convenience: virtual machines give the most control, containers add portability, and Azure Functions need the least management.
  - Must know: Containers share the host operating system kernel and package only the app and its dependencies; a VM runs a full guest operating system.
- [ ] **Describe Azure storage services**
  <br>Comparing Azure Storage services; storage tiers; redundancy options; storage account options and storage types; options for moving files — AzCopy, Azure Storage Explorer, and Azure File Sync; migration options — Azure Migrate and Azure Data Box.
  - 📖 Lesson: [Azure Storage Services, Tiers & Redundancy: AZ-900](https://www.savemycert.com/revision/azure-fundamentals/azure-storage-services/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)
  - Must know: Azure Blobs store unstructured objects by URL; Azure Files are SMB/NFS shares many machines mount; Azure Queues hold messages for asynchronous work; Azure Tables are NoSQL key-value; Azure Disks are block volumes attached to a VM as a local drive.
  - Must know: Hot, cool, and cold are online tiers (immediate reads); archive is offline and cheapest to store. Minimum retention is 30 days for cool, 90 for cold, and 180 for archive, with a prorated early deletion charge.
- [ ] **Describe Azure identity, access, and security**
  <br>Directory services — Microsoft Entra ID and Microsoft Entra Domain Services; authentication methods — single sign-on (SSO), multifactor authentication (MFA), and passwordless; external identities; Microsoft Entra Conditional Access; Azure role-based access control (RBAC); the concept of Zero Trust; the defense-in-depth model; the purpose of Microsoft Defender for Cloud.
  - 📖 Lesson: [Azure Identity, Access & Security: AZ-900 Guide](https://www.savemycert.com/revision/azure-fundamentals/azure-identity-access-security/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)
  - Must know: Microsoft Entra ID (formerly Azure AD) is the cloud identity and directory service; Microsoft Entra Domain Services adds managed domain join, Group Policy and Kerberos/NTLM without you running domain controllers, unlike self-managed AD DS on Azure VMs.
  - Must know: SSO gives one identity and one sign-in for many apps; MFA needs two or more factor categories (know, have, are), and location is not one of them; passwordless replaces the password with a device plus PIN or biometric, still two categories.

### Domain 3: Describe Azure management and governance

**Weight: 34%.** Cost management, governance and compliance tooling, resource deployment and management tools, and monitoring.

📝 Revision notes: [Domain 3: Describe Azure management and governance](notes/domain-3-describe-azure-management-and-governance.md)

- [ ] **Describe cost management in Azure**
  <br>Factors that can affect costs in Azure; the pricing calculator; cost management capabilities in Azure; the purpose of tags.
  - 📖 Lesson: [Azure Cost Management: Estimate, Monitor, and Reduce Cloud Spend](https://www.savemycert.com/revision/azure-fundamentals/azure-cost-management/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)
  - Must know: Azure costs depend on resource type, consumption, maintenance (leftover resources), geography, network traffic, subscription type, and Azure Marketplace purchases.
  - Must know: Deallocating a VM stops its compute charges, but its disks keep billing; deleting a VM can leave disks and public IPs behind (depending on delete options), and they keep billing until removed.
- [ ] **Describe features and tools in Azure for governance and compliance**
  <br>The purpose of Microsoft Purview in Azure; the purpose of Azure Policy; the purpose of resource locks.
  - 📖 Lesson: [Azure Governance and Compliance: Purview, Policy, and Resource Locks](https://www.savemycert.com/revision/azure-fundamentals/azure-governance-compliance-policy/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)
  - Must know: Microsoft Purview governs data across Azure, on-premises and other clouds: its data map and catalog find data, classification labels sensitive data, lineage shows how data flows, and data loss prevention helps stop sensitive data leaking.
  - Must know: Azure Policy governs resource configuration with rules such as allowed regions, required tags, allowed SKUs and required settings like HTTPS-only storage.
- [ ] **Describe features and tools for managing and deploying Azure resources**
  <br>The Azure portal; Azure Cloud Shell, Azure CLI, and Azure PowerShell; the purpose of Azure Arc; infrastructure as code (IaC); Azure Resource Manager (ARM) and ARM templates.
  - 📖 Lesson: [Azure Management and Deployment Tools: Portal, CLI, PowerShell, Arc and IaC](https://www.savemycert.com/revision/azure-fundamentals/azure-management-deployment-tools/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)
  - Must know: The Azure portal is the web-based GUI for managing Azure; dashboards are views of pinned tiles that start private and, when shared, become Azure resources whose access follows Azure RBAC.
  - Must know: Azure Cloud Shell is a browser-based Bash or PowerShell shell (portal or shell.azure.com) with the Azure CLI and Azure PowerShell preinstalled; it runs as you, and files persist only if you attach a storage account.
- [ ] **Describe monitoring tools in Azure**
  <br>The purpose of Azure Advisor; Azure Service Health; Azure Monitor, including Log Analytics, Azure Monitor alerts, and Azure Monitor Application Insights.
  - 📖 Lesson: [Azure Monitoring Tools: Advisor, Service Health and Azure Monitor](https://www.savemycert.com/revision/azure-fundamentals/azure-monitoring-tools-advisor-monitor/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)
  - Must know: Azure Advisor gives free, personalized recommendations across five categories: cost, security (from Microsoft Defender for Cloud), reliability, operational excellence, and performance; you can postpone or dismiss them.
  - Must know: Azure Monitor collects the data (for example, that a VM is idle); Azure Advisor turns that kind of usage into an actionable recommendation (resize or shut it down).

## How to study for AZ-900

1. **Read the lesson for each topic** in the checklist above, starting with the heaviest domain. They are all in the [AZ-900 revision notes](https://www.savemycert.com/revision/azure-fundamentals/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide), free with an account.
2. **Practice straight after reading.** Answer [AZ-900 practice questions](https://www.savemycert.com/practice/azure-fundamentals/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide) on the topic you just read. Each option comes with an explanation of why it is right or wrong.
3. **Review what you got wrong**, re-read that lesson section, and tick the topic off only when you get its questions right.
4. **Take a full-length [AZ-900 mock exam](https://www.savemycert.com/mocks/azure-fundamentals/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)** under the real time limit (full-length mocks need Pro). Aim to pass mocks comfortably before you book.
5. **On the last day**, skim the [AZ-900 cheat sheet](https://www.savemycert.com/cheat-sheet/azure-fundamentals/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide) instead of starting anything new.

## Sample questions

[sample-questions.md](sample-questions.md) has 20 worked AZ-900 questions with the answer, why each option is right or wrong, and the reasoning steps.

## Free resources

- [Microsoft AZ-900 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-900): the official source (Microsoft Learn)
- [AZ-900 certification overview](https://www.savemycert.com/certifications/azure-fundamentals/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)
- [AZ-900 revision notes](https://www.savemycert.com/revision/azure-fundamentals/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide): every lesson, free with an account
- [AZ-900 practice questions](https://www.savemycert.com/practice/azure-fundamentals/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide): with an explanation on every option
- [AZ-900 mock exams](https://www.savemycert.com/mocks/azure-fundamentals/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide): timed; one 10-question mock is free, full-length mocks need Pro
- [AZ-900 cheat sheet](https://www.savemycert.com/cheat-sheet/azure-fundamentals/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide): the key facts on one page
- [All certification study guides](https://github.com/savemycert/certification-study-guides)

## Contributing

Spotted an error or an out-of-date fact? [Open an issue](../../issues) with the topic and a link to the official source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and disclaimer

This guide is licensed under [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you credit **SaveMyCert** with a link to https://www.savemycert.com/.

This is an independent study resource. It is not affiliated with or endorsed by Microsoft Learn. Microsoft Certified: Azure Fundamentals and AZ-900 are trademarks of their respective owner. Exam domains and weights are taken from the official exam guide linked above.
