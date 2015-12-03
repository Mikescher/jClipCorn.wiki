Sometimes you watch episodes or movies and can't update their state in jClipCorn.

In such cases you can write in an plain text file when and what you have watched so you can later import this data in jClipCorn.

Under the menu item "*Extras*" -> "*parse watch-data*" you can parse such an textfile, preview the changes and apply them:

![parse-watchdata](FILES/parse-watchdata.png)

The format of these watch-data files is quite simple:

~~~
SerienName [S01]
	01.1.12: E01
	02.12: E01, E02, E03
	03.12.12: E04-09, E11   // Use a range of Episodes
	11.12.12: E10, E11-E15
SerienName [S02]
	03.03: E-07  //set to unviewed
MovieName
SerienName      //Use first and only Season
	01.1.12: 01, 2, 4 // Directly use EpisodeNumbers
~~~

You can set movies and episodes (single episodes or whole episode-ranges) to viewed or not viewed.

An file could for example look like this:

~~~
Constantine [S01]
	26.11.14: E01, 02, 03, 04
	03.12.14: E05

The Prestige: Die Meister der Magie
28 Days Later I - 28 Days Later...
Bad Neighbours //[Thumbs up]
Transcendence
Edge Of Tomorrow //[Thumbs Up]
Divergent I - Divergent
~~~
*(These are just a few example movies/series I queries from google)*