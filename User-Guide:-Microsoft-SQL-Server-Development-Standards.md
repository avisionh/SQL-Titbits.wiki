# Background
The document covers Structured Query Language (SQL) and SQL Server Integration Services (SSIS) guidelines and some industry standard best practices. The aim is to utilise these conventions, best practices in all the development products for SQL Server. The document covers a wide range of objects used in day to day SQL Development life cycle and provides standards that must be adhered to. The main purpose of defining these standards is consistency and utilisation of industry best practice that would lay basic foundation for each data project within the department.
 
# Conventions
- Upper Case
    - This convention is used for SQL Keywords. *Example SELECT, FROM, WHERE, ORDER BY*
- Pascal Casing
    - This convention capitalises the very first character of each word. *Example: RiskScore, UserName, FirstName*
- Camel Casing
    - Camel case is the practice of writing compound words or phrases such that each word or abbreviation in the middle of the phrase begins with a capital letter, with no intervening spaces or punctuation. *Example: riskScores, username, firstName*

# SQL Objects Naming Conventions Summary
The table below enlists some basic SQL Objects along with the convention to be followed, illustrated with an example.  

**Object Type | Convention | Example**

Schema | Pascal Case | Staging 

Table | Pascal Case | [*<schema_name>*].Customer

View | Pascal Case | [*<schema_name>*].vw_CustomerDetails

Stored Procedure | Pascal Case | [*<schema_name>*].spr_InsertCustomerDetails

Function | Pascal Case | [*<schema_name>*].fn_SplitString

Trigger | Pascal Case | Prefix the name with trg

Primary Key/Index |Pascal Case | Prefix the name with PK_

Index | Pascal Case | Prefix the name with IX_

Unique Key/Index | Pascal Case | Prefix the name with UK_

Foreign Key | Pascal Case | Prefix the name with FK_

Default Constraint | Pascal Case | Prefix the name with DF_

Check Constraint | Pascal Case | Prefix the name with CK_

User Defined Type | Pascal Case | Prefix the name with udt_

Columns |Pascal Case | *e.g. FirstName, LastName, Salary*

Variables | Pascal Case	| Prefix the name with @CustomerId

Parameter | Camel Case | This makes it different to variable *e.g. customerId*

SQL Keywords | Upper Case | Always upper case *e.g. SELECT, FROM, HAVING, GROUP BY*

# SQL Objects Naming Conventions Detail

## SQL Schema Naming
-	Try to name it so that it describes the purpose
-	Try not to use SQL keywords as table names e.g. YEAR
-	Try to use Pascal casing or Upper casing
-	Try not to use abbreviations e.g. Cust.
-	Try not to use underscores instead use Pascal casing

## SQL Table Naming 
-	Try not to use SQL keywords as table names e.g. dbo.Year
-	Try to use Pascal casing
-	Try not to use abbreviations e.g. dbo.Sal, dbo.Cust
-	Try not to use underscores instead use Pascal casing
-	Try not to use spaces in the name e.g. dbo.[This is Customer Table]

Example:

`USE [<database_name>]`

`GO`

`SET ANSI_NULLS ON`

`GO`

`SET QUOTED_IDENTIFIER ON`

`GO`

`SET ANSI_PADDING ON`

`GO`

`CREATE TABLE [<schema_name>].[<table_name>](`

    `[*<unique_identifier>*] [int] IDENTITY(1,1) NOT NULL,`

    `[*<description_field>*] [varchar](255) NULL,`

    `[*<value_field>*] [decimal](6, 2) NULL,`

    `[CreatedOn] [date] NULL,`

    `[CreatedBy] [varchar](255) NULL,`

    `[ModifiedOn] [date] NULL,`

    `[ModifiedBy] [varchar](255) NULL,`

 `CONSTRAINT [PK_*<unique_identifier>*] PRIMARY KEY CLUSTERED` 

`(`

    `[*<unique_identifier>*] ASC`

`)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]`

`) ON [PRIMARY]`

`GO`

`SET ANSI_PADDING OFF`

`GO`

