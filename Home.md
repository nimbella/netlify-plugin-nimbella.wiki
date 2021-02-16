### Publishing the plugin

1. Update the version in package.json ([example](https://github.com/nimbella/netlify-plugin-nimbella/commit/a337de697c4ee8187ea84fa5f883bf6c86b7547e))
2. Create a git tag
3. Run `npm publish --dry-run` to test if things will go well
4. Run `npm publish`
5. Create a PR to update the package version in the [Netlify plugins repo](https://github.com/netlify/plugins) ([example](https://github.com/netlify/plugins/blob/b3cd8c277bbe72e9c266f66393f655fdfd239e4b/site/plugins.json#L8]))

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