---
title: "Alıştırmalar"
source: content/G12-lie-groups/07-peter-weyl-theorem/exercises.md
source_hash: "c8020cfb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:pewe-circle {level=1}
@thm:pewe-peter-weyl, @thm:pewe-plancherel ve @cor:pewe-class-functions ifadelerini $G = U(1)$ için, $2\pi$ periyotlu fonksiyonlar üzerine ifadeler olarak yazın.
:::

::: exercise exr:pewe-su2-entries {level=1}
$SU(2)$ üzerinde $0 \le \eta \le \frac\pi2$ olmak üzere $a = \cos\eta \, e^{i\xi}$ ve $b = \sin\eta \, e^{i\zeta}$ yazın. O zaman $\mu_G$, $\frac1{4\pi^2}\sin 2\eta \, d\eta \, d\xi \, d\zeta$'dır. Dört $a$, $-\bar b$, $b$, $\bar a$ elemanı için @eq:pewe-orthogonality formülünü bu integrallerle kontrol edin.
:::

::: exercise exr:pewe-tensor {level=1}
$\mathcal{M}(V \otimes W)$'nin, $\varphi \in \mathcal{M}(V)$ ve $\psi \in \mathcal{M}(W)$ olan $\varphi\psi$ çarpımlarının germesi olduğunu gösterin. $SU(2)$ için $\mathcal{M}(\mathbb{C}^2 \otimes \mathbb{C}^2)$'nin bir tabanını bulun.
:::

::: exercise exr:pewe-character-convolution {level=1}
$V, V' \in \widehat G$ olsun. $\chi_V * \chi_{V'}$'yü hesaplayın. Karakterlerin germesinde $f * f = f$ olan bütün $f$'leri bulun.
:::

::: exercise exr:pewe-abelian {level=2}
Kompakt $G$ grubunun bütün indirgenemez temsillerinin boyutu $1$ olsun. $G$'nin değişmeli olduğunu gösterin.
:::

::: exercise exr:pewe-finite {level=2}
$G$, $N$ elemanlı ve $c$ eşlenik sınıflı sonlu bir grup olsun. $\sum_{V \in \widehat G} d_V^2 = N$ olduğunu ve $\widehat G$'nin $c$ elemanı olduğunu gösterin. Üç nesnenin permütasyonları için $d_V$'leri bulun.
:::

::: exercise exr:pewe-cp2 {level=2}
$H \cong U(2)$, $SU(3)$'ün, $\mathbb{CP}^2 = SU(3)/H$ olacak biçimde, $\mathbb{C}\mathbf{e}_3$ doğrusunu koruyan alt grubu olsun. $\mathcal{P}_k$, $\mathbb{C}^3$ üzerinde $z$'de $k$. dereceden ve $\bar z$'de $k$. dereceden homojen olan polinomların uzayı, $\mathcal{H}_k$ de $\sum_i \frac{\partial^2p}{\partial z_i\partial\bar z_i} = 0$ olan $p \in \mathcal{P}_k$'lerin alt uzayı olsun.

1. $\mathcal{P}_k = \mathcal{H}_k \oplus |z|^2\mathcal{P}_{k-1}$ ve $\dim\mathcal{H}_k = (k + 1)^3$ olduğunu gösterin.
2. $\dim\mathcal{P}_k^H = k + 1$ olduğunu gösterin.
3. $L^2(\mathbb{CP}^2)$'nin $\mathcal{H}_k$ uzaylarının ortogonal toplamı olduğu ve her birinin indirgenemez olduğu sonucunu çıkarın.
:::

::: exercise exr:pewe-random-angle {level=2}
Her adımda eksen düzgün dağılımlıdır; açı ondan bağımsızdır ve $[0, \pi]$ üzerindeki yoğunluğu $w$'dir. $r_l$ çarpanlarını bulun. Düzgün dağılımlı bir açı için bunlar nedir? Sınırı @ex:pewe-quarter ile karşılaştırın. Hangi $w$ için $l \ge 1$ olan bütün $r_l$'ler $0$'a eşittir?
:::

::: exercise exr:pewe-countable {level=2}
$G$ kompakt bir Lie grubu olsun. $C(G)$'de yoğun olan, sayılabilir bir fonksiyon kümesi bulmak için sadık bir temsil kullanın. $L^2(G)$'nin sayılabilir bir tam ortonormal sistemi olduğu sonucunu çıkarın.
:::

::: exercise exr:pewe-infinite-torus {level=2}
$G$, sayılabilir sonsuz çoklukta çemberin çarpımı olsun. $\widehat G$'yi bulun ve $G$'nin sadık temsili olmadığını gösterin.
:::

::: exercise exr:pewe-even {level=2}
$\rho \colon SU(2) \to SO(3)$ çift örtü olsun. $\varphi \mapsto \varphi \circ \rho$'nun, $\mathcal{R}(SO(3))$'ten $\psi(-g) = \psi(g)$ olan bütün $\psi \in \mathcal{R}(SU(2))$'lerin, yani $S^3$ üzerindeki çift fonksiyonların kümesine birebir örten bir dönüşüm olduğunu gösterin. Tek olan fonksiyonlarda hangi $V_m$'ler bulunur?
:::

