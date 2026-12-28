---
title: Her kesimi geçen ağaçlar
source: content/C7-combinatorial-optimization/03-paths-trees/06-spst-cut-relaxation.md
source_hash: "be05b000"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Altı kasaba bir çevre yolu üzerindedir ve altı parçanın her birinin maliyeti 1'dir. Kasabaları birbirine bağlayan bir ağda, her kasaba grubundan dışarı çıkan bir yol bulunmalıdır. Yalnızca bunu isteyelim: her $U$ grubunun sınırından en az bir birim yol geçsin ve yolların kesirlerine de izin verilsin. O zaman her parçanın yarısı yeter. Kasabaların hepsini değil ama bazılarını çevreleyen kapalı bir eğri halkayı en az iki kez keser, dolayısıyla $\tfrac12 + \tfrac12 = 1$ birimle karşılaşır. Bedel 3'tür. Gerçek bir ağa beş parça gerekir ve maliyeti 5'tir. @fig:spst-cut-gap ikisini de gösterir.

::: figure fig:spst-cut-gap {fig=c7-spst-cut-gap width=0.85}
Birim maliyetli, altı kasabalı bir halka. Solda: her ayrıtın değeri $\tfrac12$'dir ve toplam 3'tür. Kesikli çizgi bir kasaba grubunu geri kalanlardan ayırır. İki ayrıtı geçer, dolayısıyla grubun sınırından bir birim geçer. Sağda: bir kapsayan ağacın beş ayrıtı vardır.
:::

## Kesim gevşetmesi

