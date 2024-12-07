# HAD Wiki
## 概要
HAD（h-akira AWS Deployer）は、
AWSにおけるサーバーレスアプリケーションの開発からデプロイまでを行うフレームワークである。
既存のWebアプリケーションフレームワークのDjangoをリスペクトし、
関数はなるべくDjangoに似せるように設計されている。

## 構成
HADおよびHADにより構築されるアプリケーションの構成の概要は下記のとおりである。  
![HAD構成](images/structure.png)  
HADによりCloudFormationのスタックを作成し、
API GatewayとLambdaを構築する。
LambdaのソースコードもHADにより自動生成である。
CloudFrontやDynamoDB, Cognitoなどその他のサービスは
HADの外で構築するのが基本であるが、
オプションで任意のyamlファイルをCloudFormationのテンプレートに追加することで
HADの管理下に加えることもできる。

## 使用方法
（以下執筆中）
- [環境構築](https://github.com/h-akira/had/wiki/setup)
- [プロジェクト開始](https://github.com/h-akira/had/wiki/start.md)
