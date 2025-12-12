# 开发

#### 接口文档生成

通过 [jazzy](https://github.com/realm/jazzy) 自动生成。

```shell
# Deploy scripts
git checkout main;
xcodegen;
git add .;
git commit . -m 'daily';
git pull --ff;
git push;
jazzy \
  --clean \
  --author darkThanBlack \
  --author_url https://darkthanblack.github.io \
  --source-host github \
  --source-host-url https://github.com/darkThanBlack/DTBKit \
  --exclude "Sources/Chain/*" \
  --output docs \
  --theme apple;
mv docs ~/Documents/docs;
git checkout gh-pages;
git pull --ff;
mv ~/Documents/docs ./;
rm -rf ~/Documents/docs;
git add .;
git commit . -m 'deploy from jazzy';
git push;
git checkout main
```

