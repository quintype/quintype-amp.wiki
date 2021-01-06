# Pagebuilder integration :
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
* If this is added, it amp library is integrated with PB.

# Subscriptions feature PB integration - 

* The subscriptions object is added inside the feature config as mentioned in the subscriptions documentation. 
* The values are to be picked up the pagebuilder config, which are added in database inside general settings -> amp , the subscriptions object somewhat looks like this
```subscriptions: {
      services: {
        authorizationUrl: ({story, config}) => `${config[“sketches-host]}/api/access/v1/stories/${story['story-content-id']}/amp-access?key=${get(config.opts, ["additionalConfig", "general", "accesstypeIntegration", "accesstypeKey"], "")}&accesstype_integration_id=${get(config.opts, ["additionalConfig", "general", "accesstypeIntegration", "bridgeKeeperIntegrationId"], "")}&readerId=READER_ID`,
        pingbackUrl: ({story, config}) =>
          `${config[“sketches-host]}/api/access/v1/stories/${story['story-content-id']}/amp-pingback?key=${get(config.opts, ["additionalConfig", "general", "accesstypeIntegration", "accesstypeKey"], '')}&accesstype_integration_id=${get(config.opts, ["additionalConfig", "general", "accesstypeIntegration", "bridgeKeeperIntegrationId"], "")}&readerId=READER_ID`,
        actions: {
          login: ({config}) => `${get(config.opts, ["additionalConfig", "general", "amp", "loginPageUrl"], '')}`,
          subscribe: ({config}) => `${get(config.opts, ["additionalConfig", "general", "amp", "subscriptionPageUrl"], '')}`,
        }
      },
      score: {
        supportsViewer: 10,
        isReadyToPay: 9
      },
      fallbackEntitlement: {
        source: "fallback",
        granted: ({config}) => `${get(config.opts, ["additionalConfig", "general", "amp", "fallback", "granted"], '')}`,
        grantReason: ({config}) => `${get(config.opts, ["additionalConfig", "general", "amp", "fallback", "grantReason"], '')}`,
        data: {
          isLoggedIn: ({config}) => `${get(config.opts, ["additionalConfig", "general", "amp", "fallback", "isLoggedIn"], '')}`,
        }
      }
    }
```
* The values are directly picked up the pagebuilder database. 
* Connect to Pagebuilder database and edit the values in the general settings -> amp. 
* Check this [documentation](https://github.com/quintype/page-builder/wiki/Mongodb-GUI-(Robo-3T)) to connect to Pagebuilder staging database 
* Run Tunnelblick
* Check the updated configuration here https://ace-web.qtstage.io/route-data.json?path=/
* Open the frontend and see the feature reflected. 