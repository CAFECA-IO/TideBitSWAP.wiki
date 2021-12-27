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
- async dropTable(tableName: string)

### execution

It will execute when run
```
npm start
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
// 20211227104946-rename-garden-to-forest.js

exports.up = async (db, dataType) => {
  await db.renameTable('garden', 'forest');
}

exports.down = async (db, dataType) => {
  await db.renameTable('forest', 'garden');
}
```

