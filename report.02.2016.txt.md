<tt>
   Status Report on Indexing - John Good, Bruce Berriman, Tom Donaldson 
   (Feb 2016)


   Introduction

   The purpose of this study is to clarify the use of spatial indexing
   in Astronomy and understand the performance of indexing schemes
   in common use.

   The project plan is based on the result of our survey  of index
   in schemes used in astronomy, "An Inventory of Indexes Used In
   Astronomical Archive Databases (March  2015)," by  Greene et al.
    We are building a data base and set of queries that we will
   use to quantify query speed under various conditions.  Our testing
   will be done using PostgreSQL at IPAC and STScI, but the same
   data should work with any relational DBMS and can be used to
   compare their performances


   Use Cases for this Study

   There are three main use cases we will investigate:


    -   Point source catalogs using sky tesselation cell IDs and
        standard DBMS BTree indexing.

     -  Small extended source (primarily image) metadata tables
        using the same approach.

    -   Variable size (again primarily image) metadata using alternate
         indexing schemes.


   Other extended geometric objects, such as spectroscopic slits
   and isophotal contours are just variations on the same themes,
   as for indexing purposes these are usually characterized by sky
   bounding boxes.

   Non-spatial record attributes have very little bearing on spatial
   indexing issues.  Additional fields are simply carried along and
   while this will have an effect on overall I/O speed it has no
   effect on spatial record selection.  The one exception to this
   relates to query optimization, where the DBMS has to determine
   which index to use (a spatial one or a BTree index on another
   field).  This only comes into play with the third use case above
   and will be dealt with later.


   Data Sets

   The test datasets for the first two testsc onsist of two tables
   derived from source catalogs, one tightly clustered (sources
   extracted from WFPC2 images) and one more uniform on the sky
   (2MASS).  For each, we extract just the RA and Dec and to these
   add columns for various tesselation cell IDs:


     Heirarchical Triangular Mesh (HTM) level 7 (cell size ~0.6 degrees)

     HTM level 20 (~1 arcsec)

     HEALPIX level  TBD

     HEALPIX level TBD

     SQLServer spatial tesselation ( this would be done at ST; TD to decide)


   These tessellation ID columns are then indexed using the standard
   BTree DBMS indexing.  Querying the database consists of converting
   user search regions into lists/ranges of tesselation IDs, then
   letting the DBMS query optimizer use the associated BTree index
   to find the matching data records.  These records will just be
   candidates and will need to be subjected to a secondary spatial
   filter check against the user region description.


   Granularity

   The right granularity for the tesselation almost certainly depends
   on the query use cases.  Queries for small regions will be more
   efficient with fine granularity.  As you increase the region size
   there will be a trade-off between increase in spurious records
   that have to be post-filtered out due to the larger cells and the
   simplicity/efficiency of the query due to having fewer cells in
   the query list.  Our test cases will illustrate this and quantify
   these effects.

   All of the above tesselation schemes are quad-trees; the
   differences have to do with details of sky geometry and
   computational complexity.  While these details can be very
   important for for some science use cases (and possibly even impact
   the ease with which the database records can be used for specific
   scientific calculations), it is likely they have little effect
   on DBMS search speeds. This will be one of the main suppositions
   we will test.


   Operation of tessellation schemes

   Database queries using spatial tessellation cells will return
   all of the records for the matching cells.  These cells will
   be those overlapping the user query region and consequently
   some of the records will be in the region of overlapping cells
   outside the user region and will need to be post-filtered out.
   It is unlikely that the tesselation scheme will have much impact
   on the fraction of such records.

   In all of the tessellation schemes above, a user region will
   correspond to a list of cells.  Except is rare cases where the
   region is on the same scale as the cells (and not always then),
   this list will not be a contiguous set and there are three ways
   of dealing with this:


     Use the list of cells exactly, either embedded in the
     database query or by creating a small, temporary table
     in the database and joining to it.

     Use the minimum and maximum cell ID as a range in the
     query.  This is often not as bad as it sounds since the
     tessellation scheme relates to a pattern the approximates
     a space-filling curve and frequently a range of indices
     fills a reasonably tight spatial region.

     However, the above is not the case often enough to
     be reliable, so the third option is the break the
     region into a set of ranges with the results ORed
     together.


   We plan to use our test data to quantify the above approaches to
   first order.


   Indexing of images and R-trees

   Under certain circumstances, the tessellation/BTree spatial
   indexing can be used to search for images.  If the image
   set is uniform or the images are reasonably small (i.e. if
   the largest image is not too large), one can spatially index
   the image centers. Region queries can then be padded by the
   size of the largest image, ensuring that all possible matches
   are found.  In the post-filtering step, the full image geometry
   and original region specification need to be compared but this
   is straightforward and the number of spurious matches will be
   reasonable.

   If there are a large number of images much smaller than the
   maximum used for padding, this approach will become more and more
   inefficient and a proper spatial index for extended object should
   be used.


   For an eclectimix of images of different sizes, projections,
   an rotations the classic DBMS BTree, even if augmented with
   sky tessellation breaks down.  Extended object simply cannot be
   characterized by a single location.  There are various ways to try
   and extend the paradigm, such as multiple entries in the table
   corresponding to all the cells with which the image overlaps,
   but ultimately these fail.

   What is needed is an indexing scheme that intrinsically takes into
   account the extended nature of the object.  To date, the most
   effective of these in the RTree.  The RTree is not a quad-tree
   scheme.  Instead, it characterizes each object (image) by it's
   bounding box and sets of images by their cumulative bounding boxes.
   The trick with an RTree is to build a heirarchy of such boxes,
   grouping at each level so as to minimize the overall size of the
   "boxed" regions.

   Images can and do overlap.  The RTree boxes can, too. So, for
   instance, a set of images, all with the same center but one
   subset tall and skinny and the other short and wide will most
   likely be subdivided into those two groups as different branches
   of the RTree.

   Among commercial DBMSs that support extended objects, the RTree
   is the most common approach and PostgreSQL is among the best
   integrated (by wrapping RTree in their Generalized Search Tree
   formalism, they can use one query optimization scheme for both
   this and the regular BTree columns.

   Using another set of extended source metadata (again a pointed
   image set and 2MASS) we will compare the query efficiency of
   PostgreSQL RTree, padded Tessellation/BTree, and a standalone
   RTree only algorithm.


   Current status:

   We have collected the datasets and set up the PostgreSQL servers.
   We have code for generating the query ranges for HTM. We are in
   the process of adding the tessellation index cells and will then
   define the query ranges for HEALPIX.

   We need to work with Tom D to decide on the queries we need to
   run and the schedule for completing them.
</tt>