## SQL View Naming 
-	Try to use Pascal casing
-	Try not to use abbreviations e.g. dbo.vwSalDet, dbo.vwCustDtl
-	Try not to use underscores instead use Pascal casing
-	Try not to use spaces in the name
-	Try to include comment block describing the view

Example:

`----------------------------------------------------------------------------------------------`

`-- Script Name:    [*<schema_name>*].[vw_*<view_name>*]`

`-- Description:    Description of the View, including what it does and its purpose.`

`-- Author:    Avision Ho`

`-- Creation Date:    06/01/2019`

`-----------------`

`-- Change History`

`-----------------`

`--S.No.		Date		Author			Change Description`

`--0.1			06/01/2019	AH			Initial draft`

`----------------------------------------------------------------------------------------------`

`CREATE VIEW [*<schema_name>*].[vw_*<view_name>*]`
`AS`
`SELECT` 
    `[*<unique_identifier>*]`
    `,[*<field_description>*]`
    `,[IsActive]`

`FROM` 
    `[*<schema_name>*].[vw_*<view_name>*]`


	
## SQL Stored Procedure Naming
-	Try not to use sp_ in the name of the procedure
-	Try to use Pascal casing
-	Try not to use abbreviations e.g. dbo.uspSalDet, dbo.uspCustDtl
-	Try not to use underscores instead use Pascal casing
-	Try not to use spaces in the name
-	Try to include comment block describing the Stored Procedure
-	Try to keep code logic simple in each stored procedure. Split the code into multiple procedures if need be
-	Use NOCOUNT ON always. Sometimes even the simplest things can make a difference. One of these simple items that should be part of every stored procedure is SET NOCOUNT ON. This one line of code, put at the top of a stored procedure turns off the messages that SQL Server sends back to the client after each T-SQL statement is executed. This is performed for all SELECT, INSERT, UPDATE, and DELETE statements. Having this information is handy when you run a T-SQL statement in a query window, but when stored procedures are run there is no need for this information to be passed back to the client.
By removing this extra overhead from the network it can greatly improve overall performance for your database and application.

If you still need to get the number of rows affected by the T-SQL statement that is executing you can still use the @@ROWCOUNT option. By issuing a SET NOCOUNT ON this function (@@ROWCOUNT) still works and can still be used in your stored procedures to identify how many rows were affected by the statement.

Example:

`-------------------------------------------------------------------------------------`
`-- Script Name:		dbo.spr_*<stored_proc_name>*`
`-- Description:		Description of stored procedure including what it does.`
`-- Author:			Avision Ho`
`-- Creation Date:		04/01/2019`
`-----------------`
`-- Change History`
`-----------------`
`--S.No.		Date		Author	Change Description`
`--0.1			04/01/2019	AH	Initial Draft`
`--0.2			06/01/2019	AH	Changed the schema name (dbo to dim)`
`------------------------------------------------------------------------------------`
`CREATE Procedure [dbo].[spr_*<schema_name>*]`
`(`
	`@VariableCode INT, 
        `@CurrentYear INT`
`)`
`AS`
`BEGIN`
`SET NOCOUNT ON;`
	`SELECT` 
		`[<*unique_identifier>*],`
		`[VariableCode],`
		`[YearOffset],`
		`[OffsetValue],`
		`[OffsetYear] = (@CurrentYear + [YearOffset])` 
	`FROM` 
		`[dim].[OffsetLookup] AS oLook`
	`WHERE` 
		`oLook.[VariableCode] = @VariableCode`
`END


## SQL Function Naming
-	Try to use Pascal casing
-	Try not to use abbreviations e.g. dbo.fnSalDet, dbo.fnCustDtl
-	Try not to use underscores instead use Pascal casing
-	Try not to use spaces in the name
-	Try to include comment block describing the function

Example:

