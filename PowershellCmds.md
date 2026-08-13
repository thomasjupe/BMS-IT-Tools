
## Cmd to list all files and folders in directories. Useful for making a list of PX files for commissioning/audit. 
PS
Get-ChildItem -Path C:\ProgramData\Niagara4.14\Trend\stations\[STATION_NAME]\shared\Px –Recurse
