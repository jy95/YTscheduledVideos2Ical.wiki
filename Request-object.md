In order to get results, Youtube send this kind of object inside the body part : 

```json
{
   "order": "VIDEO_ORDER_DISPLAY_TIME_DESC",
   "pageSize":30,
   "mask":{
      "channelId":true,
      "videoId":true,
      "lengthSeconds": false,
      "premiere":{
         "all":false
      },
      "status":true,
      "thumbnailDetails":{
         "all": false
      },
      "title":true,
      "uploadProgress":{
         "all":false
      },
      "timeCreatedSeconds":true,
      "timePublishedSeconds":true,
      "permissions":{
         "all":false
      },
      "origin":false,
      "livestream":{
         "all":false
      },
      "metrics":{
         "all":false
      },
      "responseStatus":{
         "all":false
      },
      "selfCertification":{
         "all":false
      },
      "description":false,
      "privacy":true,
      "watchUrl":false,
      "downloadUrl":false,
      "scheduledPublishingDetails":{
         "all":true
      },
      "claimDetails":{
         "all":false
      },
      "statusDetails":{
         "all":false
      },
      "draftStatus":false,
      "monetizationDetails":{
         "all":false
      }
   },
   "context":{
      "client":{
         "clientName":62,
         "clientVersion":"creator_latest"
      },
      "request":{
         "returnLogEntry":false
      },
      "user":{
         "onBehalfOfUser":"109357956899638231093"
      }
   }
}
```

Warning : The page token (provided by the answer) must be used for next requests ^^

```jsx
{
  "pageSize":30,
  "pageToken" : "YOUR_TOKEN",
  ...
}
```