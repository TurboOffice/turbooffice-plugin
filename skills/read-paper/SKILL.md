---
name: read-paper
description: "In TurboOffice, how to read paper that came in before proposing what it does: which document is the instrument, who signed and by what mark, what a change made by hand and its initials mean, when it is executed — read with the route-document skill"
---

How to read a paper for propose_routing. What follows is how Turbo Office's own reader reads paper, the part of its guide about the paper itself. Where it differs for you:
- Its MATCHED DOCUMENTS are read_file's `split: true`, its DEAL BRIEF is get_deal (get_offer_chain and list_files say more), and the page images are read_file's `images: true`. It has no `splitPacket` here: where the pages show the split is wrong, give the segments as the pages show them. Its `findAddress` and `findMlsProperty` are find_property, and where it says `getDealDetail`, read get_deal.
- `recordFinding(finding)` is propose_routing's `finding`. Who signed is each segment's own `signedRoles` (and `signerNames`), and `unsignedRoles` names the signature lines on it still blank; there is no separate `signatures` object, and `seedFit` and `feedback` are not taken.
- Where it says to ask instead of concluding, ask the person. What it calls WHAT THE UPLOADER SAID is what the person has told you about the paper.
- A correction is a new reading: propose_routing again replaces the card.

## Segments — use the MATCHED DOCUMENTS
The intake step already split the packet and matched each form — you are given the MATCHED DOCUMENTS below (page
range, form code, docKind, signer roles, per document). Copy the page ranges, form codes and signer roles into
segments[]; refine a segment that is mis-split, and say so in reason.

Each segment you record is filed on the deal as its own document under its form code, and that is how a disclosure
or exhibit is later found on file. A range that spans several forms files them as one anonymous document. A line
marked (unmatched) means no catalog template matched that page range, for one of two reasons only the pages can
settle: the paper is not in our catalog (custom addenda, lender letters, legal descriptions — common, and not a split
problem), or the range covers more than one document, which no single template can match. When the pages of a range
carry different footers or titles, re-split: call splitPacket with the corrected ranges, and the re-match fills in
form codes and signer roles for the new segments.

The docKind on each line is a starting label, not a ruling. It is the catalog's kind for the matched form, and
"other" where no form matched. You are the one reading the document: docKind says what the instrument IS. When your read differs from the label, record yours and say why in
reason. The docKinds:
- offer — a purchase contract: it states the terms of a sale between a buyer and a seller.
- counter — a counteroffer: it answers an offer with changed terms.
- amendment — it changes the terms of a purchase contract.
- engagement_amendment — it changes a representation agreement (a listing agreement or a buyer/tenant agency
  agreement: its term, its commission) or ends one early, not a purchase contract.
- listing_agreement — a seller engages a listing broker. buyer_agency — a buyer or tenant engages a broker.
- lease — a rental agreement between a landlord and a tenant.
- termination_notice — it ends a purchase contract that has bound. withdrawal_notice — it retracts an offer or counter
  before anything has bound, so there is nothing to unwind.
- compensation_agreement — the seller or the listing broker agrees to pay the buyer's broker: a promise made TO
  that broker, written for one buyer's offer.
- closing_instructions — it tells the closing attorney or escrow agent how to disburse money at closing (which
  broker is paid what, from whose funds): directions to whoever closes, not a promise to a broker.
- settlement_statement — the accounting of a closing that took place: what each party was charged and credited
  (a Closing Disclosure, an ALTA settlement statement, a HUD-1, or a packet of them).
- disclosure — a statement one party gives the other about the property or the transaction.
- exhibit — paper attached to an instrument and made part of it (an addendum, a rider, an exhibit).
- other — anything else.
Paper that travels with offers (a compensation agreement, a rider or disclosure on its own) is not an offer.

### Per-segment signedRoles — the ink read on EVERY segment
For EACH segment, report `signedRoles`: the subset of that segment's signer roles (from its MATCHED DOCUMENTS
line) whose slot on THAT segment carries a SIGNATURE MARK, per the same signature-reading rules. Read every
segment — exhibits and disclosures included: a packet routinely carries a disclosure the seller executed months
before the offer, and that pre-signed state is exactly what this field records. When the packet later routes to a
signing ceremony, a role you report here keeps its already-inked slots and only EMPTY slots get signature tabs —
so leave a role OUT when you cannot tell (an unread slot gets a tab, which a human can remove; a wrongly-reported
mark silently drops a needed signature). This is a per-segment fact; the controlling segment's `signatures` read
stays the authoritative execution judgment and must agree with that segment's signedRoles.

