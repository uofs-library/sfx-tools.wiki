The `sfx_resolve_urls.pl` script reads the `sfx_data.txt` file created in the previous section, compares it to a previous export (`sfx_data.previous.txt`), if it exists, and attempts to find portfolio information that is new, modified, or expired. Journal level URLs for these portfolios are obtained from the SFX server by passing the journal's SFX Object ID to the SFX API, which returns a list of matching targets and URLs. The `sfx_data.txt` file is then updated with the resolved URL, the date the URL was resolved, and the date the portfolio was added (based on the comparison with the previous export data).

To resolve journal level URLs run the `sfx_resolve_urls.pl` script like this:

    ./sfx_resolve_urls.pl

If this is the first time running the `sfx_resolve_urls.pl` script (i.e. you do not have a previous SFX export file) or you wish to ignore data from the previous resolution process, execute the script like this:

    ./sfx_resolve_urls.pl --first-time

This will attempt to lookup a journal level URL for every portfolio in the SFX export file, and can take a very long time to complete -- several hours is normal.

# How Portfolios Expire

Looking up journal level URLs via the SFX API can be time consuming. To minimize the execution time of these scripts, resolved URLs are cached locally in the `sfx_data.txt` file. While doing so improves the speed of the entire process the next time it is run, it introduces the risk of having incorrect or stale URLs.

When the `sfx_resolve_urls.pl` script resolves a URL for a particular portfolio, it records both the URL and the date the URL was resolved in the `sfx_data.txt` file. URLs resolved more than a specified number of days ago (default is 30) are considered stale and are expired. New URLs for these expired portfolios are obtained via the SFX API, keeping the cached SFX data from becoming too out of date.

# Manually Ignoring, Updating and Expiring URLs

Some SFX targets do not support journal level linking (GaleGroup Business and Company Resource Center for example). Attempting to resolve journal level URLs for these targets simply wastes time, and puts unneeded stress on the SFX server.

Occasionally the linking syntax of a target may change before it is considered stale by the URL resolving script, making the cached URL invalid. In cases like this, a new journal level URL needs to be obtained from the SFX API immediately.

Several configuration directives can be added to the `sfx-tools.conf` file, allowing both of these cases to be handled during the execution of the `sfx_resolve_urls.pl` script. One or more of the following commands can be placed in this file:

    IGNORE TARGET:  SFX Target
    IGNORE ISSN:    ISSN
    IGNORE OBJECT:  SFX Object ID
    EXPIRE TARGET:  SFX Target
    EXPIRE ISSN:    ISSN
    EXPIRE OBJECT:  SFX Object ID

where "`SFX Target`" is either the name of an SFX target (exactly as it appears in the SFX export file) or the target ID number assigned by SFX, "`ISSN`" is the ISSN of the journal to ignore or manually expire, and "`SFX Object ID`" is the SFX Object Portfolio ID for the journal.