Welcome to the Caller ID Superfecta Wiki
Last edit August 7, 2013

Caller ID Superfecta is a free, OSS FreePBX module that allows users to acquire a Caller ID Name (CNAM) based on the Caller ID Number (CID). Superfecta extends the basic Caller ID Lookup in FreePBX to allow searching of dozens of online and database sources, prioritize lookup sources and cache CNAM for later reuse. 

### 2.11.x User Information

#### Versioning and Compatibility
The current branch of this project is 2.11.x (formerly referred to as 3.x, you may still see the occasional reference to that number) and all development effort is focussed on this branch. The last development branch (2.2.x) is available for users who need it and is end of life in maintenance mode only. Superfecta 2.11.x is tested on FreePBX 2.11 and is known to work with both the FreePBX Distro and PBX in a Flash distro. Superfecta 2.11.x will work on FreePBX 2.10 but older versions of FreePBX will probably have to use Superfecta 2.2.x

#### Installation
Superfecta 2.11.x is available from the FreePBX 2.11 "Module Admin" repos. Enable all repositories, check online and install 'Caller ID Superfecta' like any other module.

For FreePBX 2.10 and earlier, Superfecta requires a manual installation:
1. Download the project tarball from here: http://pbxossa.org/files/superfecta/
2. In FreePBX, Module Admin, select 'upload modules' and navigate to the file downloaded in step 1. Click 'upload'
3. Back in 'Module Admin' again, scroll down the list to find, 'Caller ID Superfecta', click it then select install, then click process and follow the prompts until installation completes.


#### Superfecta Configuration


[[Understanding-Superfecta-CID---DID-Rules]]

### 2.11.x Developer Information
[Extended Functions for Data Source Development V3](https://github.com/POSSA/Caller-ID-Superfecta/wiki/Extended-Functions-for-Data-Source-Development-V3)
[[POSSA-PHP-Style-Guide]]
[[Working-with-GIT]]
[[Getting-CNAM-from-a-Web-Page]]

### Links to Legacy Wiki Pages
[[2.2.x-Legacy-Wiki-Pages]]