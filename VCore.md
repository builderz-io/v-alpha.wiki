## Introduction
VCore includes all modules and exposes all their methods, that interact with ledgers, the DOM and the app's state. It also includes useful helper methods. Themes and Plugins can be created in a unified way using VCore. Have a glance over the methods and you can get the gist of what this library does.

This library gets and sets things that are needed to deal with data and visualize it. The library also allows to cast things, meaning to create or convert things in-memory. Without exception, the methods in this library abstract functionality using:

- get...
- set...
- cast...

## VCore Methods

```javascript

/**
 * Note that this list may lag behind the latest commits, 
 * as the library is in active development
 */

// Functionality

setRoute( which, data );

getEntity( which, data );

setEntity( which, data, whichLedger );

getMessage( data );

setMessage( which, data, whichLedger );

getTransaction( data );

setTransaction( which, data, whichLedger );

// DOM

castNode( data ); // also as shorthand: cN( data )

setNode( targetNode, data ); // also as shorthand: sN( targetNode, data )

getNode( which );

setAnimation( targetNode, css, options );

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

setPipe( ...functions );

// Helper Translation

getTranslation( which ); // also as shorthand: i18n( which )

// Init

getSetting( which );

getApiKey( which );

getNetwork( which );

// Web3

getWeb3Provider();

getAccountState( which );

getContractState();
```