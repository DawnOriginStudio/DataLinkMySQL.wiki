# DataLinkMySQL Usage Guide

## Plugin Integration Steps

### 1. Add the Plugin to Your UE5 Project

1. Copy the entire `DataLinkMySQL` folder to your UE5 project's `Plugins` directory
2. If your project doesn't have a `Plugins` directory, create it first

The project structure should look like this:
```
YourProject/
├── Content/
├── Plugins/
│   └── DataLinkMySQL/
│       ├── DataLinkMySQL.uplugin
│       ├── Source/
│       ├── Config/
│       └── Resources/
├── Source/
└── YourProject.uproject
```

### 2. Enable the Plugin

1. Open the UE5 editor
2. Go to `Edit` -> `Plugins`
3. Type "DataLinkMySQL" in the search box
4. Check the box to enable the plugin
5. Restart the editor

### 3. Configure Project Dependencies

Add the dependency in your project's `.Build.cs` file:

```csharp
PublicDependencyModuleNames.AddRange(new string[] 
{
    "Core", 
    "CoreUObject", 
    "Engine",
    "DataLinkMySQL"  // Add this line
});
```

## Usage Methods

### Method 1: Using in C++

```cpp
// Include in your header file
#include "DataLinkMySQL.h"
#include "MySQLConnection.h"
#include "MySQLBlueprintLibrary.h"

// In your class
UPROPERTY()
UMySQLConnection* DatabaseConnection;

// Connect to database
void AYourActor::ConnectToDatabase()
{
    DatabaseConnection = UMySQLBlueprintLibrary::CreateMySQLConnection();
    
    FMySQLConnectionConfig Config;
    Config.Host = TEXT("localhost");
    Config.Port = 3306;
    Config.Username = TEXT("your_username");
    Config.Password = TEXT("your_password");
    Config.Database = TEXT("your_database");
    
    if (DatabaseConnection->Connect(Config))
    {
        UE_LOG(LogTemp, Log, TEXT("Database connection successful!"));
    }
}

// Execute query
void AYourActor::QueryData()
{
    if (DatabaseConnection && DatabaseConnection->IsConnected())
    {
        FMySQLQueryResult Result = DatabaseConnection->ExecuteQuery(
            TEXT("SELECT * FROM your_table LIMIT 10")
        );
        
        if (Result.bSuccess)
        {
            UE_LOG(LogTemp, Log, TEXT("Query successful, returned %d rows"), Result.NumRows);
            // Process result data
        }
    }
}
```

### Method 2: Using in Blueprints

1. Add a `MySQL Test Actor` component in your blueprint
2. Call `Connect To Database` in the `Begin Play` event
3. Use various MySQL functions for database operations

#### Blueprint Node Examples:

**Connection Management:**
- `Create MySQL Connection` - Create a connection object
- `Quick Connect` - Quick connect (using default parameters)
- `Test Connection` - Test database connection
- `Load Connection Config From File` - Load connection configuration from file
- `Save Connection Config To File` - Save connection configuration to file

**Basic Operations:**
- `Execute Query` - Execute a query
- `Execute Statement` - Execute a statement
- `Begin Transaction` - Begin a transaction
- `Commit Transaction` - Commit a transaction
- `Rollback Transaction` - Rollback a transaction

**CRUD Operations:**
- `Quick Insert Row` - Quickly insert a row
- `Quick Update Rows` - Quickly update rows
- `Quick Delete Rows` - Quickly delete rows
- `Quick Select Rows` - Quickly query rows
- `Quick Select All Rows` - Quickly query all fields
- `Select Row By Id` - Query a single row by ID
- `Update Row By Id` - Update a row by ID
- `Delete Row By Id` - Delete a row by ID
- `Check Record Exists` - Check if a record exists
- `Get Record Count` - Get the number of records

**Table Management:**
- `Check Table Exists` - Check if a table exists
- `Get Table List` - Get a list of database tables
- `Get Table Structure` - Get table structure information
- `Get Table Columns` - Get all column names of a table
- `Copy Table Structure` - Copy table structure
- `Rename Table` - Rename a table

**Data Parsing:**
- `Parse Query Result To String Array` - Parse query results to string array
- `Parse Query Result To Int Array` - Parse query results to integer array
- `Parse Query Result To Float Array` - Parse query results to float array
- `Get First Row Field Value` - Get the value of a specified field in the first row

