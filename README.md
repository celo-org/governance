# Celo Governance Repository

## 🧭 Purpose

This repository enables transparent and decentralized governance by allowing community members to propose, discuss, and review changes to the Celo protocol.

The Celo Governance Guardians (formerly CGP Editors) are:
* 0xj4an (@0xj4an-work)
* Zoz (@0xzoz)
* 0xgoldo (@0xGoldo)

The Celo Governance account (@celogovernance) is managed by the Guardians.

Advisor:
* Kate (@katen0ra)

Emeritus Advisors are:
* Eric Nakagawa (@ericnakagawa)
* Anna (@annaalexakr)

Emeritus CGP Editors are:
* Ronan McGovern (@RonanKMcGovern)
* Elizabeth Barnes (@ebethbarnes)
* Yaz Khoury (@YazzyYaz)
* Chris Wilson (@calicokittencat)
* Will Kraft (@willkraft)
* Maya Richardson-Brown (@Maya-R-B)

We regularly hold governance calls to discuss proposals.

## Historical Call Summary
- Find the summary of past calls [here](https://github.com/celo-org/governance/blob/main/Call_Log.md).

## 🤝 Get Involved

Celo governance is open to everyone. Whether you're a developer, validator, or community member, you can contribute by reviewing proposals, sharing feedback, and helping shape the future of the network.

## Governance Overview
Governance is, at its core, all about how a group of people working together makes decisions. Celo has an on-chain governance mechanism for working as a community to make decisions.

This documentation is designed for proposal creators and people interested in creating proposals, and it aims to give them the base of knowledge necessary for creating and championing a proposal. This article summarizes the most important details proposal creators should be aware of, and the following links provide additional details:
* [Governance Process](https://github.com/celo-org/governance/blob/main/Governance%20Process.md)
* [Types of Celo Governance Proposals](https://github.com/celo-org/governance/blob/main/Types%20of%20Celo%20Governance%20Proposals.md)
* [Technical Guide - Nuts & Bolts of the CGP Process](https://github.com/celo-org/governance/blob/main/Technical%20Guide%20-%20Nuts%20%26%20Bolts%20of%20the%20CGP%20Process.md)

## 📂 What’s Included

- Governance proposals (CGPs)
- Discussions and community feedback
- Protocol upgrades and changes
- Governance documentation

The following points summarize the key context for Celo governance:
<details>
	<summary>What is Celo Governance?</summary>

&nbsp;
Celo Governance is the structure and process that allows stakeholders to make changes to the Celo protocol or request funds from the [Celo Community Fund](https://www.celocommunityfund.xyz/).
</details>

<details>
	<summary>Why does governance matter?</summary>

&nbsp;
Governance allows anyone to shape the direction of the Celo community. This is vital for the operation and longevity of the protocol.
</details>

<details>
	<summary>Who is involved in governance?</summary>

&nbsp;
Key stakeholders in Celo's governance process include Proposal Creators, Celo Governance Guardians (formerly CGP Editors), Approvers, Voters, and Validators. See the Governance Process Roles section of this article below.
</details>

<details>
	<summary>When and where do votes happen?</summary>

&nbsp;
Discussions about changes to the protocol happen on forum.celo.org and are announced in the Celo Discord [#📢︱governance-announc channel](https://discord.gg/celo). Token holders can vote on on-chain proposals at [Celo Mondo](https://mondo.celo.org/).
</details>

<details>
	<summary>How much time is involved?</summary>

&nbsp;
Once a proposal is submitted on GitHub, it can be submitted on-chain along with a deposit of 10,000 CELO, and community members have 28 days to signal they'd like to vote for the proposal on-chain. It will be proposed onto the chain one day later for token holders to vote on it. After seven days, if it passes, anyone will be able to execute it on-chain.
</details>

&nbsp;

## Governance Process & Steps for Proposal Creators
This is an abbreviated description of the governance process and the steps needed to move the proposal through each phase. See the [Governance Process](https://github.com/celo-org/governance/blob/main/Governance%20Process.md) and [Technical Guide](https://github.com/celo-org/governance/blob/main/Technical%20Guide%20-%20Nuts%20%26%20Bolts%20of%20the%20CGP%20Process.md) articles for more details.

These are the minimum steps needed to move a proposal through the governance process. There are several best practices that are strongly encouraged in order to ensure adequate community buy-in, and these are covered in the Best Practices for Proposal Creators section below.

<details>
	<summary>1. Create Proposal</summary>

1. Create a JSON file that would execute the changes you’re proposing if passed.
1. Create a Celo Governance Proposal (CGP) with a description of the changes and submit it to GitHub.
1. After you submit it to GitHub, the Celo Governance Guardians (formerly CGP Editors) will review the clarity and feasibility of the CGP and may reach out with feedback.
</details>

<details>
	<summary>2. Submission</summary>

1. Submit your proposal using the Celo Command Line Interface (Celo CLI). This includes a 10,000 CELO deposit.
1. Locked CELO holders upvote proposals in this phase each day, and the top 3 proposals each day are dequeued and move on to the Referendum phase.
1. If your proposal is not in the top 3 on any day for 28 days, it expires and your deposit is burned. In practice, the volume of proposals is low enough that proposals generally clear this phase (i.e., there are not dozens of proposals per month).
1. Once your proposal is dequeued, you can withdraw your deposit using the Celo CLI.
</details>

<details>
	<summary>3. Referendum</summary>

1. This is the main phase of the governance process, as it determines whether the community will adopt your proposal.
1. This phase is a community vote that lasts one week, and any Locked CELO holder can vote. Their votes are weighted by the amount of Locked CELO they have.
</details>

<details>
	<summary>4. Approval Requirement (Not a Separate Stage)</summary>

1. **Approval is not a separate stage**, but rather a requirement that must be satisfied before execution.
1. During the Referendum or Execution phases, the Approvers (a 3-of-14 multi-signature address held by individuals nominated by Celo Core Co. (formerly Celo Foundation), proposed on the Celo Forum and ratified through governance; the current owners can be read with `celocli multisig:show 0x41822d8A191fcfB1cfcA5F7048818aCd8eE933d3`) must approve the proposal.
1. The Approvers may reach out with questions, so be ready to communicate with them.
1. A proposal cannot be executed until it receives this approval, regardless of when the approval is granted.
</details>

<details>
	<summary>5. Execution</summary>

1. The proposal creator is generally responsible for implementing the proposal when it passes the referendum and receives approval.
1. The proposal must be executed within 3 days of passing the referendum. The proposal is executed using the Celo CLI.
</details>

&nbsp;
![Celo governance process](https://i.imgur.com/y5Co5Y5.png)


## Best Practices for Proposal Creators
Celo governance is community-driven, and because of that, a lot of the tips below revolve around soliciting and incorporating community feedback and keeping all key stakeholders and the broader community informed and engaged throughout the process. Although individuals or small groups generally create proposals, the proposal creation process should feel less like an individual effort and more like solving a problem by working together with the broader community. To that end, we recommend following these best practices:

<details>
	<summary>1. Before Drafting a Proposal</summary>

1. **Evaluate Whether Necessary:** Before doing any work, make sure the proposal is needed and isn't already being worked on by checking forum.celo.org and asking on Discord. Skim through active CGPs and the Celo forum to ensure that the idea isn't already being discussed or proposed and warrants its own CGP.
1. **Initial Community Feedback:** Get high-level feedback from the community to improve and gauge your idea’s support. Create a forum post summarizing your idea and share it in the [Governance Proposals section of the Celo forum](https://forum.celo.org/c/governance/governance-proposals/) to get initial feedback.
1. **Targeted Feedback:** Reach out to stakeholders who would be impacted to get their opinion. Reach out to people with established reputations in the community for feedback (e.g., validators or Celo Core Co. (formerly cLabs) team members, reachable on Discord), especially if the proposal would impact them. This can help build support among community members, which will be helpful in later stages of the process.
</details>

<details>
	<summary>2. Drafting a Proposal</summary>

1. **Create Draft Proposal:** Make a GitHub account, fork the governance repository, and draft a proposal. The CGP template can be found [here](https://github.com/celo-org/governance/blob/main/CGPs/cgp-template.md).
1. **Get Community Feedback:** This step should be the main feedback-gathering effort and will be crucial to finalizing your draft into a version you’re confident has broad support.
    1. Post the draft proposal in the [Celo Forum](https://forum.celo.org) with the templates at [celocommunityfund.xyz](https://www.celocommunityfund.xyz/#/how) and get feedback on the draft from the community. The Celo Forum is the main place for discussion of governance proposals.
    1. Let people in [Discord](https://chat.celo.org/), [Celo Twitter community](https://twitter.com/CeloOrg), and [Celo Telegram groups](https://t.me/celoplatform) know about the discussion in the Celo Forum and encourage them to contribute their feedback. Consider posting in the [#🗳︱governance-general](https://discord.gg/celo) channel on Discord.
1. **Discuss on Governance Call:** Give people a chance to discuss the proposal in real time on a governance call. To get an item on the agenda, ask for a slot on the [GitHub issue](https://github.com/celo-org/governance/issues) for the next call or on its post in the [Governance Calls category](https://forum.celo.org/c/governance/governance-calls/34) of the Celo Forum. This will give stakeholders a final opportunity to contribute their opinion before you submit the proposal on-chain. To ensure the conversation is as effective as possible, announce the call in all active conversations (e.g., the forum and Discord).
1. **Pre-Vote Outreach:** Give the community a heads-up about the timing of the vote, so they're ready when it happens.
</details>

<details>
	<summary>3. Shepherding Proposal through Voting</summary>

1. **Notify Community:** Engage the same groups you engaged in the pre-draft process to let them know that the vote is happening. This includes the Celo governance Discord, the Celo subreddit, Celo Telegram groups, validators, and other key stakeholders the proposal would affect (see Get Community Feedback above for the full list). You can use these templates to share key information about the proposal:
    1. [Social Media Post Template](https://docs.google.com/presentation/d/1B8NTXtTysX3tzf6RdttmN17ZwG8B47FgPgiPksJseSE/edit#slide=id.gcba387afa4_0_0)
    1. [Medium Post Template](https://docs.google.com/document/d/1QpOS--Px2ClQg6PtJSjWxWM-eRZjZmD1pO7-DBCM4yg/edit)
1. **Engage Validators:** Once voting starts, engage with validators directly via the validator channel on Discord (you can use @validators to notify them) to make sure they understand the proposal, why it's important, and when the deadline for voting is. Validators may need multiple reminders, but make sure to be respectful in your outreach.
</details>

&nbsp;
**Note:** Once a proposal is submitted on-chain, the process moves quickly, so steps 1 and 2 above should happen before the proposal is submitted on-chain.

## Governance Process Roles


<details>
	<summary>Proposal Creators</summary>

&nbsp;
Anyone with a minimum of 10,000 CELO can submit a proposal for a change to the Celo network. The proposal creator is responsible for creating the proposal, getting community buy-in, and championing the proposal throughout the process.
</details>

<details>
	<summary>Celo Governance Guardians (formerly CGP Editors)</summary>

&nbsp;
Celo Governance Guardians review proposal drafts submitted on GitHub, either accepting pull requests or rejecting them and providing feedback. This review ensures that the proposal draft conforms to the guidelines on GitHub. Guardian positions are volunteer roles, ideally with a majority held by Celo community members outside of Celo Core Co. (formerly cLabs).
</details>

<details>
	<summary>Approvers</summary>

&nbsp;
Before a proposal can be executed, it must be approved by the Approvers to ensure the proposal is in the best interests of the community. Approval can happen during the Referendum or Execution phases. Approvers approve proposals through a 3-of-14 multisig. Approvers are nominated by Celo Core Co. (formerly Celo Foundation), proposed on the Celo Forum and ratified by a governance proposal; the latest rotation was [CGP-243](CGPs/cgp-0243.md) ([forum discussion](https://forum.celo.org/t/next-steps-for-strengthening-celo-governance/13432)), corrected by [CGP-254](CGPs/cgp-0254.md) ([forum discussion](https://forum.celo.org/t/governance-approver-rotation-correction-re-add-eran-tromer-remove-kobi-gurkan/13798)).
</details>

<details>
	<summary>Voters</summary>

&nbsp;
Any wallet address that owns Locked CELO is eligible to vote on governance proposals.
</details>

<details>
	<summary>Validators</summary>

&nbsp;
Since Celo's migration to an Ethereum L2, validators no longer produce blocks; elected validators run community RPC nodes for the network. Validators must lock at least 10,000 CELO and are elected each epoch by holders of Locked CELO, who vote for validator groups.
</details>
