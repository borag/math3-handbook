---
title: "Eşleme politopu"
source: content/C7-combinatorial-optimization/06-matching-polytope/index.md
source_hash: "65888d01"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Altı oyuncu bir tenis akşamı için üç çift oluşturuyor. $a, b, c$ oyuncuları bir kasabada, $d, e, f$ oyuncuları başka bir kasabada yaşıyor. Aynı kasabadan bir çift, yol için 1 avro ödüyor. Kasabalar arasında yalnızca $ad$, $be$ ve $cf$ çiftleri mümkün ve bunların her biri 10 avro ödüyor. Çiftler birlikte kaç avro öder? Her çift için bir bilinmeyeni olan bir bilgisayar programı 3 avro cevabını verir. Program, @fig:mpol-opening içindeki gibi, kasabaların içindeki altı çiftin her birine $\frac12$ değerini koyar. O zaman her oyuncunun iki yarım eşi olur. Ama gerçek üç çift en az 12 avro öder.

::: figure fig:mpol-opening {fig=c7-mpol-opening width=0.8}
Üç ayrıtla birleştirilmiş iki üçgen. Her düz ayrıtın değeri 1/2, maliyeti 1'dir. Her noktalı ayrıtın değeri 0, maliyeti 10'dur. Her köşede değerlerin toplamı 1'dir. Kesikli çizgi üçgenler arasındaki kesimdir ve onun üzerindeki değerlerin toplamı 0'dır.
:::

Program, bir kasabanın üç oyuncusunun kendi aralarında çiftler oluşturamayacağını bilmez. Bunu ona bir eşitsizlik daha söyler: kasabalar arasındaki üç ayrıtın değerlerinin toplamı en az 1'dir. Bu eşitsizlikle cevap 12 olur.

$n$ köşeli bir çizgenin, köşe sayısı tek olan $2^{n-1}$ köşe kümesi vardır ve bunların her biri böyle bir eşitsizlik verir. Jack Edmonds 1965'te başka türden hiçbir eşitsizliğin eksik olmadığını ispatladı. Değerler negatif değilse ve köşelerin denklemlerini ve köşe sayısı tek olan kümelerin eşitsizliklerini sağlıyorsa mükemmel eşlemelerin bir karışımıdır. Demek ki en ucuz mükemmel eşleme problemi bir doğrusal programın *kendisidir*. Bu bölüm teoremi iki yoldan ispatlar.

Kısım 6.1 iki üçgeni inceler. Kısım 6.2'de çizgenin iki tarafı vardır ve köşe sayısı tek olan kümelere gerek yoktur. Kısım 6.3'te Edmonds teoremi vardır, Kısım 6.4 ise köşeleri serbest bırakabilen eşlemeleri betimler. Kısım 6.5, eşitsizliklerin neredeyse hiçbirinin dışarıda bırakılamayacağını gösterir. Kısım 6.6 $T$-bağlarına döner. Bir program bu kadar çok eşitsizlikle nasıl çalışabilir? Kısım 6.7, ihlal edilen bir eşitsizliği $n - 1$ akış hesabıyla bulur. Kısım 6.8, çok sayıda eşitsizliği olan bir politopun, az sayıda eşitsizliği olan bir politopun gölgesi olup olmadığını sorar. Kısım 6.9 programları çalıştırır ve çok sayıda eşleme arasından birini rastgele sayılara seçtirir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- verilen bir noktayı bütün mükemmel eşlemelerden ayıran bir tek pariteli kesim bulmak;
- çift stokastik bir matrisi permütasyon matrislerinin bir karışımı olarak yazmak;
- Edmonds teoremini, sıkı bir tek pariteli kesimin iki tarafını daraltarak ispatlamak;
- bir çizgenin eşlemelerini ve $T$-bağlarını doğrusal eşitsizliklerle betimlemek;
- bir Gomory-Hu ağacından bir en küçük tek pariteli kesim bulmak;
- rankı 1 olan, elemanları negatif olmayan matrislerin bir toplamını az fasetli bir politopa dönüştürmek;
- bir en ucuz mükemmel eşlemeyi bir doğrusal programla ve ihlal edilen kesimlerle hesaplamak.

## Ön koşullar

Bölüm 2'den bir problemin politopu (@def:pldy-polytope-of-problem), dualite (@prop:pldy-duality), yüzler ve fasetler (@def:pldy-facet) ve ihlal edilen eşitsizliklerle döngü (@alg:pldy-cutting-loop) gerekir. Bölüm 4'ten Gomory-Hu ağacı (@thm:fcut-gomory-hu) gerekir. Bölüm 5'ten en ucuz mükemmel eşlemeler üzerine teorem (@thm:wmat-edmonds-weighted) ve T-bağları (@def:wmat-t-join) gerekir. D1'den [[matching|eşlemeler]] (@def:matching) ve [[vertex-cover|köşe örtüleri]] (@def:vertex-cover), D3'ten de Tutte-Berge formülü (@thm:gmat-tutte-berge) gerekir. C4'ten bir çokyüzlünün [[extreme-point|uç noktaları]] (@prop:cvxs-extreme-active) gerekir; bunlara çokyüzlünün köşeleri diyoruz.
