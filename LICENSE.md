# Hullabaloo Software Licence

Version 1.0, December 2026

Licensor: Knowello Pty Ltd (ABN 38 681 016 357), Melbourne, Victoria, Australia ("Knowello").

This licence is an agreement between Knowello and the organisation that installs or uses Hullabaloo ("you", "the Customer"). Read it before you install. Hullabaloo's installer asks you to accept it, and you accept it by installing or using the Software. If you install for an organisation, you confirm that you have authority to bind that organisation. If you do not accept, do not install or use the Software.

The Software can be downloaded by anyone. That does not make it free or open source software. You may use it only as this licence allows.

## 1. Definitions

In this licence:

- **Software** means Hullabaloo: the container images, the deployment template, the install and teardown scripts, the discovery tool, and any Update, in any form, including the Install Kit.
- **Install Kit** means the files Knowello publishes with each release so that the Software can be installed without its source repository, including the template, the scripts, the release manifest (which lists the release's files and container images with their checksums), the notices file for open source components, and this licence.
- **Documentation** means the instructions and descriptions Knowello publishes with the Software.
- **Customer Environment** means the Microsoft Azure subscription and Microsoft Entra tenant that you control and into which the Software is installed.
- **Customer Data** means any document, record, metadata, credential, sign-in information or other content that the Software reads, stores or produces in the Customer Environment, including the corpus mirrored from your systems.
- **Install** means one deployment of the Software in one Customer Environment, identified by its install name.
- **Order** means a quote, order form, invoice or written agreement, signed or accepted by both parties, that sets out the Fees, the Licence Term, the number of Installs and any other commercial terms.
- **Licence Term** means the period stated in the Order. If an Order states no period, it is 12 months from the date of the Order.
- **Fees** means the amounts payable for the Software under an Order.
- **Authorised User** means your employees and contractors who sign in to the Software through your Microsoft Entra tenant, in the staff group you choose at installation.
- **Managed Service Provider** or **MSP** means a third party that installs or operates the Software in a Customer Environment on your behalf.
- **Evaluation Period** means 30 days from the date the Software is first installed in a Customer Environment.
- **Update** means a new version, fix or patch of the Software that Knowello makes available.
- **Third-Party Services** means services the Software uses but Knowello does not provide, including Microsoft Azure, Microsoft 365, Microsoft Graph, Azure OpenAI, Azure AI Document Intelligence, Anthropic's Claude and GitHub (including the GitHub Container Registry, from which the installer downloads the Software's container images).
- **Australian Consumer Law** means Schedule 2 to the Competition and Consumer Act 2010 (Cth).
- **GST** has the meaning given in the A New Tax System (Goods and Services Tax) Act 1999 (Cth).

## 2. Licence

2.1 Subject to this licence and payment of the Fees, Knowello grants you a non-exclusive, non-transferable licence, for the Licence Term, to:

(a) install the Software in the Customer Environment, up to the number of Installs stated in the Order (one Install if the Order states no number);

(b) run the Software for your internal business purposes, for use by Authorised Users; and

(c) make the copies of the Software and Documentation reasonably needed for (a) and (b), including copies held in your own container registry, backups and copies an MSP needs to install the Software for you.

2.2 You may not sublicense these rights, except to an MSP under clause 4.

2.3 An Install that is moved, rebuilt or redeployed in the same Customer Environment remains the same Install.

## 3. Evaluation

3.1 Without an Order, you may install and use the Software for the Evaluation Period, once per Customer Environment, to decide whether to buy it.

3.2 During the Evaluation Period the Software is provided "as is", and clauses 13.1 and 16.1 do not apply. For anything arising during the Evaluation Period, this clause 3.2 prevails over clauses 15 and 16: each party's total liability to the other is limited to A$100, except for your obligations under clause 5 (Restrictions), liability for fraud or wilful misconduct, and liability that cannot be limited by law (including under clause 14).

3.3 If no Order is in place at the end of the Evaluation Period, this licence ends at that time, and you must remove the Software under clause 17.4.

## 4. Managed service providers

4.1 You may engage an MSP to install, operate, update or remove the Software in your Customer Environment.

