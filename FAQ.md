# Cases and Tasks
## Templates
### I Can't Add a Template
You need to log in as an administrator to add a template.

### Why My Freshly Added Template Doesn't Show Up?
When you add a new template and hit the `+NEW` button, you don't see it because unlike other events that you can see in the Flow, it is not broadcasted to all the user sessions. So you need to refresh the page before clicking the `+NEW` button.

You don't need to log out then log in again.

### Can I Use a Specific Template for Imported MISP Events?
Definitely! You just need to add a `caseTemplate` parameter in the section corresponding to the MISP connector in your `conf/application.conf` file. This is described in the [Administrator's Guide](https://github.com/CERT-BDF/TheHive/wiki/Administrator's-guide#48-misp).

# Analyzers
## General
### I Would Like to Contribute or Request a New Analyzer
If you'd like to develop or ask for an analyzer that will help you get the most out of TheHive, please open a [feature request](https://github.com/CERT-BDF/TheHive/issues/new) first. This will give us a chance to validate the use cases and avoid having multiple persons working on the same analyzer.

Once validated, you can either develop your analyzer or wait for THeHive Project or a contributor to undertake the task and if everything is alright, we will schedule its addition to a future release.

## MaxMind
### What version of MaxMind TheHive uses?
TheHive includes the GeoLite2 free City and Country databases.

### How often are the databases refreshed?
TheHive does not refresh those databases. It is up to you to create a cron job to refresh them at the frequency you want. The files to update are:
- `analyzers/MaxMind/GeoLite2-City.mmdb`
- `analyzers/MaxMind/GeoLite2-Country.mmdb`

You can fetch up-to-date versions from <https://dev.maxmind.com/geoip/geoip2/geolite2/>.

### How shall I configure the MaxMind analyzer?
No configuration is required. If it looks like the analyzer is not working, please clear the cache of your browser and retry. If it still doesn't work, please join [TheHive User Discussion Forum](https://groups.google.com/a/thehive-project.org/d/forum/users) or [open an issue on GitHub](https://github.com/CERT-BDF/TheHive/issues).

### Can I use the commercial versions of the databases?
The current version of TheHive does not offer that possibility. The next major release, slated for the end of 2016, will make that possible.

# Miscellaneous Questions
### Can I Enable HTTPS to Connect to TheHive?

#### TL;DR

Add the following lines to `/etc/thehive/application.conf`

    https.port: 9443
    play.server.https.keystore {
      path: "/path/to/keystore.jks"
      type: "JKS"
      password: "password_of_keystore"
    }

#### Details

Please read the corresponding section in the [Administrator's guide](https://github.com/CERT-BDF/TheHive/wiki/Administrator's-guide#410-https).

### Can I Import Events from Multiple MISP Servers?
Yes, this is possible. For each MISP server, add a `misp` section in your `conf/application.conf` file as described in the [Administrator's Guide](https://github.com/CERT-BDF/TheHive/wiki/Administrator's-guide#48-misp). 
