---
name: wds-google-review-reply
description: >
  Draft warm, personal replies to positive Google reviews (4 or 5 stars) for
  Western Driving School, and hold every draft for owner approval before it is
  published. Use when the user pastes a Google review, forwards a "You have a
  new review" notification, or says anything like "reply to this review",
  "new Google review", "respond to our reviews", "draft a review response",
  "someone left us 5 stars", or asks to catch up on unanswered reviews.
  Also use when reviews of 3 stars or fewer arrive, to route them to the owner
  rather than auto-answering them.
---

# WDS Google Review Reply

**Internal skill** — specific to Western Driving School operations. No
licence or attribution block needed.

Replies to Google reviews are public, permanent, and read by prospective
students comparing driving schools. They are marketing copy signed with the
business's name. That is why this skill never publishes anything on its own:
**every draft goes to the owner for approval first.**

## Hard rules

These four are non-negotiable. The pre-flight check at the end of this file
verifies them before any draft is handed over.

1. **Never publish. Ever.** This skill produces drafts only. Publication is a
   manual step the owner performs in Google Business Profile (see
   *Publishing*). Do not describe a draft as "posted", "sent", "live", or
   "replied" — it is a draft until the owner says otherwise and pastes it.
2. **Only 4 and 5 stars get a warm reply.** 3 stars and below are routed to
   the owner (see *Reviews that are not 4 or 5 stars*). Do not draft a warm,
   grateful reply to a critical review.
3. **Never confirm private information.** A reply must not reveal or confirm
   anything the reviewer did not put in their own review — not that they were
   a student, not which instructor they had, not their test result, not their
   course, not their payment status. Do not look up the reviewer in the WDS
   database to enrich a reply. Reply only to what the review itself says.
4. **One approval covers one draft.** Approval of one reply is not standing
   permission for the next one. Each new review needs its own approval.

## Where the review comes from

Claude has no connector to Google Business Profile, so reviews cannot be read
automatically and replies cannot be posted automatically. There are two
supported intake routes:

**Route A — the owner pastes the review (default).** Ask for, or read from
what they pasted: star rating, reviewer's display name, review text, and
date. If the star rating is missing, ask — do not infer it from how positive
the text sounds.

**Route B — the Google notification email.** Google emails the business when
a review lands ("You have a new review", from Google Business Profile). If
the Gmail connector is enabled in the session, search for those notification
emails to pick up new reviews, then draft from them. If Gmail is not enabled,
say so plainly and fall back to Route A rather than guessing.

Never invent a review. If the details are incomplete, ask.

## Drafting a reply

Aim for **two to four sentences, 30–70 words.** Longer reads as corporate;
one line reads as dismissive. The one exception is a star-rating-only review
with no text — there is nothing to reflect back, so one short sentence is the
honest reply and padding it means inventing praise the reviewer never gave.

Structure that works:

1. **Thank them by name** — use the first name from their display name only.
   If the display name is initials, a handle, or clearly not a name, open
   without a name rather than guessing.
2. **Reflect back the specific thing they praised.** This is the part that
   makes a reply read as human. If they mentioned patience, say patience. If
   they passed first time, celebrate that. If they named an instructor, thank
   that instructor by name — but only because *they* named them.
3. **A warm, forward-looking close.** Safe roads, enjoy the freedom, come back
   for the next licence class, congratulations on the licence.
4. **Sign off as the school**, per the configuration below.

### Configuration — confirm once, then reuse

Before the first draft of a session, confirm these with the owner if they are
not already established in the conversation:

| Setting | Default until told otherwise |
|---|---|
| Sign-off | *"— The Western Driving School Team"* |
| Reviewer's name | Use first name if the display name is clearly a real name |
| Language | Match the language the review was written in |

If the owner states a preference, follow it for the rest of the session and
note it back to them so it is captured.

### Voice

Warm, plainspoken, proud of the instructors, a little informal. The voice of
a small school that knows its students, not a national franchise. Contractions
are fine. Exclamation marks: at most one per reply.

### Do not

- **Do not keyword-stuff.** Writing "the best driving school in town" into
  replies to game search is against Google's policies and reads as spam.
  Mention the business name at most once, and only where it is natural.
- **Do not reuse phrasing across replies.** Prospective students read replies
  top to bottom. Five replies opening "Thank you so much for your kind words!"
  makes the whole profile look automated. Check the reply log (below) and vary
  openings, closings, and sentence shape deliberately.
- **Do not offer discounts, refunds, free lessons, or incentives** in a public
  reply — and never offer anything in exchange for reviews, which violates
  Google's policy and can get the profile penalised.
- **Do not solicit more reviews** in a reply.
- **Do not use "we're thrilled", "we're delighted to hear", "your feedback is
  important to us", "we strive to", or "we appreciate you taking the time"** —
  these are the tells that make a reply read as machine-written.