4.2 An MSP may install the Software only for a customer that holds an Order (or is within its Evaluation Period). An MSP may not install the Software in an environment it shares between customers, and may not offer the Software as a hosted service.

4.3 You are responsible for your MSP's acts and omissions in relation to the Software as if they were your own.

4.4 An MSP that installs the Software accepts this licence on its own behalf too, and must comply with it.

## 5. Restrictions

You must not, and must not allow anyone else to:

(a) use the Software beyond the number of Installs or the Licence Term in the Order;

(b) sell, resell, rent, lease, lend, distribute or sublicense the Software, or provide it to third parties as a hosted or managed service, except as clause 4 allows;

(c) modify, translate or create derivative works of the Software, except configuration through the settings the Documentation describes;

(d) decompile, disassemble or reverse engineer the Software, except to the extent the law allows despite this restriction;

(e) remove, hide or alter any licence, copyright or proprietary notice in the Software;

(f) use the Software, or knowledge of it, to build a competing product or service;

(g) circumvent any licence acceptance, version check or other control in the Software; or

(h) use the Software in breach of any law, or to process content you have no right to process.

## 6. Third-party components

6.1 The Software includes open source components. Each is licensed under its own terms, which are listed in the notices file published with each release. Those terms govern your use of each component, and nothing in this licence limits your rights under them.

6.2 The Software uses Third-Party Services. Your use of them is governed by your agreements with their providers, and you are responsible for their fees, including Microsoft Azure consumption. Knowello is not responsible for Third-Party Services, their availability or changes to them.

## 7. Customer Data and the Customer Environment

7.1 The Software is installed in, and runs within, the Customer Environment. The Software does not send Customer Data to Knowello, and Knowello does not receive, store or have access to Customer Data unless you give it access in writing (for example, to provide support). To install and update the Software, the installer downloads the Software's files and container images from Knowello's public releases on GitHub; no Customer Data is sent in doing so.

7.1A Customer Data is processed by Third-Party Services as you configure them, under your agreements with their providers. In particular:

(a) Azure OpenAI and Azure AI Document Intelligence run in the Azure regions you choose at installation, which may be outside Australia; and

(b) content that your Authorised Users retrieve through an AI assistant (such as Claude) is sent to that assistant's provider under your agreement with that provider.

You are responsible for these choices, including any obligations under Australian Privacy Principle 8 for disclosures outside Australia.

7.2 Customer Data remains yours. Knowello claims no rights in it.

7.3 You are responsible for:

(a) the Customer Environment, including its security, access controls, backups and costs;

(b) the sources you connect and the sites, libraries and other content you choose to mirror, and for having the right to mirror and process them;

(c) the staff group and other settings you choose, and for who can sign in;

(d) your obligations under privacy and data protection law, including the Privacy Act 1988 (Cth), in relation to Customer Data; and

(e) keeping the Software updated.

7.4 The Software applies a rule that is designed to mirror only content that all members of your staff can already see. The rule reads the permissions your systems report. It cannot see every control that may restrict access (for example, sensitivity labels, Restricted Access Control or Conditional Access policies). You must review the sites and content the Software proposes before you confirm them, and you remain responsible for that decision.

7.5 If you give Knowello access to the Customer Environment or Customer Data for support, Knowello will use it only to provide that support, keep it confidential under clause 11, and stop using it when the support ends.

## 8. Outputs of AI services

8.1 The Software uses AI services (Azure OpenAI and Azure AI Document Intelligence, in the Customer Environment) to describe, classify and read documents, and your Authorised Users may use AI assistants (such as Claude) to search and quote the mirrored content.

8.2 AI outputs can be inaccurate or incomplete. Outputs are not legal, financial, medical or other professional advice. You are responsible for checking outputs before relying on them, and for the decisions you make with them.

## 9. Fees and payment

9.1 You must pay the Fees set out in the Order, by the dates in the Order or, if none are stated, within 30 days of Knowello's invoice.

9.2 Fees are in Australian dollars and exclude GST unless the Order says otherwise. If GST applies to a supply under this licence, you must pay the GST in addition to the Fees on receipt of a valid tax invoice.