::: exercise exr:pewe-limit {level=3}
$G$ kompakt bir grup olsun. Her $G/N_j$ kompakt bir Lie grubuna izomorf ve $\bigcap_j N_j = \{e\}$ olacak biçimde kapalı normal $N_1 \supseteq N_2 \supseteq \cdots$ alt gruplarının var olduğunu gösterin. $g \mapsto (gN_1, gN_2, \dots)$'nin, $x_j \in G/N_j$ olan ve bütün $j$'ler için $x_{j+1}$'in $x_j$'ye gittiği bütün $(x_j)$ dizilerinin grubu üzerine, $G$'den bir izomorfizma olduğunu gösterin.
:::

::: exercise exr:pewe-uniform {level=3}
Kompakt bir $G$ grubundaki bir $x_1, x_2, \dots$ dizisi, her $f \in C(G)$ için $\frac1N\sum_{n \le N} f(x_n) \to \int_G f \, dg$ ise düzgün dağılımlıdır. Bunun, ancak ve ancak aşikâr olmayan her indirgenemez temsilin her $\varphi$ matris katsayısı için $\frac1N\sum_{n \le N} \varphi(x_n) \to 0$ ise geçerli olduğunu gösterin. Hangi $x \in U(1)$ için $x, x^2, x^3, \dots$ düzgün dağılımlıdır?
:::

::: exercise exr:pewe-dense {level=3}
1. $SU(2)$'nin tek bir elemanının kuvvetlerinin $SU(2)$'de hiçbir zaman yoğun olmadığını gösterin.
2. $a = \frac15(3 + 4i)$ ve $b = \frac15(3 + 4j)$ birim kuaterniyonlar olsun. $n \ge 1$ için $(3 + 4i)^n - (3 + 4i)$'nin koordinatlarının $5$'e bölündüğünü, dolayısıyla $a^n \ne 1$ olduğunu gösterin. $a$ ve $b$'nin kuvvetlerinin çarpımlarının $SU(2)$'de yoğun olduğunu gösterin.
:::

::: exercise exr:pewe-tannaka {level=4 source=tannaka1939}
Kompakt bir $G$ grubunun temsilleri $G$'yi belirler. $G$'nin her $V$ temsili için bir $u_V \colon V \to V$ doğrusal dönüşümü, şunlar sağlanacak biçimde verilmiş olsun:

- her $S \colon V \to V'$ $G$-dönüşümü için $Su_V = u_{V'}S$,
- $u_{V \otimes V'} = u_V \otimes u_{V'}$, $u_{\overline V} = \overline{u_V}$ ve aşikâr temsil için $u_{\mathbb{C}} = 1$.

Bütün $V$'ler için $u_V = g|_V$ olan tam olarak bir $g \in G$ bulunduğunu gösterin. Tek bir $V$ ile başlayın: $u_V$, $G$'nin $\rho(G)$ görüntüsünde değilse, $\rho(G)$'yi $\rho(G)u_V$'den, elemanların ve eşleniklerinin bir polinomuyla ayırın.
:::

::: exercise exr:pewe-planes {level=4 source=rosenthal1994}
$\mathbb{R}^n$'de düzgün dağılımlı rastgele bir düzlem seçin ve bu düzlemde, her yönde $\frac12$ olasılıkla, sabit tutulan bir $\theta \in (0, \pi]$ açısı kadar dönün. Bunu bağımsız olarak yineleyin. $T_m$, $m$ adımdan sonra çarpımın izi ve $a = 1 - \cos\theta$ olsun.

1. $T_m$'nin ortalamasının $n(1 - \frac{2a}n)^m$ olduğunu gösterin.
2. $\mathbb{C}^n \otimes \mathbb{C}^n$'nin $\mathbb{C}$, $\Lambda^2$ ve izi $0$ olan simetrik matrisler parçalarından $T_m^2$'nin ortalamasını bulun.
3. $c > 0$ olsun ve $m$, $\frac{n(\log n - c)}{2a}$'nın tam kısmı olsun. $n \to \infty$ iken dağılımın $\mu_{SO(n)}$'e $d_{TV}$ uzaklığının alt limitinin en az $1 - 8e^{-2c}$ olduğunu gösterin. Demek ki yaklaşık $\frac{n\log n}{2(1 - \cos\theta)}$ adım gereklidir.
:::

::: exercise exr:pewe-sixty {level=2 compute=true}
Her dönmenin açısı $60^\circ$ olsun. İlk $12$ $r_l$ çarpanını ve $n = 1, \dots, 10$ için $\frac12\sqrt{B_n}$ sınırını hesaplayın. Sınıra göre kaç dönmeden sonra uzaklık en çok $0.05$'tir? $90^\circ$'lik dönmelerle karşılaştırın.
:::

::: exercise exr:pewe-lean {level=1 lean=true}
$G$, karmaşık bir $V$ uzayı üzerinde, bütün $g$'lerin sabit bıraktığı tek vektörün $0$ olduğu bir $\rho$ temsili olan sonlu bir grup olsun. Her $f$ doğrusal formu ve her $v \in V$ için $\sum_g f(\rho(g)v) = 0$ olduğunu Lean'de ispatlayın.
:::

::: lean exr:pewe-lean
:::
