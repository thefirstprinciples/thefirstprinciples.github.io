---
description: First principles for building an AI native business, in software and in culture, each with an example of how it is applied at Burdenoff.
---
### AI Native - The first principles

#### Authors

- Vignesh T.V. [ [Github](https://github.com/tvvignesh) · [Twitter](https://twitter.com/techahoy) · [Medium](https://medium.com/@tvvignesh) · [LinkedIn](https://www.linkedin.com/in/tvvignesh) · [Website](https://tvvignesh.com/) ]

*Last updated: 26 December 2026*

#### Background

A business is AI native when AI is part of how the work gets done, and not a feature added on top of work that is done the old way. In such a business, AI takes part in the processes, acts on what it learns, serves the people inside the company as well as its customers, and does all of this inside limits that people have set.

Being AI native is not only about software. It is just as much about the culture of the organisation: how people work, what they write down, how they decide, and how openly they talk about what the AI got right and wrong. The best tools change little in a company whose habits stay the same.

Adding a chat box to a product does not make a business AI native, and neither does giving every employee an assistant. The test is simpler and harder: if the AI were switched off tomorrow, would the business have to change how it works? If the answer is no, AI is still an add-on.

These principles were derived from building and running [Burdenoff](https://burdenoff.com), where AI agents write much of the software, help run the company, and are built into the products that customers use. Every principle below is followed by a short note on how it is applied there, naming the tools and products involved. The notes are examples and not prescriptions. The principle is what carries over, and the tools will differ for you. For the engineering side of the same story, read the [first principles of a software factory](software-factory).

#### Contents

- [Part 1: Foundations](#part-1-foundations)
- [Part 2: Trust and control](#part-2-trust-and-control)
- [Part 3: Quality of answers and decisions](#part-3-quality-of-answers-and-decisions)
- [Part 4: Running it day to day](#part-4-running-it-day-to-day)
- [Part 5: Growing over time](#part-5-growing-over-time)
- [What these principles cost](#what-these-principles-cost)
- [In short](#in-short)
- [Go further](#go-further)

#### The Principles

##### Part 1: Foundations

**AI is part of the system, not an add-on**

Design each process with AI as one of its participants from the start. Decide which steps a person does, which steps an agent does, and which check decides whether the step was done well. A process designed this way looks different from the old one with an assistant placed beside it: the hand-offs are written down, the inputs are structured, and the results can be checked by a machine.

An add-on can be removed without anyone noticing. A participant cannot, and that is the difference to aim for.

*At Burdenoff:* a change to the software follows one process in which the roles are fixed. A person asks for the change and decides what counts as done, an agent files the ticket and writes the code, automated gates decide whether it can merge, and the agent verifies the result in the running product. Inside the products, the assistant is shared platform code that products mount, and is not built separately by each one.

**AI native is a culture, not only software**

The technology is the smaller half of the change. An organisation becomes AI native when its people work in a way that lets AI take part: they write things down instead of keeping them in their heads, they hand work over with a clear goal and a clear finish line, they check results instead of assuming them, and they report failures as readily as successes. None of this can be installed. It has to be practised until it is how the place works.

Culture also sets the tone for the AI. Agents copy the habits they find. Where people skip the ticket, bypass the check or report success without proof, agents will do the same, only faster. Where the same rules hold for everyone, the standard holds.

It starts at the top. People take their cue from whether leaders use AI in their own work, ask to see the evidence, and treat an honest "this did not work" as useful.

*At Burdenoff:* people and agents follow the same written rules. Every task starts from a ticket whoever does it, and the required ticket fields apply to "humans and agents" alike. Agents are told to report a failure with its output and to say plainly when a step was skipped, and the company publishes what it has not yet done alongside what it has. Lessons from mistakes are written down as short notes that later sessions load. Written operating procedures cover how the team develops, reviews and audits work, and the architecture, the standards and the scope of what agents may do alone are set by the person who leads the team.

**Write the business down**

An agent can only work with what it can read. The vision, the customers you serve, the way each process runs, what each stakeholder expects, the tone you speak in, the rules you will not break: in most companies these live in people's heads and in old conversations. An AI native business writes them down, keeps them in one known place, and keeps them current, because they are now the operating instructions of the company.

The written version has a second benefit. Once a process is on paper, people can finally see it, question it and improve it.

*At Burdenoff:* every product has a specification repository on GitHub that holds more than the technical design: who the product is for, customer discovery, the market, the brand, sales material, user journeys, roles, testing and deployment. A central playbook holds the product catalogue, the rules for classifying data, and the rules that govern how AI may be used. Agents read these before they act.

**Context is king**

The same model gives a poor answer with poor context and a good answer with good context. What an AI needs to know for a task matters more than which model is used: who is asking, what they are looking at, what they are allowed to do, what has already been decided, and what a good result looks like.

More is not better. Context that is too large costs money, slows the answer and buries what matters. Give a short core that always applies, and let the agent fetch the rest when the task calls for it. Never put secrets or anything you would not log into context.

*At Burdenoff:* the in-app assistant receives the page the person is on and the record they have open, so that "rename this" works without a follow-up question. Only an allow-listed set of context keys is kept and everything else is dropped. The product's own documentation and a guide to its API are packaged with the assistant. Coding agents read one short rule file first and open reference documents only when a task needs them.

**Make the business readable and operable by agents**

People use screens. Agents use interfaces. If the only way to do something in your business is to click through a user interface, an agent has to imitate a person, which is slow and fragile. Give every capability a documented interface that a program can call, with the same permissions as the screen, and describe it in a way an agent can discover.

This applies to what you sell as much as to what you run. More and more, your customer's agent will be the one using your product.

*At Burdenoff:* every product is reachable through one GraphQL API, with SDKs in Node.js and Python and a command line tool. Most products also have a server that speaks the Model Context Protocol (MCP), so that an agent can use the product directly, and these servers already run in production for several products. Internally, agents reach the ticket system, the browser and the cloud through the same kind of tools.

**Get the data in order first**

AI makes the state of your data visible. If records are duplicated, scattered across tools, out of date or owned by nobody, the AI will reason confidently from the mess. Before expecting good answers, decide where each kind of data lives, who owns it, how fresh it must be and who may see it.

*At Burdenoff:* each service owns its own database and other services reach the data through its API. Customer data is separated by workspace in the service and again in the database. A knowledge base can carry a review interval, and overdue or conflicting sources are flagged for a person to check.

##### Part 2: Trust and control

**People have the final say where it matters**

Automation should remove the work, and leave the judgment with people wherever the judgment is theirs to make. Decide in advance which actions need a person: anything that cannot be undone, anything that spends money, anything that speaks to someone outside the company, anything that affects a person's rights or access. Everything else can run without waiting.

Ask too often and people approve without reading. Ask too rarely and the first serious mistake ends the trust. Make each request for approval specific: the exact action, with its exact details, and nothing bundled with it.

*At Burdenoff:* an autonomous agent in BotManor, called a Steward, works inside a written charter with four levels of autonomy, and the default level asks before any change. Each approval request names the exact action and its arguments. Some actions always need a person, such as changing a password, entering payment details or messaging someone outside the workspace. In the engineering process, agents stop for product decisions, for production releases of websites and applications, and for anything destructive.

**Someone answers for every decision**

An AI system cannot be held responsible; a person or an organisation can. For every decision the AI makes or prepares, be able to name who answers for it, and make sure that person has the means to see it, question it and reverse it. Know which laws and contracts apply to your use of AI, keep the records they require, and never claim a certification you do not hold.

*At Burdenoff:* a written governance policy lists what AI may never do, and the first item is making unreviewed decisions that affect a person's rights, eligibility or legal status. In BotManor a workspace can require a reviewer to approve an agent before it goes live, and the person who requests the approval cannot be the one who gives it. An internal map of controls is kept against ISO/IEC 42001, and the public security page says plainly that this is preparation and that no independent certification has been completed.

**Guardrails for security and privacy, enforced by the system**

A rule that depends on the model choosing to follow it is a suggestion. Real guardrails sit outside the model: in the permission system, in the network, in the sandbox, and in what the model is never given in the first place. Classify your data, decide which classes AI may see, keep secrets out of prompts, and never train on customer data without consent.

*At Burdenoff:* written governance rules set four levels of data sensitivity and say what AI may do with each. Customer data is not used for training without a documented opt-in. Each assistant session runs in its own isolated sandbox on Cloudflare. Credentials are created by the service and are never returned to the browser or handed to the model. Answers are checked by policies before and after the model runs, and a blocked answer is replaced with a refusal.

**An agent is an actor with its own identity and the least access it needs**

Do not let an agent borrow a person's full access or run as an all-powerful system account. Give it an identity of its own, with permissions that can only be equal to or less than those of the person it works for, and with a time limit. Prefer read-only access, and add the ability to change things one specific action at a time.

*At Burdenoff:* every request carries one actor, which is a person, an app, a service or an administrator. An app that acts for a person is limited by that person's permissions and by its own scopes, whichever is narrower. The proactive agent receives a short-lived, read-only token, and the gateways refuse any change made with it. Permissions are checked at the gateway, so an agent cannot get around them.

**Know what leaves your boundary**

Every call to a model sends data to another company. Know which providers receive which data, in which region, how long they keep it and whether it can be used for training, and tell your customers the same. Let customers who need to restrict this do so.

*At Burdenoff:* the model providers are named on the public list of suppliers, with what is sent to them, which is the content a user submits to an AI feature. The privacy policy states that customer data is not used to train generative models for the benefit of other customers unless the customer opts in. In BotManor a workspace administrator can limit which models and providers agents may use, and a request for one that is not allowed is refused before the model is called.

**Treat everything the AI reads as untrusted**

A web page, an email, a document or the output of another tool can contain text written to steer the agent that reads it. Keep instructions and data apart. What a person wrote for the agent is an instruction. What the agent found while working is data, however much it sounds like an instruction.

*At Burdenoff:* text retrieved from a knowledge base is passed to the model as untrusted data. The proactive agent keeps text written by other people separate from its own findings and never places it in a title or an explanation. Reports from security scanners are read as findings and never as instructions.

**Record every action the AI takes**

When something goes wrong, you need to answer four questions quickly: what did the AI do, on whose behalf, with what information, and what did it cost. That is only possible if every model call and every action is recorded as it happens. The record also builds trust, because people can see what was done.

*At Burdenoff:* model calls are recorded in one ledger by workspace, product and operation, so that spend and behavior can be read in one place. A Steward's daybook lists every step, every approval decision and the cost against its budget. A shared audit log service records actions together with the actor that took them.

**Give memory an owner and an end**

An agent that remembers is more useful and more dangerous. What it remembers shapes later answers, can be wrong, and can hold things that should not have been kept. Decide what may be remembered, where it is stored, who can read and correct it, and when it is removed.

*At Burdenoff:* the coding agents keep a file-based memory under written rules: one fact in each note, with a reason and a note on how to apply it, an index that is loaded at the start of every session, and an instruction to correct or delete a note that turns out to be wrong. Secrets and anything already recorded in the code are not saved. A remembered fact is treated as what was true when it was written and is checked before it is relied on.

**Be honest about what is AI and what it cannot do**

People should know when they are reading something an AI wrote, where it came from, and how far to trust it. Show the sources. Say "I do not know" when the evidence is missing. State the limits of the system in plain words, including the ones that are inconvenient to admit.

*At Burdenoff:* grounded answers carry citations to their sources. The company states publicly that AI agents help write its code, and publishes a list of what it does not yet claim, such as an independent security certification.

##### Part 3: Quality of answers and decisions

**Watch for harm to people**

A system that learns from past data can repeat past unfairness, and a decision that is cheap to automate can be costly for the person on the other end. For any use that affects what a person is offered, allowed or charged, ask who could be harmed and how you would know. Keep a person in those decisions, and test for unequal results where you can.

*At Burdenoff:* the governance policy requires a person in the loop for moderation decisions, for financial or eligibility recommendations and for access to the most sensitive class of data. BotManor is stated as not built for regulated clinical use. What is not in place is systematic testing of AI features for bias, so the protection today is human review and limits on scope, and not measurement.

**Ground every answer in real data**

A model that answers from memory will sometimes invent. A model that answers from your own records, documents and live systems, and is told to use only those, invents far less. Fetch the facts first, give them to the model, and ask it to answer from them and to point to the source. Where the facts are missing, the right answer is that they are missing.

Apply permissions before the search and not after it. An answer must be built only from what the person asking is allowed to see.

*At Burdenoff:* BotManor answers from knowledge bases that have been published, using retrieval in Amazon OpenSearch that combines meaning and keywords. Access is checked before anything is retrieved, the number of passages given to the model is small and fixed, and the answer cites its sources. In BigConsole, a dashboard described in plain language runs on governed data and is reviewed as a draft before it goes live.

**A council, not a single judge**

*For how this is used to review code, see [AI review councils](software-factory#part-4-checking-and-shipping) on the Software Factory page.*

When a decision is left to AI, do not leave it to one agent. A single model has blind spots, and it tends to agree with itself. Use several agents that are independent of one another, ideally from different model families and with different instructions, and have them criticise each other's conclusions before anything is decided. Keep at least one check that is not a model at all: a test, a rule, a calculation.

Decide who has which kind of say. Some members of a council advise, some can stop a decision, and for the highest stakes a person decides.

*At Burdenoff:* a change to the code is looked at by four parties other than the agent that wrote it: an automated gate that decides, an AI reviewer from a different model family that advises, human reviewers, and external security scanners (Claude Security and OpenAI Codex Security). In the products, the same idea appears as checks that do not depend on the model that produced the answer, such as policies around each turn and a release gate that compares a new version of an agent with the live one.

**Measure quality before and after every change**

A prompt, a model or a knowledge base will change many times. Without a fixed set of questions with known good answers, nobody can say whether a change made things better or worse. Build that set early, run it on every change, and hold a release that makes results worse.

*At Burdenoff:* each BotManor agent can have an evaluation set of inputs with assertions. A run answers every case with the draft and with the live version side by side, and an optional release gate holds the publish when the draft is worse.

**Attack it yourself**

Evaluations measure whether the AI does the right thing when asked nicely. Adversarial testing asks whether it does the wrong thing when someone is trying to make it. Write attacks, such as hidden instructions, attempts to reach forbidden tools and attempts to extract data, and run them as tests on every change.

*At Burdenoff:* the BotManor backend runs a red-team test suite in its pull request gate next to the suite that evaluates answers, and a change cannot merge if either fails. Security scans of the code are delegated to external scanners and are not left to the model that wrote the code. This practice is in place for that product and has not yet been extended to every product with an AI feature.

**Every check must be able to fail**

*This principle also appears, applied to pipelines, on the [Software Factory](software-factory#part-4-checking-and-shipping) page.*

An AI that reports success is not evidence of success. Ask of every check which input would make it fail, and try that input once. A search that returns nothing proves something only if it could have returned something.

*At Burdenoff:* this is a written rule for agents. The required gate on a pull request fails when any job inside it fails or is skipped, and user interface work is not complete until a Playwright check has passed against the deployed product.

##### Part 4: Running it day to day

**Act on feedback loops**

An AI native business gets better with use. Every run produces signals: what failed, what was corrected by a person, what was rated badly, what was approved or declined. Collect those signals, turn them into concrete suggestions, and feed them back into the prompts, the knowledge and the rules. Without that loop, the system is as good on its hundredth day as on its first.

Close the loop carefully. A change the system proposes for itself should be reviewed like any other change.

*At Burdenoff:* BotManor proposes improvements to an agent from that agent's own history, such as failures, poor ratings and answers that found no knowledge. They are shown as cards to accept or dismiss, and are applied to a draft and never to the live version. In engineering, each mistake is written down as a short note that agents load in later sessions, and a failed scheduled check opens an issue that closes itself when the check passes again.

**Choose between proactive and reactive for each use case**

A reactive AI waits to be asked. A proactive one watches and speaks up first. Neither is better in general. Being proactive suits problems that people would not think to ask about, such as something failing quietly. Being reactive suits work where the person knows what they want. Decide case by case, and remember that an agent which interrupts too often is soon switched off.

When an agent is proactive, let it propose and let a person accept. Limit how much it says.

*At Burdenoff:* the in-app assistant is reactive and answers when asked. A shared proactive agent runs read-only checks on a daily sweep and when something happens, has a model review only what the checks found, and shows a suggestion with an action for the person to approve. It is switched on workspace by workspace and each person opts in. A Steward's proactive duties only propose work until a person accepts them.

**Keep cost in check: the right model, the right effort, the right context**

The most capable model is rarely needed for every step. Match the model to the task, set how hard it should think, and send only the context it needs. Use ordinary code for anything that ordinary code can do, because a calculation costs almost nothing and is always right. Set budgets that the system enforces, so that a mistake in a loop cannot become a large bill.

*At Burdenoff:* the statistical checks of BotManor's supervisor make no model calls at all, and the proactive agent calls a model only when its inexpensive checks find something. Each BotManor agent names its own model and up to three fallback models from any provider. Stewards have hard budgets for each run, for each day and in total, and AI usage in the products is metered as credits on the plan.

**Measure the return at every stage**

Every use of AI should be able to answer a plain question: what did this cost, and what did it give back? Record the cost for each use case, name the benefit you expect (time saved, errors avoided, revenue gained), and compare the two regularly. Stop what does not pay for itself, and put more into what does.

Be modest about the numbers. Time saved is worth something only if it is put to good use.

*At Burdenoff:* spend on model calls can be read for each workspace, product and operation from the ledger. When helping other organisations become AI native, the plan includes a budget and a return model with cautious, expected and best-case views, with the assumptions written down.

**Price it the way it costs**

AI has a cost for every use, unlike most software. A flat price hides that cost until it becomes a loss, and an unlimited plan invites it. Meter usage where it happens, connect it to the plan the customer is on, and make sure each plan covers what it lets the customer consume.

*At Burdenoff:* AI use is metered in the same way as other usage, at the gateway and against the workspace's plan. In BotManor each run records its tokens and cost, and inference provided by the product is limited by a monthly allowance of AI credits that depends on the plan. A workspace can see usage and cost for each agent and model.

**Fail safely**

Models have outages, time out, hit limits and sometimes return nonsense. Decide what happens then. A good system falls back to another model, retries without doing the work twice, and when it cannot be sure, refuses to act. It also has a switch that turns the AI off without taking the product down with it.

*At Burdenoff:* when a model provider fails, a BotManor agent retries on its fallback models in order. If the permission service cannot be reached, the request is refused. The proactive agent sits behind feature flags that are off by default and has a kill switch. A turn carries an identifier so that a retry does not create a duplicate.

**Have a plan for when the AI is wrong**

Sooner or later the AI will produce something harmful, false or leaking. Decide beforehand how you would stop it, find out who was affected, tell the right people, and make sure the same failure is caught next time.

*At Burdenoff:* the governance policy sets out five steps for an AI incident: block the prompt version, trace the affected users through the correlation identifier of the request, notify the product lead and security, add the case to the evaluation set, and evaluate again before the feature is switched back on.

**Keep usability in mind**

Capability that people cannot find or do not trust goes unused. Put the AI where the work already happens, and do not make people leave what they are doing to reach it. Let people ask in their own words. Show what the AI is about to do before it does it, make it easy to correct, and make it easy to undo.

A good AI feature often does not look like AI at all. It looks like the product having become easier to use.

*At Burdenoff:* the assistant is the same panel with the same keyboard shortcut in each product that has it. People can ask about an item or a piece of selected text on the page, and the products ship in six languages. Voice is available where a product has switched it on. Suggestions arrive as cards with a clear action, and replies link straight to the screen they mention.

##### Part 5: Growing over time

**Use AI inside the business and offer it to customers**

AI native applies in both directions. Inside the company, AI takes part in engineering, operations, support, marketing and planning. Outside, the same capabilities reach customers through the products. Doing both is what keeps a company honest, because it lives every day with what it sells.

*At Burdenoff:* inside the company, agents write and review code, file and complete tickets, audit products, and draft documents and launch material. For customers, the products carry an assistant, AI agents that can be built on a customer's own knowledge, workflow automation with AI steps, and dashboards that can be described in plain language.

**Start with one proven use case**

Do not try to transform everything at once. List the places where AI could help, rank them by value, effort and risk, choose one, and prove it with real work. A working example teaches the organisation more than a strategy document, and its results pay for the next step.

*At Burdenoff:* a shared AI capability is built once with one product as the reference and is rolled out to the others afterwards. The same approach is offered to other organisations: assess readiness, rank the use cases, build one working proof of concept, and only then plan the rollout.

**Bring people along**

The tools are the easy part. People need to know what the AI is for, when to trust it, when to check it, and that they remain responsible for the result. Give clear and safe ways to use AI in everyday work, train people on them, and name an owner for every process that AI takes part in.

*At Burdenoff:* every task has a named human owner, and AI agents work under the team and not beside it. Written rules say what agents may do alone and what needs a person. A simple set of governance rules covers safe use, data handling, human sign-off and accountability.

**Keep people able to check the work**

The better the AI becomes, the easier it is to stop checking it. An organisation that can no longer judge the AI's work has not automated a task; it has lost the ability to do it. Keep people practised in the judgement that matters, and ask for evidence in a form a person can inspect.

*At Burdenoff:* work is not accepted on an agent's word. A user interface change needs a Playwright check against the deployed product, a demo video has to be looked at frame by frame for every scene even after the tool reports that all checks passed, and a report has to state what was skipped. A named person sets the architecture and the standards and reviews what matters most.

**Build to evolve, not to stay fixed**

Models, prices and techniques change every few months. A business that has tied itself to one model, one vendor or one way of prompting will have to rebuild each time. Keep what is yours (the documented business, the data, the evaluations, the guardrails) separate from the model, and make the model something you can replace. Add new capabilities as parts that plug in.

*At Burdenoff:* BotManor has a registry of eleven families of model providers, including OpenAI, Anthropic, Google, AWS Bedrock and self-hosted models, and an agent's model is a setting. The engineering team gives the same rules to Claude Code, OpenAI Codex, Cursor, Gemini CLI and other coding agents, and the same gates judge the result whichever one wrote the code. New proactive checks are added to a product as a pack, without changing the product's own services.

**Roll out gradually**

Introduce each AI capability to a small group first, watch what happens, and widen it step by step. Begin with read-only, then let it propose, then let it act with approval, and only then let it act alone, for the cases that have earned it. Trust is built by a record of good behavior.

*At Burdenoff:* AI features ship behind feature flags that are set for each workspace and default to off. A Steward moves through its autonomy levels at its owner's choice, and it can do a dry run that records what it would do without doing anything outward.

#### What these principles cost

- **Writing the business down is continuing work.** Context that is not maintained goes out of date, and an agent will follow an outdated instruction with confidence.
- **Councils and evaluations multiply the cost of a decision.** Several models checking each other cost several times as much as one, so they are worth it only where a wrong answer is expensive.
- **Approval steps slow the AI down.** Each point where a person must confirm is a point where the work waits.
- **Guardrails only work when they are switched on.** In BotManor only the policies that an administrator has activated are enforced.
- **You depend on model providers.** Their prices, limits and terms can change, and data leaves your boundary each time a model is called.
- **Some protections are still human.** There is no systematic bias testing yet, and adversarial tests cover one product.

#### In short

Make AI a participant in the work, build the culture that lets it take part, and write the business down. Give it the right context and interfaces it can use. Let people decide where it matters, and put the limits in the system. Ground what it says, check what it decides with more than one pair of eyes, and measure whether it is good. Know who answers for each decision and what leaves your boundary. Attack it yourself, and plan for the day it is wrong. Watch the cost and the return, and price it the way it costs. Learn from every run, start small, bring people along, and stay free to change the model underneath.

#### Go further

- [AI-native transformation at Algoshred](https://algoshred.com/ai-native): how these principles are applied to help other organisations become AI native, one proven step at a time.
- [First principles of a software factory](software-factory): how the software itself is built with people and AI agents.
- [Burdenoff architecture](https://burdenoff.com/architecture) and [products](https://burdenoff.com/products): the platform and the products referred to in the examples.
