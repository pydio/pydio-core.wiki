Welcome to the Pydio 7 Beta Release Page. 

# Beta Program Description

As a self-hosted software, Pydio is deployed on many different environments, each of them having their own specificities. Furthermore, all the possible drivers for storage, and plugins, that may be used or not on each install make it almost impossible to have a 100% coverage testing. 

For that reason, it is crucial to have as much people as possible to test Pydio in their own environment, with their own constraints, and not only by installing the new version on a new screenshot, but at best by testing a real upgrade of their existing systems (with real data, real users).

To do this right, we want to restrict the beta-program to really motivated admins/developers, and we will provide a real-time support channel to help debug, find issues, and make sure the stable version will go out ... stable. If you are not already registered, please simply [fill in this form](https://pydio.typeform.com/to/hf6K4O) with your email address. We will grant you access to the chatroom, and point to various available resources for testing.

# Must-Read: changes under the PHP hood

## Php Standards Recommandations

The PHP code had a **massive** rewrite, following more modern PHP recommandations, particularly: 
* Namespaces for all pydio classes
* PSR4 for class loading
* Composer for external dependencies
* PSR7 Pattern for Http server modelisation, using Zend\Diactoros implementation of RequestInterface / ResponseInterface and our own implementation of the Middleware pattern.
* Pydio core code (which is not inside plugins) has been reorganized to split classes into smaller ones and make naming more comprehensive

*What does it imply ?*

100% of the PHP Classes were at least modified if not totally rewritten. Your custom plugins **will very probably be broken**. However, migration should not be that hard, and will be based on (1) using namespaces to import and call core classes and (2) changing main action methods signatures from array parameters to Request/Response parameters. See developer docs (TODO).  

## Routing

One huge step is at last the integration of an internal routing component, that will replace all the fancy RewriteRules that we had. This is super powerful, and based on the nikic/fast-route component. 

*What does it imply ?*

The main .htaccess (and its web.config or nginx configs counterparts) will be extremely simplified. We now only need the redirection of all request to /index.php. For the .htaccess case, this should be applied automatically at upgrade. For example, the rewrite rules will now look like : 
```
RewriteEngine on
RewriteBase /pydio7
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule (.*) index.php [L]
``` 
Nice! And that's not all. 

*Shares access point*

With that new capacity, we could now remove the need of having a specific `data/public` folder for accessing the shared links, and we can easily configure the public access point that will as well be redirected to the main index.php. By default, it will now be served on `/public/` access point! For a new install, the data/public folder should now be unnecessary. For a previous install, upgrade will change the content of data/public/share.php to make sure links pointing to data/public are still working. 

## Context and session, caching

Another massive refactoring was done on how pydio code knows about the current 'context' in which it is operating : the context is a USER and a WORKSPACE. In the previous versions (and since AjaXplorer time), this information was stored in the session: when a user logs in and go to a given workspace, the session was updated with this current state. And then in every part of the code, we accessed the session to know about that. This was ok, but had a limitation for applying actions that should have an impact on an other context. For example, when an action done inside a shared workspace should notify its "parent workspace" that something happened, there was some hacky temporary session switching + switch back to current. 

Now instead, this Context information is passed all along the code via function parameters, and only a very top layer is still managing the session context. 

Concretely, this allows us to implement new interesting features, like cross-workspace search on the user home page, and many administrative operations where admin can "impersonate" a user to launch a task on any given workspace. 

*What does it imply?*

If you read about the "registry" before, you may know that this User/Workspace couple is also tightly linked to a given version of the "registry": when a user1 is logged on workspace1, the current registry is reflecting this by using the user1 role and workspace configs to enable/disable some features. Handling multiple contexts internally thus imply to handle multiple versions of the registry as well, which can be resource intensive.  
For that reason, we pushed forward the use of Caching, and it is really, *really* recommanded to use an in-memory caching system with Pydio. Basically, APC/APCu is quite easy to install and should be the solution. Using an external Redis server would be a very good option for large scale deployments.     


# Performing / Troubleshooting Upgrade