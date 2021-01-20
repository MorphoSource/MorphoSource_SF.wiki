These steps follow on directly from the main MorphoSource setup instructions (using the latest Ubuntu 18 version of the morphosource-vagrant). Ask Julie for the example_media_deposit.zip required here. That ZIP should be deposited in the `downloads` directory of the installed Vagrant instance. The `downloads` directory should therefore have a subdirectory `example_media_deposit` which should in turn have its own subdirectory `files`. If the directory structure is otherwise different, the "files" column of the `media.csv` manifest will need to be edited to point to the correct location for the example media deposit files. 

1.  Start the Rails server (`bin/rails hydra:server`) and proceed with the subsequent steps in a new tab SSHed into vagrant

2.  If you have not already, create the default admin set and create development users. If you have created users prior to creating development users, these instructions may not work for you.

    `cd /vagrant/MorphoSource_SF`

    `rake morphosource:setup`

    `rake morphosource:create_development_users`

3.  MorphoSource Hyrax uses ActiveJob to manage server tasks. Current servers use a Redis/Resque queueing system to submit and manage these jobs in the background as necessary. Meanwhile, the MorphoSource vagrant development environment is set up to process all jobs in the foreground in the order they are received. Because of this, the vagrant has some issues with queueing up jobs to be performed later - jobs can be queued and just disappear, depending on how and at what level of the code stack they are called. In order to successfully use the data ingestion tools, it's necessary to make two small code changes to switch what would normally be background jobs to foreground jobs. Edit lines 48 and 54 of `MorphoSource_SF/lib/importer/csv_importer.rb` and change any `perform_later` method calls to `perform_now`. 

4.  Media ingestion on vagrant environments should be done from the Rails console, although for server usage there are rake tasks to automate this behavior (`morphosource:mass_ingest` and `morphosource:mass_ingest_no_job`). In the Rails console:

    `Ms1to2::Importer.new('/vagrant/downloads/example_media_deposit/', User.find(1), false, false).call`

    The work ingest tool will take a long time to complete! Up to two hours, potentially. The first time the tool seems to be done it will output `[:Media]`, but it's not actually done yet! The reason for this is (again) the issue of background jobs. Hyrax has queued up jobs to ingest, characterize, and generate derivatives for media, and these will run as long as the Rails console is left open. Messages related to these jobs will appear in the console eventually, after the first (~2 gigabyte) CT stack is processed. So just be patient. 

    When the ingest is done, you will have a project with six media representing two biological specimen objects. Two of these media are CT stacks, and the other four are meshes. Preview derivatives should be generated for all media. 