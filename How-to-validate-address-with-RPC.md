**Node API RPC-JSON verification process**

It is safer to use node RPC for verification as it uses encrypt method to check if everything is ok.

Example of call:

    curl -X POST http://127.0.0.1:16661/ -H 'Authorization: Basic xxx==' -H 'Content-Type: application/json' -H 'cache-control: no-cache' -d [{"method":"validateaddress", "params":["TQgjBozrWtNCjCkPZwEDkXgCu7iDo4uraa"],  "id":1525052699893}]'

Example of result

    {"result":{"isvalid":true,"address":"TQgjBozrWtNCjCkPZwEDkXgCu7iDo4uraa","scriptPubKey":"76a914a16c034cffcf8ef2b45c7e81d96f61e1b2a953de88ac","ismine":false,"iswatchonly":false,"isscript":false},"error":null,"id":0}