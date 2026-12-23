---
title: Alıştırmalar
source: content/F5-computability/09-incompleteness-theorems/exercises.md
source_hash: "e8c7bd39"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ginc-is-sigma-one {level=1}
Bu formüllerden hangileri $\Sigma_1$ formülüdür ve hangileri $\mathfrak{N}$ içinde bir $\Sigma_1$ formülüne denktir?

1. $\exists z \, (x \cdot z = y)$.
2. $\forall z < y \, \exists u \, (u + z = y)$.
3. $\neg \exists u \, (u \cdot u = x)$.
4. $\forall z \, \exists u \, (z < u \wedge x < u)$.
:::

::: exercise exr:ginc-composite {level=1}
$\mathfrak{N}$ içinde bileşik sayıları tanımlayan sınırlı bir $\gamma(x)$ formülü yazın. $\mathsf{Q} \vdash \gamma(\overline{91})$ ve $\mathsf{Q} \vdash \neg \gamma(\overline{13})$ olmasının nedenini açıklayın.
:::

::: exercise exr:ginc-two-plus-two {level=1}
@def:pa-robinson içindeki Q4 ve Q5 aksiyomlarından $\bar{2} + \bar{2} = \bar{4}$ eşitliğini ispatlayın ve her satırda kullandığınız aksiyomun adını yazın.
:::

::: exercise exr:ginc-search {level=1}
`Search`, $z = 0, 1, 2, \dots$ kodlarını dener ve $z$'yi $\pi(x, y) = z$ olan $(x, y)$ ikilisi olarak okur (@alg:rgm-pair). $\exists x \, \exists y \, (x + y = \bar{3} \wedge x \cdot y = \bar{2})$ için hangi ikiliyi ilk önce bulur ve bu hangi kodda olur?
:::

::: exercise exr:ginc-factorial {level=2}
Faktöriyelin $y = x!$ grafiği için, $\beta$ fonksiyonunun F2 içindeki $B(c, d, i, w)$ formülünü kullanarak bir $\Sigma_1$ formülü yazın. Bir yazmaç programından geçmeyin.
:::

::: exercise exr:ginc-q-theorems-ce {level=2}
$\mathsf{Q}$'nun teoremlerinin h.s. bir küme oluşturduğunu ve bu kümenin karar verilebilir olmadığını gösterin. $\mathsf{Q}$'nun çürüttüğü cümlelerin kümesi h.s. midir? Karar verilebilir midir?
:::

::: exercise exr:ginc-pi-one {level=2}
$\mathsf{Q}$'nun, doğru bir $\Pi_1$ cümlesi olan $\forall x \, (\bar{0} + x = x)$ cümlesini ispatlamadığını gösterin. Model olarak, $a$ ve $b$ adlı iki yeni elemanı olan $\mathbb{N}$'yi alın ve bu elemanlar üzerinde $S$, $+$ ve $\cdot$ işlemlerini elle tanımlayın.
:::

::: exercise exr:ginc-presburger-fails {level=2}
$(\mathbb{N}, 0, S, +, <)$ dilindeki Presburger aritmetiği $\mathsf{Pr}$ karar verilebilirdir (@thm:pa-presburger-complete). @thm:ginc-undecidable ispatı bunun için nerede bozulur? Hangi kümeleri tanımsız bırakır?
:::

::: exercise exr:ginc-self-inconsistent {level=2}
$T$, $\mathsf{PA} + \neg \mathrm{Con}_{\mathsf{PA}}$ olsun. $T$'nin tutarlı olduğunu, $T \vdash \neg \mathrm{Con}_T$ olduğunu ve $T$'nin standart modeli olmadığını gösterin.
:::

::: exercise exr:ginc-lob-cases {level=2}
$T$, @thm:ginc-lob içindeki gibi ve tutarlı olsun. $T$, $\bar{0} = \bar{0}$, $\bot$ ve $\mathrm{Con}_T$ cümlelerinin hangileri için $\Box \varphi \to \varphi$ cümlesini ispatlar?
:::

::: exercise exr:ginc-graph-sigma-one {level=3}
Bir $f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ kısmi fonksiyonunun ancak ve ancak grafiği $\Sigma_1$ ise hesaplanabilir olduğunu gösterin. Ayrıca tam bir $f$ fonksiyonunun ancak ve ancak grafiği karar verilebilir ise hesaplanabilir olduğunu gösterin.
:::

