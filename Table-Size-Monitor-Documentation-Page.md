The table size monitor is a lightweight, but very flexible, utility that performs two functions: logging and auditing/alerting.  The Table Size Log is run on a daily basis to log the current size of each application table in the desired databases.  The Table Size Audit can be run on a more frequent basis, such as every 5 minutes, to look for tables that have growth within the current day beyond the expected threshold and send an email alerting you to the growth.

Below are links to the code, instructions for installation, details of the parameters available for each of the stored procedures, and guidance for settings.
<h2>Table Size Monitor Code</h2>
The Table Size Monitor code is available on The Grumpy DBA's Github repository: <a href="https://github.com/TheGrumpyDBA/table-size-monitor" target="_blank" rel="noopener">Table Size Monitor</a>.  In this repository, you will find the following code files:
<ul>
	<li><a href="https://github.com/TheGrumpyDBA/table-size-monitor/blob/master/code/TableSizeMonitor_Install.sql">TableSizeMonitor_Install.sql</a> - A complete installation script that will create all of the database objects and jobs needed to run the table size monitor.</li>
	<li><a href="https://github.com/TheGrumpyDBA/table-size-monitor/blob/master/code/TableSizeMonitor_Uninstall.sql">TableSizeMonitor_Uninstall.sql</a> - A script to uninstall the Table Size Monitor and remove all database objects that were created by the install script.</li>
	<li><a href="https://github.com/TheGrumpyDBA/table-size-monitor/blob/master/code/Schema_Logs.sql">Schema_Logs.sql</a> - Creates the Logs Schema to hold the tables and stored procedures used by the Table Size Monitor</li>
	<li><a href="https://github.com/TheGrumpyDBA/table-size-monitor/blob/master/code/Table_Logs_TableSize.sql">Table_Logs_TableSize.sql</a> - Creates the Logs.TableSize table for storing the daily logs of the table sizes from the monitored databases.</li>
	<li><a href="https://github.com/TheGrumpyDBA/table-size-monitor/blob/master/code/Table_Logs_TableSizeAuditAlerts.sql">Table_Logs_TableSizeAuditAlerts.sql</a> - Creates the Logs.TableSizeAuditAlerts table for storing any alerts that have been sent by the Table Size Monitor.</li>
	<li><a href="https://github.com/TheGrumpyDBA/table-size-monitor/blob/master/code/Table_Logs_TableSizeAuditOverride.sql">Table_Logs_TableSizeAuditOverride.sql</a> - Creates the Logs.TableSizeAuditOverride table for storing individual table alert thresholds.</li>
	<li><a href="https://github.com/TheGrumpyDBA/table-size-monitor/blob/master/code/usp_LogTableSizes.sql">usp_LogTableSizes.sql</a> - Creates the Logs.usp_LogTableSizes stored procedure that captures and logs the current size of all application tables within the monitored databases into the Logs.TableSize table.</li>
	<li><a href="https://github.com/TheGrumpyDBA/table-size-monitor/blob/master/code/usp_AuditTableSizes.sql">usp_AuditTableSizes.sql</a> - Creates the Logs.usp_AuditTableSizes stored procedure that captures the current size of all of the application tables within the monitored databases and compares that to the latest entry in the Logs.TableSize table to calculate daily growth.  Sends an alert email if the growth of any table is higher than the established threshold.</li>
</ul>
<h2>Installing the Table Size Monitor</h2>
Installing the Table Size Monitor is most easily accomplished by using the <a href="https://github.com/TheGrumpyDBA/table-size-monitor/blob/master/code/TableSizeMonitor_Install.sql">TableSizeMonitor_Install.sql</a> script.  This script will install all of the tables, stored procedures, and the two SQL Agent jobs that run the monitor.  With just a couple of settings before running the script, you can have the Table Size Monitor running in your environment in just a few minutes.  Here are the installation instructions:
<ol>
	<li>To execute the <a href="https://github.com/TheGrumpyDBA/table-size-monitor/blob/master/code/TableSizeMonitor_Install.sql">TableSizeMonitor_Install.sql</a> script, you must be in the sysadmin role on the server.</li>
	<li>At the top of the script, under the comment block, is the USE <database> statement.  This is currently set to msdb, but can be changed to any database where you wish to install the Table Size Monitor database objects.  Do not do a global find/replace of msdb to the desired database or the commands to create the SQL Agent jobs will not execute correctly.</li>
	<li>Below the initial variable declarations is the parameters value definition section.  Set the parameters appropriate for your environment.  See the parameters explanation section below for guidance on setting the parameters.</li>
	<li>Execute the script.</li>
</ol>
<h3>Parameter Explanation</h3>
The following parameters are available during the installation of the Table Size Monitor.  With the exception of the first two parameters, which control the creation of the SQL Server Jobs for the table size monitor, the parameters are used to pass values to the two Log and Audit stored procedures called within the jobs.
<h4>Job Creation Parameters</h4>
<ul>
	<li>@CreateJobs - Set to Y if you want the Install Script to create the SQL Server Agent Jobs or N if you do not want the jobs to be created.
