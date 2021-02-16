To publish a new version of the plugin:

1. Update the version in package.json [see example here](https://github.com/nimbella/netlify-plugin-nimbella/commit/a337de697c4ee8187ea84fa5f883bf6c86b7547e)
2. Create a git tag
3. Run `npm publish --dry-run` to test if things will go well
4. Run `npm publish`

