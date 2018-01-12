# D-Bus API Reference

**Service** `br.org.cesar.knot1`

## Settings interface

**Name**          `br.org.cesar.knot1.Settings`

**Object path**   `/br/org/cesar/knot1/Settings`

### Methods

`Reset()`

Resets the gateway to factory settings. Calls `Reset` on all gateway
services.

`Apply()`

Applies the current settings and try to start all the services.

### Properties

`Ready` [`b`] [readonly]

Whether this gateway is configured and ready to use.

`Cloud` [`a{sv}`] [readwrite]

The configuration of the cloud service this gateway must connect to. It is a dictionary containing the `hostname` key (string, `s`) and the `port` key (unsigned 16-bit integer, `u`).

`Gateway` [`a{sv}`] [readwrite]

The configuration this gateway must use when it needs to identify itself with the cloud service. It is a dictionary containing the `uuid` key (string, `s`) and `token` key (string, `s`).

`User` [`a{sv}`] [readwrite]

The user credentials the gateway must use to perform operations on behalf of a user. It is a dictionary containing the `uuid` key (string, `s`) and the `token` key (string, `s`).

## Service interface

**Name**          `br.org.cesar.knot1.Service`

**Object path**   `/br/org/cesar/knot1/{Service0, Service1, ...}`

### Methods

`Reset()`

Resets the service to factory settings.

`Start()`

Starts the service.

`Stop()`

Stops the service.