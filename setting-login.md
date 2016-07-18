### ログイン方法
- GitからClient IDとSecreteKeyを取得
 - Settings -> Oauth Application -> Developer applications -> Register new application
 - https://github.com/settings/applications

- CallbackURLは以下を指定(localhost:3000の場合)
 - http://localhost:3000/users/auth/github/callback

- .env に以下を追記
````
　　　　GITHUB_KEY=#{GithubのClient ID}
　　　　GITHUB_SECRRET=#{GithubのClient Secret}
````
- .envが効かない場合は以下のコマンドで環境変数に追加
````
export GITHUB_KEY=#{GithubのClient ID}
export GITHUB_SECRRET=#{GithubのClient Secret}
````
### How to Login 
- Get Client ID and SecreteKey from Git
 - Settings -> Oauth Application -> Developer applications -> Register new application
 - https://github.com/settings/applications

- add .env 
````
　　　　GITHUB_KEY=#{Client ID}
　　　　GITHUB_SECRRET=#{Client Secret}
````