
* The page builder configuration present in the Ahead is sent to framework via an async function. 
* Framework accepts it and sends it to amp library.
* Amp library accepts it as an additional config and sends it back to Frontend through framework. 
* The below function needs to be added in the Ahead front end which gets the Pagebuilder configuration. 

```const additionalConfigWrapper = async config => {
  const additionalConfig = await config.memoizeAsync(
    `pbConfig_${config["publisher-id"]}`,
    async () => await getPbConfig(publisher, config)
  );
  return Object.assign({}, { ...additionalConfig });
};
```

* Key named `getAdditionalConfig` with value of `additionalConfigWrapper` should be added to ampRoutes in Ahead. As the name suggests, it is getting the additional config I.e., the page builder config through additional config wrapper. 

```
getAdditionalConfig: additionalConfigWrapper
```

* Pagebuilder is integrated with Amp Library.
