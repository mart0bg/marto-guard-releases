# Lynx Defender – Privacy notice

Version 2.3 - effective 13 December 2026

Lynx Defender (formerly Marto Guard, PCP Patrol and PC Cleaner) is created and developed by Martin Kuzmanov.

**Summary:** Lynx Defender does not collect, sell or send information about you. If it crashes or uses too much of your computer, it can send the Author an anonymous problem report (you can see exactly what is in it, and turn it off). To check for malware it can ask public threat databases about file fingerprints and server addresses - never your files, documents or personal details. To check for updates it asks GitHub for the latest version number. You can turn both off.

## 1. NO DATA COLLECTION BY THE AUTHOR

Lynx Defender has no accounts, no analytics, no advertising and no tracking. The only thing that can reach the Author is a problem report (section 3a), which contains nothing that identifies you.

## 2. ONLINE LOOKUPS (CAN BE TURNED OFF)

When "Check unknown files and connections against online databases" is on (Settings), Lynx Defender sends the following to the services listed in THIRD-PARTY-NOTICES.txt:
- the fingerprint (MD5, SHA-1 or SHA-256 hash) of program files it does not recognise. A hash is a short code calculated from a file; the file cannot be rebuilt from it. File contents, file names and folder names are not sent;
- the internet addresses (IP addresses and host names) of servers that programs on your computer are connected to, to check them against lists of known malicious servers;
- your own API key, only to the service it belongs to, if you entered one.

Like any internet request, these services can see your computer's public IP address. Their handling of requests is covered by their own privacy policies. When online lookups are off, Lynx Defender only checks files on your computer and with Microsoft Defender.

## 3. UPDATE CHECKS (CAN BE TURNED OFF)

When "Check for new versions once a day" is on (Settings), and whenever you click "Check for updates", Lynx Defender asks GitHub (github.com, owned by GitHub, Inc.) for the latest published release. Nothing about you or your computer is included in the request; like any internet request, GitHub can see your computer's public IP address. If you choose to update, the new setup is downloaded from GitHub and its fingerprint is checked before it runs.

The Microsoft Store version does not check GitHub: the Microsoft Store installs its updates (Microsoft's own terms apply to the Store).

## 3a. PROBLEM REPORTS (CAN BE TURNED OFF)

When "Send problem reports automatically" is on (Settings, on by default), Lynx Defender sends a report to the Author when it crashes, or when it uses an unusual amount of CPU or memory, or starts many helper programs, while no scan is running. You can also send one yourself with "Send report". A report contains: the Lynx Defender and Windows versions, the processor model, the amount of memory and number of processors, the error details, Lynx Defender's own CPU and memory use, the helper programs it started (such as PowerShell or Microsoft Defender's scanner) and how long they ran, the last lines of its security log, a random report id (made on your PC, so reports from one PC can be grouped - it is not linked to you), and any message you typed. Before it is sent, your Windows user name, computer name, user folder paths and e-mail addresses are replaced with placeholders. File contents and documents are never included; the security log lines can contain names of programs and files that Lynx Defender found. Click "Preview" in Settings to see a report before it is sent.

Reports are sent as issues to a private GitHub repository that only the Author can read (GitHub is operated by GitHub, Inc.; like any internet request, GitHub can see your computer's public IP address, which is not included in the report). At most a few automatic reports are sent per day, and each problem only once per version. A copy of each report is kept in %LOCALAPPDATA%\Lynx Defender\reports. The Author uses reports only to find and fix problems in Lynx Defender, does not sell or share them, and deletes them when they are no longer needed for that.

## 4. MICROSOFT DEFENDER

Lynx Defender starts Microsoft Defender scans and reads Defender's status and detections on your computer. Defender's own cloud protection and sample submission are Microsoft features with Microsoft's privacy terms; Lynx Defender does not send anything to Microsoft itself.

## 5. LINKS YOU CHOOSE TO OPEN

If you choose "Look it up on VirusTotal", your browser opens the VirusTotal web page for that file's fingerprint. Nothing is uploaded.

## 6. WHAT IT READS ON YOUR COMPUTER

To do its job, Lynx Defender reads - on your computer only - file and folder names, sizes and digital signatures, the list of installed programs, startup entries, scheduled tasks, services, browser settings and extensions, network settings and open network connections, Windows security settings, disks and partitions, and parts of the Windows registry. This information is shown to you on screen and is not sent anywhere, except the fingerprints and addresses described in section 2 and the problem reports described in section 3a.

## 7. WHAT IT STORES ON YOUR COMPUTER

Lynx Defender keeps files for its own use in %LOCALAPPDATA%\Lynx Defender:
- settings.json, security.json   your choices (API keys are encrypted with your Windows account)
- never-touch.json               your "Never touch" list
- checkup-undo.json              what each security fix changed, so it can be undone
- logs\                          a record of what was found, removed, restored or changed (including partition changes), and error details
- reports\                       copies of the problem reports (section 3a)
- registry-backups\              copies of registry entries taken before they were removed

and in %ProgramData%\Lynx Defender:
- Quarantine\                    the items you removed, stored so they cannot run, until you delete them
- WinRE-backup\                  a copy of the Windows recovery image, made before the recovery partition is moved or removed

When you update from Marto Guard or PCP Patrol, these files are moved from the old folders to the new ones. They stay on your computer. Uninstalling Lynx Defender deletes all of them, including everything in Quarantine.

## 8. CHILDREN

Lynx Defender does not knowingly collect information from anyone, including children.

## 9. CHANGES

If this notice changes, the new version will be included with the new version of Lynx Defender.

## 10. CONTACT

Questions about privacy can be sent to the Author, Martin Kuzmanov, through the support page:

https://github.com/mart0bg/marto-guard-releases/issues
