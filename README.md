# DDLChengeOracleToPostgre
```mermaid
classDiagram
    direction TB

    %% Controller & Property
    class Controller {
        -LoadProperty property
        -DBManager dbManager
        -FileManager fileManager
        -DDLanalyzer analyzer
        -DDLConverter converter
        -DDLparser jparser
        -PostgreDDLCreater creater
        -PostgreDDLExecuter executer
        +main(String[] args)
        +runPipeline()
    }
    class LoadProperty {
        <<static>>
        +getProperty(String key)
    }

    %% Entities
    class FileEntityInterface {
        <<interface>>
        +String filePath
        +String fileName
        +String fileContent
    }
    class SqlFileEntity {
        +boolean isPreCheckMode
    }
    class AnalyzeResultEntity {
        +int ddlType
    }
    class ConventResultEntity {
        +String targetDialect
    }

    FileEntityInterface <|.. SqlFileEntity
    FileEntityInterface <|.. AnalyzeResultEntity
    FileEntityInterface <|.. ConventResultEntity

    %% Infrastructure / DB Access
    class DBManager {
        +open()
        +close()
    }
    class SQLManager {
        +buildAndExecute(FileEntityInterface entity, Map params)
    }
    class FileManager {
        +readDirectory(String dirPath) FileEntityInterface[]
        +writeEntity(FileEntityInterface entity)
    }

    %% Core Domain Logic (Pipeline)
    class DDLanalyzer {
        +analyze(FileEntityInterface entity) AnalyzeResultEntity
    }
    class DDLConverter {
        +convert(AnalyzeResultEntity entity) ConventResultEntity
    }
    class DDLparser {
        +parseSyntax(ConventResultEntity entity) boolean
    }
    class PostgreDDLCreater {
        +createSQLFile(ConventResultEntity entity) SqlFileEntity
    }
    class PostgreDDLExecuter {
        +executeDDL(SqlFileEntity entity)
        -exportToExcel(Map results)
    }

    %% Relationships
    Controller --> LoadProperty : 利用
    Controller --> DBManager : ライフサイクル管理
    Controller --> FileManager : I/Oキック
    Controller --> DDLanalyzer : 1. 解析
    Controller --> DDLConverter : 2. 変換
    Controller --> DDLparser : 3. 構文チェック
    Controller --> PostgreDDLCreater : 4. ファイル出力
    Controller --> PostgreDDLExecuter : 5. SQL実行・Excel出力

    SQLManager ..> FileEntityInterface : 引数依存
    FileManager ..> FileEntityInterface : 制御対象
    
    ```
