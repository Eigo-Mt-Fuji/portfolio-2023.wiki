## これはなに

- AWS Toolkit for Visual Studio Code のインストールを試す。備忘録

## AWS Toolkit for Visual Studio Codeとは

- AWS Toolkit for Visual Studio Code は、Visual Studio Code 用のオープンソースプラグイン

## 背景

- Amazon CodeWhisperer使ってみたい
  - Amazon CodeWhispererを使用するにあたってAWS Toolkitが必要らしい
    - なお、自分は現在、IDEにVSCodeを使っている
      - AWS Toolkit for Visual Studio Codeというのがある( => インストールを試す ) 

## 要件

- AWS Toolkit for Visual Studio Code
  - VS Code version 1.42.0 or a later version

- VS Code requires
  - OS
    - Windows
    - macOS
    - Linux operating system

## 期待する効果

- 機械学習を利用したコードの推奨
- ステップスルーデバッグ
- サーバーレスアプリケーションの開発のための統合された経験
  - IDE からのデプロイ
  - 対応AWSサービス
    - Step Functions - work with asl files and render state machine visuals
    - CloudFormation - view CloudFormation stacks
    - API Gateway - invoke an API gateway endpoint
    - S3 - view and create S3 folders and buckets, download and upload files, and edit supported files
    - Lambda - debug locally, invoke on AWS, and create SAM applications
    - ECS - open a terminal and run commands directly against running ECS containers
    - CloudWatch Logs - find, view, and export CloudWatch logs
    - Amazon CodeWhisperer - generate code, scan your code to help identify security vulnerabilities
    - Amazon CodeCatalyst - locally clone CodeCatalyst repositories, launch VS Code in a cloud dev environment

## 手順

- [Installing the Toolkit for VS Code](https://docs.aws.amazon.com/toolkit-for-vscode/latest/userguide/setup-toolkit.html)
  - [Download](https://marketplace.visualstudio.com/items?itemName=AmazonWebServices.aws-toolkit-vscode)

- [Connecting to AWS](https://docs.aws.amazon.com/toolkit-for-vscode/latest/userguide/connect.html)
- [Changing AWS Regions](https://docs.aws.amazon.com/toolkit-for-vscode/latest/userguide/setup-region.html)
- [Configuring your toolchain](https://docs.aws.amazon.com/toolkit-for-vscode/latest/userguide/setup-toolchain.html)


<img width="1243" alt="スクリーンショット 2023-04-22 20 08 01" src="https://user-images.githubusercontent.com/14959592/233780696-3f7de1f3-411c-480a-8190-dfbb655370af.png">

