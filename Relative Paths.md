For movie and series file names you can either use a normal absolute path. Or an ClipCorn-relative path.  
If you have activated the setting *"Automatically make paths relative"* New movies and series will automatically become relative paths.

In relative paths there can be the following keywords:

###Self relative paths

The keyword `<?self>` references the path of the jClipCorn executable. With it paths become relative to the jClipCorn folder.

Because it is recommended to put the movies in the same folder as the jar file, all paths should look like these:

~~~
<?self>2012.avi
<?self>American Gangster.mkv
<?self>Batman Begins (Part 1).divx
~~~

###Drive relative paths

Under Windows we have a problem with files on different external drives. We can't use the drive letter because it is prone to changes.  
The solution is to identify a drive by it's name and make the path relative to the drive root.  
Be careful that this means you cannot change the drive name without invalidating the file names.
In such a case use the "*Move series*" function to repair the broken paths.

If you have series on an different external drive your paths should look like this:

~~~
<?vLabel="Hektor">My Series\Code Geass\R1\S01E01 - The Day a New Demon was Born.avi
<?vLabel="Hektor">My Series\Code Geass\R1\S01E02 - The White Knight Awakens.avi
<?vLabel="Hektor">My Series\Code Geass\R1\S01E03 - The False Classmate.avi
~~~

Drive relative paths look like an kinda ugly work around, but they have proven robust and you only need them is you have splitted your data across multiple external drives.