# csound-nwjs
![GitHub All Releases (total)](https://img.shields.io/github/downloads/gogins/csound-nwjs/total.svg)<br>

Michael Gogins<br>
https://github.com/gogins<br>
http://michaelgogins.tumblr.com

## License

csound-nwjs is copyright (c) 2021 by Michael Gogins and 
other contributors to the csound-node-extended repository.

csound-nwjs is free software; you can redistribute it
and/or modify them under the terms of the GNU Lesser General Public
License as published by the Free Software Foundation; either
version 2.1 of the License, or (at your option) any later version.

csound-nwjs is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU Lesser General Public License for more details.

You should have received a copy of the GNU Lesser General Public
License along with this software; if not, write to the Free Software
Foundation, Inc., 51 Franklin St, Fifth Floor, Boston, MA
02110-1301 USA

## Introduction

[NW.js](http://nwjs.io/), which used to be called Node-Webkit, is a system for building 
applications for personal computers and workstations based on Web browser 
technology. Typically the user interface is defined in HTML and the program 
logic is defined in JavaScript. C++ addons, which expose JavaScript functions 
that call into C++ libraries, also can be used. The application executes in an 
embedded Web browser based on Google Chrome.

csound.node is a C++ addon for NW.js that embeds [Csound](http://csound.github.io/) into the 
JavaScript context of Web pages running in NW.js. Such pages can call core 
methods of the Csound API as member functions of a `csound` object that 
belongs to the window.

Therefore, NW.js with `csound.node` can be used not only for composing and 
performing Csound pieces, but also for developing standalone applications that 
incorporate Csound. It can be used, for example, to develop sound art 
installations, visual music, or kiosk-type applications.

The `csound-examples/docs/message.html` piece is an example of an HTML file
that embeds not only Csound, but also a Csound orchestra and score. See below 
for how to run such pieces.

The motivation for csound.node should be obvious. It works on all personal 
computer platforms, the build steps are simple, and the end product makes all 
of the myriad capabilities of HTML5 available to Csound pieces, including 
JavaScript, user-defined HTML user interfaces, 3-dimensional animated computer
graphics, and much more. For a full list of capabilities currently implemented 
in HTML5, see [this HTML5 test page](https://html5test.com/).

In addition, the Csound API in csound.node is compatible with the Csound API 
defined in [csound-ac-wasm](https://github.com/gogins/csound-ac-wasm) and 
used by [cloud-5](https://github.com/gogins/cloud-5). Therefore, many pieces 
can be rendered in either environment, although csound.node does afford 
additional capabilities such as accessing the local filesystem, loading plugin 
opcodes, and running somewhat faster.

**CsoundAC** (algorithmic composition: ChordSpace, scores, PITV, etc.) is 
**not** linked into `csound.node` on **macOS, Linux, or Windows**. NW.js 
applications load it from WebAssembly (`CsoundAC.js` and `CsoundAC.wasm` from 
[csound-ac-wasm](https://github.com/gogins/csound-ac-wasm)), as `csound_loader.js` does 
via `createCsoundAC()`. Ship those wasm files next to your HTML on every platform 
(as cloud-5 does). `csound.node` uses only header-only helpers from csound-ac 
(`csound_threaded.hpp`, `CsoundProducer.hpp`), vendored under `vendor/csound-ac/` 
and refreshed from csound-ac `master` on every build.

Please log any bug reports or requests for enhancements at 
https://github.com/gogins/csound-nwjs/issues.

## Usage

A composition that uses csound.node is a regular NW.js application. This is 
rather different from a typical desktop application. 

Install the SDK version of NW.js from [here](https://nwjs.io/). On macOS, you 
will need to configure the app to pass the Gatekeeper. Open a terminal, change 
to the directory containing nwjs.app, and execute: 

`xattr -dr com.apple.quarantine nwjs.app`.

For a sample NW.js composition that you can use as a template for your own 
pieces, see Poustinia-v5c.

1. Create an application directory.
3. Create your piece as an .html file.
4. Also in the application directory place any scripts, images, or other assets that 
   will be loaded from your piece.
2. Create a `package.json` application manifest similar to this:
```
{
  "main": "MyPiece.html",
  "name": "MyPiece",
  "description": "HTML5 with Csound",
  "version": "0.1.0",
  "keywords": [ "Csound", "node-webkit" ],
  "window": {
    "title": "MyPiece",
    "icon": "link.png",
    "toolbar": true,
    "frame": true,
    "maximized": true,
    "position": "mouse",
    "fullscreen": true
  },
   "chromium-args": "--enable-logging=stderr --v=1 --device-scale-factor=2 --allow-running-insecure-content"
}
```
 3. Run NW.js with one argument containing the path of your app directory, 
    i.e. the directory that contains `package.json`, e.g. on macOS:
```
/Applications/nwjs.app/Contents/MacOS/nwjs /Users/michaelgogins/cloud-5/strudel/website/dist
```

## Building `csound.node`

csound-nwjs is built in the "npm way," but uses cmake-js rather than node-gyp 
to compile the addon. You need **Csound 7** only; you do **not** need to build 
csound-ac or `libCsoundAC`.

1. Make a local clone of this repository.

2. Install Csound from `https://csound.com/download.html`. On Linux and macOS, 
   it is easy to build Csound from source code. Optionally set `CSOUND_ROOT` 
   to your install prefix.

3. Install npm.

4. Install node-addon-api: `npm install -g node-addon-api`.

5. Install cmake-js: `npm install -g cmake-js`.

6. The following environment variable MUST be set before using, perhaps in
your .profile script. `NODE_PATH` must include the pathname to the directory 
where csound.node has been built. The example is for macOS, so you must 
change this to suit your environment.

```
NODE_PATH=/usr/local/lib
```

7. Execute `./rebuild.bash` (or `.\rebuild.ps1` on Windows).

For **CsoundAC** in your NW.js app, copy `CsoundAC.js`, `CsoundAC.wasm`, and 
related loader scripts from a [csound-ac-wasm](https://github.com/gogins/csound-ac-wasm) 
build into your application directory (see cloud-5).

## Testing

To validate your installation or build, run some of the pieces in the [cloud-5]
(https://github.com/gogins/cloud-5) 
repository. The [csound_player.html] page has few dependencies; if it works, 
then csound-nwjs is probably fine. 

## Release Notes

### [v1.0.0-beta]

 - Ported to Csound version 7.

### [v0.2.0]

 - Improved documentation on installing NW.js.

 - Simplified example manifest.