`-------------------------------------------------------------------------------------`
`-- Script Name:	dbo.fn_GetLookupValue`
`-- Description:	Function to return lookup value for the given indicator`
`-- Author:		Avision Ho`
`-- Creation Date:	06/01/2019`
`-----------------`
`-- Change History`
`-----------------`
`--S.No.	Date		Author			Change Description`
`--0.1          06/01/2019      Avision Ho              Initial draft`
------------------------------------------------------------------------------------`

`CREATE FUNCTION [dbo].[fn_GetLookupValue]`
`(`
	`@IndicatorCode INT,`
	`@LookupCode DECIMAL(18,6)` 
	
`)`
`RETURNS VARCHAR(255)`
`AS`
`BEGIN`
    `DECLARE @LookupValue VARCHAR(255)`

`SELECT` 
    `@LookupValue = mLook.LookupValue` 
`FROM` 
    `dim.MasterLookup mLook` 
`WHERE` 
    `mLook.IndicatorCode = @IndicatorCode` 
    `AND mLook.LookupCode = @LookupCode`	
    `RETURN @LookupValue`
`END`


## SQL Trigger Naming
A trigger is a special kind of stored procedure that automatically executes when an event occurs in the database server. DML triggers execute when a user tries to modify data through a data manipulation language (DML) event. DML events are INSERT, UPDATE, or DELETE statements on a table or view. These triggers fire when any valid event is fired, regardless of whether or not any table rows are affected
-	Try to use Pascal casing
-	Try not to use abbreviations
-	Try not to use underscores instead use Pascal casing
-	Try not to use spaces in the name

Example:

`CREATE TRIGGER DataReminder`  
`ON [fact].[Data]`
`AFTER INSERT, UPDATE, DELETE`   
`AS`  
   `EXEC msdb.dbo.sp_send_dbmail`  
        `@profile_name = 'Database Administrator',`  
        `@recipients = 'admin@database.com',`  
        `@body = 'Data warning raised. Please review',`  
        `@subject = 'Reminder';`  
`GO`  

## SQL Primary Key/Unique Key/Default/Check Constraint/Index Naming
-	Try to use Pascal casing
-	Try to prefix primary indices with PK_ 
-	Try to prefix non-primary indices with IX_
-	Try to prefix unique non primary indices with UK_
-	Try to prefix default constraints with DF_
-	Try to prefix check constraints with CK_
-	Try to name indices after the columns that are used
-	Try not to use spaces in the name

Example:

`CONSTRAINT [PK_Collection] PRIMARY KEY CLUSTERED` 
`(`
	`[CollectionCode] ASC`
`)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]`
`) ON [PRIMARY]`

`ALTER TABLE [dim].[Collection] ADD CONSTRAINT [DF_Collection_CreatedOn]  DEFAULT (getdate()) FOR [CreatedOn]`
`GO`

## SQL Foreign Keys Naming
-	Try to use Pascal casing
-	Try to prefix foreign keys with FK_
-	Try to name the foreign keys including the table and column name used
-	Try not to use spaces in the name
-	Try not to use abbreviations

Example:

`ALTER TABLE [dim].[AppliedCollection]  WITH CHECK ADD  CONSTRAINT [FK_AC_CollectionCode] FOREIGN KEY([CollectionCode])
REFERENCES [dim].[Collection] ([CollectionCode])`
`GO`

## SQL User Defined Type Naming
You can access user-defined type (UDT) functionality in Microsoft SQL Server from the Transact-SQL language by using regular query syntax. UDTs can be used in the definition of database objects, as variables in Transact-SQL batches, in functions and stored procedures, and as arguments in functions and stored procedures.
-	Try to use Pascal casing
-	Try not to use spaces in the name
-	Try not to use abbreviations

Example:

`USE [<*database_name*>]`
`GO`
`CREATE TYPE [dbo].[RiskScore] AS TABLE(`
	`[ProviderCode] [int] NULL,`
	`[CollectionCode] [int] NULL,`
	`[VariableCode] [int] NULL,`
	`[IsPublished] [bit] NULL,`
	`[LoadEffectiveFrom] [datetime] NULL,`
	`[DataApplicableFrom] [datetime] NULL,`
	`[ReferenceYear] [int] NULL,`
	`[VariableValue] [decimal](18, 6) NULL,`
	`[MajorRiskScore] [decimal](18, 4) NULL,`
	`[MinorRiskScore] [decimal](18, 4) NULL,`
	`[OperandField1Value] [decimal](18, 6) NULL,`
	`[OperandField2Value] [decimal](18, 6) NULL,`
	`[OperandField3Value] [decimal](18, 6) NULL`
`)`
`GO`

## SQL Columns Naming
-	Try to use Pascal casing
-	Try not to use spaces in the name
-	Try not to use abbreviations
-	Try not to use under scores
-	Try not to use SQL Keywords e.g. Year, Count 

Example:

`CREATE TABLE [dim].[AppliedCollection](`
	`[ProviderGroupCode] [int] NOT NULL,`
	`[DataCollectionCode] [int] NOT NULL,`
	`[IsActive] [bit] NOT NULL,`
	`[CreatedOn] [date] NULL,`
	`[CreatedBy] [varchar](255) NULL,`
	`[ModifiedOn] [date] NULL,`
	`[ModifiedBy] [varchar](255) NULL,`
	`[Remarks] [varchar](255) NULL,`
 `CONSTRAINT [PK_AppliedCollections_1] PRIMARY KEY CLUSTERED` 
`(`
	`[ProviderGroupCode] ASC,`
	`[DataCollectionCode] ASC`
`)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]`
`) ON [PRIMARY]`
`GO`

## SQL Variables Naming
-	Try to use Pascal casing
-	Try not to use spaces in the name
-	Try not to use abbreviations
-	Try not to use under scores

Example:

`DECLARE @VariableCode INT`
`DECLARE @ReferenceYear INT`
`DECLARE @CurrentYear INT`

## SQL Parameter Naming
-	Try to use Pascal casing or camel casing
-	Try not to use spaces in the name
-	Try not to use abbreviations
-	Try not to use under scores

Example:

`CREATE PROCEDURE [dbo].[spr_PersistFactIndicatorOutput]`
`(`
	`@RiskScore RiskScore READONLY,`
        `@VariableCode INT,`
        `@DataLoadedForYear INT`
`)`

# SQL Keywords
The following are SQL reserved words that we should avoid using within the object names:

ADD	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BETWEEN	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CLUSTERED	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONVERT	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DBCC

ALL	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BREAK	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;COALESCE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CREATE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DEALLOCATE

ALTER	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BROWSE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;COLLATE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CROSS	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DECLARE

AND	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BULK	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;COLUMN	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CURRENT	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DEFAULT

ANY	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;BY	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;COMMIT	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CURRENT_DATE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DELETE

AS	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CASCADE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;COMPUTE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CURRENT_TIME	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DENY

ASC	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CASE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONSTRAINT	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CURRENT_TIMESTAMP	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DESC

AUTHORIZATION	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CHECK	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONTAINS	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CURRENT_USER	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DISK

BACKUP	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CHECKPOINT	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONTAINSTABLE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CURSOR	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DISTINCT

BEGIN	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CLOSE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;CONTINUE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DATABASE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;DISTRIBUTED


DOUBLE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;EXISTS	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FROM	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;IDENTITYCOL

DROP	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;EXIT	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FULL	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;IF

DUMP	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;EXTERNAL	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FUNCTION	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;IN

ELSE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FETCH	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GOTO	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;INDEX

END	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FILE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GRANT	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;INNER

ERRLVL	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FILLFACTOR	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GROUP	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;INSERT

ESCAPE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FOR	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;HAVING	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;INTERSECT

EXCEPT	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FOREIGN	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;HOLDLOCK	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;INTO

EXEC	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FREETEXT	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;IDENTITY	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;IS

EXECUTE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;FREETEXTTABLE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;IDENTITY_INSERT	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;JOIN


KEY	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;NOT	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;OPENROWSET	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRECISION	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REFERENCES

KILL	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;NULL	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;OPENXML	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRIMARY	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REPLICATION

LEFT	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;NULLIF	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;OPTION	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PRINT	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RESTORE

LIKE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;OF	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;OR	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PROC	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RESTRICT

LINENO	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;OFF	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ORDER	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PROCEDURE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RETURN

LOAD	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;OFFSETS	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;OUTER	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PUBLIC	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REVERT

MERGE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ON	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;OVER	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RAISERROR	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;REVOKE

NATIONAL	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;OPEN	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PERCENT	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;READ	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RIGHT

NOCHECK	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;OPENDATASOURCE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PIVOT	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;READTEXT	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ROLLBACK

NONCLUSTERED	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;OPENQUERY	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;PLAN	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;RECONFIGURE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ROWCOUNT


ROWGUIDCOL	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SET	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TO	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UNPIVOT

RULE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SETUSER	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TOP	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UPDATE

SAVE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SHUTDOWN	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TRAN	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UPDATETEXT

SCHEMA	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SOME	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TRANSACTION	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;USE

SECURITYAUDIT	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;STATISTICS	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TRIGGER	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;USER

SELECT	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SYSTEM_USER	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TRUNCATE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;VALUES

SEMANTICKEYPHRASETABLE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TABLE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TRY_CONVERT	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;VARYING

SEMANTICSIMILARITYDETAILSTABLE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TABLESAMPLE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TSEQUAL	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;VIEW

SEMANTICSIMILARITYTABLE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;TEXTSIZE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UNION	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;WAITFOR

SESSION_USER	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;THEN	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;UNIQUE	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;WHEN


WHERE  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;WHILE    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;WITH     &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;WITHIN     &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;WRITETEXT







Microsoft SQL Server Development Standards - SSIS

Following the above defined SQL Standards guideline, we know move the focus on SQL Server Integration Services and below is the list of SSIS containers that are utilised on the ETL projects on day to day basis.
The following naming conventions should be adhered to which will make ETL projects consistent within the department.
Acronyms for SSIS Tasks
The acronyms below can be used at the beginning of the names of tasks to identify what type of task it is
Task	Prefix
For Loop Container	FLC
Foreach Loop Container	FELC
Sequence Container	SEQC
ActiveX Script	AXS
Analysis Services Execute DDL	ASE
Analysis Services Processing	ASP
Bulk Insert	BLK
Data Flow	DFT
Data Mining Query	DMQ
Execute DTS 2000 Package	EDPT
Execute Package	EPT
Execute Process	EPR
Execute SQL	SQL
File System	FSYS
FTP	FTP
Message Queue	MSMQ
Script	SCR
Send Mail	SMT
Transfer Database	TDB
Transfer Error Messages	TEM
Transfer Jobs	TJT
Transfer Logins	TLT
Transfer Master Stored Procedures	TSP
Transfer SQL Server Objects	TSO
Web Service	WST
WMI Data Reader	WMID
WMI Event Watcher	WMIE
XML	XML
Expression	EXPR

Acronyms for SSIS Containers
These acronyms should be used at the beginning of the names of components to identify what type of component it is
Component	Prefix
DataReader Source	DR_SRC
Excel Source	EX_SRC
Flat File Source	FF_SRC
OLE DB Source	OLE_SRC
Raw File Source	RF_SRC
XML Source	XML_SRC
Aggregate	AGG
Audit	AUD
Character Map	CHM
Conditional Split	CSPL
Copy Column	CPYC
Data Conversion	DCNV
Data Mining Query	DMQ
Derived Column	DER
Export Column	EXPC
Fuzzy Grouping	FZG
Fuzzy Lookup	FZL
Import Column	IMPC
Lookup	LKP
Merge	MRG
Merge Join	MRGJ
Multicast	MLT
OLE DB Command	CMD
Percentage Sampling	PSMP
Pivot	PVT
Row Count	CNT
Row Sampling	RSMP
Script Component	SCR
Slowly Changing Dimension	SCD
Sort	SRT
Term Extraction	TEX
Term Lookup	TEL
Union All	ALL
Unpivot	UPVT
Data Mining Model Training	DMMT_DST
DataReader Destination	DR_DST
Dimension Processing	DP_DST
Excel Destination	EX_DST
Flat File Destination	FF_DST
OLE DB Destination	OLE_DST
Partition Processing	PP_DST
Raw File Destination	RF_DST
Recordset Destination	RS_DST
SQL Server Destination	SS_DST

