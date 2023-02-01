Working with our API RPC-JSON is easy. It is important to be authenticated with Basic Auth Header on every request only.

Basic Auth Header is based on your rpcuser:rpcpassword (from your xrhodium.conf file) and is encoded with base64.

You can read more on this [How to work with basic authentication](https://github.com/XRCPlatform/blockcore/wiki/How-to-work-with-basic-authentication).

After having done this you can easily call all from the [API RPC-JSON documentation](https://github.com/XRCPlatform/xrhodiumnode.rpcdocu).

Example of a call:

    curl -X POST http://127.0.0.1:16661/ -H 'Authorization: Basic **Basic Auth Header**' -H 'Content-Type: application/json' -H 'cache-cont