---
title: Notlar
source: content/F7-type-theory/05-system-f/notes.md
source_hash: "13cf09a7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Girard, F sistemini 1972 tarihli tezinde tanımladı [@girard1972]. Amacı, Gödel'in birinci mertebeden aritmetiği T sisteminin terimleriyle yorumlamasını örnek alarak, ikinci mertebeden aritmetik için fonksiyonel bir yorum bulmaktı. Her terimin normalleştiğini, Bölüm 6'daki indirgenebilirlik adaylarıyla ispatladı. Terimlerin tanımladığı, sayı terimleri üzerindeki fonksiyonların ise ikinci mertebeden aritmetiğin tam olduğunu ispatladığı fonksiyonlarla aynı olduğunu gösterdi. Aynı tez, tüm tiplerin tipine sahip bir sistemin tutarsız olduğunu da gösterdi. Bu, Bölüm 10'daki paradokstur.

Reynolds aynı hesabı aynı sıralarda, programlama tarafından buldu [@reynolds1974]. Her çok biçimli fonksiyon için tek bir program istiyordu, @sec:sysf-why içindeki gibi. Ayrıca soyut bir tip kullanan bir programın, tipin nasıl temsil edildiğine bağlı olmamasının kesin bir anlamını arıyordu. Cevabı 1983'te, bağıntısal yorum ve soyutlama teoremiyle geldi [@reynolds1983]. Bu cevap, @sec:sysf-parametricity içindeki biçimindedir. Ertesi yıl F sisteminin, tiplerin küme olduğu ve okun tam fonksiyon uzayı olduğu bir modeli olmadığını gösterdi [@reynolds1984]. Bu, @sec:sysf-impredicative ve @exr:sysf-reynolds1984 içindeki teoremdir. Wadler, soyutlama teoremini tiplerden denklemler elde etmenin bir kaynağı olarak okudu ve bunu “Theorems for free!” başlığıyla yayımladı [@wadler1989b].

Curry biçimi için tip çıkarımı, 1970'lerden beri açık bir problemdi. Wells 1994'te tiplenebilirliğin ve tip denetiminin karar verilemez olduğunu ispatladı ve ispatın tamamını 1999'da yayımladı [@wells1999]. Bu yüzden programlama dilleri çok biçimliliği kısıtlar, ML'nin Hindley ve Milner tipleriyle yaptığı gibi, ya da Lean'in yaptığı gibi tiplerin yazılmasını ister.

## Buradan nereye

Bölüm 6, F sistemi için güçlü normalleşmeyi Girard'ın indirgenebilirlik adaylarıyla ispatlar ve bununla birlikte @sec:sysf-logic kısmında duyurulan tutarlılığı da ispatlar. Bölüm 7, terimlere bağlı tipler ekler. F sistemi orada λ-küpünün köşelerinden biridir. Bölüm 10, Lean'in `Prop` evrenindeki impredikatifliğe ve tüm tiplerin tipi paradoksuna geri döner. Bölüm 8'deki tümevarımsal tipler, @sec:sysf-encodings içindeki kodlamaların yerine kurucuları ve özyineleyicileri olan tipleri koyar.

## Başka kitaplar

[@girard1989] kitabının F sistemi bölümleri kodlamaları, indirgenebilirlik adaylarını ve temsil edilebilir fonksiyonları, Girard'ın konuya kendi bakışıyla birlikte verir. [@sorensen2006] ise F sistemini ikinci mertebeden mantıkla birlikte, Bölüm 3'teki Curry-Howard eşlemesi çerçevesinde ele alır.
