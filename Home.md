<html>
<head>
<title>NAVO Spatial Indexing Study</title>
</head>
<body style="background-color: #202040;">

<center>
<div style="background-color: #ffff80; border: 1px solid #808080; text-align: left; width: 600px; padding:20px 50px 20px 50px; display: inline-block;">

<h2 style="color: #000080;">NAVO Spatial Indexing Study</h2>

<p>We are going to start updating these pages by copying over content, then rationalizing it all.
Please bear wit us.</p>

<p>This page is meant for internal use by the participants in the NAVO Spatial Indexing study
(it won't make much sense to anyone else).  At this point in the study we have identified
the various ways the astronomical community is using spatial indexing to help retrieve 
data (mostly from relational databases) and have developed code and datasets to help us
perform timing trade-off studies on parameters like the type of indexing (HTM vs HEALPix vs Q3C, etc.),
and optimum index bin size (arcsecond, arcminute, etc.), effect of search region size on speed,
and the relative times associated with database querying and data I/O.</p>


<p>This set of pages/documents captures the current state of the study:</p>

<p><ul>
   <li><a href="report.02.2016.txt"><b>report.02.2016.txt</b></a>&nbsp;&nbsp; The report we submitted in February on the status of the project.<p/></li>

   <li><a href="studyOutline.txt"><b>studyOutline.txt</b></a>&nbsp;&nbsp;  A write-up from 28 July 2016 meant to be a strawman outline for the final study.<p/></li>

   <li><a href="navo.tar.gz"><b>navo.tar.gz</b></a>&nbsp;&nbsp; All the code in one place:  HTM and HPX libraries; utility for adding HTM/HPX indices to 
   a table of locations; utility for turning a region specification into SQL fragments for inclusion in a query; and utilities for running a single cone
   search and large-scale timing tests against PostgreSQL.  C code, with Makefile and README.  Mostly self-contained, though the PostgreSQL search 
   utilities require the PostgreSQL libraries.<p/></li>

   <li><a href="tmass.csv"><b>tmass.csv</b></a>&nbsp;&nbsp; All 470 million 2MASS sources, but just 2MASS name, RA, and Dec.<p/></li>

   <li><a href="spatialIndexing.tar.gz"><b>spatialIndexing.tar.gz</b></a>&nbsp;&nbsp;  [OLD] Code for adding spatial index values (HTM and HEALPix based) to
   a table of locations.  C code, self-confined, with Makefile.<p/></li>

   <li><a href="tmass.csv"><b>tmass.csv</b></a>&nbsp;&nbsp; All 470 million 2MASS sources, but just 2MASS name, RA, and Dec.<p/></li>

   <li><a href="results.html"><b>results.html</b></a>&nbsp;&nbsp; A worked-through example of adding index values, loading into PostgreSQL, indexing using
   the DBMS B-Tree, and running a spatial query.<p/></li>

   <li><a href="timingTests.html"><b>timingTests.html</b></a>&nbsp;&nbsp; Initial results of running a couple of million queries agains the 470 million 2MASS
   table in PostgreSQL with two different scale indices (both HTM and HEALPix).<p/></li>

   <li><a href="searchDB.tar.gz"><b>searchDB.tar.gz</b></a>&nbsp;&nbsp;  [OLD] Code for running a simple spatial search against a database table (2MASS).<p/></li>
  
   <li><a href="randLoc.c"><b>randLoc.c</b></a>&nbsp;&nbsp;  A code fragment for generating uniformly spaced random locations on the sky, to be
   included in a test progam.<p/></li>
</ul></p>

<p>The next step will be to fold the spatialIndexing code into the search program and add it a
loop of coordinates from the random location algorithm.  The resultant timing and source count
statistics will give us pretty much all we need for this part of the study.</p>
</body>
</html>
