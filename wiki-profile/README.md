# wiki-profile

Live: https://wbc-hp-submissions.netlify.app

The manager's side of the hosting policy review process. The full and MVP variants show it
as two panes side by side so both halves of the flow can be discussed in one view; the
design update shows one screen with working tabs (see its section below).

| Pane | Title | What it shows |
|---|---|---|
| Left | Manager describes the use case | The Profile tab of an instance, with the questionnaire the review committee reads |
| Right | Manager submits the instance for review | The Review tab: confirmations, the submit action, and the list of past submissions |

The two panes are separated by a dark gutter in the same colour as the prototype banner,
to make clear they are two different screens rather than one page.

## Variants

The submissions story has an open capacity decision: build the wiki profile in the
platform, or keep the questionnaire in an external tool for now. Each option has its own
page, and the prototype banner switches between them. A third page, the design update,
reworks the full variant after a design review (20261126); it is not a third scope option.

| URL | File | Scope |
|---|---|---|
| `/` | `index.html` | Landing page, picks one of the variants |
| `/full` | `full/index.html` | Full scope - wiki profile in the platform, full submission model |
| `/mvp` | `mvp/index.html` | MVP scope - external questionnaire, one open submission at a time |
| `/design-update` | `design-update/index.html` | Full scope after the design review - one screen with working tabs, profile in read and edit mode |

The variants are **separate files on purpose**. They are expected to diverge as the
decision is discussed, and one must not break while another is edited. Fixes that apply to
more than one have to be made in each.

`assets/` stays at the folder root; every variant references it as `../assets/`.

## Decisions baked into the full variant

Change these only deliberately - each one came out of a round of review.

**Resetting, both variants**

Both variants carry a "Reset prototype" button in the top-right of the prototype banner. It
is demo scaffolding, deliberately outside the simulated product UI, and it puts the page
back to how it opens - in the full variant that means the consent lock is released and the
two seeded submissions come back.

This is the **only** reset. The profile card used to have its own Reset button next to Save;
it was removed because two resets side by side read as the same action, and the difference
between them (one respects the consent lock, one does not) was invisible. The profile card
now offers Save alone.

**Wording, both variants**

- Never say "suspended" in copy the manager reads. It is the internal term for what happens
  to an instance, and it belongs in the admin prototype, not here. Say what the manager
  gets instead: "Your instance will stay online while we are reviewing your submission."

**Left pane, the questionnaire**

- The intended-purpose and knowledge-equity questions keep their lead paragraphs above the field,
  but their examples live **inside the field as its placeholder**, one per line, under "Here are
  examples of the information we are looking for:". They vanish the moment the manager types,
  which is the point - they are a prompt, not standing instructions.
- All question fields are 13px with `line-height: 1.55` (`.q-block textarea`), matching `.q-sub`
  around them. The rule is on the textarea, not on `::placeholder`, so prompt and typed answer
  share it - Vuetify's default 16px/28px left the prompt lines looking double-spaced.
- The two fields carrying examples get their height from `min-height` (`.purpose-field` 224px,
  `.equity-field` 164px), sized to the prompt plus one spare line at the narrowest width the
  two-pane layout reaches; `rows` stays at 4 like the others. `rows` alone was not reliable -
  auto-grow recomputes the height and lands a few pixels short. Auto-grow still works above the
  floor. If the example text changes, re-measure.
- The contributors question still carries its two examples as `<ul class="q-examples">` above the
  field. It was left alone deliberately; only purpose and knowledge equity moved.
- Four answers are mandatory: the reuse question, the intended purpose, contributors, and
  the GDPR consent checkbox. `requiredCount: 4`.
