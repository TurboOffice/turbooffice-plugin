---
name: signers
description: "In TurboOffice, who signs and where: add, replace or remove a signer on a draft or on paper out for signatures, add a seller or buyer to a deal, take one off or put one on or off title (a listing or buyer agreement's signers follow the deal), add, move or remove a draft's signing fields, put them back to the form's own, and write on a page or on paper already signed or filed — \"add a signer to the listing agreement\", \"Jordan's signature is on the wrong line\", \"reset the form\", \"add the missed binding date to the signed contract\""
---

Who signs a piece of paper, and where on it.

read_document shows one document of an envelope as it stands: each page's rows, the blanks, the fields already there with who owns each, and any ink, with the ids a change names. Naming a `page` returns its picture with the fields drawn on it. It is the usual first step before adding or moving a field.

act_on_envelope does the work on one envelope:

- `change_signers` adds, replaces or removes a signer. On a draft it runs at once; on paper out for signatures it stages a card.
- `change_fields` adds, moves, removes or re-assigns a draft's signing fields, every change of a request in one call. A field that overlaps another field or a mark on the page still lands, and the answer says by how much. Whether a line is already signed is yours to read from the page.
- `change_fields` also writes on a page itself with `mark`, as a person does with the editor's drawing tools: typed words, a line through words, whiteout, a highlight, an icon. A mark belongs to no field and no signer and prints as part of the paper. The page's picture lists each mark by the id `unmark` takes.
- `reset_layout` puts a draft's fields back to the form's own.
- `signing_order` sets who is asked to sign first.
- `move` puts a signing envelope on another deal, or off its deal.
- `review_and_send` stages the send as a card.
- `remind` stages a reminder to the people who still have to sign paper that is out for signatures, as a card naming who is emailed. A need waiting on its people to fill it out is reminded with act_on_need `remind`.

Paper that is finished (signed and completed here, or filed after it came in) is written on through a draft of it. mark_up makes that draft from the paper's copy on file, a contract or an agreement included; nothing about the paper changes while the draft is worked on. A blank the form fills after signing, such as a Binding Agreement Date the page left empty, is on the draft as an empty field; anything else is a field or a mark you add. act_on_envelope `file_copy` then makes the draft's pages the paper's copy on file: the same paper, with its signers and its place on the deal as they were, the earlier copy kept, and what was written on its trail. Nobody signs and nobody is emailed. It changes no record: when what was written restates a term (a date, a price, a party), say so, and offer the person the ways the record changes, which are theirs to choose or leave: an amendment for signature, or the change recorded now without paper. `unfile_copy` puts the earlier copy back.

A listing or buyer agreement takes its client seats from the deal's sellers or buyers. A person who belongs on that paper is added to the deal with change_parties, and the draft reseats itself. Our agent's seat on a deal's paper is one person. On a draft, `change_signers` with `replace` gives it to another person at the brokerage: they need access to the deal and an active license in the state with the deal's brokerage, and a refusal says which is missing. On paper out for signatures the seat is not handed over: such a person signs in place of the agent seated, in Turbo Office, and the seat is theirs once they have signed. change_parties also takes a seller or buyer off a deal, puts one on or off title, or corrects a name, email or phone; each is a card that says who is emailed and what paper is voided, redrawn or sent again.

The form's roles are the seats by default. A person the form has no line for can still be seated by role, and a field placed for that role gives the seat its line; a seat with no line when the draft is sent is left off. A seat that has already signed is not changed in place: the paper is pulled back and prepared again.

Its tools: act_on_envelope, mark_up, change_parties.
