# FMS Manual Style Guide

This is the style guide for the FMS Manual. It started from the
[WPILib docs style guide](https://docs.wpilib.org/en/latest/docs/contributing/wpilib-docs/style-guide.html), and
it differs from it on purpose in a few places: it says "robot controller", not "roboRIO", it wraps lines, and it
puts the text of a note or warning on the lines below the directive. If anything here disagrees with the FRC Game
Manual, the Game Manual wins.

## Audience and voice

- Write for the volunteer doing the job at an event: the Scorekeeper, FTA, FTAA, CSA, inspectors, queuers and
  other event staff. Assume they know FRC events, not FMS internals.
- Describe what the software does now, as far as the reader acts on it. Don't describe its history, what it used
  to do, or how it is built inside, unless a reader needs that to do the job. See [What to leave out](#what-to-leave-out).
- Use plain, direct sentences. Prefer "Select **Save**" to "The user should then click the Save button".
- Address the reader as "you" in instructions. Name the role ("the Event Admin") when a page covers several. Name
  the roles that can do something, not the ones that can't.
- Don't pad. Make a page or section as long as its subject needs, and no longer.

## What to leave out

A reader at an event has the app in front of them. The manual tells them what the app can't: what a feature is
for, who uses it, and what to do. Leave out:

- **What the screen shows.** Don't list a page's tiles, columns, sort options, counts or layout, or walk through
  a form the reader can see. Name a control only to say what to do with it.
- **Rationale and mechanism.** Say what happens, not why it was designed that way or how it works inside. Write
  "Teams are told when their match is queuing", not where the message is sent from or how the time is worked out.
- **Guardrails the app explains at the time.** Confirmation prompts, refused values, validation errors, save
  conflicts and length limits need no description.
- **Edge cases and automatic behavior that need nothing from the reader,** such as a preference the browser
  remembers, or a team that gets its old pit back.
- **Who can't.** Don't write "The FTA does not get it" or "It does not require a sign-in". A list of who can is
  enough.
- **Defaults and settings the reader won't change,** such as a port number that only changes if the server was
  set up differently.
- **What a feature is not,** such as "A field call is not an issue". Say what it is.

Keep a detail the reader can't see that would change what they do. "Notifications to teams are sent when the
announcement is sent, and there's no way to withdraw them" stays, because it tells the reader to check before
posting.

Say a thing once. On other pages, link to it instead of describing it again. Put multi-division detail in the
multi-division pages, not in the single-field pages it differs from.

## Sentences

These rules come from [ASD-STE100 Simplified Technical English](https://www.asd-ste100.org/). They make the
manual easier to read for volunteers whose first language is not English, and easier to translate. This manual
uses only these rules, not the full STE standard or its dictionary.

- Keep a sentence in a procedure to 20 words or fewer, and any other sentence to 25 or fewer. If a sentence
  gives a rule and then its exceptions, put the exceptions in a second sentence or a list.
- Write one instruction per sentence, as a command: "Select **Save**." If two actions happen at the same time,
  they can share a sentence.
- Use the active voice and name who does it: "The Event Admin issues the link", not "The link is issued".
  The passive is acceptable when nobody needs to know who does it.
- Prefer a verb to an "-ing" form: "to issue links", not "issuing links". "-ing" words that are names, such as
  **Queueing** or **Settings**, are fine.
- Keep a paragraph to one topic and no more than six sentences.
- Don't stack more than three nouns together. "Pit map editor toolbar" is the limit; rewrite anything longer.
- Keep "the", "a" and "an". Don't drop them to save space, except in headings and UI labels.
- Start a warning or caution with the command, then give the reason: "Show the code only to the people you
  want to join. Anyone who sees it can join until access ends."

## Product and role names

| Write | Not | Notes |
| ----- | --- | ----- |
| *FIRST* Green Light | Greenlight, GreenLight, green light | Every mention in prose, headings and link text. Write `*FIRST* Green Light` in reST. A toctree caption can't hold markup, so write plain `FIRST Green Light` there. |
| robot controller | roboRIO | roboRIO is obsolete after the 2026 season. If a UI label still says roboRIO, quote the label as the UI shows it. |
| Scorekeeper, FTA, FTAA, CSA, LRI | | Role names are capitalized. Spell out an abbreviation the first time a page uses it if a reader might not know it. |
| Event Manager | | The main FMS application. |

- *FIRST* is always italic, as in *FIRST* Green Light and *FIRST* Robotics Competition.
- Leave names that are stored or on the wire as they are, even when they differ from the product name: URLs,
  reST labels such as `greenlight-access`, the `source/greenlight/` folder and its file names, and config keys.
  Renaming these breaks links.
- The physical stack lights on the field are "green lights", in lowercase.

## Quoting the user interface

- Put UI labels in **bold** and spell them exactly as the UI shows them: buttons, tabs, menu items, checkboxes,
  field labels and page names. Quote the UI even when its wording differs from this guide, for example the
  **Green Light** tab or *LRI Green Light Access*, and report the difference so the UI can be fixed.
- Use *italics* for text the software shows, such as status text and messages: *Event setup in progress*.
- Use "select" for choosing a button, link, tab or menu item. It covers mouse, touch and keyboard.
- *FIRST* Green Light is used mostly on phones and tablets, so its pages can say "tap", "press and hold" and
  "scan", and can give steps for a phone's own settings. Elsewhere in the manual, use "tap" only for something
  that happens only on a phone or tablet.
- Write a menu path with commas: **Settings**, **Volunteer access**.
- Check labels against the current code or the running app, not against an older page or screenshot.

## Structure and headings

- Put each page's main heading at the top, underlined with `=`, and sections with `-`. Use `~` for a third level.
- Use Title Case for every heading. Capitalize each word except "a", "an", "the", short conjunctions such as
  "and" and "or", and short prepositions such as "to", "of" and "with", unless the word comes first or last.
  Capitalize both parts of a hyphenated word: **Multi-Division Events**.
- Start a page with a sentence or two on what it covers and who it's for. Start a section that introduces a
  feature with what the feature is for, before how to use it. If a page needs something set up first, say so
  at the top.
- When roles can do different things with one feature, give one sentence that sums up who can do what, then a
  section for each group of roles.
- Treat roles that behave the same as one group: "The FTA, FTAA, CSA and the Scorekeeper", not a bullet for each.
- Put a condition on when a feature is available at the end of its section, not between the steps.
- Give each page and each section that other pages link to a label, in the form `.. _area-topic:`, for example
  `.. _greenlight-event-settings:`. Link with `:ref:`, not a file path.
- Write link text that reads naturally in the sentence: see :ref:`Event settings <greenlight-event-settings>`.
- When a page or section named in the text has its own page, link to it rather than only bolding its name.
- Add every new page to a toctree.

## Source formatting

- Wrap lines at about 120 characters. Don't break a line inside a link or a UI label.
- Leave one blank line between paragraphs, lists, directives and headings.
- Indent the content and options of a directive by 3 spaces.
- Put the text of a `note`, `warning` or other admonition on the lines below the directive, indented:

  ```rst
  .. note::
     Pair each division before you issue any links.
  ```

- Mark up file names, URLs, commands and config keys as code: ``` ``/queue-display`` ```.

## Lists and tables

- Use a numbered list for steps that happen in order, and a bulleted list otherwise.
- Use a definition list for a short set of terms, each with a paragraph.
- Use `list-table` for tables with more than a few words in a cell. Give it `:header-rows: 1` and `:widths:`.

## Images and screenshots

- Use PNG files for screenshots, or JPG for photos. Don't use GIF.
- Put images in the `images/` folder next to the page. Name a new image in lowercase with hyphens, in 24
  characters or fewer, such as `queue-card.png`.
- Keep each image under 500 KB. Crop and resize a screenshot before you add it.
- Give every image an `:alt:` that says what it shows, and a `:width:` that keeps it readable. Use 600 for
  desktop screens and 280 for phone screens.
- Crop to what the text is about. Use demo data, not real team information.
- When the UI changes, retake the screenshot. A screenshot that disagrees with the text is worse than none.

## Words and spelling

- Use American English.
- Write "queuing", not "queueing". Quote a UI label as the UI shows it until the UI is changed.
- Use numerals for numbers and measurements: 3 minutes, 12 V, 20%.
- Don't use "simply", "just" or "easy". They don't help a reader who is stuck.
- Use one word for one meaning, and use the same word for it every time. If a page calls something a "link",
  don't also call it a "URL" or an "invitation". Use the domain's term for the thing itself: a team's *initial*
  inspection, not its first; a paused *inspection*, not a paused team.
- Lead with the action, not the control: "Use **Add issue** to file an issue", not "The sheet also has **Add
  issue**, which files an issue". Name what the reader does: "Making an issue from a badge", not "Recording a
  badge".
- Say where to go when it is outside the page, such as "through the FRC Events team portal".
- Prefer the reader's word to the technical one: "Chat Notifications", not "Webhooks"; "someone", not "a person".
- Use terms as the [Terminology](source/overview-key-terminology/terminology.rst) glossary defines them. Link a
  term to it with `:term:` where a reader might not know it, for example :term:`pooled volunteer`. Add a new term
  to the glossary when you introduce one.
- Use the simpler word:

  | Instead of | Write |
  | ---------- | ----- |
  | once (meaning "after") | after, when |
  | may (meaning "is possible") | can |
  | should (an instruction) | a command, or "must" if it's required |
  | ensure | make sure |
  | in order to | to |
  | via | through, with |
  | enable, disable (in prose) | turn on, turn off |
  | prior to | before |
  | utilize | use |
  | the following | this, these |
  | will be shown, will appear | shows, appears |
  | click | select |

  Quote a UI label exactly even if it uses one of these words.
- Don't document features that aren't offered to events, even if they exist in the code.

## Before you submit

- Build the HTML with no warnings: `make html` (or `python -m sphinx -b html source build/html`).
- Read the changed pages in the built site, not only the source.
- Search for old names you replaced, such as "roboRIO", to make sure none are left.
- Reread long sentences and long paragraphs against the rules in [Sentences](#sentences). Existing pages don't
  all follow them yet. Bring a page closer when you edit it, rather than rewriting pages only for style.