**SQL Building:**
- `Build Insert Statement` - Build an INSERT statement
- `Build Update Statement` - Build an UPDATE statement
- `Build Select Statement` - Build a SELECT statement
- `Build Delete Statement` - Build a DELETE statement
- `Validate SQL Statement` - Validate SQL statement security
- `Format SQL Statement` - Format SQL statement

### Method 3: Using the Test Actor

1. Place a `MySQL Test Actor` in your level
2. Configure database connection parameters in the details panel:
   - Host: Database server address
   - Port: Port number (default 3306)
   - Username: Username
   - Password: Password
   - Database: Database name
3. Check `Auto Connect On Begin Play` for automatic connection
4. Run the game and check the output logs

## Database Preparation

### Create Test Database

```sql
-- Create database
CREATE DATABASE test_game CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- Use database
USE test_game;

-- Create player stats table
CREATE TABLE player_stats (
    id INT AUTO_INCREMENT PRIMARY KEY,
    player_name VARCHAR(100) NOT NULL UNIQUE,
    score INT DEFAULT 0,
    play_time FLOAT DEFAULT 0.0,
    last_login TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- Insert test data
INSERT INTO player_stats (player_name, score, play_time) VALUES
('Player1', 1000, 120.5),
('Player2', 1500, 200.3),
('Player3', 800, 90.7);
```

### Create Database User

```sql
-- Create dedicated user
CREATE USER 'game_user'@'localhost' IDENTIFIED BY 'secure_password';

-- Grant permissions
GRANT SELECT, INSERT, UPDATE, DELETE ON test_game.* TO 'game_user'@'localhost';

-- Refresh privileges
FLUSH PRIVILEGES;
```

## Configuration File

Edit `Config/MySQLConfig.ini`:

```ini
[MySQL]
Host=localhost
Port=3306
Username=game_user
Password=secure_password
Database=test_game
ConnectTimeout=10
Charset=utf8mb4
```

## Common Operation Examples

### 1. Connection Management

```cpp
// Method 1: Connect using configuration file
UMySQLConnection* Connection = UMySQLBlueprintLibrary::CreateMySQLConnection();
FMySQLConnectionConfig Config = UMySQLBlueprintLibrary::LoadConnectionConfigFromFile();
if (Connection->Connect(Config))
{
    UE_LOG(LogTemp, Log, TEXT("Database connection successful!"));
}

// Method 2: Quick connect
UMySQLConnection* QuickConnection = UMySQLBlueprintLibrary::QuickConnect(
    TEXT("localhost"), 3306, TEXT("root"), TEXT("password"), TEXT("test_game")
);

// Method 3: Test connection
FString ErrorMessage;
if (UMySQLBlueprintLibrary::TestConnection(Config, ErrorMessage))
{
    UE_LOG(LogTemp, Log, TEXT("Connection test successful"));
}
else
{
    UE_LOG(LogTemp, Error, TEXT("Connection test failed: %s"), *ErrorMessage);
}
```

### 2. Player Data Management

```cpp
// Use quick insert to save player score
TMap<FString, FString> PlayerData;
PlayerData.Add(TEXT("player_name"), PlayerName);
PlayerData.Add(TEXT("score"), FString::FromInt(Score));
PlayerData.Add(TEXT("play_time"), FString::SanitizeFloat(PlayTime));

FMySQLQueryResult Result = UMySQLBlueprintLibrary::QuickInsertRow(
    Connection, TEXT("player_stats"), PlayerData, true
);

// Update player data by ID
TMap<FString, FString> UpdateData;
UpdateData.Add(TEXT("score"), FString::FromInt(NewScore));
UpdateData.Add(TEXT("last_login"), TEXT("NOW()"));

FMySQLQueryResult UpdateResult = UMySQLBlueprintLibrary::UpdateRowById(
    Connection, TEXT("player_stats"), TEXT("id"), FString::FromInt(PlayerId), UpdateData
);

// Get leaderboard
TArray<FString> Fields = {TEXT("player_name"), TEXT("score")};
FMySQLQueryResult Leaderboard = UMySQLBlueprintLibrary::QuickSelectRows(
    Connection, TEXT("player_stats"), Fields, TEXT(""), TEXT("score DESC"), 10
);

// Parse leaderboard data
TArray<FString> PlayerNames = UMySQLBlueprintLibrary::ParseQueryResultToStringArray(
    Leaderboard, TEXT("player_name")
);
TArray<int32> Scores = UMySQLBlueprintLibrary::ParseQueryResultToIntArray(
    Leaderboard, TEXT("score")
);

// Check if player exists
bool bPlayerExists = UMySQLBlueprintLibrary::CheckRecordExists(
    Connection, TEXT("player_stats"), 
    FString::Printf(TEXT("player_name = '%s'"), *PlayerName)
);
```

