### ログイン方法
- GitからClient IDとSecreteKeyを取得
 - Settings -> Oauth Application -> Developer applications -> Register new application
 - https://github.com/settings/applications

- .env に以下を追記
````
　　　　GITHUB_KEY=#{GithubのClient ID}
　　　　GITHUB_SECRRET=#{GithubのClient Secrete}
````



### How to Login 
- Get Client ID and SecreteKey from Git
 - Settings -> Oauth Application -> Developer applications -> Register new application
 - https://github.com/settings/applications

- add .env 
````
　　　　GITHUB_KEY=#{Client ID}
　　　　GITHUB_SECRRET=#{Client Secrete}
````