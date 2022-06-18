# How to run the User Interface locally

## Prerequisites

- **[NodeJS/npm](https://nodejs.org/)** to start the local server for the User Interface
- **[Metamask browser extention](https://metamask.io/)** if you want to test the User Interface with a wallet


## Setup

1. Clone the v-alpha repository 

``` git clone https://github.com/valueinstrument/v-alpha.git ``` 

2. Navigate to the web-interface folder

``` cd web-interface ```

3. Install node modules

``` npm i ``` 

4. Checkout the "development" branch 

``` git checkout development ``` 

5. Start the UI server 

``` node server-ui ``` 

6. Open app in browser of choice 

``` http://localhost:4021/ ``` 

7. Add yourself and some more demo entries like a "Business" 

## UI Settings

The app-development.html file includes the settings-object, in which endpoints, plugins and other things can be set.

- In order to make local development easier, we provide a test-database, which can be accessed using the follwoing setting:

``` namespaceEndpoint: 'firebase-development' ```  

- The app shows a logger and reset button on the left side in development mode, and also behaves slightly different to make development and testing faster. This can be disabled with:

``` devMode: false ``` 





