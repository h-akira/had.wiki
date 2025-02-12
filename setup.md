# 環境構築
MacまたはLinuxのローカル環境に構築することを想定している。
デプロイ関してはCodeBuildを用いることも可能であり、その場合は
Windowsローカル環境で開発することも可能である。
ただし、その場合は`had-admin.py`コマンドが使えないので
`-s/--start-project`オプションで雛形を作成することができない。

## 事前準備
開発者のローカル環境としてMacまたはLinuxに対して下記を事前にインストールする。
- Python3
- pip3
- [AWS CLI](https://docs.aws.amazon.com/ja_jp/cli/latest/userguide/getting-started-install.html)
また、デプロイ先のAWSアカウントが必要であるので作成しておくこと。
AWS CLIを実行するユーザーには
Lambda、API Gateway、S3、IAM、CloudFormationを操作するのに十分な権限が必要である。
## HADのインストール
```
pip3 install git+https://github.com/h-akira/had.git
# 確認
had-admin.py --version
```


