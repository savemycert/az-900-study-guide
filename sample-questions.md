# AZ-900 Sample Questions with Answers

20 worked practice questions for the **Microsoft Certified: Azure Fundamentals (AZ-900)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [AZ-900 practice questions](https://www.savemycert.com/practice/azure-fundamentals/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide) on SaveMyCert.

## Question 1

*Describe cloud concepts*

**Which statement best defines cloud computing?** Choose one.

- **a.** Sharing computing resources between branch offices over a private wide area network
- **b.** Leasing dedicated servers on a multi-year contract that is billed whether used or not
- **c.** Running computing workloads on servers your own IT team buys, houses, and maintains
- **d.** Renting compute, storage, and networking over the internet and paying for what you use

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ A private WAN only connects your own sites; it does not deliver rentable compute, storage, and networking services from a provider.
- **b** ❌ A fixed multi-year lease charges for capacity regardless of use, so it lacks the on-demand, pay-for-use character of cloud computing.
- **c** ❌ This is a traditional on-premises datacenter: you buy and own the hardware up front, which is what cloud computing replaces.
- **d** ✅ Cloud computing is the delivery of computing services over the internet, rented on demand and billed for what you consume.

**The concept.** Cloud computing is the on-demand delivery of computing services over the internet, paid for as you use them.

**Why this is correct.** The definition has two parts: the services (compute, storage, networking) are delivered over the internet by a provider, and you rent them on demand rather than owning them, paying for what you use. Running your own servers is on-premises; a multi-year lease bills you whether or not you use the capacity; and a private WAN between your own offices delivers no provider services at all.

**How to reason it out**

1. Look for both halves of the definition: delivered over the internet, and rented rather than owned.
2. Reject anything where you buy and own the hardware (on-premises).
3. Reject arrangements billed regardless of use, which are not pay-as-you-go.
4. Choose the option that rents compute, storage, and networking and bills for use.

> **Exam tip:** Cloud computing = renting compute, storage, and networking over the internet, paying only for what you use.

</details>

📖 Learn this topic: [What Is Cloud Computing? An Azure AZ-900 Guide](https://www.savemycert.com/revision/azure-fundamentals/what-is-cloud-computing-azure/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)

---

## Question 2

*Describe cloud concepts*

**A developer needs a test server. In the Azure portal she creates a virtual machine in a few minutes, with no purchase order or wait for hardware, and deletes it when testing ends. Which cloud computing characteristic does this show?** Choose one.

- **a.** Capital expenditure on server capacity in advance
- **b.** Shared responsibility for securing the resources
- **c.** Dedicated single-tenant hardware for each customer
- **d.** On-demand provisioning and release of resources

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Capital expenditure means buying hardware up front; the developer bought nothing and raised no purchase order.
- **b** ❌ Shared responsibility describes who secures which layer; the scenario is about how quickly the server was obtained and released.
- **c** ❌ Dedicated single-tenant hardware describes a private cloud, and nothing in the scenario says the VM runs on dedicated hardware.
- **d** ✅ Creating a resource in minutes when needed and removing it when finished is on-demand provisioning, a defining trait of cloud computing.

**The concept.** On-demand provisioning lets you obtain resources in minutes and release them when you no longer need them.

**Why this is correct.** The deciding details are speed and reversibility: the VM existed within minutes without buying hardware, and it was removed when the work ended. That is on-demand provisioning and release. Shared responsibility is about security duties, dedicated hardware is a private-cloud trait, and capital expenditure is the up-front purchase the developer avoided.

**How to reason it out**

1. Note what happened: a server appeared in minutes and was deleted afterwards.
2. Ask which characteristic is about getting and releasing resources when needed.
3. Rule out the security split, the deployment-model trait, and the up-front spending type.

> **Exam tip:** Get it in minutes, give it back when done: that is on-demand provisioning in the cloud.

</details>

📖 Learn this topic: [What Is Cloud Computing? An Azure AZ-900 Guide](https://www.savemycert.com/revision/azure-fundamentals/what-is-cloud-computing-azure/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)

---

## Question 3

*Describe cloud concepts*

**Under the consumption-based model, what does an organization pay for?** Choose one.

- **a.** A fixed monthly fee for an agreed amount of capacity, used or not
- **b.** The resources it actually uses, for as long as it uses them
- **c.** Enough capacity for its forecast peak, bought before it is needed
- **d.** Hardware it purchases once and then depreciates over several years

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ A fixed fee for agreed capacity is charged whether or not the capacity is used, which is the opposite of paying by consumption.
- **b** ✅ The consumption-based model bills for the resources consumed and only for the time they are consumed.
- **c** ❌ Buying for a forecast peak in advance is traditional capacity planning, which the consumption model removes.
- **d** ❌ Purchasing and depreciating hardware is a capital expense on owned assets, not consumption-based billing.

**The concept.** The consumption-based model charges only for the resources used, for as long as they are used.

**Why this is correct.** With the consumption-based model you rent resources and release them when done, paying for what you used and nothing more. A fixed fee for agreed capacity charges for idle capacity; buying for a forecast peak and depreciating purchased hardware are both up-front, ownership-based spending that the model replaces.

**How to reason it out**

1. Recall that consumption-based billing tracks actual usage over time.
2. Reject options that charge regardless of usage (fixed fees).
3. Reject options that buy capacity or hardware in advance.

> **Exam tip:** Consumption-based means you pay for what you use, for as long as you use it, and nothing for idle capacity.

</details>

📖 Learn this topic: [What Is Cloud Computing? An Azure AZ-900 Guide](https://www.savemycert.com/revision/azure-fundamentals/what-is-cloud-computing-azure/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)

---

## Question 4

*Describe cloud concepts*

**Which cloud benefit is best described as keeping an application running and reachable for users, with as little downtime as possible, even when individual components fail?** Choose one.

- **a.** Performance predictability
- **b.** High availability
- **c.** Elasticity
- **d.** Governance

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Performance predictability is about the application performing consistently as demand changes; it does not describe keeping the application up with minimal downtime.
- **b** ✅ High availability is keeping an application up and reachable whenever users need it, with minimal downtime.
- **c** ❌ Elasticity is resources being added and removed automatically as demand changes; it is about capacity, not about minimizing downtime.
- **d** ❌ Governance is setting and enforcing rules and standards across resources, not keeping an application running.

**The concept.** High availability keeps an application running with minimal downtime.

**Why this is correct.** High availability is the benefit that keeps an application up and reachable with as little downtime as possible; providers express it as an uptime percentage in their service-level agreements. Elasticity is about matching capacity to demand and performance predictability is about consistent performance; neither is the definition of minimal downtime, and governance is about rules and standards.

**How to reason it out**

1. Find the requirement in the stem: the application stays running and reachable with minimal downtime.
2. Recall that uptime and minimal downtime define high availability.
3. Set aside the capacity and performance benefits (elasticity, performance predictability) and the rules benefit (governance).

> **Exam tip:** Minimal downtime is the signal for high availability.

</details>

📖 Learn this topic: [Benefits of Cloud Services: An Azure AZ-900 Guide](https://www.savemycert.com/revision/azure-fundamentals/benefits-of-cloud-services-azure/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)

---

## Question 5

*Describe cloud concepts*

**Which cloud service type rents you fundamental computing resources such as virtual machines, storage, and networking, while you manage the operating system and everything above it?** Choose one.

- **a.** Infrastructure as a Service (IaaS)
- **b.** Platform as a Service (PaaS)
- **c.** Software as a Service (SaaS)
- **d.** Serverless computing (Function as a Service)

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ IaaS rents the raw infrastructure; the provider runs the hardware and virtualization while you manage the operating system upward.
- **b** ❌ In PaaS the provider manages the operating system and runtime for you, so you do not manage the OS.
- **c** ❌ SaaS delivers finished software with the provider managing nearly the whole stack, not rented infrastructure you administer.
- **d** ❌ Serverless (Function as a Service) runs your code on demand with no virtual machines to rent or operating system to manage, the opposite of this description.

**The concept.** Infrastructure as a Service (IaaS) rents computing infrastructure such as virtual machines, storage, and networking, and leaves the operating system and everything above it to you.

**Why this is correct.** IaaS hands you the lowest layers as a service but leaves the operating system and everything above it to you, which matches the description exactly. PaaS is wrong because the provider also manages the OS and runtime. SaaS is wrong because it is a finished application, not infrastructure you administer. Serverless computing removes servers and the OS from your view entirely, so there is nothing for you to manage at the OS level.

**How to reason it out**

1. Identify the clue: you manage the operating system and everything above it.
2. Recall that only IaaS leaves the operating system to the customer.
3. Rule out PaaS, SaaS, and serverless, where the provider manages the OS.

> **Exam tip:** IaaS = rented infrastructure where you still manage the operating system yourself.

</details>

📖 Learn this topic: [IaaS vs PaaS vs SaaS: Cloud Service Types Explained](https://www.savemycert.com/revision/azure-fundamentals/iaas-paas-saas-azure/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)

---

## Question 6

*Describe cloud concepts*

**An online shop adds extra Azure capacity for its busy December period and removes it in January, paying only for the weeks it used the extra capacity. Which cloud concept does this illustrate?** Choose one.

- **a.** A hybrid cloud deployment
- **b.** A capital expense
- **c.** The consumption-based model
- **d.** The shared responsibility model

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Hybrid describes connecting public and private clouds, not paying only for temporary capacity.
- **b** ❌ A capital expense is an up-front purchase of owned assets, the opposite of paying only for capacity used briefly.
- **c** ✅ Paying only for the capacity used during the busy period is the pay-as-you-go, consumption-based model.
- **d** ❌ Shared responsibility is about who secures which layer, not about paying for capacity you use.

**The concept.** Paying only for temporary, used capacity is consumption-based pricing.

**Why this is correct.** Adding capacity for a peak and paying only for those weeks is pay-as-you-go, the consumption-based model. Shared responsibility is a security split, hybrid is a deployment mix, and CapEx is an up-front purchase, so none fit a scenario about paying for used capacity.

**How to reason it out**

1. Spot the trigger: paying only for the weeks of extra capacity.
2. Map paying for what you use to the consumption-based model.
3. Eliminate security, deployment, and CapEx options.

> **Exam tip:** Scaling spend up and down with real demand and paying only for what you use signals the consumption-based model.

</details>

📖 Learn this topic: [What Is Cloud Computing? An Azure AZ-900 Guide](https://www.savemycert.com/revision/azure-fundamentals/what-is-cloud-computing-azure/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)

---

## Question 7

*Describe Azure architecture and services*

**Which term describes one or more physically separate datacenters within a single Azure region, each with independent power, cooling, and networking?** Choose one.

- **a.** Availability zone
- **b.** Availability set
- **c.** Sovereign region
- **d.** Region pair

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ An availability zone is one or more physically separate datacenters inside a region, each with independent power, cooling, and networking, so one datacenter failing does not take down resources in another zone.
- **b** ❌ An availability set spreads virtual machines across fault and update domains (racks) inside a datacenter; it does not describe separate datacenters with their own power and cooling.
- **c** ❌ A sovereign region is an isolated instance of Azure, such as Azure Government, kept apart from the global cloud for compliance; it is a whole cloud, not a datacenter grouping inside a region.
- **d** ❌ A region pair links two whole regions (usually in the same geography) for geo-replication and recovery sequencing; it is not a set of datacenters inside one region.

**The concept.** Availability zones are physically separate datacenters within one Azure region.

**Why this is correct.** The defining facts of an availability zone are: inside one region, physically separate, and independent power, cooling, and networking. An availability set is the tempting near-twin, but it only separates racks (fault and update domains) inside a datacenter. A region pair spans two regions, and a sovereign region is an entire isolated Azure cloud.

**How to reason it out**

1. Note the scope: separate datacenters, but still inside a single region.
2. Match that scope to availability zones.
3. Separate it from availability sets (racks inside a datacenter), region pairs (two regions) and sovereign regions (isolated clouds).

> **Exam tip:** Separate datacenters inside one region, each with its own power, cooling and network: availability zones.

</details>

📖 Learn this topic: [Azure Regions, Availability Zones & Resource Hierarchy](https://www.savemycert.com/revision/azure-fundamentals/azure-regions-availability-zones-architecture/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)

---

## Question 8

*Describe Azure architecture and services*

**A company in Canada Central wants Azure to copy its storage account data automatically to a second region in the same geography, so that a disaster affecting the whole primary region does not destroy the only copy. Which configuration meets this need?** Choose one.

- **a.** Geo-redundant storage that replicates to East US
- **b.** Geo-redundant storage that replicates to Canada East
- **c.** Zone-redundant storage across Canada Central's zones
- **d.** Geo-redundant storage to a region the company picks

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Geo-redundant storage replicates only to the primary region's pair, and East US is in the United States geography, not Canada, so this configuration does not exist and would break the same-geography requirement.
- **b** ✅ Canada Central is paired with Canada East in the Canada geography, and geo-redundant storage replicates asynchronously to the paired region, so a copy survives a region-wide disaster.
- **c** ❌ Zone-redundant storage spreads copies across the availability zones of Canada Central, but every zone is inside that one region, so a region-wide disaster affects every copy.
- **d** ❌ Geo-redundant storage does not let you choose the secondary region; the secondary is always the primary region's pair (Canada East for Canada Central).

**The concept.** Geo-redundant storage replicates to the primary region's pair, which for most regions is a second region in the same geography.

**Why this is correct.** The requirement is an automatic copy in a different region that is still in the same geography. Geo-redundant storage (GRS) copies data to the primary region's paired region, and Canada Central's pair is Canada East. Zone-redundant storage is tempting because it adds resilience, but it never leaves the region. GRS cannot target an arbitrary region: the secondary is fixed by the pairing, so neither East US nor a region of your choosing is possible.

**How to reason it out**

1. Spot the scope of failure: the whole primary region.
2. Rule out anything that stays inside the region, such as zone-redundant storage.
3. Recall that GRS always replicates to the region pair, which you cannot choose.
4. Canada Central's pair is Canada East, in the same geography.

> **Exam tip:** GRS copies to the region pair, fixed by Azure; zone-redundant storage never leaves the region.

</details>

📖 Learn this topic: [Azure Regions, Availability Zones & Resource Hierarchy](https://www.savemycert.com/revision/azure-fundamentals/azure-regions-availability-zones-architecture/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)

---

## Question 9

*Describe Azure architecture and services*

**In Azure, what is a resource group?** Choose one.

- **a.** A group of physical datacenters inside one Azure region
- **b.** A billing boundary that produces its own separate invoice
- **c.** A logical container for resources that share a lifecycle
- **d.** A container that groups several subscriptions together

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Physically separate datacenters inside a region are availability zones; a resource group is logical, not physical.
- **b** ❌ The boundary that gets its own bill is the subscription; resource groups can be used to view costs but do not produce invoices.
- **c** ✅ A resource group is a logical container that holds related resources so they can be deployed, managed, and deleted together.
- **d** ❌ Grouping several subscriptions is the job of a management group; a resource group sits inside one subscription.

**The concept.** A resource group is a logical container for related resources.

**Why this is correct.** A resource group logically groups resources that are managed together, typically because they share a lifecycle. The subscription is the billing boundary, availability zones are physical datacenter groupings, and management groups organize subscriptions.

**How to reason it out**

1. Recall the definition: a logical container for related resources.
2. Remember which level does billing (subscription) and which groups subscriptions (management group).
3. Reject anything physical, because resource groups are purely logical.

> **Exam tip:** A resource group is a logical container for resources that are managed together.

</details>

📖 Learn this topic: [Azure Regions, Availability Zones & Resource Hierarchy](https://www.savemycert.com/revision/azure-fundamentals/azure-regions-availability-zones-architecture/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)

---

## Question 10

*Describe Azure architecture and services*

**Which Azure compute service is serverless, runs small pieces of code only when a trigger fires, and charges you per execution?** Choose one.

- **a.** Azure Functions
- **b.** Azure Kubernetes Service
- **c.** Azure App Service
- **d.** Azure Virtual Machines

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Azure Functions is a serverless service that runs your code only when a trigger fires and bills per execution, so idle code costs almost nothing.
- **b** ❌ Azure Kubernetes Service orchestrates containers at scale; it is not a serverless pay-per-execution function service.
- **c** ❌ App Service is a platform for hosting web apps and APIs, not a per-execution serverless code runner.
- **d** ❌ Virtual machines run continuously and require you to manage the operating system; they are not serverless or pay-per-execution.

**The concept.** Azure Functions is serverless, event-driven, and billed per execution.

**Why this is correct.** Functions runs on-demand when a trigger fires and charges only when code runs, matching all three clues. Virtual machines are always-on IaaS, App Service hosts full apps, and Kubernetes Service orchestrates containers.

**How to reason it out**

1. Spot the clues: serverless, trigger-driven, pay per execution.
2. Match them to Azure Functions.
3. Reject always-on VMs, App Service, and container orchestration.

> **Exam tip:** Serverless plus pay-per-execution equals Azure Functions.

</details>

📖 Learn this topic: [Azure Compute & Networking Services Explained](https://www.savemycert.com/revision/azure-fundamentals/azure-compute-networking-services/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)

---

## Question 11

*Describe Azure architecture and services*

**A developer needs to store large numbers of images, videos, and backup files as unstructured objects that applications read by their own web address. Which Azure storage service fits this need?** Choose one.

- **a.** Azure Blob Storage
- **b.** Azure Table Storage
- **c.** Azure Queue Storage
- **d.** Azure Files

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Blob Storage is object storage for unstructured data such as images, video, and backups, and each blob has its own web address.
- **b** ❌ Table Storage is a NoSQL key-value store for structured records, not unstructured media.
- **c** ❌ Queue Storage holds messages passed between application components, not media files.
- **d** ❌ Azure Files provides managed file shares mounted like a network drive, not individually addressed objects.

**The concept.** Azure Blob Storage is object storage for unstructured data.

**Why this is correct.** The scenario describes unstructured objects (images, video, backups) each reachable by a web address, which is exactly Blob Storage. Files offers mounted shares, Queue holds messages, and Table stores key-value records, so none matches unstructured object data.

**How to reason it out**

1. Notice the data is unstructured objects with no fixed format.
2. Recall that object storage for unstructured data means Blob Storage.
3. Rule out Files, Queue, and Table, which serve shares, messages, and key-value data.

> **Exam tip:** Object storage for unstructured data (images, video, backups) is Azure Blob Storage.

</details>

📖 Learn this topic: [Azure Storage Services, Tiers & Redundancy: AZ-900](https://www.savemycert.com/revision/azure-fundamentals/azure-storage-services/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)

---

## Question 12

*Describe Azure architecture and services*

**Which Azure service is the cloud-based identity and directory service, formerly known as Azure Active Directory (Azure AD), that stores user accounts and verifies sign-ins?** Choose one.

- **a.** Microsoft Defender for Cloud
- **b.** Azure RBAC
- **c.** Microsoft Entra Domain Services
- **d.** Microsoft Entra ID

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Defender for Cloud monitors security posture and workloads, not an identity directory.
- **b** ❌ Azure RBAC assigns roles for authorization; it is not the directory that stores accounts.
- **c** ❌ Domain Services adds managed traditional domain features; it is not the renamed Azure AD directory itself.
- **d** ✅ Microsoft Entra ID is Azure's cloud identity and directory service, formerly named Azure Active Directory (Azure AD).

**The concept.** Microsoft Entra ID is the cloud directory formerly called Azure AD.

**Why this is correct.** The cloud identity and directory service renamed from Azure Active Directory is Microsoft Entra ID. RBAC handles authorization, Defender for Cloud handles security posture, and Domain Services adds legacy domain features rather than being the renamed directory.

**How to reason it out**

1. Recall that Azure AD was renamed to Microsoft Entra ID.
2. Match the cloud directory that stores accounts to Entra ID.
3. Rule out RBAC, Defender for Cloud, and Domain Services.

> **Exam tip:** Microsoft Entra ID is Azure's cloud identity and directory service, formerly Azure Active Directory (Azure AD).

</details>

📖 Learn this topic: [Azure Identity, Access & Security: AZ-900 Guide](https://www.savemycert.com/revision/azure-fundamentals/azure-identity-access-security/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)

---

## Question 13

*Describe Azure architecture and services*

**Which Azure construct is described as both a billing boundary and an access control boundary?** Choose one.

- **a.** Resource group
- **b.** Subscription
- **c.** Microsoft Entra tenant
- **d.** Management group

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ A resource group is a logical container where access can be assigned, but it is not a billing boundary that generates its own invoice.
- **b** ✅ A subscription receives its own bill for the usage inside it and is a boundary where access is assigned, so it is both a billing and an access control boundary.
- **c** ❌ A Microsoft Entra tenant is the identity directory that subscriptions trust for sign-in; it is not the billing boundary for Azure resource usage.
- **d** ❌ A management group organizes subscriptions and passes settings down to them, but billing happens per subscription, not per management group.

**The concept.** The subscription is both the billing boundary and an access control boundary.

**Why this is correct.** Microsoft describes a subscription as a billing boundary (separate billing reports and invoices per subscription) and an access control boundary (access policies are applied at subscription level). Resource groups and management groups can also carry access assignments, which makes them tempting, but neither is a billing boundary. The Entra tenant is the identity directory, not where usage is billed.

**How to reason it out**

1. Look for the construct that is both billing and access.
2. Access can be assigned at several levels, so billing decides it.
3. Billing is per subscription.

> **Exam tip:** Subscription = billing boundary + access control boundary.

</details>

📖 Learn this topic: [Azure Regions, Availability Zones & Resource Hierarchy](https://www.savemycert.com/revision/azure-fundamentals/azure-regions-availability-zones-architecture/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)

---

## Question 14

*Describe Azure architecture and services*

**Which Azure compute option gives you the most control by letting you manage the operating system and installed software yourself?** Choose one.

- **a.** Azure Virtual Machines
- **b.** Azure Container Instances
- **c.** Azure App Service
- **d.** Azure Functions

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ A virtual machine is infrastructure as a service where you manage the operating system, patches, and software, giving the most control of any compute option.
- **b** ❌ Container Instances runs a packaged container; you manage the app and container, not a full operating system with the control a VM gives.
- **c** ❌ App Service is a platform-as-a-service option where Azure manages the servers, so you trade control for convenience.
- **d** ❌ With Functions you supply only code and Azure manages everything else, so it offers the least control, not the most.

**The concept.** Virtual machines are IaaS and give the most control.

**Why this is correct.** A VM lets you manage the operating system and software while Azure supplies the hardware, which is the most control of any compute type. Functions offers the least control, containers manage the app and container, and App Service hands server management to Azure.

**How to reason it out**

1. Identify the request: most control, manage the OS.
2. Recall the control scale from VM (most) to Functions (least).
3. Select virtual machines.

> **Exam tip:** Most control and managing the OS yourself means virtual machines (IaaS).

</details>

📖 Learn this topic: [Azure Compute & Networking Services Explained](https://www.savemycert.com/revision/azure-fundamentals/azure-compute-networking-services/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)

---

## Question 15

*Describe Azure management and governance*

**Your team is designing a new web solution and needs an estimated monthly cost of the Azure services it will use before anything is created in the subscription. Which tool should you use?** Choose one.

- **a.** An Azure Catalyst business case
- **b.** Cost analysis in Microsoft Cost Management
- **c.** Azure Advisor cost recommendations
- **d.** The Azure pricing calculator

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ An Azure Catalyst business case is built from discovered on-premises servers you plan to migrate, not from a new design with no existing workload.
- **b** ❌ Cost analysis reports on spend that has already happened in a subscription; a design that has not been deployed has no costs to analyze.
- **c** ❌ Advisor recommends savings on resources that are already running; it does not price a solution that does not exist yet.
- **d** ✅ The pricing calculator lets you add the planned services, choose sizes, regions and hours, and returns an estimated monthly total without provisioning anything.

**The concept.** The Azure pricing calculator estimates the cost of a planned configuration before deployment.

**Why this is correct.** The pricing calculator is a modelling tool: you add the services you intend to use, set options such as size, region, tier and hours, and it returns an estimate. Nothing is provisioned and nothing is charged. Cost analysis and Advisor both work from resources that already exist, and an Azure Catalyst (formerly Azure Migrate) business case starts from on-premises servers that are being migrated, so neither fits a brand-new design with nothing deployed.

**How to reason it out**

1. Note that nothing exists in the subscription yet.
2. Rule out tools that read real usage (cost analysis, Advisor).
3. Rule out migration tooling, which starts from existing on-premises servers.
4. Pick the pricing calculator for a pre-deployment estimate.

> **Exam tip:** No resources yet and you need a price? Use the pricing calculator.

</details>

📖 Learn this topic: [Azure Cost Management: Estimate, Monitor, and Reduce Cloud Spend](https://www.savemycert.com/revision/azure-fundamentals/azure-cost-management/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)

---

## Question 16

*Describe Azure management and governance*

**Leadership wants a business case that compares the cost of running workloads in your current on-premises datacenter against running them in Azure. Which tool is designed for this comparison?** Choose one.

- **a.** Microsoft Cost Management
- **b.** The Azure Pricing Calculator
- **c.** Azure Policy
- **d.** The Total Cost of Ownership (TCO) Calculator

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Cost Management analyzes actual Azure spend after deployment; it does not compare on-premises costs with Azure.
- **b** ❌ The Pricing Calculator prices a set of Azure services you plan to deploy; it does not model your existing on-premises environment for comparison.
- **c** ❌ Azure Policy enforces configuration rules on resources and has nothing to do with cost comparison.
- **d** ✅ The TCO Calculator models on-premises costs and the equivalent Azure costs side by side, which is exactly the migration comparison described.

**The concept.** The TCO Calculator compares on-premises costs with the equivalent Azure costs.

**Why this is correct.** The TCO Calculator is built for migration business cases: you describe your datacenter and it estimates on-premises cost versus Azure over several years. The Pricing Calculator prices only Azure services, Cost Management reports real spend, and Azure Policy is a governance tool, so none of them make the on-premises-versus-cloud comparison.

**How to reason it out**

1. Spot the phrase: compare on-premises with Azure.
2. Match a datacenter-versus-cloud comparison to the TCO Calculator.
3. Separate it from the Pricing Calculator, which only prices Azure services.

> **Exam tip:** Use the TCO Calculator to compare running workloads on-premises versus in Azure.

</details>

📖 Learn this topic: [Azure Cost Management: Estimate, Monitor, and Reduce Cloud Spend](https://www.savemycert.com/revision/azure-fundamentals/azure-cost-management/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)

---

## Question 17

*Describe Azure management and governance*

**A company keeps data in Azure SQL Database, on-premises SQL Server and Amazon S3. It wants one place where analysts can search for datasets and see which ones hold sensitive data. Which service should it use?** Choose one.

- **a.** Azure Data Factory
- **b.** Azure Policy
- **c.** Microsoft Purview
- **d.** Azure Arc

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Data Factory copies and transforms data between stores in pipelines; it moves data but does not give analysts a searchable catalog or classify sensitive content.
- **b** ❌ Azure Policy checks how Azure resources are configured (region, tags, SKUs); it does not scan or catalog the data stored inside them, and it does not reach Amazon S3.
- **c** ✅ Microsoft Purview scans data sources across Azure, on-premises and other clouds, builds a searchable catalog and classifies sensitive data.
- **d** ❌ Azure Arc brings servers and Kubernetes clusters outside Azure under Azure management; it manages resources, not a searchable catalog of the data they hold.

**The concept.** Microsoft Purview is the unified data governance service across Azure, on-premises and multicloud estates.

**Why this is correct.** Searching for datasets and finding where sensitive data lives, across Azure, on-premises and another cloud, is data governance, which is Microsoft Purview. Azure Arc is the tempting choice because it also spans on-premises and other clouds, but Arc manages the servers and clusters themselves, not the data catalog. Azure Policy governs resource configuration, and Data Factory moves data rather than cataloging it.

**How to reason it out**

1. Identify the need: find datasets and spot sensitive data.
2. Recognise that as data governance, not resource management.
3. Note the estate spans Azure, on-premises and another cloud, which Purview can scan.
4. Reject Arc (manages resources), Policy (configuration) and Data Factory (moves data).

> **Exam tip:** Govern the data itself (catalog, classify, discover) with Microsoft Purview; manage the resources with other tools.

</details>

📖 Learn this topic: [Azure Governance and Compliance: Purview, Policy, and Resource Locks](https://www.savemycert.com/revision/azure-fundamentals/azure-governance-compliance-policy/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)

---

## Question 18

*Describe Azure management and governance*

**Which Azure tool is a web-based graphical user interface (GUI) that you open in a browser to create, configure, and manage Azure resources by pointing and clicking?** Choose one.

- **a.** A Bicep file
- **b.** The Azure CLI
- **c.** The Azure portal
- **d.** Azure PowerShell

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ A Bicep file is an infrastructure as code definition, not an interactive graphical interface.
- **b** ❌ The Azure CLI is a command-line tool where you type az commands, not a graphical point-and-click interface.
- **c** ✅ The Azure portal is the web-based GUI where you point and click to manage almost every Azure resource from one place.
- **d** ❌ Azure PowerShell is a set of command-line cmdlets, not a graphical web interface.

**The concept.** The Azure portal is Azure's web-based graphical interface for managing resources.

**Why this is correct.** The portal is the only option that is a point-and-click web GUI. The Azure CLI and Azure PowerShell are text-based command-line tools, and a Bicep file is code you author, not an interactive interface.

**How to reason it out**

1. Identify the key phrase: web-based graphical interface for point-and-click management.
2. Match it to the Azure portal, the only graphical option listed.
3. Rule out CLI, PowerShell, and Bicep because they are text or code, not a GUI.

> **Exam tip:** A web-based graphical interface to manage Azure by clicking is the Azure portal.

</details>

📖 Learn this topic: [Azure Management and Deployment Tools: Portal, CLI, PowerShell, Arc and IaC](https://www.savemycert.com/revision/azure-fundamentals/azure-management-deployment-tools/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)

---

## Question 19

*Describe Azure management and governance*

**Which Azure service analyzes your resources and provides personalized recommendations across cost, security, reliability, operational excellence, and performance?** Choose one.

- **a.** Azure Service Health
- **b.** Log Analytics
- **c.** Azure Advisor
- **d.** Azure Monitor

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Service Health tells you whether an Azure issue is affecting you; it does not give best-practice recommendations across five pillars.
- **b** ❌ Log Analytics is where you query logs with KQL, not where you receive recommendations.
- **c** ✅ Azure Advisor gives personalized recommendations organized into those five categories to help you follow best practices.
- **d** ❌ Azure Monitor collects and analyzes telemetry from your resources; the personalized recommendation engine is Azure Advisor.

**The concept.** Azure Advisor gives personalized recommendations across five categories.

**Why this is correct.** Advisor's five categories are cost, security, reliability, operational excellence, and performance. Service Health reports on Azure's own status, Azure Monitor collects telemetry, and Log Analytics queries logs.

**How to reason it out**

1. Note the phrase: personalized recommendations across five pillars.
2. Match it to Azure Advisor.
3. Rule out Service Health, Azure Monitor, and Log Analytics.

> **Exam tip:** Personalized recommendations across cost, security, reliability, operational excellence, and performance come from Azure Advisor.

</details>

📖 Learn this topic: [Azure Monitoring Tools: Advisor, Service Health and Azure Monitor](https://www.savemycert.com/revision/azure-fundamentals/azure-monitoring-tools-advisor-monitor/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)

---

## Question 20

*Describe Azure management and governance*

**Your workloads have been running in Azure for two months. Finance wants a breakdown of what they have cost so far and an email warning if next month's spend nears an agreed limit. Which tool provides both?** Choose one.

- **a.** Azure Monitor
- **b.** Microsoft Cost Management
- **c.** The Azure pricing calculator
- **d.** Azure Advisor

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Azure Monitor alerts on metrics and logs about resource health and performance; spending breakdowns and budget alerts live in Cost Management.
- **b** ✅ Cost Management reads real usage: cost analysis breaks down what has been spent, and a budget with an alert emails recipients when spend reaches a threshold.
- **c** ❌ The pricing calculator only produces estimates from values you enter; it never sees the subscription's real spend and cannot send alerts.
- **d** ❌ Advisor suggests ways to save on running resources, but it does not report spend to date or alert on a spending limit.

**The concept.** Microsoft Cost Management reports and controls actual spend after deployment.

**Why this is correct.** Once resources are running, real spend is reported by Microsoft Cost Management: cost analysis shows where the money went, and budgets raise alerts as spend approaches a threshold. The pricing calculator is a pre-deployment estimator with no access to usage. Advisor gives recommendations rather than spend reports or limits, and Azure Monitor alerts on performance and health signals, not on cost.

**How to reason it out**

1. Note that the resources already exist and real spend is wanted.
2. Match spend-to-date plus a threshold warning to Cost Management.
3. Exclude the estimator and the tools that watch performance or give advice.

> **Exam tip:** Actual spend and budget alerts after deployment: Microsoft Cost Management.

</details>

📖 Learn this topic: [Azure Cost Management: Estimate, Monitor, and Reduce Cloud Spend](https://www.savemycert.com/revision/azure-fundamentals/azure-cost-management/?utm_source=github&utm_medium=readme&utm_campaign=az-900-study-guide)

---

[← Back to the AZ-900 study guide](README.md)