- The dataset question, the intended-audience question and the knowledge-equity question
  are **optional**, and carry no asterisk. The first two open with a bolded condition ("If
  the Wikibase is intended to host a real dataset...") because they only apply to some
  instances.
- The knowledge-equity question is a single optional free-text field asking whether the
  Wikibase represents knowledge or a community facing barriers to inclusion, with three
  examples of what the committee is looking for. It replaced an earlier yes/no/unsure radio
  group plus conditional follow-up, which was mandatory.
- The profile cannot be saved until all four mandatory answers are given. Until then the
  footer counts what is missing rather than showing an error.
- The reuse question is kept verbatim from the `reuse/` prototype, including its long
  explanatory text and the bolded stability sentence in the first option.
- The GDPR consent covers processing "for the purpose of **reviewing** my Wikibase Cloud
  instance" - not creating it. The profile is filled out for the review committee, and the
  instance already exists by then.
- The GDPR consent checkbox locks once the profile has been saved with consent given
  (`consentLocked`). It cannot be unticked from the UI. Withdrawal is out of band, in
  writing, per the fine print underneath. An earlier version modelled withdrawal in the UI
  and was cut as overengineered.
- The privacy warning sits directly above the consent checkbox, not elsewhere on the page.
- The profile stays editable while a submission is `SUBMITTED`, until the committee picks it
  up. Saving then says the committee will read the profile when they pick up the submission,
  instead of inviting the manager to submit.
- Once the submission is `IN_REVIEW` the profile is locked (`profileLocked`): every field and
  the Save button are disabled, the answer cards ignore clicks, and an indigo lock note at the
  top of the card (the colour of the "In review" chip) says the committee is reviewing the
  submission and the profile can be edited again once they have made a decision. It unlocks
  when the submission is approved, rejected or cancelled.
- While locked, answers render at 60% black rather than Vuetify's disabled grey, which made
  them look like placeholder prompts, and the placeholders are hidden - they ask for input the
  manager cannot give. Both rules sit under `.profile-locked`; the placeholder one sets colour
  only (see the `::placeholder` gotcha under Stack).

**Right pane, submissions**

- All three confirmation checkboxes are mandatory and carry a red asterisk.
- The submit card is **hidden entirely** while a submission is open, because a manager
  cannot have two open submissions. It reappears once the open one is cancelled, approved
  or rejected.
- A submission in `SUBMITTED` can be cancelled by the manager. Once the committee picks it up
  (`IN_REVIEW`), the Cancel button is gone - the manager can neither cancel it nor edit the
  profile.
- A **review committee control** sits in a dark bar under both panes, so the in-review lock
  can be demoed. It is the MVP variant's control - same title, buttons, order and colours,
  "Pick up for review" first, then "Approve" or "Reject", "Cancel" at any point while the
  submission is open - moved into a bar because here both panes are product UI, and
  scaffolding stays out of product chrome. Toasts are lifted above the bar so they do not
  cover its buttons. An emulated rejection carries no reason; the seeded one shows how reasons
  look.
- Two submissions are seeded so the list is not empty: a `REJECTED` one dated 2026-06-03
  with the reason "CC BY-NC is not a compliant license, since it does not allow commercial
  use", and a `CANCELLED` one dated 2026-05-12.
- The rejection reason is shown without a "Review committee" label above it.

## Deliberately out of scope

The questions about licensing, the manager commitment, the disclaimer for visitors, and
the "any further questions" section from the pilot questionnaire are all excluded.

## Decisions baked into the MVP variant

- There is **no Profile tab** in the tab bar. In this option the wiki profile does not exist
  in the platform at all, so showing the tab would misrepresent the scope.
- The left pane is kept for the sentence "The manager fills out a questionnaire in an
  external tool." The two-pane frame is what makes the two variants comparable.
- Under that sentence sits a **review committee control**, so a status change can be demoed
  in the manager's view. It is demo scaffolding: dark, in the prototype banner's colour, and
  titled "Emulate the review committee", so it does not read as product UI. It follows the
  order of the committee's admin view in `hosting-policy-admin` - "Pick up for review" first,
  then "Approve" or "Reject" - and each button carries the colour of the status it sets.
  "Cancel" works at any point while the submission is open, `SUBMITTED` or `IN_REVIEW`. The
  admin prototype has no cancel action yet. The control acts on the open submission only;
  with none open, every button is disabled.
- The gate on the wiki profile is replaced by a **fourth mandatory checkbox**, "I confirm
  that I have filled out the questionnaire for this Wikibase in the external tool." That is
  the only signal available once the profile is out of the platform.
- The external questionnaire is introduced as a lead-and-checkbox pair, in the same shape
  as the other three confirmations, rather than as a call-out box. The double work is
  stated in the lead text, with an external-link icon on the link.
- The other three confirmations (licensing, project disclaimer, manager commitment) are
  unchanged from the full variant.
- Below the four confirmations sits an **optional free-text field**. Its prompt - "Feel free to
  pass on any additional information to the review committee to support your submission." - is the
  field's own `placeholder`, not a label above it, matching how the live survey renders its
  optional questions. It is A7 in
  `applicant-questionnaire.md`, moved out of the external survey and into the submission itself.
  It carries no asterisk and does not gate the submit button. Capped at **1,000 characters** with
  a live counter: A7 maps to no grading criterion, so the limit keeps it a note rather than a
  second route for the case that belongs in the graded questions. The cap is `maxlength`, so the
  field stops accepting input - it never truncates a message the manager thinks was sent.
- The MVP variant only. The full variant does not have this field yet.
- Submissions carry the same states as the admin view: `SUBMITTED`, `IN_REVIEW`, `APPROVED`,
  `REJECTED`, `CANCELLED`. At most one submission is open (`SUBMITTED` or `IN_REVIEW`) at a
  time.
- The manager can cancel a submission while it is `SUBMITTED`, with a Cancel button on its
  row, as in the full variant. Once the committee has picked it up, the button is gone. The
  committee can also cancel, at any point while the submission is open. The manager's view
  shows "Cancelled" either way - it does not say who cancelled.
- Closed submissions stay in the list under "Your submissions", newest first, with
  "Approved on <date>", "Rejected on <date>" or "Cancelled on <date>". No decision
  explanation is shown - the full variant's rejection reason was not carried over.
- The submit card is hidden while a submission is open and comes back once it is approved,
  rejected or cancelled, with the four confirmations unticked and the free-text field empty.
  The submissions card is hidden until the first submission - there is no empty state for
  it, because a manager who has not submitted is looking at the form instead.
- Nothing is seeded. The prototype always opens on the empty form.
- A "Reset prototype" button sits in the top-right of the prototype banner so the flow can
  be demoed again from an empty list without a page reload. It is demo scaffolding, outside
  the simulated product UI on purpose.
- The questionnaire link points at the real survey,
  `https://wikimedia.sslsurvey.de/WBC-Hosting-Policy-Review-Submission/?<wiki_id>`. The
  `<wiki_id>` stays literal in the prototype - the platform would substitute the instance id
  so the committee knows which Wikibase an answer belongs to.
- A free-text field under the confirmations lets the manager pass additional information to
  the review committee. Optional, capped at 1000 characters.

## Decisions baked into the design update

`design-update/index.html` started as a copy of `full/index.html`. Everything not listed here
behaves as in the full variant: the consent lock, the in-review lock, the committee bar, the
two seeded submissions and the Reset prototype button.

**Styles from the designer's Figma wireframes (20261126)**

The look follows the wireframes in the Figma file "Wikibase Cloud", frame `7147:1734` (read
only, nothing changed there). Anton asked for their styles, not their behaviour, so behaviour
and copy stay as decided below, and the differences are listed instead of applied.

- Taken from the wireframes: the platform chrome (white nav bar with logo, greeting and
  Dashboard / Account / Logout, breadcrumbs, full-width tabs, blue footer) on a white page; a
  580px column 220px from the left on a 1440px screen; cards with a light border and shadow and
  24px titles (the Details card keeps the platform's bold 20px title); solid blue, amber and
  green alerts with 16px text; grey buttons with a dark border; question text in Inter (the
  wireframes use Codex text styles, which render in Inter); answers and empty states in grey
  boxes; Codex radios instead of option cards; compact outlined fields with a 12px prompt; red
  8px asterisks (`assets/required.svg`); the 290px dialog; status pills with Codex icons
  (`assets/pill-*.svg`); green success and red error snackbars with Close; the Figma logo
  (`assets/wikibase-cloud-logo-nav.svg`).
- The nav bar greeting is a placeholder address. Nav buttons and breadcrumbs do nothing.
- Info icons sit on the Details, Submit for review and Your submissions cards, as drawn. They do
  nothing. The wireframes have no info icon on About this Wikibase; the toggle there stays.
- The green "profile complete" notice uses the warning triangle, as drawn.
- The Review tab lost the status line next to Submit for review ("Tick all three
  confirmations to submit."); the wireframes have the button alone.
- The lock note follows the locked-state card added to the wireframes on 20261127 (node
  `7138:8778`): an outlined alert in info blue, white inside, with the info icon, between the
  call to action and Edit profile. Its text there repeats the call to action, a placeholder, so
  the note keeps its own wording. The Edit profile buttons are drawn in their normal style
  there; they stay disabled here, since nothing can be edited while the committee reviews.
- Not drawn, so styled here: In review (blue pill, eye icon) and Approved (green pill, check
  icon); the default dark snackbar for "Prototype reset.".
- Left as it was, though the wireframes differ:
  - the discard dialog: they ask "Do you want to save your editing progress?" with Discard
    edits and Save edits, and cannot be dismissed by clicking outside;
  - required marks: they mark only the reuse and purpose questions, not contributors or consent;
  - copy: per-field error messages ("Please provide the intended purpose of this Wikibase in
    order to submit it for review."), "Fill out your wiki profile before submitting.", the
    snackbar texts, the status names "Pending review" and "Declined", and submission titles
    "Submission from <date>".

**One screen with working tabs**

- The two panes are gone. Profile and Review are tabs of one screen, because the flow now
  moves between them (Save & continue, Go to Profile, the discard dialog), and side by side
  there is nowhere to move. Settings and Features stay inert.
- The lane banner keeps one caption, which follows the open tab.
- The committee bar stays under the screen. Its empty-state line points at the Review tab
  instead of "on the right".

**Profile, read and edit mode**

- The profile opens in read mode. Each question keeps its lead and explanation; under it sits
  the saved answer, or a grey box, "This section is empty. Please provide the missing
  information." Optional questions get the box too, as in the design.
- Read mode shows no asterisks. Edit mode keeps them on the four mandatory answers, the
  consent included.
- The card subtitle is replaced by a blue call to action: "Keeping your Profile up to date
  helps people find and understand your Wikibase. This is also what the review committee
  reads when you submit this instance." The info icon in the card title shows and hides it.
  It is shown when the page opens.
- Edit profile buttons sit under the call to action and at the bottom of the card. While the
  committee reviews a submission both are disabled and the lock note shows.
- Read mode hides the consent checkbox and its fine print, as in the design; the privacy
  warning stays, in the design's yellow with orange text. Known gap: someone who saved without
  consent sees nothing telling them it is missing. Only Save & continue catches it.
- Edit mode works on a copy of the saved profile, so read mode and the Review tab always show
  what was saved.
- Save saves whatever is there, missing answers included, and goes back to read mode.
- Save & continue review submission checks the four mandatory answers. All there: it saves and
  opens the Review tab. Any missing: it saves nothing, marks each missing answer "Required to
  submit for review.", scrolls to the first one and stays in edit mode.
- Going to the Review tab from edit mode with unsaved changes opens a dialog, "Discard your
  changes?", with Keep editing and Discard changes. Clicking outside it or pressing Esc counts
  as Keep editing. Discarding drops the changes and opens the Review tab. With no changes,
  edit mode is left without asking.
- There is no Cancel in edit mode, as in the design. Save without changes is the way out.
- If the committee picks up the submission while the profile is in edit mode, edit mode is
  left and unsaved changes are dropped.

**Review tab**

- "This instance is temporary. To keep it, submit it for review by the hosting policy review
  committee." moves from the card subtitle into a blue info box.
- The profile notice, orange "Fill out and save your wiki profile before submitting." or green
  "Your wiki profile is complete and saved...", carries a Go to Profile button in both states.
  It opens the Profile tab straight in edit mode, scrolled to the About card (Anton, 20261127).
  The button only shows while no submission is open, so the profile is never locked then.
- The notice turns green only when the saved profile has all four mandatory answers, since a
  saved profile can now be incomplete.

## Stack

Vue 2.7 + Vuetify 2.6 from CDN, single self-contained `index.html` plus `assets/`.

Watch out for the in-DOM template gotcha: HTML lowercases attribute names, so a
`v-slot:item.camelCase` never matches its column. Use snake_case header values.

Second gotcha, found the hard way: never set `line-height` inside a `::placeholder` rule on an
`auto-grow` textarea. It feeds back into Vuetify's height measurement and the field grows to
thousands of pixels on load. `font-size` alone is safe.
