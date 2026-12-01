# DISCLAIMER

This repository is a **private archive** of a first-semester systems-programming experiment.

## Do not run this code

`kidsgonnacry.cpp` is destructive. When compiled and executed it will:

- hide its console window;
- add an entry named `WinSysOptimizer` under `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`;
- spawn one thread per logical CPU;
- write 100 MiB files in a loop to `C:\Users\Public\SysCache_<n>\`;
- leave every file handle open, locking the files;
- keep running until the process is killed or the system becomes unstable.

It can fill the system drive and crash Windows. It has no off switch and no cleanup path.

## If it was ever run

1. Terminate the process (Task Manager).
2. Delete `C:\Users\Public\SysCache_*`.
3. Remove the `WinSysOptimizer` value from `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`.
4. Reboot to release any remaining file locks.

## Scope

Archived for personal reference and coursework history only. Not for distribution, not for use on any system you do not own, and not a supported project. The author accepts no liability for damage, data loss, or policy violations arising from use.

If you are reading this outside the author's account: this code should not have been shared with you. Do not compile or run it.
