```sh
  npx sort-package-json "package.json" "packages/*/package.json"
  npx lerna version 6.x.x --no-push --yes
  pnpm -r publish --access public
```