::: exercise exr:ginc-represented-computable {level=3}
@thm:ginc-representability teoreminin karşıtını ispatlayın: $\mathsf{Q}$ içinde temsil edilebilen her tam $f \colon \mathbb{N} \to \mathbb{N}$ fonksiyonu hesaplanabilirdir.
:::

::: exercise exr:ginc-productive {level=3}
$T \supseteq \mathsf{Q}$ teorisinin aksiyomları h.s. ve teoremleri doğru olsun, ayrıca $W_i = \{ e : T \vdash \neg \kappa(\bar{e}) \}$ olsun. $\neg \kappa(\bar{i})$ cümlesinin doğru olduğunu ve $T$ içinde ispatlanamadığını gösterin. Böylece @prop:ginc-th-n-not-ce içindeki doğru ama ispatlanamayan cümle $T$'den hesaplanabilir.
:::

::: exercise exr:ginc-lob-from-second {level=3}
Löb teoremini ikinci teoremden türetin. $T \vdash \Box \varphi \to \varphi$ ve $T \nvdash \varphi$ olduğunu varsayın ve ikinci teoremi $T + \neg \varphi$ üzerine uygulayın. $\mathsf{PA}$'nın $\mathrm{Con}_{T + \neg \varphi} \leftrightarrow \neg \Box \varphi$ denkliğini ispatladığını kullanın; bu, biçimselleştirilmiş çıkarım teoremidir.
:::

::: exercise exr:ginc-godel1931 {level=4 source=godel1931}
Gödel $\omega$-tutarlılığı varsaydı: hiçbir $\varphi(x)$ için $T \vdash \exists x \, \varphi(x)$ ve her $n$ için $T \vdash \neg \varphi(\bar{n})$ olmaz. $T \supseteq \mathsf{Q}$ teorisinin aksiyomları karar verilebilir olsun ve $T \vdash G \leftrightarrow \neg \Box G$ olsun. Hiçbir yanlış $\Sigma_1$ cümlesi $T$'nin teoremi değilse $T \nvdash \neg G$ olduğunu gösterin; bu daha zayıf bir varsayımdır. @exr:ginc-self-inconsistent alıştırmasındaki teorinin tutarlı olduğunu ve $\omega$-tutarlı olmadığını gösterin.
:::

::: exercise exr:ginc-tennenbaum1959 {level=4 source=tennenbaum1959}
Tennenbaum teoremi sıralamadan değil, $+$ ve $\cdot$ işlemlerinden söz eder. $\mathbb{N}$ üzerinde, sayılabilir standart olmayan bir $\mathsf{PA}$ modelinin tipinde hesaplanabilir bir doğrusal sıralama kurun: $\mathbb{N}$, ardından $\mathbb{Q}$ tane $\mathbb{Z}$ kopyası (@thm:pa-order-type).
:::

::: exercise exr:ginc-compute {level=2 compute=true}
`examples/F5/arith` Go paketini kullanın.

1. `Formula` fonksiyonunu, toplama, çarpma ve kesik çıkarma için `examples/F5/regm` içindeki `Add`, `Mult` ve `Monus` programları üzerinde $k = 2$ ile çalıştırın. $B$ atomlarını `Count` ile sayın ve her formülün $\Sigma_1$ olduğunu `IsSigmaOne` ile kontrol edin.
2. $(2, 1)$ girdisi için tanıkları `Witness` ile kurun. $t$ değerini ve $d$ ile $c$ sayılarının basamak sayısını yazın.
3. $x + y \leq 3$ olan bütün girdiler için, her formülün doğru çıktıda sağlandığını ve yanlış çıktıda sağlanmadığını `Check` ile kontrol edin.
:::

::: exercise exr:ginc-lean-beta {level=2 lean=true}
Lean ve Mathlib ile `Nat.beta_unbeta_coe` kullanarak `Nat.beta (Nat.unbeta [2, 7, 1]) 1 = 7` eşitliğini ispatlayın. `Nat.unbeta`, @alg:ginc-witness algoritmasının hangi adımını yapar?
:::

::: lean exr:ginc-lean-beta
:::
