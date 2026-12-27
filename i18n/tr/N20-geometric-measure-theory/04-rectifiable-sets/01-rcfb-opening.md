---
title: Aynı uzunlukta iki küme
source: content/N20-geometric-measure-theory/04-rectifiable-sets/01-rcfb-opening.md
source_hash: "bb7c9b7d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kümenin uzunluğu ne kadardır? Hausdorff ölçüsü, düzlemin her alt kümesi için bir cevap verir. Ama aynı uzunluktaki iki küme küçük ölçeklerde farklı görünebilir. Bu bölüm, noktalarının hemen hemen her birinde bir doğru ya da bir düzlem gibi görünen sonlu uzunluklu kümeleri ve $m$ boyutunda sonlu alanlı kümeleri bulur.

Bir eğriyle başlayın. Koch eğrisi, oranı $\frac13$ olan dört benzerliğin çekicisidir. $k$'ninci aşaması, uzunluğu $(\frac43)^k$ olan, $4^k$ doğru parçasından oluşan bir yoldur. @thm:haus-self-similar gereğince eğrinin boyutu $\log 4/\log 3 = 1.2619$ olur ve eğrinin her yayı, bütün eğrinin küçük bir kopyasını içerir. Bu yüzden @thm:haus-jump gereğince her yayın uzunluğu sonsuzdur. Bir eğrinin bir uzunluğu olması gerekmez ve bu eğrinin hiçbir küçük parçasının da uzunluğu yoktur.

Şimdi uzunluğu olan bir küme alın.

::: definition def:rcfb-four-corner (Dört köşeli küme)
$C$, $\sum_{j \ge 1} a_j 4^{-j}$ biçimindeki, basamakları $a_j \in \{0, 3\}$ olan bütün sayıların kümesi olsun. $F = C \times C \subset \mathbb{R}^2$ kümesine **dört köşeli Cantor kümesi** (four-corner Cantor set) denir.
:::

$F$ harfi bütün bölümde bu anlamı korur. Başka bir deyişle: birim kareyi $16$ eşit kareye bölün ve köşelerdeki dördünü tutun. Tuttuğunuz her karede aynısını tekrar tekrar yapın. $k$ adımdan sonra, kenarı $4^{-k}$ olan $4^k$ kapalı kare vardır; bunlar *$k$ düzeyindeki kareler*dir. Birleşimleri $F_k$ *aşama*sıdır ve $F = \bigcap_k F_k$ kompakttır. @fig:rcfb-opening, Koch eğrisinin yanında üç aşamayı gösteriyor. $F$ kümesi, oranı $\frac14$ olan dört benzerliğin çekicisidir. $k$ düzeyindeki her $Q$ karesi için $F \cap Q$ parçası, $F$'nin $4^{-k}$ oranlı bir kopyasıdır.

::: example ex:rcfb-two-bounds (Dört köşeli kümenin uzunluğu)
*Üstten.* $k$ düzeyindeki $4^k$ kare $F$'yi örter ve her birinin çapı $\sqrt2 \cdot 4^{-k}$'dir. Burada $s = 1$ ve $\omega_1 2^{-1} = 1$ olduğundan @eq:hcov-hausdorff eşitliğindeki sabit $1$'dir. Çapların toplamı her $k$ için $\sqrt2$'dir. Dolayısıyla $\mathcal{H}^1(F) \le \sqrt2 = 1.4142\ldots$

*Alttan.* Cauchy ve Schwarz eşitsizliği gereğince $h(x, y) = x + 2y$ dönüşümünün Lipschitz sabiti $\sqrt5$'tir. $a, b \in \{0, 3\}$ basamakları için $a + 2b$ sayısı dört değer alır: $0, 3, 6, 9$, yani $3c$, burada $c \in \{0, 1, 2, 3\}$. Böylece şunu elde ederiz:
$$ h(F) = \Big\{ 3 \sum_{j \ge 1} c_j 4^{-j} : c_j \in \{0, 1, 2, 3\} \Big\} = [0, 3] , $$ {#eq:rcfb-onto}
çünkü $[0, 1]$ aralığındaki her sayının $4$ tabanında bir açılımı vardır. @prop:haus-lipschitz gereğince $3 = \mathcal{H}^1(h(F)) \le \sqrt5 \, \mathcal{H}^1(F)$ buluruz, dolayısıyla $\mathcal{H}^1(F) \ge \frac{3}{\sqrt5} = 1.3416\ldots$
:::

Demek ki $F$'nin uzunluğu pozitif ve sonludur, boyutu da $1$'dir. Uzunluğu $\mathcal{H}^1(F)$ olan bir doğru parçasının ölçüsü de aynıdır. Bu iki kümeyi birbirinden ayıran nedir?

Bir cevap büyüteçtir. Doğru parçası, bir iç noktasının yakınında her zaman bir doğru gibi görünür. $F$ kümesi ise $4^k$ kat büyütüldükten sonra aynı görünür: yine dört köşe, ama hiçbir zaman bir doğru değil. İkinci cevap bir gölgedir. Bir doğru parçasının gölgesi, bir tek yön dışında her yönde pozitif uzunluktadır. $F$'nin gölgesinin ise hemen hemen her yönde $0$ uzunluğunda olduğunu göreceğiz; oysa $(1, 2)$ yönündeki gölgesi tam bir aralıktır.

Bölümün ana sonucu, bu iki örneğin tipik olduğunu söyler. $\mathcal{H}^m$ ölçüsü sonlu olan her küme iki parçanın birleşimidir. Parçalardan biri, sıfır ölçülü bir küme farkıyla, $C^1$ sınıfından sayılabilir sayıda yüzeyle örtülür ve hemen her yerde teğet düzlemleri vardır. Öbür parça, böyle her yüzeyle sıfır ölçülü bir kümede kesişir.

::: check chk:rcfb-opening
1. $F$ için $k$ düzeyinde kaç kare gerekir ve bunların kenarlarının toplamı nedir?
2. @eq:rcfb-onto eşitliği neden $\mathcal{H}^1(F) \ge 3$ olduğunu göstermez?
3. Orijinden geçen öyle bir doğru bulun ki $F$'nin bu doğru üzerine izdüşümü, doğrunun sıfır ölçülü bir kümesi olsun.
:::
