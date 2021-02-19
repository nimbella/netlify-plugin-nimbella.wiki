### Publishing the plugin

1. Update the version in package.json ([example](https://github.com/nimbella/netlify-plugin-nimbella/commit/a337de697c4ee8187ea84fa5f883bf6c86b7547e))
1. Create a tag: `git tag vm.n.p`
1. Push tag: `git push [upstream]`
1. Run: `npm publish --dry-run` to test if things will go well
1. Login to npm: `npm login`
1. Run `npm publish`
1. Create a PR to update the package version in the [Netlify plugins repo](https://github.com/netlify/plugins) ([example pr](https://github.com/netlify/plugins/pull/170) and [LOC](https://github.com/netlify/plugins/blob/b3cd8c277bbe72e9c266f66393f655fdfd239e4b/site/plugins.json#L8]))

### Testing the plugin with Netlify

1. Create a project to deploy
2. Create or amend `package.json` to include
```json
  "devDependencies": {
    "netlify-plugin-nimbella": "<your-fork>/netlify-plugin-nimbella[#branch-name]"
  } 
```
3. Connect the project to a Netlify site and deploy

### Gotchas

If you edit the plugin inputs, remember to edit [`manifest.yml`](../blob/main/manifest.yml).