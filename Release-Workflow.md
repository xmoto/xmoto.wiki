1. Create a signed tag at the latest commit and push it:
```bash
version="1.0.0"
git tag -s -a "v${version}" -m "X-Moto ${version}"
git push origin tag v"${version}"
```

2. Find the tag you just pushed on the tags page:
https://github.com/xmoto/xmoto/tags

3. Click on `Create release`:\
![image](https://user-images.githubusercontent.com/27775398/222945893-b40d8e66-7259-48fc-ad8e-c682d9affc09.png)

4. Fill in the info and release!