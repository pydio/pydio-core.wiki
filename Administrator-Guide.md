> [This is a proposal, fixme]

# Configuration Guide

## Quick Start : deploy, follow install, use.

Deploy AjaXplorer in a couple of steps :

1. Download and deploy archive on your server

2. Run through the diagnostic and fix your server configurations

3. Run through the installer to be up and running quickly

4. Use AjaXplorer.

### Deploy archive on your server

Download the latest stable version from [http://ajaxplorer.info/download Download Page], either as ZIP or TAR.GZ format.

Using your favorite FTP client or SCP command, upload this package to your webserver, and extract its content to a web-accessible folder (e.g. */var/www/ajaxplorer*).

Make sure the *data* path is writeable by the webserver. For example :
<code>chown -R www-data:www-data /var/www/ajaxplorer/data</code>

### Run through the diagnostic and fix the necessary errors

Most commons problems will be the followings [TBC]

### Run through the installer

[TBC]

## Upgrading AjaXplorer



## Setting up Configuration storage

## Setting up Authentication driver(s) 

### Sql-based authentication driver
### LDAP activation / parameters mapping

## Workspaces : connecting to various data store

### Most standard : fs
### Accessing remote servers : ftp, sftp, webdav, smb .. .
### Access.fs + meta.mount
### Access.dropbox, access.s3

## Workspaces : additional features

### Metastore, meta & index plugins
### Metadata
### Notifications
### Versionning
### Enabling Quotas
### Lucene indexation
### Other …

## Roles  

### Inheritance, groups and users roles
### Parameters & Actions tabs
### Example : disable and action for a subset of users

# Enrich the user experience

## Activate editors and alternative up loaders : exif, imagick, java upload applet.  

## Command Line version of the server

## WebSocket server activation

## WebDAV server

## Tuning server performances : APC, PowerFS, XSendFile

## Fine-tune the place of the actions in the GUI

# Advanced configurations

## Setting up emailer

## Using the task scheduler to purge expired files

## Creating workspace templates to let users create their own workspace

## Defining custom variables in repository options

## Going further with custom variables

## Setting up a remote authentication to your custom CMS

## Setting up a remote authentication to your custom CMS (II) testing mobile access

## Recommended architecture for cloud-based deployment

# Securing your installation

## AjaXplorer security model

## Switching to HTTPS

## Make sure your Apache / IIS / NginX is correctly setup