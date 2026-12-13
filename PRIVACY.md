# Privacy policy

This policy applies to Music Zamlr, the desktop program for Windows and Linux
in this repository. Last change: 13 December 2026.

## Summary

Music Zamlr runs only on your computer. It sends no data over the network. It
has no account, no telemetry, no crash reports, and no update check. I do not
collect, receive, sell, or share data about you or your music. All the data
that the program keeps stays in files on your computer, and you can delete
those files at all times.

## What the program reads

- The folders that you add as collections, and the audio files in them. The
  program reads the tags, the technical data, and the contents of each file.
- The destination folder that you select for an import.
- The settings that you save on the **Settings** tab.

The program does not read your other folders.

## What the program keeps

The program keeps its data in one folder:

- On Windows: `%APPDATA%\com.zamlr.music`
- On Linux: `~/.local/share/com.zamlr.music`

That folder contains the database and the log.

The database, `music.db`, contains:

- The name of each collection, the path of its root folder, and the time of
  its last scan.
- For each audio file: the path, the file name, the size, the time of the last
  change, and the tags (title, artist, album, track number, and year).
- For each audio file: the technical data (format, bit depth, bitrate, sample
  rate, and duration).
- For some audio files: a hash of the file and an acoustic fingerprint of the
  first two minutes of the sound. The program makes these only when a
  comparison needs them.
- The order of the formats from the **Settings** tab.

The log, `logs\music-zamlr.log`, contains:

- The start and the stop of the backend program, its port, and the path of
  the database.
- The changes to the database when a new version starts for the first time.
- One line for each request from the window to the backend program. The line
  gives the time, the address `127.0.0.1`, the request, and the result.
- Warnings and errors. A warning or an error can contain the path of an audio
  file or of a folder.

The program writes no tags, hashes, or fingerprints into the log. When the
log becomes larger than 1 MB, the program starts a new log file. It keeps the
three newest old log files and deletes older ones.

## Other files

- **Import logs.** Each import writes a file into the destination folder that
  you selected. The file name starts with `import_log_`. The file lists each
  file operation of the import, with the paths of the files and the result.
- **Window files.** On Windows, the window uses Microsoft Edge WebView2. WebView2
  keeps its own working files in `%LOCALAPPDATA%\com.zamlr.music`. Music Zamlr
  does not write its data into that folder. On Linux, the window uses WebKitGTK,
  which can also keep its own working files.

## What the program sends

The program sends nothing over the network. The window and the backend program
connect to each other only on your computer, through the address `127.0.0.1`.
The backend program accepts no connections from other computers.

The program compares acoustic fingerprints on your computer. It does not send
them to an online service such as AcoustID.

One exception applies to the installation on Windows. If Microsoft Edge
WebView2 is missing, the installer downloads it from Microsoft. That download
sends no data from Music Zamlr. Microsoft's privacy statement applies to the
download.

## How long the program keeps your data

The program keeps your data until you delete it:

- When you remove a collection, the program deletes the data of that
  collection from the database. The files in the folder of the collection stay
  where they are.
- When you uninstall the program, the data folder stays. On Windows, the
  uninstaller shows the option **Delete the application data**. Select it to
  delete the data folder too.
- The import logs stay in the destination folders until you delete them.

## How to delete your data

1. Close the program.
2. Delete the data folder:
   - On Windows: `%APPDATA%\com.zamlr.music`
   - On Linux: `~/.local/share/com.zamlr.music`
3. On Windows, delete the folder `%LOCALAPPDATA%\com.zamlr.music` too.
4. To delete the import logs, delete the `import_log_` files in your
   destination folders.

The program then has no data about your collections. If you start it again, it
starts with no collections.

## When you send data

The program never sends its log. When you report a bug, the bug report form
asks for the log. Examine the log before you attach it, because it can contain
the paths of your files and folders. A bug report on GitHub is public.

## Changes to this policy

A change to this policy comes in this file. The date at the top of the file
shows the last change.

## Contact

For a question about this policy, open an issue in this repository.
