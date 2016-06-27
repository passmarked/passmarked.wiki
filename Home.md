[Passmarked](http://passmarked.com) is a suite of tests that can be run against any page/website to identify issues with parity to most online tools like PageSpeed,Dareboost and SSL Labs in one package.

The `passmarked` terminal client is intended for use by developers to integrate into their workflow / CI Servers but also integrate into their own application that might need to test websites and provide realtime feedback.

For those on the war path the direct API is also provided to allow anyone to integrate from any language at [api.passmarked.com](https://api.passmarked.com).

## Installing

To install from [NPM](https://www.npmjs.com/package/passmarked):

```bash
npm install -g passmarked
```

Test if installed correctly by running:

```bash
passmarked version
```

See [www.npmjs.com/package/passmarked](https://www.npmjs.com/package/passmarked) for the module information page.

## API Methods

The module is also usable as NPM module by NodeJS by requiring as a library:

```javascript
var passmarked = require('passmarked');
```

### [Authentication](https://github.com/passmarked/passmarked/wiki/authentication)

Details on authentication to the API, what you need and where to get it from.

### [create](https://github.com/passmarked/passmarked/wiki/create)

Details on starting and monitoring a report on our platform using the `passmarked` API.

### [get](https://github.com/passmarked/passmarked/wiki/get)

Details to download a historical report from our datastore.

### [websites](https://github.com/passmarked/passmarked/wiki/websites)

Details on how to retrieve a list of registered websites that can be crawled by the configured token.

### [whoami](https://github.com/passmarked/passmarked/wiki/whoami)

Details on returning information of the user's profile

### [balance](https://github.com/passmarked/passmarked/wiki/balance)

Returns the current balance of credits that the token has access to

## License

Copyright 2016 Passmarked Inc

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
