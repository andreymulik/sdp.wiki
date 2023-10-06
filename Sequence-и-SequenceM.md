# Sequence и SequenceM

`Sequence` - класс упорядоченных неизменяемых линейных структур (векторов).

`SequenceM` - класс упорядоченных изменяемых линейных структур (векторов).

`Sequence` - вариант `Foldable`, допускающий мономорфные структуры и структуры с ограничениями на тип элементов, однако тип элемента не должен влиять на работу функций класса.

## Историческая справка

Классы `Sequence` и `SequenceM` добавлены в `sdp-0.3` в качестве суперклассов для `Linear` и `LinearM` соответственно. Главное отличие `Sequence[M]` от `Linear[M]` заключается в том, что последние требуют в качестве суперкласса также `Nullable[M]`. Например, `NonEmpty` и `RoseTree` могут реализовывать `Sequence`, но `Linear[M]` - уже нет.

Устаревшие функции `o_foldr`, `o_foldl`, `o_foldr1` и `o_foldl1` теперь также находятся в `SDP.Sequence` и не требуют `Linear`.

Т.к. между выходом `sdp-0.2` и `sdp-0.3` прошло много времени и было сделано много правок, вам также может быть полезна сводная таблица по версиям, где описано перемещение функций из класса в класс.

## API

|Метод|Добавлен|Доступен с|Из класса|Описание|Определена<br/>только для<br/>непустых|Результат<br/>короче<br/>аргумента|Может вернуть<br/>пустую<br/>структуру|
|-----|:------:|:--------:|:-------:|--------|:------------------------------------:|:--------------------------------:|:------------------------------------:|
|single|sdp-0.3|sdp-0.2|Linear||||
|toHead|sdp-0.3|sdp-0.2|Linear||||
|toLast|sdp-0.3|sdp-0.2|Linear||||
|uncons'|sdp-0.3|sdp-0.2|Linear||Да|Да|Да|
|unsnoc'|sdp-0.3|sdp-0.2|Linear||Да|Да|Да|
|uncons|sdp-0.3|sdp-0.2|Linear||Да|Да|Да|
|unsnoc|sdp-0.3|sdp-0.2|Linear||Да|Да|Да|
|head|sdp-0.3|sdp-0.2|Linear||Да|||
|tail|sdp-0.3|sdp-0.2|Linear||Да|Да|Да|
|init|sdp-0.3|sdp-0.2|Linear||Да|Да|Да|
|last|sdp-0.3|sdp-0.2|Linear||Да|||
|fromList|sdp-0.3|sdp-0.2|Linear||||Да|
|fromFoldable|sdp-0.3|sdp-0.2|Linear||||Да|
|listL|sdp-0.3|sdp-0.2|Linear||||
|listR|sdp-0.3|sdp-0.2|Linear||||
|reverse|sdp-0.3|sdp-0.2|Linear||||
|sfoldr|sdp-0.3||||||
|sfoldl|sdp-0.3||||||
|sfoldr'|sdp-0.3||||||
|sfoldl'|sdp-0.3||||||
|sfoldr1|sdp-0.3||||Да||
|sfoldl1|sdp-0.3||||Да||
|sfoldr1'|sdp-0.3||||Да||
|sfoldl1'|sdp-0.3||||Да||
|oflodr|sdp-0.3||||||
|ofoldl|sdp-0.3||||||
|ofoldr'|sdp-0.3||||||
|ofoldl'|sdp-0.3||||||
|`(++)`|sdp-0.3|sdp-0.2|Linear||||
|prefix|sdp-0.3|sdp-0.2|Split||||
|suffix|sdp-0.3|sdp-0.2|Split||||
|infixes|sdp-0.3|sdp-0.2|Split||||
|nub|sdp-0.3|sdp-0.2|Linear||||
|nubBy|sdp-0.3|sdp-0.2|Linear||||
|isSubseqOf|sdp-0.3|sdp-0.2|Linear||||
|isPrefixOf|sdp-0.3|sdp-0.2|Split||||
|isSuffixOf|sdp-0.3|sdp-0.2|Split||||
|isInfixOf|sdp-0.3|sdp-0.2|Split||||
|select|sdp-0.3|sdp-0.2|Linear||||
|extract|sdp-0.3|sdp-0.2|Linear||||
|selectWhile|sdp-0.3|sdp-0.2|Linear||||
|selectEnd|sdp-0.3|sdp-0.2|Linear||||
|mselect|sdp-0.3||||||
|mextract|sdp-0.3||||||
|otraverse|sdp-0.3||||||
|`(!^)`|sdp-0.3|sdp-0.2|Linear||||
|write|sdp-0.3|sdp-0.2|Linear||||
|before|sdp-0.3|sdp-0.2.1|Linear||||