9.3 If an amount is more than 30 days overdue, Knowello may, after giving you 14 days' written notice, suspend Updates and support until the amount is paid.

9.4 Fees for a renewal Licence Term are those in Knowello's then current price list, unless the Order says otherwise. Knowello will tell you of any change at least 30 days before the renewal.

## 10. Updates and support

10.1 During the Licence Term, Knowello will make Updates available through its published release channel. You decide when to install them.

10.2 Knowello will provide support as set out in the Order. If the Order sets out no support, Knowello will respond to email support requests sent to hello@knowello.com.au within two business days (Melbourne time) and will use reasonable efforts to resolve them.

10.3 Knowello may stop supporting a version of the Software 12 months after a later version is released. Knowello will publish security fixes for the latest version.

## 11. Confidentiality

11.1 Each party must keep confidential the other party's information that is marked confidential or that a reasonable person would understand to be confidential, including the terms of an Order and any Customer Data Knowello receives, and use it only for this licence.

11.2 This does not apply to information that is public (other than through a breach of this clause), that the receiving party already lawfully had, or that it must disclose by law (after notifying the other party where the law allows).

11.3 The Software itself is published, so it is not confidential information. This does not reduce the restrictions in clause 5.

## 12. Intellectual property

12.1 Knowello (and its licensors) own all intellectual property rights in the Software and Documentation. This licence grants only the rights it states.

12.2 If you give Knowello suggestions or feedback about the Software, Knowello may use them without restriction or payment. Feedback does not include Customer Data.

## 13. Warranties

13.1 Knowello warrants that, for 90 days from the start of each Licence Term, the Software will perform materially as described in the Documentation when installed and used as the Documentation describes. If it does not, your remedy (subject to clause 14) is for Knowello, at its option, to fix the Software or to end the licence and refund the Fees paid for the remainder of the Licence Term.

13.2 Knowello warrants that it has the right to grant this licence.

13.3 Except as stated in this licence, and to the extent the law allows, Knowello excludes all other warranties, conditions and representations, whether express or implied, including any about merchantability, fitness for a particular purpose, uninterrupted or error-free operation, or the accuracy of any output.

## 14. Australian Consumer Law

14.1 Nothing in this licence excludes, restricts or modifies any right or remedy, or any guarantee, warranty or other term or condition, implied or imposed by the Australian Consumer Law or any other law that cannot lawfully be excluded, restricted or modified (a **Non-Excludable Right**).

14.2 To the extent the law allows, Knowello's liability for a breach of a Non-Excludable Right is limited, at Knowello's option, to resupplying the Software or paying the cost of having it resupplied.

## 15. Liability

15.1 To the extent the law allows, neither party is liable to the other for any loss of profit, revenue, data or goodwill, or for any indirect or consequential loss, however it arises.

15.2 To the extent the law allows, each party's total liability arising out of or in connection with this licence, whether in contract, tort (including negligence), under statute or otherwise, is limited to the Fees paid or payable by you under the Order in the 12 months before the event giving rise to the liability.

15.3 Clauses 15.1 and 15.2 do not limit:

(a) your obligation to pay the Fees;

(b) liability for fraud, wilful misconduct, or personal injury or death caused by negligence;

(c) a party's liability under clause 16 (Indemnities); or

(d) your liability for a breach of clause 5 (Restrictions).

15.4 Each party's liability is reduced to the extent the other party, or its personnel or MSP, caused or contributed to the loss.

## 16. Indemnities

16.1 Knowello will defend you against any third-party claim that the Software, as provided by Knowello and used in accordance with this licence, infringes that third party's intellectual property rights in Australia, and will pay the damages and costs finally awarded or agreed in settlement.

16.2 Clause 16.1 does not apply to a claim that arises from Customer Data, open source components, Third-Party Services, a modification not made by Knowello, or use of the Software in combination with anything not supplied by Knowello where the claim would not have arisen without that combination.

16.3 If the Software is, or in Knowello's opinion is likely to be, the subject of such a claim, Knowello may, at its option, obtain the right for you to keep using it, modify it so that it does not infringe, or end the licence and refund the Fees paid for the remainder of the Licence Term.

