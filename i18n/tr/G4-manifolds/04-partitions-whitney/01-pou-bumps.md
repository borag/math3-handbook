---
title: Tümsek fonksiyonları
source: content/G4-manifolds/04-partitions-whitney/01-pou-bumps.md
source_hash: "ff93a279"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 2, bir manifold üzerinde bir noktanın yakınında $1$, ondan uzakta $0$ olan bir fonksiyon kurdu (@lem:tgt-bump). Bu bölümde, nerede $1$ ve nerede $0$ olacaklarını denetleyebildiğimiz bu türden çok sayıda fonksiyon gerekiyor. Bu kısım, hepsinin kendisinden yapıldığı tek değişkenli fonksiyonları ve $\mathbb{R}^n$ üzerindeki tümsek fonksiyonlarını bir araya getirir.

## 0'da düz olan bir fonksiyon

$g$ fonksiyonu şöyle tanımlansın:
$$ g(t) = \begin{cases} e^{-1/t} , & t > 0 , \\ 0 , & t \le 0 . \end{cases} $$ {#eq:pou-flat}
$t > 0$ için $g$ fonksiyonu pozitif ve pürüzsüzdür ve $t \to \infty$ iken $g(t) \to 1$ olur. $t \le 0$ için $g$ fonksiyonu $0$'dır. Soru, iki formülün buluştuğu $t = 0$ noktasında ne olduğudur. N1 bunu $e^{-1/x^2}$ fonksiyonu için yanıtladı (@ex:tay-flat) ve ispat burada küçük değişikliklerle işe yarar.

::: lemma lem:pou-flat (0'da bütün türevleri 0 olan pürüzsüz bir fonksiyon)
@eq:pou-flat ile verilen $g$ fonksiyonu $\mathbb{R}$ üzerinde pürüzsüzdür ve her $k \ge 0$ için $g^{(k)}(0) = 0$ olur. $t > 0$ için şu eşitlik geçerlidir:
$$ g^{(k)}(t) = p_k(1/t) \, e^{-1/t} , $$
burada $p_0 = 1$ ve $p_{k+1}(s) = s^2 \big( p_k(s) - p_k'(s) \big)$ olur. Her $p_k$, $2k$ dereceli bir polinomdur.
:::

::: proof
$t > 0$ için $s = 1/t$ yazalım. Bu durumda $ds/dt = -s^2$ olur. $g^{(k)}(t) = p_k(s) e^{-s}$ ise zincir kuralı şunu verir:
$$ g^{(k+1)}(t) = -s^2 \big( p_k'(s) - p_k(s) \big) e^{-s} = p_{k+1}(s) \, e^{-s} . $$
Bu, formülü $t > 0$ için tümevarımla ispatlar ve $p_{k+1}$'in derecesi $2 + \deg p_k$ olur. $t < 0$ için bütün türevler $0$'dır.

$t = 0$ noktasında $g^{(k)}(0) = 0$ olduğunu tümevarımla gösteririz. $k = 0$ için bu, tanımdır. $g^{(k)}(0) = 0$ olsun. Soldan fark bölümü $\big( g^{(k)}(t) - g^{(k)}(0) \big)/t$, $t < 0$ için $0$'dır. Sağdan fark bölümü için şunu elde ederiz:
$$ \frac{g^{(k)}(t)}{t} = s \, p_k(s) \, e^{-s} \longrightarrow 0 \qquad (t \to 0^+, \ s \to \infty) , $$
çünkü $e^{s}$, $s$'nin her polinomundan daha hızlı büyür. Böylece $g^{(k+1)}(0) = 0$ olur. Aynı limit, $t \to 0^+$ iken $g^{(k+1)}(t) \to 0$ olduğunu da gösterir, dolayısıyla her türev $0$'da süreklidir.
:::

::: lean lem:pou-flat
:::

İlk polinomlar $p_1(s) = s^2$ ve $p_2(s) = s^4 - 2s^3$'tür. Böylece $t > 0$ için $g'(t) = e^{-1/t}/t^2$ ve $g''(t) = (1 - 2t) e^{-1/t}/t^4$ olur. @fig:pou-bump (a) $g$, $g'$ ve $g''$ fonksiyonlarını çizer. Üçü de $0$'da eksenden o kadar yavaş ayrılır ki hiçbir türev köşeyi göremez.

$g$ fonksiyonunun $0$'daki Taylor serisi $0$'dır ve $g$, $t > 0$ için $0$ değildir. Dolayısıyla $g$ pürüzsüzdür ama $0$'da analitik değildir. Bu bir kusur değildir. Bir aralık üzerinde analitik olan ve daha küçük bir açık aralıkta sıfır olan bir fonksiyon, bütün aralıkta sıfırdır. Yani analitik bir fonksiyon, bir noktanın yakınında $1$ ve başka bir noktanın yakınında $0$ olamaz. Bu yüzden tümsek fonksiyonları, analitik olmayan pürüzsüz fonksiyonlar olmak zorundadır. Pürüzsüz manifoldlar teorisinin analitik fonksiyonları değil pürüzsüz fonksiyonları kullanmasının ana nedeni budur.

## Pürüzsüz bir basamak

$g$'den, $[0, 1]$ üzerinde $0$'dan $1$'e yükselen ve başka yerlerde sabit olan pürüzsüz bir fonksiyon kurarız.

::: lemma lem:pou-step (Pürüzsüz bir basamak)
$h$ fonksiyonu şöyle tanımlansın:
$$ h(t) = \frac{g(t)}{g(t) + g(1 - t)} . $$ {#eq:pou-step}
Bu durumda $h$ fonksiyonu $\mathbb{R}$ üzerinde pürüzsüzdür, $t \le 0$ için $h(t) = 0$, $t \ge 1$ için $h(t) = 1$ ve $0 < t < 1$ için $0 < h(t) < 1$ olur. Ayrıca her $t$ için $h(t) + h(1 - t) = 1$ olur ve $h$ artandır.
:::

::: proof
Payda her $t$ için pozitiftir: $t > 0$ için $g(t)$ terimi pozitiftir ve $t \le 0$ için $g(1 - t)$ terimi pozitiftir. Yani $h$, paydası hiçbir yerde $0$ olmayan pürüzsüz fonksiyonların bölümüdür ve pürüzsüzdür. $t \le 0$ için pay $0$'dır. $t \ge 1$ için $g(1 - t) = 0$ ve $h(t) = 1$ olur. $0 < t < 1$ için iki terim de pozitiftir, dolayısıyla $0 < h(t) < 1$ olur. $h(t) + h(1 - t)$ toplamının payı $g(t) + g(1 - t)$'dir ve paydaya eşittir. Son olarak $0 < t < 1$ için $1/h(t) = 1 + g(1 - t)/g(t)$ olur ve $g(1 - t)/g(t) = \exp\big( 1/t - 1/(1 - t) \big)$ oranı $t$ arttıkça azalır.
:::

::: lean lem:pou-step
:::

@fig:pou-bump (b) $h$ fonksiyonunu ve türevini çizer. Türev, $(0, 1)$ üzerinde pozitif ve başka yerlerde $0$ olan pürüzsüz bir fonksiyondur ve bütün türevleri $0$ ve $1$ noktalarında $0$'dır.

## Öklid uzayında tümsek fonksiyonları

$0 < r < R$ için $b_{r,R}$ fonksiyonu şöyle tanımlansın:
$$ b_{r,R}(\mathbf{x}) = h\Big( \frac{R^2 - \lVert \mathbf{x} \rVert^2}{R^2 - r^2} \Big) , \qquad \mathbf{x} \in \mathbb{R}^n . $$ {#eq:pou-bump-rn}
Bu, $R = 2r$ alınarak @lem:tgt-bump ispatındaki fonksiyondur. $h$ ile bir polinomun bileşkesi olduğu için pürüzsüzdür. $h$'nin argümanı, $\lVert \mathbf{x} \rVert \le r$ iken en az $1$ ve $\lVert \mathbf{x} \rVert \ge R$ iken en çok $0$'dır. Yani $\bar{B}_r$ kapalı yuvarı üzerinde $b_{r,R} = 1$, $B_R$ açık yuvarının dışında $b_{r,R} = 0$ ve her yerde $0 \le b_{r,R} \le 1$ olur. @fig:pou-bump (c), $\mathbb{R}^2$ üzerinde $b_{1,2}$ fonksiyonunu çizer.

::: figure fig:pou-bump {fig=g4-pou-bump width=1.0}
(a) @eq:pou-flat ile verilen düz $g(t) = e^{-1/t}$ fonksiyonu ve ilk iki türevi $g'$ ile $g''$. Hepsi $t \le 0$ için $0$'dır. (b) @eq:pou-step ile verilen pürüzsüz $h$ basamağı ve türevi $h'$. (c) $\mathbb{R}^2$ üzerinde @eq:pou-bump-rn ile verilen $b_{1,2}$ tümsek fonksiyonu. Yarıçapı $1$ olan diskte $1$'e eşittir ve yarıçapı $2$ olan diskin dışında $0$'dır.
:::

Bir öteleme $b_{r,R}(\mathbf{x} - \mathbf{a})$, $\bar{B}_r(\mathbf{a})$ üzerinde $1$ ve $B_R(\mathbf{a})$ dışında $0$'dır. $b_{r,R}$ fonksiyonunun desteği, yani $0$ olmadığı kümenin kapanışı (@def:ury-support), $\bar{B}_R$ kapalı yuvarıdır. Bu fonksiyonlarla genel nesneyi adlandırabiliriz.

::: definition def:pou-bump (Tümsek fonksiyonu)
$M$ pürüzsüz bir manifold, $A \subseteq M$ kapalı bir küme ve $U \supseteq A$ açık bir küme olsun. $A$ için $U$ içinde desteklenen bir **tümsek fonksiyonu** (bump function), $A$ üzerinde $\psi = 1$ ve $\operatorname{supp} \psi \subseteq U$ olan pürüzsüz bir $\psi \colon M \to [0, 1]$ fonksiyonudur.
:::

::: lean def:pou-bump
:::

Yani $b_{r,R}$, $\bar{B}_R$'yi içeren her açık kümede desteklenen, örneğin $R' > R$ için $B_{R'}$ içinde desteklenen, $\bar{B}_r$ için bir tümsek fonksiyonudur. @lem:tgt-bump içindeki fonksiyon, bir noktanın kapalı bir komşuluğu için, verilen bir $W$ açık komşuluğunda desteklenen bir tümsek fonksiyonudur. Bir manifold üzerinde noktalar için tümsek fonksiyonları, bir harita aracılığıyla $\mathbb{R}^n$ üzerindeki tümseklerden elde edilir. Keyfî kapalı kümeler için tümsek fonksiyonları aynı anda birçok harita gerektirir ve @prop:pou-cutoff bunları bir birimin ayrışımı ile kurar.

Destek, bu tür fonksiyonların bütün $M$ üzerinde pürüzsüz olduğunu ispatlamak için önemlidir. $U$ açık kümesi üzerinde pürüzsüz olan ve $K \subseteq U$ kapalı kümesinin dışında $0$ olan bir $\psi$ fonksiyonu $M$ üzerinde pürüzsüzdür: $U$ ve $M \setminus K$ açık kümeleri $M$'yi örter. $\psi$ fonksiyonu bunların her birinde pürüzsüzdür. @lem:tgt-bump ispatı bunu kompakt bir $K$ ile kullandı; $M$ Hausdorff olduğu için böyle bir $K$ kapalıdır. Bunu aşağıda birçok kez kullanırız ve destekler için yapıştırma kuralı diye adlandırırız.

::: check chk:pou-bumps
1. $p_3$'ü hesaplayın ve $\deg p_3 = 6$ olduğunu kontrol edin.
2. $t \mapsto h(2t + 1) \, h(1 - 2t)$ fonksiyonunun $\mathbb{R}$ üzerinde pürüzsüz olduğunu, $t = 0$ için $1$ olduğunu ve $(-1/2, 1/2)$ dışında $0$ olduğunu gösterin. Fonksiyon nerede $1$'e eşittir?
3. $\lVert \mathbf{x} \rVert$ fonksiyonu $\mathbf{0}$'da pürüzsüz olmadığı hâlde $\lVert \mathbf{x} \rVert \mapsto h(2 - \lVert \mathbf{x} \rVert)$ fonksiyonu $\mathbb{R}^n$ üzerinde neden pürüzsüzdür?
:::