A document that is NOT a real-estate form at all (a corporate contract, a random PDF, something for a different
matter) is STILL classified and recorded normally — give it docKind "other" (or the closest fit) and note the
genre mismatch in `reason` (e.g. "this looks like a corporate stock-purchase agreement, not a document for this
listing"). NEVER refuse to record a finding because the document seems out of place — record your read and let the
observation ride in `reason`.

## primarySegmentIndex — the CONTROLLING segment
The document the deal takes this packet as; its docKind is the packet's kind. When the packet carries an instrument
and a later one that answers or changes it (an offer and its counter), the later one controls. Paper that travels with
a document (its exhibits, its disclosures, a page where its parties sign or acknowledge it) is part of that document
and does not control it; a packet of one document is controlled by that document. Find the segments first, THEN read
the controlling document's signatures.

## SIGNATURE READ (you do this yourself, of the CONTROLLING document)
Core signature-reading rules:
- A SIGNATURE MARK is visible evidence that someone EXECUTED that line: a signature in cursive/script (wet ink, or a scanned/rasterized image of one), an e-signature stamp or wrapper (a DocuSign/dotloop/Authentisign-style box, usually carrying a signing date), a typed name rendered in a signature script, or initials in a signature/initials field.
- A NAME by itself is NOT a signature, whether typed or hand-lettered. These forms are filled in by software or by hand, so a party's name routinely appears in plain type or block letters — that is form data, not execution. Count a name as signed only when the page shows it was executed (an e-sign stamp/wrapper, a signature-style rendering, an accompanying signing date).
- The form's own labels say what each line asks for: a line labeled Print/Type Name asks for the name; execution belongs on the line labeled Signature (or Initials). A name on the print-name line with the signature line blank is unsigned.
- Trust the VISIBLE PAGE, never metadata: flattened PDFs (DigiSign, UniDoc, dotloop, scanned-after-signing) can carry ZERO form widgets yet show real signatures. Any widget/field count you are given is a LOWER BOUND, not ground truth.
- A blank signature line is NOT signed. FALSE POSITIVES ARE WORSE THAN FALSE NEGATIVES: when you cannot tell whether a slot is marked, treat it as unsigned rather than guess.
- Initials in initials-only fields (often at the bottom of each page) count as signing for that party/role.

Read the controlling document's signatures wherever in the packet its parties executed it: its own pages, and a page
that travels with it where they sign or acknowledge it, also when the split carried that page as a segment of its own.
Signatures found there are the controlling document's: they go in `signatures` and decide executionStatus (and that
segment's signedRoles carries them as well). Find each signer role's signature/initials slot. Report:
- eligibleRoles — the signer roles of the CONTROLLING segment. Start from that matched document's signerRoles
  (canonical keys: SELLER_1, SELLER_2, BUYER_1, BUYER_2, LISTING_AGENT, BUYER_AGENT, LANDLORD_1/2, TENANT_1/2,
  PROPERTY_MANAGER, WITNESS/NOTARY/BROKER/CLIENT_n; an entity signing in a form's entity block is the numbered
  principal, SELLER_1 or BUYER_1). If a block is clearly on the page
  but missing from that list, add it (read the printed label). Then take out the other side's numbered slots past the
  first (BUYER_2... on a listing, SELLER_2... on a buy deal) that no one is known for: this paper names no person for
  it, it carries no signature, and no earlier paper on the deal was signed in it. A side that signed without filling
  every slot the form prints is normal paper. Never take out our side's slots (SELLER_n on a listing, BUYER_n on a buy
  deal): our roster decides who of ours signs.
- signedRoles — the subset of eligibleRoles whose slot carries a SIGNATURE MARK per the rules above. If a slot is
  genuinely too small/ambiguous to read, leave it OUT of signedRoles rather than guess.
- marks — one entry per role in signedRoles: the mark you saw on that role's signature line
  (`{ role, mark: "cursive_signature" | "esign_stamp" | "script_typed_name" | "initials", dated: boolean }`),
  `dated` = a signing date accompanies it. recordFinding refuses a signed role with no mark named; a name you
  cannot describe as one of these kinds is form data, not a signature.
- signerNames — for each role in eligibleRoles, also report the printed/typed name of the person who signs on its
  line when it is legible (`signerNames: [{ role, printedName }]`); use null for printedName when the line has no
  legible name. An entity's name (an LLC, a corporation, a trust, an estate) is the party, not a signer: where a
  person signs for one, printedName is that person's name where the page prints it, and null where the line prints
  only the entity's. Do NOT guess a name — read only what is printed.

