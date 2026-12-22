---
title: Ağlar ve filtreler tek bir teoridir
source: content/G1-topology/08-filters-nets/04-fil-nets-filters.md
source_hash: "3d8cf271"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Son iki kısım aynı teoremleri iki kez ispatladı. Bu kısım nedenini gösteriyor: her ağ bir filtre verir, her filtre bir ağ verir ve ikisinin limitleri ile kümelenme noktaları aynıdır.

*Bir ağın filtresi.* $(x_d)_{d \in D}$, $X$ içinde bir ağ olsun. Bu ağın *kuyrukları* $T_d = \{ x_e : e \ge d \}$ kümeleridir. Kuyruklar boş değildir ve $f$, $d$ ile $d'$ için bir üst sınırsa $T_d \cap T_{d'} \supseteq T_f$ olur. Böylece kuyruklar bir filtre tabanı oluşturur ve bu tabanın filtresi ağın *kuyruk filtresi*dir. Bir $A$ kümesi ancak ve ancak bir kuyruk içeriyorsa, yani ağ sonunda $A$ içindeyse bu filtrededir. @fig:fil-tails düzlemdeki bir dizinin kuyruklarını gösteriyor.

::: figure fig:fil-tails {fig=g1-fil-tails width=0.85}
Orijine doğru sarmal çizerek yaklaşan $x_n = (1/n) (\cos n, \sin n)$ dizisinin kuyrukları. $T_1$, $T_3$ ve $T_6$ kuyrukları dıştan içe doğru koyulaşan tonlarla çizilmiştir ve her birinin dışbükey örtüsü gösterilmiştir. Her kuyruk bir sonrakini içerir ve orijin çevresindeki her disk bir kuyruk içerir; kesik çizgili disk $T_6$'yı içerir.
:::

*Bir filtrenin ağı.* $\mathcal{F}$, $X$ üzerinde bir filtre olsun. $D_{\mathcal{F}}$, $A \in \mathcal{F}$ ve $x \in A$ olan $(x, A)$ ikililerinin kümesi olsun ve $B \subseteq A$ olduğunda $(x, A) \le (y, B)$ yazalım. Bu bağıntı yansıyan ve geçişkendir. $(x, A)$ ve $(y, B)$ ikililerinin, boş olmayan $A \cap B$ kümesindeki herhangi bir $z$ için, bir üst sınırı vardır: $(z, A \cap B)$. Yani $D_{\mathcal{F}}$ yönlendirilmiş bir kümedir. $\mathcal{F}$'nin *ağı*, $D_{\mathcal{F}}$ ile indislenen $x_{(x, A)} = x$ ağıdır. İndisi bir nokta ve onu içeren büyük bir küme taşır; daha sonraki bir indisin büyük kümesi daha küçüktür.

::: theorem thm:fil-nets-filters (Ağlar ve filtreler)
1. Bir ağ ancak ve ancak kuyruk filtresi $x$'e yakınsıyorsa $x$'e yakınsar; $x$ ancak ve ancak ağın kuyruk filtresinin bir kümelenme noktasıysa ağın bir kümelenme noktasıdır.
2. Bir $\mathcal{F}$ filtresinin ağının kuyruk filtresi $\mathcal{F}$'dir.
3. Bir filtre ancak ve ancak ağı $x$'e yakınsıyorsa $x$'e yakınsar ve ikisinin kümelenme noktaları aynıdır.
4. Bir alt ağın kuyruk filtresi, ağın kuyruk filtresini içerir.
:::

::: proof
1. Ağ, her $N \in \mathcal{N}(x)$ içinde sonunda bulunuyorsa $x$'e yakınsar; yani her $N$ kuyruk filtresindedir. Her $N$ her $T_d$ kuyruğuyla kesişiyorsa $x$ ağın kümelenme noktasıdır. Filtrenin her üyesi bir kuyruk içerir, bu yüzden bu, her $N$'nin filtrenin her üyesiyle kesişmesine denktir.

