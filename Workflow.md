# Exporting Portfolio Information from SFX

The scripts in this package assume the exported SFX portfolio data is in the format produced by the `export.pl` script distributed with SFX. There are two methods of obtaining this file:

1. via the web based SFX Admin Center,
1. manually via the command line `export.pl` utility shipped with SFX.

## SFX Admin Center Method

To produce an export file suitable for use by SFX-Tools scripts using the SFX Admin Center:

1. Login to the live instance of your SFX server’s Admin Center
1. Click the **Export Tool** link in the **KBTools** section
1. Click the **Advanced Export Queries** tab
1. Set the **Output format** to **TXT**
1. Choose the object types to export, Serials (default), Monographs or both, using the check-boxes on the form
1. Export active portfolios with the `getFulltext` service (default option) from **ALL** targets (also the default option)
1. Click the **Submit** button in the lower right corner
1. The export process can take several minutes to finish, after which you will have the option to **Download Result**. It is highly recommended you name the saved file `sfx_data.txt`, as this is the file name expected by the scripts in this package.

The exported file will need to be copied or transferred in some other fashion (FTP, SCP etc) to wherever the scripts in this package are installed.

## Command Line Method

SFX comes with a command line export utility which can dump all active portfolio information [see the SFX User Guide for complete documentation]. To manually run the `export.pl` script, `ssh` or `telnet` into your SFX server, then execute the following 3 commands at the shell prompt.

    da
    cd kbtools
    ./export.pl --mode=manual --format=TXT --service=getFullTxt --object_type=JOURNAL –-object_type=BOOK --filename=$SFXCTRL_HOME/export/sfx_data.txt

The above commands will produce a file named `sfx_data.txt` in the export directory of your SFX server. This file will need to be copied or transferred in some other fashion (FTP, SCP etc) to wherever the scripts in this package are installed. If you follow the instructions in the next section, the SFX-Tools scripts can automatically retrieve this file, using a standard HTTP GET request, saving you the work of transferring it yourself.

### Automating the `export.pl` Script

The above commands for running the `export.pl` script can be automated via the Unix `cron` facility using the `sfx-export.pl` and `sfx-export.cron` scripts included in the `sfx-server` directory of this package. These scripts must be placed somewhere on your SFX server, perhaps in the same directory as the `export.pl` script. To edit the `crontab` file and schedule the execution of this script you must run the command

    crontab -e

at the shell prompt. Add a line similar to the one below (replacing the text <instance> with the name of your SFX instance) then save the file and exit.

    15 02 * * * /exlibris/sfx_ver/sfx4_1/<instance>/admin/kbtools/sfx-export.cron

The above line will schedule the export to run at 2:15am every morning. You can adjust the time parameters to suit your schedule.

SFX has the functionality to export holdings for indexing by Google Scholar. This same functionality can be used to export the above portfolio data automatically to the scripts in this package. The portfolio data is made available via a web CGI script, supplied as a standard of part of SFX, created especially for this purpose. Access to the CGI script is restricted by IP address. To allow the SFX-Tools scripts to fetch the exported portfolio data, edit the file

    /exlibris/sfx_ver/sfx4_1/<instance>/config/get_file_restriction.config_

(again, replace `<instance>` with the name of your SFX instance) and add the IP address of the machine on which you will be running the SFX-Tools conversion scripts. For more complete details, see the section on Google Scholar in the SFX Source Configuration document.