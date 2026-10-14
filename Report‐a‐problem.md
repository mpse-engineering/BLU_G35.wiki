<!-- Public template for the GitHub repo (templates/USER_REPORT_TEMPLATE.md).
     Copy this entire file into your new issue, rename the issue title to
     match your problem, fill every line, delete nothing. -->

## Your kit build

- how you got the kit:
  - [ ] git clone — record both: `git rev-parse HEAD` = ____________________________
        and the tag/branch you have (`git describe --tags`): ____________________________
  - [ ] ZIP — the exact ZIP filename: ____________________________
  - [ ] tarball from the maintainer directly — its sha256 (all 64 chars): ____________________________
- `./verify.sh` verdict (it prints ALL CHECKS PASS on healthy copies;
  works inside a git clone as-is):
  ____________________________

## Your hardware

- phone model (`adb shell getprop ro.product.model`): ______________
- firmware build ID (`adb shell getprop ro.build.display.id`): ______________
- step02 fingerprint line (the exact line prepare.sh/step02 printed and
  accepted on your copy): ____________________________

## Your OS / USB

- distro (`head -1 /etc/os-release`): ______________
- kernel (`uname -r`): ______________
- guide chapter 4 done (USB access ruled sane)? yes/no: ____

## What happened

1. Script + step number that failed: ____________________________
2. Last ~30 terminal lines, verbatim (no screenshots of text):
   ```
   (paste here)
   ```
3. Log filename in logs/ (the file itself, not pasted text, for the
   issue attachment): ____________________________
4. Did insurance complete green in this workspace before the failure?
   yes/no: ____
5. If a root step: did the Magisk app show "Installed"? Version?
   ____________________________

## Phone state now

- boot loops? yes/no: ____
- reaches stock home screen? yes/no: ____
- `adb devices` sees it? yes/no: ____
- download mode reachable (power off ~10 s, hold VOL_UP, plug USB)?
  yes/no: ____

## Your judgement

One sentence, what you think went wrong:
____________________________

## Privacy (rule, not suggestion)

No personal data, account names, IMEI, or serials in the issue. The
kit's `logs/` files contain partition fingerprints, not personal data —
paste/attach those freely. Replace anything personal with `[redacted]`
before posting.
