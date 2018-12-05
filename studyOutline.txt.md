 
   Introduction and Overview
   
   More and more astronomical data is being stored in Database
   Management Systems (DBMSs).  Much of this is associated with
   point-like objects on the sky or extended regions (in particular
   images), making efficient multi-dimensional "spatial" searches
   critical.
   
   The purpose of this document is to give an outline of how database
   indexing can most effectively be used to support spatial data.
   While some DBMSs support specialized internal structures for this
   data a lot of "spatial indexing" is actually layered on top of
   the basic DBMS column indexing, so that will be discussed first.
   
   We start with an overview of the B-tree indexing that is intrinsic
   to all commercial databases.  This involves a sorted list of values
   for a single table column and so is not directly all that useful
   for spatial data but with the addition of sky binning and clever
   bin ordering can still be effective.
   
   For extended "objects" like images, though, it is better to switch
   to an approach more geared to the objects' extended nature, like
   R-trees.  This technology can be incorporated into DBMS systems
   but not by the general programmer.  One alternative (a hybrid of
   stand-alone R-tree code and DBMS post-processing) is also discussed.
   
   Finally, spatial operations (geometric constraints and the like)
   are a related but somewhat separate issue.  In general, these are
   applied as post-filtering, either internally in the DBMS or
   separately on the result records.
   
   Our hope is to give developers the DBMS background, algorithmic
   toolkit, and test datasets necessary to evaluate their own DBMS as
   a basis for supporting the kinds of spatial queries their specific
   users need.
   
   
   
   B-Tree Indices
   
   [NOTE:  There are plenty of references to this for us to point to.
    One of the biggest problems I see is that people insist on thinking
    indexing can do more that it actually can.  We need a strong reality
    check here.]
   
   The Balanced Tree (or B-tree) index is fundemental to DBMS systems.
   At the leaf level, a B-tree is essentially a sorted list of the
   values in a single column from a database table.  Composite
   indices can be made, but these only really make sense if there
   are several values in the second column for any given value in
   the first (e.g. LastName, FirstName for a large group of people).
   For high-cardinality data (i.e. where all the data values in a
   given column are likely to be different like RA or Dec) composite
   indices buy you nothing.
   
   Branch nodes higher up in the tree track the value min/max range
   for the branches/leaves farther down, so finding a specific leaf
   only has to check one path down the tree and can therefore be done
   in log(N) time.  For a range of values, you just do two depth
   searches and then access the set of records pointed to by the
   intermediate leaf nodes (i.e. a subset of the sorted list).
   
   While by far the most common form of database indexing, B-trees
   are actually a little unusual in that they can point immediately
   to a specific record matching a constraint.  Most other indexing
   schemes tend to isolate small subsets of "candidate" records that
   then have to be re-checked against the constraints individually.
   
   Practical implementations of B-trees allow for each node to contain a
   maximum number of children and are allowed to be partially filled.
   This make it easy to insert (and delete) database records with
   localized effect.  Nodes can also be split (also with localized
   effect) when they become full (or deleted if they become empty.
   If a table becomes static, the tree can be regenerated in a more
   compact (filled) form.
   
   A little thought will show that only one index can be used for any
   given query (you can only access records in one sorted-list ordering
   at a time).  So the DBMS query planner/optimizer has to analyze each
   query to determine which index would be best or whether it makes more
   sense to use no index at all.  A common piece of information often
   applied in this analysis is a set of histograms for the indexed columns.
   There are a lot of techniques used for query planning but it remains
   challenging and even the best DBMSs sometimes make bad choices.
   
   A table can have too many indices.  Since the query planner has
   to analyze the potential cost associated with all constraints,
   even those on columns which will never practically be chosen,
   unwarrented indices will just add clutter, slowing things down and
   taking up storage.
   
   Also, even a reasonable index may not be chosen as will be discussed
   in the next section.
   
   
   
   Optimizing I/O
   
   Relational databases theory is based on the concept of a collection
   of unordered sets of attribute values.  In practice, this has to be
   stored somehow and the storage order will have a direct impact on
   processing speed.  Disk systems, operating systems, and applications
   all maintain caches of records and tend to read ahead to improve
   I/O efficiency (all DBMSs read in "pages"), so grouping records that
   are likely to be needed to answer common queries can greatly improve
   throughput.
   
   However, only one such storage ordering can be implemented, so most
   index-based retrieval involves reading sequentially through an
   index table, then jumping around randomly in the data records.
   This limits the cases where an index helps to just those where it
   dramatically reduces the number of records and you frequently find
   that a DBMS will opt for scanning a table (running through all the
   records in storage order) rather than using an index that reduces
   the number of records.
   
   The break-even point between these two approaches depends on too many
   factors to allow for a very accurate rule of thumb but it generally
   occurs at a much lower value that one would naively think (definitely
   less than 20% of the records but often as low as 1-10%).
   
   [NOTE: We could try and force a full index scan and compare it to a table
    scan; I expect it would be at least an order of magnitude slower.]
   
   
   
   Spatial Index Based on B-Trees and Sky Tesselation
   
   THE PROBLEM.  Basic spatial searches will include constraints
   like "within 1.0 degrees of Messier 51".  B-tree indices of the
   columns RA and Dec match this very poorly: first the database has
   to choose to use the index for one or the other column.  That done,
   the indexed part of the constraint evolves to be "dec between 46.73056
   and 47.73056".  Since this then has to step through all the records in
   this range, independent of RA, it is very inefficient.  The rest of
   the query constraints, including the special geometry (sky cone) check,
   are applied as post filtering.
   
   [NOTE:  We could have a diagram of just this, showing all the points
    in the RA range, all the points in the Dec range, and just the points
    in the little overlap box.]
   
   More succinctly: multi-dimensional data cannot be fit into the
   normal B-tree scheme directly as there is no linear ordering that
   makes sense from the point of view of a region search.
   
   ---
   
   SPATIAL BINNING.  Binning the data gets us a little closer to
   something useful.  A simple binning scheme based on subdividing the
   space into a discrete set of boxes would make it easier to find
   records with a specific coordinate.  For instance, subdividing
   the sky into 1 degree RA / 1 degree Dec boxes and numbering them
   with a six-digit integer where the top three digits are RA and
   the bottom three Dec would put the center of M51 in bin 202047
   (RA = 202.48, Dec = 47.23).  Then you can save this value in the
   record as column "bin" and create a B-tree index on that column.
   Finding M51 would be a matter of taking its coordinates, creating
   the bin number from them, and adding a constraint of "bin = 202047"
   to the query.
   
   [NOTE: Diagram.]
   
   The result would be a set of "candidate" records (all the sources
   in that bin) which would have to be checked against the exact
   coordinates but this is still a big improvement since the number of
   such records is small compared to either the RA or Dec range above.
   
   ---
   
   Z-ORDERING.  The above scheme is less ideal for more extended
   regions.  For a small region, you could extend the above into
   something like "bin in (203046, 203047, 203048, 204046, 204047,
   204048, 205046, 205047, 205048)"  (a 3x3 degree box) but for smaller
   bins and larger areas the list would get unweildy.  Furthermore,
   there it would be impossible to optimize the database storage to
   support spatial searches by grouping records likely to be retrieved
   by spatial queries.
   
   The most common way to improve the situation is to arrange the bins
   into a nested order of some sort.  We'll use Z-ordering (also called
   Morton codes after its originator) as an example.
   
   [NOTE:  We need a diagram here or point to someone else's.]
   
   We start with our entire space as a two-dimension square.  This could
   be any number of mappings of the real space.  For instance, we could
   map RA,Dec to the box in what is essentially simple cylindrical
   projection.  Other mappings do a better job of representing the
   underlying sphere, such as HEALPIX or HTM/TOAST.  For our current
   purposes that specific choice is unimportant.
   
   Divide the space in four in the pattern
   
                               0 1
                               2 3
   
   Tracing out the sequence gives us the "Z" in the name.
   
   In binary, which is useful later, this would be
   
                              00 01
                              10 11
   
   
   For each of these smaller squares, we repeat the process, getting
   sixteen squares total with IDs
   
   
                           00 01  10 11
                           02 03  12 13
   
                           20 21  30 31
                           22 23  32 33
   
   
   And so on down.  By the time we have subdivided twenty times,
   we are well below an arcsecond in size and each cell (spatial bin)
   will have a twenty-digit ID.
   
   There are a couple of things to note about this scheme.  The main
   one is that the pattern tends to cluster spatially close records
   close to each other in bin ID order.  Because of this, region
   queries are often "close enough" to a simple range of bins or, if
   partially overlapping multiple large Z-order regions, a fairly
   small set of ranges.  So in an ideal case, the query might be as
   compact as "bin between 2331023 and 2331031".  Even if the region
   matches the bin range imperfectly, using the full range from the
   smallest bin number touched by the search region to the largest
   may well be close enough.  In extreme cases (at the intersection
   of top-level bins) the query can still be partitioned into a small
   number of ranges that can be ANDed together.
   
   [NOTE: I think we need several examples/diagrams for HEALPIX, HTM,
    TOAST, etc.  We can also make this much more useful by including
    code/algorithm examples for getting a set of ranges from a bin list.]
   
   This second thing to note is that there is a clever way to transition
   between bin ID and a cartesian XY coordinates for our box (this is
   identically the same as pixel coordinates for an all-sky image in the
   projection corresponding to our top-level "box").  Writing out the
   bin ID in binary (two bits per digit as above), we find that the
   binary values for X and Y get interleaved to make the bin ID.  For
   instance, the bin 21 above has binary bin ID 1001.  The even bits
   of this (10) give the Y coordinate (2) and the odd bits (01) give
   the X coordinate (1). So the 21 bin is a coordinates (1,2).  This
   works no matter how deep we go.
   
   If you have some other reason for choosing one binning scheme (sky
   projection) over another, that can affect your choice.  Otherwise,
   all of these schemes will produce similar database I/O efficiencies
   
   [NOTE:  This is where we need example data, queries, and query results.]
   
   Finally, we note that while the term "spatial" is usually taken
   to imply geographic information (such as RA,Dec coordinates as we
   have above) it can in fact can be applied to any subset and
   dimensionality of "columns" where it makes sense to query in
   N-dimensional subsets (such as regions of an HR-diagram or
   color-color space).
   
   
   
   Geometric data and spatial filtering
   
   Spatial indices return candidates records, not exact matches.
   To determine whether these candidates really match the user's
   constraints ("coordinate inside user region"; "image covers user
   location"; etc.) usually requires a second pass.
   
   To support this check, the database record needs to include more
   detailed geometric information.  Some DBMSs (especially GIS systems)
   include this in a "geometry" column which is actually a structured
   collection of information (e.g. a dendritic river system or the
   convex polygon representing its watershed).  The most widely used
   standard in this area is the Open GIS Consortium (OGC) Simple Features
   standard (also a ISO standard).
   
   A database system that supports the above can certainly be used with
   astronomical data.  However, the current astronomical use cases are
   typically both simpler than GIS data and more focused on a specific
   subset of operations little used by the GIS community.  So it is
   worth exploring how much can be done with basic existing columns
   before resorting to GIS geometry functionality.  We'll discuss that
   here.
   
   For point locations, this can be as simple as having RA, Dec columns.
   However for fast computation if is often advisable to convert this to
   spherical (X,Y,Z) 3-vector values and store these in the table as
   well.
   
   Small images (or geometry objects) can be handled by indexing
   the center coordinates and padding searches by the size of the
   largest object (see below).
   
   For larger images, it is often "close enough" to store the
   coordinates of the four image corners and treat the image outline as
   the great circle segments connecting these corners.  This is exact
   for Gnomonic projection (TAN) and adequate for most small images.
   Theoretically, one could be completely exact by storing the full
   WCS from the image header but if you need that level of precision
   it is probably better to retrieve the WCS from the image files
   themselves as part of the filtering and store in the database
   some sort of "bounding box" set of vertices.
   
   Basic filtering:
   
      Cone search (x,y,z) dot product check
   
      Polygon (including image four corners): vertex cross product /
      dot product checks
   
   [NOTE:  These algorithms are simple enough to just include in
    the document.]
   
   
   
   R-Tree Indexing
   
   All of the discussion above applies to records with single values.
   We managed to shoehorn spatial data into this formalism using carefully
   constructed binning and then indexing the bin numbers.  Once we get to
   objects with extent, we start to get into trouble.
   
   If the regions are all small, we can apply the trick mentioned above.
   For a collection of images are of a uniform size (or at least has a
   maximum size that is not too large) we can use the above binning approach
   and index their center coordinates.  Then when we recieve a spatial query
   (e.g. "within 10 arcmin of M51") we can convert it to "within 10+maxsize
   arcmin of M51" and be sure of catching all the proper candidate images.
   
   If the images are of many different sizes, this approach breaks down.
   Approaches based on extending this model (like making lists of bins for
   each image) don't really work and it is time to take an entirely
   different approach.
   
   Probably the most popular alternative is the R-tree (Rectangle Tree)
   index, developed by Antonin Guttman in 1984.   R-tree indices have been
   added to a large number of database systems (like Oracle, PostgreSQL,
   Informix, mySQL, and SQLite though not SQLServer, DB2 or MongoDB).
   This is sometimes turned off by default or is a separate product or
   extra-cost add-on.
   
   Rather than partitioning the sky, an R-tree works by creating heirarchical
   groups of object and keeping track of the extent of each object and
   each composite groupings up the tree.  It is perfectly acceptable for
   these groups to overlap.  The structure is still a tree but searching
   now is more a process of quickly pruning off branches (and finally
   leaves) that do not overlap with the search region.
   
   Building R-tree a pretty slow since the choice of boxes and even some
   of the tree structure evolves with every record inserted but the
   search is again of order log(N).  Another important attribute of the
   structure is that it adapts to the data density, with more and tighter
   boxes in regions with lots of images and none where there is no data.
   
   If your searches are predominantly spatial (with a little relational
   filtering) rather than mostly relational or a mix with uncertain balance,
   it is possible to implement the R-tree as a standalone application.
   One example of this already exists as a module in the Montage package
   and we will use this in the comparison of internal DBMS R-tree indexing.
   
   
   ---------------
   
   So here's what I think we need to develop / distribute along with
   the document:
   
      Tables: We can have several off different sizes.  We can have lots of
      data columns but frankly these will tend to mask the real issues by
      just increasing the I/O volume.  The key ones are those relating to
      indexing, such as RA, Dec, x, y, z, and spatial bin numbers from
      various schemes.  Also some image metadata with corners.
   
      Bin generation code:  For at least HEALPIX, HTM and TOAST (which
      is essentially a variant on HTM), I have code.  A simple lon,lat
      Z-order cartesian mapping would also be simple enough (and still
      used as the default by SQLServer, I believe)
   
      Code for compressing bin lists into ranges:  We should compare notes
      on this and do a little digging.  Simple conversions of the lists
      to ranges have always been good enough for use but I'll bet there
      is some optimal algorithm.
   
      Geometry filters (point in cone, point in polygon):  Awfully simple
      but we might as well include it.
   
      SQL queries:  Using the above, we can provide some SQL to be used
      against the tables to retrieve (and filter?) for specific geometries
      (cone, polygon).
   
   We also need timing results of running queries against specific tables on
   specific platforms.  If we have the energy, it would be really nice to
   try the same data using internal DBMS spatial indexing.  I strongly
   suspect it won't be any faster and might even be slower since it needs
   to be more general than our ad hoc methodologies. 
