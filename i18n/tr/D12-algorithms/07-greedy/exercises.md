---
title: Alıştırmalar
source: content/D12-algorithms/07-greedy/exercises.md
source_hash: "f6431b30"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:grd-intervals-hand {level=1}
@alg:grd-interval-scheduling algoritmasını $[1, 4)$, $[3, 5)$, $[0, 6)$, $[5, 7)$, $[3, 9)$, $[5, 9)$, $[6, 10)$, $[8, 11)$, $[8, 12)$, $[2, 14)$, $[12, 16)$ aralıkları üzerinde çalıştırın. Sonra derinliği bulun ve @alg:grd-interval-partitioning algoritmasını çalıştırın.
:::

::: exercise exr:grd-huffman-hand {level=1}
$a, b, c, d, e, f$ harfleri için $45, 13, 12, 16, 9, 5$ sıklıklarıyla bir Huffman kodu oluşturun. Maliyetini verin ve sabit uzunluklu bir kodla karşılaştırın.
:::

::: exercise exr:grd-kraft-sum {level=1}
$\{00, 01, 100, 101, 110\}$ kodunun Kraft toplamını hesaplayın. Bu kod bir önek kodu mudur? Toplam 1 olacak biçimde bir kod kelimesi ekleyin ve ağacı çizin.
:::

::: exercise exr:grd-earliest-start {level=2}
“İlk başlayan aralığı seçin ve yineleyin” kuralının, @alg:grd-interval-scheduling algoritmasından daha az aralık kabul ettiği üç aralık verin. Bu kural 2'den büyük bir çarpanla daha kötü olabilir mi?
:::

::: exercise exr:grd-shortest {level=2}
“En kısa aralığı seçin ve yineleyin” kuralının optimal olmadığı aralıklar verin. Bu kuralın her zaman, optimal bir kümenin en az yarısı kadar aralık kabul ettiğini gösterin.
:::

::: exercise exr:grd-smith-exchange {level=2}
1. Bütün ağırlıklar 1 iken Smith kuralının (@prop:grd-smith) önce en kısa işi çalıştırdığını ve bu sıranın ortalama bitiş zamanını da en küçük yaptığını gösterin.
2. EDF'nin $\sum_j C_j$ toplamını en küçük yapmadığı işler ve en kısa işin önce yapılmasının $L_{\max}$ değerini en küçük yapmadığı işler verin.
3. EDF'nin geç kalan işlerin sayısını en küçük yapmadığı işler verin.
:::

::: exercise exr:grd-coins-us {level=2}
$1, 5, 10, 25$ madenî paraları için açgözlü kuralın her tutarı en az sayıda madenî parayla ödediğini gösterin. İpucu: optimal bir ödeme en çok dört tane 1'lik, en çok bir tane 5'lik ve en çok iki tane 10'luk kullanır. İki tane 10'luk, 5'likle birlikte kullanılamaz.
:::

::: exercise exr:grd-reverse-delete {level=2}
Ters silme algoritması ayrıtları en ağırdan başlayarak alır ve kalan çizgenin bir döngüsü üzerinde bulunan her ayrıtı siler. Ağırlıklar farklı olduğunda bu algoritmanın en küçük kapsayan ağacı verdiğini @prop:grd-cycle-property ile ispatlayın.
:::

::: exercise exr:grd-ternary-huffman {level=3}
Üçlü bir kod $0, 1, 2$ basamaklarını kullanır. Sıklığı 0 olan harfler eklenerek $n$ tek sayı yapıldıktan sonra, optimal bir üçlü önek kodunun her iç düğümün üç çocuğu olduğu dolu bir ağaca sahip olduğunu gösterin. @alg:grd-huffman algoritmasını her seferinde üç ağacı birleştirecek biçimde genişletin ve @thm:grd-huffman teoreminin izinden giderek onun optimal olduğunu ispatlayın. $n = 4$ için fazladan harf olmadan ne bozulur?
:::

::: exercise exr:grd-any-weights {level=3}
$w(e)$ ağırlıkları herhangi gerçek sayılar olsun. Negatif ağırlıklı her elemanı reddeden açgözlü algoritmanın, bir matroidde en büyük ağırlıklı bir bağımsız küme döndürdüğünü gösterin. Bu değişiklik olmayan açgözlü algoritmanın en büyük ağırlıklı bir taban döndürdüğünü gösterin ve bunu en küçük ağırlıklı bir taban bulmak için kullanın.
:::

