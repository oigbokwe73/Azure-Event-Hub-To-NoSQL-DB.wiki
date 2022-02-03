Welcome to the Azure-Event-Hub-To-NoSQL-DB wiki!

## Describing the config files.

## CreateCSVBatchFilesForProcessing
|Key|Value | Comment|
|:----|:----|:----|
|StorageAccount|AzureWebJobsStorage| "AzureWebJobsStorage" is the key in the Application Setting |
|WriteCsvToStorageAsBatch|yes| "WriteCsvToStorageAsBatch" This flag is needed to execute the batch process|
|BatchSize|1001|  Receive .csv --> batch files into 1001 files|
|FolderName|CSVFiles| Store batched files in the folder|
|TableName|csvbatchfiles| Store records in a table for tracking|

```json
{
      "Key": "CreateCSVBatchFilesForProcessing",
      "Type": "Xenhey.BPM.Core.Processes.CSVProcess",
      "Async": "false",
      "IsEnable": "true",
      "DataFlowProcessParameters": [
        {
          "Key": "StorageAccount",
          "Value": "AzureWebJobsStorage"
        },
        {
          "Key": "WriteCsvToStorageAsBatch",
          "Value": "Yes"
        },
        {
          "Key": "BatchSize",
          "Value": "1001"
        },
        {
          "Key": "FolderName",
          "Value": "CSVFiles"
        },
        {
          "Key": "TableName",
          "Value": "csvbatchfiles"
        },
        {
          "Key": "Container",
          "Value": "processed"
        },
        {
          "Key": "FileExtension",
          "Value": ".csv"
        },
        {
          "Key": "ContentType",
          "Value": "csv/text"
        }
      ]
    }
```