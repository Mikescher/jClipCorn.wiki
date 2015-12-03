There are multiple ways to export your database in different formats:

###Plain text export (\*.txt | \*.json | \*.xml)

Via "*Database*" -> "*Export database as text*" you can export your in different plain text formats.  
This feature is meant for sharing your database with other people in a human readable format.
You can **not** re-import these files into jClipCorn.

![export-text](FILES/export-text.png)

###Series episode guides (\*.txt)

In the series preview window you can create an episode guide for the series.

For example:
~~~

###########################
##                       ##
##      Constantine      ##
##                       ##
###########################

        Staffel 01 (2014)
#################################

  > [01] Non Est Asylum (42 min)
  > [02] The Darkness Beneath (42 min)
  > [03] The Devil's Vinyl (42 min)
  > [04] A Feast of Friends (42 min)
  > [05] Danse Vaudou (42 min)
  > [06] Rage of Caliban (42 min)
  > [07] Blessed Are the Damned (42 min)
  > [08] The Saint of Last Resorts (Part 1) (42 min)
  > [09] The Saint of Last Resorts (Part 2) (42 min)
  > [10] Quid Pro Quo (42 min)
  > [11] A Whole World Out There (42 min)
  > [12] Angels and Ministers of Grace (42 min)
  > [13] Waiting for the Man (42 min)

~~~

###XML Backup (\*.jxmlbackup)

You can export your whole database as an *jxmlbackup*. This file can also be imported again.

It is not recommended to use this as backups, use the [backup manager](Manage backups.md) to create and organize your database backups.

But jxmlbackup is a really simple format (it's a zip file with the the database as an xml file and the covers as png files). So it guarantees that you will always get your data in a format that you can access. (for example when you need to migrate to another program)

###Single element export (\*.jsccexport)

You can export a single movie/series with over the context menu -> "*Export movie/series*".

This feature is intended to give other people the metadata for your movies, they can import the *jsccexport* file into their database.

>**Note**:  
>*Obviously* they also need the movie file, this contains only the jClipCorn metadata.

Over the main menu -> "*File*" -> "*Open file*" you can import the exported movie/series into your database.

###Multiple elements export (\*.jmccexport)

YOu can also export multiple elements (movies and/or series) together.  
To do this click on "*add to export list*" in the context menu of an movie or series. You will see a list of to-export-movies.

![export-list](FILES/export-list.png)

Add more elements the same as you added the first one and then click on export.

You can import these files the same as a single export file ("*File*" -> "*open file*")

![import-multiple](FILES/import-multiple.png)

###Backup files (\*.jccbkp & \*.jcbkpinfo)

The [backup manager](Manage backups.md) creates *jccbkp* files as database backups.
Normally you can restore them via the backup manager, these are simply the **ClipCornDB**-folder as an zip-archive.