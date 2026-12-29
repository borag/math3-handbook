---
title: "Holomorf fonksiyonlar demetinin kohomolojisi"
source: content/N15-several-complex-variables/10-stein-manifolds/04-stei-dolbeault.md
source_hash: "3b43bfdb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

[[sheaf-cohomology|Demet kohomolojisi]] injektif ya da gevşek çözülümlerle tanımlanır ve kimse bunlarla hesap yapmaz. $\mathcal{O}$ için diferansiyel formlarla bir çözülüm isteriz. Bu işe yarar, çünkü pürüzsüz fonksiyonlar kesme fonksiyonlarıyla kesilebilir, dolayısıyla pürüzsüz nesnelerin demetlerinin pozitif derecelerde kohomolojisi yoktur.

::: lemma lem:stei-fine (Pürüzsüz fonksiyonlar üzerinde modüller) {lean="none: Mathlib has sheaf cohomology, but not this vanishing"}
$X$ pürüzsüz bir manifold, $\mathcal{C}^\infty$ onun pürüzsüz karmaşık fonksiyonlarının demeti ve $\mathcal{F}$ bir $\mathcal{C}^\infty$-modülleri demeti olsun. O zaman her açık $U \subseteq X$ ve her $q \ge 1$ için $H^q(U, \mathcal{F}) = 0$'dır.
:::

::: proof
Açık $V$ için $\mathcal{G}(V) = \prod_{x \in V} \mathcal{F}_x$ olsun. Bu demet [[flasque-sheaf|gevşektir]], bir $\mathcal{C}^\infty$-modülüdür ve $\mathcal{F}$'yi içerir. $\pi : \mathcal{G} \to \mathcal{Q}$ izdüşümüyle $\mathcal{Q} = \mathcal{G}/\mathcal{F}$ olsun. $\pi : \mathcal{G}(U) \to \mathcal{Q}(U)$'nun örten olduğunu gösterelim.

$s \in \mathcal{Q}(U)$ olsun. $U$'nun bir $(U_i)$ açık örtüsü ve $U_i$ üzerinde $\pi(g_i) = s$ olan $g_i \in \mathcal{G}(U_i)$ kesitleri vardır. $(\chi_i)$, $U$ üzerinde $\operatorname{supp}\chi_i \subseteq U_i$ olan birimin pürüzsüz bir ayrışımı olsun (@thm:pou-partition-exists). $\chi_ig_i$ kesiti $U_i \setminus \operatorname{supp}\chi_i$ üzerinde $0$'dır, dolayısıyla onu $0$ ile $U$'ya genişletebiliriz. $g = \sum_i \chi_ig_i$ toplamı yerel sonludur. $\pi$, $\mathcal{C}^\infty$ üzerinde doğrusal olduğundan $\pi(g) = \sum_i \chi_is = s$'dir.

@thm:drvf-flasque gereğince $q \ge 1$ için $H^q(U, \mathcal{G})$ grupları $0$'dır. Demek ki @eq:drvf-sheaf-long uzun tam dizisi $H^1(U, \mathcal{F}) = 0$'ı ve $q \ge 1$ için $H^{q + 1}(U, \mathcal{F}) \cong H^q(U, \mathcal{Q})$'yu verir. $\mathcal{Q}$ demeti de bir $\mathcal{C}^\infty$-modülüdür, dolayısıyla $q$ üzerinden tümevarım ispatı bitirir.
:::

