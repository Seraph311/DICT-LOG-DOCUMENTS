# Stakeholder Feedback

## Feedback received

The following feedback about the Time Out feature was supplied to the project
team. It is recorded without embellishment:

1. **Time Out is not needed.** The stakeholder said time-out is not needed because
   one visitor enters and leaves before the next visitor.
2. **Time Out is unnecessarily complex.** The stakeholder said time-out is
   unnecessarily complex because the user must enter their name and contact number
   again.

No problems were raised about other features.

No verbatim transcript, audio recording, or written feedback form is stored in
either repository.

## Feedback metadata (not provided)

- TODO: Date feedback was received (to be supplied by the team).
- TODO: Name of the stakeholder/person who gave the feedback (to be supplied by the team; include only with permission).
- TODO: Position/role and office (to be supplied by the team).
- TODO: How the feedback was obtained (meeting, interview, informal conversation, demonstration, form) (to be supplied by the team).
- TODO: Whether the feedback was given during or after the November 26 – December 13, 2026 trial (to be supplied by the team).
- TODO: Names/roles of team members who received the feedback (to be supplied by the team).

## Disposition in the source code

As of the documentation baseline `a5f47b0` (2026-12-29):

- The public Time In/Time Out flow is still implemented with separate Time In and
  Time Out steps (`/`, `POST /api/visitors/public`, `POST /api/checkout/start`,
  `POST /api/checkout/complete`).
- Public Time Out still requires the visitor to enter **name and contact number
  again** and to complete the full CSM survey before Time Out is recorded.
- There are no feature commits after 2026-11-26. The 2026-12-29 commits only
  reorganized folders, updated README/environment example/documentation pointers,
  and added non-behavioral comments.
- The team reports that **the Time Out feedback was not implemented because there
  was not enough time to change the feature**. The source at HEAD therefore still
  has the original flow.

No future change to the Time Out feature is recorded. Any future scope or
implementation change should be documented before it is represented as completed.

## Relationship to the existing system and requirements

The original project brief listed visitor time tracking as a feature to add to the
logsheet. The feedback questions that scope decision. Because the current code
still has the full Time Out flow and the stakeholder raised no problems with other
features, any future change should be a deliberate, documented scope decision rather
than a silent UI tweak. Data already recorded (`time_in`, `time_out`, `time_out_by`,
`survey_completed`) would be affected if Time Out is removed or simplified; a
migration/backward-compatibility decision would be needed.

## Other feedback

No other stakeholder feedback is recorded in the repository or in the team-provided
notes used for this documentation. Do not invent satisfaction scores, counts, or
statements from other offices/personnel.