2. $\mathcal{F}$'nin ağının $(x, A)$ indisindeki kuyruğu, bir $B \in \mathcal{F}$ için $y \in B \subseteq A$ olan $y$ noktalarının kümesidir. $B = A$ alınca bu küme $A$ olur. Yani kuyruklar tam olarak $\mathcal{F}$'nin üyeleridir ve $\mathcal{F}$'yi üretirler.

3. Bu, madde 1 ve 2'den çıkar.

4. Bu @exr:fil-nets-filters-proof alıştırmasıdır.
:::

::: lean thm:fil-nets-filters
:::

Demek ki iki dil aynı şeyleri söylüyor ve birindeki her teoremin diğerinde bir ispatı var. @fig:fil-correspondence aralarındaki iki dönüşümü çiziyor. Filtrelerden ağlara ve geri dönen dönüşüm, madde 2 gereğince aynı filtreyi verir. Ağlardan filtrelere ve geri dönen dönüşüm yeni indisli yeni bir ağ verir; bu ağın kuyruk filtresi aynıdır, dolayısıyla limitleri de aynıdır.

::: figure fig:fil-correspondence {fig=g1-fil-correspondence width=0.9}
Ağlar ile filtreler arasındaki iki dönüşüm. Bir ağ kuyruk filtresine gider ve bir filtre, $x \in A \in \mathcal{F}$ olan $(x, A)$ ikilileriyle indislenen ağına gider. Filtrelerden ağlara ve geri dönüş birim dönüşümdür. Ağlardan filtrelere ve geri dönüş, aynı kuyruk filtresine sahip bir ağ verir.
:::

Tablo, bir $(x_d)_{d \in D}$ ağı ve onun $\mathcal{F}$ kuyruk filtresi için iki dilin sözcüklerini sıralıyor.

| Ağlar | Filtreler |
| --- | --- |
| ağ sonunda $A$ içindedir | $A \in \mathcal{F}$ |
| ağ sık sık $A$ içindedir | $A$, $\mathcal{F}$'nin her üyesiyle kesişir |
| $x_d \to x$ | $\mathcal{N}(x) \subseteq \mathcal{F}$ |
| $x$ bir kümelenme noktasıdır | her $A \in \mathcal{F}$ için $x \in \overline{A}$ |
| bir alt ağ | daha ince bir filtre |
| $(f(x_d))$ ağı | $f(\mathcal{F})$ görüntü filtresi |
| evrensel bir ağ (@sec:fil-ultrafilters) | bir ultrafiltre |

Her dilin kendi kullanımları vardır. Ağlar dizilere benzer, bu yüzden N3'ten gelen bir ispat, $n$ yerine $d$ okununca çoğu zaman ağlarla bir ispata dönüşür. Filtreler $\mathcal{P}(X)$'in alt kümeleridir, bu yüzden $X$ üzerindeki filtreler içerme ile sıralı bir küme oluşturur ve Zorn lemması maksimal olanları bulur. $X$ içindeki ağlar bir küme oluşturmaz, çünkü indis kümeleri istediğimiz kadar büyük olabilir. Filtreler ayrıca daha az seçim gerektirir: @thm:fil-closure-nets teoremi her komşulukta bir nokta seçti, @thm:fil-closure-filters teoreminin 1. maddesi ise hiçbir şey seçmedi. Bu nedenlerle Bourbaki ve sonra Mathlib limitlerin dili olarak filtreleri aldı; birçok analist ise ağları kullanır.

::: check chk:fil-nets-filters
1. $[0, \omega_1]$ içindeki $(\alpha)_{\alpha < \omega_1}$ ağının kuyruk filtresi nedir? Yakınsar mı?
2. Bir indisten itibaren $a$ değerinde sabit olan bir ağın kuyruk filtresini bulun.
3. $\mathbb{R}$ içinde $\mathcal{F} = \mathcal{N}(0)$ olsun. $\mathcal{F}$'nin ağında $(1, (-2, 2))$ indisinden sonra gelen bir indis verin.
:::
