---
title: "Diferent"
source: content/T2-algebraic-number-theory/04-ramification/06-ramk-different.md
source_hash: "560899d8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Diskriminant bir sayıdır. $p$'nin üstündeki bir asal için $e > 1$ olduğunu söyler, ama hangisi olduğunu söylemez ve $K$'nin bir $L$ genişlemesi hakkında hiçbir şey söylemez. Bu kısımda $\mathcal{O}_L$'nin, asal çarpanları tam olarak dallanan $\mathfrak{P}$ asalları olan bir idealini buluyoruz. $K = \mathbb{Q}$ için bunun normu $\lvert d_L \rvert$'dir. Fikir, bütün izlerin tam kalması gerektiğinde bir kümenin $\mathcal{O}_L$'den ne kadar büyük olabileceğini sormaktır.

## Tam sayılar halkasının duali

$K \subseteq L$ sayı cisimleri olsun. Şu küme
$$ \mathcal{O}_L^{\vee} = \{x \in L : \operatorname{Tr}_{L/K}(xy) \in \mathcal{O}_K \text{, şunların her biri için: }y \in \mathcal{O}_L\} $$ {#eq:ramk-dual}
$\mathcal{O}_L$'nin iz için *dual*idir. $\mathcal{O}_L$'yi içerir, çünkü tam sayıların izleri tam sayılardır (@prop:nrmd-embeddings).

::: lemma lem:ramk-dual (Dual bir kesirli idealdir)
$\mathcal{O}_L^{\vee}$ kümesi, $\mathcal{O}_L$'nin $\mathcal{O}_L$'yi içeren bir kesirli idealidir.
:::

::: proof
Tanım, bu kümenin toplama altında ve $\mathcal{O}_L$'nin elemanlarıyla çarpma altında kapalı olduğunu gösterir. Bir ortak paydaya ihtiyacımız vardır. $w_1, \dots, w_r$, $L$'nin $K$ üzerinde, bütün $w_i$'leri $\mathcal{O}_L$'de olan bir tabanı ve $D = \det(\operatorname{Tr}_{L/K}(w_iw_j))$ olsun. O zaman $D \in \mathcal{O}_K$ ve A7, @lem:intx-trace-form gereğince $D \neq 0$ olur. $x_j \in K$ ile $x = \sum_j x_jw_j$ dualde olsun. $\operatorname{Tr}_{L/K}(xw_i) = \sum_j x_j\operatorname{Tr}_{L/K}(w_jw_i)$ sayıları $\mathcal{O}_K$'dedir. Cramer kuralı gereğince bütün $j$'ler için $Dx_j \in \mathcal{O}_K$ olur. Demek ki $Dx \in \mathcal{O}_L$ ve $D\mathcal{O}_L^{\vee} \subseteq \mathcal{O}_L$ olur.
:::

::: lean lem:ramk-dual
:::

::: definition def:ramk-different (Diferent)
$L$'nin $K$ üzerindeki *diferent*i, $\mathcal{O}_L$'nin $\mathfrak{D}_{L/K} = (\mathcal{O}_L^{\vee})^{-1}$ idealidir. $K = \mathbb{Q}$ için bu, $L$ **sayı cisminin diferenti**dir (different of a number field) ve $\mathfrak{D}_L$ yazıyoruz.
:::

::: lean def:ramk-different
:::

$\mathcal{O}_L$'nin içindedir, çünkü dual $\mathcal{O}_L$'yi içerir. Adı, köklerin farklarından gelir. $\mathcal{O}_K = \mathbb{Z}[a]$ ise diferenti $f'(a) = \prod_{j > 1}(a - a_j)$, yani $a = a_1$ ile eşleniklerinin farklarının çarpımı üretir.

::: proposition prop:ramk-different-derivative (Diferent ve türev)
$\mathcal{O}_K = \mathbb{Z}[a]$ olsun ve $f(x)$, $a$'nın minimal polinomu olsun. O zaman $\mathfrak{D}_K = f'(a)\mathcal{O}_K$ olur.
:::

::: proof
$a_1, \dots, a_n$, $a$'nın eşlenikleri olsun. $1/f(x)$'in basit kesirlere ayrılışı $\sum_i \frac{1}{f'(a_i)(x - a_i)}$'dir. Her iki tarafı $1/x$'in kuvvetlerine açın ve $x^{-k-1}$'in katsayılarını karşılaştırın. $1/f(x) = x^{-n} + \dots$'nin katsayıları tam sayı olduğundan
$$ \operatorname{Tr}\Bigl(\frac{a^k}{f'(a)}\Bigr) = \sum_{i=1}^{n} \frac{a_i^k}{f'(a_i)} = \begin{cases} 0 & \text{eğer } 0 \leq k \leq n - 2, \\ 1 & \text{eğer } k = n - 1, \end{cases} $$ {#eq:ramk-euler}
elde ederiz, $k \geq n$ için ise tam sayılar elde ederiz. $0 \leq j < n$ için $v_j = a^j/f'(a)$ olsun. $v_j$'ler $f'(a)^{-1}\mathcal{O}_K$ grubunu gerer ve dualdedirler. Elemanları $\operatorname{Tr}(a^iv_j)$ olan matriste ikinci köşegenin yukarısında yalnızca $0$, köşegenin kendisinde yalnızca $1$ vardır, dolayısıyla determinantı $\pm 1$'dir. $x_j \in \mathbb{Q}$ ile $x = \sum_j x_jv_j$ dualde olsun. $n$ tane $\operatorname{Tr}(a^ix)$ sayısı tam sayıdır ve matrisin tersinin elemanları tam sayıdır. Demek ki $x_j$'ler tam sayıdır. O hâlde dual $f'(a)^{-1}\mathcal{O}_K$'dir.
:::

::: lean prop:ramk-different-derivative
:::

## Diferentin normu

::: theorem thm:ramk-different-norm (Diferentin normu)
Her $K$ sayı cismi için $\operatorname{N}\mathfrak{D}_K = \lvert d_K \rvert$ olur.
:::

::: proof
$\omega_1, \dots, \omega_n$ bir tam taban olsun. İz formu dejenere değildir, dolayısıyla $K$'nin, $i = j$ için $\operatorname{Tr}(\omega_i\omega_j^\vee) = 1$ ve $i \neq j$ için $0$ olan bir $\omega_1^\vee, \dots, \omega_n^\vee$ dual tabanı vardır. $x = \sum_j x_j\omega_j^\vee$ için $\operatorname{Tr}(x\omega_j) = x_j$ olur. Demek ki $x \in \mathcal{O}_K^\vee$ ancak ve ancak bütün $x_j$'ler tam sayı ise geçerlidir ve $\omega_j^\vee$'ler $\mathcal{O}_K^\vee$ grubunun bir tabanıdır. Özel olarak şu geçerlidir:
$$ \omega_i = \sum_{j=1}^{n} \operatorname{Tr}(\omega_i\omega_j)\,\omega_j^\vee . $$
Demek ki izler matrisi, $\mathcal{O}_K$'nin bir tabanını $\mathcal{O}_K^\vee$'nin bir tabanıyla ifade eder ve $[\mathcal{O}_K^\vee : \mathcal{O}_K]$ indeksi, onun $d_K$ determinantının mutlak değeridir.

İndeks aynı zamanda bir normdur. $m\mathcal{O}_K^\vee \subseteq \mathcal{O}_K$ olan pozitif bir $m$ tam sayısı seçin. $m$ ile çarpma, $[\mathcal{O}_K^\vee : \mathcal{O}_K]$'nin, $m\mathcal{O}_K$'nin $m\mathcal{O}_K^\vee$ içindeki indeksi olduğunu gösterir. Bu, $\operatorname{N}(m\mathcal{O}_K)/\operatorname{N}(m\mathcal{O}_K^\vee)$'dir. $m\mathcal{O}_K = m\mathcal{O}_K^\vee \cdot \mathfrak{D}_K$ olduğundan ve norm çarpımsal olduğundan bu oran $\operatorname{N}\mathfrak{D}_K$'dir.
:::

::: lean thm:ramk-different-norm
:::

::: example ex:ramk-different (İki cismin diferenti)
$\mathbb{Q}(\sqrt{-5})$'te $x + y\sqrt{-5}$ sayısı ancak ve ancak $2x$ ve $-10y$ tam sayı ise dualdedir. Demek ki $\frac12, \frac{\sqrt{-5}}{10}$, dualin bir tabanıdır (@fig:ramk-different). Dual, $1/(2\sqrt{-5})$'in ürettiği kesirli idealdir ve $\mathfrak{D} = (2\sqrt{-5})$'tir; $f(x) = x^2 + 5$ için $f'(\sqrt{-5})$ de bunu söyler. Normu $20$'dir. $\mathfrak{p}_2^2 = (2)$ ve $\mathfrak{p}_5 = (\sqrt{-5})$ ile $\mathfrak{D} = \mathfrak{p}_2^2\,\mathfrak{p}_5$ elde ederiz.

$\theta = \sqrt[3]{2}$ ile $\mathbb{Q}(\theta)$'da $\mathfrak{D} = (3\theta^2)$'dir ve normu $27 \cdot 4 = 108$'dir. @ex:ramk-cbrt2 gereğince bu, $\mathfrak{p}_2 = (\theta)$ ve $\mathfrak{p}_3 = (\theta + 1)$ ile $\mathfrak{p}_3^3\,\mathfrak{p}_2^2$'dir.
:::

::: figure fig:ramk-different {fig=t2-ramk-different width=0.7}
$\mathbb{Z}[\sqrt{-5}]$ halkası (büyük noktalar), iz için dualinin (bütün noktalar) içinde. Halkanın bir hücresi dualin $20$ hücresini içerir ve $20 = \lvert d_K \rvert$, diferentin normudur.
:::

Bu örneklerde her iki asal için de birinci cisimde $e = 2$, ikincide $e = 3$'tür. $\mathfrak{D}$'deki üsler birinci cisimde $2$ ve $1$, ikincide $2$ ve $3$'tür. Sıradaki teorem, üssün ne zaman $e - 1$ olduğunu açıklar.

## Bir asaldaki üs

::: theorem thm:ramk-different-exponent (Diferentin üsleri)
$\mathfrak{P}$, $L$'nin, $K$'nin $\mathfrak{p}$ asalının üstünde olan ve dallanma indeksi $e$ olan bir asalı olsun. O zaman $\mathfrak{P}^{e-1}$, $\mathfrak{D}_{L/K}$'yi böler. $\mathfrak{P}$'nin $\mathfrak{D}_{L/K}$'deki üssü ancak ve ancak $e$, $\mathcal{O}_K/\mathfrak{p}$'nin karakteristiğine bölünmüyorsa $e - 1$'e eşittir.
:::

::: proof
$k = \mathcal{O}_K/\mathfrak{p}$ ve $\ell = \mathcal{O}_L/\mathfrak{P}$ olsun ve $\mathfrak{P}$, $\mathfrak{q}$'yu bölmemek üzere $\mathfrak{p}\mathcal{O}_L = \mathfrak{P}^e\mathfrak{q}$ yazın.

*Bir ölçüt.* $m \geq 0$ için $\mathfrak{P}^m$ ideali $\mathfrak{D}_{L/K}$'yi ancak ve ancak $\mathfrak{P}^{-m} \subseteq \mathcal{O}_L^\vee$ ise böler. $\mathfrak{P}^{-m}$, $\mathcal{O}_L$ ile çarpma altında kapalı olduğundan bu, $T = \operatorname{Tr}_{L/K}(\mathfrak{P}^{-m})$'nin $\mathcal{O}_K$'nin içinde olduğunu söyler. Burada $T$ bir $\mathcal{O}_K$-modülüdür ve $\mathfrak{p}$ tersinirdir, dolayısıyla bu ancak ve ancak $\mathfrak{p}T \subseteq \mathfrak{p}$ ise geçerlidir. İz $K$ üzerinde doğrusaldır, dolayısıyla $\mathfrak{p}T$, $\mathfrak{p}\mathfrak{P}^{-m}$'nin izlerinin kümesidir. O hâlde şu geçerlidir:
$$ \mathfrak{P}^m \mid \mathfrak{D}_{L/K} \iff \operatorname{Tr}_{L/K}(J) \subseteq \mathfrak{p} \quad \text{burada } J = \mathfrak{P}^{e-m}\mathfrak{q} . $$ {#eq:ramk-trace-criterion}
$m \leq e$ için $J$, $\mathcal{O}_L$'nin bir idealidir. @thm:ramk-fundamental ispatının 1 ve 2. adımları gereğince, $x \in \mathcal{O}_L$ için $\operatorname{Tr}_{L/K}(x)$'in $k$'deki sınıfı, $k$ üzerindeki $\mathcal{O}_L/\mathfrak{p}\mathcal{O}_L$ vektör uzayında $x$ ile çarpmanın izidir.

*$m = e - 1$ durumu.* Burada $J = \mathfrak{P}\mathfrak{q}$'dur. $x \in J$ için $x^e$ kuvveti $\mathfrak{p}\mathcal{O}_L$'dedir. Demek ki $\mathcal{O}_L/\mathfrak{p}\mathcal{O}_L$ üzerinde $x$ ile çarpma nilpotenttir ve izi $0$'dır. @eq:ramk-trace-criterion gereğince $\mathfrak{P}^{e-1}$, $\mathfrak{D}_{L/K}$'yi böler.

*$m = e$ durumu.* Burada $J = \mathfrak{q}$'dur. $\mathcal{O}_L/\mathfrak{p}\mathcal{O}_L \cong \mathcal{O}_L/\mathfrak{P}^e \times \mathcal{O}_L/\mathfrak{q}$'dur ve bir $x \in \mathfrak{q}$ elemanı ikinci çarpan üzerinde $0$ olarak etki eder. Birinci çarpan üzerinde $\mathfrak{P}^j/\mathfrak{P}^e$ zinciri vardır ve @eq:ramk-graded gereğince $x$, zincirin $e$ basamağının her birinde, $\ell$ üzerinde $\bar x$ sınıfıyla çarpma olarak etki eder. Demek ki şu geçerlidir:
$$ \operatorname{Tr}_{L/K}(x) \bmod \mathfrak{p} = e \cdot \operatorname{Tr}_{\ell/k}(\bar x) \quad \text{şu elemanlar için: } x \in \mathfrak{q} . $$ {#eq:ramk-e-times-trace}
$\mathfrak{q}$ ile $\mathfrak{P}$ aralarında asal olduğundan $\bar x$, $\ell$'deki her değeri alır. $k$ sonlu cisminin $\ell$ genişlemesi ayrılabilirdir, dolayısıyla $\operatorname{Tr}_{\ell/k}$ sıfır dönüşümü değildir. Demek ki $\operatorname{Tr}_{L/K}(\mathfrak{q}) \subseteq \mathfrak{p}$ ancak ve ancak $k$'de $e = 0$ ise geçerlidir. @eq:ramk-trace-criterion gereğince $\mathfrak{P}^e$, ancak ve ancak $k$'nin karakteristiği $e$'yi bölerse $\mathfrak{D}_{L/K}$'yi böler.
:::

::: lean thm:ramk-different-exponent
:::

$e = 1$ için teorem, $\mathfrak{P}$'nin $\mathfrak{D}_{L/K}$'yi bölmediğini söyler. $e \geq 2$ için böler. Demek ki *$\mathfrak{D}_{L/K}$'nin asal çarpanları, $e(\mathfrak{P}/\mathfrak{p}) \geq 2$ olan $\mathfrak{P}$ asallarıdır* ve $K$'nin yalnızca sonlu sayıda asalı $L$'de dallanır. $K = \mathbb{Q}$ için norm, @thm:ramk-discriminant teoremini yeniden, üstelik daha fazlasıyla verir: $p$, $e_i$'lerin hiçbirini bölmüyorsa $p$'nin $d_K$'deki üssü $\sum (e_i - 1)f_i$'dir. Dedekind'in cisminde $p = 503$ için bu $1$'dir. $e$'nin karakteristikle aralarında asal olduğu dallanmaya uysal, değilse vahşi denir. $2$ asalı $\mathbb{Q}(\sqrt{-5})$'te vahşi, $\mathbb{Q}(\sqrt[3]{2})$'de uysaldır.

## Kuleler

::: corollary cor:ramk-tower (Bir kulede diferent ve diskriminant)
$F \subseteq K \subseteq L$ sayı cisimleri olsun. O zaman şunlar geçerlidir:
$$ \mathfrak{D}_{L/F} = \mathfrak{D}_{L/K} \cdot \mathfrak{D}_{K/F}\mathcal{O}_L , \qquad \lvert d_L \rvert = \lvert d_K \rvert^{[L : K]} \cdot \operatorname{N}\mathfrak{D}_{L/K} . $$ {#eq:ramk-tower}
Demek ki $d_K^{[L : K]}$, $d_L$'yi böler.
:::

::: lean cor:ramk-tower
:::

İspat @exr:ramk-tower alıştırmasıdır. Bu, Bölüm 2'nin @ex:nrmd-i-sqrt5 örneğinden sonra duyurduğu formüldür. $L = \mathbb{Q}(i, \sqrt5)$ için $d_L = 400$'dür ve üç kuadratik alt cisim şunu verir:
$$ 400 = (-4)^2 \cdot 25 = 5^2 \cdot 16 = (-20)^2 \cdot 1 . $$ {#eq:ramk-400}
Son çarpanlar göreli diferentlerin normlarıdır. Demek ki $\mathbb{Q}(\sqrt{-5})$ üzerinde diferent $(1)$'dir ve $\mathbb{Q}(\sqrt{-5})$'in hiçbir asalı $L$'de dallanmaz.

::: check chk:ramk-different
1. $\mathbb{Q}(\sqrt5)$'in diferentini tanımdan bulun ve normunu kontrol edin.
2. $p$ tek sayı olan bir asal olsun. $(1 - \zeta_p)$'nin $\mathbb{Q}(\zeta_p)$'nin diferentindeki üssünü @thm:ramk-different-exponent ile bulun ve normunu @eq:nrmd-cyclotomic ile karşılaştırın.
3. $x^3 - x^2 + x + 1$'in bir kökünün cismi için $d_K = -44$'tür. $2$'nin ve $11$'in üstündeki asallar için $e$'yi ve diferentteki üsleri bulun.
:::
