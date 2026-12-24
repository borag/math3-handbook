---
title: "Yerelden globale"
source: content/T5-local-fields/08-different-discriminant/06-ldif-local-global.md
source_hash: "9d2e9b34"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi $E/F$ sayı cisimlerinin bir genişlemesi olsun. $E$'nin, $F$'nin $\mathfrak{p}$ asalının üstündeki bir $\mathfrak{P}$ asalı için $E_\mathfrak{P}$ ve $F_\mathfrak{p}$, tam sayılar halkaları $\mathcal{O}_\mathfrak{P}$ ve $\mathcal{O}_\mathfrak{p}$ olan tamlamalar olsun. T2, $\mathfrak{D}_{E/F}$ diferentini $E/F$'nin izleriyle tanımladı (@def:ramk-different). Onun $\mathfrak{P}$'deki üssünün yalnızca $E_\mathfrak{P}/F_\mathfrak{p}$ genişlemesine bağlı olduğunu gösteriyoruz.

::: theorem thm:ldif-local-global (Diferent yereldir) {lean="none: Mathlib has the different, but not its compatibility with completion"}
1. $E$'nin her $\mathfrak{P}$ asalı için $\mathfrak{P}$'nin $\mathfrak{D}_{E/F}$'deki üssü $d(E_\mathfrak{P}/F_\mathfrak{p})$'dir. Yani $\mathfrak{D}_{E/F}\mathcal{O}_\mathfrak{P} = \mathfrak{D}_{E_\mathfrak{P}/F_\mathfrak{p}}$'dir.
2. $F = \mathbb{Q}$ için
$$ \lvert d_E \rvert = \prod_p p^{s_p} , \qquad s_p = \sum_{\mathfrak{P} \mid p} f(\mathfrak{P}/p)\,d(E_\mathfrak{P}/\mathbb{Q}_p) = \sum_{\mathfrak{P} \mid p} v_p(\mathfrak{d}_{E_\mathfrak{P}/\mathbb{Q}_p}) . $$ {#eq:ldif-local-global}
:::

::: proof
*Madde 1.* $\mathfrak{P}^m$, $\mathfrak{P}$'nin $\mathfrak{D}_{E/F}$'deki kuvveti ve $d = d(E_\mathfrak{P}/F_\mathfrak{p})$ olsun. $E/F$'nin izinin yerel izlerin toplamı olmasını kullanıyoruz: $z \in E$ için $\operatorname{Tr}_{E/F}(z) = \sum_{\mathfrak{Q} \mid \mathfrak{p}} \operatorname{Tr}_{E_\mathfrak{Q}/F_\mathfrak{p}}(z)$'dir (@cor:lext-local-norm).

*$m \leq d$.* $\mathfrak{D}_{E/F}^{-1} = \mathcal{O}_E^\vee$ idealinin $v_\mathfrak{P}(x) = -m$ olan bir $x$ elemanı vardır. $x$'in $\mathcal{O}_\mathfrak{P}$'nin dualinde olduğunu gösteriyoruz. $y \in \mathcal{O}_\mathfrak{P}$ olsun. @prop:dede-crt gereğince, $E_\mathfrak{P}$'de $y$'ye yakın olan ve öteki her $\mathfrak{Q} \mid \mathfrak{p}$ için $E_\mathfrak{Q}$'da $0$'a yakın olan bir $z \in \mathcal{O}_E$ vardır. Onu, $x(z - y)$, $\mathcal{O}_\mathfrak{P}$'de ve bütün bu $\mathfrak{Q}$'lar için $xz$, $\mathcal{O}_\mathfrak{Q}$'da olacak kadar yakın seçiyoruz. O zaman
$$ \operatorname{Tr}_{E_\mathfrak{P}/F_\mathfrak{p}}(xy) = \operatorname{Tr}_{E/F}(xz) - \operatorname{Tr}_{E_\mathfrak{P}/F_\mathfrak{p}}(x(z - y)) - \sum_{\mathfrak{Q} \neq \mathfrak{P}} \operatorname{Tr}_{E_\mathfrak{Q}/F_\mathfrak{p}}(xz) . $$
Sağdaki bütün terimler $\mathcal{O}_\mathfrak{p}$'dedir, birincisi $x \in \mathcal{O}_E^\vee$ olduğu için.

*$d \leq m$.* @prop:dede-crt gereğince $v_\mathfrak{P}(x) = -d$ olan bir $x \in \mathfrak{P}^{-d}$ vardır. O zaman $E$'nin öteki bütün $\mathfrak{Q}$ asalları için $v_\mathfrak{Q}(x) \geq 0$'dır. $y \in \mathcal{O}_E$ olsun. $F$'nin bir $\mathfrak{q}$ asalında $\operatorname{Tr}_{E/F}(xy)$ elemanı yerel izlerin bir toplamıdır. $\mathfrak{Q} \neq \mathfrak{P}$'dekiler tamdır, çünkü $xy$ öyledir. $\mathfrak{P}$'deki tamdır, çünkü $x$, $\mathcal{O}_\mathfrak{P}$'nin dualindedir. Demek ki $\operatorname{Tr}_{E/F}(xy)$, $F$'nin her asalında tamdır, yani $\mathcal{O}_F$'dedir. O hâlde $x \in \mathcal{O}_E^\vee = \mathfrak{D}_{E/F}^{-1}$ ve $-d \geq -m$'dir.

*Madde 2.* @thm:ramk-different-norm gereğince $\lvert d_E \rvert$, $\mathfrak{D}_{E/\mathbb{Q}}$'nun normudur. $\mathfrak{P}$'nin normu $p^{f(\mathfrak{P}/p)}$'dir. Bu, $s_p$ için birinci formülü verir, ikincisi ise @prop:ldif-rules önermesinin 1. maddesidir.
:::

Teorem, tam cisimler üzerine her sonucu sayı cisimleri üzerine bir sonuca dönüştürür. Örneğin @thm:ldif-exponent, $\mathfrak{P}$'nin bir sayı cisminin diferentindeki üssünün en çok $e - 1 + e\,v_p(e)$ olduğunu söyler. T2'de yalnızca alt sınır vardı.

Teoremi kullanmak için tamlamalara ihtiyacımız vardır. $E = \mathbb{Q}(a)$ ve $h(x)$, $a$'nın minimal polinomu ise bunlar $h(x)$'in $\mathbb{Q}_p$ üzerindeki çarpanlarından gelir. Polinom, üs için bir üst sınır da verir.

::: corollary cor:ldif-factors (Polinomun çarpanları) {lean="none: the proof needs the local form of the different, which Mathlib does not have"}
$E = \mathbb{Q}(a)$ olmak üzere $a \in \mathcal{O}_E$ olsun ve $h = h_1 \cdots h_g$, minimal polinomunun $\mathbb{Q}_p$ üzerinde monik indirgenemez polinomlara ayrılışı olsun. $L_j = \mathbb{Q}_p[x]/(h_j)$ olsun. O zaman
$$ v_p(d_E) = \sum_{j = 1}^g v_p(\mathfrak{d}_{L_j/\mathbb{Q}_p}) , \qquad v_p(\operatorname{disc}h) = \sum_{j = 1}^g v_p(\operatorname{disc}h_j) + 2\sum_{i < j} v_p(\operatorname{Res}(h_i, h_j)) . $$ {#eq:ldif-factors}
Burada $\operatorname{Res}(h_i, h_j)$, iki polinomun [[resultant|resültantıdır]].
:::

::: proof
Birinci formül teoremdir, çünkü $L_j$'ler, $E$'nin $p$'nin üstündeki tamlamalarıdır (@thm:lext-tensor). İkincisi için $\operatorname{disc}h$'yi, $h(x)$'in kök çiftleri üzerinden bütün $(\alpha - \beta)^2$'lerin çarpımı olarak yazın. Bir $h_j(x)$ çarpanının içindeki çiftler $\operatorname{disc}h_j$'yi verir. Bir kökü $h_i(x)$'te, bir kökü $h_j(x)$'te olan çiftler $\operatorname{Res}(h_i, h_j)^2$'yi verir.
:::

@thm:nrmd-index gereğince $\operatorname{disc}h$, $d_E$ ile bir tam sayının karesinin çarpımıdır. Demek ki $v_p(\operatorname{disc}h) - v_p(d_E)$ çift sayıdır ve negatif değildir.

Demek ki bir asal $\operatorname{disc}h$'yi iki nedenle gereğinden çok bölebilir. Bir çarpanın $\mathbb{Z}_p[x]/(h_j)$ halkası gereğinden küçük olabilir ya da farklı çarpanların kökleri birbirine yakın olabilir.

::: example ex:ldif-cube-root-ten ($\mathbb{Q}(\sqrt[3]{10})$'un bütün asalları)
$p = 2$ ve $p = 5$ için $e = 3$ ve $f = 1$ olan tek bir yer vardır. Uysaldır, dolayısıyla $d = 2$'dir. $p = 3$ için yerler $e = 1$ ve $e = 2$ olan yerlerdir. İkisi de uysaldır, $d = 0$ ve $d = 1$'dir. $p = 7$ için $f = 3$ ve $d = 0$ olan tek bir yer vardır. @fig:ldif-local-global bu yerleri gösterir. Demek ki $\lvert d_E \rvert = 2^2 \cdot 3 \cdot 5^2 = 300$'dür. Hiçbir türev ve hiçbir tam taban gerekmedi, yalnızca $e$ ve $f$ gerekti.
:::

::: figure fig:ldif-local-global {fig=t5-ldif-local-global width=0.95}
$E = \mathbb{Q}(\sqrt[3]{10})$'un $2$, $3$, $5$ ve $7$'nin üstündeki yerleri. Her kutu, $e$, $f$ ve $d$ sayılarıyla bir tamlamadır. Genişlik $ef$ derecesidir. Bir satırdaki $f \cdot d$ sayılarının toplamı, $p$'nin $d_E = -300$'deki üssüdür.
:::

::: example ex:ldif-dedekind (Dedekind'in kübik cismi)
Bölüm 3, diskriminantı $-2012 = -4 \cdot 503$ olan $P(x) = x^3 + x^2 - 2x + 8$ ile başladı. $4$ çarpanı, bir kökün $E$ cismi için $d_E$'nin bir parçası mıdır? $\mathbb{Q}_2$ üzerinde polinomun, değerlemeleri $0$, $1$ ve $2$ olan üç kökü vardır. Demek ki $2$'nin üstündeki bütün tamlamalar $\mathbb{Q}_2$'dir ve $2$'nin $d_E$'deki üssü $0$'dır. $4$ çarpanı çift sayı olan iki kökten gelir. Farklarının değerlemesi $1$'dir ve bunun karesi $4$ ile bir birimin çarpımıdır.

$503$ asalı $\operatorname{disc}P$'yi bir kez böler. $503$'ün $\operatorname{disc}P$'deki ve $d_E$'deki üsleri bir çift sayı kadar farklıdır, dolayısıyla $503$, $d_E$'yi bir kez böler. O hâlde $\lvert d_E \rvert = 503$'tür. T2'de bu, Dedekind'in tam tabanını gerektiriyordu.
:::

::: example ex:ldif-sextic ($x^3 - 2$'nin parçalanma cismi)
$E = \mathbb{Q}(\zeta_3, \sqrt[3]2)$ olsun; derecesi $6$'dır. $3$'ün üstünde $e = 6$ olan tek bir yer vardır, çünkü @ex:lunr-splitting örneğindeki tamlamanın derecesi $6$'dır. @ex:ldif-hilbert gereğince üssü, $0$ ve $1$ sıçramalarından, $d = 7$'dir. $2$'nin üstünde $e = 3$ ve $f = 2$ olan tek bir yer vardır. Uysaldır, dolayısıyla $d = 2$ ve $s_2 = 2 \cdot 2 = 4$'tür. Öteki bütün asallar dallanmaz, çünkü $x^3 - 2$'nin ve $x^2 + x + 1$'in diskriminantlarını bölmezler. Demek ki
$$ \lvert d_E \rvert = 2^4 \cdot 3^7 = 34992 . $$
$E$'nin üç karmaşık gömme çifti vardır ve gerçek gömmesi yoktur, dolayısıyla @prop:nrmd-sign gereğince $d_E = -34992$'dir.
:::

::: pitfall pit:ldif-global (Diskriminantın üssü bir toplamdır)
$p$'nin $d_E$'deki üssü, tek bir yerel diferentin üssü değildir. $p$'nin üstündeki bütün yerler sayılır ve her biri $f$ çarpanıyla sayılır. Galois cisimleri için $p$'nin üstündeki bütün yerlerin $e$, $f$ ve $d$'si aynıdır ve üs $\frac{[E : \mathbb{Q}]}e \cdot d$'dir. @ex:ldif-sextic ve $p = 2$ için bu, $\frac63 \cdot 2 = 4$'tür.
:::

::: check chk:ldif-local-global
1. $\mathbb{Q}(i, \sqrt5)$'in diskriminantını $2$ ve $5$'in üstündeki tamlamalardan bulun.
2. $x^3 - x - 2$ polinomunun diskriminantı $-104$'tür. Bir kökün $E$ cismi için $d_E$'yi bulun.
3. $E$'yi $h(x)$'in bir kökü üretsin; $h(x) \equiv (x - 1)^2(x - 2) \pmod p$ ve $v_p(\operatorname{disc}h) = 1$ olsun. Tek sayı olan $p$ için $E$'nin $p$'nin üstündeki yerleri nelerdir?
:::
