### ログイン方法
- GitからClient IDとSecreteKeyを取得
 - Settings -> Oauth Application -> Developer applications -> Register new application
 - https://github.com/settings/applications

- .env に以下を追記
````
　　　　GITHUB_KEY=#{GithubのClient ID}
　　　　GITHUB_SECRRET=#{GithubのClient Secrete}
````
