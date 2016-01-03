## General data flow
The main module exports factory function, creating one testing session for each of provided browsers. To find out which browsers user wishes to launch, `browsers` parameter has to be resolved. It's done by `parse-browsers` module which outputs
flat collection of browsers in standardized format (see inline docs of `BrowserDefinition` object class). Then, for each such browser and chosen provider (SauceLabs or BrowserStack are supported currently), testing session is created (module `session`, which uses `connect` internally). Sessions are launched independently, according to concurrency limit specific for the provider. When all sessions are finished (successfully or not), final results object is created.

## Session
Defines steps of the testing session, mostly by calling `connector` methods in some order.

## Connect
Creates WebDriver connection using given provider, defines high-level functions for managing this connection.

## Provider
Provider is a class implementing `Provider` interface, which consist of basic, low-level functions operating on WebDriver instance. Provider should contain only custom logic, anything that becomes common should be moved to `connect` module or extracted to kind of utils module.