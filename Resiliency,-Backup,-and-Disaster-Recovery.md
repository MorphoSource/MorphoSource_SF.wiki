# Fedora

Fedora stores both binary files and metadata records (“objects”). 

Binary files get stored on the filesystem using checksums for identification in a directory labeled  fcrepo.binary.directory. The location of the fcrepo.binary.directory can be customized. On Vagrant, this directory is located in <app_root>/tmp/fcrepo-development-data.

Object data can be stored in a few different ways. Specifically, there is a significant difference between the Vagrant development environment compared to a production server, in that Fedora on Vagrant is managed with [fcrepo_wrapper](https://github.com/cbeer/fcrepo_wrapper). Vagrant fcrepo_wrapper stores Fedora object and binary data by default on the local filesystem in <app_root>/tmp/fcrepo-development-data. This location is defined by <app_root>/.fcrepo_wrapper and can be changed if necessary, but there is usually no reason to do so. On the MorphoSource production server, Fedora object data is stored as a Postgres DB, and so that data is backed up alongside our regular Postgres backups. This makes backup and restore of Fedora on production much easier.

There are multiple options for backup and restoration of Fedora. 

* If on Vagrant, backup and restoration of Fedora can be as simple as backing up the tmp/fcrepo-development-data directory. On a fresh Vagrant install, shut down Fedora, replace the initial tmp/fcrepo-development-data directory with the backup copy, and restart Fedora. Both binary files and object data should be restored. 
* If Fedora object data is persisted in Postgres, then backup and restore of the PG DB will restore Fedora object data. The fcrepo.binary.directory would also need to be backed up separately and restored where Fedora expects it to be. 
* For more robust import and export of Fedora binary and object data, a [fcrepo-import-export](https://github.com/fcrepo-exts/fcrepo-import-export) tool exists. See the documentation on the GitHub page or the [Fedora documentation](https://wiki.lyrasis.org/display/FEDORA5x/Import+and+Export+Tools) for more details. I (Julie) have had issues successfully using this tool to restore Fedora in a vagrant environment. 

# Solr

The canonical source of record metadata in MorphoSource/Hyrax is Fedora, with Solr being used for fast indexing. The Solr index can be rebuilt from scratch based on the Fedora records using the Rails console command ActiveFedora::Base.reindex_everything or the Rake task rake solr:reindex. Because of this, it’s not strictly necessary to backup Solr. At the same time, reindexing everything can take a very long time, on the scale of days to weeks. Because of this it may be ideal to backup Solr. This can be flexibly accomplished using the Solr HTTP API, and the [Solr documentation](https://solr.apache.org/guide/7_4/making-and-restoring-backups.html#standalone-mode-backups) has more details.

# Postgres

The MorphoSource production server runs two Postgres databases: ‘fcrepo’ to store Fedora object data and ‘morphosource’ to store MorphoSource/Hyrax Rails app data including user accounts, roles, and statistics, among other things. Vagrant environments have a ‘development’ database. A ‘test’ database may also be present in either development or production environments, though it is unlikely this needs to be backed up or restored. 

[Postgres documentation](https://www.postgresql.org/docs/9.1/backup.html) has more details on dumping and restoring databases. 

# NAS Backup

The main MorphoSource production data store NAS is snapshotted with two weeks of history. The NAS also has a complete secondary backup. 


It contains:
* Backups for PostgreSQL DBs (fcrepo and morphosource) and Solr
* Fedora binaries
* Preview derivatives
* Derivative processing temp directory

# Backup and Restore Example

This [GitHub gist](https://gist.github.com/JuliaWinchester/74a38744508b8858e77be3574d6d13cc) has a Vagrant environment tutorial for backing up Fedora, Solr, and Postgres, destroying the Vagrant, and then restoring it. 