### 3. Table Management Operations

```cpp
// Check if table exists
bool bTableExists = UMySQLBlueprintLibrary::CheckTableExists(Connection, TEXT("player_stats"));
if (!bTableExists)
{
    // Create table
    TArray<FString> ColumnDefinitions = {
        TEXT("id INT AUTO_INCREMENT PRIMARY KEY"),
        TEXT("player_name VARCHAR(100) NOT NULL UNIQUE"),
        TEXT("score INT DEFAULT 0"),
        TEXT("play_time FLOAT DEFAULT 0.0"),
        TEXT("created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP")
    };
    
    FMySQLQueryResult CreateResult = Connection->CreateTable(
        TEXT("player_stats"), ColumnDefinitions, TEXT("ENGINE=InnoDB DEFAULT CHARSET=utf8mb4")
    );
}

// Get all tables in the database
TArray<FString> TableList = UMySQLBlueprintLibrary::GetTableList(Connection);

// Get table structure information
FMySQLQueryResult TableStructure = UMySQLBlueprintLibrary::GetTableStructure(
    Connection, TEXT("player_stats")
);

// Get all column names of a table
TArray<FString> Columns = UMySQLBlueprintLibrary::GetTableColumns(
    Connection, TEXT("player_stats")
);

// Copy table structure
FMySQLQueryResult CopyResult = UMySQLBlueprintLibrary::CopyTableStructure(
    Connection, TEXT("player_stats"), TEXT("player_stats_backup"), false
);
```

### 4. Transaction Processing

```cpp
// Use transactions for batch operations
if (Connection->BeginTransaction())
{
    bool bAllSuccess = true;
    
    // Insert multiple player data
    TArray<TMap<FString, FString>> PlayersData;
    for (int32 i = 0; i < PlayerNames.Num(); i++)
    {
        TMap<FString, FString> PlayerData;
        PlayerData.Add(TEXT("player_name"), PlayerNames[i]);
        PlayerData.Add(TEXT("score"), FString::FromInt(InitialScores[i]));
        PlayersData.Add(PlayerData);
    }
    
    // Batch insert
    FMySQLQueryResult BatchResult = UMySQLBlueprintLibrary::BatchInsertRows(
        Connection, TEXT("player_stats"), PlayersData, true, true
    );
    
    if (!BatchResult.bSuccess)
    {
        bAllSuccess = false;
    }
    
    // Commit or rollback based on result
    if (bAllSuccess)
    {
        Connection->CommitTransaction();
        UE_LOG(LogTemp, Log, TEXT("Batch operation successful"));
    }
    else
    {
        Connection->RollbackTransaction();
        UE_LOG(LogTemp, Error, TEXT("Batch operation failed, rolled back"));
    }
}
```

### 5. SQL Building and Validation

```cpp
// Build INSERT statement
TMap<FString, FString> InsertData;
InsertData.Add(TEXT("player_name"), TEXT("NewPlayer"));
InsertData.Add(TEXT("score"), TEXT("100"));

FString InsertSQL = UMySQLBlueprintLibrary::BuildInsertStatement(
    TEXT("player_stats"), InsertData
);

// Build UPDATE statement
TMap<FString, FString> UpdateData;
UpdateData.Add(TEXT("score"), TEXT("200"));

FString UpdateSQL = UMySQLBlueprintLibrary::BuildUpdateStatement(
    TEXT("player_stats"), UpdateData, TEXT("player_name = 'NewPlayer'")
);

// Build SELECT statement
TArray<FString> SelectFields = {TEXT("player_name"), TEXT("score")};
FString SelectSQL = UMySQLBlueprintLibrary::BuildSelectStatement(
    TEXT("player_stats"), SelectFields, TEXT("score > 100"), TEXT("score DESC"), 10
);

// Validate SQL statement security
if (UMySQLBlueprintLibrary::ValidateSQLStatement(SelectSQL))
{
    // Format SQL statement
    FString FormattedSQL = UMySQLBlueprintLibrary::FormatSQLStatement(SelectSQL);
    UE_LOG(LogTemp, Log, TEXT("Formatted SQL: %s"), *FormattedSQL);
    
    // Execute query
    FMySQLQueryResult Result = Connection->ExecuteQuery(FormattedSQL);
}
```

