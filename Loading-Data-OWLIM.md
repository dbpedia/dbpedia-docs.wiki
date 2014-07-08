# Prerequisites
* Java JRE 1.6+
* Application server (servlet container) like Apache Tomcat, Jetty, etc.

# Installation

OWLIM will normally be built against the latest version of the Aduna OpenRDF Sesame framework. The easiest way to deploy an OWLIM server instance is to copy the re-packaged Sesame Web applications (.war files) in to the Tomcat 'webapps' directory. These can be found in the 'sesame_owlim' directory in the OWLIM distribution ZIP file. These Web applications have been modified by including all OWLIM-SE and 3rd party jar files so that it can be used immediately after deployment.

# Configuration

By default OWLIM internal data files are stored in the user home directory. storage partition is not the same one intended to host the OWLIM internal data, this can be changed by adding the following parameter to 'JAVA_OPTS' prior to running the application server:
`export JAVA_OPTS='-Dinfo.aduna.platform.appdata.basedir=/other/dir/'`

# RDF Data Loading

# Data Access / Querying