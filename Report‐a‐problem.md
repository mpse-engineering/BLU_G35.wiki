% BLU G35 kit — issue report
% (copy this whole file, rename it, fill every line; delete nothing)

## Your kit build
kit build / tarball sha256 (from `sha256sum blug35_unlock_kit.tar.gz`):
  ____________________________

which edition (Publish / DevKit): ______________

## Your hardware
phone model (`adb shell getprop ro.product.model`): ______________
firmware build ID (`adb shell getprop ro.build.display.id`): ______________
firmware fingerprint (the exact line step02 printed and accepted):
  ____________________________

## Your OS
Linux distro + version (`cat /etc/os-release` first line): ______________
kernel (`uname -r`): ______________
how USB is ruled usable (chapter 4 done? yes/no): ______

## What happened
1. Which script / step number: ____________________
2. What the terminal showed on failure (paste the last ~30 lines,
   verbatim, inside this fenced block — no screenshots of text):
   ```
   (paste here)
   ```
3. Did the script leave a log in logs/? Its filename:
   ____________________
4. Was the step before it INSURED (green, no warnings)? yes/no: ______
5. If it was the root step: did the phone show the Magisk app's
   "Installed — version" line, and which version?
   ____________________

## Phone state now
boot loops? yes/no: ______
reaches stock home screen? yes/no: ______
`adb devices` shows it? yes/no: ______
download mode reachable (power off, hold VOL_UP, plug USB)? yes/no: ______

## Your judgement (we do not assume it — but you saw it first)
what you think went wrong, in one sentence:
  ____________________________

## Privacy rule
Do not paste personal data, account names, IMEI or serials. The kit's
logs contain partition fingerprints, not personal data — paste those
freely. Replace anything personal with `[redacted]` before posting.