::: theorem thm:stei-dolbeault (Dolbeault) {lean="none: Mathlib has no forms of type (p, q) on complex manifolds"}
$X$ bir karmaşık manifold ve $p, q \ge 0$ olsun. O zaman, $\mathcal{E}^{p, -1} = 0$ olmak üzere,
$$ H^q(X, \Omega^p) \cong \frac{\{\omega \in \mathcal{E}^{p, q}(X) : \bar\partial\omega = 0\}}{\bar\partial\mathcal{E}^{p, q - 1}(X)} , $$ {#eq:stei-dolbeault}
geçerlidir. Özel olarak $H^q(X, \mathcal{O})$, $(0, q)$ türünden $\bar\partial$-kapalı formların uzayının, tam olanlara (exact) göre bölüm uzayıdır.
:::

::: proof
$\bar\partial$ dönüşümleriyle $0 \to \Omega^p \to \mathcal{E}^{p, 0} \to \mathcal{E}^{p, 1} \to \dots$ demet dizisine bakalım. Tanım gereğince $\Omega^p$ ilk $\bar\partial$'nin çekirdeğidir. Her noktanın, bir haritanın bir polidisk üzerine götürdüğü bir komşuluğu vardır ve orada $q \ge 1$ olan $(p, q)$ türünden her kapalı form @cor:hart-polydisc gereğince tamdır. Demek ki dizi saplar üzerinde tamdır. @lem:stei-fine gereğince $\mathcal{E}^{p, q}$ demetleri asikliktir. @thm:drvf-acyclic gereğince böyle bir çözülüm $H^q(X, \Omega^p)$'yi hesaplar.
:::

@eq:stei-dolbeault içindeki bölüm uzayı, $X$'in $H^{p, q}(X)$ **Dolbeault kohomolojisi**dir (Dolbeault cohomology). $(p, q)$ türünden form bulunmadığından $q > n$ için $H^q(X, \Omega^p) = 0$'ı hemen verir. Bir polidisk için @cor:hart-polydisc, $q \ge 1$ olan bütün $H^q$'ların $0$ olduğunu gösterir. Sözde dışbükey bir açık küme üzerinde $\bar\partial u = f$'yi çözmeyi Bölüm 5'ten biliyoruz, ama $q \ge 2$ için çözümlerimizin pürüzsüz olmayabilir. İkinci bir çözülüm bu sorunu giderir.

::: corollary cor:stei-vanishing (Sözde dışbükey açık kümeler) {lean="none: rests on thm:dbar-higher"}
$\Omega \subseteq \mathbb{C}^n$ sözde dışbükey olsun. O zaman bütün $q \ge 1$'ler için $H^q(\Omega, \mathcal{O}) = 0$'dır.
:::

::: proof
Açık $V \subseteq \Omega$ için $\mathcal{L}^q(V)$, $V$ üzerinde, katsayıları ve distribüsyonlar anlamındaki $\bar\partial u$'nun katsayıları $L^2_{\mathrm{loc}}(V)$'de olan $(0, q)$ türünden $u$ formlarının uzayı olsun. Bu bir demettir. Bir $\mathcal{C}^\infty$-modülüdür, çünkü şu geçerlidir:
$$ \bar\partial(\chi u) = \bar\partial\chi \wedge u + \chi\,\bar\partial u . $$ {#eq:stei-product}
Bunu distribüsyonlar için ispatlamak üzere $v \in L^2_{\mathrm{loc}}(V)$ ve $\beta$ bir test fonksiyonu olsun. O zaman şu geçerlidir:
$$ -\int \chi v \, \bar\partial_j\beta \, d\lambda = -\int v \, \bar\partial_j(\chi\beta) \, d\lambda + \int v \, (\bar\partial_j\chi)\beta \, d\lambda = \langle \chi\,\bar\partial_jv + (\bar\partial_j\chi)v, \, \beta\rangle . $$

$0 \to \mathcal{O} \to \mathcal{L}^0 \to \mathcal{L}^1 \to \dots$ dizisi tamdır. $\mathcal{L}^0$'da bu @lem:dbar-weyl lemmasıdır: $L^2_{\mathrm{loc}}$'da olan ve $\bar\partial u = 0$'ı sağlayan bir fonksiyon holomorftur. $1 \le q \le n$ olan $\mathcal{L}^q$'da $f$, bir yuvar üzerinde kapalı bir kesit olsun. Yuvar sözde dışbükeydir, dolayısıyla @cor:dbar-local gereğince katsayıları $L^2_{\mathrm{loc}}$'da olan ve $\bar\partial u = f$'yi sağlayan bir $u$ vardır. Buna göre $u$, $\mathcal{L}^{q - 1}$'in bir kesitidir. $q > n$ için demet $0$'dır.

@lem:stei-fine ve @thm:drvf-acyclic gereğince $H^q(\Omega, \mathcal{O})$, $\mathcal{L}^q(\Omega)$'nın kapalı elemanlarının uzayının $\bar\partial\mathcal{L}^{q - 1}(\Omega)$'ya göre bölüm uzayıdır. Şimdi @cor:dbar-local sonucunu $\Omega$'nın kendisi üzerinde uygularız. Bu, bölüm uzayının $0$ olduğunu söyler.
:::

İki çözülüm de aynı grubu hesaplar. Demek ki @thm:stei-dolbeault şimdi sonucun ilk bakışta söylediğinden daha çoğunu verir: $\Omega$ üzerinde $(0, q)$ türünden *pürüzsüz* bir kapalı $f$ formu için, her $q \ge 1$'de, $\bar\partial u = f$ olan *pürüzsüz* bir $u$ vardır.

## Laurent serileriyle iki hesap

@thm:plsh-holomorphy gereğince her holomorfluk bölgesi sözde dışbükeydir. Özel olarak $\mathbb{C}$'deki açık kümelerin çarpımları sözde dışbükeydir. Bir açık örtünün bütün kümeleri ve bunların bütün sonlu kesişimleri sözde dışbükey açık kümelere biholomorfsa açık örtünün kompleksi @cor:grss-leray-cover gereğince $H^q$'yu hesaplar. $U$ ve $V$'den oluşan bir açık örtü için bu şu demektir:
$$ H^1(U \cup V, \mathcal{O}) \cong \mathcal{O}(U \cap V)/\bigl(\mathcal{O}(U) + \mathcal{O}(V)\bigr) , \qquad H^q(U \cup V, \mathcal{O}) = 0 \quad (q \ge 2) . $$ {#eq:stei-two-sets}

::: example ex:stei-projective-line (Projektif doğru)
$\mathbb{P}^1$'i, $z$ koordinatlı $U = \mathbb{C}$ ve $1/z$ koordinatlı $V = \mathbb{P}^1 \setminus \{0\}$ ile örtün. İkisi de $\mathbb{C}$'nin kopyasıdır. $U \cap V = \mathbb{C} \setminus \{0\}$ üzerindeki bir fonksiyon bir $\sum_k c_kz^k$ Laurent serisidir. $k \ge 0$ olan kısım $U$ üzerinde, $k < 0$ olan kısım $V$ üzerinde holomorftur. Demek ki $H^1(\mathbb{P}^1, \mathcal{O}) = 0$'dır. B teoremi, böyle grupların bir Stein manifoldu üzerinde $0$ olduğunu söyleyecek. Burada $\mathbb{P}^1$ Stein olmadığı hâlde grup $0$'dır.
:::

::: example ex:stei-punctured (Orijinsiz düzlem)
$\Omega = \mathbb{C}^2 \setminus \{0\}$, $U = \{z \ne 0\}$ ve $V = \{w \ne 0\}$ olsun. @thm:hart-laurent gereğince her $f \in \mathcal{O}(U \cap V)$,
$$ f = \sum_{(i, j) \in \mathbb{Z}^2} c_{ij}z^iw^j $$ {#eq:stei-laurent}
serisidir ve bu seri $\{zw \ne 0\}$'ın her kompakt alt kümesi üzerinde normal yakınsar. $j \ge 0$ olan terimler $U$'nun kompakt alt kümeleri üzerinde normal yakınsar, çünkü $|w|^j$, $|w|$ ile büyür. Demek ki toplamları $\mathcal{O}(U)$'dadır. Aynı şekilde $i \ge 0$ ve $j < 0$ olan terimlerin toplamı $\mathcal{O}(V)$'dedir. Tersine, $\mathcal{O}(U)$'nun fonksiyonlarının yalnızca $j \ge 0$ olan, $\mathcal{O}(V)$'ninkilerin yalnızca $i \ge 0$ olan terimleri vardır. Katsayılar tek türlü belirlidir. Demek ki @eq:stei-two-sets şunu verir:
$$ H^1(\Omega, \mathcal{O}) \cong \Bigl\{\sum_{i, j \ge 1} c_{ij}z^{-i}w^{-j} \text{, şunların hepsi için yakınsak: } z, w \ne 0\Bigr\} . $$ {#eq:stei-punctured}
Üsler @fig:stei-punctured içindedir. $i, j \ge 1$ olan $z^{-i}w^{-j}$'lerin sınıfları doğrusal bağımsızdır, dolayısıyla grup sonsuz boyutludur. Her sınıf, bunların sonlu toplamlarının yerel düzgün limiti olan bir fonksiyonla verilir. Özel olarak @ex:stei-obstruction içindeki $1/(zw)$'nin sınıfı $0$ değildir. Bu, $a_1z + a_2w = 1$'in $\Omega$ üzerinde çözümü olmadığını yeniden ispatlar.

@thm:stei-dolbeault içinde $1/(zw)$'ye hangi form karşılık gelir? $N = |z|^2 + |w|^2$ ile şu geçerlidir:
$$ \frac{1}{zw} = \frac{\bar w}{zN} + \frac{\bar z}{wN} , \qquad \bar\partial\Bigl(\frac{\bar w}{zN}\Bigr) = -\bar\partial\Bigl(\frac{\bar z}{wN}\Bigr) = \frac{\bar z \, d\bar w - \bar w \, d\bar z}{N^2} . $$ {#eq:stei-kernel}
Birinci terim $U$ üzerinde, ikincisi $V$ üzerinde pürüzsüzdür. Demek ki sınıf, uzlaşımlara bağlı bir işaret farkıyla, @eq:hart-form içindeki forma karşılık gelir. Orada bu formun hiçbir $u$ için $\bar\partial u$ olmadığını başka bir yoldan görmüştük.
:::

::: figure fig:stei-punctured {fig=n15-stei-punctured width=0.7}
$z^iw^j$ Laurent tek terimlilerinin $(i, j)$ üsleri. $j \ge 0$ olanlar $U = \{z \ne 0\}$ üzerinde, $i \ge 0$ olanlar $V = \{w \ne 0\}$ üzerinde holomorftur. $i, j \le -1$ çeyreğindeki dolu noktalar geriye kalır. Bunlar $H^1(\mathbb{C}^2 \setminus \{0\}, \mathcal{O})$'yu verir.
:::

::: check chk:stei-dolbeault
1. @lem:stei-fine bir karmaşık manifold üzerindeki $\mathcal{O}$'ya neden uygulanamaz?
2. $\{zw \ne 0\}$ üzerindeki $(z + w)^2/(z^2w^2)$ fonksiyonunun $H^1(\mathbb{C}^2 \setminus \{0\}, \mathcal{O})$'daki sınıfını bulun.
3. $H^2(\mathbb{P}^1, \mathcal{O})$ ve $H^2(\mathbb{C}^2 \setminus \{0\}, \mathcal{O})$'yu hesaplayın.
:::