::: exercise exr:grd-uniform-transversal {level=3}
1. $U_{k,n}$ yapısının bir matroid olduğunu gösterin ve rank fonksiyonunu verin.
2. $A_1, \dots, A_k$, $E$'nin alt kümeleri olsun. Bir $I \subseteq E$ kümesinin elemanları, her eleman kendi kümesinde olacak biçimde farklı $A_j$ kümeleriyle eşleştirilebiliyorsa $I$ kümesine kısmi transversal denir. Kısmi transversallerin bir matroid oluşturduğunu gösterin. İpucu: iki eşlemenin simetrik farkını alın.
:::

::: exercise exr:grd-unit-jobs {level=3}
$1, \dots, n$ birim işlerinin her biri 1 zaman alır. $j$ işinin son teslim zamanı $d_j$, cezası $w_j \ge 0$'dır ve ceza, iş $d_j$'den sonra bittiğinde ödenir. Bir iş kümesinin tüm işleri zamanında bitebiliyorsa kümeye bağımsız deyin. Bir $A$ kümesinin ancak ve ancak her $t$ için $|\{j \in A : d_j \le t\}| \le t$ ise bağımsız olduğunu, bu kümelerin bir matroid oluşturduğunu ve cezaya göre azalan sırayla çalışan açgözlü algoritmanın toplam cezayı en küçük yaptığını gösterin.
:::

::: exercise exr:grd-boruvka-tight {level=3}
$n = 2^k$ için, @alg:grd-boruvka algoritmasının tam olarak $k$ evreye ihtiyaç duyduğu, ağırlıkları farklı bir çizge verin. Sonra düzlemsel bir çizgede bir evrenin ardından paralel ayrıtların birleştirilmesiyle $O(n)$ ayrıtın korunabileceğini ve böylece algoritmanın tamamının düzlemsel çizgelerde $O(n)$ adım aldığını gösterin.
:::

::: exercise exr:grd-huffman-paper {level=4 source=huffman1952}
Huffman [@huffman1952] iletileri olasılık sırasına göre yazar ve optimal bir kodun koşullarını bir kurallar listesi olarak verir. Bu kuralları okuyun ve her kuralı @lem:grd-siblings ya da @thm:grd-huffman içindeki bir adımla eşleştirin. Sonra onun $D$ basamaklı kodları ele alışını izleyin ve bunu @exr:grd-ternary-huffman alıştırmasındaki durumda kontrol edin.
:::

::: exercise exr:grd-edmonds-paper {level=4 source=edmonds1971}
Edmonds [@edmonds1971], bir matroidin bağımsız kümelerinin dışbükey örtüsünü $x \ge 0$ ve her $A$ için $\sum_{e \in A} x_e \le r(A)$ eşitsizlikleriyle tanımlar. Açgözlü algoritmanın bunu nasıl ispatladığını okuyun. $U_{1,2}$ için çokgeni düzlemde çizerek kontrol edin.
:::

::: exercise exr:grd-rado-paper {level=4 source=rado1957}
Rado [@rado1957], ağırlığa göre azalan sırayla seçmenin, onun bağımsızlık aksiyomlarını sağlayan her sistem için işe yaradığını ispatlar. Aksiyomlarını okuyun ve @thm:grd-rado-edmonds teoreminin ilk yarısına karşılık gelen önermeyi bulun. Sonra @def:grd-matroid tanımındaki 3. özelliğin, $|J| = |I| + 1$ özel durumundan çıktığını gösterin.
:::

::: exercise exr:grd-gale-paper {level=4 source=gale1968}
Gale [@gale1968], bir matroidin açgözlü tabanının güçlü bir anlamda optimal olduğunu gösterir. Bu tabanın $r$'inci en iyi elemanı, en az herhangi bir bağımsız kümenin $r$'inci en iyi elemanı kadar iyidir. Bunu @thm:grd-rado-edmonds ispatının ilk yarısıyla karşılaştırın. Bunu, elemanların sırasını koruyan her ağırlık için açgözlü tabanın optimal olduğunu göstermek için kullanın.
:::

::: exercise exr:grd-mst-history {level=4 source=graham1985}
Graham ve Hell [@graham1985], en küçük kapsayan ağacın izini Borůvka [@boruvka1926] ve Jarník'e kadar sürer. Onların anlatımını okuyun. Borůvka'nın yöntemini @alg:grd-boruvka algoritmasının gösterimiyle yazın ve makalelerindeki $O(m \log \log n)$ adımda çalışan algoritmaları listeleyin.
:::

::: exercise exr:grd-english-compute {level=2 compute=true}
Halka açık bir arşivden bir roman gibi uzun bir İngilizce metin alın. 26 harfi ve boşluğu sayın; büyük küçük harf farkını ve diğer işaretleri yok sayın. `Huffman` ile bir Huffman kodu oluşturun ve harf başına bit cinsinden ortalama uzunluğunu, sabit bir kodun 5 bitiyle ve $H$ entropisiyle karşılaştırın.
:::