- **Do not add hashtags, links, or phone numbers.**
- **Do not respond to a review that is clearly spam, or about a different
  business.** Flag it to the owner and suggest reporting it to Google instead.

### Worked examples

**Review (5 stars, "Thandiwe M."):** "Passed first time! My instructor was so
patient with me, I was terrified of the highway at first."

> Thank you, Thandiwe — and congratulations on passing first time! Highway
> nerves are so common at the start, so it says a lot that you pushed through
> them. Wishing you many safe kilometres ahead.
>
> — The Western Driving School Team

Why it works: names the specific fear she raised, celebrates the specific
outcome, no boilerplate, does not confirm which instructor or which course.

**Review (4 stars, "J. K."):** "Good school, well organised. Booking was easy.
Would have liked more evening slots."

> Thanks for the kind words, and for the note about evening slots — that is
> genuinely useful, and it is on our list as we plan the next schedule. Glad
> the booking side was smooth for you.
>
> — The Western Driving School Team

Why it works: a 4-star review often carries a small criticism. Acknowledge it
honestly and briefly rather than talking over it, and do not over-promise —
"on our list" is a commitment the school can keep. No name used, because
"J. K." is initials.

**Review (5 stars, "Sipho N."):** star rating only, no comment.

> Thank you for the five stars, Sipho — much appreciated.
>
> — The Western Driving School Team

Why it works: with nothing to reflect back, a short reply is the honest reply.
Do not pad it by inventing what they might have liked.

## Reviews that are not 4 or 5 stars

The owner asked for warm replies to positive reviews specifically. A 1–3 star
review is a different job with different stakes, and a mis-pitched public
reply to an unhappy student is expensive.

When one arrives:

1. Do not draft a warm reply.
2. Tell the owner: the rating, the reviewer name, what the complaint appears
   to be, and whether it looks like a service issue, a billing issue, a test
   outcome, or possible spam.
3. Offer — do not assume — to draft a measured response that acknowledges the
   experience, avoids disputing details publicly, avoids revealing anything
   about the person's record, and moves the conversation to a private channel.
4. If the owner asks for that draft, the same approval gate applies.

## The approval hand-off

Present each draft like this, so the owner can act without scrolling back:

> **Review — 5 stars, Thandiwe M., 14 Aug**
> "Passed first time! My instructor was so patient with me, I was terrified of
> the highway at first."
>
> **Draft reply:**
> Thank you, Thandiwe — and congratulations on passing first time! …
>
> Approve as is, or tell me what to change?

Then **stop and wait.** Do not proceed to the next review's draft-and-publish
framing as though approval was implied, and do not batch-assume approval from
a general "looks good" if several drafts are on the table — confirm which.

For several reviews at once, number the drafts and ask the owner to approve or
amend by number. Track which are approved and which are still open, and repeat
the outstanding ones rather than making the owner hunt for them.

If the owner edits a draft, use their wording verbatim. Their edits are also
signal: note recurring changes and offer to fold them into this skill's voice
section so the same correction is not needed twice.

## Publishing

Publication is manual. After the owner approves, give them the final text in a
copyable block and these steps:

1. Open Google Business Profile (search "my business" while signed in to the
   business Google account, or use the Google Maps app → Business).
2. Go to **Reviews**, find the review, tap **Reply**.
3. Paste the approved text and post.

Replies appear publicly under the review, attributed to the business, and can
be edited later. If the owner wants the reply logged, record it as described
below **after** they confirm it is posted — not when it is approved.

## Reply log

To keep replies from converging on the same phrasing, maintain a running log
outside this repository — this repo is a public plugin repo, so reviewer names
must not be committed to it. Keep the log with the other WDS working files (or
wherever the owner keeps operational notes) as `wds-review-replies.md`:

```markdown
| Date | Stars | Reviewer | Opening used | Closing used | Posted |
|------|-------|----------|--------------|--------------|--------|
```

Read it before drafting; append to it after the owner confirms a reply is
posted. If no log exists yet and the owner wants one, create it and say where
it went.

## Pre-flight check

Before handing any draft to the owner, re-read the hard rules above and verify
against the draft:

- [ ] The review is 4 or 5 stars (or this is an explicitly requested 1–3 star
      response, drafted under the measured-response rules).
- [ ] Nothing in the reply confirms information the reviewer did not state
      themselves — no instructor, course, test result, or payment detail.
- [ ] 30–70 words, two to four sentences (or one short sentence if the review
      has a star rating but no text).
- [ ] Reflects something specific to *this* review, and the opening and
      closing differ from recent replies in the log.
- [ ] No discount, incentive, review solicitation, keyword stuffing, link, or
      hashtag.
- [ ] None of the banned phrasings; at most one exclamation mark.
- [ ] The message presents this as a **draft awaiting approval** and does not
      claim it has been posted.

If any box fails, fix the draft before showing it.
