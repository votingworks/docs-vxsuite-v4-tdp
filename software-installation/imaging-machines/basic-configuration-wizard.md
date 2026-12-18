# Basic Configuration Wizard

If this is the first time that a VotingWorks application has been installed to a machine, the machine boots into a basic configuration wizard. If the machine has been previously configured with a certified VotingWorks application of the same type, this wizard is skipped.

Most of the steps are self-explanatory; "Step 1: Set Machine ID", "Step 4: Create Machine Cert", on VxAdmin, "Step 5: Set Machine State", and, on VxAdmin and VxCentralScan, "Step 7: Network Configuration" are explained below.

## Setting Machine ID

The machine ID must be unique for each machine. Many machines have a physical placard on them indicating the machine ID. Use that ID here.

## Creating Machine Cert

On VxAdmin, the wizard first prompts for a jurisdiction:

{% code overflow="wrap" %}
```
Enter a jurisdiction ({state-2-letter-abbreviation}.{county-town-etc}, e.g., ca.los-angeles or vx.test for test/demo machines):
```
{% endcode %}

{% hint style="info" %}
SLI should use `co.sli`.
{% endhint %}

Then, on all machines, the wizard displays this prompt:

{% code overflow="wrap" %}
```
Insert a USB drive into the machine. Press enter once you've done so.
```
{% endcode %}

Insert a USB drive designated for this purpose, referred to below as the VxCertifier USB drive.

After the VxCertifier USB drive is inserted, a certificate signing request, `csr-<machine-id>.pem`, is written to the `certs/` directory on it. For VxAdmin and VxCentralScan, a second certificate signing request, `csr-<machine-id>-strongswan.pem`, is also written there, for the certificate that authenticates local network connections (see [networking.md](../../system-security-auditing-and-logging/system-security-architecture/networking.md "mention")). Both requests are written for every VxAdmin and VxCentralScan, whether or not local networking is turned on later in the wizard. The wizard then displays this prompt:

{% code overflow="wrap" %}
```
Remove the USB drive, take it to VxCertifier, and bring it back to this machine when prompted. Press enter once you've re-inserted the USB drive.
```
{% endcode %}

Because the machine is certified at a facility other than a VotingWorks facility, the USB drive cannot be taken to VxCertifier, the VotingWorks certification terminal. Use the following remote certification process instead:

1. Remove the VxCertifier USB drive and find the `csr-<machine-id>.pem` file inside the `certs/` directory on it. For VxAdmin and VxCentralScan, also find the `csr-<machine-id>-strongswan.pem` file in the same directory.
2. Share the certificate signing request file or files with VotingWorks. These files do not contain any private information, so they can be shared over the internet, e.g., via email.
3. Wait for VotingWorks to prepare a certificate from each request and send it back: a `cert-<machine-id>.pem` file, and for VxAdmin and VxCentralScan, a `cert-<machine-id>-strongswan.pem` file as well. These files also do not contain any private information, so they can be shared over the internet.
4. Copy the `cert-<machine-id>.pem` file, and for VxAdmin and VxCentralScan the `cert-<machine-id>-strongswan.pem` file, onto the VxCertifier USB drive, in the same `certs/` directory that contained the certificate signing requests.
5. Re-insert the USB drive into the machine and press Enter. The wizard continues.

## Setting Machine State

On VxAdmin, the wizard then prompts for the machine state:

{% code overflow="wrap" %}
```
Enter Machine State (e.g. MI, or DEMO for test/demo machines; press enter for <default>):
```
{% endcode %}

The default is the state from the jurisdiction entered earlier, or `DEMO` for `vx.test`. Press Enter to accept it, then enter `y` to confirm. VotingWorks can change the machine state later from the vendor menu.

On VxAdmin, the next step is to program the first system administrator card. Record the displayed PIN.

## Configuring Local Networking

On VxAdmin and VxCentralScan, the wizard then asks whether to turn on local networking:

{% code overflow="wrap" %}
```
Should local networking be enabled? (y/n)
```
{% endcode %}

Enter `y` to turn on local networking, on VxAdmin for multi-station adjudication or on VxCentralScan for sending cast vote records (CVRs) to a host VxAdmin. Enter `n` for a machine that does not use local networking. The setting persists across software installations, and VotingWorks can change it later. How local network connections are restricted and authenticated is described in [networking.md](../../system-security-auditing-and-logging/system-security-architecture/networking.md "mention").

On other machines, no steps remain after the machine cert. After the last step, the wizard prompts to reboot, and the machine reboots into the application.
