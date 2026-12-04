---
name: writing-docs
description: How to write documentation, runbooks, READMEs, reference chapters, code comments, error messages and summaries of documentation work so they read like a person wrote them. Use whenever you write or edit prose someone else will read, in any project, and whenever the user corrects how something is written, so the correction can be added here.
---

# Writing documentation

These rules come from corrections the user has made over time. They apply in every
project. Decisions that only make sense for one project, like which readers a
particular document is for or where its files live, belong in that project's memory or
CLAUDE.md, not here.

Every rule here serves one test: could someone read this once, at 3am, without having
to unpack anything or scroll back to work out what it meant?

## Write like a person talking to a colleague

Write the way a fluent English speaker would explain something to someone they work
with. Use full sentences, call the reader "you", use contractions, and keep normal word
order.

- Write "This is rare, and there's no script for it", not "Rare. No script does this."
- Write "A backup won't start while another one is still running", not "A backup
  refuses to start while another backup is in progress."
- Say the obvious thing the obvious way: "after each stage", not "before each next
  stage".

Take as many sentences as it needs. Don't pack several facts into one line with
colons, semicolons and fragments. If a sentence has to be unpacked, split it into
two, or into a paragraph.

Use American spelling: "behavior", "color", "recognize", "canceled", "labeled",
"license", "datacenter". Write "runbook" as one word, not "run book".

Use everyday words. Something is "missing", not "no manifest entry references it".
Avoid the vocabulary of the configuration or the code when a plain word says the same
thing.

Say what the reader will see happen, not which internal step runs. A reader who doesn't
think in terms of the system's internals gets nothing from "the step runs again" or "the
job is re-executed". Tell them the outcome and what it means for them.

- Write "the build upgrades every package to the newest version on the mirror", not "the
  install step runs again".
- Write "the report is rebuilt from scratch, so it takes about an hour", not "the cache
  is bypassed".

Only use "name" or "named" when you mean what something is called. Nobody says a
config file "names" a package or that you "name" the items you want. Use the word that
says what's actually happening: listed, set, configured, specified, given, chosen.

- Write "every package the config file lists", not "every package named by the config
  file".
- Write "it does this for each item you give it", not "for each item that you name".
- "The script names each backup after the date" is fine, because that really is the
  backup's name.

## Be exact about files, paths and settings

Mention files, paths, settings, functions and the like exactly as they are, and use as
many as the text needs. When you tell the reader to change, open or check one, say
exactly which one.

- Write "Set `retry_limit` in `/etc/backup/agent.conf` to 5", not "Raise the retry
  limit in the agent's config."
- Write "Restart `backup-agent.service`", not "Restart the backup service."

## No labels

Don't put a bold label in front of paragraphs or list items ("**Why:** ...",
"**Scope:** ..."). Headings are for sections, not for single paragraphs. If a list
needs labels to make sense, it's probably better written as sentences.

## Write for the reader you actually have

Work out who the document is for before writing a sentence, and ask the user if you
can't tell. Then, for every sentence, ask whether that reader needs it to get the
normal outcome. If it explains a mechanism instead of an action or a consequence they'll
run into, cut it.

For people who already know the system, like the people who run it day to day, a
runbook says what to do and when. It
leaves out:

- definitions of things the audience already knows
- how the underlying tools work inside
- how to use general tools like version control ("commit it" is enough)
- how a web interface works, beyond what to click
- disclaimers about what the document doesn't cover

Reference material for maintainers can explain mechanisms, because changing the system
is what that reader is there to do. Even so, it explains what happens and why, rather
than only listing the parts involved.

Procedures and reference stay apart. A runbook is the steps; a reference chapter
explains the system and links to the runbook rather than repeating it.

## Describe what exists

Documentation describes the system as it is today. Don't describe planned changes,
and don't keep legacy material around "for history". When something changes, update
the documents that describe it as part of the same piece of work.

That includes your own drafts. When you revise something that was never released, the
text describes only the final version. Don't explain how it differs from an earlier
draft the reader never saw.

- Write "Sends the report and logs it", not "Sends the report and logs it. It no longer
  needs a file name", when the file name was only ever in a draft nobody else saw.

Check claims against the code before writing them. If you can't verify something,
either leave it out or tell the user plainly which claim is unverified and how they
could check it.

Give paths and commands the way the reader will see them on the machine where they do
the work, not the way they look in a local working copy.

## Structure

- Steps are imperative instructions in the order you do them: "Restart the server",
  not "Server restarted."
- Link text says where the link goes in words ("Rotate an API key"),
  not a file name.
- One-line summaries in a table of contents say what you'd use the thing for, as a
  plain verb phrase ("Keep a dependency on one version"), not a compressed
  description of how it works ("Pins the resolver to a fixed tag"). A column
  headed "Use it to…" helps.
- Follow the conventions of the documents around the new one: their headings, their
  "before you start" sections, how they link to each other.

## Code comments and error messages

The same rules apply. A comment explains why, in full sentences, and takes as many
lines as it needs. An error message says what went wrong and what to do about it, in
words someone can act on without reading the code.

A comment has to make sense where it sits. Start with what the code under it does, and
only then mention related code elsewhere. Don't start with a reference the reader has to
go and look up, like "the same check the importer makes", and don't point at something
the reader can't see from there, like "the image" when no image has been mentioned.

- Write "This works out whether the next run will resend the invoices. It calls
  `should_resend`, the same function the sender uses, so the two can't disagree", not
  "The same decision the sender makes."

## Telling the user what you wrote

The summary of a documentation change follows the same rules as the documentation.
Don't hand the user a list of bolded file and section names. Say what changed for the
reader, in sentences, and give the exact files and sections so the user can find the
change.

When you confirm something the user said, answer in one line and add only what's wrong
or missing. Don't praise the question or play their explanation back to them. When the
user corrects you, act on it without an opener like "You're right".

When you list open questions, findings or unverified claims again, write each one out
in full. Never refer to them by a short label that sends the user back through the
conversation.

## Before you hand it over

Read the text once as the reader would, and check:

- Is any sentence a fragment, or several facts joined with colons and semicolons?
- Is any paragraph or list item wearing a bold label?
- When the text tells the reader to change, open or check something, does it say
  exactly which file, path or setting?
- Does "name" or "named" mean anything other than what something is called?
- Would this reader already know what a sentence explains?
- Is anything described that doesn't exist yet, or no longer exists?
- If you've just changed the code, have you reread every comment, message and document
  you wrote about it, including what you wrote earlier in the same piece of work? Search
  for the old behavior's words, not only the lines next to the change. Text that's out of
  date the day it lands is worse than no text.
- Is every claim checked, or plainly flagged as unchecked?

## Keeping this skill up to date

When the user corrects how something is written, in any project, fold the correction
into the rules above, with an example if one helps. Write the rule and the example so
they'd make sense in any project: leave out the project's names, tools, hosts and
paths, and invent a neutral example if the real one only makes sense in its project.
The same goes for the log. Then
add a line to [corrections.md](corrections.md) with the date, what was wrong, and the
user's own words. If a new correction contradicts an existing rule, ask the user which
one stands rather than keeping both.
