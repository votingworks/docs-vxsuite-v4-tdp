# System Settings

The system settings file contains settings which are not specific to an election definition but do impact machine behavior.

## Authentication Settings

* `arePollWorkerCardPinsEnabled` - When set to `true`, poll worker cards are created with PINs which are then required when authenticating.
* `inactiveSessionTimeLimitMinutes` - Sets the number of minutes after which machines automatically lock due to inactivity.
* `numIncorrectPinAttemptsAllowedBeforeCardLockout` - Sets the number of times that a PIN can be entered incorrectly before the user has to wait extra time to retry.
* `overallSessionTimeLimitHours` - Sets the maximum number of hours for any session, regardless of activity.
* `startingCardLockoutDurationSeconds` - Sets the number of seconds that the user is locked out from retrying a PIN after the number of failed attempts specified by `numIncorrectPinAttemptsAllowedBeforeCardLockout`. Each subsequent failed attempt triggers a lockout double the length of the previous lockout.

## Scanning Thresholds

* `definite` - Specifies the percentage of a bubble that needs to be filled in for the system to interpret it as a vote.
* `marginal` - Specifies the percentage of a bubble that needs to be filled for the system to interpret it as a marginal mark that may need adjudication.
* `writeInAreaMm2` - Specifies the area in mm² of the write-in area that needs to be filled in for the tabulators to consider it a write-in. This is only relevant for jurisdictions that allow unmarked write-ins i.e., write-ins without an accompanying mark.

## Adjudication Settings

* `precinctScanAdjudicationReasons` - Specifies the reasons for which a ballot scanned at VxScan is flagged for adjudication. Supported reasons are overvotes, undervotes, blank ballots, marginal marks, and unmarked write-ins.
* `centralScanAdjudicationReasons` - Specifies the reasons for which a ballot scanned at VxCentralScan is flagged for adjudication. Supported reasons are overvotes, undervotes, blank ballots, marginal marks, and unmarked write-ins.
* `adminAdjudicationReasons` - Specifies the reasons for a ballot to appear in the VxAdmin adjudication queue in addition to write-ins. Supported reasons are undervotes, overvotes, marginal marks, and blank ballots.
* `areWriteInCandidatesQualified` - When set to `true`, write-ins can only be adjudicated for qualified write-ins added by an election manager. When set to `false`, adjudicators can add any unofficial write-in candidate on an ad hoc basis.
* `limitAdminAdjudicationToFlaggedContests` - When set to `true`, a contest can only be adjudicated if it was flagged by the election package's adjudication reasons. For example if the flag is set to `true` and undervotes are not included in `adminAdjudicationReasons`, then an undervoted contest could not be edited by the user.
* `countCentralScanBallotsOnlyAfterAdjudication` - When set to `true`, ballots scanned on VxCentralScan that require adjudication are excluded from tally reports and tally CSV exports until they have been adjudicated. Ballots scanned on VxScan are always counted. Ballot count reports still include the withheld ballots and can be filtered or grouped by reporting status ("Counted" or "Not Counted"). Write-in adjudication reports are unaffected.

## Scanning Settings

* `disallowCastingOvervotes` - When set to `true`, scanners always reject overvoted ballots. When set to `false`, VxScan allows a voter to choose whether to reject or cast an overvoted ballot, and VxCentralScan allows an election manager to choose whether to reject or tabulate an overvoted ballot.
* `allowOfficialBallotsInTestMode` - When set to `true`, official ballots are not rejected in test ballot mode. The setting is for jurisdictions where testing must take place on official ballots.
* `disableVerticalStreakDetection` - Disables the warning when streaks are detected when scanning ballots (which indicates that the scanner needs to be cleaned). Used as a failsafe in case of erroneous warnings.
* `ballotImageBitDepth` - Bit depth of the ballot images saved by VxScan and VxCentralScan when scanning bubble ballots. Supported values are `1`, `2`, and `8`. `1` saves pure black and white images. `2` adds two gray levels so light marks such as pencil remain visible during adjudication. `8` preserves the full grayscale scan.

## VxMark Settings

* `bmdPrintMode` - Determines what type of ballots are printed at VxMark. Possible values:
  * `bubble_ballot` - Prints fully marked bubbled ballots onto blank paper.
  * `marks_on_preprinted_ballot` - Prints only marks onto pre-printed ballots.
  * `summary` - Prints summary ballots.
