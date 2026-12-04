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
  --build-tool-arguments -workspace,Example/Example.xcworkspace,-scheme,DTBKit,-destination,generic/platform=iOS,CODE_SIGNING_ALLOWED=NO \
  --module DTBKit \
  --output docs \
  --theme apple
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



#### LLM 聚合

CLAUDE.md 是自己开发使用的，不能让其他 LLM 来读；需要固定一套提示词来将所有信息定期同步并压缩到一个 md 里去。



#### Unit Test



#### Code Coverage

* Example 工程可以直接引用所有的 Unit Test，但这样带来一个问题就是 code coverage 也是按整个工程来统计的，没法具体看每个模块哪些地方没有覆盖
* 为此，单独设计了 CodeCoverage.xcodeproj ；同时，因为需要将代码按模块切分，利用 canImport 宏处理依赖
* 在对应的 poject_cc.yml 里，可以看到 targets - DTBKit_Basic 下有对应的 testTargets；由于 core，chain 被 basic 依赖，所以统计时会一并触发，不需要单独写
* 在 CodeCoverage.xcodeproj 里先将所有 scheme 编译一遍，最后切到 DTBKit_Basic scheme，执行测试即可，图形化分析可以在编译产物里看
* 如果需要  LLM 生成
  * 编译后手动去 DrivedData/**/Logs/Test 里找到 .xcresult
  * xcrun xccov view --report 和 xcrun xccov view --json 直接指向文件路径用于输出
  * 手动调整输出结果
