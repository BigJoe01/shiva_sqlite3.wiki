Shiva Engine Sqlite3 plugin
------------------------------

## Functions

* nType 	function GetColumnType	( iCmdHandle, nsIndexName )           Get column type by index or name
* bOk   	function AttachDatabase	( iDbIndex, sFileName, sDatabaseName) Attach new database to opened database
* bOk		function DetachDatabase	( iDbIndex, sDatabaseName )           Detach  database from  opened databases
* bOk		function Pragma ( sName, sValue )                             Set special database setting
* bOk		function RollbackSavePoint( iDbIndex, sName )                 Rollback save point to specified
* bOk 		function ReleaseSavePoint( iDbIndex, sName)                   Release an asql savepoint
* bOk           function SavePoint( iDbIndex,sName )                          Create restore point
* bYes          function isInTransaction( iDbIndex )                          Get transaction state of database
* nCount        function GetColumnCount(iCmdHandle)                           Get active statement column count
* sColumn       function GetColumnAt( iCmdHandle,nIndex )                     Get column name at index
* nCount        function RowChanges( iDbIndex )                               Return how many rows affecter by last action
* nCount        function RowCount( iCmdHandle )                               Return how many rows selected by last action
* sValue        function GetFieldValue( iCmdHandle,siFieldIndexName )         Get current row field value
* bOk           function QueryNext( iCmdHandle )                              Get the next row of selection
* bOk           function QueryClose( iCmdHandle )                             Close selections, do not use with sqlcommandexecute
* iCmdHandle    function Query( iDbIndex,sParamSql )                          Create new sql command with paramters
* bOk           function QueryExecute( iCmdHandle )                           Execute sql with params
* bOk           function Bind( iCmdHandle,sParamName,sParamValue )            Set sql command parameter
* sMessage      function GetLastErrorStr( iDbIndex )                          Get last database error string
* iCode         function GetLastErrorCode(iDbIndex )                          Get last operation error code
* bOk           function Commit( iDbIndex )                                   Commit sql transaction
* bOk             function Rollback( iDbIndex ) Rollback  sql transaction 
* bOk             function StartTransaction( iDbIndex ) Start   sql transaction
* bOk             function SqlExecute( iDbIndex, sParamSql ) Execute sql script
* bOk, iDbIndex   function CreateMemDatabase() Open new memory Sqlite3 database 
* bOk, iDbIndex   function OpenDatabase( sDatabase ) Open exists Sqlite3 database
* bOk             function CloseDatabase( iDbIndex ) Close database	
