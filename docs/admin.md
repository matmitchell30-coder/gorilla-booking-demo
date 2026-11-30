# Administrator guide

**Gorilla ride booking prototype v0.4.21 — demonstration only.** No real bookings, membership verification, email or shared database. Do not enter real personal information.

The [member guide](member.md) also applies to this role.

## Open the demo and choose an account

1. Open the application.
2. Use Demo role to select the account you want to test.
3. Use Help to find instructions for your current permissions.
4. Use Demo time (UK local) to simulate releases and deadlines.

**Important:** The initial clock is Thursday 3 December 2026, 10:05. All names are supplied examples; roles, statuses, bookings and statistics are simulated. Changes are local to this browser. Do not enter real personal details.

## Reset the demo

1. Select Reset demo.
2. Confirm only if you intend to discard all local changes.
3. Choose the account and clock again.

**Important:** This resets bookings, directory permissions, volunteer offers, sessions, settings and activity history. It is not a production function.

## Review ride administration

1. Select an administrator account.
2. Open Ride administration.
3. Review Active rides, Confirmed bookings and Open places.
4. Expand an individual ride to see its roster and actions.

**Important:** Active rides counts non-cancelled rides in local state; open places counts currently open rides. These are not attendance figures.

## Book a ride as an administrator

1. Stay in your administrator account.
2. Select Ride sign-up and choose an available ride.
3. Complete the normal member booking process.
4. Open My bookings to manage, cancel or download its calendar file; open My profile to update emergency details.

**Important:** Admin permissions do not bypass personal membership, capacity, release, cutoff or same-day rules. Administrative tabs remain accessible. An administrator who is also a ride leader also has leader tabs.

## Review the member directory

1. Open Members & roles.
2. Expand Administrators, Ride leaders, Members, Trial only or Expired.
3. Check the displayed permissions and expiry dates.
4. Select Edit member for the relevant person.

**Important:** Permission groups overlap membership groups: a member can be both administrator and leader. Status is derived from expiry and trial type. All names and assignments are demonstration data.

## Promote or remove a ride leader

1. Open Members & roles and locate the person.
2. Select Edit member.
3. Tick Ride leader to grant access, or untick it to remove access.
4. Check membership status and expiry.
5. Select Save member.
6. Switch to that demo account to verify its tabs.

**Important:** Only eligible leaders appear for new ride allocations. Existing bookings and allocations are retained; review and reassign future rides separately if needed. Pending offers from ineligible leaders cannot be imported.

## Grant or remove administrator permissions

1. In Members & roles, select Edit member.
2. Tick or untick Administrator as required.
3. Keep Ride leader selected if the person should retain that permission.
4. Select Save member.
5. Verify by switching demo account.

**Important:** At least one administrator must remain. Permissions and membership status are independent. An administrator with expired membership cannot book personally but retains admin access.

## Change membership to active, trial or expired

1. Open Members & roles and select Edit member.
2. Choose Member, Trial or Expired under Membership status.
3. For active or trial membership, enter a future UK-local expiry.
4. For Expired, save to take effect immediately.
5. Select Save member and verify the relevant group.

**Important:** The change is local only and does not update Squarespace. Expired members cannot make personal bookings. Existing future bookings remain and need admin review. Trial membership must cover departure.

## Plan leader coverage

1. Open Leader planning.
2. Review upcoming dates, scheduled and volunteered counts, ready offers and the target.
3. Contact leaders outside the app if Recruit more leaders or Details needed appears.
4. Resolve any booking or membership conflicts.

**Important:** Planning covers four weeks plus additional dates with sessions or offers. Targets are six Thursday rides and four Sunday rides; no fixed Saturday target. There is no automatic recruitment message.

## Create a session in advance

1. Select New session in Ride administration or Create session in Leader planning.
2. Choose Thursday, Sunday or Saturday.
3. Review date, default departure, release, cutoff and duration.
4. If desired tick Import complete volunteer offers when creating this session.
5. Select Create session.

**Important:** Thursday defaults: 18:30, Monday 15:00 release, 1h cutoff, 90 min. Sunday: 09:00 editable, Thursday 10:00 release, 12h cutoff, 180 min. Saturday manual. Regular date changes recalculate release; release must precede cutoff. Existing sessions cannot be edited as a whole.

## Import complete volunteer offers

1. Open Leader planning or the session's volunteer panel.
2. Review ready proposals and resolve incomplete details.
3. Select Import ready offers and confirm.
4. Check the new rides before release.

**Important:** Ready offers have speed/type and route description; distance optional. Session departure/duration are inherited. Duplicate or conflicting offers cannot be imported.

## Review a proposal or add a ride manually

1. Select Review / add beside a proposal or Add ride in Ride administration.
2. Choose a leader; a volunteered leader's details populate automatically.
3. Review speed, distance, description, departure, duration and start location.
4. Select Save ride.

