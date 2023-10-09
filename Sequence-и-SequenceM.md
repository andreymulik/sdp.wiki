# Sequence и SequenceM

`Sequence` - класс упорядоченных неизменяемых линейных структур (векторов).

`SequenceM` - класс упорядоченных изменяемых линейных структур (векторов).

`Sequence` - вариант `Foldable`, допускающий мономорфные структуры и структуры с ограничениями на тип элементов, однако тип элемента не должен влиять на работу функций класса.

## Историческая справка

Классы `Sequence` и `SequenceM` добавлены в `sdp-0.3` в качестве суперклассов для `Linear` и `LinearM` соответственно. Главное отличие `Sequence[M]` от `Linear[M]` заключается в том, что последние требуют в качестве суперкласса также `Nullable[M]`. Например, `NonEmpty` и `RoseTree` могут реализовывать `Sequence`, но `Linear[M]` - уже нет.

Устаревшие функции `o_foldr`, `o_foldl`, `o_foldr1` и `o_foldl1` теперь также находятся в `SDP.Sequence` и не требуют `Linear`.

Т.к. между выходом `sdp-0.2` и `sdp-0.3` прошло много времени и было сделано много правок, вам также может быть полезна сводная таблица по версиям, где описано перемещение функций из класса в класс.

## API

|Sequence<br/>SequenceM|Добавлен|Доступен с|Из класса|Описание|Определена<br/>только для<br/>непустых|Результат<br/>короче<br/>аргумента|Может вернуть<br/>пустую<br/>структуру|
|-----|:------:|:--------:|:-------:|--------|:------------------------------------:|:--------------------------------:|:------------------------------------:|
|single<br/>singleM|sdp-0.3|sdp-0.2|Linear<br/>LinearM||||
|toHead<br/>`(+=)`|sdp-0.3|sdp-0.2<br/>-|Linear<br/>-||||
|toLast<br/>`(=+)`|sdp-0.3|sdp-0.2<br/>-|Linear<br/>-||||
|uncons'<br/>unconsM'|sdp-0.3|sdp-0.2<br/>-|Linear<br/>-||Да|Да|Да|
|unsnoc'<br/>unsnocM'|sdp-0.3|sdp-0.2<br/>-|Linear<br/>-||Да|Да|Да|
|uncons<br/>unconsM|sdp-0.3|sdp-0.2<br/>-|Linear<br/>-||Да|Да|Да|
|unsnoc<br/>unsnocM|sdp-0.3|sdp-0.2<br/>-|Linear<br/>-||Да|Да|Да|
|head<br/>getHead|sdp-0.3|sdp-0.2<br/>-|Linear<br/>LinearM||Да|||
|tail<br/>getLast|sdp-0.3|sdp-0.2<br/>-|Linear<br/>-||Да|Да|Да|
|init<br/>getTail|sdp-0.3|sdp-0.2<br/>-|Linear<br/>LinearM||Да|Да|Да|
|last<br/>getInit|sdp-0.3|sdp-0.2<br/>-|Linear<br/>-||Да|||
|fromList<br/>newLinear|sdp-0.3|sdp-0.2<br/>-|Linear<br/>LinearM||||Да|
|fromFoldable<br/>fromFoldableM|sdp-0.3|sdp-0.2<br/>-|Linear<br/>LinearM||||Да|
|listL<br/>getLeft|sdp-0.3|sdp-0.2<br/>-|Linear<br/>LinearM||||
|listR<br/>getRight|sdp-0.3|sdp-0.2<br/>-|Linear<br/>LinearM||||
|reverse<br/>reversed|sdp-0.3|sdp-0.2<br/>-|Linear<br/>LinearM||||
|sfoldr<br/>foldrM|sdp-0.3|-<br/>sdp-0.2|-<br/>LinearM||||
|sfoldl<br/>foldlM|sdp-0.3|-<br/>sdp-0.2|-<br/>LinearM||||
|sfoldr'<br/>foldrM'|sdp-0.3|-<br/>sdp-0.2|-<br/>LinearM||||
|sfoldl'<br/>foldlM'|sdp-0.3|-<br/>sdp-0.2|-<br/>LinearM||||
|sfoldr1<br/>foldrM1|sdp-0.3|-<br/>sdp-0.2.1|-<br/>LinearM||Да||
|sfoldl1<br/>foldlM1|sdp-0.3|-<br/>sdp-0.2.1|-<br/>LinearM||Да||
|sfoldr1'<br/>-|sdp-0.3||||Да||
|sfoldl1'<br/>-|sdp-0.3||||Да||
|oflodr<br/>ofoldrM|sdp-0.3|sdp-0.2|||||
|ofoldl<br/>ofoldlM|sdp-0.3|sdp-0.2|||||
|ofoldr'<br/>ofoldrM'|sdp-0.3|sdp-0.2|||||
|ofoldl'<br/>ofoldlM'|sdp-0.3|sdp-0.2|||||
|`(++)`<br/>cat|sdp-0.3|sdp-0.2<br/>-|Linear<br/>-||||
|prefix<br/>prefixM/mprefix|sdp-0.3|sdp-0.2<br/>-|Split<br/>SplitM||||
|suffix<br/>suffixM/msuffix|sdp-0.3|sdp-0.2<br/>-|Split<br/>SplitM||||
|infixes<br/>infixesM|sdp-0.3|sdp-0.2<br/>-|Split<br/>-||||
|nub<br/>nubM|sdp-0.3|sdp-0.2<br/>-|Linear||||
|nubBy<br/>nubByM|sdp-0.3|sdp-0.2<br/>-|Linear||||
|isSubseqOf<br/>nowSubseqOf|sdp-0.3|sdp-0.2<br/>-|Linear<br/>-||||
|isPrefixOf<br/>nowPrefixOf|sdp-0.3|sdp-0.2<br/>-|Split<br/>-||||
|isSuffixOf<br/>nowSuffixOf|sdp-0.3|sdp-0.2<br/>-|Split<br/>-||||
|isInfixOf<br/>nowInfixOf|sdp-0.3|sdp-0.2|Split<br/>-||||
|select<br/>selectM|sdp-0.3|sdp-0.2<br/>-|Linear<br/>-||||
|extract<br/>extractM|sdp-0.3|sdp-0.2<br/>-|Linear<br/>-||||
|selectWhile|sdp-0.3|sdp-0.2<br/>-|Linear<br/>-||||
|selectEnd|sdp-0.3|sdp-0.2<br/>-|Linear<br/>-||||
|mselect<br/>selectM'|sdp-0.3||||||
|mextract<br/>extractM'|sdp-0.3||||||
|otraverse|sdp-0.3||||||
|`(!^)`<br/>`(!#>)`|sdp-0.3|sdp-0.2<br/>-|Linear<br/>-||||
|write<br/>writeM|sdp-0.3|sdp-0.2<br/>-|Linear<br/>-||||
|before|sdp-0.3|sdp-0.2.1|Linear||||