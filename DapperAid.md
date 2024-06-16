## `IDbConnectionExtensions`

Dapperを用いたDB操作をIDbConnectionの拡張メソッドとして提供します。
```csharp
public static class DapperAid.IDbConnectionExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `UInt64` | Count(this `IDbConnection` connection, `Expression<Func<T, Boolean>>` where = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルのレコード数を取得します。 | 
| `Task<UInt64>` | CountAsync(this `IDbConnection` connection, `Expression<Func<T, Boolean>>` where = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルのレコード数を非同期で取得します。 | 
| `Int32` | Delete(this `IDbConnection` connection, `T` data, `Nullable<Int32>` timeout = null) | 指定されたレコードを削除します。 | 
| `Int32` | Delete(this `IDbConnection` connection, `Expression<Func<T, Boolean>>` where) | 指定された条件にマッチするレコードを削除します。 | 
| `Int32` | Delete(this `IDbConnection` connection, `Expression<Func<T, Boolean>>` where, `Nullable<Int32>` timeout = null) | 指定された条件にマッチするレコードを削除します。 | 
| `Task<Int32>` | DeleteAsync(this `IDbConnection` connection, `Expression<Func<T, Boolean>>` where) | 指定された条件にマッチするレコードを非同期で削除します。 | 
| `Task<Int32>` | DeleteAsync(this `IDbConnection` connection, `Expression<Func<T, Boolean>>` where, `Nullable<Int32>` timeout = null) | 指定された条件にマッチするレコードを非同期で削除します。 | 
| `Task<Int32>` | DeleteAsync(this `IDbConnection` connection, `T` data, `Nullable<Int32>` timeout = null) | 指定されたレコードを非同期で削除します。 | 
| `QueryBuilder` | GetDapperAidQueryBuilder(this `IDbConnection` connection) | このDB接続（DB接続文字列）で利用するSQL生成QueryBuilderオブジェクトを取得します。 | 
| `Int32` | Insert(this `IDbConnection` connection, `Expression<Func<T>>` values) | 指定された値でレコードを挿入します。 | 
| `Int32` | Insert(this `IDbConnection` connection, `Expression<Func<T>>` values, `Nullable<Int32>` timeout = null) | 指定された値でレコードを挿入します。 | 
| `Int32` | Insert(this `IDbConnection` connection, `T` data, `Expression<Func<T, Object>>` targetColumns = null, `Nullable<Int32>` timeout = null) | 指定されたレコードを挿入します。 | 
| `Int32` | InsertAndRetrieveId(this `IDbConnection` connection, `T` data, `Expression<Func<T, Object>>` targetColumns = null, `Nullable<Int32>` timeout = null) | 指定されたレコードを挿入し、[InsertSQL(RetrieveInsertedId = true)]属性の自動連番カラムで採番されたIDを当該プロパティへセットします。 | 
| `Task<Int32>` | InsertAndRetrieveIdAsync(this `IDbConnection` connection, `T` data, `Expression<Func<T, Object>>` targetColumns = null, `Nullable<Int32>` timeout = null) | 指定されたレコードを非同期で挿入し、[InsertSQL(RetrieveInsertedId = true)]属性の自動連番カラムで採番されたIDを当該プロパティへセットします。 | 
| `Task<Int32>` | InsertAsync(this `IDbConnection` connection, `Expression<Func<T>>` values) | 指定された値でレコードを非同期で挿入します。 | 
| `Task<Int32>` | InsertAsync(this `IDbConnection` connection, `Expression<Func<T>>` values, `Nullable<Int32>` timeout = null) | 指定された値でレコードを非同期で挿入します。 | 
| `Task<Int32>` | InsertAsync(this `IDbConnection` connection, `T` data, `Expression<Func<T, Object>>` targetColumns = null, `Nullable<Int32>` timeout = null) | 指定されたレコードを非同期で挿入します。 | 
| `Int32` | InsertOrUpdate(this `IDbConnection` connection, `T` data, `Expression<Func<T, Object>>` insertTargetColumns = null, `Expression<Func<T, Object>>` updateTargetColumns = null, `Nullable<Int32>` timeout = null) | 指定されたレコードを挿入または更新します。(既存レコードはUPDATE／未存在ならINSERTを行います) | 
| `Task<Int32>` | InsertOrUpdateAsync(this `IDbConnection` connection, `T` data, `Expression<Func<T, Object>>` insertTargetColumns = null, `Expression<Func<T, Object>>` updateTargetColumns = null, `Nullable<Int32>` timeout = null) | 指定されたレコードを非同期で挿入または更新します。(既存レコードはUPDATE／未存在ならINSERTを行います) | 
| `Int32` | InsertOrUpdateRows(this `IDbConnection` connection, `IEnumerable<T>` records, `Expression<Func<T, Object>>` insertTargetColumns = null, `Expression<Func<T, Object>>` updateTargetColumns = null, `Nullable<Int32>` timeout = null) | 指定されたレコードを一括で挿入または更新します。(既存レコードはUPDATE／未存在ならINSERTを行います) | 
| `Task<Int32>` | InsertOrUpdateRowsAsync(this `IDbConnection` connection, `IEnumerable<T>` records, `Expression<Func<T, Object>>` insertTargetColumns = null, `Expression<Func<T, Object>>` updateTargetColumns = null, `Nullable<Int32>` timeout = null) | 指定されたレコードを非同期で一括挿入または更新します。(既存レコードはUPDATE／未存在ならINSERTを行います) | 
| `Int32` | InsertRows(this `IDbConnection` connection, `IEnumerable<T>` records, `Expression<Func<T, Object>>` targetColumns = null, `Nullable<Int32>` timeout = null) | 指定されたレコードを一括挿入します。 | 
| `Task<Int32>` | InsertRowsAsync(this `IDbConnection` connection, `IEnumerable<T>` records, `Expression<Func<T, Object>>` targetColumns = null, `Nullable<Int32>` timeout = null) | 指定されたレコードを非同期で一括挿入します。 | 
| `void` | MapDapperAid(`QueryBuilder` queryBuilderInstance, `String` connectionString) | 引数で指定されたSQL生成QueryBuilderオブジェクトを、特定のDB接続文字列をもつDBConnectionオブジェクトで使用するよう紐づけを行います。 | 
| `T` | Select(this `IDbConnection` connection, `Expression<Func<T>>` keyValues, `Expression<Func<T, Object>>` targetColumns = null, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたレコードを取得します。 | 
| `IReadOnlyList<T>` | Select(this `IDbConnection` connection, `Expression<Func<T, Boolean>>` where = null, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードのリストを取得します。 | 
| `IReadOnlyList<T>` | Select(this `IDbConnection` connection, `Expression<Func<T, Boolean>>` where, `Expression<Func<T, Object>>` targetColumns, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードのリストを取得します。 | 
| `IReadOnlyList<TColumns>` | Select(this `IDbConnection` connection, `Expression<Func<TFrom, Boolean>>` where = null, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードのリストを取得します。 | 
| `Task<T>` | SelectAsync(this `IDbConnection` connection, `Expression<Func<T>>` keyValues, `Expression<Func<T, Object>>` targetColumns = null, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたレコードを非同期で取得します。 | 
| `Task<IReadOnlyList<T>>` | SelectAsync(this `IDbConnection` connection, `Expression<Func<T, Boolean>>` where = null, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードのリストを非同期で取得します。 | 
| `Task<IReadOnlyList<T>>` | SelectAsync(this `IDbConnection` connection, `Expression<Func<T, Boolean>>` where, `Expression<Func<T, Object>>` targetColumns, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードのリストを非同期で取得します。 | 
| `Task<IReadOnlyList<TColumns>>` | SelectAsync(this `IDbConnection` connection, `Expression<Func<TFrom, Boolean>>` where = null, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードのリストを非同期で取得します。 | 
| `T` | SelectFirst(this `IDbConnection` connection, `Expression<Func<T, Boolean>>` where = null, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードを取得します。 | 
| `T` | SelectFirst(this `IDbConnection` connection, `Expression<Func<T, Boolean>>` where, `Expression<Func<T, Object>>` targetColumns, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードを取得します。 | 
| `TColumns` | SelectFirst(this `IDbConnection` connection, `Expression<Func<TFrom, Boolean>>` where = null, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードを取得します。 | 
| `Task<T>` | SelectFirstAsync(this `IDbConnection` connection, `Expression<Func<T, Boolean>>` where = null, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードを非同期で取得します。 | 
| `Task<T>` | SelectFirstAsync(this `IDbConnection` connection, `Expression<Func<T, Boolean>>` where, `Expression<Func<T, Object>>` targetColumns, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードを非同期で取得します。 | 
| `Task<TColumns>` | SelectFirstAsync(this `IDbConnection` connection, `Expression<Func<TFrom, Boolean>>` where = null, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードを非同期で取得します。 | 
| `T` | SelectFirstOrDefault(this `IDbConnection` connection, `Expression<Func<T, Boolean>>` where = null, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードを取得します。 | 
| `T` | SelectFirstOrDefault(this `IDbConnection` connection, `Expression<Func<T, Boolean>>` where, `Expression<Func<T, Object>>` targetColumns, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードを取得します。 | 
| `TColumns` | SelectFirstOrDefault(this `IDbConnection` connection, `Expression<Func<TFrom, Boolean>>` where = null, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードを取得します。 | 
| `Task<T>` | SelectFirstOrDefaultAsync(this `IDbConnection` connection, `Expression<Func<T, Boolean>>` where = null, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードを非同期で取得します。 | 
| `Task<T>` | SelectFirstOrDefaultAsync(this `IDbConnection` connection, `Expression<Func<T, Boolean>>` where, `Expression<Func<T, Object>>` targetColumns, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードを非同期で取得します。 | 
| `Task<TColumns>` | SelectFirstOrDefaultAsync(this `IDbConnection` connection, `Expression<Func<TFrom, Boolean>>` where = null, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードを非同期で取得します。 | 
| `void` | Truncate(this `IDbConnection` connection, `Nullable<Int32>` timeout = null) | 指定されたテーブルの全レコードを削除します。 | 
| `Task` | TruncateAsync(this `IDbConnection` connection, `Nullable<Int32>` timeout = null) | 指定されたテーブルの全レコードを非同期で削除します。 | 
| `Int32` | Update(this `IDbConnection` connection, `Expression<Func<T>>` values, `Expression<Func<T, Boolean>>` where, `Nullable<Int32>` timeout = null) | 指定された条件にマッチするレコードについて、指定されたカラムの値を更新します。 | 
| `Int32` | Update(this `IDbConnection` connection, `T` data, `Expression<Func<T, Object>>` targetColumns = null, `Nullable<Int32>` timeout = null) | 指定されたレコードを更新します。 | 
| `Task<Int32>` | UpdateAsync(this `IDbConnection` connection, `Expression<Func<T>>` values, `Expression<Func<T, Boolean>>` where, `Nullable<Int32>` timeout = null) | 指定された条件にマッチするレコードについて、指定されたカラムの値を非同期で更新します。 | 
| `Task<Int32>` | UpdateAsync(this `IDbConnection` connection, `T` data, `Expression<Func<T, Object>>` targetColumns = null, `Nullable<Int32>` timeout = null) | 指定されたレコードを非同期で更新します。 | 
| `void` | UseDapperAid(this `IDbConnection` connection, `QueryBuilder` queryBuilderInstance) | このDB接続（DB接続文字列）でDapperAidを利用する際のSQL生成QueryBuilderオブジェクトを指定します。 | 


## `IDbTransactionExtensions`

Dapperを用いたDB操作をIDbTransactionの拡張メソッドとして提供します。
```csharp
public static class DapperAid.IDbTransactionExtensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `UInt64` | Count(this `IDbTransaction` transaction, `Expression<Func<T, Boolean>>` where = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルのレコード数を取得します。 | 
| `Task<UInt64>` | CountAsync(this `IDbTransaction` transaction, `Expression<Func<T, Boolean>>` where = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルのレコード数を非同期で取得します。 | 
| `Int32` | Delete(this `IDbTransaction` transaction, `Expression<Func<T, Boolean>>` where) | 指定された条件にマッチするレコードを削除します。 | 
| `Int32` | Delete(this `IDbTransaction` transaction, `Expression<Func<T, Boolean>>` where, `Nullable<Int32>` timeout = null) | 指定された条件にマッチするレコードを削除します。 | 
| `Int32` | Delete(this `IDbTransaction` transaction, `T` data, `Nullable<Int32>` timeout = null) | 指定されたレコードを削除します。 | 
| `Task<Int32>` | DeleteAsync(this `IDbTransaction` transaction, `Expression<Func<T, Boolean>>` where) | 指定された条件にマッチするレコードを非同期で削除します。 | 
| `Task<Int32>` | DeleteAsync(this `IDbTransaction` transaction, `Expression<Func<T, Boolean>>` where, `Nullable<Int32>` timeout = null) | 指定された条件にマッチするレコードを非同期で削除します。 | 
| `Task<Int32>` | DeleteAsync(this `IDbTransaction` transaction, `T` data, `Nullable<Int32>` timeout = null) | 指定されたレコードを非同期で削除します。 | 
| `Int32` | Insert(this `IDbTransaction` transaction, `Expression<Func<T>>` values) | 指定された値でレコードを挿入します。 | 
| `Int32` | Insert(this `IDbTransaction` transaction, `Expression<Func<T>>` values, `Nullable<Int32>` timeout = null) | 指定された値でレコードを挿入します。 | 
| `Int32` | Insert(this `IDbTransaction` transaction, `T` data, `Expression<Func<T, Object>>` targetColumns = null, `Nullable<Int32>` timeout = null) | 指定されたレコードを挿入します。 | 
| `Int32` | InsertAndRetrieveId(this `IDbTransaction` transaction, `T` data, `Expression<Func<T, Object>>` targetColumns = null, `Nullable<Int32>` timeout = null) | 指定されたレコードを挿入し、[InsertSQL(RetrieveInsertedId = true)]属性の自動連番カラムで採番されたIDを当該プロパティへセットします。 | 
| `Task<Int32>` | InsertAndRetrieveIdAsync(this `IDbTransaction` transaction, `T` data, `Expression<Func<T, Object>>` targetColumns = null, `Nullable<Int32>` timeout = null) | 指定されたレコードを非同期で挿入し、[InsertSQL(RetrieveInsertedId = true)]属性の自動連番カラムで採番されたIDを当該プロパティへセットします。 | 
| `Task<Int32>` | InsertAsync(this `IDbTransaction` transaction, `Expression<Func<T>>` values) | 指定された値でレコードを非同期で挿入します。 | 
| `Task<Int32>` | InsertAsync(this `IDbTransaction` transaction, `Expression<Func<T>>` values, `Nullable<Int32>` timeout = null) | 指定された値でレコードを非同期で挿入します。 | 
| `Task<Int32>` | InsertAsync(this `IDbTransaction` transaction, `T` data, `Expression<Func<T, Object>>` targetColumns = null, `Nullable<Int32>` timeout = null) | 指定されたレコードを非同期で挿入します。 | 
| `Int32` | InsertOrUpdate(this `IDbTransaction` transaction, `T` data, `Expression<Func<T, Object>>` insertTargetColumns = null, `Expression<Func<T, Object>>` updateTargetColumns = null, `Nullable<Int32>` timeout = null) | 指定されたレコードを挿入または更新します。(既存レコードはUPDATE／未存在ならINSERTを行います) | 
| `Task<Int32>` | InsertOrUpdateAsync(this `IDbTransaction` transaction, `T` data, `Expression<Func<T, Object>>` insertTargetColumns = null, `Expression<Func<T, Object>>` updateTargetColumns = null, `Nullable<Int32>` timeout = null) | 指定されたレコードを非同期で挿入または更新します。(既存レコードはUPDATE／未存在ならINSERTを行います) | 
| `Int32` | InsertOrUpdateRows(this `IDbTransaction` transaction, `IEnumerable<T>` records, `Expression<Func<T, Object>>` insertTargetColumns = null, `Expression<Func<T, Object>>` updateTargetColumns = null, `Nullable<Int32>` timeout = null) | 指定されたレコードを一括で挿入または更新します。(既存レコードはUPDATE／未存在ならINSERTを行います) | 
| `Task<Int32>` | InsertOrUpdateRowsAsync(this `IDbTransaction` transaction, `IEnumerable<T>` records, `Expression<Func<T, Object>>` insertTargetColumns = null, `Expression<Func<T, Object>>` updateTargetColumns = null, `Nullable<Int32>` timeout = null) | 指定されたレコードを非同期で一括挿入または更新します。(既存レコードはUPDATE／未存在ならINSERTを行います) | 
| `Int32` | InsertRows(this `IDbTransaction` transaction, `IEnumerable<T>` records, `Expression<Func<T, Object>>` targetColumns = null, `Nullable<Int32>` timeout = null) | 指定されたレコードを一括挿入します。 | 
| `Task<Int32>` | InsertRowsAsync(this `IDbTransaction` transaction, `IEnumerable<T>` records, `Expression<Func<T, Object>>` targetColumns = null, `Nullable<Int32>` timeout = null) | 指定されたレコードを非同期で一括挿入します。 | 
| `T` | Select(this `IDbTransaction` transaction, `Expression<Func<T>>` keyValues, `Expression<Func<T, Object>>` targetColumns = null, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたレコードを取得します。 | 
| `IReadOnlyList<T>` | Select(this `IDbTransaction` transaction, `Expression<Func<T, Boolean>>` where = null, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードのリストを取得します。 | 
| `IReadOnlyList<T>` | Select(this `IDbTransaction` transaction, `Expression<Func<T, Boolean>>` where, `Expression<Func<T, Object>>` targetColumns, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードのリストを取得します。 | 
| `IReadOnlyList<TColumns>` | Select(this `IDbTransaction` transaction, `Expression<Func<TFrom, Boolean>>` where = null, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードのリストを取得します。 | 
| `Task<T>` | SelectAsync(this `IDbTransaction` transaction, `Expression<Func<T>>` keyValues, `Expression<Func<T, Object>>` targetColumns = null, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたレコードを非同期で取得します。 | 
| `Task<IReadOnlyList<T>>` | SelectAsync(this `IDbTransaction` transaction, `Expression<Func<T, Boolean>>` where = null, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードのリストを非同期で取得します。 | 
| `Task<IReadOnlyList<T>>` | SelectAsync(this `IDbTransaction` transaction, `Expression<Func<T, Boolean>>` where, `Expression<Func<T, Object>>` targetColumns, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードのリストを非同期で取得します。 | 
| `Task<IReadOnlyList<TColumns>>` | SelectAsync(this `IDbTransaction` transaction, `Expression<Func<TFrom, Boolean>>` where = null, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードのリストを非同期で取得します。 | 
| `T` | SelectFirst(this `IDbTransaction` transaction, `Expression<Func<T, Boolean>>` where = null, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードを取得します。 | 
| `T` | SelectFirst(this `IDbTransaction` transaction, `Expression<Func<T, Boolean>>` where, `Expression<Func<T, Object>>` targetColumns, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードを取得します。 | 
| `TColumns` | SelectFirst(this `IDbTransaction` transaction, `Expression<Func<TFrom, Boolean>>` where = null, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードを取得します。 | 
| `Task<T>` | SelectFirstAsync(this `IDbTransaction` transaction, `Expression<Func<T, Boolean>>` where = null, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードを非同期で取得します。 | 
| `Task<T>` | SelectFirstAsync(this `IDbTransaction` transaction, `Expression<Func<T, Boolean>>` where, `Expression<Func<T, Object>>` targetColumns, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードを非同期で取得します。 | 
| `Task<TColumns>` | SelectFirstAsync(this `IDbTransaction` transaction, `Expression<Func<TFrom, Boolean>>` where = null, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードを非同期で取得します。 | 
| `T` | SelectFirstOrDefault(this `IDbTransaction` transaction, `Expression<Func<T, Boolean>>` where = null, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードを取得します。 | 
| `T` | SelectFirstOrDefault(this `IDbTransaction` transaction, `Expression<Func<T, Boolean>>` where, `Expression<Func<T, Object>>` targetColumns, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードを取得します。 | 
| `TColumns` | SelectFirstOrDefault(this `IDbTransaction` transaction, `Expression<Func<TFrom, Boolean>>` where = null, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードを取得します。 | 
| `Task<T>` | SelectFirstOrDefaultAsync(this `IDbTransaction` transaction, `Expression<Func<T, Boolean>>` where = null, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードを非同期で取得します。 | 
| `Task<T>` | SelectFirstOrDefaultAsync(this `IDbTransaction` transaction, `Expression<Func<T, Boolean>>` where, `Expression<Func<T, Object>>` targetColumns, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードを非同期で取得します。 | 
| `Task<TColumns>` | SelectFirstOrDefaultAsync(this `IDbTransaction` transaction, `Expression<Func<TFrom, Boolean>>` where = null, `String` otherClauses = null, `Nullable<Int32>` timeout = null) | 指定されたテーブルからレコードを非同期で取得します。 | 
| `void` | Truncate(this `IDbTransaction` transaction, `Nullable<Int32>` timeout = null) | 指定されたテーブルの全レコードを削除します。 | 
| `Task` | TruncateAsync(this `IDbTransaction` transaction, `Nullable<Int32>` timeout = null) | 指定されたテーブルの全レコードを非同期で削除します。 | 
| `Int32` | Update(this `IDbTransaction` transaction, `Expression<Func<T>>` values, `Expression<Func<T, Boolean>>` where, `Nullable<Int32>` timeout = null) | 指定された条件にマッチするレコードについて、指定されたカラムの値を更新します。 | 
| `Int32` | Update(this `IDbTransaction` transaction, `T` data, `Expression<Func<T, Object>>` targetColumns = null, `Nullable<Int32>` timeout = null) | 指定されたレコードを更新します。 | 
| `Task<Int32>` | UpdateAsync(this `IDbTransaction` transaction, `Expression<Func<T>>` values, `Expression<Func<T, Boolean>>` where, `Nullable<Int32>` timeout = null) | 指定された条件にマッチするレコードについて、指定されたカラムの値を非同期で更新します。 | 
| `Task<Int32>` | UpdateAsync(this `IDbTransaction` transaction, `T` data, `Expression<Func<T, Object>>` targetColumns = null, `Nullable<Int32>` timeout = null) | 指定されたレコードを非同期で更新します。 | 


## `QueryBuilder`

Dapperで実行するSQL/パラメータを組み立てるクラスです。  DBMSに応じたサブクラスによりオーバーライドされます。
```csharp
public abstract class DapperAid.QueryBuilder

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `Dictionary<Type, Func<Object, String>>` | _literalConverters | 型の値をSQLリテラル値表記へと変換する処理の対応付けDictionary | 


Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | FalseLiteral | Falseを表すSQLリテラル表記です。 | 
| `Int32` | MultiInsertRowsPerQuery | 一括Insert/Upsert用SQLを生成する際の、SQLクエリ１回での挿入行数の上限です。既定値は1000です。 | 
| `Char` | ParameterMarker | バインドパラメータの頭に付加する文字です。 | 
| `Boolean` | SupportsUpsert | DBMSがUpsert(MERGE)に対応していればtrue/未対応ならfalseを設定します。既定値はtrueです。 | 
| `String` | TrueLiteral | TRUEを表すSQLリテラル表記です。 | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | AddParameter(`DynamicParameters` parameters, `String` proposedName, `Object` value) | パラメータをバインドします。 | 
| `void` | AddSqlLiteralConverter(`Func<T, String>` convertMethod) | 引数で指定された型の値について、SQLリテラル値表記への変換処理を設定します。 | 
| `String` | BuildCount() | 指定された型のテーブルに対するSELECT Count(*) SQLを生成します。 | 
| `String` | BuildDelete() | 指定された型のテーブルに対するDELETE SQLを生成します。 | 
| `String` | BuildInsert(`LambdaExpression` targetColumns = null) | 指定された型のテーブルに対するINSERT SQLを生成します。 | 
| `String` | BuildInsert(`DynamicParameters` parameters, `Expression<Func<T>>` values) | 指定された型のテーブルに対するINSERT SQLを生成します。パラメータバインドも行います。 | 
| `String` | BuildInsertAndRetrieveId(`Expression<Func<T, Object>>` targetColumns) | 指定された型のテーブルにレコードを挿入し、[InsertSQL(RetrieveInsertedId = true)]属性の自動連番カラムで採番されたIDを当該プロパティへセットするSQLを生成します。 | 
| `IEnumerable<String>` | BuildMultiInsert(`IEnumerable<T>` records, `Expression<Func<T, Object>>` targetColumns = null) | 一括Insert用SQLを生成します。 | 
| `IEnumerable<String>` | BuildMultiUpsert(`IEnumerable<T>` records, `Expression<Func<T, Object>>` insertTargetColumns = null, `Expression<Func<T, Object>>` updateTargetColumns = null) | 一括Upsert用SQLを生成します。(既存レコードはUPDATE／未存在ならINSERTを行います) | 
| `IEnumerable<String>` | BuildMultiUpsertUsingClause(`IEnumerable<T>` records, `IReadOnlyList<Column>` columns) | 一括Upsert(merge)のusing句を生成します。 | 
| `String` | BuildSelect(`Expression<Func<T, Object>>` targetColumns = null) | 指定された型のテーブルに対するSELECT SQLを生成します。  targetColumns省略時は該当テーブルのマッピング対象列すべて、指定時は匿名型で定義された列のみを取得します。 | 
| `String` | BuildSelect() | TFromで指定された型のテーブルからTColumn型の各列を取得するSELECT SQLを生成します。 | 
| `String` | BuildSelectOrderByEtc(`Expression<Func<T, Object>>` targetColumns = null, `String` otherClauses = null) | 指定された型のテーブルに対するSELECT SQLの末尾（group by, order by等)を生成します。 | 
| `String` | BuildSelectOrderByEtc(`String` otherClauses = null) | 指定された型のテーブルに対するSELECT SQLの末尾（group by, order by等)を生成します。 | 
| `String` | BuildTruncate() | 指定された型のテーブルに対するTRUNCATE SQLを生成します。 | 
| `String` | BuildUpdate(`LambdaExpression` targetColumns = null) | 指定された型のテーブルに対するUPDATE SQLを生成します。  targetColumns省略時は該当テーブルのUpdate対象列すべて(ただしKey項目は除く)、指定時は対象列のみを値更新対象とします。 | 
| `String` | BuildUpdate(`DynamicParameters` parameters, `Expression<Func<T>>` values) | 指定された型のテーブルに対するUPDATE SQLを生成します。パラメータバインドも行います。 | 
| `String` | BuildUpsert(`Expression<Func<T, Object>>` insertTargetColumns = null, `Expression<Func<T, Object>>` updateTargetColumns = null) | 指定された型のテーブルに対するUPSERT SQLを生成します。(既存レコードはUPDATE／未存在ならINSERTを行います) | 
| `String` | BuildUpsertCond(`Expression<Func<T, Object>>` insertTargetColumns, `Expression<Func<T, Object>>` updateTargetColumns) | Upsert用SQL内の条件部分設定内容を生成します。 | 
| `String` | BuildUpsertUpdateClause(`String` beginning, `String` columnValueTemplate, `Expression<Func<T, Object>>` updateTargetColumns) | Upsert用SQL内のupdate句設定内容を生成します。 | 
| `String` | BuildUpsertUsingClause(`IReadOnlyList<Column>` columns) | Upsert(merge)のusing句を生成します。 | 
| `String` | BuildWhere(`T` data, `Func<Column, Boolean>` columnWhere) | 指定された条件のカラムによるWhere句を生成します。 | 
| `String` | BuildWhere(`DynamicParameters` parameters, `Expression<Func<T>>` keyValues) | 指定された項目を条件としたWhere条件SQLを生成します。パラメータバインドも行います。 | 
| `String` | BuildWhere(`DynamicParameters` parameters, `Expression<Func<T, Boolean>>` where) | 引数で指定された条件式ラムダに基づきWhere条件SQLを生成します。  where条件値のパラメータバインドも行います。 | 
| `String` | BuildWhereIn(`DynamicParameters` parameters, `Column` column, `Boolean` opIsNot, `Object` values) | Where条件のIn条件式「[カラム] in [バインド値]」を組み立てます。 | 
| `String` | EscapeIdentifier(`String` identifier) | SQL識別子（テーブル名/カラム名等）をDBMSに応じたルールでエスケープします。 | 
| `String` | GetInsertedIdReturningSql(`Column` column) | 採番された自動連番値を返すSQL句を返します。 | 
| `TableInfo` | GetTableInfo() | 指定された型のテーブル情報を取得します。 | 
| `TableInfo` | GetTableInfo(`Type` tableType) | 指定された型のテーブル情報を取得します。 | 
| `Boolean` | IsNull(`Object` value) | 引数の値がnullに相当する値であればtrueを返します。 | 
| `void` | MapDbConnectionString(`String` connectionString) | このQueryBuilderオブジェクトを、指定されたDB接続文字列のDbConnectionオブジェクトで使用するよう紐づけます。 | 
| `String` | ToSqlLiteral(`Object` value) | 引数で指定された値をSQLリテラル値表記へと変換します。 | 
| `String` | ToSqlLiteral(`String` value) | 引数で指定された値をSQLリテラル値表記へと変換します。 | 
| `String` | ToSqlLiteral(`DateTime` value) | 引数で指定された値をSQLリテラル値表記へと変換します。 | 
| `String` | ToSqlLiteral(`Byte[]` value) | 引数で指定された値をSQLリテラル値表記へと変換します。 | 
| `String` | TryBindSqlExpr(`DynamicParameters` parameters, `Column` column, `Expression` expression, `Boolean` opIsNot) | バインド値がDapperAid固有のSQL条件式記述用メソッドで値指定している場合は、  SQL条件式生成メソッドを呼び出してパラメータバインド・SQL組み立てを行います。 | 


Static Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `QueryBuilder` | DefaultInstance | DapperAidの拡張メソッドで使用する既定のQueryBuilderオブジェクトです。 | 


## `QueryRunner`

Dapperを用いたDB操作を実行するクラスです。
```csharp
public class DapperAid.QueryRunner

```

Fields

| Type | Name | Summary | 
| --- | --- | --- | 
| `QueryBuilder` | Builder | Dapper実行SQL/パラメータを組み立てるオブジェクト | 
| `IDbConnection` | Connection | DB接続 | 
| `Nullable<Int32>` | Timeout | タイムアウト時間 | 
| `IDbTransaction` | Transaction | DBトランザクション | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `UInt64` | Count(`Expression<Func<T, Boolean>>` where = null) | 指定されたテーブルのレコード数を取得します。 | 
| `Task<UInt64>` | CountAsync(`Expression<Func<T, Boolean>>` where = null) | 指定されたテーブルのレコード数を非同期で取得します。 | 
| `Int32` | Delete(`Expression<Func<T, Boolean>>` where = null) | 指定された条件にマッチするレコードを削除します。 | 
| `Int32` | Delete(`T` data) | 指定されたレコードを削除します。 | 
| `Task<Int32>` | DeleteAsync(`Expression<Func<T, Boolean>>` where = null) | 指定された条件にマッチするレコードを非同期で削除します。 | 
| `Task<Int32>` | DeleteAsync(`T` data) | 指定されたレコードを非同期で削除します。 | 
| `Int32` | Insert(`Expression<Func<T>>` values) | 指定された値でレコードを挿入します。 | 
| `Int32` | Insert(`T` data, `Expression<Func<T, Object>>` targetColumns = null) | 指定されたレコードを挿入します。 | 
| `Int32` | InsertAndRetrieveId(`T` data, `Expression<Func<T, Object>>` targetColumns = null) | 指定されたレコードを挿入し、[InsertSQL(RetrieveInsertedId = true)]属性の自動連番カラムで採番されたIDを当該プロパティへセットします。 | 
| `Task<Int32>` | InsertAndRetrieveIdAsync(`T` data, `Expression<Func<T, Object>>` targetColumns = null) | 指定されたレコードを非同期で挿入し、[InsertSQL(RetrieveInsertedId = true)]属性の自動連番カラムで採番されたIDを当該プロパティへセットします。 | 
| `Task<Int32>` | InsertAsync(`Expression<Func<T>>` values) | 指定された値でレコードを非同期で挿入します。 | 
| `Task<Int32>` | InsertAsync(`T` data, `Expression<Func<T, Object>>` targetColumns = null) | 指定されたレコードを非同期で挿入します。 | 
| `Int32` | InsertOrUpdate(`T` data, `Expression<Func<T, Object>>` insertTargetColumns = null, `Expression<Func<T, Object>>` updateTargetColumns = null) | 指定されたレコードを挿入または更新します。(既存レコードはUPDATE／未存在ならINSERTを行います) | 
| `Task<Int32>` | InsertOrUpdateAsync(`T` data, `Expression<Func<T, Object>>` insertTargetColumns = null, `Expression<Func<T, Object>>` updateTargetColumns = null) | 指定されたレコードを非同期で挿入または更新します。(既存レコードはUPDATE／未存在ならINSERTを行います) | 
| `Int32` | InsertOrUpdateRows(`IEnumerable<T>` records, `Expression<Func<T, Object>>` insertTargetColumns = null, `Expression<Func<T, Object>>` updateTargetColumns = null) | 指定されたレコードを一括挿入または更新します。(既存レコードはUPDATE／未存在ならINSERTを行います) | 
| `Task<Int32>` | InsertOrUpdateRowsAsync(`IEnumerable<T>` records, `Expression<Func<T, Object>>` insertTargetColumns = null, `Expression<Func<T, Object>>` updateTargetColumns = null) | 指定されたレコードを非同期で一括挿入または更新します。(既存レコードはUPDATE／未存在ならINSERTを行います) | 
| `Int32` | InsertRows(`IEnumerable<T>` records, `Expression<Func<T, Object>>` targetColumns = null) | 指定されたレコードを一括挿入します。 | 
| `Task<Int32>` | InsertRowsAsync(`IEnumerable<T>` records, `Expression<Func<T, Object>>` targetColumns = null) | 指定されたレコードを非同期で一括挿入します。 | 
| `T` | Select(`Expression<Func<T>>` keyValues, `Expression<Func<T, Object>>` targetColumns = null, `String` otherClauses = null) | 指定されたレコードを取得します。 | 
| `IReadOnlyList<T>` | Select(`Expression<Func<T, Boolean>>` where = null, `Expression<Func<T, Object>>` targetColumns = null, `String` otherClauses = null) | 指定されたテーブルからレコードのリストを取得します。 | 
| `IReadOnlyList<TColumns>` | Select(`Expression<Func<TFrom, Boolean>>` where = null, `String` otherClauses = null) | 指定されたテーブルからレコードのリストを取得します。 | 
| `Task<T>` | SelectAsync(`Expression<Func<T>>` keyValues, `Expression<Func<T, Object>>` targetColumns = null, `String` otherClauses = null) | 指定されたレコードを非同期で取得します。 | 
| `Task<IReadOnlyList<T>>` | SelectAsync(`Expression<Func<T, Boolean>>` where = null, `Expression<Func<T, Object>>` targetColumns = null, `String` otherClauses = null) | 指定されたテーブルからレコードのリストを非同期で取得します。 | 
| `Task<IReadOnlyList<TColumns>>` | SelectAsync(`Expression<Func<TFrom, Boolean>>` where = null, `String` otherClauses = null) | 指定されたテーブルからレコードのリストを非同期で取得します。 | 
| `T` | SelectFirst(`Expression<Func<T, Boolean>>` where = null, `Expression<Func<T, Object>>` targetColumns = null, `String` otherClauses = null) | 指定されたテーブルからレコードを取得します。 | 
| `TColumns` | SelectFirst(`Expression<Func<TFrom, Boolean>>` where = null, `String` otherClauses = null) | 指定されたテーブルからレコードを取得します。 | 
| `Task<T>` | SelectFirstAsync(`Expression<Func<T, Boolean>>` where = null, `Expression<Func<T, Object>>` targetColumns = null, `String` otherClauses = null) | 指定されたテーブルからレコードを非同期で取得します。 | 
| `Task<TColumns>` | SelectFirstAsync(`Expression<Func<TFrom, Boolean>>` where = null, `String` otherClauses = null) | 指定されたテーブルからレコードを非同期で取得します。 | 
| `T` | SelectFirstOrDefault(`Expression<Func<T, Boolean>>` where = null, `Expression<Func<T, Object>>` targetColumns = null, `String` otherClauses = null) | 指定されたテーブルからレコードを取得します。 | 
| `TColumns` | SelectFirstOrDefault(`Expression<Func<TFrom, Boolean>>` where = null, `String` otherClauses = null) | 指定されたテーブルからレコードを取得します。 | 
| `Task<T>` | SelectFirstOrDefaultAsync(`Expression<Func<T, Boolean>>` where = null, `Expression<Func<T, Object>>` targetColumns = null, `String` otherClauses = null) | 指定されたテーブルからレコードを非同期で取得します。 | 
| `Task<TColumns>` | SelectFirstOrDefaultAsync(`Expression<Func<TFrom, Boolean>>` where = null, `String` otherClauses = null) | 指定されたテーブルからレコードを非同期で取得します。 | 
| `void` | Truncate() | 指定されたテーブルの全レコードを削除します。 | 
| `Task` | TruncateAsync() | 指定されたテーブルの全レコードを非同期で削除します。 | 
| `Int32` | Update(`Expression<Func<T>>` values, `Expression<Func<T, Boolean>>` where) | 指定された条件にマッチするレコードについて、指定されたカラムの値を更新します。 | 
| `Int32` | Update(`T` data, `Expression<Func<T, Object>>` targetColumns = null) | 指定されたレコードを更新します。 | 
| `Task<Int32>` | UpdateAsync(`Expression<Func<T>>` values, `Expression<Func<T, Boolean>>` where) | 指定された条件にマッチするレコードについて、指定されたカラムの値を非同期で更新します。 | 
| `Task<Int32>` | UpdateAsync(`T` data, `Expression<Func<T, Object>>` targetColumns = null) | 指定されたレコードを非同期で更新します。 | 
| `Int32` | UpdateOrInsertOnebyone(`IEnumerable<T>` records, `Expression<Func<T, Object>>` insertTargetColumns = null, `Expression<Func<T, Object>>` updateTargetColumns = null) | Upsert未対応DBMS向けに、指定されたレコードを１件ずつ挿入または更新します（既存レコードのUPDATEを試み、未存在だった場合にはINSERTを行います） | 
| `Task<Int32>` | UpdateOrInsertOnebyoneAsync(`IEnumerable<T>` records, `Expression<Func<T, Object>>` insertTargetColumns = null, `Expression<Func<T, Object>>` updateTargetColumns = null) | Upsert未対応DBMS向けに、指定されたレコードを非同期で１件ずつ挿入または更新します（既存レコードのUPDATEを試み、未存在だった場合にはINSERTを行います） | 


## `SqlExpr`

DapperAidのSQL条件式記述用メソッド定義です。
```csharp
public class DapperAid.SqlExpr
    : ISqlExpr

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | BuildSql(`String` methodName, `ReadOnlyCollection<Expression>` arguments, `QueryBuilder` builder, `DynamicParameters` parameters, `Column` column, `Boolean` opIsNot) | ※QueryBuilderからの呼び出し用：式木として記述されているメソッド・引数にもとづき、SQL条件式を生成しパラメータをバインドします | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `T` | Between(`T` value1, `T` value2) | Where条件式の式木（ラムダ）で値として用いた場合、引数で指定された２つの値によりBETWEEN条件式が生成されます。  <example>  使用例：<c>con.Select&lt;T_USER&gt;(t =&gt; t.Col1 == ToSql.Between(val1, val2)); </c>→SQLは「where "Col1" between @P0 and @P01」などとなります。  </example> | 
| `Boolean` | Eval(`String` sqlExpression) | Where条件式の式木（ラムダ）で条件式として用いた場合、引数で指定されたSQL条件式文字列がそのままWhere条件に追加されます。  <example>  使用例：<c>con.Select&lt;T_USER&gt;(t =&gt; Eval("rowid=xxx")); </c>→SQLは「where rowid=xxx」などとなります。  </example> | 
| `Boolean` | Eval(`String` sqlExpression, `Object[]` bindvalueAndSubsequentsqlAsAlternately) | Where条件式の式木（ラムダ）で条件式として用いた場合、引数で指定されたSQL文字列およびバインド値がWhere条件として追加されます。  <example>  使用例：<c>con.Select&lt;T_USER&gt;(t =&gt; Eval("id=", idText, "AND pw=CRYPT(", pwText, ", pw)")); </c><para>→SQLは「where id= @P01 AND pw=CRYPT( @P02 , pw)」などとなり、変数idText,pwTextの保持値がパラメータバインドされます。</para></example> | 
| `T` | Eval(`String` sqlExpression, `Object[]` bindvalueAndSubsequentsqlAsAlternately) | Where条件式の式木（ラムダ）で条件式として用いた場合、引数で指定されたSQL文字列およびバインド値がWhere条件として追加されます。  <example>  使用例：<c>con.Select&lt;T_USER&gt;(t =&gt; Eval("id=", idText, "AND pw=CRYPT(", pwText, ", pw)")); </c><para>→SQLは「where id= @P01 AND pw=CRYPT( @P02 , pw)」などとなり、変数idText,pwTextの保持値がパラメータバインドされます。</para></example> | 
| `T` | In(`ICollection<T>` values) | Where条件式の式木（ラムダ）で値として用いた場合、引数で指定された値によりSQLのIN条件式が生成されます。  <example>  使用例：<c>con.Select&lt;T_USER&gt;(t =&gt; t.Col1 == ToSql.In(values)); </c>→SQLは「where "Col1" in(@Col1)」などとなります。  </example> | 
| `T` | In(`String` sqlSubQuery) | Where条件式の式木（ラムダ）で値として用いた場合、引数で指定されたサブクエリ文字列によりIN条件式が生成されます。  <example>  使用例：<c>con.Select&lt;T_USER&gt;(t =&gt; t.Col1 == ToSql.In&lt;string&gt;("select x from ....")); </c>→SQLは「where "Col1" in(select x from....)」などとなります。  </example> | 
| `T` | In(`String` sqlSubQuery, `Object[]` bindvalueAndSubsequentsqlAsAlternately) | Where条件式の式木（ラムダ）で値として用いた場合、引数で指定されたサブクエリ文字列およびバインド値によりIN条件式が生成されます。  <example>  使用例：<c>con.Select&lt;T_USER&gt;(t =&gt; t.Col1 == ToSql.In&lt;string&gt;("select x from ....")); </c>→SQLは「where "Col1" in(select x from....)」などとなります。  </example> | 
| `String` | Like(`String` pattern) | Where条件式の式木（ラムダ）で値として用いた場合、引数で指定されたパターンによりSQLのLIKE条件式が生成されます。  <example>  使用例：<c>con.Select&lt;T_USER&gt;(t =&gt; t.Col1 == ToSql.Like("%abc%")); </c>→SQLは「where "Col1" like @Col1」などとなります。  </example> | 


