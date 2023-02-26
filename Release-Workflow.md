Create a signed tag at the latest commit and push it:
```bash
version="1.0.0"
git tag -s -a "v${version}" -m "X-Moto ${version}"
git push "v${version}"
```