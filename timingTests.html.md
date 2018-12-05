<html>
<body style="background-color: #202040;">

<center>
<div style="background-color: white; border: 1px solid #808080; text-align: left; width: 600px; padding:20px 50px 20px 50px; display: inline-block;">

<h2 style="color: #000080;">Initial Timing Tests</h2>

<p><span style="background-color: red; border: 0 solid red; color: white; margin: 1px; padding: 1px;">
<b>Level 14 Index.&nbsp;&nbsp;</b></span>
<p>This set of timing tests was run using the timingTest utility against
a PostgreSQL database containing all 471 million 2MASS sources.  These 
records contain just an ID (2MASS "designation"), coordinates, and
indexing columns (x,y,z,htm14,hpx14).  This first test was done 
HTM/HEALPix level 14 indices.  We repeat this with level 7 later.</p>

<p>A million queries were run, with position on the sky, which index
of the two, and radius of the cone search randomized.  The radius was
randomized on a log scale between 1 arcsec and 1 degree.</p>

<a href="imgs/timing_14.jpeg"><img src="imgs/timing_14.jpeg" width="550"/></a><p/>

<p>In this plot (which you can click on to see larger),
the HTM records were plotted first in blue, then the HPX 
in red, so the dense regions appear artificially red.  Checking around
the edges, though, it is clear that there is no systematic difference
between the two indices.  That is interesting in itself, as the cells
are not the same size (one is about 50% larger than the other).</p>.

<p>Here are the main conclusions:</p>

<ul>
<li><p>Choice of index (HTM vs HEALPix and presumably Q3C, <i>etc.</i>) is immaterial.
    Once you've added an index, you've improved things about as much as you
    can and details are lost in the noise.</p></li>

<li><p>Total time is dominated by I/O (a combination of I/O from the DBMS and 
    to output file) and this is linear, here at a rate of about 40 records/msec.</p>

<li><p>In addition there is a more or less constant "startup" time of about 10 msec.
    If you look closely, the entire shape of the curve can be explained as 
    this constant offset plus the number of records times this constant rate.</p></li>

<li><p>There is a lot of scatter in the "constant" part of the above but all well
    below a tenth of a second.  This is probably due to load on the system, which
    isn't going to affect the overall I/O much but easily add fractions of a 
    second to the startup.  It even looks like there is a little quantization
    in this, which could indicate it depends on the number of competing processes.</p></li>

<p>There are some interesting artifacts but none that affect the main
conclusions.  The two main ones are the discontinuity at around 6000 records
density and a secondary density maximum pattern in the middle of the plot.
The first one is due to the arbitrary cutoff in radius search at 1 degree
(see the next plot) and I suspect the second is possibly related to the 
almost discontinuous density increase on the sky near the Galactic plane.
We could test these conclusions but they are secondary to the main points.</p></li>


<center><hr style="margin: 30px 0px 30px 0px;" width="75%" /></center>


<p><span style="background-color: red; border: 0 solid red; color: white; margin: 1px; padding: 1px;">
<b>Region Statistics.&nbsp;&nbsp;</b></span>

<p>It is also instructive to look at the counts we find as a function of cone radius.</p>

<a href="imgs/sizeStats.jpeg"><img src="imgs/sizeStats.jpeg" width="550"/></a><p/>

This one is pretty straightforward:  For any cone search radius, there is a minimum
and a maximum.  Take for instance a radius of ten arcmin.  The minimum says there are
no regions on the sky of ten arcmin that have less than about 100 sources (presumably
these tend to be up near the poles).  Similarly, there are no regions with more than
10,000 sources (presumably in the plane).</p>

<p>The minimum for one degree is at a density of around 4000, with the bulk of the
one degree cones giving between 4000 and 6000 sources and I'm guessing this
is what gives rise to the discontinuity at around 6000 in the previous figure.</p>


<center><hr style="margin: 30px 0px 30px 0px;" width="75%" /></center>

<p><span style="background-color: red; border: 0 solid red; color: white; margin: 1px; padding: 1px;">
<b>Importance of Cell Size.&nbsp;&nbsp;</b></span>

<p>There has been a tendency to push indexing down to very small cell sizes
(<i>e.g.,</i> level 20 at a fraction of an arcsecond) so it is instructive
to see how important this is.</p>

<p> I had time to redo the above at level 7 (which is closer to the degree scale)
and the results were a little surprising.</p>

<a href="imgs/timing_7_14.jpeg"><img src="imgs/timing_7_14.jpeg" width="550"/></a><p/>

<p>Here the level 7 points (blue) are plotted on top of the level 14 (red).
There is a clear offset, with level 7 taking longer than level 14 but the
surprising thing is that this is only about a 10% effect.  There is also a lot more
scatter.  My guess would be that both are due to the number (and variability
in number) of extraneous sources (<i>i.e.,</i> sources that are in the larger
cells intersected but not actually in the cone at level 7).</p>


<center><hr style="margin: 30px 0px 30px 0px;" width="75%" /></center>

<p><span style="background-color: red; border: 0 solid red; color: white; margin: 1px; padding: 1px;">
<b>Results from STScI.&nbsp;&nbsp;</b></span>

<p>The level 14 tests were also run at STScI.  The DBMS is still PostgreSQL
but the details are quite different.  At IPAC, PostgreSQL was set up on a 
LINUX server and the code was run using the default socket library connection.
Tests were run on a dry machine.</p>

<p>[Bernie: Please check me on the following.]
At STScI, the platform was Windows and database and our code was installed
under Cygwin.  The socket connection does not work in this mode; connections
have to be made through TCP/IP.  [Were there other tasks running on the machine?]</p>

<a href="imgs/timingST.png"><img src="imgs/timingST.png" width="550"/></a><p/>

<p>All of this shows in the timing results.  The same general conclusions can
be drawn (choice of index doesn't matter, time is dominated by I/O and linear
with result volume after a "startup" cost).  However, while there are a few
points forming an equivalent lower envelope (about a factor of two slower on
startup), the majority of points have much more scatter (a few taking a couple
of orders of magnitude longer that normal) plus on the order of 100 msec extra
overhead time.</p>

<p>Below we show this (in red) alongside the IPAC numbers (in blue).</p>

</p>

<a href="imgs/IPAC.ST.png"><img src="imgs/IPAC.ST.png" width="550"/></a><p/>

</div>
</center>

</body>
</html>
