Welcome to the Pydio 7 Beta Release Page. 

# Beta Program Description

As a self-hosted software, Pydio is deployed on many different environments, each of them having their own specificities. Furthermore, all the possible drivers for storage, and plugins, that may be used or not on each install make it almost impossible to have a 100% coverage testing. 

For that reason, it is crucial to have as much people as possible to test Pydio in their own environment, with their own constraints, and not only by installing the new version on a new screenshot, but at best by testing a real upgrade of their existing systems (with real data, real users).

To do this right, we want to restrict the beta-program to really motivated admins/developers, and we will provide a real-time support channel to help debug, find issues, and make sure the stable version will go out ... stable. If you are not already registered, please simply [fill in this form](https://pydio.typeform.com/to/hf6K4O) with your email address. We will grant you access to the chatroom, and point to various available resources for testing.

[Must-read : PHP changes under the hood](./Pydio-7-Beta---Must-Read-PHP-Changes)

# Performing / Troubleshooting Upgrade

Pydio Beta1 is available as Pydio Core 6.5.1 on the "Development" Channel. You just have to switch the updater plugin to this channel and check for update. 
Upgrade should successfully load the new source code, and apply the following changes : 
* Update .htaccess content
* Update data/public/share.php content for backward compatibiliy
* Update AWS SDK Version to v3 (the aws.phar is no more required, we embed an up-to-date sdk in Pydio).

After the upgrade procedure, and until you are logged out, you will probably see sone "Internal Errors" appear, as the data stored in the session (inc. your user object) will be out-of-sync with the new code. Clearing your browser cookies and reload should fix the problem. 