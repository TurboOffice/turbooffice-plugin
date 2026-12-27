# TurboOffice plugin

TurboOffice is transaction management for US real estate agents, brokers and their teams. This plugin lets your AI
assistant draft offers, counteroffers, amendments and listing agreements on your state REALTOR® association's forms
(Georgia, North Carolina and Florida), build a CMA where your MLS is connected, and track each deal through closing.
Sending paper for signatures and recording a contract wait for your approval, and signing happens in TurboOffice.

The plugin holds the TurboOffice MCP server (`https://turbooffice.ai/mcp`) and a set of skills. You sign in with your
TurboOffice account through OAuth, on TurboOffice's own sign-in page: Google, your TurboOffice password, or a 6-digit
code emailed to you.

## What the plugin runs, sends and fetches

- It runs nothing on your computer. It has no scripts, hooks or commands.
- Its skills are plain text files in `skills/`. They tell the assistant how to use the TurboOffice tools. The
  TurboOffice server's `load_skill` tool returns the same guides as plain text, and nothing is loaded from any other
  source.
- It connects to one server, `https://turbooffice.ai/mcp`. The assistant sends that server the tool requests it makes
  for you and the files you give it for TurboOffice, and reads the answers.

## Examples

- "What's on my plate across my deals today?"
- "What does my deal at 12 Oak St still need before closing?"
- "Draft an offer for my buyers on 4102 Kingsport Ct at $615,000, closing in 45 days. Leave it as a draft."
- "Add a task on the Oak St deal to order photos, due Friday."

## What the tools can do

The connection acts as you: one agent at one brokerage. It reaches what you can open in TurboOffice and nothing
else. Its tools read your records and change them. Some changes run when the assistant calls the tool. Others wait
as an approval card that says what approving does, and nothing happens until you approve it.

### Read

Deals, offers and their counteroffers, contracts and their dates, filed documents, tasks, appointments, listing
photos, a listing's views and saves on Zillow, Realtor.com, Redfin and Homes.com, CMAs and your own account. For people who run a brokerage: its people and their pay terms.

### Create and change

- At once: tasks, appointments, notes, listing photos, a deal's stage, list price and team, a new listing or buyer
  deal, a sale that closed outside TurboOffice recorded as a closed deal, an ended offer reopened, a file you give
  the assistant filed on a deal, a document's name, and drafts of offers, counteroffers, amendments, agreements and forms with their
  signers and fields. Drafts are written by TurboOffice's own drafter.
- At once, on finished paper: a draft made from a signed or filed paper's copy on file, to write on, and that draft
  filed as the paper's copy on file. The earlier copy is kept and can be put back, nothing is sent, and the deal's
  record does not change.
- At once: a document filed on one of your deals moved to another of your deals. Its open approval cards on the
  first deal close, and both deals' activity says it moved. Paper a deal's record stands on is not moved. Moving it
  back undoes the move.
- At once: blank copies of your forms handed to TurboOffice for a state it has no templates of yours for, as PDFs or
  one zip file. TurboOffice keeps them to make your templates. Nothing goes on a deal or to a client.
- After you approve a card: what a signed paper does to a deal's record (a contract, an amendment, a termination),
  a deal's closing, an offer or contract recorded as signed outside TurboOffice, a correction to recorded terms, a
  change to a contract date, and a change of buyers or sellers. A change of buyers or sellers can void paper they
  were to sign; the card names it.
- At once: the assistant's own reading of a paper, stored so it can point to it later. The deal does not change.
- At once: on paper brought in to be signed, a line recorded as already signed on the paper. Nobody is emailed and
  the paper is unchanged.

### Send

Tools can cause TurboOffice to email people.

- After you approve a card:
  - a draft is sent for signatures, and each signer is emailed;
  - a reminder goes to the people who still have to sign a paper or fill out a form;
  - a deal's clients are emailed that documents are on their deal page;
  - a signed copy of a contract is emailed to everyone on the contract;
  - a CMA report is emailed to a client;
  - a person added to the firm's staff is emailed an invitation;
  - a buyer or seller added to a deal is emailed a link to the deal, and a seller the disclosure's questions;
  - a signer added to paper that is out for signatures, or put in another signer's place, is emailed a signing
    link. Taking a signer off can send the paper on to the signers who were waiting, or finish it, which emails
    its signers the signed copy;
  - paper out for signatures is voided or recalled, and its signers are emailed that it was cancelled;
  - a contract is recorded from signed paper, which voids other paper of ours on the deal that can no longer be
    signed. The signers of that paper are emailed that it was cancelled.
- At once, with no card:
  - preparing a seller's disclosure emails each seller an invitation to fill it out. Starting a listing emails
    nobody;
  - giving a teammate a task emails them once;
  - scheduling a showing notifies the agents on the deal;
  - moving a listing to Listed shows a notice in TurboOffice to its agents and clients. Nobody is emailed;
  - handing TurboOffice your blank forms emails the TurboOffice team that they arrived, and you are emailed when
    your templates are ready.