* `allowPrintingBlankBallotsFromVxMark` - When set to `true`, poll workers can print blank ballots from VxMark while polls are open. Blank ballots are printed from the pre-rendered ballots in the election package, so the election package must include the ballots file.
* `bmdEnableQrBallotActivation` - When set to `true`, a poll worker can start a voting session on VxMark, or print a blank ballot, by scanning a barcode that encodes the voter's ballot style. See [#barcode-ballot-activation](../vxmark-function.md#barcode-ballot-activation "mention").

## Other Settings

* `precinctScanEnableShoeshineMode` - When set to `true`, VxScan runs in "shoeshine mode," which scans the same ballot repeatedly. Instead of ejecting the ballot after scanning it, VxScan moves it back to the input tray and scan it again. This mode is used only for internal testing and certification testing.
* `castVoteRecordsIncludeRedundantMetadata` - When set to `true`, scanners include election and system metadata in each ballot's cast vote record (CVR) as specified in the CVR Common Data Format (CDF), rather than just including it once for the entire export. This extra information increases the size of the CVR export, degrading performance.
* `precinctScanEnableBallotAuditIds` - Enables the VxScan feature to read ballot IDs from bubble ballot QR codes, encrypt them, and export them to cast vote records (to be used for post-election auditing).
* `precinctScanEnableWriteInImageReport` - Enables printing write-in image reports at VxScan after polls are closed.
* `includeSignatureLinesOnVxAdminReports` - When set to `true`, every report VxAdmin prints or exports (ballot count, tally, voter turnout, write-in adjudication, and write-in image reports) includes certification signature lines, in each section of a grouped report. When set to `false`, none of them do.
* `tallyReportMinimumBallotCount` - Sets the minimum ballot count for VxAdmin tally reports. A tally report section with more than zero but fewer than this many ballots is a voter privacy risk, and VxAdmin shows a privacy warning with the report preview. It is also the threshold for `redactTallyReportsBelowMinimumBallotCount`.
* `redactTallyReportsBelowMinimumBallotCount` - When set to `true`, VxAdmin tally reports redact the results of each contest with more than zero but fewer than `tallyReportMinimumBallotCount` ballots, and a redacted report does not show the low ballot count warning. An election manager can turn redaction off for a single report in the Tally Report Builder. See [Redacted Results](../vxadmin-results-exports/tally-reports.md#redacted-results).
* `precinctScanNumberOfReportCopies` - The number of polls reports that VxScan automatically prints on polls transitions. Used to streamline the poll worker flow in jurisdictions where multiple copies are always required.
* `enableEarlyVoting` - Enables early voting features on VxScan and VxAdmin, e.g., setting a ballot casting mode of "Early Voting" on VxScan and tabulating early voting results separately on VxAdmin.
* `shouldTransliterateCandidateNames` - For languages that are not written with a variant of the Latin alphabet, shows candidate names transliterated into that language's character set. The feature requires that transliterated candidate names are included in the `ballotStrings` in the election definition.
* `centralScanEnablePollWorkerRole` - Enables the poll worker role in VxCentralScan. When enabled, poll workers can unlock VxCentralScan and operate the scanner. They cannot delete batches or export cast vote records.
* `splitElectionDefinition` - When set to `true`, the election package is a split-file package: bubble ballot grid positions and candidate orderings are in separate files rather than in the election definition file, and the ballot hash covers all three files. See [Election Package Contents](./#election-package-contents).
* Polls Close Time
  * `electionDayPollsCloseTime` - Time value. Indicates when polls close on election day. Before the polls close time, the default poll worker screen is the full poll worker menu. After the polls close time, the default poll worker screen is the guided "Close Polls" flow. The time is a time only, rather than a timestamp, and is always interpreted in local time.
  * `disallowClosingPollsBeforeElectionDayPollsCloseTime` - If used in combination with `electionDayPollsCloseTime`, fully disables the `Close Polls` option until the `electionDayPollsCloseTime`.
  * `disallowVxAdminTabulationBeforeElectionDayPollsCloseTime` - If used in combination with `electionDayPollsCloseTime`, disables tabulation (i.e., generating reports) until the `electionDayPollsCloseTime`.
