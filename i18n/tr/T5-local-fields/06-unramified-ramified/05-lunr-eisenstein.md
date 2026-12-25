---
title: "Tam dallanan genişlemeler"
source: content/T5-local-fields/06-unramified-ramified/05-lunr-eisenstein.md
source_hash: "17dd78cd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@cor:lunr-inertia-field gereğince bir genişlemenin ikinci adımı olan $L/L_0$ için $f = 1$'dir. Şimdi bu durumu inceliyoruz.

::: definition def:lunr-totally-ramified (Tam dallanan genişleme)
Ayrık bir değerlemesi olan tam cisimlerin sonlu bir $L/K$ genişlemesine, $f(L/K) = 1$ ise **tam dallanan genişleme** (totally ramified extension) denir. O zaman $e(L/K) = [L : K]$'dir.
:::

::: lean def:lunr-totally-ramified
:::

Açılıştaki altı dallanmış cismin her biri aynı biçimde bir polinomdan geldi.

::: definition def:lunr-eisenstein (Değerlemeli bir cisim üzerinde Eisenstein polinomu)
$K$ üzerinde bir **Eisenstein polinomu** (Eisenstein polynomial), şu biçimde monik bir polinomdur:
$$ g(x) = x^n + a_{n - 1}x^{n - 1} + \dots + a_1x + a_0 , \qquad v_K(a_i) \geq 1 \text{ şunların her biri için: } i , \quad v_K(a_0) = 1 . $$ {#eq:lunr-eisenstein}
:::

::: lean def:lunr-eisenstein
:::

$K = \mathbb{Q}_p$ ve $a_i$ tam sayıları için bunlar, [[eisenstein-criterion|Eisenstein ölçütündeki]] (A4, @thm:irrt-eisenstein) monik polinomlardır. Orada bir polinomun indirgenemez olduğunu göstermek için bir araçtırlar. Burada ise genişlemelerin bütün bir sınıfını betimlerler.

Bir Eisenstein polinomunun Newton çokgeninin, @fig:lunr-eisenstein içindeki gibi, $(0, 1)$'den $(n, 0)$'a giden yalnız bir kenarı vardır. Üzerinde koordinatları tam sayı olan başka nokta yoktur.

::: figure fig:lunr-eisenstein {fig=t5-lunr-eisenstein width=0.95}
Solda: $\mathbb{Q}_2$ üzerinde $x^5 + 2x^3 + 4x + 2$ Eisenstein polinomunun Newton çokgeni. Uçlar dışında bütün noktalar, eğimi $-\frac15$ olan kenarın yukarısındadır. Sağda: bir $\Pi$ kökünün kuvvetlerinin değerlemeleri. $1, \Pi, \dots, \Pi^4$ elemanları $1$ ile $\pi$ arasındaki düzeyleri doldurur, dolayısıyla tam sayıların bir tabanıdır.
:::

::: theorem thm:lunr-eisenstein (Tam dallanan genişlemeler) {lean="none: this library has only the irreducibility of an Eisenstein polynomial, not the extension and its ring of integers"}
$K$ ayrık bir değerlemeyle tam olsun ve $n \geq 1$ olsun.

1. $g(x)$, $K$ üzerinde, bir $\Pi \in \bar K$ kökü olan $n$ dereceli bir Eisenstein polinomu ve $L = K(\Pi)$ olsun. O zaman $g(x)$ indirgenemezdir, $L/K$, $n$ dereceli tam dallanan bir genişlemedir, $\Pi$, $L$'nin bir yerel üretecidir ve $\mathcal{O}_L = \mathcal{O}_K[\Pi]$'dir.
2. $L/K$, $n$ dereceli tam dallanan bir genişleme ve $\Pi$, $L$'nin herhangi bir yerel üreteci olsun. O zaman $L = K(\Pi)$ ve $\mathcal{O}_L = \mathcal{O}_K[\Pi]$'dir ve $\Pi$'nin minimal polinomu $n$ dereceli bir Eisenstein polinomudur.
:::

::: proof
*Madde 1.* Newton çokgeninin eğimi $-\frac1n$ olan yalnız bir kenarı vardır, dolayısıyla $v(\Pi) = \frac1n$'dir (@thm:lext-newton-polygon). $L$'nin değer grubu $\frac1n$'yi içerir. Dolayısıyla şu geçerlidir:
$$ n \leq e(L/K) \leq [L : K] \leq \deg g = n . $$
Demek ki $g(x)$, $\Pi$'nin minimal polinomudur ve $e(L/K) = n$'dir. Değer grubu $\frac1n\mathbb{Z}$'dir, dolayısıyla $\Pi$ bir yerel üreteçtir. $f = 1$ ve $w_1 = 1$ ile @thm:lext-ef gereğince $1, \Pi, \dots, \Pi^{n - 1}$ kuvvetleri $\mathcal{O}_L$'nin $\mathcal{O}_K$ üzerindeki bir tabanıdır.

*Madde 2.* $e(L/K) = n$'dir, dolayısıyla $v(\Pi) = \frac1n$'dir. Yine @thm:lext-ef gereğince $1, \dots, \Pi^{n - 1}$ kuvvetleri $\mathcal{O}_L$'nin $\mathcal{O}_K$ üzerindeki ve $L$'nin $K$ üzerindeki bir tabanıdır. Demek ki $\Pi$'nin derecesi $n$'dir. $g(x)$ onun minimal polinomu olsun. $n$ kökün hepsi $\Pi$'nin eşleniğidir ve değerlemeleri $\frac1n$'dir. $a_{n - i}$ katsayısı, işaret farkıyla, $i$ kökün çarpımlarının bir toplamıdır. Demek ki $i \geq 1$ için $v(a_{n - i}) \geq \frac in > 0$'dır ve bu değerleme bir tam sayı ya da $\infty$'dur. Bütün köklerin çarpımı $\pm a_0$'dır, dolayısıyla $v(a_0) = 1$'dir.
:::

Önceki kısımla birlikte bu, kalan sınıfı cismi genişlemesi ayrılabilir olan her sonlu genişlemeyi betimler.

::: corollary cor:lunr-structure (İki adım) {lean="none: the proof needs the largest unramified subfield, which Mathlib does not have"}
$L/K$, kalan sınıfı cismi genişlemesi ayrılabilir olan sonlu bir genişleme olsun. O zaman $L = K(a, \Pi)$'dir; burada $a \in \mathcal{O}_L$, $L_0 = K(a)$'yı üretir, sınıfı $\ell$'yi $k$ üzerinde üretir ve $\Pi$, $L_0$ üzerinde $e(L/K)$ dereceli bir Eisenstein polinomunun bir köküdür. $\mathcal{O}_L = \mathcal{O}_K[a, \Pi]$'dir.
:::

::: proof
$L_0$ cismi @cor:lunr-inertia-field sonucundaki cisimdir ve $a$, @thm:lunr-unramified teoremindeki gibidir. $L/L_0$ genişlemesi $e(L/K)$ dereceli tam dallanan bir genişlemedir, dolayısıyla teoremin 2. maddesi uygulanır. Son olarak $\mathcal{O}_L = \mathcal{O}_{L_0}[\Pi]$ ve $\mathcal{O}_{L_0} = \mathcal{O}_K[a]$'dır.
:::

::: pitfall pit:lunr-eisenstein (Eisenstein olan polinomdur, cisim değil)
$x^2 - 3$ polinomu $\mathbb{Q}_2$ üzerinde bir Eisenstein polinomu değildir, ama $\mathbb{Q}_2(\sqrt3)$ tam dallanır. $\sqrt3$ kökü bir birimdir, bir yerel üreteç değildir. $\sqrt3 - 1$ yerel üretecinin Eisenstein polinomu $x^2 + 2x - 2$'dir. Bir kaydırma her zaman yardımcı olmaz: $x^2 - 12$'nin $\mathbb{Q}_2$ üzerindeki bir kökünün değerlemesi $1$'dir ve burada önce $2$'ye böleriz, sonra kaydırırız.
:::

::: example ex:lunr-uniformizer (Bir yerel üreteç nasıl bulunur)
$L = \mathbb{Q}_2(\sqrt2, \sqrt3)$ olsun. $2$, $3$ ve $6$'nın kare sınıfları $5$'in sınıfı değildir, dolayısıyla $L$ dallanmamış bir kuadratik genişleme içermez. Dolayısıyla $L$ tam dallanır, derecesi $4$'tür ve bir yerel üretecin değerlemesi $\frac14$'tür. Değerlemesi $\frac12$ olan iki eleman biliyoruz: $\sqrt2$ ve $\sqrt3 - 1$ sayıları. Oranları bir birimdir:
$$ w = \frac{\sqrt3 - 1}{\sqrt2} , \qquad w^2 = 2 - \sqrt3 , \qquad w^4 - 4w^2 + 1 = 0 . $$
Kalan sınıfı cismi $\mathbb{F}_2$'dir, dolayısıyla $w \equiv 1$'dir ve $\Pi = w - 1$'in değerlemesi pozitiftir. Polinomu şudur:
$$ (x + 1)^4 - 4(x + 1)^2 + 1 = x^4 + 4x^3 + 2x^2 - 4x - 2 . $$
Bu bir Eisenstein polinomudur. Demek ki $v(\Pi) = \frac14$ ve $\mathcal{O}_L = \mathbb{Z}_2[\Pi] = \mathbb{Z}_2[w]$'dir. Yöntem geneldir: değerlemesi aynı olan iki elemanı birbirine bölün, oranın sınıfının bir temsilcisini çıkarın ve değerlemeye yeniden bakın.
:::

::: example ex:lunr-splitting ($x^3 - 2$'nin parçalanma cismi)
$\alpha = \sqrt[3]2$ ve $\zeta = \zeta_3$ olsun. Üç asal için $M = \mathbb{Q}_p(\alpha, \zeta)$'nın $e$ ve $f$'sini buluyoruz.

*$p = 3$.* Burada $2$ bir birimdir ve $2^3 \equiv 2 \pmod 3$'tür. Demek ki $\beta = \alpha - 2$ alıyoruz. Bu,
$$ (x + 2)^3 - 2 = x^3 + 6x^2 + 12x + 6 , $$
polinomunun, yani bir Eisenstein polinomunun bir köküdür. Demek ki $v(\beta) = \frac13$'tür ve $\mathbb{Q}_3(\alpha)$, $3$ dereceli tam dallanan bir genişlemedir. $\zeta - 1$ sayısı $(x + 1)^2 + (x + 1) + 1 = x^2 + 3x + 3$'ün bir köküdür, dolayısıyla $v(\zeta - 1) = \frac12$'dir. O zaman $\frac{\zeta - 1}\beta$'nın değerlemesi $\frac16$'dır. Demek ki $e(M/\mathbb{Q}_3) \geq 6$'dır ve $M$, $6$ dereceli tam dallanan bir genişlemedir. Bu eleman bir yerel üreteçtir ve minimal polinomu $6$ dereceli bir Eisenstein polinomudur.

*$p = 5$.* $3^3 = 27 \equiv 2 \pmod 5$'tir ve $3x^2$ türevi $3$'te bir birimdir. Demek ki $\mathbb{Q}_5$, $2$'nin tek bir küpkökünü içerir. $5$'in $3$ modülündeki mertebesi $2$'dir, dolayısıyla $M = \mathbb{Q}_5(\zeta)$, $2$ dereceli dallanmamış bir genişlemedir.

*$p = 7$.* $7$ modülündeki küpler $0, 1, -1$'dir. Demek ki $x^3 - 2$, $7$ modülünde indirgenemezdir ve $M = \mathbb{Q}_7(\alpha)$, $3$ dereceli dallanmamış bir genişlemedir. $\zeta$'yı içerir, çünkü $\mathbb{Q}_7$ onu içerir.

$p = 2$ için @ex:lext-ef-six örneğinde $e = 3$ ve $f = 2$ bulmuştuk. Dört $(e, f)$ ikilisinin hepsi $\mathbb{Q}$ üzerindeki tek bir polinomdan gelir.
:::

::: check chk:lunr-eisenstein
1. $x^3 + 6x + 3$, $x^3 + 3x + 9$ ve $x^3 - 3x + 1$ polinomlarından hangileri $\mathbb{Q}_3$ üzerinde Eisenstein polinomudur? Üçüncüsünün de tam dallanan bir genişleme verdiğini gösterin.
2. $g(x)$, $K$ üzerinde $n$ dereceli bir Eisenstein polinomu olsun. Hangi sonlu $M/K$ genişlemeleri için $M$ üzerinde bir Eisenstein polinomudur?
3. $\Pi$, $x^3 - 2x + 2$'nin $\mathbb{Q}_2$ üzerindeki bir kökü olsun. $\frac2\Pi$'yi $1, \Pi, \Pi^2$ tabanında yazın.
:::
