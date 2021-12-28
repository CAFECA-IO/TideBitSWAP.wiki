# Database migration

## operation type
- createTable
- renameTable
- addColumn
- DropTable

## SOP
- edit file
- prepare
- pre build
- build
- execution
- after execution

### edit file
create file name like
```
YYYYMMDDhhmmss-your-operatrion.js
```

```js
// YYYYMMDDhhmmss-your-operatrion.js

exports.up = async (db, dataType) => {
}

exports.down = async (db, dataType) => {
}
```

#### Query Interface
- async createTable(tableName: string, attributes: object)
- async addColumn(tableName: string, columnName: string, attribute: object | string)
- async renameTable(oriTableName: string, newTableName: string)
- async renameColumn(tableName: string, oriColumnName: string, newColumnName: string)
- async dropTable(tableName: string)
- async addIndex(tableName: string, attributes: array, options = object)
- async dropIndex(indexName: string)

### execution

It will execute when run
```
npm start
```

Whenever have new migration file in ```backend/database/migrations/```, console will print like this.
```
[Run migration] 20211224173100-add-todayVolume
```

If there is no new migration
```
[There is not have new migrations]
```

## Example

1. async createTable(tableName: string, attributes: object)

```js
// 20211227104703-create-garden.js

exports.up = async (db, dataType) => {
  await db.createTable('garden', {
    id: {
      type: dataType.integer,
      primaryKey: true,
      autoIncrement: true,
      allowNull: false,
    },
    name: dataType.text,
  });
}

exports.down = async (db, dataType) => {
  await db.dropTable('garden');
}
```

2. async addColumn(tableName: string, columnName: string, attribute: object | string)

```js
// 20211227104946-add-column-area.js

exports.up = async (db, dataType) => {
  await db.addColumn('garden', 'area', dataType.integer);
}

exports.down = async (db, dataType) => {
}
```

3. async renameTable(oriTableName: string, newTableName: string)

```js
// 20211227105206-rename-garden-to-forest.js

exports.up = async (db, dataType) => {
  await db.renameTable('garden', 'forest');
}

exports.down = async (db, dataType) => {
  await db.renameTable('forest', 'garden');
}
```

4. async renameColumn(tableName: string, oriColumnName: string, newColumnName: string)

```js
// 20211227105206-rename-forest-area-to-area_km2.js

exports.up = async (db, dataType) => {
  await db.renameColumn('forest', 'area', 'area_km2');
}

exports.down = async (db, dataType) => {
  await db.renameColumn('forest', 'area_km2', 'area');
}
```

5. async addIndex(tableName: string, attributes: array, options = object)

```js
// 20211228171606-forest-add-index.js

exports.up = async (db, dataType) => {
  await db.addIndex('forest', ['name','area_km2'], {
    name: 'idx_forest_name_area_km2',
    unique: true,
  });

  await db.addIndex('forest', ['area_km2'], {}); // default name `idx_${tableName}_${attributes.join(_)}`
}

exports.down = async (db, dataType) => {
  await db.dropIndex('idx_forest_area_km2');
  await db.dropIndex('idx_forest_name_area_km2');
}
```
