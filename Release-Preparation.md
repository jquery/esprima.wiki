# Release Preparation

## Create a meta ticket

This is to track the release activities, document any issues and other related information. Typically, it is a checklist of things to do. For a good reference, see the past meta ticket for:
* [Release 2.2](https://github.com/jquery/esprima/issues/1161) (issue #1161)
* [Release 2.3](https://github.com/jquery/esprima/issues/1189) (issue #1189)

## Prepare the source

* Ensure that the `ChangeLog` file is up-to-date
* See if `devDependencies` needs some update
* Bump the version number in the source file and also *.json files

## Run sanity checks

Compare the performance with the previous release. This is typically done using V8 `shell`, i.e. by running:

```
/path/to/v8/shell --expose_gc test/benchmarks.js
```

Document the performance numbers on the meta ticket ([example](https://github.com/jquery/esprima/issues/1189#issuecomment-112349028)).

Check some downstream projects, i.e. drop in the fresh version and see if their tests still pass. Some useful projects to test:
  * [Istanbul](https://github.com/gotwarlost/istanbul)
  * [JSCS](https://github.com/jscs-dev/node-jscs)
  * [escomplex-js](https://github.com/philbooth/escomplex-js)

## Make it available

Tag the code:
```
git checkout master
git tag -a 2.3.0 -m 'Version 2.3.0'
git push upstream 2.3.0
```

Publish to [npmjs](npmjs.org/package/esprima):
```
npm publish
```

Update the website [esprima.org](http://esprima.org). It is just a Github page. Therefore, simple replace `esprima.js` in the `gh-pages` branch with a fresh one.
