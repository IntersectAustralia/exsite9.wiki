This document gives an overview of the system for future developers including those who may wish to reuse the application and/or contribute changes.

# Setting Up Your Local Environment
## Set up for Java and Eclipse

Install Oracle JDK 1.6 on your target platform.

Install Ant on your target platform.

ExSite9 makes heavy use of Eclipse Rich Client Platform (RCP) distributed with Eclipse Indigo (v3.7.2). Install the 'Eclipse Classic' bundle of Eclipse Indigo - as this bundle includes features required to build RCP functionality: http://www.eclipse.org/downloads/packages/eclipse-classic-372/indigosr2

Setup an environment variable named ECLIPSE_HOME to point to the root of your Eclipse installation. This is required for the ExSite9 build scripts.

To build cross-platform releases of ExSite9, the Eclipse Deltapack must also be installed for Eclipse Indigo v3.7.2 from http://download.eclipse.org/eclipse/downloads/drops/R-3.7.2-201202080800/

## Set up ExSite9 in Eclipse

Open Eclipse and 'Import Existing Projects' and point at the root of your exsite9 source tree. Import the following projects:
- 3rdParty
- exsite9
- exsite9 Libraries
- pde-build

## Key Components

## Build ExSite9

TODO: Stuff goes here ...

# Navigating The Code

TODO: Stuff goes here ...

# Automated Tests

TODO: Stuff goes here ...

# Guide For Contributing
We welcome any contributions to the code base. Please send us a pull request with your changes. Any changes should have accompanying tests, and the full test suite should be passing.