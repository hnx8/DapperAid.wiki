## `ExpressionHelper`

Expressionについてのヘルパーメソッドを提供します。
```csharp
public static class DapperAid.Helpers.ExpressionHelper

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `T` | CastTo(this `Expression` exp) | ExpressionのBoxingを展開し、指定された型に変換して返します。 | 
| `Object` | EvaluateValue(this `Expression` exp) | 式木が表している具体的な値を返します。 | 
| `IEnumerable<String>` | GetMemberNames(`Expression` expression) | 引数の式木で指定されている項目名を返します。 | 


## `InstanceCreator`

オブジェクトについての高速な生成メソッドを提供します。
```csharp
public static class DapperAid.Helpers.InstanceCreator

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `T` | Create(`Type` t) | 引数で指定された型のオブジェクトを生成します。 | 


## `MemberAccessor`

プロパティ（およびフィールド）についての高速なアクセッサーメソッドを提供します。
```csharp
public static class DapperAid.Helpers.MemberAccessor

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | GetStaticValue(`PropertyInfo` prop) | 引数で指定された静的プロパティの値を返します。 | 
| `Object` | GetStaticValue(`FieldInfo` field) | 引数で指定された静的フィールドの値を返します。 | 
| `Object` | GetValue(`Object` obj, `PropertyInfo` prop) | 引数で指定されたインスタンスプロパティの値を返します。 | 
| `Object` | GetValue(`Object` obj, `FieldInfo` field) | 引数で指定されたインスタンスフィールドの値を返します。 | 
| `void` | SetValue(`Object` obj, `PropertyInfo` prop, `Object` value) | 引数で指定されたインスタンスプロパティの値を設定します。 | 


## `TableInfo`

DapperAidでSQL生成に使用するテーブル情報のクラスです。
```csharp
public class DapperAid.Helpers.TableInfo

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `IReadOnlyList<Column>` | Columns | マッピング対象全カラム | 
| `String` | Name | SQL文で使用するテーブル名（識別子エスケープ済）、あるいはFrom句に指定する複数テーブル指定 | 
| `Column` | RetrieveInsertedIdColumn | 自動連番のカラム | 
| `SelectSqlAttribute` | SelectSqlInfo | SelectSQL生成内容カスタマイズ情報 | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Column` | GetColumn(`String` name) | 引数で指定されている名前のカラム情報を返します。 | 
| `IEnumerable<Column>` | GetColumns(`IEnumerable<String>` names) | 引数で指定されている名前のカラム情報を返します。 | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `TableInfo` | Create(`Type` tableType, `Func<String, String>` escapeMethod) | 指定された型のテーブル情報を生成します。 | 


