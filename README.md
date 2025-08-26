# TODO App

Spring Boot + SQLiteで作成されたシンプルなTODOアプリケーションです。

## 技術スタック

- **Java 17**
- **Spring Boot 3.2.0**
- **Spring Data JPA**
- **SQLite Database**
- **Maven**

## プロジェクト構成

```
src/main/java/com/example/todoapp/
├── TodoAppApplication.java     # メインアプリケーション
├── Todo.java                  # エンティティクラス
├── TodoRepository.java        # データアクセス層
├── TodoService.java          # ビジネスロジック層
└── TodoController.java       # REST APIコントローラー
```

## セットアップ

### 必要な環境
- Java 17以上
- Maven 3.6以上

### 起動方法
```bash
mvn spring-boot:run
```

アプリケーションは http://localhost:8090 で起動します。

## API エンドポイント

### 基本操作

| メソッド | URL | 説明 |
|---------|-----|------|
| GET | `/api/todos` | 全TODO取得 |
| GET | `/api/todos/{id}` | 特定TODO取得 |
| POST | `/api/todos` | TODO作成 |
| PUT | `/api/todos/{id}` | TODO更新 |
| DELETE | `/api/todos/{id}` | TODO削除 |

### クエリパラメーター

- `?completed=true/false` - 完了状態でフィルター
- `?search=keyword` - タイトルで検索

## API使用例

### TODO作成
```bash
curl -X POST http://localhost:8090/api/todos \
  -H "Content-Type: application/json" \
  -d '{"title":"買い物","description":"牛乳とパンを買う"}'
```

### 全TODO取得
```bash
curl http://localhost:8090/api/todos
```

### TODO更新
```bash
curl -X PUT http://localhost:8090/api/todos/1 \
  -H "Content-Type: application/json" \
  -d '{"title":"買い物完了","completed":true}'
```

### 完了済みTODO取得
```bash
curl "http://localhost:8090/api/todos?completed=true"
```

## データベース

SQLiteデータベース（`todos.db`）がプロジェクトルートに自動作成されます。

## 設定ファイル

`src/main/resources/application.properties` で以下を設定：
- データベース接続
- ポート番号（デフォルト: 8090）
- JPA/Hibernate設定

## Spring Boot の特徴

- **依存性注入（DI）**: `@Autowired`を使用してサービス層とリポジトリ層を注入
- **自動設定**: SQLiteとJPAの設定を最小限に
- **レイヤードアーキテクチャ**: Controller → Service → Repository の構成