<ul>
	<li>If set to N, then the remaining parameters are not used.</li>
	<li>The schema, tables, and stored procedures will be created in the database specified in the USE <database> statement regardless of the setting of this parameter.</li>
</ul>
</li>
	<li>@JobNamePrefix - Set the prefix to use for all jobs.
<ul>
	<li>If this parameter is set to NULL, jobs will be prefixed with "_Monitor_@@SERVERNAME_TableSize".</li>
	<li>"_Log" and "_Alert" will be appended to the end of the prefix for the two jobs created.</li>
	<li>Example - @JobNamePrefix = NULL and the script is run on a server with the name "Test01", the two jobs created will be _Monitor_Test01_TableSize_Log and _Monitor_Test01_TableSize_Alert.</li>
</ul>
</li>
</ul>
<h4>Logging and Alert Parameters</h4>
<ul>
	<li>@DBIncludeList - Comma-delimited list of databases to include.
<ul>
	<li>If this parameter is left NULL, then all databases will be included in both log and monitor processing.</li>
	<li>If you want to limit the Table Size Monitor to be limited to a subset of the databases on the server, then set this parameter to a comma-delimited list of those databases.</li>
	<li>Example - @DBIncludeList = 'AdventureWorks, msdb'</li>
</ul>
</li>
	<li>@DBExcludeList - Comma-delimited list of databases to exclude.
<ul>
	<li>If this parameter is set to NULL, then no databases will be excluded from log and monitor processing.</li>
	<li>If you want to have some databases excluded from the Table Size Monitor, but to have new databases created automatically added to logging/monitoring, then set this parameter to a comma-delimited list of the databases to exclude.</li>
	<li>Example - @DBExcludeList = 'master, model, msdb'.</li>
</ul>
</li>
</ul>
<h4>Alert Only Parameters</h4>
<ul>
	<li>@RowCntLimit - Alert threshold based on number of rows of data growth.
<ul>
	<li>Used to set the default alert threshold for daily growth in number of rows.</li>
	<li>If this parameter is set to NULL, then the default alert threshold will be 1,000,000 rows.</li>
	<li>Example - @RowCntLimit = 50000 will cause alerts to be sent for any table growing more than 50,000 rows within a single day.</li>
</ul>
</li>
	<li>@RowPercLimit - Alert threshold based on percentage of rows of data growth.
<ul>
	<li>Used to set the default alert threshold for daily growth in percentage of change in the number of records.</li>
	<li>If this parameter is set to NULL, then the default alert threshold will be 100% change, meaning that an alert will be triggered if a table doubles in size.</li>
	<li>Example - @RowPercLimit = 250 will cause alerts to be sent for any table that grows by more than 250% within a single day.</li>
</ul>
</li>
	<li>@RepeatAlerts - Parameter determining if alerts should be sent every monitor execution or only once.
<ul>
	<li>Options: ONCE or REPEAT</li>
	<li>If this parameter is set to NULL, then an alert for a table will only be sent once within a single day.  The same table could have an alert sent on a subsequent day if there is sufficient growth within that day to trigger the alert.</li>
	<li>Example - @RepeateAlerts = 'REPEAT' will cause alerts to be sent for a table that has crossed the daily threshold at every execution of the Alert job until either the table size is addressed or the end of the day.</li>
</ul>
</li>
	<li>@Profile_name - Mail profile name to to use for sending alert email.
<ul>
	<li>If this parameter is set to NULL, then alert emails will be sent using the default mail profile.</li>
	<li>Example - @Profile_name = 'Alert' will cause alerts to be sent using the mail profile named 'Alert' on the server.</li>
</ul>
</li>
	<li>@ToRecipients - Semicolon-delimited list of TO recipients.
<ul>
	<li>If this parameter is set to NULL, then the alert email that is sent will not have any recipients in the "To" line of the mail header.</li>
	<li>Example - @ToRecipients = 'DBATeam@example.com; IT-Ops@example.com'</li>
</ul>
</li>
	<li>@CCRecipients - Semicolon-delimited list of CC recipients.
<ul>
	<li>If this parameter is set to NULL, then the alert email that is sent will not have any recipients in the "CC" line of the mail header.</li>
	<li>Example - @CCRecipients = 'DBAMgr@example.com; OpsLead@example.com'</li>
</ul>
</li>
	<li>@BCCRecipients - Semicolon-delimited list of BCC recipients.
<ul>
	<li>If this parameter is set to NULL, then the alert email that is sent will not have any recipients in the "BCC" line of the mail header.</li>
	<li>Example - @BCCRecipients = 'MonitorTeam@example.com'</li>
</ul>
</li>
	<li>@Subject - Subject text to use on alert email.
<ul>
	<li>If this parameter is set to NULL, then the alert email will be send with the subject of @@SERVERNAME - Table Size Alert</li>
	<li>Example - @Subject = NULL and the server is "Test01" then the subject of all alert emails will be "Test01 - Table Size Alert"</li>
