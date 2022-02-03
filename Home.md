Welcome to the Azure-Event-Hub-To-NoSQL-DB wiki!

##Describing the config files.

CreateCSVBatchFilesForProcessing
|Key|Value | Comment|
|:----|:----|:----|
|StorageAccount|AzureWebJobsStorage| "AzureWebJobsStorage" is the key in the Application Setting |
|WriteCsvToStorageAsBatch|yes| "WriteCsvToStorageAsBatch" This flag is needed to execute the batch process|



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