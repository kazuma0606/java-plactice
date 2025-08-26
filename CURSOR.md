# Cursor IDE 設定

このプロジェクト用のCursor IDE設定とショートカットです。

## プロジェクト設定

### Java開発環境
- Java 17使用
- Maven プロジェクト
- Spring Boot 3.2.0

### 推奨拡張機能
```json
{
  "recommendations": [
    "vscjava.vscode-java-pack",
    "vmware.vscode-spring-boot",
    "vscjava.vscode-spring-boot-dashboard",
    "redhat.java",
    "vscjava.vscode-maven"
  ]
}
```

## よく使うコマンド

### アプリケーション起動
```bash
mvn spring-boot:run
```

### ビルド
```bash
mvn clean compile
mvn clean package
```

### テスト実行
```bash
mvn test
```

## デバッグ設定

### launch.json
```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "java",
      "name": "Debug TodoApp",
      "request": "launch",
      "mainClass": "com.example.todoapp.TodoAppApplication",
      "projectName": "todo-app",
      "args": "",
      "envFile": "${workspaceFolder}/.env"
    }
  ]
}
```

## コード補完とAI機能

### Spring Boot特有の機能
- `@RestController`, `@Service`, `@Repository`の自動補完
- `@Autowired`による依存性注入のサポート
- Spring Boot設定ファイル（application.properties）の補完

### よく使うスニペット
```java
// REST Controller
@GetMapping
public ResponseEntity<List<Todo>> getAllTodos() {
    return ResponseEntity.ok(todoService.getAllTodos());
}

// Service Layer
@Service
public class TodoService {
    private final TodoRepository todoRepository;
    
    @Autowired
    public TodoService(TodoRepository todoRepository) {
        this.todoRepository = todoRepository;
    }
}
```

## API テスト

### REST Client拡張機能
`test.http` ファイルを作成してAPIテスト：

```http
### 全TODO取得
GET http://localhost:8090/api/todos

### TODO作成
POST http://localhost:8090/api/todos
Content-Type: application/json

{
  "title": "新しいタスク",
  "description": "説明文"
}

### TODO更新
PUT http://localhost:8090/api/todos/1
Content-Type: application/json

{
  "title": "更新されたタスク",
  "completed": true
}
```

## プロジェクト構造のナビゲーション

- `Ctrl+Shift+P` → "Java: Show Projects"
- `Ctrl+P` → ファイル名検索
- `F12` → 定義に移動
- `Shift+F12` → 参照を検索

## Spring Boot Dashboard

Spring Boot Dashboard拡張機能で：
- アプリケーションの起動/停止
- ログの確認
- アクティブプロファイルの管理

## よく使うファイルパス

- エンティティ: `src/main/java/com/example/todoapp/Todo.java`
- コントローラー: `src/main/java/com/example/todoapp/TodoController.java`
- サービス: `src/main/java/com/example/todoapp/TodoService.java`
- リポジトリ: `src/main/java/com/example/todoapp/TodoRepository.java`
- 設定: `src/main/resources/application.properties`