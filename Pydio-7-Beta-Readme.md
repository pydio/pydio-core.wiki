Welcome to the Pydio 7 Beta Release Page. 

# Beta Program Description

As a self-hosted software, Pydio is deployed on many different environments, each of them having their own specificities. Furthermore, all the possible drivers for storage, and plugins, that may be used or not on each install make it almost impossible to have a 100% coverage testing. 

For that reason, it is crucial to have as much people as possible to test Pydio in their own environment, with their own constraints, and not only by installing the new version on a new screenshot, but at best by testing a real upgrade of their existing systems (with real data, real users).

To do this right, we want to restrict the beta-program to really motivated admins/developers, and we will provide a real-time support channel to help debug, find issues, and make sure the stable version will go out ... stable. If you are not already registered, please simply [fill in this form](https://pydio.typeform.com/to/hf6K4O) with your email address. We will grant you access to the chatroom, and point to various available resources for testing.

[Must-read : PHP changes under the hood](./Pydio-7-Beta---Must-Read-PHP-Changes)

# Must-Read: changes under the PHP hood

## Php Version Requirements

Due to new third-party libraries we use in Pydio code, PHP minimal version is not bumped to **5.6**. Version 7 should be supported out-of-the-box as well.

## Php Standards Recommandations

The PHP code had a **massive** rewrite, following more modern PHP recommandations, particularly: 
* Namespaces for all pydio classes
* PSR4 for class loading
* Composer for external dependencies
* PSR7 Pattern for Http server modelisation, using Zend\Diactoros implementation of RequestInterface / ResponseInterface and our own implementation of the Middleware pattern.
* Pydio core code (which is not inside plugins) has been reorganized to split classes into smaller ones and make naming more comprehensive

### What does it imply ?

100% of the PHP Classes were at least modified if not totally rewritten. Your custom plugins **will very probably be broken**. However, migration should not be that hard, and will be based on (1) using namespaces to import and call core classes and (2) changing main action methods signatures from array parameters to Request/Response parameters. 
Were the standard signature for plugin actions used to be 
```php
/**
 * @param string $actionName Name of the current action
 * @param array $httpVars Array of key value passed through GET or POST
 * @param array $fileVars Array of file data parsed by php upload.
 */
public function myAction($actionName, $httpVars, $fileVars){
    echo "Hello World";
}
```
It is now
```php
use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ServerRequestInterface;
use Psr\Http\Message\UploadedFileInterface;

/**
 * @param string $requestInterface A Psr\
 * @param array $responseInterface Array of key value passed through GET or POST
 */
public function myAction(ServerRequestInterface $requestInterface, ResponseInterface &$responseInterface){
    $actionName    = $requestInterface->getAttribute("action");
    $httpVars      = $requestInterface->getParsedBody();
    /** @var UploadedFileInterface[] $uploadedFiles */
    $uploadedFiles = $request->getUploadedFiles();
    $responseInterface->getBody()->write("Hello World");
}
```
Although the first one is still made backward-compatible, it is highly recommended to switch to the new signature.

## Routing

One huge step is at last the integration of an internal routing component, that will replace all the fancy RewriteRules that we had. This is super powerful, and based on the nikic/fast-route component. 

### What does it imply ?

The main .htaccess (and its web.config or nginx configs counterparts) will be extremely simplified. We now only need the redirection of all request to /index.php. For the .htaccess case, this should be applied automatically at upgrade. For example, the rewrite rules will now look like : 
```
RewriteEngine on
RewriteBase /pydio7
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule (.*) index.php [L]
``` 
Nice! And that's not all. 

### Shares access point

With that new capacity, we could now remove the need of having a specific `data/public` folder for accessing the shared links, and we can easily configure the public access point that will as well be redirected to the main index.php. By default, it will now be served on `/public/` access point! For a new install, the data/public folder should now be unnecessary. For a previous install, upgrade will change the content of data/public/share.php to make sure links pointing to data/public are still working. 

## Context and session, caching

Another massive refactoring was done on how pydio code knows about the current 'context' in which it is operating : the context is a USER and a WORKSPACE. In the previous versions (and since AjaXplorer time), this information was stored in the session: when a user logs in and go to a given workspace, the session was updated with this current state. And then in every part of the code, we accessed the session to know about that. This was ok, but had a limitation for applying actions that should have an impact on an other context. For example, when an action done inside a shared workspace should notify its "parent workspace" that something happened, there was some hacky temporary session switching + switch back to current. 

Now instead, this Context information is passed all along the code via function parameters, and only a very top layer is still managing the session context. 

Concretely, this allows us to implement new interesting features, like cross-workspace search on the user home page, and many administrative operations where admin can "impersonate" a user to launch a task on any given workspace. 

### What does it imply?

#### Caching Required

If you read about the "registry" before, you may know that this User/Workspace couple is also tightly linked to a given version of the "registry": when a user1 is logged on workspace1, the current registry is reflecting this by using the user1 role and workspace configs to enable/disable some features. Handling multiple contexts internally thus imply to handle multiple versions of the registry as well, which can be resource intensive.  

For that reason, we pushed forward the use of Caching, and **it is really, really recommended to use an in-memory caching system with Pydio**. Basically, APCu extension is quite easy to install and should be the solution. Using an external Redis server would be a very good option for large scale deployments.

#### Codes modification (for custom devs)

Typically where a plugin code was trying to find the current user, it was done in Pydio6 with 
```php
$loggedUser = AuthService::getLoggedUser();
````
Now the context is passed through the RequestInterface object: 
```php
$ctx = $requestInterface->getAttribute("ctx");
$crtUser = $ctx->getUser();
```

## Removed features

Please note that some legacy features, that were already discouraged since a couple of versions **were now totally removed**: 
* PLUGINS : auth.serial / conf.serial plugins
* PLUGINS : access.remote_fs / auth.cmsms
* THEMES : oxygen, umbra, vision. All except orbit were removed, we'll rework a new theme system based on orbit in the future.

If you are using one of these, upgrade should not be possible.

# Performing / Troubleshooting Upgrade

Pydio Beta1 is available as Pydio Core 6.5.1 on the "Development" Channel. You just have to switch the updater plugin to this channel and check for update. 
Upgrade should successfully load the new source code, and apply the following changes : 
* Update .htaccess content
* Update data/public/share.php content for backward compatibiliy
* Update AWS SDK Version to v3 (the aws.phar is no more required, we embed an up-to-date sdk in Pydio).

After the upgrade procedure, and until you are logged out, you will probably see sone "Internal Errors" appear, as the data stored in the session (inc. your user object) will be out-of-sync with the new code. Clearing your browser cookies and reload should fix the problem. 