# Unboxed

`Unboxed` - класс типов, отвечающий за сериализацию и десериализацию бинарных данных в `ByteArray#`.

## Историческая справка

Изначально `Unboxed` задумывался как упрощённая версия `Storable`. Просто не получилось.

## API

### Класс `Unboxed`

|Метод|Описание|Добавлен|Перемещён|Устарел|Заменён|
|-----|--------|:------:|:-------:|:-----:|:-----:|
|filler|Описание|sdp-0.3||||
|offsetof##|Описание|sdp-0.3||||
|sizeof|Описание|sdp-0.2|SDP.Unboxed|||
|sizeof#|Описание|sdp-0.2|SDP.Unboxed|||
|sizeof##|Описание|sdp-0.3||||
|chunkof##|Описание|sdp-0.3||||
|eqUnboxed##|Описание|sdp-0.3||||
|`(!#)`|Описание|sdp-0.2||||
|indexUnboxedOff#|Описание|sdp-0.3||||
|`(!>#)`|Описание|sdp-0.2||sdp-0.3|readUnboxed#|
|readUnboxed#|Описание|sdp-0.3||||
|readUnboxedOff#|Описание|sdp-0.3||||
|writeByteArray#|Описание|sdp-0.2||sdp-0.3|writeUnboxed#|
|writeUnboxed#|Описание|sdp-0.3||||
|writeUnboxedOff#|Описание|sdp-0.3||||
|fillByteArray#|Описание|sdp-0.2||sdp-0.3|fillUnboxed#|
|fillUnboxed#|Описание|sdp-0.3||||
|fillUnboxedOff#|Описание|sdp-0.3||||
|newUnboxed|Описание|sdp-0.2||||
|newUnboxed'|Описание|sdp-0.2||||
|newUnboxed#|Описание|sdp-0.3||||
|copyUnboxed#|Описание|sdp-0.2|SDP.Unboxed||copyUnboxed##|
|copyUnboxed##|Описание|sdp-0.3||||
|copyUnboxedM#|Описание|sdp-0.2|SDP.Unboxed||copyUnboxedM##|
|copyUnboxedM##|Описание|sdp-0.3||||
|hashUnboxedWith|Описание|sdp-0.2||||
|sortUnboxed#|Описание|sdp-0.3||||
|fromOrdered#|Описание|sdp-0.3||||
|toOrdered#|Описание|sdp-0.3||||
|sumUnboxed#|Описание|sdp-0.3||||
|productUnboxed#|Описание|sdp-0.3||||
|maximumUnboxed#|Описание|sdp-0.3||||
|minimumUnboxed#|Описание|sdp-0.3||||