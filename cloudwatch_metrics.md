## 概要

指定した時間内のCloudWatchのメトリクスデータを取得する

## 設定

||項目||概要|備考|
|:--|:--|:--|:--|:--|
|aws_cloudwatch_metric|account_id||結果を出力するファイル名||
||region||AWSアカウント||
||start_time||開始時刻|指定したタイムゾーンでの時刻|
||end_time||終了時刻|指定したタイムゾーンでの時刻|
||timezone||タイムゾーン||
||period||取得する対象の時間(utc)||
||filename||結果を出力するファイル名||
||metrics||メトリクス情報||
|||id|ID||
|||namespace|メトリクスの名前空間||
|||name|メトリクス名||
|||stat|集計方法||
|||dimensions|ディメンション||

### 記載例

```yaml
aws_cloudwatch_metric:
  - account_id: 1234567890
    region: ap-northeast-1
    start_time: 2024/01/26 10:03:00
    end_time: 2024/01/26 13:43:00
    timezone: Asia/Tokyo
    period: 60
    filename: request_count
    metrics:
      - id: alb_request_count
        namespace: AWS/ApplicationELB
        name: RequestCount
        stat: Sum
        dimensions:
          - name: LoadBalancer
            value: sample/sample/abcdefghi123
      - id: alb_request_count_200
        namespace: AWS/ApplicationELB
        name: HTTPCode_Target_2XX_Count
        stat: Sum
        dimensions:
          - name: LoadBalancer
            value: sample/sample/abcdefghi123

```

### 出力ファイル

`tmp/results/yyyymmdd_HHMM_ss/aws_cloudwatch_metric/{filename}.tsv`

### 参考

- https://awscli.amazonaws.com/v2/documentation/api/latest/reference/cloudwatch/get-metric-data.html
- https://docs.aws.amazon.com/ja_jp/AmazonCloudWatch/latest/monitoring/cloudwatch_concepts.html