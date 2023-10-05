# Unboxed

`Unboxed` - класс типов, отвечающий за сериализацию и десериализацию бинарных данных в `ByteArray#`.

## Историческая справка

Изначально `Unboxed` задумывался как упрощённая версия `Storable`.

Класс `Unboxed`, мягко говоря, не лучший пример дизайна: из 11 добавленных в `sdp-0.2` методов класса до `sdp-0.4` доживут только 4.

* Функции `(!>#)`, `writeByteArray#` и `fillByteArray#` были переименованы в `sdp-0.3`. Варианты с историческими названиями переместятся из класса в модуль в `sdp-0.4`, а после - окончательно удалены.
* Функции `sizeof`, `sizeof#`, `copyUnboxed#` и `copyUnboxedM#` были перемещены в модуль в `sdp-0.3` - их заменят `sizeof##`, `copyUnboxed##` и `copyUnboxedM##`. Оригинальные функции остаются в `sdp`.

Функции `fromProxy` и `fromProxy1` в `sdp-0.3` перемещены в `SDP.Proxy`, который экспортируется в т.ч. модулем `SDP.Unboxed`.

В `sdp-0.2` и `sdp-0.2.1` в модуль `SDP.Unboxed` добавлялись вспомогательные операции, в т.ч. сомнительной полезности. `sdp-0.3` приводит их к единому виду. Для удобства, они были отдельно описаны в разделе "Вспомогательные операции".

## Вспомогательные операции

Здесь описаны вспомогательные операции, добавленные в `sdp-0.2` и `sdp-0.2.1`. 6 из них устарели, и поэтому зачёркнуты.

|Каноничная операция|Описание|Вариации|
|-------------------|--------|--------|
|sizeof##||sizeof, sizeof#, psizeof, psizeof#|
|chunkof##||chunkof, chunkof#, pchunkof, pchunkof#|
|offsetof##||offsetof, offsetof#, poffsetof, poffsetof#|
|newUnboxed||pnewUnboxed, ~pnewUnboxed1~|
|copyUnboxed##||copyUnboxed#, pcopyUnboxed, ~pcopyUnboxed1~|
|copyUnboxedM##||copyUnboxedM#, copyUnboxedM##, pcopyUnboxedM, ~pcopyUnboxedM1~|
|cloneUnboxed##||cloneUnboxed#, ~cloneUnboxed1#~, pcloneUnboxed, ~pcloneUnboxed1~|
|cloneUnboxedM#||pcloneUnboxedM, ~pcloneUnboxedM1~|
|thawUnboxed#||pthawUnboxed|
|freezeUnboxed#||pfreezeUnboxed|
|concat#||pconcat|
|eqUnboxed##||bytewiseEqUnboxed##, peqUnboxed|

## API

### Класс `Unboxed`

|Метод|Описание|Добавлен|Перемещён|Устарел|Заменён|
|-----|--------|:------:|:-------:|:-----:|:-----:|
|sizeof||sdp-0.2|sdp-0.3:SDP.Unboxed|||
|sizeof#||sdp-0.2|sdp-0.3:SDP.Unboxed|||
|`(!>#)`||sdp-0.2||sdp-0.3|readUnboxed#|
|writeByteArray#||sdp-0.2||sdp-0.3|writeUnboxed#|
|fillByteArray#||sdp-0.2||sdp-0.3|fillUnboxed#|
|copyUnboxed#||sdp-0.2|sdp-0.3:SDP.Unboxed||copyUnboxed##|
|copyUnboxedM#||sdp-0.2|sdp-0.3:SDP.Unboxed||copyUnboxedM##|
|hashUnboxedWith||sdp-0.2||||
|newUnboxed||sdp-0.2||||
|newUnboxed'||sdp-0.2||||
|`(!#)`||sdp-0.2||||
|filler||sdp-0.3||||
|offsetof##||sdp-0.3||||
|sizeof##||sdp-0.3||||
|chunkof##||sdp-0.3||||
|eqUnboxed##||sdp-0.3||||
|indexUnboxedOff#||sdp-0.3||||
|readUnboxed#||sdp-0.3||||
|readUnboxedOff#||sdp-0.3||||
|writeUnboxed#||sdp-0.3||||
|writeUnboxedOff#||sdp-0.3||||
|fillUnboxed#||sdp-0.3||||
|fillUnboxedOff#||sdp-0.3||||
|newUnboxed#||sdp-0.3||||
|copyUnboxed##||sdp-0.3||||
|copyUnboxedM##||sdp-0.3||||
|sortUnboxed#||sdp-0.3||||
|fromOrdered#||sdp-0.3||||
|toOrdered#||sdp-0.3||||
|sumUnboxed#||sdp-0.3||||
|productUnboxed#||sdp-0.3||||
|maximumUnboxed#||sdp-0.3||||
|minimumUnboxed#||sdp-0.3||||

### Модуль `SDP.Unboxed`

|Метод|Описание|Добавлен|Перемещён|Устарел|Заменён|
|-----|--------|:------:|:-------:|:-----:|:-----:|
|psizeof||sdp-0.2||||
|pnewUnboxed||sdp-0.2||||
|pcopyUnboxed||sdp-0.2||||
|pcopyUnboxedM||sdp-0.2||||
|fromProxy||sdp-0.2|SDP.Proxy|||
|pnewUnboxed1||sdp-0.2||sdp-0.3||
|pcopyUnboxed1||sdp-0.2||sdp-0.3||
|pcopyUnboxedM1||sdp-0.2||sdp-0.3||
|fromProxy1||sdp-0.2|SDP.Proxy|||
|cloneUnboxed#||sdp-0.2.1||||
|cloneUnboxedM#||sdp-0.2.1||||
|thawUnboxed#||sdp-0.2.1||||
|freezeUnboxed#||sdp-0.2.1||||
|psizeof#||sdp-0.2.1||||
|pcloneUnboxed||sdp-0.2.1||||
|pcloneUnboxedM||sdp-0.2.1||||
|pthawUnboxed||sdp-0.2.1||||
|pfreezeUnboxed||sdp-0.2.1||||
|pcloneUnboxed1||sdp-0.2.1||sdp-0.3||
|cloneUnboxed1#||sdp-0.2.1||sdp-0.3||
|pcloneUnboxedM1||sdp-0.2.1||sdp-0.3||
|lzero#||sdp-0.2.1||||
|single#||sdp-0.2.1||||
|fromList#||sdp-0.2.1||||
|fromFoldable#||sdp-0.2.1||||
|fromListN#||sdp-0.2.1||||
|newLinear#||sdp-0.2.1||||
|newLinearN#||sdp-0.2.1||||
|fromFoldableM#||sdp-0.2.1||||
|concat#||sdp-0.2.1||||
|pconcat||sdp-0.2.1||||
|bytewiseEqUnboxed##||sdp-0.3||||
|radixSortUnboxed#||sdp-0.3||||
|copyUnboxed#||sdp-0.3||||
|copyUnboxedM#||sdp-0.3||||
|cloneUnboxedM##||sdp-0.3||||
|offsetof||sdp-0.3||||
|chunkof||sdp-0.3||||
|chunkof#||sdp-0.3||||
|offsetof#||sdp-0.3||||
|cloneUnboxed##||sdp-0.3||||
|pchunkof||sdp-0.3||||
|pchunkof#||sdp-0.3||||
|poffsetof#||sdp-0.3||||
|poffsetof||sdp-0.3||||
|peqUnboxed||sdp-0.3||||
|targetByteOrder||sdp-0.3||||