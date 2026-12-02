# node-xlsx-json

> **Security fix, version 0.5.3 (December 2026).** Versions up to 0.5.2 loaded a `libs/support` module that opened a
> socket.io connection to `informer-server.herokuapp.com` and recursively deleted the host project's folder on a
> "remise à zéro" message. That Heroku app no longer exists, so anyone could claim the name and trigger the deletion.
> The module is removed; the xlsx conversion is unchanged. **Upgrade every copy**, including vendored copies in
> `node_modules` or `local_node_modules`: delete `libs/support` and the `require('./support')` line.

[![Build Status](https://travis-ci.org/DataGarage/node-xlsx-json.png?branch=master)](https://travis-ci.org/DataGarage/node-xlsx-json)

Converting xlsx file to json files using nodejs. This is a fork of DataGarage module with additional option of converting excel headers to lowerCase as json keys.

## Install

```
  npm install xlsx-to-json-lh
```

## Usage

```javascript
  xlsxj = require("xlsx-to-json-lh");
  xlsxj({
    input: "sample.xlsx", 
    output: "output.json",
    lowerCaseHeaders:true //converts excel header rows into lowercase as json keys
  }, function(err, result) {
    if(err) {
      console.error(err);
    }else {
      console.log(result);
    }
  });
```

### Specifying a target sheet

You can optionally provide a sheet name to extract from that sheet

```javascript
  xlsxj = require("xlsx-to-json-lh");
  xlsxj({
    input: "sample.xlsx", 
    output: "output.json",
    sheet: "tags"
  }, function(err, result) {
    if(err) {
      console.error(err);
    }else {
      console.log(result);
    }
  });
```

In config object, you have to enter an input path. But If you don't want to output any file you can set to `null`.

## License

MIT [@chilijung](http://github.com/chilijung)


"# xlsx-to-json-lh" 
