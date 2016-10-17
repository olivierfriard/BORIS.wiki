_Please install the last available version of BORIS before reporting problems._

* **BORIS do not launch anymore**

    Delete the .boris file present in your home directory (c:\Users\joe\.boris for Windows or /home/joe/.boris for Linux) and try again.

* **Microsoft-Windows: BORIS do not start and the following error message is displayed:**

        The program can't start because api-ms-win-crt-runtime-l1-1-0.dll is missing from your computer.
        Try reinstalling the program to fix thix problem.

    * Cause
        * You are running a Windows version older  than Windows 10 and some libraries are not installed on your system.

    * Solutions:
        * Go to https://support.microsoft.com/en-us/kb/2999226 and install the update for Universal C Runtime corresponding to your system (version, 32/64 bits).
        * or upgrade your Windows to Windows 10.

* **The frame-by-frame mode is not working well with MTS video**

    * Cause:
        * FFmpeg is not able to extract exact frames from MTS video
    * Solution:
        * Re-encode the MTS video with BORIS (**Tools > Re-encode/resize video** )