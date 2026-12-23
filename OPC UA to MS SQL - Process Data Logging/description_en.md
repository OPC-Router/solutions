# OPC UA to MS SQL - Process Data Logging

Record changing filling machine process values using a MultiDataChange trigger and a SQL Log Table.

## Prerequisites

- A reachable OPC UA server with username/password authentication and trusted certificates where required.
- An existing SQL Server database and a user authorized to write to the target table (and create it if required).
- Two password secrets in the internal secret store.

## Configuration

Enter the connection name, OPC UA endpoint, credentials, browse path and SQL settings. The connection is created in the Log Process Values folder. Configuration routing is disabled. Check the browse path in the target server. Use numeric process values compatible with the Double column.

## Result

The Log Table maps the value, quality string, item path and display name to Value, OPCQuality, ItemPath and NodeName. ID is an auto-incrementing primary key. This example does not map a timestamp. Use a new table or verify the existing table schema before publishing.

After import, check both plug-in connections, review the flow, publish it and verify new SQL rows after process values change.
