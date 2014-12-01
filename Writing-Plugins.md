A Prey plugin is essentially a Node.js (NPM) module: a folder containing, at its bare minimum, a Javascript file and a package.json with its definition. They are stored in the `lib/agent/plugins` directory of your Prey installation path (`/usr/lib/prey` or `C:\Windows\Prey`, depending on the OS). 

## A plugin's package.json

Prey uses the default [package.json](https://www.npmjs.org/doc/files/package.json.html) format used in NPM modules to define a plugin's name, description and version. The only Prey-specific key is an optional `options` object that includes a list of user-modifiable settings for the plugin.

Let's take a look at the `reports-to-inbox` package definition:

``` js
{
  "name": "prey-plugin-reports-to-inbox",
  "description": "Delivers a copy of each generated report to a specified inbox, directly via SMTP (no password needed).",
  "version": "0.0.2",
  "options": {
    "recipient": {
      "message": "Enter email address for delivery. This is where the reports will be sent.",
      "regex": "^\\S+@\\S+\\.\\S+$"
    },
    "subject": {
      "message": "Enter email subject line. You can leave this as it is.",
      "default": "Prey Status Report",
      "allow_empty": false
    },
    "from": {
      "message": "Enter from address.",
      "default": "Prey <prey-anti-theft@somewhere.com>",
      "allow_empty": false  
    }
  }
}
```

If you see, this plugin accepts three settings to be modified by the user: `recipient`, `subject`, and `from`. All of them require values to be set, but the two latest have default values. Prey uses the [reply](http://github.com/tomas/reply) library to request input to the user.

The name, description and version are needed by NPM to allow finding in the NPM repository and installing and updating them via `npm install [package-name]`. Though currently Prey doesn't allow installing them via npm, we will allow that eventually, and that's why we're using the `prey-plugin` prefix for plugin names -- so users will be able to find them easily.

## Entry point (index.js)

Let's take a look at the `reports-to-inbox` index.js file, from version 0.0.2. You'll see it's quite simple:

``` js
var agent,
    recipient;

function send_report(type, data) {
  agent.transports.smtp.send(data, { to: recipient })
}

exports.load = function(cb) {
  if (!this.config.get('recipient'))
    return cb(new Error('Recipient not found.'));

  agent = this;
  recipient = this.config.get('recipient');

  agent.hooks.on('report', send_report);
  cb(); // notify that plugin has loaded
}

exports.unload = function() {
  agent.hooks.remove('report', send_report);
}
```

There are a few things going on here. First, you'll see that the module has two exported functions: `load` and `unload`. These are the two minimum functions that a plugin can export, and they control the initialization and deinitialization flow that all plugins should hook into (we'll talk about the supported methods in a sec). 

You're probably wonder what `this` is. `this` is the agent object that contains everything that a plugin needs to work its magic. Why don't we go into that?

## The agent object 

All of the plugin exportable functions are called within the context of the agent, which contains the following properties:

``` js
    config     // a scoped settings manager to retrieve and store plugin-specific or global settings
    logger     // a logger to print info, warning, error or debug messages to the log file
    version    // the version of the client (e.g. '1.2.3') 
    system     // the system functions, as declared in `lib/system`
    helpers    // the helper functions, as declared in `lib/helpers`
    program    // an instance of the commander lib, with the parsed command line arguments
    hooks      // the agent hooks from `lib/agent/hooks`
    commands   // the commands module from `lib/agent/commands`
    providers  // the provider controller from `lib/agent/providers`
    transports // the transports defined in `lib/agent/transports` (e.g. http, smtp, etc)
```

[Work in progress...]