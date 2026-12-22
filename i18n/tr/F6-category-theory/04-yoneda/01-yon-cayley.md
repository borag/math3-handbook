---
title: Cayley teoremi yeniden
source: content/F6-category-theory/04-yoneda/01-yon-cayley.md
source_hash: "971f31ff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki eski sonuç, bir yapıyı kümelerden yapılmış bir yapının içine yerleştirir. Cayley teoremi bir grubu bir permütasyonlar grubunun içine yerleştirir. Bir kısmi sıralı küme, kapsama ile sıralanmış kendi alt kümelerinin içine yerleşir. Bu kısım her iki sonucu kategoriler diliyle okur ve aynı şeyin her kategori için işleyip işlemediğini sorar.

## Gruplar

$G$ bir grup olsun. $g \in G$ için sol çarpma $\lambda_g \colon G \to G$, $h \mapsto g h$ fonksiyonudur. Cayley teoremi (A3, @thm:act-cayley), $g \mapsto \lambda_g$ fonksiyonunun $G$'den, $G$'nin birebir örten fonksiyonlarının grubu $S_G$'ye birebir bir homomorfizma olduğunu söyler. Bu bir homomorfizmadır, çünkü $\lambda_g \lambda_k (h) = g k h = \lambda_{gk}(h)$. Birebir olması da $\lambda_g(1) = g$ olmasından gelir. @fig:yon-cayley, $S_3$'ün iki elemanı $s$ ve $t$ için $\lambda_s$ ve $\lambda_t$ dönüşümlerini çizer.

$g \mapsto \lambda_g$ fonksiyonunun görüntüsünün kesin bir betimlemesi vardır. $k \in G$ için $\rho_k \colon G \to G$, $h \mapsto h k$ sağ çarpması olsun.

::: theorem thm:yon-cayley (Cayley teoremi, kesin biçim)
$G$ bir grup olsun. Bir $\sigma \colon G \to G$ birebir örten fonksiyonu, ancak ve ancak bir $g \in G$ için $\sigma = \lambda_g$ ise her sağ çarpma ile değişmelidir, yani her $k \in G$ için $\sigma \circ \rho_k = \rho_k \circ \sigma$ olur. O zaman $g = \sigma(1)$ olur. Dolayısıyla $G$, $G$'nin bütün sağ çarpmalarla değişmeli olan birebir örten fonksiyonlarının grubuna izomorftur.
:::

::: proof
Önce $\lambda_g(h k) = g h k = \lambda_g(h) k$ olur, yani $\lambda_g \circ \rho_k = \rho_k \circ \lambda_g$. Tersine, $\sigma$ bütün $\rho_k$ ile değişmeli olsun ve $g = \sigma(1)$ olsun. Her $k \in G$ için
$$ \sigma(k) = \sigma(\rho_k(1)) = \rho_k(\sigma(1)) = g k = \lambda_g(k) . $$
Böylece $\sigma = \lambda_g$ olur ve $g$, $\sigma$ tarafından $\sigma(1)$ olarak belirlenir. Cayley teoremiyle birlikte, $g \mapsto \lambda_g$, $G$'den bu birebir örten fonksiyonlar grubunun üzerine bir izomorfizmadır.
:::

::: lean thm:yon-cayley
:::

İspat, $\sigma$'yı tek bir değerden, $\sigma(1)$'den bulur, çünkü sağ çarpmalar $1$'i her elemana taşır. Bu adım Yoneda lemmasının kalbidir.

## Kısmi sıralı kümeler

$(P, \le)$ bir kısmi sıralı küme olsun. $y \le x$ ve $x \in D$ olduğunda $y \in D$ oluyorsa, $D \subseteq P$ alt kümesine *aşağı küme* (down-set) denir. $x \in P$ için $\mathord{\downarrow} x = \{ y \in P : y \le x \}$ kümesi bir aşağı kümedir ve $x$'in aşağı kümesi adını alır.

::: proposition prop:yon-down-sets (Aşağı küme gömmesi)
$P$ bir kısmi sıralı küme olsun. Her $x, x' \in P$ için ancak ve ancak $\mathord{\downarrow} x \subseteq \mathord{\downarrow} x'$ ise $x \le x'$ olur. Dolayısıyla $x \mapsto \mathord{\downarrow} x$, $P$'den, $P$'nin kapsama ile sıralanmış aşağı kümeleri içindeki görüntüsünün üzerine bir kısmi sıralı küme izomorfizmasıdır.
:::

