REAME for TKT for OS/2
pgwb  17-aug-2001

Author: Pieter Bras
pbras@pobox.com

This DOS program installs itself as a TSR and will prevent other DOS programs
that poll the keyboard from hogging the CPU, when running under OS/2 versions
2.0 and later.  It may be run from within a batch file such as AUTOEXEC.BAT,
or from the command line.  It will attempt to determine if it has already
been installed, and if so, will avoid installing itself multiple times.
Once installed, the program can be commanded to uninstall itself.

The program operates by intercepting INT 16h calls (BIOS keyboard service)
that request keyboard status (functions AH = 01h and 11h) and yielding the
rest of the time slice to OS/2.  This is sufficient to prevent many (but not
all!) DOS programs from hogging the CPU.

WARNING: some programs, for instance poorly-written DOS comm programs, may
suffer degraded performance if this TSR is installed.

Usage:
	TKT				installs the TSR
	TKT U				uninstalls the TSR (if installed)

The option character is case-insensitive: either U or u will work.
NOTE: there should be exactly one space preceding the option character.

WARRANTY DISCLAIMER

This is no warranty for TKT.  If you have any problems using this program,
then your only recourse is to stop using it.  The author disavows
responsibility for any problems that may arise from its installation/use.

<eof>
