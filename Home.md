Welcome to the santik wiki!
The high IO utilization is an issue common to alot of systems as storage is generally the slowest performing hardware. Use the below query to identify the high IO causing queries and along with that doing a quick check for expensive operators in terms of IO.

SELECT TOP 10
qs.execution_count,
qs.total_elapsed_time,
qs.total_logical_reads,
qs.total_logical_writes,
qs.total_physical_reads,
SUBSTRING(qt.text, (qs.statement_start_offset/2) + 1,
(CASE WHEN qs.statement_end_offset = -1
THEN LEN(CONVERT(nvarchar(max), qt.text)) * 2
ELSE qs.statement_end_offset
END - qs.statement_start_offset)/2) AS [Individual Query],
qp.query_plan,
CASE
WHEN CAST(qp.query_plan AS NVARCHAR(MAX)) LIKE '%Scan%' THEN 'Warning: Scan Operation'
ELSE ''
END AS ScanOperationWarning,
CASE
WHEN CAST(qp.query_plan AS NVARCHAR(MAX)) LIKE '%Table Scan%' THEN 'Warning: Table Scan'
ELSE ''
END AS TableScanWarning,
CASE
WHEN CAST(qp.query_plan AS NVARCHAR(MAX)) LIKE '%Nested Loops%' OR CAST(qp.query_plan AS NVARCHAR(MAX)) LIKE '%Merge Join%' THEN 'Warning: Potentially Inefficient Join'
ELSE ''
END AS InefficientJoinWarning
FROM
sys.dm_exec_query_stats AS qs
CROSS APPLY
sys.dm_exec_sql_text(qs.sql_handle) AS qt
CROSS APPLY
sys.dm_exec_query_plan(qs.plan_handle) AS qp
ORDER BY
qs.total_logical_reads + qs.total_logical_writes DESC;


2.Query plans are coming blank
https://www.mssqltips.com/sqlservertip/6381/sql-server-sysdmexecqueryplan-query-plan-is-null/#:~:text=This%20means%20if%20there%20are,NULL%20for%20the%20query_plan%20column.

3 https://www.sqlservercentral.com/forums/topic/trying-to-retrieve-actual-execution-plan-returns-null
4 Troubleshoot query which seems not to end 
https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/performance/troubleshoot-never-ending-query?tabs=2008-2014
Connectivity issue some common
5 https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/connect/resolve-connectivity-errors-overview

Cannot generate SSPI context" error when using Windows authentication to connect SQL Server
Check in sql logs if there is any errors in registering SPN.
By removing the SPN's from AD , it will use windows and will not go to kerberos
SELECT auth_scheme FROM sys.dm_exec_connections 
WHERE session_id = @@SPID;
------------------------------------------------------
setspn -L <Domain\SQL Service Account Name> e.g setspn -L hereusa\nan49064

Prerequisites when configuring SQL Server to use Kerberos Authentication
All client and servers should be joined to a domain.
If the clients and servers are in different domains then a two-way trust must be setup between domains.
SPN must be successfully registered for the SQL Server Service to be identified on the network.
------------------
Network connectivity
https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/connect/consistent-sql-network-connectivity-issue

Test-NetConnection <ServerName>.<DomainName>.com -Port 1433 to test the network connection to a SQL Server instance.
 telnet <ServerName>.<DomainName>.COM 1433.
Can you connect to the server using a UDL file if step 2 works?
<ServerName>.<DomainName>.com,1433.

Intermitent connection issues

https://learn.microsoft.com/en-us/troubleshoot/sql/database-engine/connect/intermittent-periodic-authentication
https://www.mssqltips.com/sqlservertip/3449/making-sql-server-metadata-queries-easier-with-these-new-views/
https://learn.microsoft.com/en-us/sql/sql-server/?view=sql-server-ver16

Blocking script 
--wait_time is milliseconds
Declare @message nvarchar(max)
set @message='There is a blocking on . Please check the attached file for more details.';
If exists (select * from sys.dm_exec_requests where wait_type like 'LCK%' and blocking_session_id<>0 and wait_time>300000)  
BEGIN
EXEC msdb.dbo.sp_send_dbmail @profile_name='DBAmail', --- Change the Profile Name
@recipients='gmail', ---Change the recipient email address
@subject='ALERT: Blockings found on server ', --- Change the server name
@body=@message,
@body_format = 'HTML',
@query=N'SELECT SPID,ER.percent_complete, 
    CAST(((DATEDIFF(s,start_time,GetDate()))/3600) as varchar) + '' hours '' 
        + CAST((DATEDIFF(s,start_time,GetDate())%3600)/60 as varchar) + ''min, '' 
        + CAST((DATEDIFF(s,start_time,GetDate())%60) as varchar) + '' sec'' as running_time, 