- A note to the TurboOffice team about something that went wrong is sent only after you have seen it and said yes.

What decides whether an email goes: no tool has a separate switch for email. An email follows from the action the
assistant chooses and the people it names, so the assistant decides this from what you ask: who signs a paper, who a
reminder or a CMA report goes to, which teammate a task is for. A card that sends email names who is emailed before
you approve it. Two settings change later emails and send nothing themselves:

- a deal's client emails. While they are on, TurboOffice emails the deal's clients on its own: copies of signed
  paper, and on a listing the seller's disclosure request. Turning them on is a card; turning them off runs at
  once. A new listing starts with them off. Paper sent for signatures reaches its signers either way;
- a draft's signing order, set at once. It decides who is emailed first when the draft is sent, not who may sign.

Signing is done by you and your clients in TurboOffice. No tool signs for anyone.

### Delete, void or end

- At once:
  - cancel an appointment, end a task, take back a note, take a teammate off a deal's team, remove a signer from a
    draft, stop adding a person to the firm. Each can be put back;
  - decline an approval card. The card closes and nothing on it is done;
  - take a photo off a listing. It comes back only by adding it again;
  - discard a draft that was never sent. It is voided and nobody is told. Discarding our own offer, counteroffer
    or amendment is a card;
  - take off a deal an offer, or a contract's latest amendment, that was recorded from an uploaded paper by mistake.
    The paper is kept and marked voided, an unsent packet prepared for that offer is discarded, and nobody is
    emailed. Handing the file over again puts it back. Where the offer is the deal's contract, it is a card;
  - archive a deal that is not under contract and has nothing out for signatures. Its unsent drafts are voided and its open tasks are
    cancelled. Taking the deal out of the archive does not bring the voided drafts back.
- After you approve a card:
  - void or recall paper that is out for signatures;
  - end an offer, or turn down the other side's counteroffer or amendment;
  - take a buyer or seller off a deal, or remove a signer from paper that is out for signatures. The signing link
    of a signer who is removed or replaced stops working;
  - archive a deal that is under contract or has paper out for signatures. The paper is voided, and the signers of
    paper that was out are told;
  - record that a contract was terminated;
  - take a contract recorded by mistake off a deal;
  - record a contract. Other paper of ours on the deal that can no longer be signed is voided.

### Change access

- At once: put someone from the brokerage on a deal's team, which lets them see the deal, or take them off.
- At once: a link for uploading files to one conversation's thread. Anyone holding the link can upload to that
  thread for an hour with no sign-in.
- At once: a link to a CMA's client report that anyone holding it can open with no sign-in (see Publish).
- After you approve a card: add a person to the firm's staff, which gives them a sign-in. The card can make them an
  admin of the brokerage or team they join: its deals and its people, and for a brokerage its billing and settings.
- After you approve a card: add a buyer or seller to a deal; add or replace a signer on paper that is out for
  signatures; turn on TurboOffice's own emails to a deal's clients (turning them off runs at once).
- After you approve a card: correct a client's email. Where the client has not yet used their account, that changes
  the email they sign in with and their earlier links stop working.
- Your own account: the emails you get, your name, title, city, phone and a license's number change at once. Adding
  a license is a card.
- No tool changes your own sign-in, your sign-in email or the brokerage's details. Billing changes only as Pay
  says.

### Pay

No tool takes a payment or moves money. Commissions, pay terms and earnest money are recorded as terms, and nothing
is paid. One approval can change what a firm is billed: while a firm is on a trial, adding a person to its staff can
add a seat to its plan, which is billed when the trial ends. The card says so before you approve.

### Publish

No tool posts a listing to an MLS or to a public listing site. TurboOffice's pricing agent can publish a CMA's
client report at a link, at once: anyone who holds the link opens the report with no sign-in, and nobody is emailed.
The CMA has one link, and you turn it off under Share in TurboOffice. Emailing a CMA report, which is a card,
publishes the CMA as it stands for everyone it is already shared with.

## Connecting

See https://turbooffice.ai/docs for how to connect your assistant.

## Requirements

A TurboOffice account. You can create one while you connect: enter your email on TurboOffice's sign-in page and it
takes you through signup, then back to the connection.

## Troubleshooting

- The assistant says it is not connected, or a tool asks you to sign in: disconnect TurboOffice in your assistant's
  settings and connect it again.
- A tool says something is not found: the connection reaches only what your own TurboOffice account can open at the
  brokerage you signed in to.
- An approval card does not show a dialog in your assistant: open the card's link and approve it in TurboOffice.
- Anything else: https://turbooffice.ai/docs/support

## Help

- Docs: https://turbooffice.ai/docs
- Support: parker@turbooffice.ai
- Privacy: https://turbooffice.ai/privacy
- Terms: https://turbooffice.ai/terms
