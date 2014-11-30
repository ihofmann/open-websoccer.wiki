# How to install the OpenWebSoccer-Sim

## First, get ready

In order to install the software, following is required:

* Microsoft Windows users: You have an application for extracting ZIP files, e.g. 7zip.
* A web server with FTP access. A comparison of various web host providers can be found at, for instance, whoishostingthis.com.
* You know the credentials of your FTP access and MySQL database (server name, database name, user, password).

## Note: Migration from H&H WebSoccer 2

If you are using the original version of H&H WebSoccer 2, revision 2.91, you can upgrade as follows:

1. Create a backup of your current database.
1. Switch to offline mode.
1. Install the new software according to this manual.
1. Make sure that you enter the exact same database table prefix that you are already using for the old version. The installer will update all existing tables.

**Important:** The installation of the new version will make all existing passwords unusable. Your users will need to request a new password.