---
title: "Peter-Weyl teoremi"
source: content/G12-lie-groups/07-peter-weyl-theorem/04-pewe-theorem.md
source_hash: "cd663ec9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdiye kadar, kompakt bir grubun aşikâr temsilden başka indirgenemez bir temsili olup olmadığını bilmiyoruz. $T_k$ operatörlerinin özuzayları bunlardan yeterince verecektir. Önce böyle bir özuzaydaki her fonksiyonun bir matris katsayısı olduğunu gösteririz.

::: lemma lem:pewe-finite (Sonlu boyutlu fonksiyon uzayları) {lean="none: this library has not stated it yet"}
$F$, $G$ üzerindeki sürekli fonksiyonların, bütün $a \in G$ için $R_aF \subseteq F$ olan sonlu boyutlu bir uzayı olsun. O zaman her $f \in F$, $G$'nin $F$ üzerindeki bir temsilinin bir matris katsayısıdır.
:::

::: proof
$a \mapsto R_ah$ dönüşümü maksimum normu için süreklidir, dolayısıyla $a \mapsto R_a|_F$ bir temsildir. Bu temsil, $L^2(G)$'nin sürekli fonksiyonlar üzerinde pozitif tanımlı olan iç çarpımı için üniterdir. $F$ üzerindeki $h \mapsto h(e)$ doğrusal formu, bir $v \in F$ ile $h(e) = \langle v, h \rangle$'dir. Buradan
$$ f(g) = (R_gf)(e) = \langle v, R_gf \rangle . $$ {#eq:pewe-evaluation}
:::

Kompakt bir grup için **Peter-Weyl teoremi** (Peter-Weyl theorem) üç maddeden oluşur.

::: theorem thm:pewe-peter-weyl (Peter ve Weyl) {lean="none: the proof needs the spectral theorem for compact self-adjoint operators, which Mathlib does not have"}
$G$ kompakt bir grup olsun.

1. $\mathcal{R}(G)$, maksimum normu için $C(G)$'de yoğundur.
2. $\mathcal{R}(G)$, $L^2(G)$'de yoğundur.
3. $G$'deki her $g \ne e$ için $G$'nin, $g$'nin üzerinde birim dönüşüm olarak etki etmediği indirgenemez bir temsili vardır.
:::

::: proof
1\. $f \in C(G)$ ve $\varepsilon > 0$ olsun. @lem:pewe-narrow gereğince, $k(g^{-1}) = k(g)$ ve $\lVert k * f - f \rVert_\infty \le \varepsilon$ olan sürekli gerçek bir $k$ vardır. $T_k$ operatörü kompakt ve öz-eşleniktir (@lem:pewe-compact). $\lambda_1, \lambda_2, \dots$, onun $0$'dan farklı, sonlu ya da sonsuz sayıdaki, birbirinden farklı özdeğerleri, $E_1, E_2, \dots$ de özuzayları olsun. @thm:cst-spectral gereğince her $E_j$ sonlu boyutludur ve
$$ f = f_0 + \sum_j f_j , \qquad T_kf_0 = 0 , \quad f_j \in E_j , $$ {#eq:pewe-expansion}
burada seri $L^2(G)$'de yakınsar.

$f_j = \lambda_j^{-1}\,k * f_j$ olduğundan $E_j$ uzayı sürekli fonksiyonlardan oluşur. $T_k$, $R_a$ ile değişmeli olduğundan $E_j$ her $R_a$ altında değişmezdir. Demek ki @lem:pewe-finite gereğince $E_j \subseteq \mathcal{R}(G)$'dir.

$s_n = f_0 + f_1 + \dots + f_n$ olsun. O zaman $T_ks_n = \lambda_1f_1 + \dots + \lambda_nf_n$, $\mathcal{R}(G)$'dedir. $s_n$'nin düzgün yakınsadığını ileri sürmüyoruz. Ama @prop:pewe-convolution önermesinin 1. maddesi şunu verir:
$$ \lVert k * f - T_ks_n \rVert_\infty = \lVert k * (f - s_n) \rVert_\infty \le \lVert k \rVert\,\lVert f - s_n \rVert \to 0 . $$
Demek ki büyük $n$ için $\lVert f - T_ks_n \rVert_\infty \le 2\varepsilon$'dur. Yalnızca sonlu sayıda özdeğer varsa son $s_n$'yi alın.

2\. @thm:rmk-cc-dense gereğince $C(G)$, $L^2(G)$'de yoğundur ve $\lVert \cdot \rVert \le \lVert \cdot \rVert_\infty$'dur.

3\. $g$'nin her indirgenemez temsil üzerinde birim dönüşüm olarak etki ettiğini varsayın. O zaman her temsil üzerinde de böyle etki eder ve bütün $\varphi \in \mathcal{R}(G)$ için $\varphi(g) = \varphi(e)$'dir. 1\. madde gereğince bütün $f \in C(G)$ için $f(g) = f(e)$ elde ederiz. $e$'ye uzaklık sürekli bir fonksiyondur, dolayısıyla $g = e$'dir.
:::

Her temsil fonksiyonu, indirgenemez temsillerin katsayılarının bir toplamıdır. Demek ki $\mathcal{R}(G)$, $V \in \widehat G$ üzerinden $\mathcal{M}(V)$ uzaylarının toplamıdır. @thm:pewe-orthogonality gereğince bu uzaylar ikişer ikişer ortogonaldir. 2\. madde, toplamlarının $L^2(G)$'de yoğun olduğunu söyler (@fig:pewe-blocks).

::: figure fig:pewe-blocks {fig=g12-pewe-blocks width=0.95}
Kare bloklardan oluşan bir dizi olarak $L^2(G)$ uzayı: her $V \in \widehat G$ için, kenarı $d_V$ olan bir blok. Bir bloğun küçük kareleri $\sqrt{d_V} \, \langle e_i, ge_j \rangle$ fonksiyonlarıdır. Üstte: $G = U(1)$. Altta: $V_0, V_1, V_2, V_3, \dots$ ile $G = SU(2)$.
:::

::: example ex:pewe-circle-theorem (Çember)
$G = U(1)$ için temsil fonksiyonları trigonometrik polinomlardır (@ex:pewe-circle-coefficients). Demek ki teorem, bunların $2\pi$ periyotlu sürekli fonksiyonlar içinde ve $L^2$'de yoğun olduğunu söyler. Bu, Weierstrass teoremidir (@cor:sw-trigonometric) ve $e^{imt}$ fonksiyonlarının tamlığının nedenidir (@thm:hilb-trig-complete).
:::

::: example ex:pewe-p-adic ($p$-sel tam sayılar)
$a \in \mathbb{Z}$ ve $n \ge 0$ için $x \mapsto e^{2\pi iax/p^n}$ dönüşümü bir $\mathbb{Z}_p \to U(1)$ homomorfizmasıdır; burada $x$, $p^n$ modülünde sayılır. Bu fonksiyonlar, $p^n\mathbb{Z}_p$ alt gruplarının yan kümeleri üzerinde sabit olan fonksiyonları gerer. Bunlar indirgenemez temsillerin hepsidir, çünkü ek bir temsil yoğun bir alt uzaya ortogonal olurdu. $\mathbb{Z}_p$'nin her temsili bir $p^n\mathbb{Z}_p$ üzerinde aşikârdır.
:::

::: remark rem:pewe-matrix-groups (Matris grupları)
$G$, $U(n)$'nin kapalı bir alt grubu olsun. $g$ matrisinin elemanları $\mathbb{C}^n$'nin katsayılarıdır ve $G$'nin noktalarını ayırır. @prop:pewe-algebra gereğince $\mathcal{R}(G)$, sabitleri ve eşlenikleri içeren bir cebirdir. Demek ki @thm:sw-complex 1. maddeyi hemen verir. Bizim ispatımız, verilmiş matrislere gerek duymaz.
:::

::: check chk:pewe-theorem
1. İspat, $0$ özdeğerinin dışarıda bırakılmasını nerede kullanır?
2. $G$ sonsuz olsun. $G$'nin, hiçbir ikisi izomorf olmayan sonsuz sayıda indirgenemez temsili olduğunu gösterin.
3. $f \in C(G)$ bütün matris katsayılarına ortogonal olsun. $f$ nedir?
:::
