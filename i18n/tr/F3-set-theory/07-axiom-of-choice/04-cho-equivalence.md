---
title: Denklik
source: content/F3-set-theory/07-axiom-of-choice/04-cho-equivalence.md
source_hash: "3f58613f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısım 7.2 ve 7.3, iyi sıralama teoremini ve Zorn lemmasını seçim aksiyomundan ispatladı. Bu kısım karşıtlarını ispatlar ve dördüncü bir önerme ekler: herhangi iki küme büyüklük bakımından karşılaştırılabilir. Dört ispatın hepsi ZF içinde çalışır ve varsayılan önermenin ötesinde seçim kullanılmaz.

::: proposition prop:cho-comparability (Karşılaştırılabilirlik iyi sıralamalar verir)
ZF üzerinde, herhangi iki $A$ ve $B$ kümesi için $A$'dan $B$'ye ya da $B$'den $A$'ya birebir bir fonksiyon olduğunu varsayın. O zaman her kümenin bir iyi sıralaması vardır.
:::

::: proof
$A$ bir küme olsun ve $h(A)$, @thm:crd-hartogs ile verilen Hartogs sayısı olsun. Tanım gereğince $h(A)$'dan $A$'ya birebir fonksiyon yoktur. Hipotez gereğince $A$'dan $h(A)$'ya birebir bir fonksiyon vardır. $i \colon A \to h(A)$ birebir olsun ve $a \prec b$ bağıntısını, ancak ve ancak $i(a) < i(b)$ ise sağlanacak biçimde tanımlayın. $i$ dönüşümü, $(A, \prec)$'den $h(A)$ ordinalinin bir alt kümesi üzerine bir izomorfizmadır. İyi sıralı bir kümenin alt kümesi iyi sıralıdır, bu yüzden $\prec$, $A$ üzerinde bir iyi sıralamadır.
:::

::: lean prop:cho-comparability
:::

İspat, seçim gerektirmeyen Hartogs teoremini kullanır. Hartogs, seçimsiz Zermelo aksiyomlarında çalıştı ve makalesi bu ispatı verir [@hartogs1915].

::: theorem thm:cho-equivalence (Seçim, iyi sıralama, Zorn ve karşılaştırılabilirlik) {lean="none: Lean always has the axiom of choice, so an equivalence over ZF has no Lean form, and each statement is a theorem of Lean"}
ZF üzerinde şu önermeler denktir.

1. Seçim aksiyomu.
2. İyi sıralama teoremi: her kümenin bir iyi sıralaması vardır.
3. Zorn lemması: her zincirinin bir üst sınırı olan her kısmi sıralı kümenin bir maksimal elemanı vardır.
4. Karşılaştırılabilirlik: herhangi iki $A$ ve $B$ kümesi için $A$'dan $B$'ye ya da $B$'den $A$'ya birebir bir fonksiyon vardır.
:::

::: proof
1'den 2'nin çıkması @thm:cho-well-ordering, 1'den 3'ün çıkması @thm:cho-zorn ile gösterilir.

2'den 1 çıkar. $\mathcal{F}$ boş olmayan kümelerden oluşan bir küme olsun ve $\prec$, $\bigcup \mathcal{F}$ üzerinde bir iyi sıralama olsun. $f(X)$, $X$'in $\prec$ altındaki en küçük elemanı olsun. O zaman $f$ bir seçim fonksiyonudur ve ayırma onu seçim kullanmadan tanımlar.

3'ten 1 çıkar. $\mathcal{F}$ boş olmayan kümelerden oluşan bir küme olsun. $P$, kısmi seçim fonksiyonlarının kümesi olsun: $\operatorname{dom} g \subseteq \mathcal{F}$ ve her $X \in \operatorname{dom} g$ için $g(X) \in X$ olan $g$ fonksiyonları. $P$'yi, ikililerin kümeleri olarak kapsama ile sıralayın. Boş fonksiyon $P$ içindedir. $P$ içindeki bir $C$ zinciri için $C$'nin herhangi iki elemanı, biri ötekini içerdiğinden, ikisinin de tanımlı olduğu yerde aynı değeri alır. Böylece $\bigcup C$ bir fonksiyondur, $P$ içindedir ve $C$'nin bir üst sınırıdır. Zorn lemması gereğince $P$'nin bir maksimal elemanı $g$ vardır. Bir $X \in \mathcal{F}$ için $X \notin \operatorname{dom} g$ olsaydı, bir $x \in X$ seçerdik. O zaman $g \cup \{(X, x)\}$, $P$ içinde ve $g$'den büyük olurdu. Demek ki $\operatorname{dom} g = \mathcal{F}$ ve $g$ bir seçim fonksiyonudur.

2'den 4 çıkar. $A$ ve $B$'nin iyi sıralamaları olsun. O zaman $|A|$ ve $|B|$ ordinaldir ve biri ötekinin alt kümesidir. $|A| \subseteq |B|$ ise $A \approx |A| \subseteq |B| \approx B$ olur, yani $A$'dan $B$'ye birebir bir fonksiyon vardır. Öbür durumda $B$'den $A$'ya birebir bir fonksiyon vardır.

4'ten 2'nin çıkması @prop:cho-comparability ile gösterilir.

Böylece 1, 2 ve 4 denktir ve 3, 1'e denktir. Bu, @fig:cho-opening içindeki bütün okları ispatlar.
:::

3'ten 1'in çıktığının ispatında “bir $x \in X$ seçin” adımı tek bir kümeden tek bir seçimdir ve hiçbir aksiyom gerektirmez (Kısım 7.1). Zorn lemması, sonsuz sayıda seçimi bir seferde yapar.

::: pitfall
Denklik ZF üzerinde geçerlidir, daha zayıf bir teoride geçerli değildir. Yukarıdaki ispatların her biri değiştirme ya da kuvvet kümesini kullanır. 1'den 2'nin çıktığının ispatı, sıra tiplerini toplamak için değiştirmeyi kullanan Hartogs teoremini kullanır. Yani teorem şunu söyler: ZF'nin öbür aksiyomları varken dört önermenin her biri ötekileri gerektirir.
:::

::: check chk:cho-equivalence
1. 3'ten 1'in çıktığının ispatında, kısmi seçim fonksiyonlarından oluşan bir zincirin birleşimi neden bir fonksiyondur?
2. Bölüm 6'daki @prop:crd-compare ispatı, herhangi iki kümenin büyüklüklerini karşılaştırmak için @thm:cho-equivalence içindeki hangi önermeye ihtiyaç duyar?
3. İyi sıralama teoremini varsayın. $\mathbb{R}$'nin boş olmayan alt kümeleri için bir seçim fonksiyonunu, $\mathbb{R}$'nin bir iyi sıralaması cinsinden verin.
:::