## API Reference

### UMySQLBlueprintLibrary Static Functions

#### Connection Management
- `CreateMySQLConnection()` - Create MySQL connection object
- `QuickConnect(Host, Port, Username, Password, Database)` - Quick connect to database
- `LoadConnectionConfigFromFile(ConfigFilePath)` - Load connection configuration from file
- `SaveConnectionConfigToFile(Config, ConfigFilePath)` - Save connection configuration to file
- `TestConnection(Config, ErrorMessage)` - Test database connection

#### CRUD Operations
- `QuickInsertRow(Connection, TableName, FieldValues, bAutoEscape)` - Quick insert row
- `QuickUpdateRows(Connection, TableName, FieldValues, WhereClause, bAutoEscape)` - Quick update rows
- `QuickDeleteRows(Connection, TableName, WhereClause)` - Quick delete rows
- `QuickSelectRows(Connection, TableName, Fields, WhereClause, OrderBy, Limit)` - Quick query rows
- `QuickSelectAllRows(Connection, TableName, WhereClause, OrderBy, Limit)` - Quick query all fields
- `SelectRowById(Connection, TableName, IdFieldName, IdValue, Fields)` - Query single row by ID
- `SelectRowByIdAll(Connection, TableName, IdFieldName, IdValue)` - Query single row by ID (all fields)
- `UpdateRowById(Connection, TableName, IdFieldName, IdValue, FieldValues, bAutoEscape)` - Update row by ID
- `DeleteRowById(Connection, TableName, IdFieldName, IdValue)` - Delete row by ID
- `BatchInsertRows(Connection, TableName, RowsData, bUseTransaction, bAutoEscape)` - Batch insert rows
- `CheckRecordExists(Connection, TableName, WhereClause)` - Check if record exists
- `GetRecordCount(Connection, TableName, WhereClause)` - Get record count

#### Table Management
- `GetTableList(Connection)` - Get database table list
- `GetTableStructure(Connection, TableName)` - Get table structure information
- `GetTableColumns(Connection, TableName)` - Get all column names of a table
- `CheckTableExists(Connection, TableName)` - Check if table exists
- `CopyTableStructure(Connection, SourceTableName, TargetTableName, bCopyData)` - Copy table structure
- `RenameTable(Connection, OldTableName, NewTableName)` - Rename table

#### Data Parsing
- `ParseQueryResultToStringArray(QueryResult, FieldName)` - Parse query results to string array
- `ParseQueryResultToIntArray(QueryResult, FieldName)` - Parse query results to integer array
- `ParseQueryResultToFloatArray(QueryResult, FieldName)` - Parse query results to float array
- `GetFirstRowFieldValue(QueryResult, FieldName)` - Get the value of a specified field in the first row

#### SQL Building
- `BuildInsertStatement(TableName, FieldValues)` - Build INSERT statement
- `BuildUpdateStatement(TableName, FieldValues, WhereClause)` - Build UPDATE statement
- `BuildSelectStatement(TableName, Fields, WhereClause, OrderBy, Limit)` - Build SELECT statement
- `BuildDeleteStatement(TableName, WhereClause)` - Build DELETE statement
- `ValidateSQLStatement(SQLStatement)` - Validate SQL statement security
- `FormatSQLStatement(SQLStatement)` - Format SQL statement

#### Batch Operations
- `ExecuteBatchStatements(Connection, Statements, bUseTransaction)` - Execute batch SQL statements

### UMySQLConnection Instance Methods

#### Basic Operations
- `Connect(Config)` - Connect to MySQL database
- `Disconnect()` - Disconnect
- `IsConnected()` - Check connection status
- `ExecuteQuery(Query)` - Execute SQL query
- `ExecuteStatement(Statement)` - Execute SQL statement
- `GetLastInsertId()` - Get last inserted ID
- `EscapeString(Input)` - Escape string
- `GetLastError()` - Get connection error information

