---
title: Binom katsayıları
source: content/D1-discrete-mathematics/03-binomial/index.md
source_hash: "e32a697c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Pascal üçgeninin 4. satırı 1, 4, 6, 4, 1 olarak okunur. F1 Bölüm 7 bu satırı Pascal kuralıyla kurdu: her eleman, üstündeki iki elemanın toplamıdır. Bölüm 2 aynı sayılarla birer sayım sonucu olarak karşılaştı: 4 kişiden 2'sini seçmenin 6 yolu vardır. 4. satırı toplarsanız 16 bulursunuz, bu da dört elemanlı bir kümenin bütün alt kümelerinin sayısıdır. Aynı satırı dönüşümlü işaretlerle toplarsanız, $1 - 4 + 6 - 4 + 1$, 0 bulursunuz. Bu gibi her olgu bir özdeşliktir ve her özdeşliğin bir nedeni vardır. Bu bölüm o nedenleri verir.

::: figure fig:subset-layers {fig=d1-subset-chain width=0.8}
$\{1, 2, 3\}$ kümesinin sekiz alt kümesi, bir küpün köşeleri olarak, küpün uzun köşegeni boyunca bakılarak ve büyüklüklerine göre aşağıdan yukarıya çizilmiş. Bir ayrıt, tek bir elemanla farklılaşan iki alt kümeyi birleştirir. Seviyelerde $1, 3, 3, 1$ alt küme vardır, bu da Pascal üçgeninin 3. satırıdır. 3'ü olmayan dört alt küme gri yüzü, 3'ü olan dört alt küme renkli yüzü oluşturur ve kesikli ayrıtlar 3 elemanını ekler.
:::

Bir binom katsayısının iki anlamı vardır, biri kural, biri sayım; Kısım 1 bunların uyuştuğunu ispatlar. @fig:subset-layers içindeki resim bu fikri bir küp üzerinde gösterir. Sonra bölüm özdeşlikleri iki biçimde ispatlar. Sayarak ispat, iki tarafın da saydığı bir küme bulur. Cebirsel ispat, $1 + x$'in bir kuvvetini açar ve katsayıları karşılaştırır. Satırın ortası özel ilgi görür: merkezî katsayı $\binom{2n}{n}$ satırının en büyük elemanıdır ve onu 4'ün kuvvetleriyle sınırlarız. Bir doğrunun altında kalması gereken kafes yolları, yansıma ilkesine ve bir seçim hakkındaki bir soru olan oy sayımı problemine götürür. Bölüm, bir asal modülünde üçgenle biter: orada uzunluğu $2^k$ olan satırlar, üçgenlerin içinde üçgenlerden oluşan bir örüntü yapar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Pascal kuralının ve $k$ elemanlı alt kümelerin sayımının aynı $\binom{n}{k}$ sayılarını tanımladığını ispatlamak;
- binom özdeşliklerini, aralarında simetri, hokey sopası ve Vandermonde özdeşliği olmak üzere, bir kümeyi iki yoldan sayarak ispatlamak;
- özdeşlikleri, $x$ yerine değerler koyarak ya da türev alarak binom teoremiyle ispatlamak;
- $\binom{2n}{n}$ merkezî binom katsayısını $4^n/(2n+1)$ ile $4^n$ arasında sınırlamak;
- bir doğruya değmeyen kafes yollarını yansıma ilkesiyle saymak ve oy sayımı problemini çözmek;
- binom katsayılarını bir asal modülünde Lucas teoremiyle hesaplamak ve 2 modülündeki üçgenin örüntüsünü açıklamak.

## Ön koşullar

Bölüm 2'ye ihtiyacınız var: [[combination|kombinasyonlar]], @thm:count-combinations içindeki $\binom{n}{k} = n!/(k!\,(n-k)!)$ formülü ve Kısım 2.2'deki kafes yolları. [[sum-rule|toplama ilkesi]], [[bijective-proof|eşleme yoluyla ispatlar]] ve [[double-counting|iki yoldan sayma]] için Bölüm 1'e ihtiyacınız var. F1 Bölüm 7'den Pascal kuralıyla tanımlanan [[binomial-coefficient|binom katsayıları]], [[pascal-triangle|Pascal üçgeni]] ve binom teoremi gerekir. Kısım 6, F1 Bölüm 9'daki bir asal modülündeki denklikleri kullanır.
