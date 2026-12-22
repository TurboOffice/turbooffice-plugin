---
name: deal
description: "In TurboOffice, the deal itself, its clients or its photos: archive a deal or take it out of the archive, move it between stages, under contract too, change a listing's list price, add, reorder, caption or download a listing's photos or pick its cover, close a deal (one whose contract was signed outside the app too) or correct a closed deal's price, day or commission, move a contract's closing date, share uploaded files with the clients, correct a seller's or buyer's name, email or phone, add someone from the brokerage to the deal's team or take them off it — \"add Jed to the Brooks deal\", \"archive the old Kaden deal\", \"send the inspection to the sellers for their records\", \"Kaden's email is wrong, it's kaden@gmail.com\", \"we're live, mark it listed\", \"drop the list price to 425\", \"it closed Oct 7 at 262k\", and a sale that already closed off the platform, recorded so it counts in the agent's closed numbers — \"add my closing on 4 Elm St from March, 412k, 3%\""
---

The deal itself: its stage, team, clients, list price, dates, close and photos.

act_on_deal acts on one deal. Each action's own line says what it does, whether it runs at once or stages a card, and who is told. Which one fits:

- A listing off the market with its listing agreement still in force is `withdraw`, and `reinstate` lists it again; a listing that is over is `archive`.
- A sale that closed is `close`, which also corrects a close already on record; `close_commission` changes the commission alone.
- `contract_date` is for a date on the contract that the parties moved without papering it. A date the record got wrong is a correction, and a move the parties still have to sign is an amendment; both are the contract skill's.
- A deal created from paper starts with the emails Turbo Office sends its clients on its own turned off, and `contact_clients` turns them on.
- A teammate's user id comes from find_teammates.
- Pricing, commission and the agreement's period are the agreement-terms skill.

Which deal is meant is the person's to say. search_deals finds it by address or client, and "the old one" or "the one with the wrong email" is read against what get_deal shows. A recorded contract puts its deal under contract with its terms and dates, and from then the stage follows the contract: a termination ends it (the contract skill). A deal with no contract recorded is moved under contract, and back, with `stage` (`LISTING_IN_DD` or `BUYER_IN_DD`). Back clears its closing and due diligence dates, and the answer names them. Moved under contract, the answer says the deal then needs its executed contract and closing date, and the route-document skill records the signed contract when the person has it.

change_parties `contact` corrects a seller's or buyer's details on every deal they are on, as a card. An email the client already signs in with is changed by support, and the refusal says where to reach them.

record_closed_deal records a sale that closed outside Turbo Office as a new deal, already closed, from the price, day and commission the person stated; one they did not give is worth asking for. A sale on a deal the person already has is that deal's `close`.

A listing's photos are its gallery: the cover first, then the rest in the agent's order. list_photos reads it. act_on_photos adds images from a thread (attach_file), removes one, reorders them, picks the cover, writes a caption or gives download links, each at once. A photo of a document is a file to read and not a gallery photo, and nothing here edits a photo.

Its tools: act_on_deal, change_parties, record_closed_deal.
