---
title: Paradokslar ve ZFC aksiyomları
source: content/F3-set-theory/01-paradoxes-axioms/index.md
source_hash: "b039bbaf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1'de kümeleri serbestçe oluşturdunuz. $\{x \in \mathbb{R} : x^2 < 2\}$ yazdınız, bir kümenin kuvvet kümesini aldınız ve bir kümeden başka bir kümeye giden bütün fonksiyonların kümesini oluşturdunuz. Bunların her biri bir kümeydi. F1 ayrıca @thm:russell ile bu serbestliğin bir sınırı olduğunu gösterdi: kendi kendinin elemanı olmayan bütün kümelerin oluşturduğu topluluk bir küme olamaz. Peki hangi topluluklar kümedir? Bu bölüm soruyu kısa bir aksiyom listesiyle yanıtlar: seçim aksiyomlu Zermelo-Fraenkel küme teorisinin aksiyomlarıyla. Her aksiyom belli türden bir kümenin var olduğunu söyler ve her biri, “her özellik bir küme tanımlar” kuralının olmadığı bir biçimde güvenlidir. @fig:zfc-opening içindeki resim aksiyomları bir alet takımı olarak gösterir: boş kümeden ve doğal sayıların $\omega$ kümesinden başlayarak her alet eski kümelerden yeni kümeler yapar.

::: figure fig:zfc-opening {fig=f3-zfc-opening width=0.95}
Bir takım olarak ZFC aksiyomları. Her kutu bir aksiyomdur ve altındaki ok, ona verdiğiniz kümelerden neyi yaptığını gösterir. Ayırma bir kümeden bir parça keser. Çiftleme ve birleşim kümeleri birleştirir. Kuvvet kümesi alt kümeleri toplar. Değiştirme bir kümenin görüntüsünü alır. Sonsuzluk ilk sonsuz küme olan $\omega$'yı verir. Genişleme, temel ve seçim eski kümelerden yeni küme yapmaz ama kümelerin sahip olduğu özellikleri belirler.
:::

Aksiyomlar, sonraki bütün bölümlerin kurallarıdır. Bu kitaptaki her küme, Bölüm 2'deki doğal sayılardan Bölüm 3 ile 8 arasındaki ordinallere ve kardinallere kadar, bu aletlerle kurulur ve her ispat yalnızca onları ve mantığı kullanır. Bölüm aksiyomları tek tek ele alır: her birinin yaptığı kümeleri ve ondan çıkan sonuçları verir. Küçük bir küme dünyasıyla biter: kalıtsal sonlu kümelerle. Bu dünyada sonsuzluk dışındaki her aksiyom geçerlidir ve bir bilgisayar kümelerle doğal sayılar olarak çalışabilir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Russell ve Cantor paradokslarını açıklamak ve aksiyomların bunlardan nasıl kaçındığını söylemek;
- kümelerin bir özelliğini $\in$ ve $=$ dilinde bir formül olarak yazmak ve kümeleri öz sınıflardan ayırmak;
- ZFC'nin her aksiyomunu ifade etmek ve onun hangi kümeleri verdiğini söylemek;
- boş kümenin tek olduğunu, bütün kümelerin kümesi olmadığını ve hiçbir kümenin kendi kendinin elemanı olmadığını ispatlamak;
- ayırmayı ve çiftlemeyi değiştirmeden türetmek;
- kalıtsal sonlu kümeleri doğal sayılarla kodlamak ve kodlar üzerinde birleşimleri, ikilileri ve kuvvet kümelerini hesaplamak;
- aksiyomları Mathlib'in `ZFSet` tipi hakkındaki önermeler olarak okumak.

## Ön koşullar

F1, Bölüm 4'e ihtiyacınız var: kümeler, alt kümeler, kümeler üzerindeki işlemler, kuvvet kümeleri ve Russell paradoksu (@thm:russell). F1, Bölüm 10'dan Cantor teoremine (@thm:cantor-power-set), Bölüm 7'den tümevarıma ve güçlü tümevarıma (@thm:strong-induction) ihtiyacınız var. Kısım 1.2, F1, Bölüm 2'deki niceleyicileri kullanır. Kısım 1.8, F1, Bölüm 12'deki Lean'i kullanır. @sec:f3-are-you-ready içindeki sorular bu konuları test eder.
