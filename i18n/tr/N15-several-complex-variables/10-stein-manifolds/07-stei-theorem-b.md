---
title: "Bir Stein manifoldu üzerinde A ve B teoremleri"
source: content/N15-several-complex-variables/10-stein-manifolds/07-stei-theorem-b.md
source_hash: "031ef67b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Stein manifoldu $K_\nu$ çokyüzlülerinin birleşimidir ve bunların her biri bir kutunun yakınında kapalı bir altmanifolddur. Demek ki önceki kısım iki teoremi de her $K_\nu$ yakınında verir. Bütün manifolda geçiş bir limittir. $K_\nu$ yakınındaki bir kesitin $K_{\nu + 1}$'e genişlemeyebilir. Ama ona, genişleyen kesitlerle yaklaşılabilir ve o zaman genişlemenin yerini yakınsak bir seri alır.

Bu kısımda $X$ bir Stein manifoldu, $\mathcal{F}$ de $X$ üzerinde koherent bir demettir. Yani $\mathcal{F}$, her haritada koherent olan bir $\mathcal{O}_X$-modülleri demetidir. @prop:stei-polyhedra önermesindeki $P_\nu \subseteq K_\nu \subseteq P_{\nu + 1}$ kümelerini sabitleriz.

## Bir çokyüzlü

::: lemma lem:stei-polyhedron (Bir çokyüzlünün yakınında A ve B teoremleri) {lean="none: rests on thm:stei-box"}
$K = K_\nu$ olsun ve $F \in \mathcal{O}(X)^N$, onun @prop:stei-polyhedra önermesindeki dönüşümü olsun.

1. $q \ge 1$ için $H^q(K, \mathcal{F}) = 0$'dır.
2. $K$ yakınında sonlu sayıda kesit $\mathcal{F}$'yi $K$ yakınında üretir.
3. $s_1, \dots, s_p$, $\mathcal{F}$'yi $K$ yakınında üretiyorsa $K$ yakınındaki her kesit, $K$ yakınında holomorf $c_i$'lerle, $K$ yakınında $\sum_i c_is_i$'dir.
4. $K$ yakınında holomorf olan her $c$ fonksiyonu, $Q^N$ yakınında holomorf bir $g$ ile, $K$ yakınında $g \circ F$'dir.
:::

::: proof
@prop:stei-polyhedra önermesindeki $B$ kutusunu ve $P'$ kümesini kullanırız. $Y = F(P')$, $B$'nin kapalı bir altmanifoldu olsun ve $P'$'yi $Y$ ile özdeşleştirelim. $Y$'nin her noktasının yakınında $B$'nin öyle koordinatları vardır ki $Y$, bunların bazılarının sıfır olmasıyla verilir (@eq:hsev-flat). Demek ki $Y$ üzerindeki her holomorf fonksiyon yerel olarak $B$ üzerindeki bir holomorf fonksiyonun kısıtlamasıdır ve $\mathcal{O}_Y$, $\mathcal{O}_B/\mathcal{I}_Y$'nin $Y$'ye kısıtlamasıdır. $\mathcal{G}$, $\mathcal{F}|_{P'}$'nin $Y$'den $B$'ye sıfırla genişletilmişi olsun. Yani $\mathcal{G}(V) = \mathcal{F}(P' \cap F^{-1}(V))$'dir ve $V$ üzerindeki bir $g$ fonksiyonu $g \circ F$ ile çarpma olarak etki eder. $\mathcal{I}_Y$ ideali @thm:ochr-cartan gereğince koherenttir. Demek ki $\mathcal{G}$, @lem:ochr-quotient gereğince $B$ üzerinde koherent bir demettir.

