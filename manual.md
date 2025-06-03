### GitHub Packages Settings.

```markdown
# terminal gem install xxxx
gem sources --add https://GitHub_UserName:TOKEN@rubygems.pkg.github.com/takkii/

# terminal push
gem push --key github --host https://rubygems.pkg.github.com/takkii himekuri-0.2.4.pre.2025.05.29.gem

# 環境変数
BUNDLE_RUBYGEMS__PKG__GITHUB__COM
GitHub_UserName: TOKEN
```

※ 上記を参考に各環境で設定する。