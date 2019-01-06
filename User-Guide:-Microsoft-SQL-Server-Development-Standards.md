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

`USE [*<database_name>*]`

`GO`

`SET ANSI_NULLS ON`

`GO`

`SET QUOTED_IDENTIFIER ON`

`GO`

`SET ANSI_PADDING ON`

`GO`

`CREATE TABLE [*<schema_name>*].[*<table_name>*](`

	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; `[*<unique_identifier>*] [int] IDENTITY(1,1) NOT NULL,`

	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`[*<description_field>*] [varchar](255) NULL,`

	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`[*<value_field>*] [decimal](6, 2) NULL,`

	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`[CreatedOn] [date] NULL,`

	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`[CreatedBy] [varchar](255) NULL,`

	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`[ModifiedOn] [date] NULL,`

	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`[ModifiedBy] [varchar](255) NULL,`

 `CONSTRAINT [PK_*<unique_identifier>*] PRIMARY KEY CLUSTERED` 

`(`

	&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`[*<unique_identifier>*] ASC`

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
`-- Script Name:		&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[*<schema_name>*].[vw_*<view_name>*]`
`-- Description:		&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Description of the View, including what it does and its purpose.`
`-- Author:			&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Avision Ho`
`-- Creation Date:		&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;06/01/2019`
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

ANY	BY	COMMIT	CURRENT_DATE	DELETE

AS	CASCADE	COMPUTE	CURRENT_TIME	DENY

ASC	CASE	CONSTRAINT	CURRENT_TIMESTAMP	DESC

AUTHORIZATION	CHECK	CONTAINS	CURRENT_USER	DISK

BACKUP	CHECKPOINT	CONTAINSTABLE	CURSOR	DISTINCT

BEGIN	CLOSE	CONTINUE	DATABASE	DISTRIBUTED


DOUBLE	EXISTS	FROM	IDENTITYCOL

DROP	EXIT	FULL	IF

DUMP	EXTERNAL	FUNCTION	IN

ELSE	FETCH	GOTO	INDEX

END	FILE	GRANT	INNER

ERRLVL	FILLFACTOR	GROUP	INSERT

ESCAPE	FOR	HAVING	INTERSECT

EXCEPT	FOREIGN	HOLDLOCK	INTO

EXEC	FREETEXT	IDENTITY	IS

EXECUTE	FREETEXTTABLE	IDENTITY_INSERT	JOIN


KEY	NOT	OPENROWSET	PRECISION	REFERENCES

KILL	NULL	OPENXML	PRIMARY	REPLICATION

LEFT	NULLIF	OPTION	PRINT	RESTORE

LIKE	OF	OR	PROC	RESTRICT

LINENO	OFF	ORDER	PROCEDURE	RETURN

LOAD	OFFSETS	OUTER	PUBLIC	REVERT

MERGE	ON	OVER	RAISERROR	REVOKE

NATIONAL	OPEN	PERCENT	READ	RIGHT

NOCHECK	OPENDATASOURCE	PIVOT	READTEXT	ROLLBACK

NONCLUSTERED	OPENQUERY	PLAN	RECONFIGURE	ROWCOUNT


ROWGUIDCOL	SET	TO	UNPIVOT

RULE	SETUSER	TOP	UPDATE

SAVE	SHUTDOWN	TRAN	UPDATETEXT

SCHEMA	SOME	TRANSACTION	USE

SECURITYAUDIT	STATISTICS	TRIGGER	USER

SELECT	SYSTEM_USER	TRUNCATE	VALUES

SEMANTICKEYPHRASETABLE	TABLE	TRY_CONVERT	VARYING

SEMANTICSIMILARITYDETAILSTABLE	TABLESAMPLE	TSEQUAL	VIEW

SEMANTICSIMILARITYTABLE	TEXTSIZE	UNION	WAITFOR

SESSION_USER	THEN	UNIQUE	WHEN


WHERE  WHILE    WITH     WITHIN     WRITETEXT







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

