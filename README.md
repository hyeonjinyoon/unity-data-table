# UnityExcelTable

## 개요
---
Excel 파일의 데이터를 JSON으로 변환해 Unity에서 사용할 수 있게 해주는 툴입니다.

## 사용법
---
- 앱 초기 진입점에서 `LocalDb.Init();`를 호출합니다.
- 아래와 같이 데이터를 불러와 사용합니다.

```cs
var itemDataRow = LocalDb.Get<DataItemRow>(id);

var name = itemDataRow.name;
var age = itemDataRow.age;

var testDataList = LocalDb.GetEnumerable<DataTestRow>();

foreach (var dataRow in testDataList)
{
    var testDataId = dataRow.id;
    var testValue = dataRow.value;
}
```
