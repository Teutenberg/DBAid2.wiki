DBAid2 project is designed to help SQL Server DBA's administer and monitor SQL Server instances.  

[Download Latest Release](https://github.com/Teutenberg/DBAid2/releases)
Asset package "_dbaid.yymmdd.nn.zip" contains release code for deployment. 

### Install  
1. Extract zip package
2. Install dacpac on all SQL instances **".\database\bin\Release\_dbaid.dacpac"**
3. Create directory locally to store PowerShell scripts. E.g. **"C:\DBAid2"**
4. Copy folders to **"C:\DBAid"**  
&nbsp;&nbsp;&nbsp;&nbsp; **.\cis-benchmark**  
&nbsp;&nbsp;&nbsp;&nbsp; **.\collector**  
&nbsp;&nbsp;&nbsp;&nbsp; **.\conffig**  
5. Copy the contents of **.\checkmk\bin\Release\\** to **"C:\Program Files (x86)\check_mk\local"**

### Configuration
#### Global Settings
Edit database tables 
1. [_dbaid].[system].[configuration]

#### CheckMk
Edit database tables 
1. [_dbaid].[checkmk].[config_database]
2. [_dbaid].[checkmk].[config_agentjob]
3. [_dbaid].[checkmk].[config_alwayson]