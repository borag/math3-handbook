---
title: "Karma karakteristikli tam halkalar"
source: content/T5-local-fields/09-witt-vectors/06-lwit-mixed.md
source_hash: "fef438b6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Eşit karakteristikte @thm:lcdv-equal-characteristic gereğince $K \cong k((t))$'dir: $\mathcal{O}_K$ halkası $k$'nin bir kopyasını içerir. Karma karakteristikte $k$'yi içeremez, çünkü $\mathcal{O}_K$'de $p \neq 0$'dır. Ama $W(k)$'nin bir kopyasını içerir ve onun yerine geçebilecek en iyi şey budur. Önceki gibi, $e_K = v_K(p)$ mutlak dallanma indeksidir.

::: theorem thm:lwit-mixed (Kalan sınıfı cismi mükemmel olan karma karakteristik) {lean="none: the proof needs the universal property of the Witt vectors, which Mathlib does not have"}
$K$, karakteristiği $0$ olan, bir ayrık değerleme için tam ve kalan sınıfı cismi, karakteristiği $p$ olan mükemmel bir $k$ cismi olan bir cisim olsun. $e = e_K$ olsun.

1. Şu koşulu sağlayan tam olarak bir $\iota: W(k) \to \mathcal{O}_K$ halka homomorfizması vardır: bütün $x \in W(k)$ için $\iota(x)$, $x_0$ sınıfındadır. $\iota$ birebirdir ve $\mathcal{O}_K$'deki Teichmüller temsilcileriyle $\iota(x) = \sum_{i \geq 0} [x_i^{1/p^i}]\,p^i$'dir.
2. $W(k)$'yi $\iota$ ile $\mathcal{O}_K$'nin bir alt halkası sayın ve $K_0 \subseteq K$ onun kesirler cismi olsun. O zaman $K/K_0$ tam dallanır ve derecesi $e$'dir. $K$'nin her $\Pi$ yerel üreteci için $\mathcal{O}_K = W(k)[\Pi]$'dir ve $\Pi$'nin $K_0$ üzerindeki minimal polinomu, $K_0$ üzerinde derecesi $e$ olan bir Eisenstein polinomudur.
3. Tersine $g(x)$, $W(k)$'nin kesirler cismi üzerinde derecesi $e \geq 1$ olan bir Eisenstein polinomu olsun. O zaman $W(k)[x]/(g(x))$, yukarıdaki gibi, kalan sınıfı cismi $k$ olan ve $e_K = e$ olan bir $K$ cisminin tam sayılar halkasıdır.
:::

::: proof
*Madde 1.* $B = \mathcal{O}_K$ ve $J = \mathfrak{m}_K$ olsun. O zaman $p \in J$'dir ve @prop:lcmp-limit gereğince $B$, $B/J^n$ halkalarının limitidir. @thm:lwit-universal teoremini $k \to B/J$ birim dönüşümüne uyguluyoruz. Teorem tam olarak bir $\iota$ verir. @thm:lcdv-teichmuller gereğince $\tau$ dönüşümü $a \mapsto [a]$'dır ve @eq:lwit-lift, $\iota(x)$ için formüldür. $x \neq 0$ olsun. @cor:lwit-dvr gereğince, bir $u$ birimiyle $x = p^mu$'dur. O zaman $\iota(x) = p^m\iota(u) \neq 0$'dır, çünkü $\iota(u)$ bir birimdir ve $K$'de $p \neq 0$'dır.

*Madde 2.* $K_0$ cismi, $\mathcal{O}_{K_0} = W(k)$ ve yerel üreteç $p$ olmak üzere bir ayrık değerleme için tamdır. @prop:lcdv-larger-ring önermesini $W(k)$ ve $B = \mathcal{O}_K$ için kullanıyoruz. Orada $p$ bir sıfır bölen değildir ve $\bigcap p^nB = 0$'dır. $\Pi^eB = pB$'dir. $B/\Pi B = k$ kalan sınıfı cisminin $k$ üzerindeki tabanı $1$'dir. Demek ki $1, \Pi, \dots, \Pi^{e - 1}$, $\mathcal{O}_K$'nin $W(k)$ üzerinde bir tabanıdır. $p$'nin kuvvetlerine bölüyoruz: aynı elemanlar $K$'nin $K_0$ üzerinde bir tabanıdır. $K$ ve $K_0$'ın kalan sınıfı cisimleri aynıdır, dolayısıyla $K/K_0$ tam dallanır ve derecesi $e$'dir. @thm:lunr-eisenstein teoreminin 2. maddesi, minimal polinomun bir Eisenstein polinomu olduğunu söyler.

*Madde 3.* $\Pi$, $W(k)$'nin kesirler cismi olan $K_0$'ın bir cebirsel kapanışında $g(x)$'in bir kökü olsun. @thm:lunr-eisenstein teoreminin 1. maddesi gereğince $K = K_0(\Pi)$ cismi $K_0$ üzerinde tam dallanır, derecesi $e$'dir ve tam sayılar halkası $W(k)[\Pi] \cong W(k)[x]/(g(x))$'tir. @thm:lext-extension gereğince tamdır ve kalan sınıfı cismi $k$'dir. $p$, $K_0$'ın bir yerel üreteci olduğundan $v_K(p) = e$'dir.
:::

