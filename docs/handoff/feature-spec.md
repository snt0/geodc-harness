# geoDC basic feature spec

What geoDC does, as one-line statements a reader can agree or disagree with. It is derived from the software at
geoDC `4f793ea9` (`dev`, 2026-11-15), so it describes what is built, not what was planned. Each statement has an ID
to refer to in discussion. [lineage.md](lineage.md) sets the same areas beside GEOBASE, and
[cheatsheet.md](cheatsheet.md) says how each value is calculated.

## Purpose

geoDC is a Windows desktop application for vessel dimensional control. A surveyor uses it on a visit to a vessel to
record where equipment sits, calibrate and verify the attitude sensors, check the GNSS, and produce the client
report.

**Users.** One surveyor at a time per project, working on their own machine. Only the map's background tiles need a network.

**Outputs.** A PDF report per job, C-O values for the crew to enter, and the project file as the record.

## Features

### Projects (PRJ)

| ID | The user can |
| --- | --- |
| PRJ-1 | Create a project for a vessel, open an existing one, and reopen recent projects. |
| PRJ-2 | Save, and save a copy under another name. Nothing is written until they save. |
| PRJ-3 | Undo and redo edits. |
| PRJ-4 | Open a project someone else has open, read-only. |
| PRJ-5 | Record project details: name, vessel, client, contractor and the display convention for angles. |

### Jobs (JOB)

| ID | The user can |
| --- | --- |
| JOB-1 | Create a job for each visit, with its identifiers, dates and deliverables. |
| JOB-2 | Record the personnel present and the survey equipment used, with equipment calibration expiry dates. |
| JOB-3 | Move a job through Planned, Active, Survey complete and Job complete, reopen it, and close it out. |
| JOB-4 | See each job's progress by stage on the project's landing page, and switch between jobs. |

### Vessel frame and survey (SUR)

| ID | The user can |
| --- | --- |
| SUR-1 | Define the vessel's points and organise them into groups that stand for real assemblies. |
| SUR-2 | Choose how the vessel's axes are named and directed for display and entry, then confirm and lock it. |
| SUR-3 | Designate the origin point (CRP). |
| SUR-4 | Enter a point's position for the job by typing, pasting or importing a file, or carry it forward from the previous job. |
| SUR-5 | Move every position in a job together: translate to a new origin, align the axes to surveyed baselines, or apply a given rigid transform. Each needs a reason and can be reversed. |
| SUR-6 | Register sensors and other instruments, and attach each to a mount point for the job. |
| SUR-7 | See how far each point moved since the previous job, and accept a flagged drift with a name and reason. |
| SUR-8 | Attach notes and photos to points and work. |
| SUR-9 | View the vessel and its points as a 3-D scene. |

### Data (DAT)

| ID | The user can |
| --- | --- |
| DAT-1 | Import position and angle datasets from delimited text or Excel, mapping columns and confirming the timestamp format. |
| DAT-2 | Import several datasets from one file in one pass. |
| DAT-3 | State the sign convention a sensor's data is in, from a device profile or by hand. |
| DAT-4 | Inspect a dataset as a table and charts, with statistics. |
| DAT-5 | Exclude rows, shift timestamps by a fixed amount, and preview outliers by three rules before excluding them. |
| DAT-6 | Pair two datasets by index or by time, and have the time offset between them suggested. |
| DAT-7 | See the history of edits to a dataset. |

### Calibration (CAL)

| ID | The user can |
| --- | --- |
| CAL-1 | Create a calibration for one axis (heading, pitch or roll) of one installed sensor. |
| CAL-2 | Choose the two prisms and attach their position datasets and the sensor's angle dataset. |
| CAL-3 | Enter a baseline correction, the existing C-O, and for heading a grid convergence, or use one computed from shore control. |
| CAL-4 | For roll, supply the sensor's pitch so that both sides are compared in the same roll definition. |
| CAL-5 | Compute the C-O, and see its mean, sigma, range, sample count and a chart of computed against observed. |
| CAL-6 | See the C-O in the form the receiving device expects: its convention, and as a correction or a mount angle. |
| CAL-7 | See warnings about the inputs, such as a baseline off its axis plane. |
| CAL-8 | Finalise the calibration, reopen it, void it, or clone it. |