#### Transaction Management
- `BeginTransaction()` - Begin transaction
- `CommitTransaction()` - Commit transaction
- `RollbackTransaction()` - Rollback transaction

#### CRUD Operations
- `InsertRow(TableName, FieldValues)` - Insert single row data
- `InsertRows(TableName, RowsData)` - Insert multiple rows data
- `UpdateRows(TableName, FieldValues, WhereClause)` - Update row data
- `DeleteRows(TableName, WhereClause)` - Delete row data
- `SelectRows(TableName, Fields, WhereClause, OrderBy, Limit)` - Query row data
- `SelectAllRows(TableName, WhereClause, OrderBy, Limit)` - Query row data (all fields)
- `SelectSingleRow(TableName, Fields, WhereClause)` - Query single row data
- `SelectSingleRowAll(TableName, WhereClause)` - Query single row data (all fields)
- `RowExists(TableName, WhereClause)` - Check if row exists
- `GetRowCount(TableName, WhereClause)` - Get row count

#### Table Management
- `CreateTable(TableName, ColumnDefinitions, TableOptions)` - Create table
- `DropTable(TableName, bIfExists)` - Drop table
- `TableExists(TableName)` - Check if table exists
- `TruncateTable(TableName)` - Truncate table data

## Performance Optimization Tips

1. **Use Connection Pool**: Avoid frequently creating and destroying connections
2. **Batch Operations**: Use transactions for multiple related operations
3. **Index Optimization**: Add indexes for frequently queried fields
4. **Query Optimization**: Only query needed fields, avoid SELECT *
5. **Asynchronous Operations**: Consider using asynchronous processing for time-consuming operations
6. **Use Quick CRUD Methods**: Prioritize using the quick methods provided by UMySQLBlueprintLibrary
7. **Enable Auto Escape**: Always enable the bAutoEscape parameter when handling user input
8. **Use Transactions Appropriately**: Use transactions to ensure data consistency for related multiple operations

## Security Considerations

1. **Prevent SQL Injection**: Always use parameterized queries or escape user input
2. **Minimize Permissions**: Only grant necessary permissions to database users
3. **Connection Encryption**: Enable SSL connections in production environments
4. **Password Security**: Don't hardcode passwords in code

## Troubleshooting

### Common Errors and Solutions

1. **"MySQL library initialization failed"**
   - Check if libmariadb.dll is correctly copied to the project's Binaries directory
   - Confirm all dependent DLL files exist

2. **"Failed to connect to database"**
   - Verify MySQL service is running
   - Check if connection parameters are correct
   - Confirm firewall settings allow connection
   - Verify user permissions

3. **"Compilation error"**
   - Ensure the project's Build.cs file includes the DataLinkMySQL dependency
   - Regenerate project files
   - Clean and recompile the project

4. **"Query result is empty"**
   - Check SQL statement syntax
   - Verify table and field names are correct
   - Confirm there is corresponding data in the database

### Debugging Tips

1. Enable verbose logging
2. Use MySQL Test Actor for feature testing
3. Enable query logging on the MySQL server side
4. Use database management tools to verify operation results

## Advanced Usage

### 1. Custom Connection Pool