$e_K = 1$ için 2. madde $\mathcal{O}_K = W(k)$ olduğunu söyler. Demek ki her $k$ için, izomorfizma farkıyla, böyle tam olarak bir cisim vardır ve bu cisim $k$'ye bir funktör olarak bağlıdır. @fig:lwit-mixed genel durumu gösterir. $K$'nin $K_0$ üzerindeki bütün dallanması üst adımdadır ve onu tek bir polinom betimler.

::: figure fig:lwit-mixed {fig=t5-lwit-mixed width=0.85}
@thm:lwit-mixed teoremindeki gibi bir $K$ cismi, $W(k)$'nin $K_0$ kesirler cismi ve $\mathbb{Q}_p$. Orta sütunda tam sayılar halkaları, sağ sütunda kalan sınıfı cisimleri vardır. Üst adım tam dallanır ve derecesi $e_K$'dir. Alt adımda $p$ bir yerel üreteç olarak kalır ve yalnızca kalan sınıfı cismi büyür. $k/\mathbb{F}_p$ sonsuzsa bu adımın derecesi sonsuzdur.
:::

::: example ex:lwit-mixed-fields (Dört tür cisim)
*Yerel cisimler.* $K$, karakteristiği $0$ ve $k = \mathbb{F}_q$ olan bir yerel cisim olsun. O zaman @cor:lwit-unramified gereğince $K_0$, $\mathbb{Q}_p$'nin kalan sınıfı cismi $\mathbb{F}_q$ olan dallanmamış genişlemesidir.

*$\mathbb{Q}_p^{ur}$'nin tamlaması.* $\mathbb{Q}_p^{ur}$'nin değer grubu $\mathbb{Z}$, kalan sınıfı cismi $\bar{\mathbb{F}}_p$'dir (@thm:lunr-maximal). @prop:lcmp-invariants gereğince tamlamanın değişmezleri aynıdır. Demek ki tam sayılar halkası $W(\bar{\mathbb{F}}_p)$'dir. Bir eleman, $a_i \in \bar{\mathbb{F}}_p$'ler keyfî olmak üzere, bir $\sum [a_i]p^i$ serisidir. Yalnızca bütün $a_i$'ler $\mathbb{F}_{p^f}$'deyse bir $K_f$ sonlu genişlemesindedir, çünkü basamaklar biriciktir. Demek ki $\mathbb{Q}_p^{ur}$ tam değildir.

*Tek bir kalan sınıfı cismi, iki cisim.* $\mathbb{Z}_3$ üzerindeki $x^2 - 3$ ve $x^2 + 3$ polinomları $\mathbb{Q}_3(\sqrt3)$ ve $\mathbb{Q}_3(\sqrt{-3})$ cisimlerini verir. İkisi için de $k = \mathbb{F}_3$ ve $e = 2$'dir. İzomorf değildirler. Aksi hâlde ikinci cisim $3$'ün bir karekökünü ve ayrıca $-1$'in bir karekökünü içerirdi. O zaman derecesi $2$ olan $\mathbb{Q}_3(\sqrt{-1})$ dallanmamış genişlemesini içerir ve ona eşit olurdu, ama $e = 2$'dir. Demek ki $e_K > 1$ için $k$ ve $e_K$, $K$'yi belirlemez.

*Birim kökler.* $p$ tek sayı ve $K = \mathbb{Q}_p(\zeta_p)$ olsun; yerel üreteç $\Pi = \zeta_p - 1$'dir. Burada $k = \mathbb{F}_p$ ve $e = p - 1$'dir ve Eisenstein polinomu $\frac{(x + 1)^p - 1}x = x^{p - 1} + px^{p - 2} + \dots + p$'dir.
:::

::: remark rem:lwit-mixed-nonperfect (Mükemmel olmayan bir kalan sınıfı cismi)
$k = \mathbb{F}_p(s)$ olsun ve $B$, $\mathbb{Z}[s]$'nin $(p)$ asal idealindeki yerelleştirmesinin tamlaması olsun. O zaman $B$, yerel üreteci $p$ ve kalan sınıfı cismi $k$ olan bir tam ayrık değerleme halkasıdır. $s \mapsto s + p$ yerine koyması $B$'nin bir otomorfizmasını verir. Bu, $k$ üzerinde birim dönüşümdür, ama $B$ üzerinde birim dönüşüm değildir. Demek ki $W(k)$ yerine $B$ konduğunda teoremin 1. maddesindeki biriciklik yitirilir. Her kalan sınıfı cismi için böyle bir $B$ halkası vardır ve herhangi ikisi izomorftur, ama izomorfizma genel olarak biricik değildir [@cohen1946].
:::

::: check chk:lwit-mixed
1. $K = \mathbb{Q}_2(\sqrt2, \sqrt5)$ olsun. $k$'yi, $e_K$'yi, $K_0$'ı ve @thm:lwit-mixed teoreminin 2. maddesindeki gibi bir Eisenstein polinomunu bulun.
2. Karakteristiği $0$ olan $K$ için neden hiçbir $\mathbb{F}_p \to \mathcal{O}_K$ halka homomorfizması yoktur?
3. $e_K = 1$ olsun ve $h$, $k$'nin bir otomorfizması olsun. $\mathcal{O}_K$'nin kaç halka otomorfizması $k$ üzerinde $h$'yi verir?
:::
