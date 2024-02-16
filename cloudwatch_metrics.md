## 概要

指定した時間内のCloudWatchのメトリクスデータを取得する

## 設定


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