Welcome to the Pydio 7 Beta Release Page. 

# Beta Program Description

As a self-hosted software, Pydio is deployed on many different environments, each of them having their own specificities. Furthermore, all the possible drivers for storage, and plugins, that may be used or not on each install make it almost impossible to have a 100% coverage testing. 

For that reason, it is crucial to have as much people as possible to test Pydio in their own environment, with their own constraints, and not only by installing the new version on a new screenshot, but at best by testing a real upgrade of their existing systems (with real data, real users).

To do this right, we want to restrict the beta-program to really motivated admins/developers, and we will provide a real-time support channel to help debug, find issues, and make sure the stable version will go out ... stable. If you are not already registered, please simply fill in the form ..... with your email address. We will grant you access to the chatroom, and point to various available resources for testing.

# Must-Read: changes under the PHP hood

## PSR ... 
The PHP code had a **massive** rewrite, following more modern PHP recommandations, particularly: 
* Namespaces for all pydio classes
* PSR4 for class loading
* Composer for external dependencies
* PSR7 Pattern for Http server modelisation, using Zend\Diactoros implementation of RequestInterface / ResponseInterface and our own implementation of the Middleware pattern.

What does it imply ? 

## Routing

# Performing / Troubleshooting Upgrade