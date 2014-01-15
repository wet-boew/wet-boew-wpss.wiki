The WPSS Validation Tool requires a Perl distribution installed on the workstation, and .pl files are associated with the Perl interpreter. The WPSS Validation Tool has been tested with Strawberry Perl 5.18.1 and ActivePerl version 5.14. Other versions of Strawberry Perl or ActivePerl and other Perl installations may not work as expected or may be missing required modules.

## System Requirements
To use the WPSS Validation Tool, you need:
* Windows XP or Windows 7,
* Java runtime environment 1.6.0 (other versions may not work),
* Python version 2.7.3 or 2.7.6,
* Strawberry Perl 5.18.1 (32 bit) or ActiveState Perl 5.14 (does not support 5.16),
* Only one installation of Perl on the system. Multiple installations may cause problems.

If you do not have the Perl or Python, you will need to install them manually. You can find installations at:

* Python 2.7.6 available from [http://python.org/ftp/python/2.7.6/python-2.7.6.msi](http://python.org/ftp/python/2.7.6/python-2.7.6.msi)
* Strawberry Perl 5.18.1 (32 bit) available from [http://strawberry-perl.googlecode.com/files/strawberry-perl-5.18.1.1-32bit.msi](http://strawberry-perl.googlecode.com/files/strawberry-perl-5.18.1.1-32bit.msi)
* ActiveState Perl 5.14 [http://www.activestate.com/activeperl/downloads](http://www.activestate.com/activeperl/downloads)

For the Perl and Python installs, accept the default settings during the installation process.
 
## Remove Existing .pl File Associations

Before installing the WPSS Tool, remove any existing .pl file type associations. The installation of Strawberry Perl or ActivePerl will create a new association to ensure the proper execution of Perl applications.

**To remove the .pl file association:**

1. Go to **Start > Settings > Control Panel**.
2. Click **Folder Options**.
3. Click the **File Types** tab.
4. In the **Registered file types list**, locate and click the **.pl** entry.
5. Click **Delete**.
6. Click **OK**.

## Installing the WPSS Tool

To install the WPSS Validation Tool, double-click the WPSS_Install.exe file and follow the instructions on the screen.
 
![WPSS Validation Tool Install Icon](https://github.com/wet-boew/wet-boew-wpss/blob/master/screen_captures/install_icon.png)

The default installation folder for the WPSS Validation Tool is C:\Program Files\WPSS_Tool.

**See Also:**
* [Read Me](https://github.com/wet-boew/wet-boew-wpss/wiki/Wpss-validation-tool-4.01-readme)
* [Uninstall Instructions](https://github.com/wet-boew/wet-boew-wpss/wiki/Uninstall-Instructions)
* [WPSS Validation Tools Page](https://github.com/wet-boew/wet-boew-wpss/wiki)