::: proof
$x \le x'$ olsun. $y \le x$ ise geçişkenlikle $y \le x'$ olur, yani $\mathord{\downarrow} x \subseteq \mathord{\downarrow} x'$. Tersine, $x \le x$ olduğundan $x \in \mathord{\downarrow} x$ olur, bu yüzden $\mathord{\downarrow} x \subseteq \mathord{\downarrow} x'$ ise $x \le x'$ çıkar. Fonksiyon birebirdir, çünkü $\mathord{\downarrow} x = \mathord{\downarrow} x'$ ise $x \le x'$ ve $x' \le x$ olur, dolayısıyla $x = x'$.
:::

::: lean prop:yon-down-sets
:::

@fig:yon-down-sets, $12$'nin bölenlerini bölünebilirlik ile sıralanmış olarak gösterir (@ex:cat-divisors). Bu kısmi sıralı kümenin $10$ aşağı kümesi vardır. Bunların altısı $\mathord{\downarrow} x$ biçimindedir, diğer dördü, örneğin $\{1, 2, 3\}$, bu biçimde değildir.

::: figure fig:yon-down-sets {fig=f6-yon-down-sets width=0.85}
Solda: $12$'nin bölenleri, bölünebilirlik ile sıralanmış. Sağda: bu kısmi sıralı kümenin $10$ aşağı kümesi, kapsama ile sıralanmış; bir eleman ekleyen her kapsama için bir ayrıt var. Vurgu renginde gösterilen altı $\mathord{\downarrow} x$ aşağı kümesi, soldaki kısmi sıralı kümenin bir kopyasını oluşturur. Program aşağı kümeleri listeler, $10$ tane olduklarını kontrol eder ve ancak ve ancak $\mathord{\downarrow} x \subseteq \mathord{\downarrow} x'$ ise $x$'in $x'$'i böldüğünü kontrol eder.
:::

## Soru

Her iki sonuç da bir nesneye, ona giden morfizmalar üzerinden bakar. Tek nesnesi $\ast$ olan $\mathsf{B}G$ kategorisinde morfizmalar $G$'nin elemanlarıdır ve $\lambda_g$, solda $g$ ile bileşkedir. $P$ kısmi sıralı kümesinin kategorisinde ancak ve ancak $y \le x$ ise bir $y \to x$ morfizması vardır, bu yüzden $\mathord{\downarrow} x$, $x$'e bir morfizması olan nesnelerin kümesidir.

Genel bir $\mathcal{C}$ kategorisinde, bir $X$ nesnesine giden morfizmalar, her $Y$ nesnesi için bir tane olmak üzere $\operatorname{Hom}(Y, X)$ kümeleridir. Bölüm 2'ye göre bunlar $\operatorname{Hom}(-, X) \colon \mathcal{C}^{\mathrm{op}} \to \mathsf{Set}$ hom-funktörünü oluşturur (@def:fnt-hom-functors). Bu bölüm iki soru sorar.

1. $X$, $X \mapsto \operatorname{Hom}(-, X)$ ile, $G$'nin $S_G$'ye ve $P$'nin aşağı kümelerine girdiği gibi, hiçbir şey kaybetmeden $\mathcal{C}^{\mathrm{op}} \to \mathsf{Set}$ funktörlerinin bir kategorisine girer mi?
2. @thm:yon-cayley ispatında, sağ çarpmalarla değişmeli olan bir fonksiyon $1$'deki değeri ile belirlenir. Bu adımın genel biçimi nedir?

@sec:yon-lemma kısmındaki Yoneda lemması ikinci soruyu, @sec:yon-embedding kısmındaki Yoneda gömmesi birinci soruyu yanıtlar: evet.

::: check chk:yon-cayley
1. Toplama ile yazılan $\mathbb{Z}/4$ içinde, dört elemanın $\lambda_1$ permütasyonunu bir devir olarak yazın.
2. $S_3$'ün, her sol çarpma ile değişmeli olan ama bir sol çarpma olmayan bir birebir örten fonksiyonunu bulun.
3. $12$'nin bölenlerinde $\mathord{\downarrow} 6$ kümesini yazın ve $\mathord{\downarrow} x$ biçiminde olmayan bir aşağı küme bulun.
:::
