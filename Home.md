# HAD Wiki
## 概要
HAD（h-akira AWS Deployer）は、
AWSにおけるサーバーレスアプリケーションの開発からデプロイまでを行うフレームワークである。
既存のWebアプリケーションフレームワークのDjangoをリスペクトし、
関数はなるべくDjangoに似せるように設計されている。

## 構成
HADおよびHADにより構築されるアプリケーションの構成の概要は下記のとおりである。  
![HAD構成](./images/sstructure.png)  
HADによりCloudFormationのスタックを作成し、
API GatewayとLambdaを構築する。
LambdaのソースコードはHADにより自動生成される。
CloudFrontやDynamoDB, Cognitoなどその他のサービスは
HADの外で構築するのが基本であるが、
オプションで任意のyamlファイルをCloudFormationのテンプレートに追加することで
HADの管理下に加えることもできる。

## 使用方法
- [環境構築](./setup.md)
