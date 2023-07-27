# loadwmc in (modern) mapbender fat client
* click on this button to start the dialog with the list of available wmc documents

  ![grafik](https://github.com/mrmap-community/Mapbender2.8/assets/85093749/90b2f256-2662-4457-af0e-e750a7d1d944)

* the list of wmc is generated while the gui is loaded

  ![grafik](https://github.com/mrmap-community/Mapbender2.8/assets/85093749/2df01fc8-45e5-4700-ab40-c1cd6784af5f)

* you can define a reload of the list, so every time the button is clicked, the list is reloaded from the server
* to achiev this, create an `element_var` in the module: `loadWMC_Button`

  `Name: reinitializeLoadWmc`

  `Value: true`

  `Type: var (JavaScript Variable)`

