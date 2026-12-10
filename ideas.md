# Session 1 ideas

## Idea 1
- Idea name: Chargeback Intelligence Agent
- Target user: Chargeback analyst at an Indian card-issuing bank or a merchant's bank
- Pain today: For each dispute, analysts read the card network's reason codes, merchant invoices, delivery proof and customer emails by hand, then build a response before a network deadline. Cases can be lost on procedure (wrong reason code, missing evidence, missed deadline) rather than on merit. [verify: how often cases are lost on procedure, and the deadlines for each network]
- What the agent does: Reads the dispute and every evidence document, finds the reason code that applies, checks which evidence that code requires, spots what is missing and requests it from the merchant or customer, then drafts a response with each claim linked to its document. Recommends whether to accept, contest or escalate the case, with its reasoning and a confidence level, and tracks each case's deadline.
- What a human must still decide: Whether to submit, accept or withdraw each case; anything above a set amount; and any case where the agent is unsure or the evidence conflicts
- Data: Made-up card transactions, dispute records, merchant invoices, delivery confirmations and customer emails, plus a simplified, made-up reason-code rulebook (real card network rules are licensed) [verify: which card network documentation is publicly available]

## Idea 2
- Idea name: UPI Dispute Resolution Agent
- Target user: Dispute desk analyst at an Indian bank handling UPI complaints
- Pain today: A complaint such as "money debited, not received" means checking the bank's core records, switch logs and the NPCI status separately, because the transaction's status can be unclear or differ between systems. High volume causes backlogs, and late resolution can mean compensation payments and complaints to the Ombudsman. [verify: RBI's current deadline and compensation rules for UPI failures, and NPCI's dispute process]
- What the agent does: Reads the complaint, decides which systems to query, pulls the transaction's record from each one and lines them up into a timeline, works out what happened (reversed, credited, pending or truly failed), proposes a fix (auto-reversal, request to the other bank, or reply to the customer), drafts the customer reply, and escalates cases where the records disagree.
- What a human must still decide: Approving reversals and requests to the other bank above a set amount; cases where the records disagree or look suspicious; and the final wording of replies on escalated complaints
- Data: Made-up UPI transaction logs from three simulated sources (core banking, switch and an imitation NPCI status feed) with deliberately planted mismatches, plus made-up customer complaints in English, Hindi and Hinglish

## Idea 3
- Idea name: Mule Account Investigation Agent
- Target user: Fraud monitoring analyst at an Indian bank
- Pain today: Transaction monitoring raises many alerts, and many are false alarms. For each one, analysts trace money across accounts, check account age, device and login patterns and related complaints, then write the case up. This is slow, and mule accounts can be emptied quickly. [verify: typical false-alarm rates and RBI or government expectations on mule accounts]
- What the agent does: Takes an alert, traces the money backward and forward across linked accounts, gathers account and device signals, compares the pattern with known mule patterns, ranks the alert by risk with plain-language reasons, and drafts an investigation summary with a map of the money flow. It can recommend action but never acts on an account itself.
- What a human must still decide: Whether to freeze, put a hold on or close an account; whether to report to the authorities; and whether to contact the customer. These carry legal and customer-harm consequences.
- Data: A made-up network of accounts and transactions with planted mule rings, normal look-alike activity, and imitation device and login records. No real customer data. [verify: the competition is likely crowded; check in Step 6]
