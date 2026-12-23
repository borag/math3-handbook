---
title: "Kompakt bir grup üzerinde Fourier serileri"
source: content/G12-lie-groups/07-peter-weyl-theorem/06-pewe-plancherel.md
source_hash: "4a8e49c7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Çember üzerinde, $c_m = \int f(t)\,e^{-imt} \, \frac{dt}{2\pi}$ olmak üzere $f = \sum_m c_me^{imt}$'dir. $c_me^{imt}$ terimi, $f$'nin $e^{imt}$ karakteriyle evrişimidir ve formül bu biçimde her kompakt grup için geçerlidir.

$f \in L^2(G)$ ve $V \in \widehat G$ için Fourier katsayısı bir sayı değil, doğrusal bir dönüşümdür:
$$ \hat f(V) = \int_G f(g)\,g^{-1}|_V \, dg \colon V \to V . $$ {#eq:pewe-fourier-coefficient}
$\operatorname{tr}\big( x^{-1}g|_V \big) = \chi_V(x^{-1}g)$ olduğundan bu katsayı, karakterle evrişimi verir:
$$ (f * \chi_V)(g) = \int_G f(x)\,\chi_V(x^{-1}g) \, dx = \operatorname{tr}\big( \hat f(V)\,g|_V \big) . $$ {#eq:pewe-part}

::: theorem thm:pewe-plancherel (Fourier serisi ve norm) {lean="none: the proof needs the Peter-Weyl theorem, which this library has not stated yet"}
$G$ kompakt bir grup olsun.

1. Bütün $V \in \widehat G$ ve her $V$'nin bir $(e_i)$ ortonormal tabanı için $\sqrt{d_V}\,\langle e_i, ge_j \rangle$ fonksiyonları, $L^2(G)$'nin bir tam ortonormal sistemidir. $\widehat G$ kümesi sonlu ya da sayılabilirdir.
2. Her $V \in \widehat G$ için $f \mapsto d_V \, f * \chi_V$ dönüşümü, $L^2(G)$'nin $\mathcal{M}(V)$ üzerine ortogonal izdüşümüdür. Her $f \in L^2(G)$ için
$$ f = \sum_{V \in \widehat G} d_V \, f * \chi_V , $$ {#eq:pewe-series}
burada seri $L^2(G)$'de, hangi sırada olursa olsun, yakınsar.
3. $f, h \in L^2(G)$ için
$$ \lVert f \rVert^2 = \sum_{V \in \widehat G} d_V \operatorname{tr}\big( \hat f(V)^*\hat f(V) \big) , \qquad \widehat{f * h}(V) = \hat h(V)\,\hat f(V) . $$ {#eq:pewe-plancherel}
:::

::: proof
1\. @thm:pewe-orthogonality gereğince fonksiyonlar ortonormaldir. Bunların hepsine ortogonal olan bir fonksiyon, @thm:pewe-peter-weyl gereğince yoğun olan $\mathcal{R}(G)$'ye ortogonaldir. Demek ki $0$'dır. $C(G)$ uzayı maksimum normu için ayrılabilirdir (@cor:sw-separable), dolayısıyla $L^2(G)$ ayrılabilirdir ve içindeki bir ortonormal sistem en çok sayılabilirdir.

2\. @eq:pewe-character-convolution gereğince bu dönüşüm, $\mathcal{M}(V)$ üzerinde birim dönüşüm, $\widehat G$'de $V' \ne V$ için $\mathcal{M}(V')$ üzerinde $0$'dır. $\lVert f * \chi_V \rVert \le \lVert f \rVert\,\lVert \chi_V \rVert$ olduğundan süreklidir. $\mathcal{M}(V)$ üzerine ortogonal izdüşümün yoğun $\mathcal{R}(G)$ toplamı üzerindeki değerleri aynıdır, dolayısıyla iki dönüşüm eşittir. Seri, $f$'nin 1. maddedeki tam sistemde açılımıdır (@thm:hilb-parseval); her bloğun sonlu sayıdaki terimi bir araya getirilmiştir.

3\. $a_{ij}$, $A = \hat f(V)$'nin bir ortonormal tabandaki elemanları olsun. O zaman $\operatorname{tr}(Ag|_V) = \sum_{i,j} a_{ij}\,\langle e_j, ge_i \rangle$'dir. Ortogonallik gereğince normunun karesi $\sum_{i,j} |a_{ij}|^2/d_V = \operatorname{tr}(A^*A)/d_V$'dir. Demek ki $\lVert d_V \, f * \chi_V \rVert^2 = d_V\operatorname{tr}(A^*A)$'dır ve $V$ üzerinden toplam $\lVert f \rVert^2$'dir. İkinci formül için şurada $g = xy$ koyun:
$$ \int_G\int_G f(x)\,h(x^{-1}g)\,g^{-1}|_V \, dx \, dg = \int_G\int_G f(x)\,h(y)\,y^{-1}x^{-1}|_V \, dx \, dy = \hat h(V)\,\hat f(V) . $$
:::

@eq:pewe-plancherel içindeki ilk formül, kompakt bir grubun [Plancherel formülü]{.idx}dür. İkincisinde çarpanların sırası terstir. $N$ elemanlı sonlu bir grup için $L^2(G)$'nin boyutu $N$'dir, dolayısıyla 1. madde $\sum_V d_V^2 = N$ verir.

## Sınıf fonksiyonları

::: corollary cor:pewe-class-functions (Karakterler sınıf fonksiyonlarının bir tabanıdır) {lean="none: the proof needs the Peter-Weyl theorem, which this library has not stated yet"}
$f \in L^2(G)$ bir sınıf fonksiyonu olsun: her $x \in G$ için, hemen hemen her $g$ için $f(xgx^{-1}) = f(g)$'dir. O zaman $L^2(G)$'de
$$ f = \sum_{V \in \widehat G} \langle \chi_V, f \rangle\,\chi_V , \qquad \lVert f \rVert^2 = \sum_{V \in \widehat G} |\langle \chi_V, f \rangle|^2 . $$ {#eq:pewe-class-series}
Demek ki $V \in \widehat G$ olan $\chi_V$ karakterleri, $L^2(G)$'deki sınıf fonksiyonlarının uzayının bir tam ortonormal sistemidir.
:::

::: proof
$g \to x^{-1}gx$ değişken değiştirmesi $x\hat f(V)x^{-1} = \int f(g)\,(xgx^{-1})^{-1}|_V \, dg = \hat f(V)$ verir. Demek ki Schur lemması gereğince $\hat f(V)$ bir skalerdir. İzi $\int f\,\overline{\chi_V} \, dg = \langle \chi_V, f \rangle$'dir. Buradan $d_V \, f * \chi_V = d_V\operatorname{tr}(\hat f(V)\,g|_V) = \langle \chi_V, f \rangle\,\chi_V$ olur. Şimdi teoremin 1. ve 2. maddelerini kullanın.
:::

::: example ex:pewe-angle (Bir dönmenin açısı)
$f$, bir dönmenin $\theta \in [0, \pi]$ açısı olsun. Bu, $SO(3)$ üzerinde bir sınıf fonksiyonudur. $(1 - \cos\theta)/\pi$ yoğunluğu ve $\chi_{2l} = 1 + 2\cos\theta + \dots + 2\cos l\theta$ ile, $c_l = \langle \chi_{2l}, f \rangle$ katsayıları $\theta$ çarpı bir kosinüsün integralleridir. $(1 - \cos\theta)\chi_{2l} = \cos l\theta - \cos(l + 1)\theta$'da öteki bütün terimler birbirini götürür. $l \ge 1$ için $\int_0^\pi \theta\cos l\theta \, d\theta = ((-1)^l - 1)/l^2$'dir. Demek ki
$$ c_0 = \frac\pi2 + \frac2\pi , \qquad c_l = -\frac{2}{\pi l^2} \; (l \text{ tek sayı}) , \qquad c_l = \frac{2}{\pi(l + 1)^2} \; (l \ge 2 \text{ çift sayı}) . $$ {#eq:pewe-angle}
$c_0$ katsayısı ortalama açıdır: $2.2074$ radyan, yani $126.48^\circ$. Norm formülü bir kontroldür: $\sum_l c_l^2$, $\theta^2$'nin ortalaması olmalıdır; bu da $\frac{\pi^2}3 + 2 = 5.2899$'dur. $l \le 2$ olan terimler şimdiden $5.2830$ verir.
:::

## Pürüzsüz fonksiyonlar

$L^2(G)$'de yakınsaklık tek tek noktalar hakkında hiçbir şey söylemez. Bir Lie grubu üzerindeki pürüzsüz fonksiyonlar için daha fazlasını elde ederiz.

::: proposition prop:pewe-smooth-series (Düzgün yakınsaklık) {lean="none: the proof needs the Peter-Weyl theorem, which this library has not stated yet"}
$G$ kompakt bir Lie grubu ve $f \in C^\infty(G)$ olsun. O zaman @eq:pewe-series serisi $f$'ye düzgün yakınsar: her $\varepsilon > 0$ için öyle bir sonlu $F_0 \subseteq \widehat G$ kümesi vardır ki $S_Ff = \sum_{V \in F} d_V \, f * \chi_V$ ve her sonlu $F \supseteq F_0$ için $\lVert f - S_Ff \rVert_\infty \le \varepsilon$'dur. Aynısı, $X_1, \dots, X_m$ sol değişmez alanlar olmak üzere bütün $X_1 \cdots X_mf$ türevleri için geçerlidir.
:::

::: proof
*Adım 1: türevler.* Sol değişmez bir alan $(Xf)(g) = \frac{d}{dt}f(g\exp tX)\big|_{t=0}$ ile etki eder. @thm:gexp-continuous-smooth gereğince $\mathcal{M}(V)$'deki fonksiyonlar pürüzsüzdür. $\chi_V$ bir sınıf fonksiyonu olduğundan $(f * \chi_V)(g) = (\chi_V * f)(g) = \int \chi_V(x)\,f(x^{-1}g) \, dx$'tir. İntegralin altında $X$, $f$'ye etki eder, dolayısıyla $X(f * \chi_V) = (Xf) * \chi_V$'dir. Bu yüzden $XS_Ff = S_FXf$'dir ve aynısı birkaç alanın çarpımı için geçerlidir.

*Adım 2: maksimum için bir sınır.* $Y_1, \dots, Y_d$, sol değişmez alanların bir tabanı ve $d = \dim G$ olsun. Şu koşulu sağlayan bir $C$ sabitinin var olduğunu ileri sürüyoruz:
$$ \lVert u \rVert_\infty \le C\sum_{m=0}^d \sum_{i_1, \dots, i_m} \lVert Y_{i_1} \cdots Y_{i_m}u \rVert \qquad \text{şu fonksiyonların her biri için: } u \in C^\infty(G) . $$ {#eq:pewe-sobolev}
$G$'yi sonlu sayıda haritayla örtün ve fonksiyonlarının haritalarda kompakt destekleri olan bir $\psi_1, \dots, \psi_r$ [[smooth-partition-of-unity|pürüzsüz birimin ayrışımını]] alın (@thm:pou-partition-exists). Koordinatlarda $w = \psi_au$, $\mathbb{R}^d$ üzerinde kompakt destekli pürüzsüz bir fonksiyondur. Demek ki $w(x)$, $\partial_1 \cdots \partial_dw$'nin, her $i$ için $y_i \le x_i$ olan bütün $y$'ler üzerinden integralidir ve $|w(x)| \le \int_{\mathbb{R}^d} |\partial_1 \cdots \partial_dw| \, dy$'dir.

Haritada her $\partial_i$, $Y_1, \dots, Y_d$'nin pürüzsüz katsayılı bir bileşimidir. Demek ki $\partial_1 \cdots \partial_d(\psi_au)$, $m \le d$ ve $c$'ler haritada kompakt destekli pürüzsüz fonksiyonlar olmak üzere, $c\,Y_{i_1} \cdots Y_{i_m}u$ terimlerinin bir toplamıdır. Orada $dy$, pürüzsüz bir fonksiyon çarpı $dg$'dir. Demek ki integral en çok, bir sabit çarpı $\int |Y_{i_1} \cdots Y_{i_m}u| \, dg \le \lVert Y_{i_1} \cdots Y_{i_m}u \rVert$ integrallerinin toplamıdır. $\psi_1u, \dots, \psi_ru$ için sınırları toplayın.

*Adım 3.* $u = f - S_Ff$ alın. Adım 1 gereğince @eq:pewe-sobolev içindeki her terim, sonlu sayıdaki $h = Y_{i_1} \cdots Y_{i_m}f$ pürüzsüz fonksiyonlarından biri için $\lVert h - S_Fh \rVert$'dir. @thm:pewe-plancherel gereğince, $F$ uygun bir sonlu kümeyi içeriyorsa, bu normlar istediğimiz kadar küçüktür. Türevler için $f$ yerine $X_1 \cdots X_mf$ kullanın.
:::

::: check chk:pewe-plancherel
1. $U \in \widehat G$ olmak üzere $f = \chi_U$ için $\hat f(V)$'yi yazın.
2. $\lVert f \rVert^2 = \sum_V d_V\operatorname{tr}(\hat f(V)^*\hat f(V))$ eşitliği $G = U(1)$ için ne söyler?
3. $f \in C(G)$ olsun ve $V$ aşikâr olmamak üzere bütün $\mathcal{M}(V)$'lerdeki bütün $\varphi$'ler için $\int_G f\,\varphi \, dg = 0$ eşitliğini sağlasın. $f$ nedir?
:::
