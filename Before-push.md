```bash
node ./dist/index.js update --project-id d9249437-d69c-48cc-81fb-25b5f765d2f7 --branch-name master --commit-msg "--UpdateType=PATCH"
npm version --no-git-tag-version $(node ./dist/index.js read --project-id d9249437-d69c-48cc-81fb-25b5f765d2f7 --branch-name master)
```
or
```bash
npm version --no-git-tag-version $(node ./dist/index.js update --project-id d9249437-d69c-48cc-81fb-25b5f765d2f7 --branch-name master --commit-msg "--UpdateType=PATCH")
```
For my opinion, the above commands are absolutely useless, but I decided to try this use-case.**