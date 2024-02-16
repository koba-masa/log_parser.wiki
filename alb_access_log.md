## 概要

指定した時間の前後10分のAWS ALBのアクセスログを取得する

### 設定

||項目|概要|備考|
|:--|:--|:--|:--|
|aws_application_load_balancer|name|結果を出力するファイル名||
||account_id|AWSアカウント||
||region|バケットのリージョン||
||bucket|バケット名||
||prefix|プレフィックス||
||target_datetime|取得する対象の時間(utc)||

#### 記載例

```yaml
aws_application_load_balancer:
  - name: sample
    account_id: 1234567890
    region: ap-northeast-1
    bucket: log-parser-test
    prefix:  sample_dir
    target_datetime: 2023/12/31 15:00
  - name: sample2
    account_id: 1234567890
    region: ap-northeast-1
    bucket: log-parser-test
    prefix:  sample_dir
    target_datetime: 2023/12/31 20:00

```

### 出力ファイル

`tmp/results/yyyymmdd_HHMM_ss/aws_application_load_balancer/{name}.tsv`

### 参考

- https://docs.aws.amazon.com/ja_jp/elasticloadbalancing/latest/application/load-balancer-access-logs.html

