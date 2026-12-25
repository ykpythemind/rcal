# rcal

https://rcal.ykpythemind.com/

- `rcal` はGoogleカレンダーと連携するタスク管理ツールです。
- `r` から始まるイベントを作ると、そのイベントを削除するまで延期され続けます。
- リマインダーアプリなどを使い分けることができない人間にどうぞ

## Setup

```
bin/setup --skip-server
```

## Development

```
bin/dev
```

### ngrok

```
ngrok http 3000

export HOST=xxx.ngrok.io
```

ngrokを用いてwebhookをローカルのサーバに到達できるようにする。HOST環境変数に払い出されたホスト名を設定しておく

### 認証情報

- Google Cloud Console -> APIとサービス -> Oauth同意画面
  - auth/calendar , openid, email, profileをscopeに追加
- 認証情報
  - 種類：Webアプリケーションで作成
  - 承認済みのリダイレクトURI
    - https://{HOST}/auth/google_oauth2/callback を設定
  - 払い出したClient情報をもとに GOOGLE_CLIENT_ID, GOOGLE_CLIENT_SECRETを環境変数に設定

### Environment Variables

- GOOGLE_CLIENT_ID
- GOOGLE_CLIENT_SECRET
- HOST
- RAILS_MASTER_KEY (for production deploy)

## Backup

`production.sqlite3` をLitestreamでS3 (`ykpythemind-backups/rcal/production`) に複製している。暗号化カラムの復号には `RAILS_MASTER_KEY` が必要なので、VPSの外にも保管しておく。

### 初回セットアップ

```bash
aws login --profile admin
export AWS_PROFILE=admin

B=ykpythemind-backups
aws s3api create-bucket --bucket $B --region ap-northeast-1 --create-bucket-configuration LocationConstraint=ap-northeast-1
aws s3api put-bucket-versioning --bucket $B --versioning-configuration Status=Enabled
aws s3api put-bucket-lifecycle-configuration --bucket $B --lifecycle-configuration '{"Rules":[{"ID":"expire-noncurrent","Status":"Enabled","Filter":{},"NoncurrentVersionExpiration":{"NoncurrentDays":30},"Expiration":{"ExpiredObjectDeleteMarker":true}}]}'

aws iam create-user --user-name rcal-litestream
aws iam put-user-policy --user-name rcal-litestream --policy-name rcal-litestream --policy-document file://config/litestream-iam-policy.json
aws iam create-access-key --user-name rcal-litestream --query 'AccessKey.[AccessKeyId,SecretAccessKey]' --output text | {
  read -r id secret
  aws configure set aws_access_key_id "$id" --profile rcal-litestream
  aws configure set aws_secret_access_key "$secret" --profile rcal-litestream
}

bin/kamal accessory boot litestream
```

### 復元

アクセスキーはVPSのIPからしか使えないので、手元では自分のAWS権限を使う。

```bash
export AWS_PROFILE=admin
litestream restore -o restored.sqlite3 's3://ykpythemind-backups/rcal/production?region=ap-northeast-1'
sqlite3 restored.sqlite3 'PRAGMA integrity_check'
```