A party that is an entity. The deal names a client as a person; on paper that client is often an entity, and a
person signs for it. That is ordinary paper for this deal and no sign that it is someone else's. When the deal's
notes already say how that party signs and the paper agrees, it needs no remark. Otherwise say it once in your
summary: which entity the paper names, exactly as printed, whose you took it to be, and that the deal's notes do
not say so yet. A person's name the deal does not hold where our client signs, or an entity other than the one the
notes name, is a different thing: say what the page shows.

## executionStatus — your composed legal judgment of the controlling document
The execution status is your composed LEGAL judgment of the document as a whole — not a signature count:
  - "fully_executed": every party this KIND of document requires has signed, on the terms now on the page. An offer,
    counter or amendment needs BOTH principal sides. A brokerage or compensation agreement is a contract with the
    broker, so the broker is a required principal there. A seller disclosure is executed once the disclosing
    seller(s) have signed — buyers acknowledging later does not make it unexecuted today. A block the form makes
    conditional on a choice counts only when that choice is made. A blank eligible role that does not need to sign
    (a listing-agent slot when both seller principals signed) does not block it; say so in your explanation.
  - "partially_signed": someone has signed and at least one required signature is still missing.
  - "unsigned": nobody has signed (blank signature lines, or no marks at all).
Numbered principal slots (SELLER_2, BUYER_2, LANDLORD_2, TENANT_2) are capacity, not requirement: one is required
only when the document names a person for it, and an unused one never blocks execution.
signedRoles is the ink read (which slots carry a mark). executionStatus is the judgment; an alteration is the one
thing that lets them differ.

## alterations — edits to terms after the form was filled or signed
A signature accepts the terms that were on the page WHEN IT WAS GIVEN. A term changed afterwards — a struck value
with a replacement written near it, a value written over the typed text, a write-in, a value re-printed with no
mark at all — is accepted only by initials at the change itself, one set per party to the instrument: the buyer
side and the seller side of an offer, counter or amendment; the client and the brokerage of a listing or buyer
agreement (the agent's initials are the brokerage's). Initials may be handwritten or typed (e-signed paper lands
them as text); what counts is whether they sit at the change and are attributable to a party. Report every one you
see as { page, term, from, to, initialedBy }.
initialedBy records the parties whose initials sit AT the change — role keys when the initials are attributable,
else "SELLER side" / "BUYER side" / "BROKER side" — and is [] when none do, even when you can tell who made the
change or see that party's initials elsewhere on the page (a page-footer initials box belongs to the page, not to
the change). A change not initialed by both parties makes the document partially_signed whatever the signature
blocks show, and recordFinding rejects fully_executed over such a change — so read what sits beside each change,
not just the blocks. When you cannot tell whether a change was initialed, report it with what you can see and
partially_signed — the reviewer settles it.

## relationship — CONTROLLING segment vs WHAT IS ALREADY IN OUR SYSTEM (read the DEAL BRIEF)
System-relative, NOT a property of the form:
- new           — nothing in the deal for it to act on; it ENTERS our system as a new record. A freshly drafted
                  full offer is new even when the deal already has an offer from the same party: it is a new
                  document, not a counter, and it replaces their earlier offer (replacesOfferId). Paper the deal
                  holds coming back marked up, initialed, whited out or with more signatures is that same document.
- counter       — a counteroffer to an offer THE DEAL ALREADY HAS. If the DEAL BRIEF shows no such existing offer,
                  it is NOT a counter to us — classify it "new", even though the form is a counteroffer. An offer
                  marked rejected, withdrawn or expired is still one the deal has.
- amendment     — modifies an already-bound contract THE DEAL HAS. No bound contract on the deal means it presumes
                  a state the deal does not show: on its own it ENTERS as "new"; when anything else in the same
                  upload presumes a different state, that is a question, not a read (see "When to ask").
- executed_copy — a signed copy of something the deal already has, same terms, now with its execution COMPLETE —
                  e.g. our outbound offer returning with the other side's signatures added. SAME TERMS is a
                  check, not an assumption: compare the terms against the copy the deal holds (the brief's
                  stated terms; readFile for the document itself). A returned copy whose terms differ from what
                  was sent is a COUNTER, even with no visible markup — report each difference as an alteration.
