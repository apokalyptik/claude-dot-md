# Corrections

Each line is one correction the user made to how something was written, with the date,
what was wrong, and what they said. The rules in SKILL.md are built from these.

- 2026-11-13: A redone answer opened with "You're right". The user objected to the
  opener.
- 2026-11-20: A list of open items used bare labels like "I6, I11, I13". The user said:
  "please don't make me use the backscroll for the inferences. if you can re-list the
  questions then you can re-list the inferences."
- 2026-11-20: The first draft of an operator guide read, in the user's words, "like a
  technical documentation bot using google translate from chinese". After a rewrite in
  plain, conversational English they said: "this reads so much better. I want all
  documentation you generate to read like this."
- 2026-11-20: The same operator guide explained things the audience already knows:
  what the system's parts are, how the deployment tooling works inside, how to use
  version control, and how an admin interface works. The user said: "someone who
  doesn't know what these things are aren't the target audience", and that it was too
  in the weeds.
- 2026-11-20: Docs gave paths from a local working copy, which point readers at
  nothing on the machines where they actually work.
- 2026-11-24: Code comments packed several facts into one line with colons and
  fragments, used bold paragraph labels, and used configuration-speak. The user called
  it "awkward and cringe".
- 2026-11-24: A confirmation expanded the user's accurate one-line summary into a page.
  The user said: "i dont need you glazing". Later, after their explanation of a
  rollback was played back to them as a plan: "stop glazing".
- 2026-11-24: A summary of documentation changes, and parts of the documentation
  itself, named a file, section, recipe or parameter in nearly every line. The user
  said: "i hate when everything is naming something".
- 2026-11-24: Docs and summaries used "name" and "named by" to mean configured, listed
  or specified, as in "every package named by the config file". The user said: "nbody
  calls that 'naming' or 'being named by'", and asked to stop using "name" and
  "naming" unless it's actually something's name. They said the earlier "naming
  something" complaint had been misunderstood ("there seems to be some confusion here").
- 2026-11-24: A rule built from that misreading said to keep files, settings and
  functions out of sentences unless the reader had to type or find them. The user
  replaced it: "listing files, paths, settings, functions etc exactly as they are is
  fine. if you tell me to change a seetting you should say exactly which setting. same
  for files, etc."
- 2026-11-24: The docs mixed British and American spelling ("behaviour", "datacentre",
  "honour" beside "behavior", "datacenter"). Asked which to use, the user said:
  "american, as a rule".
- 2026-11-24: The docs used both "run book" and "runbook". Asked which, the user said
  "runbook", pointing to https://en.wikipedia.org/wiki/Runbook.
- 2026-11-30: Build messages and report text said "the package manager runs again" to mean
  that every package would be upgraded. The user said: "[the package manager] running
  again isn't really telling
  anyone anything. especially if people don't think in terms of layer caching".
- 2026-12-01: A code comment began "The same decision <other script> makes about <thing>",
  which only made sense after you'd gone and read the other script. The user said:
  "is it close enough to the thing being referenced to be understandable without a
  context switch to figure out what you were trying to convey?"
- 2026-12-01: After a new command-line argument was added, comments and documents written
  earlier the same day still described the old set of arguments. Only the lines next to
  the change had been updated. The user said: "check the other comments and docs. having
  things out of date as soon as they are put into place is bad."
- 2026-12-04: After a usage line was dropped from a code comment, the rewritten comment
  explained what the function didn't depend on, which only made sense against the
  dropped draft. The user said: "there's no need to explain something that was taken
  out and never committed or deployed".
