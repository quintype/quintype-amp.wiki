* Make sure to go through [this](https://github.com/quintype/quintype-amp/wiki/Page-Builder-Integration) before doing the below.  
* The subscriptions object is added inside the feature config as mentioned in the subscriptions [documentation](https://developers.quintype.com/quintype-amp/tutorial-subscriptions.html).
* The values are to be picked up the Pagebuilder config, which are added in database inside general settings -> amp , the subscriptions object somewhat looks like this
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
* Connect to Pagebuilder database and edit the values. Like below -
```
   general : {
     "amp": {
       "enableSubscriptions": true,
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