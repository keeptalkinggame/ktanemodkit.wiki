# Custom Modules

Prefabs that have the KMBombModule component will be treated as new modules and added to the pool of available modules during Freeplay rounds. There are several examples in the mod kit that you can examine to see how a module is constructed.

OnActivate and OnDeactivate callbacks that the game uses to let your module know when the bomb is active. Your module shouldn't do anything active and any displays should be off until it has received OnActivate.

HandlePass and HandleStrike are the methods that you can call into to inform the game that the module has been successfully solved or a mistake was made.

# Manual Page

Each module should have a manual page associated with it similar to the pages in the official manual. The official manual is written in HTML so the best way to create a custom manual page would be to grab the HTML version of the manual from www.bombmanual.com and modify one of the module pages.

There is no mechanism for distributing or packaging manual pages at the moment. In the future, we will investigate including manual pages with the mod itself.