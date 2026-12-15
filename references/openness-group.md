<!-- ====================== BEGIN NAV INDEX ====================== -->
<!-- NAV INDEX — auto-generated symbol map (refresh via the navindex skill: https://github.com/Codyte/navindex) -->
<!--   L12     221B  For the Windows administrator: the `Siemens TIA Openness` group -->
<!--   L17     648B  What is being asked -->
<!--   L37     393B  Why Siemens requires it -->
<!--   L44     569B  What it does not grant -->
<!--   L53     574B  The rest of the setup needs no administrator -->
<!--   L63     398B  If the answer is no -->
<!--   L70     253B  What this project is -->
<!-- ======================= END NAV INDEX ======================= -->

# For the Windows administrator: the `Siemens TIA Openness` group

*Forward this page to whoever administers the machine. It is the one step a user cannot do alone,
and it is where most installations of this tool stop.*

## What is being asked

Add a user to the local Windows group **`Siemens TIA Openness`**, which the TIA Portal installer
itself creates. That is the whole request.

```powershell
# elevated shell, on the machine that has TIA Portal installed
Add-LocalGroupMember -Group "Siemens TIA Openness" -Member "<DOMAIN>\<user>"
```

The user then has to **log off and log back on**. A Windows access token is stamped at logon and
never picks up a group added afterwards, so "it still doesn't work" almost always means the session
was never restarted.

Verify without changing anything:

```powershell
Get-LocalGroupMember -Group "Siemens TIA Openness"
```

## Why Siemens requires it

Openness is Siemens' own automation interface for TIA Portal — the same one used by their examples
and by third-party engineering tools. Siemens gates it behind this group so that *installing* the
Portal does not by itself let any process on the machine drive it. Membership is the supported,
documented way in; there is no flag or config file that replaces it.

## What it does not grant

- **No new privilege on the machine.** It is a plain local group with no rights attached beyond the
  Openness check. It is not `Administrators`, and it does not elevate anything.
- **No network exposure.** Openness is a local, in-process API against a TIA Portal running on that
  same desktop. Nothing listens on a port and nothing is sent anywhere.
- **No access to projects the user could not already open.** Openness drives the Portal as that
  user, with that user's file permissions. It automates the clicks; it does not bypass them.

## The rest of the setup needs no administrator

Two of the three gates are per-user and the installer script handles them:

- The **Openness whitelist** (`HKLM\SOFTWARE\Siemens\Automation\Openness\<ver>\Whitelist`) records
  which executable may attach, by path and file hash. `scripts/init.ps1` registers a scheduled task
  that writes it with the user's own elevated token — one UAC prompt at install time, none after.
- The **session rule** (the CLI must run in the same interactive session as the Portal UI) is a
  Windows boundary the tool routes around by itself.

## If the answer is no

The tool cannot work without the group — that is Siemens' gate, not this project's. `scripts/init.ps1
-Check -Json` will keep reporting `openness-group` as the blocking gate, in a form that is safe to
paste into a ticket: it carries the gate list, the OS and the Openness layout, and no user or
machine name (CI fails the build if local identity leaks into that report).

## What this project is

An independent CLI, licensed under the terms in LICENSE.md. Not affiliated with or endorsed by Siemens AG, and it ships no
Siemens binaries — the Openness assemblies are read from the local TIA Portal installation at
runtime.
