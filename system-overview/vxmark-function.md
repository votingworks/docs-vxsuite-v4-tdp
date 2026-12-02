# VxMark Function

VxMark is the system's tabletop ballot-marking device (BMD). It allows all voters to make selections in various interaction modes, review their ballot, and print their ballot.

## Configuration

VxMark is configured with a [configuration package](election-package/#election-definition) exported from VxAdmin. The election definition defines the ballot styles that will be available to voters. The election definition also includes the translations defined for text on the ballot, while the [app strings](election-package/#app-strings) file contains the translations for other text shown on screen. The election package's [audio files](election-package/#audio-ids-and-audio-clips) are played for the voter in audio mode.

{% hint style="info" %}
**User Manual Reference:** [Configure VxMark](https://app.gitbook.com/s/Blk9V7L3xSoGDrocz6MA/vxmark/configure-vxmark "mention")
{% endhint %}

### Polling Place Selection

VxMark is not fully configured until the election manager selects a polling place for the device. When polls are open, VxMark will only allow marking ballots in the ballot styles for the precincts within the selected polling place.

If the election definition only has one polling place, the polling place will be automatically selected.

The polling place selection can always be changed on VxMark by an election manager, even while polls are opened.

### Ballot Mode (Test vs. Official)

After initial configuration, VxMark is in test ballot mode. The election manager can toggle between test ballot mode and official ballot mode. In official ballot mode, the ballots printed at VxMark will be official ballots. In test ballot mode, the ballots printed at VxMark will be test ballots.

Switching between ballot modes clears the printed ballot count and resets the polls to closed. The election manager can switch from test ballot mode to official ballot mode at any time.

### Unconfiguring

VxMark can be unconfigured by an election manager or system administrator. Unconfiguration clears the printed ballot count and removes the election definition, translations, and audio files.

## Polls Management

<figure><img src="../.gitbook/assets/diagram-polls-states.svg" alt="Polls state diagram: polls closed (initial), polls open, voting paused and polls closed (final), with reset to paused" width="563"><figcaption></figcaption></figure>

After configuration, polls are initially closed. When polls are closed, voting is not allowed on VxMark.

Poll workers open the polls to allow voting. Once polls are opened, polls can only return to the initial polls closed state while remaining configured by switching between test and official ballot mode.

Poll workers close the polls when voting should no longer be allowed. Polls are closed until VxMark is unconfigured or switched from one ballot mode to another, with one exception discussed below.

VxMark also allows poll workers to pause voting, also called suspending the polls. While voting is paused, no voting sessions can be started. Voting can be resumed, after which the polls are back in the standard polls opened state. Pausing voting might be used in an early voting model between voting days or, in the case of an emergency, to pause voting while the emergency is resolved. The poll worker may choose to close polls directly from voting paused instead of resuming voting.

If the polls have been closed, they can be re-opened only if a system administrator resets the polls to paused. Only the system administrator may do this—poll workers and election managers cannot—as VVSG 2.0 allows (VVSG 2.0 1.1.7-E). Once polls have been reset to paused by the system administrator, voting may be resumed by a poll worker. The goal of this flow is to allow voting to continue after a poll worker has prematurely closed the polls.

{% hint style="info" %}
**User Manual Reference:** [Open and Close Polls](https://app.gitbook.com/s/Blk9V7L3xSoGDrocz6MA/vxmark/open-and-close-polls "mention")
{% endhint %}

## Voting Sessions

When polls are opened, poll workers can enable voting sessions on behalf of voters. The poll worker inserts their card, selects one of the available ballot styles, and removes their card.

The voter navigates through the contests on their ballot style sequentially, with controls to advance to the next contest or go back to the previous contest. The contest information presented to the voter includes the contest title, the contest district, the number of selections allowed, the number of selections remaining, the contest options, the candidates' parties if applicable, and the descriptions of any ballot measures (VVSG 2.0 7.3-C).

Voters may leave contests blank or undervoted but are prevented from overvoting contests. If the voter attempts to mark an overvote, they will be presented a warning and instructed to deselect another selection if they want to make the new selection (VVSG 2.0 7.3-H). Previous selections are never automatically deselected.

If the contest allows write-ins, the voter may input a write-in name via a virtual keyboard.

After working through the entire ballot, the voter will then review all their selections. Any undervotes will be flagged for the voter (VVSG 2.0 7.3-I) but may be ignored. If the voter does want to make any changes, they can navigate back to any contest, make changes, and return to the review stage (VVSG 2.0 7.3-F). Once the voter is satisfied with their selections, they may print their ballot.

If there is no voter activity for 5 minutes during a voting session, the screen alerts the voter that the station has been inactive and asks whether they are still voting. If the voter does not respond within 45 seconds, the voting session ends and the ballot is cleared (VVSG 2.0 7.2-O).

In order to have a voter-verified paper trail, the voter should always review their printed ballot. If they find a mistake in their ballot that they want to correct, they must vote again in a new voting session. The previously printed ballot must be voided or spoiled.

{% hint style="info" %}
**User Manual Reference:** [Voting Sessions](https://app.gitbook.com/s/Blk9V7L3xSoGDrocz6MA/vxmark/voting-sessions "mention")
{% endhint %}

### Barcode Ballot Activation

If `bmdEnableQrBallotActivation` is enabled in the system settings, a poll worker can activate a voting session by scanning a barcode with VxMark's barcode scanner instead of selecting the ballot style on screen. The barcode encodes the voter's ballot style and is expected to be produced by an external system such as an electronic poll book.

A scan starts a voting session only when a poll worker is authenticated, the polls are open, and no voting session is in progress, and only if the encoded ballot style is available at the configured polling place. A scan under any other conditions, or one that does not identify a valid ballot style, is ignored and logged. Requiring an authenticated poll worker means a barcode cannot start a session on its own, which guards against a barcode being reused. When a scan is accepted, VxMark plays a confirmation sound and begins the voting session exactly as if the poll worker had selected the ballot style, including the language encoded in the ballot style.

An election manager can set the Barcode Activation Mode to "Voting Session", the default, or "Print Ballot". The "Print Ballot" option is available only when [#blank-ballot-printing](vxmark-function.md#blank-ballot-printing "mention") is enabled. In "Print Ballot" mode, a scan opens the blank ballot printing screen with the ballot style and precinct pre-selected. The poll worker must still select `Print Ballot` to print, and VxMark returns to the poll worker menu afterward so that one scanned barcode cannot print more than one ballot.

#### Ballot Style Barcode Format

The barcode is a QR code containing a JSON object with the following fields:

* **`bId`:** The ballot style ID as defined in the election definition. Ballot style IDs include the ballot language, so the language is selected along with the ballot style.
* **`pId`:** The precinct ID as defined in the election definition. Optional. If omitted, VxMark uses the first precinct of the ballot style that the configured polling place covers. If provided, the precinct must use the ballot style and be covered by the polling place.

For example, `{"bId":"12_en","pId":"23"}` activates the English ballot style `12` for precinct `23`.

### Voter Privacy

The voter's choices do not persist on VxMark after the end of the voting session. Other than the increase in the count of printed ballots, the only data that persist after each voting session are the relevant log events for authentication, printing a ballot, invalidating a ballot, and hardware state changes. The voter's selections or any voter actions that may trigger selections (such as touch screen presses, accessible controller presses, personal assistive technology (PAT) input events) are not included in logging or otherwise persisted. After the voting session is complete, their printed ballot is the only record of their selections.

## Display Formats & Interaction Modes

VxMark supports voting sessions in various display formats and interaction modes.

{% hint style="info" %}
**User Manual Reference:** [Voting Sessions](https://app.gitbook.com/s/Blk9V7L3xSoGDrocz6MA/vxmark/voting-sessions "mention")
{% endhint %}

### Visual and Enhanced Visual Formats

The voting session begins in visual mode with the following default settings:

* **Text Size:** Medium, which corresponds to 14–16 pt, meeting the default text size requirement (VVSG 2.0 7.1-G).
* **Contrast:** Medium, which is at least a 10:1 contrast for all informational elements, meeting the default contrast requirement (VVSG 2.0 7.1-C)

The voter can update the **Text Size** to Small, Medium, Large, or Extra-Large, which map to the four required discrete text sizes (VVSG 2.0 7.1-G). Changing the text size changes the size of all informational elements including buttons, icons, and layout (VVSG 2.0 7.1-H) because all such elements are sized relative to the base font size. The font is always sans-serif (VVSG 2.0 7.1-J).

If there is too much content on a page to fit all on screen at once, which happens most commonly in large or extra-large text size, the interface introduces a large `More` button to indicate there are more contest options to scroll through. The interface never lays out content in a way which requires horizontal scrolling.

The voter can update the **Contrast** from medium contrast to low contrast, high contrast with black background, or high contrast with white background corresponding to the required contrast options (VVSG 2.0 7.1-D). The contrast changes apply to all elements on screen.

In addition to text, color and icons are used on screen to guide voters. In conformance with color conventions (VVSG 2.0 7.1-E), red indicates danger, yellow indicates warning, and green indicates success. For example, choosing to spoil one's ballot is a red button. Purple is generally used as the primary color to indicate the recommended next step. In high contrast modes, the interface is entirely black and white to support the 20:1 contrast ratios. Icons are used on buttons to provide an additional visual cue, but are always paired with text (VVSG 2.0 7.3-L).

Ending a voting session will automatically reset all display settings to defaults (VVSG 2.0 7.1-A). The voter can change or reset the display settings to defaults at any time (VVSG 2.0 7.1-B).

In visual mode, when a voter makes a selection it is indicated in three ways:

* Highlighting the selection in a contrasting color
* Updating the icon from an unchecked to a checked box
* Decrementing the number of remaining votes allowed shown on screen

Once a voter has used all their votes in a race, the progress button at the bottom of the screen to advance to the next race is also highlighted to encourage the voter to proceed.

### Touch Interaction Mode

Voters usually choose to use the touchscreen to vote. The voter taps buttons to move between contests and through the stages of the voting flow. The voter taps list items on each contest page in order to make selections. Touch areas never overlap and are sized to meet the required minimums (VVSG 2.0 7.2-I). Touch areas require that the user's touch begins and ends within the touch area to activate, meaning that dragging a finger across a touch area will not activate the touch area, in order to avoid accidental activation (VVSG 2.0 7.2-H).

When there is more content on a page than can fit on one screen, the voter can scroll through the screen in one of two ways. First, they can tap the `More` button which acts as both the visual indicator that there are more contest options or contests. Second, they can use a swiping motion on the screen to move up or down. Swiping to see more contest options or contests is VxMark's only touch screen gesture. It cannot be used horizontally to navigate between contests or pages (VVSG 2.0 7.2-E).

### Audio Tactile Mode - Accessible Controller

VxMark has a permanently attached accessible controller that can be used to navigate the ballot instead of using the touchscreen directly. The left and right buttons are used to navigate between contests and other screens while the up and down buttons are used to navigate between contest options or contests within each screen. The controller has a help button which will navigate to a help interface that explains the function of each button on the controller when pressed.

The currently focused element on screen is highlighted in visual mode or read aloud in audio mode. When navigating through selections on a screen large enough to be scrollable, the screen will automatically scroll to keep the focused element in view.

The accessible controller works by sending keyboard events to the application. The events are translated into focus movements and settings adjustments by the frontend.

### Limited Dexterity Mode - PAT Input

VxMark has a PAT input port into which a voter can plug in their own two-switch adaptive input such as a sip-and-puff device. When a PAT input is attached during a voting session, VxMark will enter a calibration flow where the voter will map their two inputs to "move" and "select."

Once calibrated, the voter can use the two inputs to navigate through the ballot. The "move" input advances the focus on screen to the next element and the "select" input is the equivalent of a tap in touch interaction mode. Just as with the accessible controller, the currently focused element on screen is highlighted in visual mode or read aloud in audio mode.

The PAT input is integrated with the application via an X-keys USB switch. The X-keys device listens to signals from the PAT jack and converts them to keyboard events that are sent to the application. The X-keys behavior is programmed by VotingWorks during production.

### Audio Format

As an alternative to the visual formats, the voter can listen to their ballot in an audio format. VxMark includes a headphone port and headphones which, when attached, will automatically play audio to guide the voter's ballot navigation. The audio includes information about the election, contests, and contest options equivalent to the information displayed on screen in visual mode. The audio also includes prompts and explanations for how to navigate the ballot that are equivalent to the cues in layout and highlighting on screen in visual mode. These instructions include but are not limited to:

* how to start voting
* how to make selections in a contest
* how to navigate the review screens
* how to use the accessible controller

The voter can adjust volume up and down with buttons on the accessible controller and adjust speech rate from the on-screen audio settings. Volume and rate defaults and options are calibrated to meet the volume and rate requirements (VVSG 2.0 7.1-K). The voter can also pause and resume audio with a button on the accessible controller.

### Language Support

VxMark supports switching the language for the current voting session to any language supported in the current election package. When the language is changed, all text on the ballot, all text shown on screen, and text read in audio mode to guide the voter will switch to the new language. When a right-to-left language such as Arabic is selected, the on-screen layout is mirrored to render right-to-left. The language can be changed at any time during a voting session. The language selection resets automatically after each voting session or can be reset by the voter at any time.

If a language other than English is set when printing a summary ballot, the ballot will show all information in both the current language, for the purpose of the voter's review, and in English, for ease of adjudication and audits.

## Ballots & Ballot Settings

VxMark can be configured to print one of two types of ballots: summary or bubble ballots. The print mode setting can be changed in the [election-package](election-package/ "mention").

Summary ballots list all the voter's selections and contain a QR code with the selections encoded. The format is detailed in [machine-marked-ballots.md](machine-marked-ballots.md "mention") in the VxSuite technical data package. Summary ballots are only printed on-demand.

VxMark can alternatively be configured to print [hand-marked-ballots.md](hand-marked-ballots.md "mention") in two modes: print and mark entire ballot or mark selections on pre-printed ballots. The print and mark entire ballot mode uses a blank sheet of paper to print the entire ballot and mark the bubbles with the voters' selections. The mark selections on pre-printed ballots mode marks bubbles with voters' selections onto pre-printed ballots loaded in the printer.

The positions of each bubble, for each ballot style, are included in the election package. Those positions are used by VxMark to print ovals over the bubbles for each of the voter's selections. Using bubble ballots allows ballots marked by VxMark to match bubble ballots marked by hand. Note that pre-printed bubble ballots must be inserted into the printer in the correct orientation for the bubbles to be properly filled.

If the printed ovals are slightly offset from the bubble, an election manager can adjust the positioning of the ovals, in 0.5 mm increments, to the left, right, up or down.

### Blank Ballot Printing

If `allowPrintingBlankBallotsFromVxMark` is enabled in the system settings, poll workers can print blank ballots from VxMark while polls are open. The poll worker selects a ballot style from those available at the configured polling place and, if the ballot style is available in more than one language, a language. VxMark prints the pre-rendered ballot from the election package's [ballots file](election-package/#ballots) for that ballot style, precinct, and ballot mode, so the election package must include pre-rendered ballots. As with full-faced bubble ballot printing, test ballot mode is only available when the election package includes test ballots. Blank ballots are included in the printed ballot count and logged with the same print events as voted ballots.

When the Barcode Activation Mode is set to "Print Ballot", scanning a ballot style barcode opens this screen with the ballot style and precinct pre-selected. See [#barcode-ballot-activation](vxmark-function.md#barcode-ballot-activation "mention").

## Printer Management

VxMark prints ballots via an attached printer. The supported printer is the HP LaserJet Pro 4001dn. VxMark exports reports as PDFs so, in the event of a printer failure, reports will always be available.

VxMark interfaces with the printer through CUPS, the open-source printing system developed by Apple and installed on the VxSuite Debian operating system. When a printer is attached, it is registered with the CUPS server and made available to the application. VxMark is able to send print jobs to the printer via CUPS commands. The HP LaserJet Pro does not require any additional third-party or in-house driver because it supports the Internet Printing Protocol (IPP), which CUPS then utilizes.

When a print job is submitted via CUPS, CUPS sends it to the printer using IPP. VxMark waits until CUPS reports it has successfully sent the entire job to the printer, at which point it logs success and increments the ballots printed count. If the printer is disconnected before CUPS can send the entire job, VxMark logs the failure and displays an error message on screen. In these cases, the printer may still print an incomplete document or error code. Whenever the printer is disconnected, any pending jobs are cancelled to avoid unexpected prints on reconnection.

If the printer is disconnected or is in a state that would prevent it from printing (e.g., it is jammed, there is no paper, or the paper tray is open) while polls are open, VxMark blocks a voting session from starting or continuing. If one of these blocking issues is hit while a voter's ballot is printing, that issue may be easily recoverable without loss of the ballot (e.g., by loading more paper) or may have created an unusable ballot (e.g., a jammed incomplete print) that must be spoiled. The error message directs the voter toward poll worker help to assess and resolve the issue.

If the printer detects low toner, a warning is displayed but printing is not blocked.

{% hint style="info" %}
VxMark can only connect with one printer at a time and always connects with the first attached printer.
{% endhint %}

## Data Handling

VxMark stores data on its solid state drive and reads and writes data only through its USB port and printer (VVSG 2.0 3.1.6-D.5, D.6).

### Data in Memory

VxMark stores the following on its solid state drive:

* The election package it was configured with, including the election definition, system settings, translations, and audio files
* Its election session state: the selected polling place, the ballot mode, the polls state, the printed ballot count, and settings an election manager changes on VxMark, such as the Barcode Activation Mode
* The results of diagnostic tests
* Log events

Voter selections are held only in memory during a voting session and are not stored, as described in [#voter-privacy](vxmark-function.md#voter-privacy "mention"). Unconfiguring VxMark removes the election package and the election session state.

### Data Input and Output

Each data transfer is initiated by a user action:

* **Election package:** An election manager configures VxMark by inserting a USB drive holding a signed election package exported from VxAdmin. VxMark verifies the package's signature before importing it.
* **Printed ballots:** VxMark prints a voted ballot when the voter selects to print it at the end of a voting session, and a blank ballot when a poll worker prints a blank ballot (see [#blank-ballot-printing](vxmark-function.md#blank-ballot-printing "mention")).
* **Logs:** An election manager or system administrator saves logs to a USB drive.
* **Readiness report:** An election manager or system administrator saves the readiness report to a USB drive from the diagnostics interface.

{% hint style="info" %}
**User Manual Reference:** [Retaining and Removing Files - VxMark](https://app.gitbook.com/s/Blk9V7L3xSoGDrocz6MA/vxmark/retaining-and-removing-files "mention")
{% endhint %}
