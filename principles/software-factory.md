---
description: First principles for building a software factory with people and AI agents, each with an example of how it is applied at Burdenoff.
---
### Software Factory - The first principles

#### Authors

- Vignesh T.V. [ [Github](https://github.com/tvvignesh) · [Twitter](https://twitter.com/techahoy) · [Medium](https://medium.com/@tvvignesh) · [LinkedIn](https://www.linkedin.com/in/tvvignesh) · [Website](https://tvvignesh.com/) ]

*Last updated: 26 December 2026*

#### Background

A software factory is an organization, a set of standards and a toolchain that together turn a clearly described piece of work into running, verified software, repeatedly and predictably, whoever picks the work up. The worker may be a person, an AI agent or many agents working in parallel. The factory is what stays the same between them.

The idea matters more now than it ever did. When AI agents can write code quickly, writing code stops being the bottleneck. What limits you instead is how clearly the work is described, how much context the worker has, how quickly a mistake is caught, and how confidently you can say that something is really done. A factory is the answer to those four questions.

These principles were derived from building such a factory at [Burdenoff](https://burdenoff.com), where a small team and a large number of AI agents build and run dozens of products on one shared platform. Every principle below is followed by a short note on how it is applied there, naming the tools used. The notes are examples and not prescriptions: the principle is what carries over, the tools will differ for you. The [Burdenoff architecture pages](https://burdenoff.com/architecture) show the same system in more detail.

#### Contents

- [Part 1: Foundations](#part-1-foundations)
- [Part 2: Describing the work](#part-2-describing-the-work)
- [Part 3: Building](#part-3-building)
- [Part 4: Checking and shipping](#part-4-checking-and-shipping)
- [Part 5: Proving and improving](#part-5-proving-and-improving)
- [What these principles cost](#what-these-principles-cost)
- [In short](#in-short)
- [What we have built with this software factory](#what-we-have-built-with-this-software-factory)

#### The Principles

##### Part 1: Foundations

**Standards in everything**

A factory runs on sameness. Every decision that is made once and written down is a decision that no worker has to make again, and that no reviewer has to argue about. Standards should cover naming, repository layout, versioning, branching, code style, API shape, error handling, pagination, logging and anything else that would otherwise be decided differently in every repository.

The test of a standard is whether a worker who has seen one repository can find their way around every other one without asking.

*At Burdenoff:* every repository is named by one pattern (boundary, name and type), every release carries a calendar version, every repository has a single long-lived branch, and one shared toolchain package supplies the same formatter, linter and type-check profiles to the TypeScript repositories (Bun for formatting, type checking and tests, ESLint for linting). There are written standards for things as small as the default and maximum page size of a list.

**A single source of truth for every fact**

If a fact lives in two places, one of them is wrong, and an agent will find the wrong one. Every kind of fact needs exactly one home: one index of repositories, one place for secrets, one description of what is deployed, one description of the current architecture. Everything else is generated from that home or links to it.

*At Burdenoff:* one file lists every repository and its type, and the tooling for cloning, building and resetting reads that file. Kubernetes manifests are generated from one specification file and are never edited by hand. Environment files on a developer machine are generated from AWS Secrets Manager and are never the original.

**Process over heroics**

A process is a standard for the order in which things happen. Without one, the quality of the output depends on who did the work and how careful they felt that day. With one, a task moves through the same stations every time: described, picked up, built, checked, reviewed, merged, deployed, verified, closed.

Keep the process short enough that nobody is tempted to skip it, and strict enough that skipping it is not possible by accident.

*At Burdenoff:* every task starts with a ticket in Linear. The work happens on a branch named after that ticket, reaches the main branch only through a pull request on GitHub, deploys automatically once merged, and is then verified in the running environment. The same ticket is updated at the end with what changed and how it was verified.

**Modular layers that evolve independently**

A factory that has to stop every line to change one machine is not a factory. Split the system into layers and modules with clear contracts, so that each one can be changed, released and scaled without waiting for the others. The contract between modules should be checked by a machine, so that a breaking change is caught when it is proposed and not when it is deployed.

*At Burdenoff:* every backend service owns its own GraphQL schema, and the schemas are composed with Apollo Federation into one graph behind GraphQL Yoga gateways. GraphQL Hive, the schema registry, checks proposed schema changes against the composed graph before they merge. The React frontend is built in layers (shared primitives, libraries, micro frontends, host applications) where each layer may depend only on the layers below it and micro frontends never import one another.

**Build shared capabilities once**

Anything that more than one product needs should be built once, as a platform capability, and consumed by all of them. Sign-in, access control, billing, files, search, notifications and audit logging are not features of a product. They are features of the factory. A product should consist almost entirely of what makes it different.

*At Burdenoff:* shared capabilities are platform modules that every product uses through the same APIs, with an integration guide for each one. Common user interface code is moved into the shared libraries first and rolled out to products second, never the other way round.

**Shared schemas and modules where products must work together**

Building a capability once is not enough if every product describes the same thing in its own way. Where products have to work together, they need a shared vocabulary: one definition of a person, a workspace, a file, a tag, a permission and an event, owned by one module and referred to by all the others. Two products can then exchange data without a translation layer between them, and a new product works with the existing ones from its first day.

Share deliberately. What must be understood by everyone belongs in a shared schema with a named owner. What only one product cares about stays inside that product. Sharing too little creates islands, and sharing too much ties everyone's releases together.

*At Burdenoff:* each backend module owns its part of the GraphQL schema, and other modules refer to its types through Apollo Federation instead of defining their own copy, so one request can combine a project, its tags, its files and the caller's permissions from several services. A service reads another service's data through its API and never through its tables. Where an immediate answer is not needed, services publish events with typed names on Redis Streams, and any other service can react. Inside a service, GraphQL Modules keeps each area of the schema separate.

##### Part 2: Describing the work

**Know where the work comes from**

A factory that builds quickly can build the wrong thing quickly. Before a ticket exists, something has to decide that the work is worth doing. Name the sources of work, such as customers, audits, competitors, incidents and the team itself, and send them all into the same backlog with the same fields, so that they can be weighed against each other.

*At Burdenoff:* work reaches the backlog from a few named sources: the specification of each product, periodic audits of each product, written comparisons with competing products, failed scheduled checks, and feedback from the team. Each source produces ordinary tickets under the product's project, with a priority and an estimate, so an audit finding and a feature request stand in the same queue.

**Specifications live in repositories and evolve**

A specification is the factory's blueprint. It should live in version control next to the thing it describes, be reviewed like code, and change in the same pull request as the behavior it describes. A specification in a slide deck or a chat thread is invisible to an agent and out of date within a week.

Specifications should exist for everything that is built: the product, its architecture, its data model, its roles and permissions, its events, its user journeys.

*At Burdenoff:* every product has its own specification repository of Markdown files on GitHub covering architecture, permissions, the event catalogue, user stories and journeys, testing and deployment. Infrastructure has one too, with a single overview document that is declared authoritative and that every infrastructure task starts from.

**AI-generated mockups as part of the specification**

Words leave room for interpretation, and a picture removes most of it. AI has made mockups cheap enough to produce for every important screen before any code is written, so generate them from the specification, review them with the people who will own the product, correct them, and only then let them become the reference for the build. Changing a picture takes minutes. Changing a finished screen takes days.

The review is what gives a mockup its authority. An image model will happily draw a button for something the system cannot do, so an unreviewed mockup is only a suggestion. Once it is approved, keep it in version control beside the specification, record which screen and which use case it belongs to, and compare the finished product with it.

*At Burdenoff:* product specification repositories hold AI-generated mockups next to the written specification, more than a thousand images in all. A manifest links each image to its screen, its route and its use cases, and a script reports when the images and the manifest no longer agree. The finished screens are compared with the mockups in a coverage report. One rule is applied strictly: a mockup is a reference and never a permission to show a control that has no working backend behind it.

**A named owner for everything**

Every repository, service, module and product needs one named owner who decides and who is asked. Shared things with no owner decay first, because everyone assumes that someone else is looking after them. Keep ownership in one place where both people and agents can look it up.

*At Burdenoff:* each product has a lead, recorded as the lead of its project in the tracker, and each shared platform module has a named owner in an ownership document. A ticket may never be left without an assignee. This is not finished: in a small team many products still name the same person, and a separate engineering owner for each product has not been assigned yet.

**A project management system that work can be picked up from**

The ticket is the unit of work in a factory, and a worker should be able to pick one up cold. That means every ticket says what the problem is, what the goal is, how to tell that it is done, who owns it, how large it is, and when it is due. A ticket with only a title is not a ticket. It is a reminder that somebody once had a thought.

Treat the required fields as a contract and check the contract after writing, because the system will happily accept a ticket that nobody can act on.

*At Burdenoff:* a Linear ticket is not considered filed until it has a project, an owner, a priority, labels, an estimate, a cycle, a due date and a description with acceptance criteria and a checklist. Agents, which reach Linear through its MCP server, read every ticket back after saving it to confirm that none of those is empty. The rule exists because agents filing tickets in bulk will otherwise leave the fields nobody insisted on empty.

**A definition of done that a machine can check**

"Done" has to mean the same thing to the worker, the reviewer and the person who asked. Write the acceptance criteria before the work starts, phrase them so that each one can be checked, and prefer criteria that a script can check over criteria that need a judgment.

*At Burdenoff:* every ticket carries acceptance criteria and a checklist, and the standing definition of done for any change is the same: checks pass, the change is merged and deployed, and it has been verified working in the running product.

**Use cases as executable user stories**

A product exists to let someone get something done. Write those things down as use cases, and then turn each use case into a script that walks through it against the real system from start to finish. The use case is now three things at once: a requirement, a regression test, and a demonstration.

Coverage measured in use cases tells you something that coverage measured in lines never will, which is whether a real user can finish what they came to do.

*At Burdenoff:* every product has a companion end-to-end repository whose scripts run the product's user stories against its real GraphQL API, built on a core shared by all products. A change to a backend is expected to update the matching story.

**Context for agents is a product in its own right**

An agent knows only what it is given. The instructions, guardrails and reference documents that an agent reads at the start of a task decide the quality of its work more than the model does. Write them deliberately, keep them short at the core with links to detail, version them, and review changes to them as carefully as you would review code.

Record the reason next to every rule. A rule without a reason gets worked around; a rule with one gets applied correctly to cases its author never thought of.

*At Burdenoff:* a short guardrail file sits at the root of the workspace, kept identical as `AGENTS.md` and `CLAUDE.md` so that different coding agents read the same rules on every task. It links to reference documents for environments, data access and repository layout, and to a library of integration guides that must be read before integration code is written. Repeatable procedures are packaged as skills that an agent loads when the task matches.

##### Part 3: Building

**One product, many surfaces**

A modern product is more than an application. It has a website, documentation, an API, SDKs, a command line tool, extensions and, increasingly, a server that lets AI agents use it. Treat this set as the standard shape of a product, give each surface its own repository type with its own template and pipeline, and a new product gets them all without new invention.

*At Burdenoff:* a product is a family of repositories with the same names in every product: the application, the website, the documentation, the specifications and the end-to-end checks, and where they apply SDKs for Node.js and Python, a command line tool, an MCP server, a browser extension and an editor extension. Each type has its template and its shared pipeline.

**Structured boilerplates for every type of software**

Starting from an empty folder is how two services end up with two different structures. For every type of thing the factory builds, keep a boilerplate that already has the right layout, the right dependencies, the right pipeline and the right checks, so that a new unit is correct on its first commit.

*At Burdenoff:* there is a boilerplate repository for each type: backend service (Bun, Elysia, GraphQL Yoga and Prisma on PostgreSQL), micro frontend and application shell (React, Vite and Tailwind CSS), command line tool, MCP server, browser extension, SDKs in Node.js and Python, and documentation site. Each has a matching prompt that tells an agent how to instantiate it, and a written playbook takes a new product from the catalogue entry to launch in ten steps, in a fixed order, because each part depends on the one before it.

**Reusable libraries for every layer**

A boilerplate gives a good start; a library keeps it good. Code that is copied into every repository drifts apart from the day it is copied. Code that is imported from a shared, versioned library can be fixed once for everyone. Every layer deserves its own: backend, frontend, user interface primitives, client SDKs, test harness, build tooling.

*At Burdenoff:* a backend SDK, published as an npm package, provides authentication context, caching on Valkey, logging, database helpers, event publishing on Redis Streams and usage tracking to every service. Frontend libraries provide the design tokens, components and shell behavior to every application. The end-to-end repositories share one core, and the build tooling is a package too.

**A standard design system**

Without a design system, every team and every agent invents its own buttons, spacing, colors and wording, and the products stop looking like they come from the same place. A design system turns those choices into parts: tokens for color, type and spacing, components built from the tokens, and patterns for how the components are combined into pages. An agent that has the parts assembles a screen. An agent that does not has to imagine one.

Separate the meaning of a value from the value itself. A component should ask for "the color of a primary action" and never for a particular shade of purple. One component can then serve every brand and every theme.

*At Burdenoff:* semantic design tokens are defined once in a shared library, and each product supplies a small brand file that fills in the values, so the same React components carry every brand in light and dark. The components are built on Radix UI and styled with Tailwind CSS, and many are documented in Storybook. Raw color values are not allowed in interface code, and automated tests check the contrast of every brand against the WCAG AA levels.

**Accessibility, speed and language built into the shared parts**

Qualities that every product needs, but that no single task asks for, are the first to be forgotten. Put them into the shared parts, give each of them a target that can be measured, and let the pipeline check the target. Each product then inherits them and does not have to earn them again.

*At Burdenoff:* keyboard support and screen reader roles come with the shared components, and some products are also checked with axe-core in Playwright. Bundle size has a budget that is enforced at build time, and websites are measured with Lighthouse CI. Layouts are written in terms of start and end instead of left and right, so that languages such as Arabic work without a separate design.

**Production-ready references**

A worker, and an agent above all, copies what it sees. So make sure that what it sees is right. For each type of software and each common pattern, name one implementation as the reference, keep it at production quality, and point to it from the documentation. A good example teaches more than a long explanation.

*At Burdenoff:* one micro frontend is the named reference for all others, the access control modules are the reference for authorization, and each integration guide points to working code that already uses the pattern in production.

**Comprehensive developer tooling**

Everything a worker does more than twice should be a command. Setting up a machine, starting the whole stack, resetting it, diagnosing why it is broken, switching a service between a released build and local source, fetching configuration: none of these should need knowledge that lives only in someone's head.

Tooling built for people is tooling built for agents. A command with clear output and a clear exit code can be used by both.

*At Burdenoff:* one `make` command brings up the full local stack in Docker Compose and another diagnoses the environment before it runs. A failed reset can be resumed from the stage that failed. Any service can be switched between its released image and a hot-reloading build from source, and local environment files are fetched rather than written.

**Test accounts, test data and environments as shared tools**

A check is only as good as the account and the data it runs with. If every person and every agent invents their own test user, checks collide, leak into real data and cannot be repeated. Provide named test accounts, seeded data and a clear rule about which environment may be used for what.

*At Burdenoff:* there are separate named accounts for browser checks and for the backend end-to-end suites, because signing out in a browser would end the sessions the suites depend on. Their credentials come from the secret store and are never written into a document or a ticket. In production, checks run only in throwaway workspaces and remove what they create, and no new accounts are made there. Demo videos use believable seeded data and never test names.

**One sanity check, the same everywhere**

There should be a single command that answers the question "is this repository in a good state?", and it should have the same name in every repository. It runs formatting, code generation, linting, type checking, the build, the tests and the coverage gate. Because it is the same everywhere, a worker never has to find out how a particular repository is checked.

Make it fast enough that it is actually run. A check that takes twenty minutes is a check that gets skipped.

*At Burdenoff:* every repository on the shared toolchain has the same sanity command, `bun run sanity`. It records a hash of each step's inputs and re-runs only the steps whose inputs changed. A fast subset runs in a Git pre-push hook and the full set is required on the pull request. A written checklist for each repository type says what else to look at before committing.

**Isolation, so that many workers can work at once**

A factory's output grows with the number of workers only if they do not get in each other's way. Give each task its own branch and its own working copy, keep shared machines and shared accounts safe from one worker's cleanup, and limit how much heavy work runs at the same time.

Run work in parallel only when it is independent. When one agent needs what another one produces, such as an API contract, run them one after the other, because agents working side by side on a shared contract drift apart.

*At Burdenoff:* each task has its own branch and Git worktree. Agents sharing a machine stop only processes they started themselves, heavy commands go through a machine-wide gate that limits how many run together, and Playwright browser checks use dedicated test accounts so that one check cannot sign another one out.

##### Part 4: Checking and shipping

**CI/CD checks as the gate that cannot be argued with**

A local check is a courtesy; a pipeline check is a rule. Everything that must be true before code merges should be checked by the pipeline, and merging should be impossible while a required check is failing. That includes the build, tests, coverage, contract compatibility, database migration safety and security scanning.

Put the gate before the point of no return. If publishing an artifact triggers a deployment, the scan has to run before the artifact is published.

*At Burdenoff:* a pull request to a backend service must pass a gate in GitHub Actions that covers build, tests and coverage, along with a GraphQL Hive check for schema compatibility and a check that Prisma migrations are safe. Other types of repository have a gate suited to what they contain. Container images are scanned with Trivy for known vulnerabilities before they are pushed to Amazon ECR, because a pushed image deploys by itself. Every build also produces a software bill of materials in CycloneDX format.

**Every check must be able to fail**

A check that cannot fail proves nothing, and it does harm because people trust it. For every test, scan and gate, ask which input would turn it red, and try that input at least once. Treat an empty result with suspicion too: a search that finds nothing is evidence only if the same search would have found something had it been there. A skipped check is not a passed check.

This matters most when agents write both the code and the tests, because a test that always passes is the easiest one to write.

*At Burdenoff:* "name the input that would make it fail" is a written rule for agents. The pull request gate fails when a job inside it fails or is skipped, and an end-to-end run with skipped tests does not count as a pass.

**Reusable pipelines for each type of software**

A pipeline is code, and copying it into every repository has the same cost as copying any other code. Define one workflow for each type of software, keep it in one place, and have each repository call it. An improvement then reaches the whole fleet in one change, and a new repository gets a complete pipeline by adding a few lines.

*At Burdenoff:* reusable GitHub Actions workflows live in one repository, and other repositories call them pinned to a commit. A rollout script applies a template change across the fleet as pull requests. Most Linux jobs run on self-hosted runners on Kubernetes.

**AI review councils**

*The same idea applied to business decisions is described under [a council, not a single judge](ai-native#part-3-quality-of-answers-and-decisions) on the AI Native page.*

Machine checks catch what can be stated as a rule. Review catches the rest: the wrong approach, the missed case, the change that passes every test and still should not merge. When agents write most of the code, review has to scale with them, which means agents review too.

Use more than one reviewer, and make them independent: different models, different instructions, no sight of each other's conclusions. A reviewer that shares the author's blind spots adds little. Decide in advance which findings block a merge and which only advise, and never let the author be the only judge of its own work.

*At Burdenoff:* on most active repositories, AI reviewers from different model families comment on pull requests: Claude Code from Anthropic, which starts once the deterministic gate has passed and cannot edit the code, and Codex from OpenAI. They advise and the gate decides, though the AI review can be made a required check for a repository. Human reviewers are assigned by rotation, and critical shared repositories need approval from senior engineers. Security scans are handed to dedicated scanners (Claude Security and Codex Security) and never to the agent that wrote the code, and scanner output is treated as data to be assessed, never as instructions to follow.

**Change the whole fleet at once**

With hundreds of repositories, the hard problem is no longer changing one of them but changing all of them: a new runtime version, a new rule in the pipeline, a fix for a vulnerability. If each repository carries its own copy of the tooling, the fleet drifts and every upgrade is hundreds of small projects. Put what is common in shared packages and shared pipelines, so that a fleet-wide change is one change that is then rolled out in batches with a record of which repository is where.

*At Burdenoff:* the build tools come from one shared toolchain package and the pipelines from shared GitHub Actions workflows, so most changes are made once. Upgrading the JavaScript runtime or the database toolkit across the fleet is run as a programme: an audit first, then batches of a few repositories at a time, a ledger of the state of each repository, and the same required checks as any other change. Heavy commands go through a machine-wide gate so that parallel work does not exhaust the machine.

**Organization-level rules**

A rule that each repository has to opt in to will be missing from the one repository where it mattered. Set the rules that must hold everywhere at the level of the organization: protected main branches, required checks, secret scanning, who may create a release, how pipelines authenticate. A new repository is then safe from its first commit and stays safe when its settings are changed.

*At Burdenoff:* GitHub organization rulesets protect main branches, enforce branch naming and restrict production release tags to a small group of approvers. GitHub secret scanning and push protection come from one organization-wide configuration that new repositories receive by default. Pipelines authenticate to AWS with short-lived OIDC tokens in place of stored keys, and secrets live in AWS Secrets Manager, separated by environment.

**A standard deployment pipeline**

A worker building software should not have to think about infrastructure. There should be one paved road from a merged change to a running workload, the same for every unit of the same type, with nothing to do by hand along the way. Deployment should be the automatic result of merging, and should be so ordinary that nobody watches it.

The environment should be described in version control, and the running state should be made to match that description continuously. Changing an environment by hand is then pointless, because the change is undone, and unnecessary, because there is a proper way.

*At Burdenoff:* a merge builds a versioned container image, Flux CD picks up the new version and rolls it out to Kubernetes (Amazon EKS, with Karpenter supplying the nodes) in each environment, and Flux reverts any drift from what the Git repository says. The cloud resources underneath are described in OpenTofu. Admission policies in Kyverno refuse workloads that break the cluster rules, such as privileged containers or missing health checks. Websites and applications take the same road with one extra stop: production accepts only a release tag created by an approver. Nobody deploys a service by hand, and a new service joins the road through an entry in a specification file.

**Infrastructure and architecture documented for agents**

An agent can only respect an architecture that it can read. Keep an accurate, current description of the infrastructure, the environments, the network paths, the data stores and the operating procedures where every agent can reach it. Mark clearly what is current and what is history, because an agent cannot tell an old document from a true one.

*At Burdenoff:* one overview document is the authoritative entry point for the architecture. Reference documents describe each environment and how to reach its data safely, runbooks cover operations, and retired systems are listed by name as things that must never be described as live.

**Deploying is not releasing**

Putting code into production and letting customers use it are two decisions. Keep them apart, and each becomes smaller and safer: code can ship continuously while a feature stays switched off, is opened to a few workspaces first, or is offered as a preview that people choose to try.

*At Burdenoff:* feature flags are a platform module. A flag is created once and can gate a page, a single part of a screen or a field in the API. A workspace can be given its own setting, and a flag can be offered on a Feature Previews page where users opt in. Products that have not launched are deployed but kept at zero copies, and websites and applications reach production only from an approved release tag.

**A readiness bar before launch**

Being deployed is not the same as being ready. Decide in advance what a product must have before real users see it, and again before they pay for it: engineering quality, security, reliability, accessibility, operations and cost, support and documentation. Score every product against the same list, so that the decision to launch rests on evidence and not on enthusiasm.

*At Burdenoff:* a readiness scorecard weighs six areas, with a higher bar for moving from the internal test environment to production and a higher one again before paid traffic. Launch is described as a series of stages that ends with a review after the launch.

**Compliance as a gate**

Legal and contractual duties are requirements like any other, and they are cheapest when they are checked as the work is done: which licences may enter the code, how each kind of data may be handled, what has to be published about suppliers. Write them as rules, and automate the ones that can be automated.

*At Burdenoff:* there is a written licence policy listing the licences that are allowed and those that are prohibited, and a data classification with four levels and handling rules for each. The list of suppliers that process personal data is published and kept current. Two limits are worth stating: the licence check is a documented step and not yet an automatic gate in every pipeline, and no independent security certification has been completed yet.

**Reversibility**

A factory that ships often will sometimes ship something wrong. What matters is how quickly and how safely it can go back. Every release should be versioned and kept, every schema change should be a migration that can run again safely, and rolling back should be a documented, practiced, one-step action.

*At Burdenoff:* rolling back is pinning the previous version in the GitOps repository. Database schema changes ship as Prisma migrations and not as statements run by hand, so that every environment reaches the same state the same way.

##### Part 5: Proving and improving

**Proof of completion**

"It should work" is not a result. A task is complete when there is evidence that it works, and the evidence should be of a kind that someone else can look at: passing unit tests with a coverage figure, an end-to-end script run, a browser session against the deployed product, a screenshot, a short demo video. Decide for each kind of work what proof it needs, and do not accept the work without it.

Verify at the level the user experiences. A unit test proves that a function works. Only using the deployed product proves that the feature does.

*At Burdenoff:* backend changes ship with unit tests (Bun's test runner) and a coverage floor of 80%, and with an updated end-to-end story. User interface work is not complete until a Playwright run has passed against the deployed product. Demo videos show a real flow with a visible result, and the evidence is linked from the ticket and kept in a separate audit repository.

**Honest reporting**

A factory steers by its reports. If a worker reports success when a check failed, or leaves out the step it skipped, every decision made afterwards is made on false information. Require reports to state what was done, what was verified and how, what was not done, and what is still uncertain. Reward the report that says "this failed" as much as the one that says "this passed".

*At Burdenoff:* agents are instructed to report failures with their output, to say plainly when a step was skipped, and never to present a read-through of code as a scan or a green pipeline as a verified feature.

**Guardrails and least privilege**

Speed is safe only inside limits. Give every worker the least access that the task needs, make reading the default and writing the exception, and require a named identity and a stated reason for any change to a shared environment. Irreversible actions should need a person's approval. The limits should be enforced by the system and not left to the worker's judgment.

*At Burdenoff:* services and infrastructure are changed through repositories and not directly in the environment. The default access on a shared machine is read-only, writes to a data store need the worker's own identity and a recorded reason, each environment can read only its own secrets, and production releases of websites and applications need an approver.

**Security by default**

Security that is added at the end is security that is skipped under pressure. Build it into the stations every change already passes through: dependency and image scanning in the pipeline, secret scanning on every push, a security read-through before every commit, and authorization declared in the API contract and enforced in one place.

*At Burdenoff:* every API operation must declare its access rule, which is enforced at the gateway, so that no service implements authorization its own way. The shared backend SDK limits every query to the caller's workspace, and most services add row-level security in PostgreSQL as a second, independent check. Gitleaks looks for leaked credentials in pull requests. Trivy scanning gates service images, and findings are kept in a private repository and never posted in a public place.

**Observability and feedback**

A factory has to see its own output. Collect metrics, logs and health checks for everything that runs, set an objective for how reliable each service should be, publish the status, and send failures to where the work is planned so that they become tickets. The same holds for the factory itself: measure how long checks take, how often they fail for reasons unrelated to the change, and what the pipeline costs.

*At Burdenoff:* metrics go to Prometheus, logs go to Loki, and both are read in Grafana. Reliability objectives with an error budget are defined once for all services. Gatus probes the services and serves the public status page. The pipeline's own speed and cost are audited and tuned like any other system.

**Proactive agents that watch the whole system**

Dashboards wait to be looked at, and alerts fire only on what somebody thought to measure. A proactive agent fills the gap between them. It wakes up on a schedule or on an event, looks across the system according to written instructions, and tells the right person or team what it found: something that is broken, something that is drifting, work that has stalled, a chance to improve. When nothing is urgent, it can send a short digest of what has progressed and what has not, so that nobody has to assemble one.

Keep three things in place. Run cheap, deterministic checks first and call a model only when they find something, so that watching costs very little. Give the agent read-only access and let it propose an action for a person to approve. Limit how much it says, because an agent that reports everything is soon ignored.

*At Burdenoff:* a shared proactive agent runs read-only checks when something happens and on a daily sweep, collects the findings, has a model review only what the checks flagged, and shows the person concerned a suggestion with an action to approve. It is switched on workspace by workspace and is being extended product by product. Digests delivered outside the application are planned and not built yet. Longer-running agents work on schedules and events inside a written charter that sets their tools, their budget and what needs approval. The factory watches itself in the same way: scheduled sweeps report repositories that have drifted from the standard, and a failed scheduled check opens an issue that closes itself when the check passes again.

**Respond to incidents the same way every time**

When production breaks, the response should not depend on who happens to be awake. Decide beforehand how an incident is detected, how it is triaged, how to roll back, and how what was learned returns to the factory. The response restores the service; the lesson changes the factory so that the same failure cannot recur.

*At Burdenoff:* a failed scheduled check opens a tracking issue by itself and closes it when the check passes again. An incident runbook begins with a sixty-second triage, and rolling back is a documented step: pin the previous version in the GitOps repository. The cause then becomes a ticket, and where it is general, a new rule or a new check.

**Every failure becomes a rule**

When something goes wrong, fixing it is half the job. The other half is making sure that it cannot go wrong the same way again: a new check, a new guardrail, a line in the agent instructions with the reason attached. A factory improves by turning each incident into a permanent part of the system, so that the lesson does not depend on anyone remembering it.

*At Burdenoff:* many guardrails in the agent instructions carry the incident that caused them. A command that reported success while leaving old configuration running became a written rule with the correct procedure next to it, and the coding agents keep a file-based memory of corrections that is loaded in later sessions.

**Measure the factory itself**

A factory is a system with its own performance: how long a change takes from ticket to production, how often a release has to be rolled back, how long the checks take, what a change costs. Without these numbers, improvement is guesswork. Measure a few of them all the time, and look at them before changing the process.

*At Burdenoff:* the time and cost of the pipelines are measured and have been the subject of dedicated audits, which is how the fast local checks came to be separated from the full gate. Each product is scored against a written readiness scorecard with weighted categories. What is not yet in place is a standing measure of lead time and of how often a release fails, so those are still judged case by case.

**Periodic cleanup**

A factory that only adds will bury itself. Dead code, stale documents, abandoned branches, unused resources and outdated instructions all cost something, and they cost agents the most, because an agent reads everything and believes what it reads. Schedule cleanup as regular work with its own checklist. Delete what is retired rather than leaving it next to what is current.

*At Burdenoff:* a cleanup and hardening checklist is the working list for regular passes over every repository. Drift sweeps find repositories that have fallen behind the standard, retired systems are removed and named as retired, and the agent instructions themselves are trimmed when they grow.

**Independence from any one tool or model**

Models and coding tools change every few months, and the best one today may not be the best one next quarter. Put the knowledge of the factory into standards, documents, scripts and checks that belong to you, and keep the tool on top replaceable. If changing the agent means rebuilding the factory, the factory was really the agent.

*At Burdenoff:* the same rules are given to Claude Code, OpenAI Codex, Cursor, Gemini CLI, Google Antigravity, Kimi Code and OpenCode, and the same gates judge the result whichever of them wrote the code.

**Awareness of cost and capacity**

Agents make work cheap to start, which makes it easy to start too much of it. Compute, pipeline minutes, model usage and review attention are all limited. Measure them, set budgets, and build the limits into the tooling so that the factory slows down gracefully and does not fall over.

*At Burdenoff:* Kubernetes workloads that are not yet in use are kept at zero replicas, Karpenter node pools are capped, GitHub Actions spend is tracked against a budget, and parallel runs are batched a few at a time.

**People decide, the factory executes**

A factory does not remove people; it moves them. People decide what is worth building, set the standards, approve what cannot be undone, and judge whether the result is good. The factory carries out everything in between. Be explicit about which decisions belong to people, and build the factory so that it stops and asks at exactly those points and nowhere else.

*At Burdenoff:* agents work through whole programmes of tickets without supervision, and stop for product decisions, for production releases of websites and applications, and for anything destructive. Backend services are released automatically once every gate has passed.

#### What these principles cost

A factory has a price, and it is better to state it.

- **Standards slow down the first product.** Templates, shared libraries and pipelines are an investment that pays back only from the second or third product onwards.
- **Shared parts concentrate risk.** A mistake in a shared library or a shared pipeline reaches every product at once, which is why changes to them are rolled out in batches.
- **Gates cost time on every change.** A full check on every pull request is slower than trusting the author. Splitting fast local checks from the full gate reduces the wait but does not remove it.
- **Advice is not enforcement.** The AI reviews run on the most active repositories and are advisory. Only the machine checks block a merge.
- **Automatic release needs trust in the checks.** Backend services reach production without a manual approval, so a gap in the checks is a gap in production.
- **Some things are still planned.** The proactive digest, an automatic licence gate and standing delivery metrics are described on this page as not finished.

#### In short

Describe the work clearly and decide where it comes from. Standardise everything that repeats, and build shared parts once. Let machines check every change, and make sure each check can fail. Prove that work is done, report honestly, and turn every failure into a rule. Give everything an owner, change the fleet as one, keep deploying apart from releasing, measure the factory, and leave the decisions that matter to people.

#### What we have built with this software factory

The factory described above is what builds and runs the Burdenoff product portfolio: 37 products on one shared platform. A few are live, most are in beta and some are still in development. The [products page](https://burdenoff.com/products) has the details and the current status of each one.

**Infrastructure and automation**

- [VibeControls](https://vibecontrols.com) - running AI coding agents, tunnels and terminal sessions from one place
- [AdapterCloud](https://adaptercloud.com) - one control plane for multi-cloud, on-premise, edge and SaaS
- [FluidGrids](https://www.fluidgrids.ai) - workflow automation, from no-code to code-first

**AI, data and learning**

- [BotManor](https://www.botmanor.com) - building and governing AI agents on your own models and knowledge
- [BigConsole](https://bigconsole.com) - dashboards and data visualization
- [SemanticFed](https://semanticfed.com) - one governed semantic layer over databases, warehouses, lakes and APIs
- [IntelWatchtower](https://intelwatchtower.com) - intelligence, security and protection
- [BuildMyIQ](https://buildmyiq.com) - course delivery, AI tutoring and assessment
- [TechnoSpam](https://technospam.com) - learning technology and choosing the right stack

**Running a business**

- [AssetHandler](https://assethandler.com) - asset and work order management
- [CrewFoundry](https://crewfoundry.com) - hiring, onboarding, learning and payroll
- [PlanMagnet](https://planmagnet.com) - product and project management
- [TimeCampus](https://timecampus.com) - automatic, private time tracking
- [EventfullyManaged](https://eventfullymanaged.com) - event management
- [HeadshotMarketing](https://headshotmarketing.com) - marketing and sales
- [ProServiceWorld](https://proserviceworld.com) - gig work and professional services
- [SubscriberBot](https://subscriberbot.com) - tracking subscriptions, memberships and renewals

**Industry and public services**

- [Kadaikodi](https://kadaikodi.com) - commerce for every kind of shop
- [MoveTheWheels](https://movethewheels.com) - logistics and supply chain
- [HealthyBowl](https://gethealthybowl.com) - organic and natural farming
- [ManufacturedOps](https://manufacturedops.com) - manufacturing operations
- [TheGlobalFuel](https://theglobalfuel.com) - energy lifecycle management
- [HousingVista](https://housingvista.com) - housing and real estate
- [GovCitizenHub](https://govcitizenhub.com) - public services and civic engagement
- [EcoImpactHub](https://ecoimpacthub.com) - carbon, biodiversity and ESG reporting
- [LabsOfScience](https://labsofscience.com) - experiments, datasets and reproducible research
- [CosmicIntersection](https://cosmicintersection.com) - space and science missions, observation and research

**Life, culture and community**

- [MyBodyShield](https://mybodyshield.com) - lifelong health records and everyday fitness
- [BrainyRich](https://brainyrich.com) - wealth management and financial planning
- [GGNomad](https://ggnomad.com) - planning, booking and managing travel
- [ArtistryBase](https://artistrybase.com) - creating and publishing audio, video, stories and art
- [TheCulturePost](https://theculturepost.com) - recording and preserving culture and heritage
- [HookMovies](https://hookmovies.com) - multilingual streaming and film making
- [CoolAndLovely](https://coolandlovely.com) - fashion and lifestyle
- [AthleteBridge](https://atheletebridge.com) - sports, training and gaming
- [CollabKin](https://collabkin.com) - family trees, photos and stories
- [ComradeCircle](https://comradecircle.com) - social networking, circles and communities
