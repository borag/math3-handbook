---
title: Notlar
source: content/F7-type-theory/13-strength/notes.md
source_hash: "eb444d5a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Gödel 1931'de aritmetiği içeren tutarlı bir biçimsel sistemin kendi tutarlılığını ispatlayamayacağını gösterdi [@godel1931]. Aczel, yapıcı küme teorisini bir evrenli ve W-tipli Martin-Löf tip teorisi içinde yorumladı ve kümeleri iyi temelli ağaçlar olarak ele aldı [@aczel1978]. Martin-Löf kendi tip teorisini 1980'de Padova'daki derslerinde verdi ve bu teori 1984'te yayımlandı [@martinlof1984]. Griffor ve Rathjen, bir evrenli ve W-tipli Martin-Löf tip teorilerinin gücünü ikinci mertebeden aritmetiğin alt sistemleriyle karşılaştırarak ölçtüler [@griffor1994]. Werner, tümevarımsal yapılar hesabını ZFC ve erişilemez kardinallerle her iki yönde karşılaştırdı ve küme teorisinin Coq içindeki kodlamasını denetledi [@werner1997]. Carneiro, Lean 3'ün tip teorisini eksiksiz yazdı ve onun küme modelini kurdu. Bu model, $n$ tane erişilemez kardinalli ZFC, her $n$ için tutarlıysa Lean'in de tutarlı olduğunu gösterir [@carneiro2019].

## Buradan nereye

F13, teorilerin gücünü ordinallerle ölçer ve @sec:tstr-weak kısmındaki predikatif tip teorilerinin çözümlemesini verir. Bölüm 11'deki grupoit modeli, bir tipin küme olmadığı bir tip teorisi modelidir. F11 bunu homotopi tip teorisinin modelleriyle sürdürür. Bu modellerde bir tip bir uzaydır.

## Başka kitaplar

[@girard1989], T sisteminin ve F sisteminin normalleşmesini ispatlar. Bu da @sec:tstr-ways kısmındaki tutarlılık ispatlarını verir. [@sorensen2006], @sec:tstr-canonicity kısmının kullandığı, ispatları terimler olarak okuyan normalleşme ispatlarını verir. [@kunen2011], @sec:tstr-set-model ve @sec:tstr-strength kısımlarındaki küme modellerinin arkasındaki kümülatif hiyerarşiyi kurar. [@carneiro2019], Lean 3'ün kurallarını ve @thm:tstr-carneiro teoreminin ispatlarını verir.