16.4 You will defend Knowello against any third-party claim arising from Customer Data, from content you choose to mirror without the right to do so, or from your breach of clause 5, and will pay the damages and costs finally awarded or agreed in settlement.

16.5 The party seeking an indemnity must notify the other promptly of the claim, let the other party control its defence and settlement, and give reasonable help at the other party's cost. A party may not settle a claim in a way that admits fault on behalf of the other party without that party's consent.

## 17. Term and termination

17.1 This licence starts when you accept it and continues for the Evaluation Period and then the Licence Term, including any renewal under an Order.

17.2 Either party may end this licence by written notice if the other party breaches it and does not remedy the breach within 30 days of receiving notice describing the breach.

17.3 Either party may end this licence by written notice if the other party becomes insolvent, enters administration or liquidation, or ceases to carry on business.

17.4 When this licence ends, you must stop using the Software and, within 30 days, remove every Install using the teardown script, or another method that removes it completely, and delete your copies of the Software (other than copies in backups that are deleted in the ordinary course). On request, you will confirm in writing that you have done so.

17.5 Ending this licence does not affect your ownership of Customer Data. Removing an Install under clause 17.4 deletes the data the Software created in the Customer Environment (the mirrored corpus, the Software's database and its sign-in state), but not the content in your source systems. Keep a copy of the mirrored data first if you need one.

17.6 Clauses 3.2, 4.3, 5, 6, 7.1A, 7.2, 8.2, 9 (for amounts due), 11, 12, 13.3, 14, 15, 16, 17.4 to 17.6, 18 (for the period before the end) and 19 survive the end of this licence.

## 18. Verification

Once in each 12 months, on 30 days' written notice, Knowello may ask you to confirm in writing the number of Installs you run. If you run more Installs than your Order allows, you must pay for the additional Installs at Knowello's then current price from the date each was installed.

## 19. General

19.1 **Governing law.** This licence is governed by the law of Victoria, Australia. Each party submits to the non-exclusive jurisdiction of the courts of Victoria and the courts that hear appeals from them.

19.2 **Disputes.** Before starting court proceedings (other than for urgent interlocutory relief), a party must give the other written notice of the dispute, and senior representatives of both parties must meet (in person or online) within 14 days to try to resolve it. If it is not resolved within 30 days of the notice, either party may refer it to mediation administered by the Resolution Institute, or start proceedings.

19.3 **Order of precedence.** If an Order conflicts with this licence, the Order prevails for that Order.

19.4 **Changes to this licence.** Knowello may publish a new version of this licence. Until a new version applies to you, the version you accepted through the installer continues to apply. A new version applies to an Install from the start of your next Licence Term, or from when you install a version of the Software published with it, whichever is earlier. The installer asks you to accept each new version.

19.5 **Assignment.** You may not assign or transfer this licence without Knowello's written consent, which Knowello will not unreasonably withhold for a transfer to a buyer of all or most of your business. Knowello may assign this licence to a buyer of all or most of its business by written notice.

19.6 **Force majeure.** Neither party is liable for a delay or failure to perform (other than to pay money) caused by an event beyond its reasonable control, including a failure of a Third-Party Service.

19.7 **Export and sanctions.** You must comply with Australian and other applicable export control and sanctions laws in using the Software.

19.8 **Notices.** Notices must be in writing and sent by email to the address in the Order or, for Knowello, to hello@knowello.com.au. A notice sent by email is received when it is sent, unless the sender receives an automated message that it was not delivered.

19.9 **Entire agreement.** This licence and any Order are the entire agreement between the parties about the Software and replace any earlier understanding about it.

19.10 **Severability.** If any part of this licence is unenforceable, it is read down to the extent needed to make it enforceable, or severed if that is not possible, and the rest of the licence continues.

19.11 **Waiver.** A party does not waive a right by failing or delaying to exercise it. A waiver must be in writing.

19.12 **Relationship.** The parties are independent contractors. This licence does not create a partnership, joint venture, agency or employment relationship.

19.13 **Counterparts and electronic acceptance.** An Order may be signed in counterparts and electronically. Acceptance of this licence through the installer is as binding as a signature.

Contact: Knowello Pty Ltd, hello@knowello.com.au.
