# Issues with Tree-Shaking

### Issue: Failing test after specifying `{"modules": false}` in `.babelrc` file.

Webpack 2/3 comes with tree-shaking capability but you need to configure it. For making it work all you need to do  is to set {"modules": false} in your `.babelrc` file. Chances are after this change if you are using jest, your test would start failing with a weird error

```
({"Object.<anonymous>":function(module,exports,require,__dirname,__filename,global,jest){import * as actions from "../../src/actions/todoActions";
                                                                                             ^^^^^^
    SyntaxError: Unexpected token import
      
      at transformAndBuildScript (node_modules/jest-runtime/build/transform.js:320:12)
      at process._tickCallback (internal/process/next_tick.js:109:7)
```

This is because jest required "commonJS" modules. _(Will write a detailed post about that later)_

**Solution:**

1. Create en specific babel configuration in your `.babelrc` file.
Example:
```
{
  "env": {
    "testing": {
      "presets": [
        "react",
        "env",
        "stage-2"
      ],
      "plugins": [
        "transform-object-assign",
        "transform-react-jsx-source",
      ]
    },
    "development": {
      "presets": [
        "react",
        ["env", {"modules": false}],
        "stage-2"
      ],
      "plugins": [
        "transform-object-assign",
        "transform-react-jsx-source",
      ]
    },
    "production": {
      "presets": [
        "react",
        ["env", {"modules": false}],
        "stage-2"
      ],
      "plugins": [
        "transform-object-assign",
        "transform-react-jsx-source",
      ]
    }
  }
}
```

2. Update your `package.json` script for `test`, `build` and `start` to include required `NODE_ENV=<env>` so that babel can pickup required config object according to your environment.
