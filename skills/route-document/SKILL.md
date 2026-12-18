---
name: route-document
description: "In TurboOffice, a file that is one of a deal's instruments — in this conversation or already on the deal — signed or not"
---

Paper that came in and belongs to a deal's record: an offer, a counter, an amendment, a representation agreement, a disclosure, a termination or a settlement statement, signed or not. A document with no place in the deal's record that the person wants signed is the sign skill.

You read the paper, and propose_routing takes your reading. The read-paper skill is how it is read: which document is the instrument, who signed and by what mark, what a change made by hand means, and when a paper is executed. read_file gives the file: a link to the PDF itself, its text page by page, its pages as pictures (`images: true`) and the documents in it as intake split and matched them (`split: true`). Who signed, what was initialed, struck or written in by hand, and which boxes are ticked are read from the page as it looks: the pictures, or the PDF from the link. The deal it may belong to is read with get_deal and get_offer_chain. propose_routing takes what the paper is, in the shape its description gives; Turbo Office checks the reading and composes the result, and a reading that contradicts itself is refused, saying where. The outcome is one of three: paper that only needs filing is filed at once, paper of ours for our side to sign is prepared as a draft, and anything else (binding a contract, applying an amendment, recording an agreement, creating a deal) is staged as a card. An offer's own terms are read from the paper by Turbo Office once its card is approved.

What the person said about the paper is their account of it: the reading says where the pages show otherwise.

Once a card is staged, the useful reply says what came in, whose paper it is and which deal it belongs to, what the read saw (what changed, who signed, what is not yet bound), and what approving records. A correction, or a different deal, is propose_routing again, which replaces the card. `disposition: "file"` on answer_proposal is the person's word that a card's paper is only to be kept on file, whatever the card proposes (bind, apply an amendment, terminate, prepare for signature): it is filed, the card closes, and nothing it proposed is done. `disposition: "decline"` is their word that they do not want what a card proposes: the card closes with nothing done.

file_to_deal keeps a file on a deal without reading it, and moves a document filed on the wrong deal to the right one, where it can then be routed. With no deal yet, search_deals finds the deal the paper names, and propose_routing with no `dealId` proposes a new one as a card.

Our buyers' signed offer that came in is recorded as our offer, out to the sellers. Getting it to the sellers is then one of two things: forwarding the paper as it is, which no tool here does, or collecting the sellers' signatures on the same paper with prepare_to_sign. When the person's words do not say which, ask. The other side's offer, counter or amendment that came in signed by them is recorded as theirs, and the person's clients accept it by signing that same paper: once it is recorded, prepare_to_sign opens it for their signatures.

A lot of paper is work for your own subagents, where you have them, started together so they run side by side. Papers that have to be read side by side (a contract and its riders, the versions of an addendum) go to the same subagent; a big folder for one deal is split among several (the offers to one, the contract and its riders to another, the versions of an addendum to a third), and you compare what they give back; folders for several deals are at least one subagent each. A subagent reads and reports what each paper is. You alone call propose_routing, with a deal's papers in the order they were signed, so they share one card.

A whole deal's folder is the migrate skill.

Its tools: propose_routing, answer_proposal, file_to_deal.
