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
