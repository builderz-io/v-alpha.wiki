## Introduction
VCore includes all modules and exposes all their methods, that interact with ledgers, the DOM and the app's state. It also includes useful helper methods. Using VCore, Themes and Plugins can be created in a unified way. have a glance over the methods and you can get the gist of what this library does.

## VCore Methods

```javascript
// Functionality

setRoute( which, data );

getEntity( which, data );

setEntity( which, data, whichLedger );

getMessage( data );

setMessage( which, data, whichLedger );

getTransaction( data );

setTransaction( which, data, whichLedger );

// DOM

castNode( data ); // shorthand cN( data )

setNode( targetNode, data ); // shorthand cN( data )

getNode( which );

setAnimation( targetNode, css, options ); // combine css and object into data object ?

setStyle( whichId, data );

setClick( whichNode, handler );

getCss( which );

castRemToPixel( remValue );

// Ledgers

setData( which, data );

getData( which, data );

// State

getState( which );

setState( which, data );

getNavItem( which );

setNavItem( data );

getCookie( which );

setCookie( which, data );

// Helper for Formatting

castTime( which, whichFormat );

castLinks( which );

castCamelCase( which );

castInitials( which );

// Helper

getIcon( which );

pipe( ...functions );

// Helper Translation

i18n( which );

// Init

getSetting( which );

getApiKey( which );

getNetwork( which );

// Web3

getWeb3Provider();

getAccountState( which );

getContractState();
```