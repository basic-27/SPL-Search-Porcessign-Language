# Batch File Creation in System32

## Scenario Explanation
Detect suspicious batch file creation.

## SPL Query
index=filesystem_logs file_path="*System32*" file_name="*.bat"
| table host user file_name

## Query Explanation
Finds batch files created in sensitive directory.