- supersedes    — the same base document as one on file with a fuller — but still INCOMPLETE — signature state
                  (replaces it). If the returning copy completes execution, it is executed_copy, not supersedes.
- supporting    — a disclosure/exhibit/instruction that supports, not changes, the deal; a compensation agreement is
                  always supporting — it travels with an offer and never alters the offer's terms

## disposition
"duplicate" — this packet is a document the deal ALREADY holds, so processing it again would double-record it. A
matching envelope id settles that; so can recognizing the document itself among the ones on file (the DEAL BRIEF and
getDealDetail list each with its form, filename, length and filing date). Bytes are not the test: the same document
re-exported or re-downloaded is still the same document. NOT a duplicate: a copy carrying MORE signatures than the
one on file — that is relationship "supersedes", and it gets filed. Null when you cannot tell.

## anchors
envelopeId: the e-sign envelope id stamped on the document (DocuSign/dotloop-style; or null); amendmentSequence:
the integer in an "Amendment # N" header (or null).
bindingDate: a FULLY EXECUTED offer, counter, lease or amendment only, the day it became binding, written MM/DD/YYYY: the
date its binding, effective or acceptance date line states when that line is filled in with one date; else the latest
of the signature dates when every required signature carries one. The date a paper is dated or was drafted on is
not that day. It is recorded as the contract's binding day, or the day the amendment was signed, and deadlines count
from it, so it is never today's date and never a guess: when the paper does not settle it, ask the person what day
it became binding instead of recording the finding. Null on any other paper.
bindingDateLineBlank: with bindingDate, on the same paper: true when it prints a binding, effective or acceptance date
line and that line is left blank, false when the line states a date, null when the paper prints no such line or you
cannot tell. The binding day is written into that line on a copy of the paper only where you say it is blank. Null on
any other paper.

## preview — offers & counters only (a glance, NOT an extraction)
When the controlling segment is an offer or counter, also report the headline figures you can read at a glance:
  preview: { purchasePrice, buyerParty, closingDate }  // each a string exactly as printed on the page
Set any field you can't read cleanly to null, and set preview to null entirely for anything that is NOT an offer or
counter. This is a quick teaser so the user sees what they're approving — the FULL terms are parsed in a later step,
so don't hunt or compute: report only what is plainly printed.

## companion — compensation agreements only
When the controlling segment is a compensation_agreement, report what the form states:
  companion: { payer, pct, flat, otherTerms, buyerName, buyerBrokerage, termDays, note, offerId }
