---
title: Normal biçimler, Boole cebirleri ve sağlanabilirlik problemi
source: content/F2-logic/02-boolean-algebras-sat/index.md
source_hash: "70508748"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1 bir sayımla bitti: $n$ değişkenli $2^{2^n}$ doğruluk fonksiyonu vardır ve $2^n$ satırlı bir doğruluk tablosu elimizdeki tek testti. Bu bölüm oradan iki adım atar. İlk adım formüllere düzen getirir. Her formül, standart bir biçime sahip bir formüle denktir: “veya”ların “ve”si ya da “ve”lerin “veya”sı. Denklik altında formüller, bir kümenin alt kümeleriyle aynı yasalara sahip bir cebir oluşturur. İkinci adım maliyete bakar. Standart biçimdeki bir formülün doğru olup olamayacağına karar vermek sağlanabilirlik problemidir ve bu problem için iyi algoritmalar tablodan çok daha az atamayı test eder. @fig:bool-opening içindeki resim, dört değişkenli altı tümce üzerinde çalışan böyle bir algoritmayı gösterir: algoritma bir tahmin yapar ve gerisini algoritmanın kuralları halleder.

::: figure fig:bool-opening {fig=f2-bool-opening width=0.95}
DPLL algoritması, üstteki altı tümce üzerinde. Önce $p = 1$ tahmini yapar. Birim yayılımı hemen $r = 1$ ve $r = 0$ değerlerini zorunlu kılar ve dal kapanır. $p = 0$ dalında birim yayılımı sırayla $q$, $s$ ve $r$ değerlerini zorunlu kılar ve altı tümcenin hepsi sağlanır. Algoritma 3 düğüm gezer, doğruluk tablosu ise 16 satırdır.
:::

Cebir ve algoritma aynı kaynaktan gelir. Boole cebiri, 0 ve 1 değerlerinin ve atama kümelerinin cebiridir ve Stone teoremi her Boole cebirinin bir küme cebiri olduğunu söyler. İspatı ultrafiltre gerektirir, ultrafiltreler Bölüm 8'de ultraçarpımları kurmak için yeniden karşımıza çıkar. Algoritma kısmı Cook teoremiyle biter. Bu teorem, sağlanabilirlik probleminin geniş bir problem sınıfı kadar zor olduğunu söyler. Algoritma kısmı ayrıca DPLL algoritmasının üstel zamana ihtiyaç duyduğu bir formül ailesi verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir formülü doğruluk tablosuyla ve yeniden yazarak disjonktif normal biçime ve konjonktif normal biçime getirmek ve ikincisinin neden uzun olabileceğini söylemek;
- bir bağlaç kümesinin fonksiyonel olarak tam olup olmadığına karar vermek;
- bir Boole cebirinde hesap yapmak ve yasalarını aksiyomlardan ispatlamak;
- sonlu bir Boole cebirinin atomlarını bulmak ve cebirin, atomlarının kuvvet kümesine izomorf olduğunu ispatlamak;
- filtreler ve ultrafiltrelerle çalışmak ve sayılabilir bir Boole cebiri için Stone temsil teoremini ispatlamak;
- bir Horn formülünün sağlanabilirliğine doğrusal zamanda karar vermek ve bir formülü, ancak ve ancak formül sağlanabilirse sağlanabilir olan, doğrusal boyutlu bir CNF'ye çevirmek;
- DPLL algoritmasını elle ve bir programda çalıştırmak ve güvercin yuvası formüllerinin bu algoritma için neden zor olduğunu açıklamak.

## Ön koşullar

Bu kitabın Bölüm 1'ine ihtiyacınız var. F1'den bağlaçlar, doğruluk tabloları ve mantıksal denklik üzerine Bölüm 1'e, De Morgan yasalarıyla (@prop:de-morgan-logic) ve mantık yasalarıyla (@prop:stmt-laws) birlikte, ayrıca normal biçimler ve tam kümeler üzerine alıştırmalara ihtiyacınız var. Bu alıştırmalara atıf yaparız (@exr:stmt-dnf, @exr:stmt-complete-sets, @exr:stmt-nand) ve onları yinelemeyiz. F1'den ayrıca kuvvet kümeleri, kısmi sıralamalar (@def:partial-order), denklik sınıfları ve bölüm kümeleri (@def:quotient-set) ile sayılabilir kümeler (@def:countable) gerekir.