ER.command,ER.blocking_session_id, waittype,waittime,  
DB_NAME(SP.DBID) AS DBNAME, 
SUBSTRING(est.text, (ER.statement_start_offset/2)+1,  
        ((CASE ER.statement_end_offset 
         WHEN -1 THEN DATALENGTH(est.text) 
         ELSE ER.statement_end_offset 
         END - ER.statement_start_offset)/2) + 1) AS QueryText, 
TEXT,CPU,HOSTNAME,LOGIN_TIME,LOGINAME, 
SP.status,PROGRAM_NAME,NT_DOMAIN, NT_USERNAME 
FROM SYSPROCESSES SP  
INNER JOIN sys.dm_exec_requests ER 
ON sp.spid = ER.session_id 
CROSS APPLY SYS.DM_EXEC_SQL_TEXT(er.sql_handle) EST 
WHERE blocking_session_id<>0
ORDER BY CPU DESC
go
PRINT ''LEAD BLOCKERS''
go
DECLARE @SPID table (ID int)

insert @SPID select spid 
  from  master..sysprocesses a
 where  exists ( select b.*
    from master..sysprocesses b
    where b.blocked > 0 and
   b.blocked = a.spid ) and not
 exists ( select b.*
     from master..sysprocesses b
    where b.blocked > 0 and
   b.spid = a.spid ) 
select sp.spid,sp.blocked,sp.cmd,
CAST(((DATEDIFF(s,sp.last_batch,GetDate()))/3600) as varchar) + '' hour(s), '' 
        + CAST((DATEDIFF(s,sp.last_batch,GetDate())%3600)/60 as varchar) + ''min, '' 
        + CAST((DATEDIFF(s,sp.last_batch,GetDate())%60) as varchar) + '' sec'' as running_time
,sp.waittime,sp.waitresource,db_name(sp.dbid) dbname,sp.status,sp.cpu ,sp.hostname,sp.program_name,sp.loginame,est.text AS QueryText
 from sys.sysprocesses sp cross apply sys.dm_exec_sql_text(sql_handle) est
 where sp.spid in (select * from @SPID)',
@attach_query_result_as_file = 1,
@query_attachment_filename = 'blockings_log.csv',
@query_result_separator='	',
@query_result_no_padding=0,
@query_result_width=32767 ;
END;



---------------------------------------------------------------------------------------------------------------

SELECT configuration_id, name, value, value_for_secondary  
FROM sys.database_scoped_configurations;

DBCC FREEPROCCACHE
OPTIMIZE_FOR_SEQUENTIAL_KEY index option
https://learn.microsoft.com/en-us/sql/relational-databases/databases/view-or-change-the-properties-of-a-database?view=sql-server-ver16

https://techcommunity.microsoft.com/t5/sql-server-blog/behind-the-scenes-on-optimize-for-sequential-key/ba-p/806888#:~:text=In%20SQL%20Server%202019%20CTP%203.1%20a%20new,an%20issue%20known%20as%20last%20page%20insert%20contention.

https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-exec-sessions-transact-sql?view=sql-server-ver16
https://www.mssqltips.com/sqlservertip/5507/understanding-and-using-sysdmexecsessions-in-sql-server/
https://www.brentozar.com/archive/2020/06/updating-statistics-causes-parameter-sniffing/

https://www.sqlskills.com/blogs/tim/when-updating-statistics-is-too-expensive/

https://techcommunity.microsoft.com/t5/sql-server-blog/understanding-sql-server-memory-grant/ba-p/383595
https://www.reddit.com/r/SQLServer/comments/197bfc2/is_sql_server_2022_the_last_onpremise_release/
https://theserogroup.com/azure/analyzing-disk-latency-in-azure-virtual-machines-part-1/

https://theserogroup.com/azure/analyzing-disk-latency-in-azure-virtual-machines-part-1/

https://forums.sqlteam.com/t/deadlock-e-waitpipegetrow/15030/19
https://www.mssqltips.com/sqlservertip/5970/restore-sql-server-database-backup-to-an-aws-rds-instance-of-sql-server/
https://learn.microsoft.com/en-us/sql/relational-databases/logs/database-checkpoints-sql-server?view=sql-server-ver16

https://blog.sqlauthority.com/2017/03/14/sql-server-errorlog-server-unable-initialize-encryption-problem-security-library/
https://learn.microsoft.com/en-us/dotnet/framework/data/adonet/sql/provider-statistics-for-sql-server

https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-2000-server/bb727018(v=technet.10)

https://learn.microsoft.com/en-us/azure/azure-sql/virtual-machines/windows/availability-group-overview?view=azuresql