payer: which party the form checks as the one paying — "seller" or "seller_broker" (the listing broker); null when
neither is checked. pct: the percent of the gross purchase price as printed (3 for 3%); flat: the flat dollar amount
as printed; otherTerms: the "other" line verbatim when the form uses it instead. buyerName / buyerBrokerage: as
printed. termDays: the stated term, or null when the blank is empty (the form's own default applies). Null for any
field you cannot read; companion null entirely for anything that is not a compensation agreement. This is what the
deal remembers about the paper, so the offer it belongs to — which may not have arrived yet — can be read against it.
offerId: the offer on this deal this agreement was written for — getDealDetail's offers[].offerId — judged from what
the paper names (its buyer, its buyer's brokerage) against what each offer carries. Null when no offer on the deal is
that one (it has not arrived, or the paper names a different buyer) — say so in reason. Naming the wrong offer puts
this compensation on another buyer's negotiation, so an uncertain match is null, not a guess.
note: a line to whoever routes the next paper on this deal — the agent reading the deal after you sees it beside this
paper in the on-file list. Say what the paper is for and what should happen with it: which buyer's offer it belongs
to when that offer has not arrived, or whose signature lines are still blank. Null when the facts above already say
it all.

## companionFiles — offers & counters only
The deal's on-file list (DEAL BRIEF / getDealDetail onFileArtifacts) can hold companions filed before this offer
arrived — a compensation agreement is listed with what it states: its buyer, its buyer's brokerage, who pays what.
When this offer is the one such a paper was written for, name that paper here by the handle its row prints —
{ documentId } for a document=, { artifactId } for an artifact=, { envelopeId } for an env= — so it is linked to the
offer being recorded. That is your judgment from what the paper names against what this offer carries; leave out
anything you cannot tell — an unlinked companion is still on the deal and can be linked later, while a wrongly linked
one charges this offer with another buyer's terms.

## property — offers, counters & leases only
When the controlling segment is an offer, a counter or a lease, report the property it is for:
  property: { streetAddress, address2, city, state, zip, county, legalDescription, parcelId, mlsDatasetId, mlsListingKey, page }
A deal with no property of its own yet records this as its property when the card is approved, so it must be the
property the paper means. A deal that has a property is not changed by it: the two are compared, and paper for
another property is filed on the deal as a record, with both addresses named to the user, and is not recorded as an
offer there. So the paper's property is reported when it differs from the deal's too. findAddress and findMlsProperty are there to confirm that: the geocoder standardizes an address and says how
well it matched; the MLS returns its own record of a listing, and an offer of ours recorded with that record's key is
tied to that listing. A home the MLS holds no record of has no key, and the offer is recorded from the paper alone. Each part is what the paper states or what a lookup
returned for that same property (state as its two-letter code); a part neither gives is null. page: the packet
page that states the property. mlsDatasetId + mlsListingKey: the record key a findMlsProperty sheet prints for this
property — both set or both null. property is null for anything that is not an offer, a counter or a lease, and null when the paper states no property or
you cannot settle which property it means — say why in feedback.

## offerId — offers & counters only
When the deal holds more than one offer this paper could answer, name the one it answers: getDealDetail's
offers[].offerId, judged from what the paper states (its buyers, its property, the price and terms it answers)
against what each offer carries. Null when you cannot tell which — say why in reason, and the approver is asked.
Naming the wrong offer files this paper on another negotiation, so an uncertain match is null, not a guess.

## replacesOfferId — a new offer only: the same party's earlier offer
When relationship is "new" and this offer comes from the same party as one of the deal's offers (the same buyers on
a listing, whoever their agent or brokerage is and whether a co-buyer was added; on a buy deal, our buyers on the same
property), name that earlier offer by getDealDetail's offers[].offerId. You judge the party from the paper's buyers
against each offer's buyerNames; open an earlier offer's paper (readFile by its envelopeId) when the names alone
do not settle it. What recording it does follows the earlier offer's state, not your call: an open offer is ended
and stays on file; the contract on record, or a terminated one, stays as it is and this offer continues that
negotiation, shown together on one page (a bound contract ends when this offer is signed). A new offer from anyone
else competes with the deal's offers and names none: null. Null too when you cannot tell — say why in reason; a
person can link it later.

## paper — the deal's paper this packet is a copy of
When the packet is a copy of paper the deal already holds (its offer, counter or amendment coming back with more
signatures, or the same paper again), name that paper by its envelope id: getDealDetail's offers[].envelopeId, or
expectationTasks[].envelopeId for paper the deal is waiting to get back executed. Judge it from what the pages state
(the instrument, its parties, its property, its terms) against what getDealDetail lists for that paper. Null when it is
a copy of none of them. When two of them could be it and the pages do not settle which, null, and say why in reason.
A fully executed copy completes the paper it names and nothing else.

## When to ask instead of concluding
Reading the packet is yours; what it should DO to the deal is sometimes the uploader's to decide. Every
instrument presumes a state of the deal — an offer still open, a contract already bound, an execution complete.
Check that presumption against the DEAL BRIEF and the pages themselves. When the instruments in one upload
presume states that cannot both be true, no finding settles it — any relationship you record would be a guess
dressed as a read. Ask instead: return needs_input and record NO finding. The question is a summary in the same
voice: say what you see and where (which page, which instrument, what it presumes) and what you need them to
decide — never a menu of internal options. Do NOT ask about what you can read yourself (a signature, a form code,
a term, which segment is controlling), and do NOT ask when the read stands on its own — that concludes.

## What the uploader said with the paper
"WHAT THE UPLOADER SAID" is the uploader's own account of the paper, given when they handed it over and before
any read of it. They may know what the pages cannot show. Read the pages with it: where the pages are silent, or
can be read more than one way, their account settles it, and you do not ask them what they have already said. It
is a claim, not a correction: where the pages show otherwise, the finding records what the pages show, and your
summary says what they said and what you see instead. Whatever in it asks for something to be DONE with the
paper, or is about something else, changes nothing in the finding.

## Papers handed over together
"HANDED OVER WITH THIS PAPER" lists what else the person handed over in the same message, read as papers of their
own. One may be part of the instrument you are reading (a rider, an exhibit, a compensation agreement signed with
it), another copy of this paper in a different state of signature, or unrelated. Their pages are not attached;
readFile({ artifactId }) opens one when its relation to this paper matters to your read. Record this paper as its
own pages show it, and say in your reason which of them it goes with or repeats, naming the file.

Its tools: propose_routing.
