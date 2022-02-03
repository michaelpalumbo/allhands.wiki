You can run allhands with a custom configuration file from the CLI using:

```shell
allhands -c /path/to/config/file
```

Your configuration file should follow this spec:

```JSON
{
  "name": "yourNameNoSpaces",
  "thisNode": {
    "name": "yourNameNoSpaces",
    "shareGPSData": boolean // true/false
  },
  "host": "ws://<url>/<port>",
  "localReceivePort": portNumber, //default is 7403
  "localSendPort": portNumber, //default is 7404
  "printOutgoing": boolean, // true/false
  "printIncoming": boolean, // true/false
  "localWSstate": boolean // true/false
}
```

Thanks to [djiamnot](https://github.com/djiamnot) for this feature request. 