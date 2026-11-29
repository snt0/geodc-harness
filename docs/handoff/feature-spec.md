# geoDC basic acceptance criteria

What geoDC has to do, as statements that can each be checked against the app. They are derived from the software at
geoDC `4f793ea9` (`dev`, 2026-11-15), so they describe what is built, not what was planned.
[lineage.md](lineage.md) sets the same areas beside GEOBASE, and [cheatsheet.md](cheatsheet.md) says how each value
is calculated.

## Purpose

geoDC is a Windows desktop application for vessel dimensional control. A surveyor uses it on a visit to a vessel to
record where equipment sits, calibrate and verify the attitude sensors, check the GNSS, and produce the client
report.

**Users.** One surveyor at a time per project, working on their own machine. Only the map's background tiles need a
network.

**Outputs.** A PDF report per job, C-O values for the crew to enter, and the project file as the record.

## Projects

- A user can create a project for a vessel, open an existing one, and reopen a recent one.
- A project is one file, and it opens the same on another machine.
- Nothing is written to the project file until the user saves. A save can also go to a new file.
- Edits can be undone and redone.
- A project someone else has open can be opened read-only, and cannot then be saved over.
- A project file that fails its integrity check, or is at another schema version, is refused with a reason.
- The project records its name, vessel, client, contractor and the display convention for angles.

## Jobs

- A user can create a job for each visit, with its identifiers, dates and deliverables.
- A job records the personnel present and the survey equipment used, with equipment calibration expiry dates.
- A job moves through Planned, Active, Survey complete and Job complete. It can be reopened, and closed out.
- The landing page shows each job's progress by stage, and the user can switch between jobs.

## Vessel frame and survey

- A user can define the vessel's points and organise them into groups that stand for real assemblies.
- A user can choose how the vessel's axes are named and directed. This changes display and entry only, and moves
  nothing.
- The axis orientation can be confirmed, which locks it until it is explicitly unlocked.
- One point is designated the origin (CRP) and is held at zero.
- A point's position for the job can be typed, pasted, imported from a file, or carried forward from the previous
  job.
- A position belongs to the job. The same point can have a different position in another job.
- Every position in a job can be moved together: translated to a new origin, aligned to surveyed baselines, or by a
  given rigid transform. Each move needs a reason, is recorded, and can be reversed.
- Instruments are registered once and attached to a mount point for each job.
- Each measured point shows how far it moved since the previous job. A move beyond tolerance is flagged as drift
  until someone accepts it with a name and reason.
- Notes and photos can be attached to points and work.
- The vessel and its points can be viewed as a 3-D scene.

## Data

- Position and angle datasets can be imported from delimited text or Excel, with columns mapped by the user.
- The timestamp format is detected, and the user chooses when it is ambiguous. A time is never dated from the
  clock.
- One file can give several datasets in one import.
- Each angle dataset records the sign convention it is in, from a device profile or set by hand.
- A dataset can be inspected as a table and charts, with statistics. Inspection changes nothing.
- Rows can be excluded, timestamps shifted by a fixed amount, and outliers previewed by three rules before they are
  excluded.
- Two datasets can be paired by index or by time, and the time offset between them can be suggested.
- Every edit to a dataset is recorded with a reason and can be undone.
- A dataset that finalised work uses cannot be edited until that work is reopened or a working copy is made.

## Calibration

- A user can create a calibration for one axis (heading, pitch or roll) of one installed sensor.
- The calibration takes two prisms, their position datasets and the sensor's angle dataset.
- A baseline correction and the existing C-O can be entered. For heading, a grid convergence can be entered or
  computed from the job's shore control.
- For roll, the sensor's pitch can be supplied so both sides are compared in the same roll definition. Without it,
  the result says roll was not converted.
- Computing gives the C-O with its mean, sigma, range, sample count and time span, and a chart of computed against
  observed.
- The calculation runs in GEOdc Standard whatever conventions the data and the display use.
- The C-O is shown in the form the receiving device expects: its convention, and as a correction or a mount angle.
- The page warns about doubtful inputs, such as a baseline off its axis plane.
- The result matches GEOBASE for the same inputs.
- A calibration can be finalised, reopened, voided and cloned.

## Verification

- A verification can only be created for a finalised calibration.
- It takes the C-O the crew applied and acceptance limits for the mean and the sigma.
- Computing gives the residual and a pass or fail against the limits. A value equal to its limit passes.
- A verification can be finalised whether it passed or failed.
- A new calibration can be started from a verification. It replaces the earlier calibration, and the chain stays
  visible.

## Shore control

- Sets of surveyed marks for docks and sites are kept in a register on the user's machine, shared across projects.
- Points are typed or imported, each with its CRS and epoch, and keep a history of revisions.
- A job chooses a set, which copies it into the project. Calculations read only the copy.
- The job's copy can be compared with the register, and each difference sent, taken or ignored.
- A copy that finalised results used is locked.
- A set's points can be viewed in another CRS and epoch, and the table copied or exported. The entered coordinates
  are never overwritten.
- A transformation that cannot be done accurately is refused with a reason, not approximated.
- The points can be seen on a map.
- Custom CRSs can be defined and transformation grids managed.

## GNSS spot check

- A user can create a GNSS check for an antenna, with a reference dataset and an observed dataset.
- The user chooses the frame the two are compared in, and can set horizontal and vertical limits.
- Computing gives the differences in easting, northing and height for each point, with charts.
- With limits set, the check passes only when every point is within them. Without limits it is not assessed.
- A check can be finalised, reopened, voided and cloned.

## Reporting

- A PDF report can be generated for a job and saved where the user chooses.
- The report is built from the saved project, and the page warns when there are unsaved changes.
- The user can see what the report will contain before generating it.
- The report shows the same results as the app for the same saved project.
- The same report can be generated from the command line without the app, without its charts.

## Finalised work and audit

- Calibrations, verifications and GNSS checks move one step at a time between In progress, Calculated and
  Finalised.
- Changing an input withdraws the calculations that used it.
- Finalised work is locked. Changing it, or anything it depends on, first asks for confirmation and lists the work
  affected.
- A project cannot be saved while finalised work has inputs that changed without confirmation.
- Voided work stays in the project with who voided it, when and why.
- Every saved change is recorded in an audit log with who made it.
- The same project gives the same results, report and fingerprint on any machine at any time.

## Application

- Preferences cover theme, decimal places, angle notation, operator name, default project folder and how a C-O is
  framed. They change no stored value.
- The user can view logs, save a diagnostic bundle, and see the project's fingerprint.
- The application installs from an MSI.

## Not built

Recorded in the docs as current limits, or absent from the code.

- Opening a project made at an older schema version. There are no in-place upgrades.
- Importing GEOBASE projects. An importer existed and was removed.
- Several people editing one project at once. A second person gets read-only.
- Languages other than English. The text is held in translatable catalogues.
- Clock drift between datasets. Alignment finds one constant offset.
- Saving a shore control set's transformed values as a new set, and distances between points in a target CRS.
- Coarse sensor alignment. A sensor mounted 90° or 180° out is assumed to be already corrected.
- Magnetic declination.
