Fix order in `package.json`
```sh
  npx sort-package-json "package.json" "packages/*/package.json"
```

Bump version:
```sh
  npx lerna version 6.x.x --no-push --no-git-tag-version --yes
```

Manual publish:
```sh
  pnpm -r publish --access public
```
