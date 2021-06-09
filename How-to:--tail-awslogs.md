To tail cloudwatch logs from the command line using awslogs command
### Prerequisites:
1. install awslogs

### Features
  - List existing log groups
      ```
      awslogs groups
      ```
  - Watch logs as they are created
      ```
      aws logs get /var/log/syslog ALL --watch
      ```
      where /var/log/syslog is the desired log group name
  - Time filtering
    - `--start='21/3/2021 14:23'`
    - `--start='2h ago'`
    - `--start='2d ago' --end='1h ago'`


### Example:
1. Open and run the following command in terminal:
   ```
   awslogs get /var/logs/syslog ALL -s1d
   ```
   this will return you events from any stream in the /var/logs/syslog group generated in the last day.


1. You can use --query to filter each of your json log lines and extract certain fields:
   Open and run the following command in terminal:
   ```
   $ awslogs get my_lambda_group --query=message
   ```
   This will only display the message field for each of the json log lines.
