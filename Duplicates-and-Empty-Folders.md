<p align="center"><img src="images/duplicates.png" width="900" alt="The duplicate finder with the first copy of each set kept"></p>

Two rows in [Insights](Insights) open a window of their own: **Duplicates** finds files with identical contents, and **Small and empty** lists the folders with nothing in them. Both work on the scan you have open, both tick what you choose, and both delete to the Recycle Bin and update the map afterward.

## Duplicates

**Find duplicates…** on the Duplicates row opens the finder. Pick a minimum size and press **Find duplicates**.

**How it searches.** Files are grouped by size first, since only a size shared by two or more files can hold a duplicate. The files that share a size have their first 16 KB hashed, which splits most groups apart. Only the files that still match are hashed in full (SHA-256). So on most drives very little is read, and the reads run on several threads at once because opening a file costs more than reading its start. Hard links are the same file and are not counted; a file the search cannot read is left out of its set.

**The minimum size.** 64 KB, 1 MB (the default), 10 MB, 100 MB or 1 GB. Tiny files are many and rarely worth the time; raise the limit on a slow drive, lower it when you are hunting small things.

**While it runs.** A progress bar and a line that says which stage it is in (grouping by size, comparing the first bytes, reading whole files), how many files are done and how much has been read. **Cancel** stops it between files.

**The result.** Sets sorted by what deleting the extra copies would free, each with its copies, their folders and ages, and the hash in the tooltip of the size. Nothing is ticked to start with:

- **Keep the first of each** ticks every copy but the first (in path order) of every set.
- **Keep the newest of each** keeps the most recently modified copy.
- **Clear all ticks** starts over.
- Or tick by hand.

**Move checked to Recycle Bin** sends the ticked copies to the Recycle Bin after the usual confirmation. If every copy of a set is ticked, the confirmation says so first, since nothing of that file would be left. Afterward the list shows what is still duplicated, and the Duplicates row in Insights shows the sets, the extra copies and what could go, until the next scan.

## Empty folders

<p align="center"><img src="images/empty-folders.png" width="900" alt="The empty folders window"></p>

**Review empty folders…** on the Small and empty row lists every folder in the scan with no files in it at any depth. A folder that only holds other empty folders is listed once, as the topmost one, with the count of empty folders nested inside it; deleting it takes them along. A folder the scan could not read is never listed as empty, since it may hold anything.

Everything starts ticked. **Select all** and **Select none** are a click, each row has its own tick, and **Move checked to Recycle Bin** does what it says. The list is rebuilt from what is left.

## Notes

- Both windows describe the scan as it was made; a file added since the scan is not in it. F5 rescans.
- Deleting updates the map, the side panel and Insights without a rescan, the same as deleting from the map ([Cleaning up](Cleaning-Up)).
- A duplicate search is not saved with the scan; opening a saved scan starts with the row unsearched.