```cpp
// Create connection pool manager
UCLASS(BlueprintType)
class YOURGAME_API UMySQLConnectionPool : public UObject
{
    GENERATED_BODY()
    
public:
    UMySQLConnectionPool();
    
    // Initialize connection pool
    UFUNCTION(BlueprintCallable, Category = "MySQL Pool")
    bool InitializePool(const FMySQLConnectionConfig& Config, int32 PoolSize = 5);
    
    // Get connection
    UFUNCTION(BlueprintCallable, Category = "MySQL Pool")
    UMySQLConnection* GetConnection();
    
    // Return connection
    UFUNCTION(BlueprintCallable, Category = "MySQL Pool")
    void ReturnConnection(UMySQLConnection* Connection);
    
    // Close connection pool
    UFUNCTION(BlueprintCallable, Category = "MySQL Pool")
    void ClosePool();
    
private:
    UPROPERTY()
    TArray<UMySQLConnection*> AvailableConnections;
    
    UPROPERTY()
    TArray<UMySQLConnection*> UsedConnections;
    
    FMySQLConnectionConfig PoolConfig;
    FCriticalSection ConnectionMutex;
};

// Implementation example
bool UMySQLConnectionPool::InitializePool(const FMySQLConnectionConfig& Config, int32 PoolSize)
{
    PoolConfig = Config;
    
    for (int32 i = 0; i < PoolSize; i++)
    {
        UMySQLConnection* Connection = UMySQLBlueprintLibrary::CreateMySQLConnection();
        if (Connection && Connection->Connect(Config))
        {
            AvailableConnections.Add(Connection);
        }
        else
        {
            UE_LOG(LogTemp, Error, TEXT("Connection pool initialization failed, connection %d creation failed"), i);
            return false;
        }
    }
    
    return true;
}

UMySQLConnection* UMySQLConnectionPool::GetConnection()
{
    FScopeLock Lock(&ConnectionMutex);
    
    if (AvailableConnections.Num() > 0)
    {
        UMySQLConnection* Connection = AvailableConnections.Pop();
        UsedConnections.Add(Connection);
        return Connection;
    }
    
    return nullptr;
}

void UMySQLConnectionPool::ReturnConnection(UMySQLConnection* Connection)
{
    FScopeLock Lock(&ConnectionMutex);
    
    if (UsedConnections.Contains(Connection))
    {
        UsedConnections.Remove(Connection);
        AvailableConnections.Add(Connection);
    }
}
```

### 2. Asynchronous Query Manager

```cpp
// Asynchronous query manager
UCLASS(BlueprintType)
class YOURGAME_API UMySQLAsyncManager : public UObject
{
    GENERATED_BODY()
    
public:
    DECLARE_DYNAMIC_MULTICAST_DELEGATE_TwoParams(FOnQueryCompleted, bool, bSuccess, const FMySQLQueryResult&, Result);
    
    UPROPERTY(BlueprintAssignable, Category = "MySQL Async")
    FOnQueryCompleted OnQueryCompleted;
    
    // Execute query asynchronously
    UFUNCTION(BlueprintCallable, Category = "MySQL Async")
    void ExecuteQueryAsync(UMySQLConnection* Connection, const FString& Query);
    
    // Execute batch operations asynchronously
    UFUNCTION(BlueprintCallable, Category = "MySQL Async")
    void ExecuteBatchAsync(UMySQLConnection* Connection, const TArray<FString>& Statements);
    
private:
    void OnAsyncQueryCompleted(bool bSuccess, const FMySQLQueryResult& Result);
};

// Implement asynchronous query
void UMySQLAsyncManager::ExecuteQueryAsync(UMySQLConnection* Connection, const FString& Query)
{
    // Execute query in background thread
    AsyncTask(ENamedThreads::AnyBackgroundThreadNormalTask, [this, Connection, Query]()
    {
        FMySQLQueryResult Result;
        
        if (Connection && Connection->IsConnected())
        {
            Result = Connection->ExecuteQuery(Query);
        }
        else
        {
            Result.bSuccess = false;
            Result.ErrorMessage = TEXT("Connection invalid or disconnected");
        }
        
        // Return to game thread to trigger callback
        AsyncTask(ENamedThreads::GameThread, [this, Result]()
        {
            OnAsyncQueryCompleted(Result.bSuccess, Result);
        });
    });
}

void UMySQLAsyncManager::OnAsyncQueryCompleted(bool bSuccess, const FMySQLQueryResult& Result)
{
    OnQueryCompleted.Broadcast(bSuccess, Result);
}
```

### 3. Data Cache System

