Migration of data from MorphoSource 1 to MorphoSource 2 involves three steps: MS1 export, normalization, and MS2 import. Each of these steps will be discussed. 

# Scope

The currently implemented migration process supports the transfer of these MS1 records: projects, facilities, institutions, scanners, taxonomies, species, media groups, media files, and users. The following kinds of records are NOT supported for migration right now: download requests (including history), media or specimen view statistics, user-to-user media sharing, and others. These should all be supported eventually. 

# MS1 Export

The MS1 data export script can be found [here](https://github.com/MorphoSource/ms1_data_export). Users must be exported using `user_export.py` and all other records can be exported using `data_export.py`. This is because `user_export.py` will export all user records in the MS1 DB, while `data_export.py` currently takes parameters to only export a limited selection of media and associated records from provided project or media file IDs. These scripts will do a limited amount of pre-normalization, including inferring parent-child relationships from media files with media groups. 

`user_export.py` generates a `ca_users.csv` data file. `data_export.py` generates multiple CSV-format spreadsheets, with each filename corresponding to the relevant MS1 DB table. See the MS1 codebase list of models (at app/models) to familiarize yourself with the DB tables. All of these CSVs should be placed somewhere accessible to the Rails server process (e.g., `/vagrant/downloads/ms1_data/` if using Vagrant).

# Normalization

This and the next step occur in the Rails server environment. Normalization maps metadata and record types from the MS1 data model to the MS2 data model. Any data processing that needs to be done to in order to get the data into a shape amenable to Ruby on Rails, Hyrax, and/or MS2 happens during this step. The end result of this process is a collection of CSVs of MS2-compatible data suitable for batch importation. 

Assuming the CSVs from the MS1 data export step have been placed at `/vagrant/downloads/ms1_data/`, normalization can be carried out with two Rails console commands:

```
Ms1to2::UserNormalizer.new('/vagrant/downloads/ms1_data/', '/vagrant/downloads/ms2_data/').call

Ms1to2::Normalizer.new('/vagrant/downloads/ms1_data/', '/vagrant/downloads/ms2_data/').call
```

`UserNormalizer` MUST be called before `Normalizer`.

# Importation

This step is straightforward, but will take the most time. Users must be imported as a separate step prior to everything else. All records are created through queued background jobs, and where available the progress of these background jobs can be checked through the built-in queue monitoring system (at `<url>/queues`). It is a good idea to check the queues for any job errors, since this software is still WIP and unexpected job errors can occur. Since media importation requires the creation of preview derivatives, this step can take a LONG time, in some cases multiple days. 

```
Ms1to2::UserImporter.new('/vagrant/downloads/ms2_data/').call

Ms1to2::Importer.new('/vagrant/downloads/ms2_data/', admin_user).call
```

The importers should be pointed toward the location of the MS2-format CSVs created by the normalizer step. Ingested taxonomy, organization, and device records are not owned by MS1 depositor users but are instead owned by a specific admin user selected when `Ms1to2::Importer` is called. So for example, the `admin_user` below could be replaced with `User.find(1)` or `User.find_by(email: 'admin@email.com')`.

There are two additional parameters that can be set on `Ms1to2::Importer` that are of importance. Under the default settings, the importer only creates records - if it checks an incoming data row and finds a work already exists with that ID and work type, it will skip that data row and move on to the next. Setting `update=true` will have the importer update any pre-existing works. Metadata AND binary files will be updated during this process. It also also possible to set `update_only_if_no_file=true`, which overrides the previous parameter and will set the importer to update mode for any media works without an associated FileSet with a binary file. 
