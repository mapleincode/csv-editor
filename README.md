# csv-editor

轻量级 CSV 读取 / 编辑 / 导出模块（npm 包名：`wm-csv-editor`）。支持从文本或文件解析 CSV，按行列读写、增删改行，并导出符合 RFC 4180 转义规则的 CSV 文本或文件。

## 安装

```bash
npm install git+ssh://git@git.vvcat.cn:private-module/csv-editor.git --save
# 或
npm install git+ssh://git@github.com:mapleincode/csv-editor.git --save
```

## 快速使用

```js
const { from, CSVReader, CSV } = require('wm-csv-editor');

// 从 CSV 文本解析（第一行为表头）
const csv = from('name,age\nalice,18\nbob,20');

csv.getTitle();                 // ['name', 'age']
csv.getMaxRowsNum();            // 2
csv.getRow(1);                  // ['alice', '18']
csv.getRow(1, true);            // [{ name: 'name', value: 'alice' }, { name: 'age', value: '18' }]
csv.getValue(2, 2);             // '20'（行列号均从 1 开始）
csv.getValueByTitle('age', 1);  // '18'（表头不存在时返回 null）

// 修改
csv.updateValue(1, 2, '19');            // 更新单元格
csv.updateRows(2, ['bob', '21']);       // 整行替换
csv.appendRows(['carol', '22']);        // 末尾追加
csv.appendRowsInFrontOf(['head', '0']); // 行首插入
csv.insertRows(2, ['dan', '30']);       // 插入到第 2 行之后
csv.removeRows(3);                      // 删除第 3 行
csv.appendRowsByText('eve,25');         // 按文本追加一行
csv.updateRowsByText(1, 'alice,20');    // 按文本替换一行

// 链式单元格操作
csv.rowNo(1).columnNo(2).get();          // 读取
csv.rowNo(1).columnNo(2).update('19');   // 更新
csv.rowNo(1).columnNo(2).reset();        // 置空

// 导出
const text = csv.export();               // CSV 文本
await csv.exportFile('./out.csv');       // 写入文件（相对路径基于调用方文件目录）
```

## 从文件读取

```js
const { CSVReader } = require('wm-csv-editor');

const reader = new CSVReader({
  separator: ',',          // 解析分隔符，默认 ','
  exportSeparator: ',',    // 导出分隔符，默认 ','
  // execFilePath: __dirname,          // 相对路径的基准目录，默认取调用栈文件目录
  // bufferFormat: buf => buf.toString('utf8'), // encoding 为 binary 时的自定义解码
  // csvEncodingFormat: buf => buf,    // 导出写文件前对 Buffer 做编码转换（如转 GBK/加 BOM）
});

const csv = await reader.readCSVFile('./data.csv', { encoding: 'utf8' });
```

也可以直接 `new CSVReader({ csv: 'a,b\n1,2' })` 后使用 `reader.readCSV(text)`；模块级 `from(csvText)` 即默认 reader 的快捷方式。

## API 一览

### 模块导出

| 导出 | 说明 |
| --- | --- |
| `from(csvText)` | 解析 CSV 文本，返回 `CSV` 实例 |
| `CSVReader` | 读取器类，支持文件读取与自定义分隔符/编码 |
| `CSV` | 编辑器类 |

### CSV 实例

- 属性：`titles`、`rows`、`titlesLength`、`maxLength`、`rowsNumber`
- 读取：`getTitle()`、`getRow(rowNo[, withName])`、`getRows([withName])`、`getValue(rowNo, columnNo[, withName])`、`getValueByTitle(title, rowNo[, withName])`、`getMaxRowsNum()`
- 修改：`updateValue`、`updateRows`、`updateRowsByText`、`appendRows`、`appendRowsInFrontOf`、`insertRows`、`appendRowsByText`、`removeRows`
- 导出：`export()`、`exportFile(filePath)`（异步）
- 链式：`rowNo(n).columnNo(m).get()/update(v)/reset()`

行号、列号均从 1 开始；读取越界返回 `''` 或 `[]`，写入/删除越界抛出 `out of index` 等错误。

## 导出转义（RFC 4180）

导出时单元格若包含分隔符、双引号或换行符，会自动用双引号包裹，内部双引号双写（`"` → `""`），避免生成结构损坏的 CSV；`null`/`undefined` 单元格输出为空字符串。

## 解析说明

- 首行作为表头；空行会被过滤，单元格两侧空白会被去除。
- 解析时支持单/双引号包裹的字段，引号内的分隔符不会被切分。
- 依赖 `lodash`，Node.js 环境使用（文件读写为 Promise 风格）。