Bir çizgenin köşelerinden oluşan bir $U$ kümesi için $\delta(U)$, tam olarak bir ucu $U$'da olan ayrıtların kümesi olsun. Bu kısımda $G = (V, E)$, $n \ge 2$ köşeli ve $c \ge 0$ maliyetli bağlantılı bir çizgedir.
$$ \min cx \quad \text{kısıtlar:} \quad x \ge 0, \quad x(\delta(U)) \ge 1 \ \ (\emptyset \ne U \subsetneq V) $$ {#eq:spst-cut-relaxation}
programına, bir en ucuz kapsayan ağaç bulma probleminin **kesim gevşetmesi** (cut relaxation) denir. Bir kapsayan ağacın her kesimde bir ayrıtı vardır, dolayısıyla bu bir gevşetmedir (@def:gopt-relaxation) ve $r$ değeri en çok bir en ucuz ağacın maliyetidir. Halka, $r$'nin daha küçük olabileceğini gösterir. Ne kadar daha küçük?

Cevabı bir zaman resmiyle veriyoruz. $\tau = 0$'da bir saat başlatın. $\tau$ anında $c_e \le \tau$ olan bütün ayrıtlar açıktır. $\kappa(\tau)$, açık ayrıtlarla oluşan çizgenin bileşenlerinin sayısı olsun. Kruskal algoritmasının verdiği bir en ucuz $T$ ağacı, bu bileşenleri maliyeti $\tau$'dan büyük olan $\kappa(\tau) - 1$ ayrıtla bağlar. Her $e \in T$ ayrıtı 0'dan $c_e$'ye kadar olan $\tau$ anları için sayılır, dolayısıyla
$$ c(T) = \int_0^\infty (\kappa(\tau) - 1) \, d\tau . $$ {#eq:spst-clock}
Haritada 4 birim zaman boyunca 8 bileşen, sonra 1 birim zaman boyunca BDEGH, A, C ve F bileşenleri, sonra da bir bileşen vardır. Gerçekten $7 \cdot 4 + 3 \cdot 1 = 31$'dir.

::: proposition prop:spst-cut-gap (Kesim gevşetmesinin aralığı) {lean="none: Mathlib has no linear programs over graphs; checked by the Go tests"}
$G$, $n \ge 2$ köşeli ve $c \ge 0$ maliyetli bağlantılı bir çizge olsun. $T$ bir en ucuz kapsayan ağaç ve $r$, @eq:spst-cut-relaxation programının değeri olsun. O zaman
$$ r \le c(T) \le 2 \Bigl( 1 - \frac1n \Bigr) r . $$
$n$ ayrıtlı ve birim maliyetli döngü için ikinci eşitsizlik bir eşitliktir.
:::

::: proof
Birinci eşitsizlik gevşetmeden bellidir. Dual programda $\emptyset \ne U \subsetneq V$ olan her $U$ için bir $y_U \ge 0$ sayısı vardır. Bir $e$ ayrıtından geçen kesimlerin sayılarının toplamı en çok $c_e$'dir ve $\sum_U y_U$ en büyüktür. $y_U$, $U$'nun bir bileşen olduğu *sürenin yarısı* olsun. $\tau \ge c_e$ olan bir anda $e$'nin uçları aynı bileşendedir ve $e$ hiçbir kesimde değildir. $\tau < c_e$ olan bir anda $e$ ayrıtı en çok iki $U$ bileşeninin $\delta(U)$ kesimindedir. Demek ki $e$ için toplam en çok $2 \cdot \tfrac12 c_e = c_e$'dir ve $y$ olurludur. $\kappa(\tau) \ge 2$ olduğu sürece $\kappa(\tau) \le n$, dolayısıyla $\kappa(\tau) - 1 \le (1 - \tfrac1n) \kappa(\tau)$ olur. Buradan
$$ c(T) = \int_0^\infty (\kappa(\tau) - 1) \, d\tau \le \Bigl( 1 - \frac1n \Bigr) \int_{\kappa(\tau) \ge 2} \kappa(\tau) \, d\tau = 2 \Bigl( 1 - \frac1n \Bigr) \sum_U y_U \le 2 \Bigl( 1 - \frac1n \Bigr) r . $$
Son adım zayıf dualitedir (@prop:pldy-duality). Döngü için, her ayrıtta $x = \tfrac12$ olurludur ve her köşe için $y_{\{v\}} = \tfrac12$ dual programda olurludur. İkisinin de değeri $\tfrac n2$'dir, dolayısıyla $r = \tfrac n2$ olur. Ve $2 (1 - \tfrac1n) \tfrac n2 = n - 1 = c(T)$'dir.
:::

Bir saat çalışırken büyüyen ve ayrıtların bedelini ödeyen bileşenler: bu, başka problemlerde de işleyen bir yöntemdir. Bölüm 10 onu, yalnızca bazı köşe ikililerini bağlayan ağlar için kullanır.

::: example ex:spst-map-relaxation (Harita ve Bölüm 1'den kalan bir borç)
Haritada saat, toplamı $\tfrac12 (8 \cdot 4 + 4 \cdot 1) = 18$ olan bir $y$ verir. Demek ki $r \ge 18$'dir. Aslında $r = 19$'dur. Üst sınır için A, B, C, F, G, D, E, H turunun her yolunun yarısını alın. Her kesimde turun en az iki yolu vardır ve tur 38 km'dir. Alt sınır için $y_{\{A\}} = y_{\{F\}} = 3$, öbür altı kasaba için $y_{\{v\}} = 2$ ve $y_{\{C, F\}} = 1$ alın. Toplam $6 + 12 + 1 = 19$'dur. AC yolu $3 + 2 + 1 = 6$, FG yolu $3 + 2 + 1 = 6$, CF yolu $2 + 3 = 5$ öder; öbür dokuzunu kendiniz kontrol edebilirsiniz.

@sec:gopt-opening kısmında, hiçbir turun 38 km'den kısa olmadığının kısa bir ispatı yoktu. İşte ispat. Bir tur, kasabadan kasabaya en kısa rotalar boyunca gitse bile her kesimi en az iki kez geçer. Demek ki turun yarısı @eq:spst-cut-relaxation programında olurludur ve uzunluğunun yarısı en az 19'dur.
:::

## Bölüntüler

İspattaki yarım çarpanı, her ayrıtın iki ucu olduğu için kaybedildi. Her ayrıtı bir kez sayarsak onu geri alırız. $V$'nin boş olmayan $\lvert \mathcal{P} \rvert \ge 2$ sınıfa bir $\mathcal{P}$ bölüntüsü için $\delta(\mathcal{P})$, farklı sınıflar arasındaki ayrıtların kümesi olsun. Bir kapsayan ağaç sınıfları birbirine bağlar, dolayısıyla $\delta(\mathcal{P})$'de en az $\lvert \mathcal{P} \rvert - 1$ ayrıtı vardır. Halka ve onun tek köşeli altı sınıfı için bu, $x(E) \ge 5$ der ve yarımlardan oluşan vektör dışlanır.

::: theorem thm:spst-partition (Bölüntüler yeter) {lean="none: Mathlib has no polyhedra of spanning trees; checked by the Go tests"}
$G$, $n \ge 2$ köşeli bağlantılı bir çizge olsun ve $R$, şu sistemin çözümlerinin kümesi olsun:
$$ x \ge 0, \qquad x(\delta(\mathcal{P})) \ge \lvert \mathcal{P} \rvert - 1 \ \text{ şu koşuldaki her } \mathcal{P} \text{ bölüntüsü için: } \lvert \mathcal{P} \rvert \ge 2 . $$ {#eq:spst-partition-system}
O zaman her $c \ge 0$ için $\min \{cx : x \in R\}$, bir en ucuz kapsayan ağacın maliyetidir. Ayrıca $R$, $p$'nin kapsayan ağaç politopunda bulunduğu ve $q \in \mathbb{R}^E$, $q \ge 0$ olan bütün $p + q$ vektörlerinin kümesidir. $R$'nin köşeleri, kapsayan ağaçların geliş vektörleridir.
:::

::: proof
$c \ge 0$ olsun ve $T$ bir en ucuz kapsayan ağaç olsun. O zaman $\chi^T \in R$'dir. Dual programda her bölüntü için bir $y_{\mathcal{P}} \ge 0$ sayısı vardır. Bu sayı, bileşenlere bölüntünün $\mathcal{P}$ olduğu süre olsun. Bir $e$ ayrıtı yalnızca $\tau < c_e$ anlarında iki bileşenin arasındadır, dolayısıyla $e$ için toplam en çok $c_e$'dir. @eq:spst-clock gereğince değer $\sum_{\mathcal{P}} (\lvert \mathcal{P} \rvert - 1) y_{\mathcal{P}} = \int_0^\infty (\kappa(\tau) - 1) \, d\tau = c(T)$'dir. Demek ki zayıf dualite gereğince $\chi^T$ optimaldir.

$P$ kapsayan ağaç politopu ve $D$, $p + q$ vektörlerinin kümesi olsun. Her $\chi^T$, $R$'dedir ve daha büyük koordinatlar zarar vermez, dolayısıyla $D \subseteq R$ olur. @thm:lpsx-minkowski-weyl gereğince $D$, sonlu sayıda $ax \ge \beta$ eşitsizliğinin çözüm kümesidir. $x \in D$ ise her koordinatı istediğimiz kadar artırıp $D$'de kalabiliriz, dolayısıyla $a \ge 0$ olur. Birinci kısım gereğince $ax$'in $R$ üzerindeki minimumuna bir kapsayan ağaçla ulaşılır. Onun vektörü $D$'dedir, dolayısıyla minimum en az $\beta$'dır. Demek ki $R \subseteq D$ olur.

$x = p + q$ ve $q \ne 0$ ise $x$, $p$ ile $p + 2q$'nun orta noktasıdır, dolayısıyla bir köşe değildir. Bu yüzden $D$'nin bir köşesi $P$'dedir ve $P$'nin bir köşesidir; bu da bir $\chi^T$ vektörüdür. Tersine, bütün $x \in D$ vektörleri $x(E) \ge n - 1$ koşulunu sağlar ve eşitlik ancak ve ancak $P$'nin noktaları için geçerlidir. Demek ki $P$, $D$'nin bir yüzüdür ve $P$'nin köşeleri $D$'nin köşeleridir.
:::

::: pitfall pit:spst-negative-edge (Negatif maliyetler)
Bu kısımdaki iki programda da her $x$ çözümü ve $\lambda \ge 0$ için $x + \lambda \chi^{\{e\}}$ de bir çözümdür. Bir ayrıtın maliyeti negatifse, bir en ucuz kapsayan ağaç var olduğu hâlde programlar sınırsızdır. @eq:spst-tree-system sisteminde $x(E) = n - 1$ denklemi vardır ve sistem bütün maliyetler için işler. Bölüntüleri negatif maliyetlerle kullanmak için önce bütün maliyetlere aynı sayıyı ekleyin. Bu, her kapsayan ağacın maliyetini aynı miktarda değiştirir.
:::

::: check chk:spst-cut-relaxation
1. $n$ köşeli ve birim maliyetli tam çizge için kesim gevşetmesinin değeri nedir?
2. $G$, herhangi $c \ge 0$ maliyetleri olan bir ağaç olsun. Kesim gevşetmesinin hiçbir şey kaybettirmediğini gösterin. Birim maliyetli bir üçgende ne kadar kaybettirir?
3. @prop:spst-cut-gap içindeki sınırı, harita için $r = 19$ ile doğrulayın.
:::
