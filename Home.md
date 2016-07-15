# Welcome to the ping-url wiki!

## Usage

To run this, you need NodeJS installed in youru system.

``` bash
git clone https://github.com/coderuse/ping-url.git

cd ping-url && npm install

# You may want to change "urlToPing" in the config/default.json

node index.js
```

In this project we have used [later](http://bunkat.github.io/later/). So you can set the interval in `config/default.json` by text format.

To use [Firebase](https://firebase.google.com) sign up and create a service account as described [her](https://firebase.google.com/docs/server/setup) and store the content of the downloaded json file as `serviceAccountCredentials.json` in `config` folder.

```
    Copyright (c)  2016  Arnab Das <arnab@coderuse.com>.
    Permission is granted to copy, distribute and/or modify the pages in this
    wiki under the terms of the GNU Free Documentation License, Version 1.3
    or any later version published by the Free Software Foundation;
    with no Invariant Sections, no Front-Cover Texts, and no Back-Cover Texts.
    A copy of the license is included in the section entitled "GNU
    Free Documentation License".
```
