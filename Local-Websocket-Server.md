## Transmit incoming OSC data as JSON to a client on your machine

At present, allhands can send incoming OSC data as a JSON over its own local websocket server. To enable this select ```Yes``` when asked 'Transmit JSON data locally?'

The data will look like this:

```
{
  addressPattern: '/michael/knob/1',
  typeTagString: 34,
  dap: 'none', // or the secret handshake, if you have set one in your config
  cmd: 'OSC',
  date: 'Sat, 29 Jan 2022 01:03:08 GMT'
}
```

## Send control data to the allhands network using a websocket client:
**NOTE** This is not yet ready. Coming soon...

Connect to your machine's IP address (likely 'localhost'), and port 8080. 

The JSON must match the following:

```
{
  "addressPattern": ap,
  "typeTagString": msg,
}
```
Where ```ap``` is the *Address Pattern* of your OSC message. This looks like ```'/knob/1'``` and must begin with a forward slash and not end with a forward slash. 

Where ```msg``` is the *Type Tag String* of your OSC message. This can be anything, but in the case of a knob let's say that its an integer (though again it can be up to you). 
For example:

```
{
  "addressPattern": '/knob/1',
  "typeTagString": 34,
}
```

This JSON must be stringified before sending over the websocket. 


