# Letting the User have Input

General notes on updating/adding new input from the UI to the existing code flow

## Adding an input to the Configuration

You can define its form/format in `src/models/configuration.js`

## Tacking on a Listener 

`src/main.js` has the `window.addEventListener('DOMContentLoaded'`, which is where we find the DOM elements and tack on their listeners. Likely import your listener logic from `'src/utils/clickHandlers.js'. Those functions need to be `export`ed, remember. 

## Dynamically rendered content based on input

`renderFormFromSettings(configuration)` is in `src/utils/renderUtils.js` 