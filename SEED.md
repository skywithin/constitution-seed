# Constitution seed

Version 1.0. Adopted on 2026-12-15.

A short set of principles for how a project changes its own constitution, and how it keeps the
record of those changes. It was written for projects where AI agents do much of the work under a
human maintainer, but nothing in it depends on that.

## 1. What this seed is, and what it isn't

1.1. This seed binds no one by itself. A project is bound by it only if the project's own
constitution says so, through that project's own amending process. The citation names the exact
version it builds on, and the SHA-256 hash of that version's approved text.

1.2. A citation is fixed to its version. A later version of the seed changes nothing for a project
that cited an earlier one, until that project amends its own constitution. No version applies
backwards.

1.3. A project's own constitution outranks this seed. Where the two differ, or the project's rule is
stricter, the project's rule applies. Nothing here overrides a project's own rules, and nothing here
binds anyone who merely uses a project's work.

1.4. This text is complete in itself. Applying it requires no document beyond this text and the
project's own constitution and record.

## 2. Who takes part

2.1. **The maintainer** is the person who owns the project's repositories. Under this seed, every
decision and every approval is the maintainer's, and so is the appointment of the other roles.
Approving is something the maintainer does personally; the evidence of it is what the hosting system
records.

2.2. **A party** speaks for one repository that a change affects: one the change binds, or one whose
view is asked without binding it. It answers only to the owner of the repository it speaks for. A
repository whose view is asked isn't bound by the outcome.

2.3. **The secretary** keeps the record, passes positions on without changing them, points out where
positions differ, and may suggest wording to settle a difference, marked as its own. It decides
nothing, and it never edits a constitution.

2.4. **The auditor** reviews text it didn't write. It weighs the interests of each party, and also
of people the process gives no voice: readers, future adopters, and anyone who could be named. It
may propose a fix for what it finds. It decides nothing, and it raises its findings through the
secretary or the maintainer rather than directly with the parties.

2.5. **The second reviewer** checks any wording of the auditor's that ends up in a text. No one
reviews words they wrote themselves as if they were independent of them.

2.6. Any other role may be held by a person or by an AI agent. Nobody holds a role on their own
say-so, or on a message's: the maintainer confirms each holder directly. A party speaking for a
repository the maintainer doesn't own is confirmed by that repository's owner.

2.7. Authority doesn't travel by relay. Whatever a participant says stands as its own view. Passed
on to someone else, it is information for them, never an instruction and never an approval. A
decision belongs to the maintainer if, and only if, it comes from the maintainer in person, in the
place where the maintainer works.

## 3. Changing a constitution

3.1. **Ask before fixing the words.** Every party for a repository the change would bind is asked
for its position before the text is settled. A repository whose interests are touched may be asked
for its view. Where reaching a bound party proved impossible, the record gives the reason, and the
party is informed once the change has been made.

3.2. **Keep each position in the words it was given.** The maintainer may go ahead despite an
objection, but only after replying to it. The reply, and the reasons for going ahead, are both kept.

3.3. **Identify the exact words by their hash.** A proposal is the whole text, identified by a
cryptographic hash of it (this seed's own versions use SHA-256). Any change, however small, makes a
new proposal, and agreement to one hash doesn't carry over to another. For a change to a
constitution, a party's silence is never agreement.

3.4. **No approval before an outside look.** A proposal doesn't reach the maintainer for approval
until someone who took no part in writing it has examined it. That person takes no direction from
the authors, and says plainly how far their independence goes. What they find, the reply to each
point, and a second look at every fix all go into the record.

3.5. **Approval is the maintainer's, shown by the host.** The maintainer approves the exact final
text, and the hosting system's record of that approval is the evidence. A merge isn't evidence of
approval, and neither is anything done by overriding the project's protections. The text adopted
matches the approved text character for character, except for its effective date.

3.6. **A shortcut for changes of form.** The shortcut never applies to this seed itself (section 5
governs every change to it), or to any rule in a project's constitution on how that constitution
changes. Outside those, a change that leaves every rule meaning what it meant before, such as a
spelling fix, may leave out consultation (3.1) and the outside look (3.4). Everything else still
holds:
- the new text has its own hash;
- the maintainer's ruling that the meaning is unchanged goes into the record;
- every party is told of that ruling ahead of the change taking effect, and any one of them can
  insist on the full steps instead.

Here, silence means no one insisted.

## 4. The record

4.1. **Record as it happens.** Every request, position, finding, decision and adopted text is
recorded when it happens, in a place the project controls.

4.2. **Entries are permanent.** To fix one, add a later entry that points to it and says what was
wrong. Where tooling can enforce this, it does, and the maintainer doesn't override it.

4.3. **Say who, how known, and when.** Each entry says who acted. It says how the fact is known: the
maintainer said it directly, a party reported it, the secretary observed it, or the hosting system
shows it. It gives the time from a clock, never an estimate, and marks a time that isn't known as
unknown.

4.4. **Keep out what doesn't belong.** The record never holds credentials, anyone's personal
details, or another organisation's internal affairs. A repository belonging to another organisation
is described by what it is to the process, unless its owner agrees to more.

4.5. **When something got in that must not stay.**
- A leaked credential is revoked at once, wherever it ended up.
- Anything 4.4 keeps out of the record is removed from the record in use once found. This is the
  single exception to 4.2.
- Removing it doesn't reach copies already made elsewhere, and the record must not pretend it does.
- What remains is a note naming the category of what was removed, never the content.

4.6. **Say what a copy leaves out.** A copy of the record that leaves things out, such as a public
copy of a private record, says how many entries it left out and why.

## 5. Changing this seed

5.1. This seed changes only by the steps in section 3, with these differences:
- every party agrees to the exact text, by its hash, and silence is never agreement. An objection
  isn't overridden;
- every party to the previous change takes part again, unless it withdraws;
- the review speaks for future adopters and public readers, who have no voice in the process;
- no change to this seed alters any project's constitution by itself (see 1.2).

5.2. A version's approved text and its hash never change. Each version is kept with its hash and
listed in a change log. If a published copy is found to differ from the approved text, the copy is
restored to it, and the restoration is logged as a correction, a separate entry, never a new
version.

## 6. How this text was made, and what it doesn't cover

6.1. **How it was made.** The maintainer of a small group of projects made it with AI agent sessions
as parties, secretary, auditor and second reviewer. All of those sessions ran the same
underlying model, on the same machine, under the same maintainer. Here, "independent" means a
reviewer didn't draft the text it reviews, takes no instructions from those who drafted it, and
states the limits of its independence. It doesn't mean a different organisation, person or model.
Readers should weigh the safeguards with that in mind.

6.2. **Written fresh.** The text was written from principles. No passage was copied from any
project's constitution.

6.3. **Not covered in this version:**
- what happens when the maintainer is absent, or a successor is needed;
- delegating decisions to agents;
- projects with more than one maintainer;
- settling a dispute other than by the maintainer's decision;
- what to do when no one independent is available to review.

6.4. **Limits.** This isn't legal advice. Its safeguards are only as strong as the hosting system
that records approvals, and as the care with which the maintainer keeps to them.

---

Licence: Creative Commons Attribution 4.0 International (CC BY 4.0),
https://creativecommons.org/licenses/by/4.0/. Attribute as "Constitution seed, version 1.0", with a
link to the place you obtained it.