### Verification (VER)

| ID | The user can |
| --- | --- |
| VER-1 | Create a verification for a finalised calibration. |
| VER-2 | Enter the C-O the crew applied and the acceptance limits for the mean and the sigma. |
| VER-3 | Compute the residual and see it pass or fail against the limits. |
| VER-4 | Finalise a verification whether it passed or failed. |
| VER-5 | Start a new calibration from a verification, which replaces the earlier calibration and keeps the chain visible. |

### Shore control (SHC)

| ID | The user can |
| --- | --- |
| SHC-1 | Keep sets of surveyed marks for docks and sites in a register on their machine, shared across projects. |
| SHC-2 | Add points by typing or importing, each with its CRS and epoch, and keep a history of revisions. |
| SHC-3 | Choose a set for a job, which takes a copy into the project. |
| SHC-4 | Compare the job's copy with the register and send, take or ignore each difference. |
| SHC-5 | View a set's points in another CRS and epoch, and copy or export the table. |
| SHC-6 | See the points on a map. |
| SHC-7 | Define custom CRSs and manage transformation grids. |

### GNSS spot check (GNS)

| ID | The user can |
| --- | --- |
| GNS-1 | Create a GNSS check for an antenna, with a reference dataset and an observed dataset. |
| GNS-2 | Choose the frame the two are compared in, and optionally set horizontal and vertical limits. |
| GNS-3 | Compute the differences in easting, northing and height for each point, with an overall pass or fail and charts. |
| GNS-4 | Finalise, reopen, void or clone the check. |

### Reporting (REP)

| ID | The user can |
| --- | --- |
| REP-1 | Generate a PDF report for a job from the saved project and choose where to save it. |
| REP-2 | See what the report will contain before generating it. |
| REP-3 | Generate the same report from the command line without the app. |

### Application (APP)

| ID | The user can |
| --- | --- |
| APP-1 | Set preferences: theme, decimal places, angle notation, operator name, default project folder and how a C-O is framed. |
| APP-2 | View logs, save a diagnostic bundle, and see the project's fingerprint. |
| APP-3 | Install the application from an MSI. |

## Rules the system keeps

| ID | Rule |
| --- | --- |
| R-1 | Every calculation runs in one convention, GEOdc Standard. Other conventions apply only on import, display and export. |
| R-2 | A position belongs to a job, not to the instrument. |
| R-3 | Work moves one step at a time between In progress, Calculated and Finalised. |
| R-4 | Changing an input withdraws the calculations that used it. |
| R-5 | Finalised work is locked. It, and anything it depends on, cannot change until it is reopened with a confirmation. |
| R-6 | A project with finalised work whose inputs changed unconfirmed cannot be saved. |
| R-7 | Results are recomputed from stored inputs. The screen and the report use the same calculation. |
| R-8 | Every saved change is recorded in an audit log with who made it. |
| R-9 | Nothing depends on the clock or the machine: the same project gives the same results, report and fingerprint. |
| R-10 | A project is self-contained and opens the same on another machine. |
| R-11 | A coordinate transformation that cannot be done accurately is refused, not approximated. |
| R-12 | A project file that fails its integrity check, or is at another schema version, is not opened. |

## Not built

Recorded in the docs as current limits, or absent from the code.

| ID | Not built |
| --- | --- |
| N-1 | Opening a project made at an older schema version. There are no in-place upgrades. |
| N-2 | Importing GEOBASE projects. An importer existed and was removed. |
| N-3 | Several people editing one project at once. A second person gets read-only. |
| N-4 | Languages other than English. The text is held in translatable catalogues. |
| N-5 | Clock drift between datasets. Alignment finds one constant offset. |
| N-6 | Saving a shore control set's transformed values as a new set, and distances between points in a target CRS. |
| N-7 | Coarse sensor alignment. A sensor mounted 90° or 180° out is assumed to be already corrected. |
| N-8 | Magnetic declination. |
| N-9 | Charts in a report generated from the command line. |
