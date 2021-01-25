* Make sure to go through [this](https://github.com/quintype/quintype-amp/wiki/Page-Builder-Integration) before doing the below.  
* The subscriptions object is added inside the `featureConfig` as mentioned in the subscriptions [documentation](https://developers.quintype.com/quintype-amp/tutorial-subscriptions.html).
* The values are to be picked up by the Pagebuilder config, which are added in database inside general settings -> amp , the subscriptions object somewhat looks like this
```
 subscriptions: {
      services: {
        authorizationUrl: ({ story, config }) => {
          const atKey = get(config, ["additionalConfig", "general", "amp", "accesstypeKey"], null);
          const brkId = get(
            config,
            ["additionalConfig", "general", "amp", "BridgekeeperAccesstypeIntegrationId"],
            null
          );
          if (!atKey || !brkId) return null;
          return `https://ace-web.qtstage.io/api/access/v1/stories/${
            story["story-content-id"]
          }/amp-access?key=${atKey}&accesstype_integration_id=${brkId}&readerId=READER_ID`;
        },
        pingbackUrl: ({ story, config }) => {
          const atKey = get(config, ["additionalConfig", "general", "amp", "accesstypeKey"], null);
          const brkId = get(
            config,
            ["additionalConfig", "general", "amp", "BridgekeeperAccesstypeIntegrationId"],
            null
          );
          if (!atKey || !brkId) return null;
          return `https://ace-web.qtstage.io/api/access/v1/stories/${
            story["story-content-id"]
          }/amp-pingback?key=${atKey}&accesstype_integration_id=${brkId}&readerId=READER_ID`;
        },
        actions: {
          login: ({ config }) => `${get(config, ["additionalConfig", "general", "amp", "loginPageUrl"], null)}`,
          subscribe: ({ config }) =>
            `${get(config, ["additionalConfig", "general", "amp", "subscriptionPageUrl"], null)}`
        }
      },
      score: {
        supportsViewer: 10,
        isReadyToPay: 9
      },
      fallbackEntitlement: {
        source: "fallback",
        granted: ({ config }) => `${get(config, ["additionalConfig", "general", "amp", "fallback", "granted"], false)}`,
        grantReason: ({ config }) =>
          `${get(config, ["additionalConfig", "general", "amp", "fallback", "grantReason"], "")}`,
        data: {
          isLoggedIn: ({ config }) =>
            `${get(config, ["additionalConfig", "general", "amp", "fallback", "isLoggedIn"], "")}`
        }
      }
    }
```
* Connect to Pagebuilder database and edit the values. Like below - 
Note: `loginPageUrl` and `subscriptionPageUrl` are mandatory. 

```
   general : {
     "amp": {
       "accesstypeKey": "1MMmdsHimbytzjKXYGcv8Xwj",
       "BridgekeeperAccesstypeIntegrationId": "14",
       "loginPageUrl": "https://ace-web.qtstage.io/login",
       "subscriptionPageUrl": "https://ace-web.qtstage.io/subscription",
       "fallback": {
           "granted": true,
           "grantReason": "SUBSCRIBER",
           "isLoggedIn": true
       }
     }
   }
```
* Check this [documentation](https://github.com/quintype/page-builder/wiki/Mongodb-GUI-(Robo-3T)) to connect to Pagebuilder staging database 
* Run Tunnelblick
* Check the updated configuration here https://pagebuilder.staging.quintype.com/api/v1/accounts/97/config
* Open the frontend and see the feature reflected. 