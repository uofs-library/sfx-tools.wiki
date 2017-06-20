Each of the scripts and their usage is covered in detail later in this document. Here’s a quick start guide for those that want to dive right in.

1. Download the SFX-Tools package and unpack in a directory of your choosing
1. Edit the `sfx-tools.conf` configuration file. The file is well documented and should hopefully be self-explanatory
1. Produce an SFX export file, either through the SFX Admin Center, or using SFX’s own `export.pl` script.
    * This step can be automated by placing a copy of the two files in the `sfx-server` sub-directory up to your SFX server and scheduling `sfx-export.cron` to run via `cron` at your desired interval
1. Add the IP address of the machine running the SFX-Tools scripts to the following file on your SFX server: `/exlibris/sfx_ver/sfx4_1/<instance>/config/get_file_restriction.config_`
1. Run `./sfx-tools.pl` from the SFX Tools.
    * `sfx-tools.pl` can be scheduled to run via `cron` at whatever interval works for your institution.

The University of Saskatchewan runs this process nightly, to refresh our ERM data, as well as our external e-journal A-Z lists.