**Important:** Standard bands: 12–14, 13–15, 14–16, 15–16, 16–17, 17–18, 18–19, 20–21, 21+ mph and Gravel/MTB. Mileage optional. Daily leader and booking conflicts apply.

## Edit a ride

1. Expand the non-cancelled ride in Ride administration.
2. Select Edit ride.
3. Amend the details or leader and check conflicts.
4. Select Save ride.
5. Review the roster and notify affected riders separately if required.

**Important:** Existing bookings stay attached. Changes do not send emails.

## Verify scheduled release

1. Prepare rides before release.
2. Switch to a member account and set Demo time just before release.
3. Confirm the session is absent from Ride sign-up.
4. Advance Demo time to release and check it appears.
5. Test the cutoff, then switch back to admin.

**Important:** Clock is manually controlled. The UI hides unreleased sessions; server-side controls are not implemented.

## View a roster or remove a rider

1. Expand a ride in Ride administration.
2. Review rider names, emergency details and declaration status.
3. Select Remove beside the appropriate rider and confirm.
4. Check capacity and Activity log.

**Important:** Removed bookings remain in cancellation history and disappear from confirmed rosters.

## Add a rider or make a late swap

1. Expand the destination ride and check capacity.
2. For a swap, remove the original booking first.
3. Select Add rider, select a demo account and confirm Add rider.
4. Verify the new roster.

**Important:** Admin addition overrides the cutoff but not membership, capacity or daily booking restrictions. Declarations are marked unverified; obtain acknowledgement separately. No atomic transfer or automatic notification.

## Review weather and countdown

1. Find the session in Ride administration.
2. Review temperature, conditions, warning and ride countdown.
3. Select Simulate forecast, enter temperature and choose conditions.
4. Select Save simulated forecast.

**Important:** Default warning below 3°C or above 34°C (provisional). Exactly 3°C is not a cold warning. Countdown follows demo time and earliest non-cancelled departure. No live weather or automatic cancellation.

## Cancel an individual ride

1. Expand the ride and select Cancel ride.
2. Choose Weather, Other reason or Not recorded.
3. Enter the reason.
4. Select Confirm cancellation and verify the status and Activity log.
5. Notify riders outside the app.

**Important:** Confirmed bookings are club-cancelled and retained in history. Cancelled rides do not count towards signup or awards totals.

## Cancel an entire session

1. Select Cancel all rides on the session.
2. Choose the category and enter a reason.
3. Tick Announce self-organised drop-in-and-ride instead only if the committee has decided.
4. Select Confirm cancellation.
5. Communicate the decision through the club's normal channels.

**Important:** All affected official rides and bookings are cancelled; unreleased sessions stay hidden until release. No automatic notification or official replacement booking.

## Change safety thresholds

1. Open Settings.
2. Enter the cold and heat thresholds.
3. Ensure cold is lower than heat.
4. Select Save thresholds and review session warnings.

**Important:** Changes are club-wide and recorded in Activity log. Only change policy with committee approval.

## Review annual signup trends

1. Open Reporting.
2. Choose Reporting year and Week or Month.
3. Review KPIs and the Thursday/Sunday lines.
4. Hover over chart points and cancellation markers.
5. Expand View exact signup figures.

**Important:** Default is the demo clock's year, weekly, comparison off. Counts reflect confirmed bookings on elapsed non-cancelled rides, not attendance. Future periods blank; fully cancelled periods are gaps; partial cancellations retain totals.

## Compare weeks, months or years

1. Tick Show year comparison.
2. Select Compare against year and Week or Month.
3. Under Compare periods select Period A and Period B.
4. Use the same year for within-year comparisons or Year to matching date for YTD.
5. Untick to return to the single-year view.

**Important:** Weeks are calendar-year clipped Monday–Sunday, not ISO weeks. Check incomplete periods and unequal lengths; percentage change unavailable when denominator is zero.

## Export signup data

1. Set reporting year and week/month.
2. Enable comparison only if needed.
3. Select Export chart CSV.
4. Open gorilla-demo-signups.csv in a spreadsheet and inspect the period, date and cancellation columns.

**Important:** Exports simulated aggregates for the selected years. The CSV does not contain real attendance data or contact information.

## Review ride leader awards

1. Choose Reporting and the required reporting year.
2. Scroll to Ride leader awards.
3. Review ranks, Thursday/Sunday/other leads and totals.
4. Check any last-minute substitutions outside the app before using the tally.

**Important:** One credit per elapsed non-cancelled allocation; ties share rank. Demo totals are invented, and actual leading is not verified.

## Review the activity log

1. Open Activity log.
2. Review the recorded changes and simulated timestamps.
3. Check the log after booking corrections, cancellations, role changes or settings updates.

**Important:** Local demo log only; not a tamper-proof audit trail. Reset demo clears changes.
