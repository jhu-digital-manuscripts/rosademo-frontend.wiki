```
npm i -g nwb
```

Make sure you have `nwb` installed and updated. The following will use NPM to install the tool globally on your system, or update it if necessary. Once complete, you may need to start a new terminal session.

---------------------------

```
nwb new react-component <new-plugin-name-here>
```

This will create a new directory with your chosen name and populate it with some boilerplate.

---------------------------

Now, install Mirador as a dev dependency. Once complete, copy and add the mirador and react entries into the `peerDependencies` section of your `package.json`. This will let NPM know that these dependencies should already be available in the environment in which your code will be running.

```
npm i --save-dev mirador
```

---------------------------

NWB has created a sample demo app that can be used during development, found at `demo/src/`. Below, you can see an example to get you up and running.

```
import Mirador from 'mirador';
import plugin from '../../src';

const config = {
  id: 'demo',
  windows: [
    {
      loadedManifest: 'https://purl.stanford.edu/sn904cj3429/iiif/manifest'
    }
  ]
};

Mirador.viewer(config, [ plugin ]);
```

You can change `config` as you see fit to create a demo scenario that illustrates your plugin. Keep in mind that you may have to change the second _import_ statement to reflect your actual project structure. This import should be pointing to your new custom plugin.

Once this is done, you can start up the demo app locally, with auto-reload on code chage. Any code changes saved to your workspace will be recompiled and available to see in the browser.

```
npm start
```