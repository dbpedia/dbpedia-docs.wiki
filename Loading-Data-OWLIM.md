# Prerequisites
* Java JRE 1.6+
* Application server (servlet container) like Apache Tomcat, Jetty, etc.

# Installation

OWLIM will normally be built against the latest version of the [Aduna OpenRDF Sesame](http://www.openrdf.org/) framework. The easiest way to deploy an OWLIM server instance is to copy the re-packaged Sesame Web applications (.war files) in to the Tomcat 'webapps' directory. These can be found in the 'sesame_owlim' directory in the OWLIM distribution ZIP file. These Web applications have been modified by including all OWLIM-SE and 3rd party jar files so that it can be used immediately after deployment.

# Configuration

By default location for OWLIM internal data files is in the user home directory. This option can be overridden by adding the following parameter to 'JAVA_OPTS' prior to running the application server:

`export JAVA_OPTS='-Dinfo.aduna.platform.appdata.basedir=/other/dir/ -Xmx29491m'`

Having the server running, open the Sesame Workbench at `http://<host>:<port>/openrdf-workbench` and create a new OWLIM-SE repository giving it a name and the following parameters:

    Ruleset=owl-horst-optimized
    Entity index size=75000000
    Total cache memory=12165m
    Main undex memory=12165m


# RDF Data Loading

The easiest way to load the DBpedia dataset is to use the provided sample application `GettingStarted`. Due to its range of functions, the getting started application makes a useful bulk-loading tool. It can load a single file or traverse through a whole directory structure loading any RDF file it can find. If the files are very large, it will automatically insert commit operations at suitable moments, so it is not necessary to convert and split large files in to smaller ones. For example:

    ./example.sh url=http://192.168.1.31:8080/openrdf-sesame repository=my_repo preload=/home/me/wordnet/ username=me password=secret queryfile=none

Will load all RDF files located in **/home/me/wordnet/** and its subdirectories in to the repository called **my_repo** at the Sesame endpoint **http://192.168.1.31:8080/openrdf-sesame** secured using HTTP authentication with the above credentials. If an error occurs, it will output a message and continue on to the next RDF file.

# Data Access / Querying

Access to the RDF data is available by using the [Sesame APIs](http://openrdf.callimachus.net/sesame/2.7/docs/system.docbook?view) or by using the OpenRDF Workbench interface available at `http://<host>:<port>/openrdf-workbench`