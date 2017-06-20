The `sfx2erm.pl` script takes the resolved SFX portfolio file produced in the previous section and converts it to a format suitable for import into the ERM module.

To create an import file for ERM, execute the following command in the directory where the scripts are installed:

    ./sfx2erm.pl

This command reads the `sfx_data.txt` file, converts it to a format the ERM module can import, and writes this to a file named `erm_data.txt`. It also produces a file named `erm_errors.txt` which contains SFX Threshold statements (journal availability statements) that were not properly parsed into dates or date ranges suitable for ERM. The resulting `erm_data.txt` file can now be imported into ERM.

# Splitting the ERM Import File

There may be situations where importing a subset of the entire SFX data is desirable; testing the ERM loader for example, or updating a single SFX target in ERM. The included `erm_split.pl` script will split the large `erm_data.txt` file into multiple, smaller files containing either a specified number of records, or a single SFX target. The smaller files are all placed in a subdirectory named `erm_data`, which will be created by the script if it does not already exist.

To split the `erm_data.txt` file into smaller files, with a given number of records per file, use the command

    erm_split.pl --count=n

where `n` is the number of records to place in each file. The minimum value for `n` is 100. Files will be placed in the `erm_data` directory and will have a name of the form `erm.xxxxx.txt` where `xxxxx` is a zero padded sequential number (`erm.00001.txt`, `erm.00002.txt`, etc).

To split the ERM import file into smaller files, one per SFX target, use the command

    erm_split.pl --target

Files will be placed in the `erm_data` directory and will have a name of the form `erm.target.txt` where `target` is the SFX target name, with special characters removed and whitespace replaced by an underscore (`erm.BioOne.txt`, `erm.Journals_Ovid.txt` etc)