```cpp
// Data cache manager
UCLASS(BlueprintType)
class YOURGAME_API UMySQLCacheManager : public UObject
{
    GENERATED_BODY()
    
public:
    // Cache query result
    UFUNCTION(BlueprintCallable, Category = "MySQL Cache")
    void CacheQueryResult(const FString& CacheKey, const FMySQLQueryResult& Result, float TTL = 300.0f);
    
    // Get cached result
    UFUNCTION(BlueprintCallable, Category = "MySQL Cache")
    bool GetCachedResult(const FString& CacheKey, FMySQLQueryResult& OutResult);
    
    // Clear cache
    UFUNCTION(BlueprintCallable, Category = "MySQL Cache")
    void ClearCache(const FString& CacheKey = TEXT(""));
    
    // Query with cache
    UFUNCTION(BlueprintCallable, Category = "MySQL Cache")
    FMySQLQueryResult QueryWithCache(UMySQLConnection* Connection, const FString& Query, const FString& CacheKey, float TTL = 300.0f);
    
private:
    USTRUCT()
    struct FCacheEntry
    {
        GENERATED_BODY()
        
        FMySQLQueryResult Result;
        float ExpirationTime;
        
        FCacheEntry()
        {
            ExpirationTime = 0.0f;
        }
    };
    
    TMap<FString, FCacheEntry> CacheMap;
    
    bool IsCacheValid(const FCacheEntry& Entry) const;
};

// Implement cached query
FMySQLQueryResult UMySQLCacheManager::QueryWithCache(UMySQLConnection* Connection, const FString& Query, const FString& CacheKey, float TTL)
{
    // Check cache first
    FMySQLQueryResult CachedResult;
    if (GetCachedResult(CacheKey, CachedResult))
    {
        UE_LOG(LogTemp, Log, TEXT("Returning query result from cache: %s"), *CacheKey);
        return CachedResult;
    }
    
    // Cache miss, execute query
    FMySQLQueryResult Result = Connection->ExecuteQuery(Query);
    
    // Cache result
    if (Result.bSuccess)
    {
        CacheQueryResult(CacheKey, Result, TTL);
    }
    
    return Result;
}
```

### 4. Data Model Mapping

```cpp
// Player data model
USTRUCT(BlueprintType)
struct YOURGAME_API FPlayerData
{
    GENERATED_BODY()
    
    UPROPERTY(BlueprintReadWrite, Category = "Player")
    int32 Id = 0;
    
    UPROPERTY(BlueprintReadWrite, Category = "Player")
    FString PlayerName;
    
    UPROPERTY(BlueprintReadWrite, Category = "Player")
    int32 Score = 0;
    
    UPROPERTY(BlueprintReadWrite, Category = "Player")
    float PlayTime = 0.0f;
    
    UPROPERTY(BlueprintReadWrite, Category = "Player")
    FDateTime LastLogin;
    
    // Create from query result
    static FPlayerData FromQueryResult(const FMySQLQueryResult& Result, int32 RowIndex = 0);
    
    // Convert to field map
    TMap<FString, FString> ToFieldMap() const;
};

// ORM-style data access layer
UCLASS(BlueprintType)
class YOURGAME_API UPlayerDataAccess : public UObject
{
    GENERATED_BODY()
    
public:
    UPlayerDataAccess();
    
    // Set database connection
    UFUNCTION(BlueprintCallable, Category = "Player Data")
    void SetConnection(UMySQLConnection* InConnection);
    
    // Get player by ID
    UFUNCTION(BlueprintCallable, Category = "Player Data")
    FPlayerData GetPlayerById(int32 PlayerId, bool& bSuccess);
    
    // Get player by name
    UFUNCTION(BlueprintCallable, Category = "Player Data")
    FPlayerData GetPlayerByName(const FString& PlayerName, bool& bSuccess);
    
    // Save player data
    UFUNCTION(BlueprintCallable, Category = "Player Data")
    bool SavePlayer(const FPlayerData& PlayerData);
    
    // Get leaderboard
    UFUNCTION(BlueprintCallable, Category = "Player Data")
    TArray<FPlayerData> GetLeaderboard(int32 Limit = 10);
    
    // Create new player
    UFUNCTION(BlueprintCallable, Category = "Player Data")
    FPlayerData CreatePlayer(const FString& PlayerName, bool& bSuccess);
    
private:
    UPROPERTY()
    UMySQLConnection* Connection;
    
    static const FString TableName;
};

// Implementation example
FPlayerData UPlayerDataAccess::GetPlayerById(int32 PlayerId, bool& bSuccess)
{
    FPlayerData PlayerData;
    bSuccess = false;
    
    if (!Connection || !Connection->IsConnected())
    {
        return PlayerData;
    }
    
    FMySQLQueryResult Result = UMySQLBlueprintLibrary::SelectRowByIdAll(
        Connection, TableName, TEXT("id"), FString::FromInt(PlayerId)
    );
    
    if (Result.bSuccess && Result.NumRows > 0)
    {
        PlayerData = FPlayerData::FromQueryResult(Result);
        bSuccess = true;
    }
    
    return PlayerData;
}
```

This plugin provides complete MySQL database operation functionality for UE5, which can meet most data storage needs in game development.