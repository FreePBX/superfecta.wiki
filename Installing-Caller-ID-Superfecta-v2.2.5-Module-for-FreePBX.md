## Overview, and Installation Instructions.

**NOTICE: These instructions are for installing legacy versions of Superfecta for end of life versions of FreeBPX. Current versions of FreePBX should have Superfecta installed from the "Extended" repo in Module Admin.**

#### Purpose:

Caller ID Superfecta provides caller ID lookup from multiple sources, including SugarCRM, Astridex, and several online sources.
This module installs the Caller ID Superfecta as a FreePBX Module.  As a Module, the Configuration items can be easily changed from the Web ui.

#### Preperation:

If you have created your own data source, or performed custom modification to any of the Superfecta stock data sources – manually back them up to a safe location before upgrading the module – as these sources will be deleted without warning during upgrade and install. 

#### Installation:

**Step 1:** Download the most current version of the module to your desktop [From Here](http://pbxossa.org/files/superfecta/)

Don’t decompress the archive!

**Step 2:** Use a web browser to access FreePBX on your PBX. Choose Tools, Module Admin, Upload Module. 

Now, browse to the superfecta-latest.tgz  file on your Desktop and click the Upload button. Now click local module administration, scroll down and click on CID Superfecta and then the Install radio button. Now click Process, and complete the usual FreePBX install and reload process.

**Step 3:** Use a web browser to access FreePBX on your PBX. Choose Setup, CID Superfecta.

You will be presented with configuration screen.  Establish settings that make sense for your PBX, and Save your changes.

#### For FreePBX Administrative ACL users ONLY:

**Step 4:** Using FreePBX, create a new user in Administrator.  Assign this user permissions over ONLY the SUPERFECTA module.

**Step 5:** Use a web browser to access FreePBX on your PBX. Choose Setup, Caller ID Look Up Sources.

The module installer has already created the entry for Caller ID Superfecta. Select if from the list.  In the USERNAME and PASSWORD, enter the Username and password you created for this purpose in FreePBX Administrator.

#### For PBXIAF users ONLY:

**Step 4:** Use a web browser to access FreePBX on your PBX. Choose Setup, Caller ID Look Up Sources.

The module installer has already created the entry for Caller ID Superfecta. Select if from the list.  In the USERNAME enter MAINT, PASSWORD field enter your current PBXIAF MAINT password.

**Asterisk Compatibility**
This Module is tested and known to work with Asterisk versions 1.4 - 1.8.

**_Credits:_**
The CallerID Superfecta was written originally by Ward Mundy, as the Caller ID Trifecta and later converted to FreePBX Module format by Tony Shiffer & Jerry Swordsteel. It has continuously evolved to support more sources, and is now maintained by the PBX Open Source Software Alliance (POSSA): http://pbxossa.org