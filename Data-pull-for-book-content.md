Each year, for Pennsic, we pull various bits of data for the book, and for archival purposes.  Here's how I've been doing it to make things the most consistent I can.

### Make a snapshot of the SQL data:

    $ pg_dump thing_production | bzip2 -9 > thing_production-YYYYMMDD.bz2```

### Load this into a development machine:

    $ dropdb thing_development
    $ createdb thing_development
    $ bzcat thing_production-YYYYMMDD.bz2 | psql -q thing_development

### Clear any Rails caches:

    $ rm tmp/*.*

### Start Rails with this data:

    $ bundle exec rails s

### Pull data from the web interface:

1.  Download the full csv file.
1.  Download the full Excel (xlsx) file.
1.  Download the full PDF.
1.  Download the full PDF with brief mode on.

### Run the for-book schedule generator

    $ bundle exec rails runner sched.rb

This will generate a file in the format `sched-pennsic-university-YYMMDD-HHMMSS.pdf`

### If this is the final data pull:

Copy the csv file downloaded earlier to the pennsic-book.csv file in the git repo, and check it in.  This allows the online site to know where the book was pulled, and calculate differences between the book and the current data.