Açık $V \subseteq B$ için @prop:drvf-closed gereğince $H^q(V, \mathcal{G}) \cong H^q(P' \cap F^{-1}(V), \mathcal{F})$'dir ve bu, kısıtlamalarla uyumludur. $s > 1$ olan $(sQ^\circ)^N$ kutuları $Q^N$'nin komşuluklarının bir tabanını oluşturur. @prop:stei-polyhedra önermesinin 3. maddesi gereğince bunların $U$'daki ters görüntüleri $K$'nin komşuluklarının bir tabanını oluşturur. Buna göre bütün $q \ge 0$'lar için $H^q(K, \mathcal{F}) \cong H^q(Q^N, \mathcal{G})$'dir. Şimdi 1., 2. ve 3. maddeler, @thm:stei-box teoreminin $\mathcal{G}$ ve $Q^N$ için maddeleridir; katsayılar $c_i = g_i \circ F$'dir. 4\. madde, 3. maddenin $\mathcal{F} = \mathcal{O}_X$ ve $1$ üreteci için bu biçimidir.
:::

## Kesitler için bir norm

Bir yaklaşımdan söz etmek için $\mathcal{F}$'nin kesitlerinin bir büyüklüğüne ihtiyacımız var. Her $\nu$ için, $\mathcal{F}$'yi $K_\nu$ yakınında üreten kesitlerin bir $t^{(\nu)} = (t_1, \dots, t_p)$ sıralı listesini sabitleriz. Burada $p$, $\nu$'ye bağlıdır. $K_\nu$ yakınındaki bir $s$ kesiti için şu tanımı yapalım:
$$ |s|_\nu = \inf \, \max_i \, \sup_{K_\nu}|c_i| , $$ {#eq:stei-norm}
burada infimum, $K_\nu$ yakınında holomorf $c_i$'lerle, $K_\nu$ yakınındaki bütün $s = \sum_i c_it_i$ gösterimleri üzerinden alınır. @lem:stei-polyhedron lemmasının 3. maddesi gereğince böyle bir gösterim vardır. $|s + s'|_\nu \le |s|_\nu + |s'|_\nu$'dür. Sıradaki lemma, bu büyüklük hakkında ihtiyacımız olan her şeyi söyler. $|s|_\nu = 0$'ın $K_\nu$ üzerinde $s = 0$ verip vermediğini bilmemiz gerekmez.

::: lemma lem:stei-norm (Kesitlerin yakınsaklığı) {lean="none: rests on lem:stei-polyhedron and thm:wprp-closure"}
1. Her $\nu$ için, $K_{\nu + 1}$ yakınındaki bütün $s$ kesitleri için $|s|_\nu \le C_\nu|s|_{\nu + 1}$ olan bir $C_\nu$ sabiti vardır.
2. $s_1, s_2, \dots$, $K_\nu$ yakınında $\sum_k|s_k|_\nu < \infty$ olan kesitler olsun. $K_\nu$ yakınında, $\sup_{K_\nu}|c_{k, i}| \le |s_k|_\nu + 2^{-k}$ ile, $s_k = \sum_i c_{k, i}t_i$ yazın. O zaman $c_i = \sum_k c_{k, i}$ serileri $P_\nu$ üzerinde düzgün yakınsar. $\mathcal{F}$'nin $P_\nu$ üzerindeki $\sum_i c_it_i$ kesiti, $c_{k, i}$'lerin ve $t_i$ üreteçlerinin seçimine bağlı değildir. Ona $\sum_k s_k$ deriz.
3. Bütün $s_k$'ler $K_{\nu + 1}$ yakınında $\sum_k|s_k|_{\nu + 1} < \infty$ olan kesitler olsun. O zaman $P_{\nu + 1}$ üzerindeki toplamın $P_\nu$'ye kısıtlaması $P_\nu$ üzerindeki toplamdır.
:::

::: proof
*Madde 1.* @lem:stei-polyhedron lemmasının 3. maddesi gereğince $K_\nu$ yakınında holomorf fonksiyonların, $t^{(\nu + 1)} = t^{(\nu)}A$ olan bir $A$ matrisi vardır. $K_{\nu + 1}$ yakınında $s = \sum_i c_it^{(\nu + 1)}_i$ ise $s$'nin $K_\nu$ yakınında $t^{(\nu)}$ için katsayıları $\sum_j A_{ij}c_j$'dir. Demek ki $C_\nu$ olarak, $\sum_j|A_{ij}|$'nin $K_\nu$ üzerinde ve bütün $i$'ler üzerinden en büyük değerini alabiliriz.

*Madde 2.* $\sum_k(|s_k|_\nu + 2^{-k})$ sonlu olduğundan seriler $K_\nu$ üzerinde düzgün yakınsar. Demek ki toplamlar açık $P_\nu$ kümesi üzerinde holomorftur. $\tilde t_1, \dots, \tilde t_r$, $\mathcal{F}$'yi açık bir $V \subseteq P_\nu$ kümesi üzerinde üreten başka kesitler olsun ve $V$ üzerinde $s_k = \sum_j \tilde c_{k, j}\tilde t_j$ olsun; burada $\tilde c_j = \sum_k \tilde c_{k, j}$ serileri $V$ üzerinde düzgün yakınsasın. $\mathcal{R}$, şu dönüşümün çekirdeği olsun:
$$ \mathcal{O}^{p + r} \to \mathcal{F} , \qquad (g, \tilde g) \mapsto \sum_i g_it_i - \sum_j \tilde g_j\tilde t_j \qquad \text{şu küme üzerinde: } V . $$
Her $n$ için bütün $c_i$ ve $\tilde c_j$'lerin $k = n$'ye kadar olan kısmi toplamlarının sıralı listesi $\mathcal{R}(V)$'dedir, çünkü iki bileşim de $s_1 + \dots + s_n$'dir. @thm:wprp-closure gereğince, filizleri $\mathcal{O}_x^{p + r}$'nin bir alt modülünde olan sıralı listelerin yerel düzgün bir limitinin filizi bu alt modüldedir. Bunu her $x \in V$ noktasında bir haritada kullanırız. Demek ki limitlerin sıralı listesi $\mathcal{R}(V)$'dedir, yani $V$ üzerinde $\sum_i c_it_i = \sum_j \tilde c_j\tilde t_j$'dir.

*Madde 3.* Bu, $V = P_\nu$ ile ve $\tilde t$ ile $\tilde c$ yerine $t^{(\nu + 1)}$'in ve katsayılarının kısıtlamaları alınarak 2. maddedir.
:::

::: lemma lem:stei-density (Kesitlere yaklaşım) {lean="none: rests on lem:stei-polyhedron and lem:stei-polynomials"}
$s$, $\mathcal{F}$'nin $K_\nu$ yakınında bir kesiti ve $\varepsilon > 0$ olsun. O zaman $K_{\nu + 1}$ yakınında $|s - u|_\nu < \varepsilon$ olan bir $u$ kesiti vardır.
:::

::: proof
$t = t^{(\nu + 1)}$ sıralı listesi $\mathcal{F}$'yi daha küçük $K_\nu$ kümesinin yakınında da üretir. Demek ki @lem:stei-polyhedron gereğince $K_\nu$ yakınında $s = \sum_i c_it_i$'dir ve $Q^N$ yakınında holomorf $g_i$'lerle $c_i = g_i \circ F$'dir. Burada $F$, $K_\nu$'nün dönüşümüdür ve bileşenleri bütün $X$ üzerinde holomorftur. @lem:stei-polynomials gereğince $Q^N$ üzerinde $|h_i - g_i| \le \delta$ olan $h_i$ polinomları vardır. O zaman $h_i \circ F \in \mathcal{O}(X)$'tir ve $u = \sum_i(h_i \circ F)t_i$, $K_{\nu + 1}$ yakınında bir kesittir. $K_\nu$ yakınında $s - u = \sum_i(c_i - h_i \circ F)t_i$'dir ve $K_\nu$ üzerinde $|c_i - h_i \circ F| \le \delta$'dır. Son ispattaki gibi $t = t^{(\nu)}A$ ile $|s - u|_\nu \le C_\nu\delta$ elde ederiz. $\delta$'yı yeterince küçük seçin.
:::

$X = \mathbb{C}$ ve $\mathcal{F} = \mathcal{O}$ için bu, holomorf fonksiyonlara bir kare üzerinde polinomlarla yaklaşımdır. Sıradaki ispat, her esas kısma seriyi yakınsak yapan bir polinomun eklendiği klasik Mittag-Leffler teoremi ispatını genişletir.

## Bütün manifold

::: theorem thm:stei-b (Cartan) {lean="none: Mathlib has neither Stein manifolds nor coherent analytic sheaves"}
$X$ bir Stein manifoldu ve $\mathcal{F}$, $X$ üzerinde koherent bir demet olsun.

1. Bütün $q \ge 1$'ler için $H^q(X, \mathcal{F}) = 0$'dır.
2. Her $x \in X$ için global $s \in \mathcal{F}(X)$ kesitlerinin filizleri $\mathcal{F}_x$ sapını bir $\mathcal{O}_{X, x}$-modülü olarak üretir.
:::

1\. madde **Cartan B teoremi** (Cartan's theorem B), 2. madde **Cartan A teoremi**dir (Cartan's theorem A).

::: proof
Planda dört adım vardır.

1. $X$'in kohomolojisi, $P_\nu$'lerin kohomolojisinin limitinden ve türetilmiş limitinden oluşur.
2. Her $K_\nu$ yakınında kohomoloji $0$'dır. Bu, geriye yalnızca $q = 1$ için $\mathcal{F}(P_\nu)$ kesitlerinin türetilmiş limitini bırakır.
3. Bu türetilmiş limit $0$'dır. Verilen kesitleri, daha öteye genişleyen kesitlerle, bir seri yakınsayacak biçimde düzeltiriz.
4. A teoremi, $x$'te sıfır olan kesitlerin demeti için B teoreminden ve Nakayama lemmasından çıkar.

*Adım 1.* $\mathcal{F} \to \mathcal{E}$, $X$ üzerinde gevşek $\mathcal{E}^n$ demetleriyle bir çözülüm olsun. $\mathcal{E}(P_\nu)$ kompleksleri bir kule oluşturur. $\mathcal{E}^n$'ler gevşek olduğundan kulenin dönüşümleri örtendir ve demet aksiyomları gereğince limiti $\mathcal{E}(X)$'tir. @thm:drvf-flasque gereğince bu komplekslerin kohomolojisi $H^q(P_\nu, \mathcal{F})$ ve $H^q(X, \mathcal{F})$'dir. Demek ki @thm:drvf-milnor, $q \ge 1$ için şu tam diziyi verir:
$$ 0 \to R^1\lim H^{q - 1}(P_\nu, \mathcal{F}) \to H^q(X, \mathcal{F}) \to \lim H^q(P_\nu, \mathcal{F}) \to 0 . $$ {#eq:stei-milnor}

*Adım 2.* $q \ge 1$ ve $\alpha \in H^q(P_{\nu + 1}, \mathcal{F})$ olsun. $P_{\nu + 1}$ kümesi $K_\nu$'nün bir komşuluğudur ve @lem:stei-polyhedron gereğince $H^q(K_\nu, \mathcal{F}) = 0$'dır. Demek ki $\alpha$, $K_\nu$'nün bir komşuluğu üzerinde, dolayısıyla $P_\nu$ üzerinde $0$'dır. $H^q(P_{\nu + 1}, \mathcal{F}) \to H^q(P_\nu, \mathcal{F})$ dönüşümü $0$'dır. Demek ki bu grupların limiti $0$'dır ve türetilmiş limitleri @prop:drvf-mittag-leffler gereğince $0$'dır. @eq:stei-milnor gereğince bu, $q \ge 2$ için $H^q(X, \mathcal{F}) = 0$'ı ve $H^1(X, \mathcal{F}) = R^1\lim \mathcal{F}(P_\nu)$'yü ispatlar.

*Adım 3.* @thm:drvf-lim gereğince türetilmiş limit, $\prod_\nu \mathcal{F}(P_\nu)$ üzerindeki $(x_\nu) \mapsto (x_\nu - x_{\nu + 1}|_{P_\nu})$ dönüşümünün koçekirdeğidir. Demek ki bütün $\nu$'ler için $y_\nu \in \mathcal{F}(P_\nu)$ verilsin. Şunu sağlayan $x_\nu \in \mathcal{F}(P_\nu)$'leri arıyoruz:
$$ x_\nu - x_{\nu + 1} = y_\nu \qquad \text{şu küme üzerinde: } P_\nu . $$ {#eq:stei-lim-one}
$y_\nu + y_{\nu + 1} + \cdots$ toplamı bir çözüm olurdu, ama yakınsamayabilir. $K_\nu \subseteq P_{\nu + 1}$ olduğundan $z_\nu = y_{\nu + 1}$ kesiti $K_\nu$ yakınında tanımlıdır. $K_\nu$ yakınındaki $v_\nu$ kesitlerini birbiri ardına seçeriz. $v_1 = 0$ olsun. $v_\nu$ biliniyorsa $s = v_\nu - z_\nu$ için @lem:stei-density, $K_{\nu + 1}$ yakınında şunu sağlayan bir $v_{\nu + 1}$ verir:
$$ e_\nu = z_\nu - v_\nu + v_{\nu + 1} \qquad \text{için} \qquad |e_\nu|_\mu \le 2^{-\nu} \text{, } \mu = 1, \dots, \nu . $$ {#eq:stei-small}
Bunun için, @lem:stei-norm lemmasının 1. maddesi gereğince, $|e_\nu|_\nu$'nün küçük olması yeterlidir. Kesitleri @fig:stei-exhaustion içinde görüyorsunuz. $\mu$'yü sabitleyin. $k \ge \mu$ olan bütün $e_k$'ler $K_\mu$ yakınında kesitlerdir ve $\sum_{k \ge \mu}|e_k|_\mu < \infty$'dur. @lem:stei-norm gereğince $E_\mu = \sum_{k \ge \mu}e_k$ toplamı $P_\mu$ üzerinde bir kesittir ve $P_\mu$ üzerinde $E_\mu - E_{\mu + 1} = e_\mu$'dür. Şunu koyun:
$$ x_\nu = y_\nu + v_\nu + E_\nu \in \mathcal{F}(P_\nu) . $$
$P_\nu$ üzerinde şunu elde ederiz:
$$ x_\nu - x_{\nu + 1} = y_\nu - y_{\nu + 1} + v_\nu - v_{\nu + 1} + e_\nu = y_\nu - y_{\nu + 1} + z_\nu = y_\nu . $$
Demek ki türetilmiş limit $0$'dır ve $H^1(X, \mathcal{F}) = 0$'dır.

*Adım 4.* $x \in X$ ve $\mathfrak{m} \subseteq \mathcal{O}_X$, $x$'te sıfır olan fonksiyonların demeti olsun. $x$ çevresindeki bir haritada koordinatlarla üretilir, $x$'in dışında ise $\mathcal{O}_X$'tir. Demek ki $\mathfrak{m}\mathcal{F}$, $\mathcal{F}$'nin sonlu tipli bir alt demetidir ve @cor:ochr-calculus gereğince koherenttir. $\mathcal{F}/\mathfrak{m}\mathcal{F}$ bölüm demetinin $x$'teki sapı $\mathcal{F}_x/\mathfrak{m}_x\mathcal{F}_x$, başka yerlerdeki sapları $0$'dır. Demek ki global kesitleri bu saptır. 1\. madde gereğince
$$ \mathcal{F}(X) \to \mathcal{F}_x/\mathfrak{m}_x\mathcal{F}_x \to H^1(X, \mathfrak{m}\mathcal{F}) = 0 $$ {#eq:stei-values}
dizisi tamdır. Buna göre sonlu sayıda global kesit $\mathcal{F}_x$'i $\mathfrak{m}_x\mathcal{F}_x$ modülünde üretir. $\mathcal{O}_{X, x}$ halkası, maksimal ideali $\mathfrak{m}_x$ olan yerel bir halkadır ve $\mathcal{F}_x$ sonlu üreteçlidir. @cor:jrad-lift-generators gereğince bu kesitler $\mathcal{F}_x$'i üretir.
:::

::: figure fig:stei-exhaustion {fig=n15-stei-exhaustion width=0.95}
Adım 3'teki düzeltme. $v_\nu - z_\nu$ kesiti yalnızca $K_\nu$ yakınında tanımlıdır. $v_{\nu + 1}$ kesiti daha büyük $K_{\nu + 1}$ kümesinin yakınında tanımlıdır ve $K_\nu$ üzerinde $v_\nu - z_\nu$'ye yakındır. $e_\nu$ farkı $K_\nu$ üzerinde küçüktür.
:::

A teoremi her bir sap hakkında bir ifadedir. Sonlu sayıda global kesitin bütün sapları birden ürettiğini söylemez. Kompakt bir kümenin yakınında @lem:ochr-near gereğince sonlu sayıda kesit yeterlidir.

::: check chk:stei-theorem-b
1. $X = \mathbb{C}$ ve $\mathcal{F}$, tam sayılar kümesinin ideal demeti olsun. Her sapı üreten bir global kesit bulun.
2. Adım 3'te bütün $y_\nu$'lerin global $Y_\nu \in \mathcal{F}(X)$ kesitlerinin kısıtlamaları olduğunu varsayalım. @eq:stei-lim-one için hiçbir seri kullanmadan bir çözüm bulun.
3. İspatın hangi parçaları manifoldun Stein olduğunu kullanır?
:::