</ul>
</li>
</ul>
<h2>Table Size Monitor Operations</h2>
The Table Size Monitor logging job is designed to be executed once per day, at 12:00 AM.  This provides for the ability to get a daily size of the user tables in all of the monitored databases stored in the Logs.TableSize table.  This data is available for historical reporting of the growth of the tables within the databases and is used by the alert job to track intra-day growth of the tables being monitored.

The Table Size Monitor alert job is designed to be run at a more frequent interval during each day to support the required alert latency.  This could be hourly if you are comfortable with the potential that a table could have crossed the alert threshold an hour before the alert was executed or every 5 minutes if you want to be alerted more quickly.  The alert check is very lightweight and queries only system tables to ensure that there is no impact on your application.

The installation script does not schedule either of the jobs to allow you the opportunity to set the schedule according to your needs.
<h3>Setting Table Level Overrides</h3>
The Row Count Limit and Row Percent Limit parameters for the alerting procedure provides you with a global setting for alerting on general table growth.  However, you will likely find the need to customize the alert thresholds for individual tables.  For example, you might want to alert if more than 100 errors are logged into your application error log table and if more than 10,000,000 orders are added to the order table.   This can be accomplished by adding entries for individual tables that should have custom alert thresholds on the Logs.TableSizeAuditOverride table.  This table has the following fields:
<ul>
	<li>DatabaseName - Name of the database containing the table.</li>
	<li>SchemaName - Name of the schema containing the table</li>
	<li>TableName - Name of the table</li>
	<li>RowCntLimit - Alert threshold based on number of rows of data growth.</li>
	<li>RowPercLimit - Alert threshold based on percentage of rows of data growth.</li>
</ul>
<h2>Uninstalling the Table Size Monitor</h2>
While I hope that you find the Table Size Monitor to be invaluable in your effort to control the chaos of your database platform, I feel that anyone developing software has a moral obligation to provide the ability to uninstall that software.  Therefore, you can uninstall the Table Size Monitor by using the <a href="https://github.com/TheGrumpyDBA/table-size-monitor/blob/master/code/TableSizeMonitor_Uninstall.sql">TableSizeMonitor_Uninstall.sql</a>  script.  To uninstall, follow these instructions:
<ol>
	<li>To execute the <a href="https://github.com/TheGrumpyDBA/table-size-monitor/blob/master/code/TableSizeMonitor_Uninstall.sql">TableSizeMonitor_Uninstall.sql</a> script, you must be in the sysadmin role on the server.</li>
	<li>At the top of the script, under the comment block, is the USE <database> statement.  This is currently set to msdb, but should be changed to the database where you installed the Table Size Monitor database objects.  Do not do a global find/replace of msdb to the desired database or the commands to remove the SQL Agent jobs will not execute correctly.</li>
	<li>Below the initial variable declarations is the parameters value definition section.  Set the parameters appropriate for your environment.  See the parameters explanation section below for guidance on setting the parameters.</li>
	<li>Execute the script.</li>
</ol>
<h3>Parameter Explanation</h3>
The following parameters are available in the uninstall script for the Table Size Monitor.
<ul>
	<li>@RemoveJobs - Flag to control if the SQL Agent jobs for the Table Size Monitor should be removed.
<ul>
	<li>'N' - SQL Agent jobs will not be removed</li>
	<li>'Y' - SQL Agent jobs will be removed (Default)</li>
</ul>
</li>
	<li>@RemoveTables - Flag to control if the tables storing the daily logs, alerts, and audit override configuration should be removed.
<ul>
	<li>'N' - Tables will not be removed (Default)</li>
	<li>'Y' - Tables will be removed.  Logs Schema will also be removed if there are no objects in the schema after removing the Table Size Monitor tables and stored procedures.</li>
</ul>
</li>
	<li>@JobNamePrefix - Set the prefix used when the jobs were created
<ul>
	<li>If this parameter is set to NULL, it is assumed that jobs were prefixed with "_Monitor_@@SERVERNAME_TableSize".</li>
	<li>"_Log" and "_Alert" will be appended to the end of the prefix for the two jobs to be removed.</li>
	<li>Example - @JobNamePrefix = NULL and the script is run on a server with the name "Test01", the two jobs to be removed will be _Monitor_Test01_TableSize_Log and _Monitor_Test01_TableSize_Alert.</li>
</ul>
</li>
	<li>@LogJobName - Set the name of the Log Job.
<ul>
	<li>This is only necessary if the job name does not follow the naming standard using the original installation script.</li>
</ul>
</li>
	<li>@AlertJobName - Set the name of the Alert Job.
<ul>
	<li>This is only necessary if the job name does not follow the naming standard using the original installation script.</li>
</ul>
</li>
</ul>
<h2>Support for the Table Size Monitor</h2>
If you have any questions, issues, or suggestions about the Table Size Monitor, please contact me using the <a href="http://thegrumpydba.com/contact/">Contact</a> page.  I will try to respond to all who contact me within 24 hours of their submission.

 