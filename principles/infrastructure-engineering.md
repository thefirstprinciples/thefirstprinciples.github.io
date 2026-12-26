---
description: Thirty first principles for building and running infrastructure, each with an example of how it is applied at Burdenoff.
---
### Infrastructure Engineering - The first principles

#### Authors

- Vignesh T.V. [ [Github](https://github.com/tvvignesh) · [Twitter](https://twitter.com/techahoy) · [Medium](https://medium.com/@tvvignesh) · [LinkedIn](https://www.linkedin.com/in/tvvignesh) · [Website](https://tvvignesh.com/) ]

*Last updated: 26 December 2026*

#### How to read this page

Twenty of the principles below were written in 2020, and ten were added in 2026 from the experience of running the platform. Under each one, a note headed *At Burdenoff* now shows how it is applied in the infrastructure that runs the [Burdenoff](https://burdenoff.com) products, naming the tools used. The notes describe the platform as it stands, including the parts that are not finished. They are examples and not prescriptions.

#### Contents

- [Part 1: Design](#part-1-design)
- [Part 2: Change and delivery](#part-2-change-and-delivery)
- [Part 3: Data and state](#part-3-data-and-state)
- [Part 4: Reliability](#part-4-reliability)
- [Part 5: Security](#part-5-security)
- [Part 6: Operating it](#part-6-operating-it)
- [What these principles cost](#what-these-principles-cost)
- [In short](#in-short)
- [What we have built with these first principles](#what-we-have-built-with-these-first-principles)

#### The Principles

##### Part 1: Design

**Standards, Abstractions and Encapsulation**

In reality, infrastructure is composed of various components each fulfilling a specific responsibility as part of the complete stack with responsibilities ranging from networking, compute, storage and more over time with a lot of peripherals now available to use. While it is definitely healthy to have a freedom of choice and competition, it is very important to note that this should not be presented as a challenge, but be seen as an empowering force for the users.

And this can only happen only if there are sensible standards and abstractions around all of these disparate components thus abstracting all the complexity away from the end users but at the same time, allowing them to modify it wherever needed. 

Infrastructure should be seen as nothing but a "**Black Box**" which is decomposable into multiple different black boxes as needed with each black box fulfilling a separate responsibility.

*At Burdenoff:* every repository and resource follows one naming pattern, and each backend service is described by a single entry in a specification file from which its Kubernetes manifests are generated. A shared backend SDK hides the database, the cache, the event stream and the workflow engine behind the same interfaces in every service, so a team building a product does not deal with the infrastructure directly. The whole platform is drawn as six layers, from the screen down to the cloud, and each layer can be opened up on its own.

**Modularity, Single Responsibility & Incremental Scalability**

Every piece of the infrastructure should be a black box by itself and thereby modular with its own set of APIs each fulfilling a single responsibility which are then orchestrated together to fulfill the complete use case. This not only reduces the possibility of errors creeping in with each module handling its own release cycle, but it also allows for things like incremental adoption and scalability from small to large projects just using the modules which they really need to satisfy their use case.

This also allows for scalability at the module level depending on your use case.

*At Burdenoff:* the platform is split into two layers, each on its own Kubernetes clusters: a global layer for what a person has once, such as sign-in and billing, and a workspace layer for everything that belongs to a workspace. Each layer is made of small services with one responsibility each, and every service has its own PostgreSQL database with its own credentials. About a hundred production services scale out on their own when CPU or memory use rises, and the cloud resources are described in 18 separate OpenTofu roots, so one part can change without touching the others.

**Extendibility**

While it is important to abstract and encapsulate the various infrastructure components, it should also be extendible by anyone as needed via something like APIs which allows users to build on top of these components as specific to their use case.

This is important cause not every use case in the world can be natively addressed and adding them all to the core would most often seem nonsensical. Keeping this in mind, a plugin driven approach is often empowering to the entire ecosystem in general.

*At Burdenoff:* replaceable parts sit behind a seam. Search over documents runs on Amazon OpenSearch, with pgvector inside PostgreSQL kept as a fallback that can be switched on by configuration. Code sandboxes can run on more than one backend, an AWS Lambda microVM or a Cloudflare sandbox. A new service joins the platform by adding an entry to the specification file, and a new kind of repository gets its pipeline by calling the shared GitHub Actions workflows. The platform itself is reachable through one GraphQL API, with SDKs, a command line tool and MCP servers on top of it.

**Infrastructure should be dumb**

While this might sound crazy, the true fact is that the more dumb the infrastructure is the way better it is for stability and maintainability. As we mentioned above, every module should have a single responsibility and this should be in such a way that there is always a cause to a change in the infrastructure.

For instance, if your infrastructure has to auto scale, it is often better to do it without introducing too much complexity to the infrastructure or its controllers itself. Rather, try to dumb it down as much as possible and use some sensible criteria either from experience or from the historical data to take decisions on the scale either manually or automatically depending on how often such changes are needed. Asking your infrastructure to do too much for you will just raise the complexity. Or if you are indeed looking to create a smart infrastructure system, try to spread the complexity rather than keeping it locked into a single component.

*At Burdenoff:* scaling decisions use simple signals. Services scale on CPU and memory, the workflow workers scale on the length of their job queue with KEDA, and Karpenter adds servers within hard limits that are kept in Git. The databases are ordinary provisioned PostgreSQL instances whose size is changed by a planned step, a choice made after comparing them with serverless alternatives. There is no service mesh. Authentication, permissions and routing live in the gateways and the services, where they can be read and tested as code.

**Sensible defaults**

While we discuss all of these principles, effort must also be made to provide sensible defaults wherever possible allowing the users to incrementally adopt, change or scale as needed. Sensible defaults includes making every piece of infrastructure secure by default, allow basic functionalities like monitoring, logging, backups, failover, etc. without having to manually configure it to work.

This can prevent a lot of issues which just happen due to the lack of knowledge users might have while working on a part of infrastructure, dumb it down for new comers and also help users to start any project as quickly as possible without going through too much of configuration to start working on something.

*At Burdenoff:* a new service starts from a template repository, and the shared backend SDK gives it logging, metrics, tracing, permissions and workspace-safe database access without configuration. Kyverno policies make the safe choice the only one: a workload without resource limits or health checks, with a floating image tag, a privileged container or a plaintext secret is refused. Storage buckets are private and encrypted, production databases have deletion protection and point-in-time recovery, and a rolling update starts the new copy before the old one stops.

**Discoverability**

As we discussed, there are various components to an infrastructure. Considering this, it is very important to have discoverability in mind when designing these systems since they might often need to work together to complete a specific task which can happen only if they are discoverable as and when needed.

While the mechanism of discoverability itself boils down to your use case, the one thing to keep in mind is that it is better to distribute discoverability since we don't want a single point of failure and also the fact that it should be easy to understand the various calls and the network traffic well without introducing too much complexity even as the number of components and services increase over time.

*At Burdenoff:* services find one another by name. Inside a cluster they use Kubernetes DNS, and between the two layers they use private DNS zones in Amazon Route 53. A service never calls another service directly; it calls its layer's internal gateway. The API is discovered the same way: each service publishes its part of the schema to GraphQL Hive, and the gateways load the combined graph from there, so there are no routing lists maintained by hand.

**Design so that you can move**

Every choice of provider, product or account will one day be revisited, for cost, for law, for a better offer, or because the provider changes its terms. Moving is never free, but its price is set early by how much of the system is described in code, how much rests on open standards, and how many provider-specific pieces sit behind a seam of your own.

Keep an inventory of what exists, because what is not known cannot be moved.

*At Burdenoff:* the platform has been moved from one cloud provider to another, from one cloud account to another and from one GitHub organisation to another, all in 2026. What made that possible is the rest of this page: the resources are written in OpenTofu, the workloads are containers on Kubernetes described in Git, and the data sits in open technologies such as PostgreSQL, Valkey and Parquet files. Provider-specific services such as the graph database, the search index and the code sandboxes sit behind a setting that selects the backend. Existing resources were brought under code by taking an inventory, importing them and reaching a plan with no changes before anything was managed through code.

##### Part 2: Change and delivery

**Declarative and Self-Documenting Infrastructure as Code**

As we discussed above infrastructure is made of a lot of components and one thing that is common over time is "**change**". We should try to architect for change and this is where Infrastructure as code really helps us to well document and orchestrate all the different states of the infrastructure over time declaratively, version control them and do it all in such a way that there is also a path to roll back to a previous state where needed.

This also paves way for collaboration, reviews, automation and testing where the changes between 2 different states can be well tested in different environments and then consistently rolled out to multiple environments as needed.

*At Burdenoff:* the AWS resources are written in OpenTofu, with the state kept in Amazon S3, encrypted, locked through DynamoDB and replicated to a second region. Everything inside the clusters is described in a GitOps repository that Flux applies and keeps in place, reverting manual changes to what it manages. Existing resources were brought under code by taking an inventory, importing them and reaching a plan with no changes before anything was managed through code. Two areas are not under infrastructure as code today: Cloudflare is changed through its API and GitHub settings through the command line.

**Automate Everything**

Infrastructure should act as an enabler and not a bottleneck with your valuable time better spent on working on the actual problem rather than the infrastructure itself. Keeping this in mind, every operation with the infrastructure should be automated to the best extent possible. 

And this can be anything which is part of the process including healing, recovery, failover, deployments, migrations, upgrades, log shipping and more. If you find yourself doing something repeatedly, then consider automating since it can save countless hours of time in the future and can also prevent possible human errors in doing things manually.

*At Burdenoff:* deployment is automatic. A merged change is built into a container image, and Flux CD commits the new version and rolls it out to the clusters, so nobody deploys a service by hand. Karpenter adds and removes servers as load changes. AWS Backup takes daily and monthly backups, and monthly restore tests currently verify the PostgreSQL and Neptune backups, with drills for the other stores still being rolled out. Secrets reach the workloads through the External Secrets Operator, Dependabot proposes updates to pinned versions, and a scheduled check that fails opens an issue and closes it again when the check passes.

**Environmental Consistency**

While infrastructure can typically vary between different environments be it development, staging or production, across multiple different deployments be it on-premise, private and public clouds or even different cloud or on-premise providers, the experience of the user should be consistent across all these different environments abstracting the various differences between them typically as adapters.

So, while users interact with the same APIs in the same way consistently across different environments, the way the APIs are handled across different environments should live as adapters or sandboxes thus acting as a compatibility layer on top of the possibly different Infrastructure APIs.

*At Burdenoff:* there are three environments. Development runs on a developer machine with Docker Compose, alpha is the internal test environment, and production is what customers use. Alpha and production are deployed from the same Git branch and the same generated manifests, with a small overlay for each, and they run the same container images. Each environment reads only its own secrets. The differences are deliberate and written down: alpha has no graph database instances, to save cost, and it serves static sites through a Cloudflare Worker where production uses Amazon CloudFront.

**Packaging and Release**

Environmental consistency also requires a consistent way in which you would typically package and release your application or the infrastructure itself. A consistent packaging and release mechanism would create no surprises when working across different environments and also help to reproduce any inconsistencies or failure events which may occur in a different environment without any issues. This also helps to properly version control various releases over time and allow users to gradually update or upgrade portions of the infrastructure as they see fit after appropriate review of the changes without forcing something onto them.

This mandates the need for all components in the infrastructure to maintain its own versioned packaging and release mechanism allowing a consistent and clear upgrade path for every component.

*At Burdenoff:* a service is packaged once as a container image, scanned with Trivy, given a software bill of materials in CycloneDX format, and pushed to Amazon ECR. Releases are versioned by date, so the age of a build is visible in its name. Shared libraries are released the same way as versioned npm packages, and the shared pipelines are called at a pinned commit. Rolling back means pinning the previous version in the GitOps repository.

**Faster Inner Dev Loop and Agility**

While you may maintain a complex infrastructure and a rollout process for your use case, the same complexity should not be exposed during the development phase. Rather the development experience should be such a way that the infrastructure completely fades behind the scenes, and the developers just focus on getting quick feedback for all the changes they make. 

This can involve a lot of techniques like using sync instead of rebuilds, allowing hybrid development allowing developers to just host a portion of the infrastructure they work on locally leaving the rest in the target environment, custom network proxying, better IDE integration and more all done to speed up the inner dev loop and agility of development.

*At Burdenoff:* one command brings up the full stack on a developer machine with Docker Compose, and another checks the environment before it starts. Any service can be switched between its released image and a build from local source with hot reload, so a developer runs from source only the part being worked on. Application shells run on Vite with hot module replacement and pick up changes to the shared libraries directly. Local configuration is fetched from AWS Secrets Manager and is not written by hand.

**Support for Seamless Collaboration**

Products are often built with the effort of multiple members of a team and the same goes for infrastructure and the applications running on it as well. 

Keeping this in mind, it is important to support seamless ways to collaborate while working on the infrastructure facilitating parallel changes from multiple people, allowing the ability to research and experiment with any part of the infrastructure in an isolated context or sandbox without affecting the others and also the ability to share or package portions of infrastructure as needed facilitating seamless collaboration between different members and this should be done so keeping security in mind allowing only authorized personnel to make changes as needed but do so in a way without creating friction amongst users.

*At Burdenoff:* every change to the infrastructure is a pull request, so several people and agents can work in parallel and each change is reviewed. A plan runs for every OpenTofu root on each push to the main branch and once a week to show drift, and applying a change is a separate, deliberate step with its own role. Alpha gives a place to try a change before production, and each task is done on its own branch, often in its own Git worktree.

**Testability**

Testability becomes a really important part especially when you want a high degree of stability and automation in place with the constant influx of change you might have in the future. Every part of the infrastructure should be testable in isolation and also as a group to bring about a greater degree of confidence the users would have on the underlying infrastructure.

This can be anything from testing the various integration points between the infrastructure to testing the logic within giving a complete picture of what went or can go wrong.

*At Burdenoff:* every pull request runs a required gate. For infrastructure, the pipeline fails if the rendered Kubernetes manifests differ from what is committed, Conftest checks the manifests against policy before they merge, and Kyverno refuses at admission any workload that breaks the cluster rules. Alpha receives every release, and most backend end-to-end suites run on a schedule against both alpha and production. Backups are tested too, with monthly automated restores of the PostgreSQL and Neptune backups.

**Policy as code**

A rule that lives in a document is followed by the people who have read it. A rule that lives in code is followed by everyone, including the person in a hurry and the agent that never saw the document. Write the rules of the infrastructure as policies that a machine checks, at the earliest point where the check is possible and again at the last point where it can still stop a mistake.

*At Burdenoff:* Conftest checks deployment manifests against written rules before they merge, and Kyverno checks again at admission, refusing privileged containers, floating image tags, plaintext secrets and application workloads without resource limits or health checks. The pipeline fails if the generated manifests differ from what is committed. Rulesets at the level of the GitHub organisation protect the main branches and restrict who may create a production release tag, and the backup vaults carry policies that deny destructive actions.

##### Part 3: Data and state

**Sensible Management of State**

The problem is not in the state, but in managing it properly. Avoiding state is often difficult especially given the dynamic nature of applications today.

Maintaining state improperly can cause a lot of issues in scaling your applications and the infrastructure that goes with it. So, rather than spreading the state everywhere, it is often sensible to manage the state properly and in isolation so that the rest of the application can work and scale independently of the stateful services while the stateful services can follow their own path to scalability decoupling both worlds from each other.

*At Burdenoff:* services are stateless. Anything that must survive a restart lives in PostgreSQL on Amazon RDS, in Valkey on Amazon ElastiCache or in Amazon S3, and never in the memory or on the disk of a pod, so any copy of a service can be replaced at any time. Each kind of data has one home: structured records in PostgreSQL, events and caches in Valkey, relationships in Amazon Neptune, files and analytics data in S3. A shared PgBouncer pool sits between the services and PostgreSQL, so running more copies of a service does not mean more connections to its database.

**Eventual consistency**

Distributed systems and infrastructure are always eventually consistent considering the various factors like network latencies, bandwidth, throughput, I/O speeds and so on. So, rather than avoiding this fact, designing a system to support eventual consistency is always better since it will help you to better handle failures or data lags whenever it occurs.

While there are mechanisms like distributed transactions in place to handle this problem, even such solutions are nothing but eventual consistencies with abstractions on top. Keeping this in mind, infrastructure and applications are better designed for such scenarios rather than expecting everything to be consistent every time.

*At Burdenoff:* when a change matters elsewhere, a service publishes a typed event to a stream on Valkey. Consumer groups hand each event to one worker, and events that fail go to a dead-letter stream and are not lost. Changes that cross from one layer to the other are written to an outbox and retried until they land. Long, multi-step jobs run on Temporal and continue after a crash or a deploy. The delivery system works the same way: Flux brings each cluster towards what Git describes, and a gateway waits for a burst of schema publishes to settle before it swaps to the new graph.

**Know where your data lives**

Data has a location, and the location has consequences: the law that applies, the delay the user feels, and the promises you can make to a customer. Decide where each kind of data is stored and processed, write it down, and be able to say truthfully which other parties and regions it passes through.

*At Burdenoff:* the core services and databases run on AWS in Mumbai, India, and the database backup copies stay in India, in Hyderabad. There is no second hosting region. Some workloads and suppliers process data elsewhere, such as Cloudflare sandboxes, AI model providers, email and payments, and the full list of suppliers is published with the region of each. An organisation that needs physical separation can ask for a dedicated workspace environment with its own cluster, database, cache and keys.

**A backup is real only when it has been restored**

Taking a backup proves nothing. What you need is the ability to restore, and the only way to know you have it is to do it, regularly, and to check what comes back. Protect backups from the same mistake or attacker that could destroy the original, keep a copy somewhere the original is not, and write down how long a restore takes, because that number is your real recovery time.

*At Burdenoff:* production databases keep point-in-time recovery for seven days and have deletion protection. AWS Backup takes encrypted daily and monthly backups, locks them against early deletion and copies them to a second region in India. Automated monthly restore tests currently verify the PostgreSQL and Neptune backups, and drills for the other kinds of store are still being rolled out. Velero backs up the Kubernetes objects every night, the OpenTofu state is replicated to the second region, and the restore commands and the order of a full rebuild are written down. There is no warm standby, so recovering from the loss of a region is a rebuild and not a switch.

##### Part 4: Reliability

**No single point of failure**

For an infrastructure to be reliable, there should typically be no single point of failure, otherwise called highly available systems. This calls for decentralization of responsibilities and also to have things like redundancies and failovers where needed. But it is also important to consider that a 99.99% uptime might not be the call for every use case and hence different use cases call for different levels of redundancies and failover mechanisms making this decision completely dependent on the use case. 

Having said that, it is always better to design simple systems at start and incrementally scalable systems over time as the need arises. So, building highly scalable systems are a journey and not the destination by itself since more decentralization creates more complexity.

*At Burdenoff:* application pods run across several availability zones in one region, and many production services run two or more copies, so another copy keeps answering while a replacement starts. Gateways and the sign-in path have the highest scheduling priority. The limits are stated plainly, in line with the principle that high availability is a journey: the standard production databases (PostgreSQL, Neptune and OpenSearch) currently run in a single zone and recover from automated backups and point-in-time recovery, with a multi-zone database available as an Enterprise option. Backups are copied to a second region in India. There is no warm standby region, so losing a region means rebuilding from code and restoring the copies.

**Seamless upgrades, updates, maintenance and failovers**

While cloud providers do offer an SLA for the deployments when paid, this should not be a feature but rather the default. Upgrades, updates, failovers and maintenance should happen seamlessly without affecting the workloads running on the infrastructure. And even in case of failures, there should be a way to still serve sensible traffic to customers as and when needed avoiding possible downtime. 

All this can happen only if a possible failure is detected as early as possible and effort is made to switch over to healthy traffic and deployment wherever available. To the same effect, proper health checks should be in place to identify and handle failures if any in any part of the infrastructure and even handle upgrades seamlessly as they occur.

*At Burdenoff:* a rolling update starts the new copy of a service and waits until it is ready before the old copy stops, and graceful shutdown is being rolled out across services so that a pod finishes the requests it is handling. When a new graph is published, gateways swap to it one at a time: each one drains its traffic, rebuilds and rejoins before the next starts. For websites and applications, the deploy keeps the previous build's files online and publishes the version signal last, so an open tab moves to the new build without failing. Some older static sites are still being moved to this pipeline.

**Fail Quickly and Respond Sensibly**

It is not practically possible to have a 100% uptime for every portion of your infrastructure. Rather, the components should fail quickly whenever there are issues and respond sensibly whenever possible. It is often better to let failures to happen rather than suppressing them which might create a catastrophe at a future point of time.

*At Burdenoff:* if the permission service cannot be reached, the request is refused and not let through. A database call with no workspace fails and does not guess. If one service is slow or missing, the gateway still returns the rest of the answer, with a clear error for the part it could not get. A serious vulnerability with a known fix stops a release before the image is published. When room in the cluster is short, background jobs are moved out first, so that the gateways and sign-in keep running.

**Know where the system stops scaling**

Autoscaling does not mean unlimited scale. Every system has parts that grow on their own and parts that do not, and the fixed parts decide the real limit. Find them before a busy day does: the database, the connection pool, the quota at the provider, the time a new server takes to start. Write the limits down, decide which are deliberate, and know what you would do when each is reached.

*At Burdenoff:* stateless services scale out in seconds once there is room, and new servers take a few minutes to arrive, so a sudden spike is felt before capacity catches up. The databases are a fixed size and are resized by a planned step, done ahead of a known peak. The connection pool is sized against what the database can accept, so it cannot simply grow with the services. The cache scales by itself up to a ceiling set in code, and the edge applies rate limits. All of these limits are recorded in one document, with the reason for each and what would have to change to lift it.

##### Part 5: Security

**Zero Trust Security**

As experts rightly say, security shouldn't be an afterthought but should start as the core principles when building or working with the infrastructure. It is often naïve to say that "**This cannot be compromised**" since we all know what happens. Rather the thinking should be along the lines of "**If this gets compromised, this is what will happen and this is how I will respond**" and this is where Zero Trust Security really plays a major role where you never trust anything or anyone at anytime (while in real life you should).

This gives a first look on all the ways your infrastructure can be compromised and helps you take preventative measures and be ready for anything before the bad stuff actually does happen. This can involve anything from reviewing the access policies, reviewing the network paths, encrypting data or other PII, separating data into multiple tenants, scanning the images, reviewing the underlying infrastructure for security concerns, separating the boundary of attacks or anything similar which can either prevent or reduce the impact of the attack.

*At Burdenoff:* every request passes Cloudflare first, and the load balancers behind it accept connections only from Cloudflare's network. The public gateways verify who is calling and check the permission that each operation declares, and the token is removed before the request goes further, so a service receives a verified identity and never the token. Calls between the two layers stay on private networking. Database connections are encrypted with full certificate verification, and Neptune accepts only requests signed with IAM. Pipelines sign in to AWS with short-lived OIDC credentials, and the build machines run on a separate cluster with no network path to production. People sign in through single sign-on, and the root access keys of the account have been deleted. Customer data is separated by workspace in the service and, in most workspace services, again inside the database with row-level security.

**Secrets are never in code**

A secret that has been committed, logged or copied into a ticket has to be treated as leaked. Keep every secret in one managed store, deliver it to the workload at run time, give each environment its own, and scan for the ones that escape. People and agents should rarely need to see a secret at all.

*At Burdenoff:* application secrets live in AWS Secrets Manager and reach the workloads at run time through the External Secrets Operator. They are kept out of source code, deployment manifests and infrastructure state, and each environment reads only its own. Gitleaks scans pull requests for leaked credentials. The most sensitive fields in the databases, such as connected-account tokens and multi-factor secrets, are encrypted a second time when they are written. Configuration on a developer machine is generated from the store, and AI agents are told never to open or search secret files.

**Secure the supply chain**

Most of what runs in production was written by someone else: base images, libraries, build tools, pipeline steps. Each of them is a way in. Know what is inside every artifact, pin what you depend on to an exact version, scan before you publish, and build on machines that cannot reach production.

*At Burdenoff:* every service image is scanned with Trivy before it is published, and a serious vulnerability that already has a fix stops the release. Each image gets a software bill of materials in CycloneDX format, and the registry scans again on push. Pipeline actions and the shared workflows are pinned to exact commits, floating image tags are refused by the cluster, and Dependabot proposes updates to the pinned versions. Builds run on single-use machines in a separate cluster with no network path to production, and sign in to AWS with short-lived OIDC credentials.

##### Part 6: Operating it

**Administration**

While Infrastructure works underneath as loosely coupled modules, they should be easy to administer for end users wherever needed. It is ideally visualized as a honeycomb with each cell working on fulfilling its own responsibility.

Users must be able to easily monitor and administer any of these components as needed optionally abstracting the complexity of what happens underneath offering a way to respond quickly in the advent of issues which can typically crop up in any part of the infrastructure and also allow for use cases like cost optimization where infrastructure can be effectively utilized where possible and security where the path of communication between all components is better visible for the administrator to enable them to secure it properly as needed.

*At Burdenoff:* metrics go to Amazon Managed Service for Prometheus and logs to Grafana Loki, and both are read on Grafana dashboards. One dashboard shows every service against its reliability objective. A public status page built on Gatus checks the products continuously. Data stores are reached only through a bastion host over AWS Systems Manager, read-only unless a person signs in with their own identity and gives a reason. Cost is administered as well: capacity limits are kept in Git, budgets and billing alarms are set on the account, and workloads that are not yet in use stay at zero replicas.

**Measure what users experience**

A dashboard full of server metrics can be green while users are failing. Start from what a user would notice, whether the request succeeded and how long it took, and set an objective for it. The objective gives you an error budget: an agreed amount of failure that tells you when to slow down and fix things and when you are free to move fast.

Define the objectives once for everything, so that every service is measured the same way.

*At Burdenoff:* every service has an availability objective and a speed objective measured over a rolling 28 days, defined in one place for all services. Shared platform services are held to a stricter target than individual products, because every product depends on them. Metrics go to Amazon Managed Service for Prometheus, logs to Grafana Loki through Grafana Alloy, and traces through OpenTelemetry to AWS X-Ray, where tracing is live on some services and still being rolled out to the rest. A public status page built on Gatus shows the result to everyone.

**Cost is a design constraint**

Every architectural decision is also a spending decision, and cost that is looked at only when the bill arrives has already been spent. Treat cost like latency or availability: give it a budget, measure it, and make it part of each design choice. The cheapest reliable answer is often the simple one, and what is not in use should cost close to nothing.

Buy reliability on purpose. Say which failures you are paying to avoid and which you have chosen to accept.

*At Burdenoff:* workloads that are not yet in use are kept at zero replicas, and the capacity that Karpenter may add is capped in Git. Budgets and billing alarms are set on the account. Running the standard production databases in a single zone is a stated cost decision, with a multi-zone database offered as an Enterprise option. Serverless databases were evaluated and deferred, because at low load they would have cost more than the provisioned ones. Spot servers are used only for stateless services that run two or more copies. A cost reduction programme measured each change against a baseline before and after.

**Write the runbook before the incident**

During an incident nobody thinks clearly, and the person who knows the system best may be asleep. Write down beforehand how to tell what is wrong, how to roll back, how to restore, and who decides. Keep the runbook next to the system it describes, test it, and update it after every incident, because that is when its gaps are visible.

*At Burdenoff:* an incident runbook starts with a sixty-second triage whose first question is whether one service or the whole platform is affected. A rollback guide and a recovery guide with the restore commands for each store sit beside it, and there is a version of the operations guide written for AI agents. Rolling back a service means pinning the previous version in the GitOps repository. A scheduled check that fails opens a tracking issue by itself, and failed backups raise an alert.

#### What these principles cost

No principle is free, and it is more useful to say what each one costs than to pretend otherwise.

- **Simple and inexpensive means accepting some failures.** The standard production databases run in a single zone and there is no warm standby region. If a zone or a region is lost, service returns after a restore or a rebuild, and not after an automatic switch.
- **Fixed-size databases do not follow a spike.** Resizing them is a planned step with a short interruption to writes, so it has to be done before a known peak.
- **Changing everything through Git is slower in an emergency.** There is no quick manual fix, because the system undoes it. The gain is that what is running always matches what is written down.
- **Many small services mean many things to run.** One database for each service and a pipeline for each repository are only manageable because they are generated from one specification.
- **Not everything is under code yet.** Cloudflare and GitHub settings are changed through their APIs and not through infrastructure as code.
- **One provider and one region.** The design can be moved, as it has been, but on any given day it depends on a single cloud provider in a single region.

#### In short

Describe the infrastructure in code and let machines keep it that way. Keep each part small and simple, with one job. Keep state in few, known places, and prove that you can restore it. Trust nothing by default, keep secrets out of code, and know what is inside what you run. Measure what users feel, treat cost as part of the design, know where the limits are, and write down what to do when something breaks.

#### What we have built with these first principles

These principles are behind the infrastructure that runs the [Burdenoff product portfolio](https://burdenoff.com/products), 37 products on one shared platform. As published on the architecture pages in December 2026, that is 73 backend services, each with its own PostgreSQL database, behind 4 gateways, on Kubernetes clusters in one region, with about a hundred production services that scale out on their own. These figures describe scale and not results. The [architecture pages](https://burdenoff.com/architecture) show that infrastructure layer by layer. To see how the software itself is built, read the [first principles of a software factory](software-factory).
