---
title: "Çözümler"
source: content/T5-local-fields/08-different-discriminant/solutions.md
source_hash: "886bfe03"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ldif-opening
1. $-108 = -2^2 \cdot 3^3$ diskriminantında $2$ ve $3$ asalları vardır. $p = 2$ için $x^3 - 2$ polinomu Eisenstein'dır ve $2$ üssünü verir. $p = 3$ için $(x + 2)^3 - 2 = x^3 + 6x^2 + 12x + 6$ kullanıyoruz. Diskriminantı aynı olan bir Eisenstein polinomudur, dolayısıyla üs $3$'tür. Cismin diskriminantı $-108$'dir.
2. $3$'ün birinci kuvveti cismin diskriminantını böler ve $3^3$, $-27m^2$'yi bölen en büyük kuvvettir.
3. $x^2 + 5$'in diskriminantı $-20$'dir. $5$'te bu polinom Eisenstein'dır ve üs $1$'dir. $2$'de $(x + 1)^2 + 5 = x^2 + 2x + 6$ polinomu Eisenstein'dır ve üs $2$'dir. Demek ki yerel parçalar $2^2$ ve $5$'tir.
:::

::: answer chk:ldif-different
1. $\omega = \frac{1 + \sqrt5}2$ olsun. O zaman $\operatorname{Tr}(1) = 2$, $\operatorname{Tr}(\omega) = 1$ ve $\operatorname{Tr}(\omega^2) = \operatorname{Tr}(\omega + 1) = 3$'tür. Determinant $2 \cdot 3 - 1 = 5$'tir ve bir birimdir. Demek ki $\mathfrak{d}_{L/K} = \mathbb{Z}_2$ ve $\mathfrak{D}_{L/K} = \mathcal{O}_L$'dir.
2. $L = \mathbb{Q}_2(\sqrt5)$ olsun; bu cisim dallanmamıştır. $M$'nin $\sqrt3 - 1$ yerel üretecinin $L$ üzerindeki polinomu $x^2 + 2x - 2$'dir, dolayısıyla $1, \sqrt3$, $\mathcal{O}_M$'nin $\mathcal{O}_L$ üzerinde bir tabanıdır. @ex:ldif-two-fields örneğindeki gibi $d(M/L) = 2$ elde ederiz. Demek ki $d(M/\mathbb{Q}_2) = 2 + 1 \cdot 0 = 2$'dir.
3. Hayır. $m = 0$ ile 3. kural gereğince $\mathcal{O}_L$'nin izi, $r = \lfloor d/e \rfloor \geq 1$ olmak üzere $\pi^r\mathcal{O}_K$'dir.
:::

::: answer chk:ldif-derivative
1. $x^3 - 5$ Eisenstein'dır ve $3\Pi^2$ türevinin değerlemesi $2$'dir. Demek ki $d = 2$'dir.
2. $\mathcal{O}_L = \mathbb{Z}_p[\zeta]$'dır ve $\zeta$'nın eşlenikleri, $1 \leq a \leq p - 1$ olmak üzere $\zeta^a$'lardır. $a \neq 1$ için $\zeta - \zeta^a = \zeta(1 - \zeta^{a - 1})$ farkının değerlemesi $1$'dir. Bunlardan $p - 2$ tane vardır.
3. Kökü $\zeta_3$ olan $x^2 + x + 1$ için. Türev $2\zeta_3 + 1 = \sqrt{-3}$'tür ve bir birimdir; genişleme de dallanmamıştır. $x^2 + 3$ için türev $2\sqrt{-3}$'tür ve değerlemesi $1$'dir.
:::

::: answer chk:ldif-hilbert
1. Toplam $G_0$ ile başlar. Demek ki $d = 1 + 1 = 2$'dir. $G_{-1}$ grubu sayılmaz. Kule de $2$ verdi.
2. $G_0 = \dots = G_t$'nin mertebesi $p$'dir ve $G_{t + 1} = 1$'dir. Demek ki $d = (p - 1)(t + 1)$'dir.
3. Burada $L = \mathbb{Q}_3(\zeta_9)$ ve $H = \{\pm1\}$'dir. $L/M$ genişlemesi $e = 2$ ile uysaldır, dolayısıyla $d(L/M) = 1$ ve $d(M/\mathbb{Q}_3) = \frac{9 - 1}2 = 4$'tür.
:::

::: answer chk:ldif-exponent
1. En küçük terimler $i = 1$ için $4$, sonra $i = 3$ için $4 + 2 = 6$ ve $i = 4$ için $8 + 3 = 11$'dir. Demek ki $d$, sırasıyla $4$, $6$ ve $11$'dir.
2. $i = 1, 2, 4, 5$ için terimler $6v(a_i) + i - 1$'dir, $i = 3$ için terim en az $12 + 2$'dir ve $i = 6$ için terim $6 + 5 = 11$'dir. Demek ki üsler $6$, $7$, $9$, $10$ ve $11$'dir.
3. $v_L(2) = 2$ olduğundan @thm:ldif-exponent gereğince $d$, $2$ ya da $3$'tür. Diskriminantın üssü $f \cdot d$'dir. Demek ki kuvvetler $2^6$ ve $2^9$'dur. İkisi de, derecesi $3$ olan dallanmamış genişlemeye eklenen $\sqrt3$ ve $\sqrt2$ için, ortaya çıkar.
:::

::: answer chk:ldif-local-global
1. $\sqrt3$'ün yerine $\sqrt{-1}$ ile @chk:ldif-hilbert gereğince, $2$'nin üstünde $e = 2$, $f = 2$ ve $d = 2$ olan tek bir yer vardır. Bu, $2^4$ verir. $5$'in üstünde $-1$ sayısı bir karedir, dolayısıyla tamlaması $\mathbb{Q}_5(\sqrt5)$ olan iki yer vardır, her biri için $f = 1$ ve $d = 1$'dir. Bunlar $5^2$ verir. Cismin iki karmaşık gömme çifti vardır, dolayısıyla diskriminant $2^4 \cdot 5^2 = 400$'dür.
2. $-104 = -2^3 \cdot 13$'tür. @thm:nrmd-index gereğince $d_E$'deki üsler de tek sayıdır. Demek ki $13$ bir kez görülür. $2$'nin üssü $1$ ya da $3$'tür. O zaman $2$ dallanır, ama $e = 3$ ile değil, çünkü bu, $2$ üssünü verir. Demek ki $e = 2$ olan bir yer vardır. Vahşidir ve $d \geq 2$'dir. Demek ki üs $3$'tür ve $d_E = -104$'tür.
3. Hensel lemması gereğince $\mathbb{Z}_p$ üzerinde $h = (x - c)q(x)$'tir; burada $q(x) \equiv (x - 1)^2$'dir ve $\operatorname{Res}(x - c, q)$ bir birimdir. Demek ki $v_p(\operatorname{disc}q) = 1$'dir. O hâlde $q(x)$, dallanan bir kuadratik genişlemeye aittir. $e = 2$ olan bir yer ve $e = f = 1$ olan bir yer vardır.
:::

::: answer chk:ldif-pure
1. $2^6 = 64 \equiv 15 \pmod{49}$, dolayısıyla $s = 7$'dir. İşaret $(-1)^3$'tür ve $d_E = -7^7 \cdot 2^6$'dır. $\sqrt[5]{10}$ için $5 \mid m$, dolayısıyla $s = 9$ ve $d_E = 5^9 \cdot 2^4$'tür.
2. $m^4 \equiv 1 \pmod{25}$'in çözümleri $\pm1$ ve $\pm7$'dir. Demek ki $m = 7, 18, 24$'tür.
3. $\pm p^pm^{p - 1}$'i @eq:ldif-pure ile karşılaştırıyoruz. $m$'yi bölen bir $q \neq p$ asalı için üsler ancak ve ancak $v_q(m) = 1$ ise uyuşur. $p \mid m$ için bunlar $p + (p - 1)v_p(m)$ ve $2p - 1$'dir, dolayısıyla koşul yine $v_p(m) = 1$'dir. $p \nmid m$ için $m^{p - 1} \not\equiv 1 \pmod{p^2}$ gerekir. Demek ki $m$ karesiz olmalıdır ve $p \nmid m$ ise bu son koşul sağlanmalıdır.
:::

::: answer chk:ldif-finite
1. Sınır $2^{2 \cdot 2 - 1} = 8$'dir. Cisimler, diskriminantları $-4$, $8$ ve $-8$ olan $\mathbb{Q}(i)$, $\mathbb{Q}(\sqrt2)$ ve $\mathbb{Q}(\sqrt{-2})$'dir.
2. $D = 4 \cdot 729 - 27 \cdot 36 = 1944 = 2^3 \cdot 3^5$'tir. $p = 2$ için $h(x) \equiv x(x + 1)^2$'dir ve çift sayı olan bir $D' = 486$ ile $D = 4 \cdot 486$'dır, dolayısıyla $s_2 = 3$'tür. $p = 3$ için polinom zaten Eisenstein'dır. $i = 1$ olan terim $3 \cdot 2 = 6$ ve $i = 3$ olan $3 + 2 = 5$'tir. Demek ki $s_3 = 5$ ve $d_E = 1944$'tür.
3. $e \leq 3$ olduğundan $5$ asalı uysaldır. Demek ki üs, $e = 3$ için $2$ ve $e = 2$ için $1$'dir. @eq:geon-lower gereğince $\lvert d_E \rvert \geq (\frac\pi4)^2 \cdot \frac{81}4 > 12$'dir ve bu, $\pm5$'i dışlar. @thm:nrmd-stickelberger gereğince $d_E$, $4$ modülünde $0$ ya da $1$'dir, oysa $-25 \equiv 3$'tür. $25$ sayısı bir karedir, dolayısıyla $5$'in tam dallandığı devirli bir kübik cisme ait olurdu. @cor:lrmg-structure gereğince $3$, $5 - 1$'i bölerdi. Demek ki böyle bir cisim yoktur.
:::

## Alıştırmalar

::: solution exr:ldif-quartic-five
$x^4 - 5$ polinomu Eisenstein'dır ve $4\Pi^3$ türevinin değerlemesi $3$'tür. Genişleme uysaldır, dolayısıyla @thm:ldif-exponent de $e - 1 = 3$ verir. O hâlde $\mathfrak{D} = \Pi^3\mathcal{O}_L$ ve $\mathfrak{d} = 5^3\mathbb{Z}_5$'tir. Genel olarak $n\Pi^{n - 1}$'in değerlemesi $n - 1$'dir, çünkü $n$ bir birimdir. Demek ki $\mathfrak{d} = p^{n - 1}\mathbb{Z}_p$'dir.
:::

::: solution exr:ldif-quadratic
*Tek sayı olan $p$.* $p \mid m$ ise $x^2 - m$, $\mathbb{Z}_p$ üzerinde Eisenstein'dır. Genişleme $e = 2$ ile uysaldır ve üs $1$'dir. $p \nmid m$ ise polinomun $4m$ diskriminantı bir birimdir ve üs $0$'dır.

*$p = 2$.* $m \equiv 1 \pmod 4$ için $x^2 - x - \frac{m - 1}4$ polinomunun diskriminantı tek sayı olan $m$'dir, dolayısıyla üs $0$'dır. $m \equiv 3 \pmod 4$ için $(x + 1)^2 - m = x^2 + 2x + 1 - m$ polinomu Eisenstein'dır. @eq:ldif-eisenstein içindeki terimler $2$ ve $3$'tür, dolayısıyla üs $2$'dir. Çift sayı olan $m$ için $x^2 - m$ polinomu Eisenstein'dır, yalnızca $3$ terimi vardır ve üs $3$'tür.

Demek ki $\lvert d_E \rvert$, $m \equiv 1 \pmod 4$ için $\lvert m \rvert$ ve $m \equiv 3$ için $4\lvert m \rvert$'dir. Çift sayı olan $m$ için $8 \cdot \frac{\lvert m \rvert}2 = 4\lvert m \rvert$'dir. İşaret $m$'nin işaretidir, çünkü cismin ancak ve ancak $m < 0$ ise bir karmaşık gömme çifti vardır. Bu, T2'nin sonucudur.
:::

::: solution exr:ldif-zeta-sixteen
@thm:lunr-cyclotomic gereğince $\mathcal{O}_L = \mathbb{Z}_2[\zeta]$'dır. $8\zeta^7$ türevinin değerlemesi $v_L(8) = 3 \cdot 8 = 24$'tür.

@prop:lrmg-cyclotomic gereğince $\lvert G_i \rvert$, $i = 0, 1$ için $8$, $i = 2, 3$ için $4$, $4 \leq i \leq 7$ için $2$ ve bundan sonra $1$'dir. Demek ki $d = 2 \cdot 7 + 2 \cdot 3 + 4 \cdot 1 = 24$'tür.
:::

::: solution exr:ldif-cbrt-twelve
$h(x) = x^3 - 12$ olsun. $\mathbb{Q}_2$ üzerinde çokgenin, eğimi $-\frac23$ olan tek bir kenarı vardır. Demek ki $e = 3$'tür, genişleme uysaldır ve üs $2$'dir. $\mathbb{Q}_3$ üzerinde polinom Eisenstein'dır ve yalnızca $3 + 2 = 5$ terimi vardır. Başka hiçbir asal $\operatorname{disc}h = -27 \cdot 144 = -2^4 \cdot 3^5$'i bölmez. Demek ki $d_E = -2^2 \cdot 3^5 = -972$'dir. Oran $4$'tür ve indeks $2$'dir. Eksik olan tam sayı $\frac12\sqrt[3]{12}^{\,2} = \sqrt[3]{18}$'dir.
:::

::: solution exr:ldif-quadratic-eisenstein
$i = 1$ olan terim $2v_2(a)$, $i = 2$ olan $v_L(2) + 1 = 3$'tür. Demek ki $d = \min(2v_2(a), 3)$'tür. Bu, $v_2(a) = 1$ için $2$ ve $v_2(a) \geq 2$ için, $a = 0$ için de, $3$'tür.

$c$ çift sayı olmak üzere dört $\mathbb{Q}_2(\sqrt c)$ cisminin polinomları $x^2 - c$'dir, dolayısıyla ikinci duruma aittirler. $\mathbb{Q}_2(\sqrt3)$ ve $\mathbb{Q}_2(\sqrt7)$'nin polinomları $x^2 + 2x - 2$ ve $x^2 + 2x - 6$'dır ve bunlar birinci duruma aittir. Aynı cismin bütün Eisenstein polinomları aynı durumdadır, çünkü $d$ yalnızca cisme bağlıdır.
:::

::: solution exr:ldif-trace
$m = 0$ ile @prop:ldif-rules önermesinin 3. kuralı gereğince $\mathcal{O}_L$'nin izi, $r = \lfloor \frac{d(L/K)}e \rfloor$ olmak üzere $\pi^r\mathcal{O}_K$'dir. Uysal bir genişleme için $d(L/K) = e - 1$, dolayısıyla $r = 0$'dır. Vahşi bir genişleme için $d(L/K) \geq e$, dolayısıyla $r \geq 1$'dir.
:::

::: solution exr:ldif-composite
1. $\mathfrak{P}$, $E$'nin $p$'nin üstündeki bir asalı olsun ve $F_1$ ile $F_2$, $E_1$ ve $E_2$'nin $\mathfrak{P}$'nin altındaki asallardaki tamlamaları olsun. $F_1F_2$ cismi tamdır, $E$'yi içerir ve $E_\mathfrak{P}$'nin içindedir. Demek ki $E_\mathfrak{P} = F_1F_2$'dir. $p \nmid d_2$ olduğunu varsayabiliriz. O zaman $F_2/\mathbb{Q}_p$ dallanmamıştır ve @prop:lunr-composite önermesinin 2. maddesi gereğince $E_\mathfrak{P}/F_1$ dallanmamıştır. Demek ki $d(E_\mathfrak{P}/F_1) = 0$ ve $e(E_\mathfrak{P}/F_1) = 1$'dir ve kule kuralı $d(E_\mathfrak{P}/\mathbb{Q}_p) = d(F_1/\mathbb{Q}_p)$ verir. Sağ tarafta $\mathfrak{P}$'nin üssü $1 \cdot d(F_1/\mathbb{Q}_p) + e(E_\mathfrak{P}/F_2) \cdot 0$'dır. Bu aynı sayıdır.
2. Normları alın. @thm:ramk-different-norm gereğince $\mathfrak{D}_{E/\mathbb{Q}}$'nun normu $\lvert d_E \rvert$'dir. $\mathcal{O}_{E_1}$'in bir $\mathfrak{a}$ ideali için $\mathfrak{a}\mathcal{O}_E$'nin normu, $\mathfrak{a}$'nın normunun $[E : E_1]$ üslü kuvvetidir. Bir asal ideal için bu, $\sum ef = [E : E_1]$ formülüdür.
3. $\mathbb{Q}(\zeta_3)$'ün diskriminantı $-3$, $\mathbb{Q}(\zeta_5)$'in diskriminantı $5^3$'tür. Bileşik cismin derecesi $8$'dir. Demek ki $\lvert d_E \rvert = 3^4 \cdot (5^3)^2 = 3^4 \cdot 5^6 = 1265625$'tir. Dört karmaşık gömme çifti vardır ve işaret $+$'dır.
:::

::: solution exr:ldif-fifth-roots
$p = 5$ ile @thm:ldif-pure teoremini kullanıyoruz. İşaret $+$'dır. $25$ modülünde $2, 3, 4, 6, 7, 8, 9$'un dördüncü kuvvetleri $16, 6, 6, 21, 1, 21, 11$'dir. Demek ki yalnızca $m = 7$ için $s = 3$'tür, $m = 5$ ve $m = 10$ için ise $s = 9$'dur.

| $m$ | diskriminant | $m$ | diskriminant |
| --- | --- | --- | --- |
| $2, 4, 8$ | $5^5 \cdot 2^4 = 50000$ | $6$ | $5^5 \cdot 6^4 = 4050000$ |
| $3, 9$ | $5^5 \cdot 3^4 = 253125$ | $7$ | $5^3 \cdot 7^4 = 300125$ |
| $5$ | $5^9 = 1953125$ | $10$ | $5^9 \cdot 2^4 = 31250000$ |

$\sqrt[5]4 = \sqrt[5]2^{\,2}$ ve $\sqrt[5]8 = \sqrt[5]2^{\,3}$ olduğundan ilk üç cisim eşittir; $3$ ve $9$'un cisimleri de öyledir. Ötekiler farklıdır, çünkü diskriminantları farklıdır.
:::

::: solution exr:ldif-outside-two
1. @thm:geon-ramified-prime gereğince $n \geq 2$ için $\lvert d_E \rvert > 1$'dir. Demek ki bir asal $d_E$'yi böler ve dallanır.
2. @exr:ldif-quadratic gereğince 2'den farklı hiçbir asal $m$'yi bölmez. Demek ki $m = -1, 2, -2$'dir ve diskriminantlar $-4$, $8$ ve $-8$'dir.
3. $2$'nin üstündeki asal için $e = 3$ ise $2$'nin $d_E$'deki üssü $2$'dir. $e = 2$ olan bir yer varsa $f = 1$ ve $d \leq 2 - 1 + 2 = 3$'tür. Öteki yer $\mathbb{Q}_2$'dir. Demek ki bütün durumlarda $\lvert d_E \rvert \leq 8$'dir. Ama $n = 3$ için $r_2 \leq 1$'dir ve @eq:geon-lower, $\lvert d_E \rvert \geq (\frac\pi4)^2(\frac{27}6)^2 > 12$ verir.
:::

::: solution exr:ldif-upper-cyclotomic
$G^v$'nin mertebesi $-1 < v \leq 0$ için $p^{n - 1}(p - 1)$ ve $1 \leq m \leq n$ olmak üzere $m - 1 < v \leq m$ için $p^{n - m}$'dir. Bundan sonra $1$'dir. Demek ki integral şudur:
$$ 1 - \frac1{p^{n - 1}(p - 1)} + \sum_{m = 1}^n \Bigl( 1 - \frac1{p^{n - m}} \Bigr) = n + 1 - \frac1{p^{n - 1}(p - 1)} - \frac{p^n - 1}{p^{n - 1}(p - 1)} = n + 1 - \frac p{p - 1} . $$
Bu, $n - \frac1{p - 1}$'dir. $e = p^{n - 1}(p - 1)$ ile çarpın. $p^n = 9$ için $3 \cdot (4 - 1) = 9$ ve $p^n = 16$ için $8 \cdot 3 = 24$ elde ederiz.
:::

::: solution exr:ldif-bound-reached
1. $\Pi$, $x^e - \pi$'nin bir kökü ve $L = K(\Pi)$ olsun. @eq:ldif-eisenstein içinde yalnızca $i = e$ olan terim sonludur ve bu, $v_L(e) + e - 1$'dir.
2. $n = p^c$ ve $E = \mathbb{Q}(\sqrt[n]p)$ olsun. $x^n - p$'nin diskriminantı $\pm n^np^{n - 1}$, yani işaret farkıyla $p$'nin bir kuvvetidir. Demek ki $E$, $p$'nin dışında dallanmaz. Polinom Eisenstein'dır, dolayısıyla $p$'nin üstünde tek bir yer vardır ve 1. madde gereğince onun için $d = n - 1 + n \cdot c$'dir. Bu, $n(1 + c) - 1$'dir ve $c = \log_pn$'dir.
3. $n$ derecesi için en büyük üs, @thm:ldif-exponent gereğince $n(1 + v_p(n)) - 1$'dir. Bu, ancak ve ancak $v_p(n) = \lfloor \log_pn \rfloor$ ise sınıra eşittir. $c$ bu sayı olsun. O zaman $p^c \mid n$ ve $n < p^{c + 1}$'dir. Demek ki bunlar, $1 \leq a < p$ ve $c \geq 0$ olan $n = ap^c$ sayılarıdır.
:::

::: solution exr:ldif-degree-p
1. $1 \leq i < p$ için $i$ sayısı bir birimdir, dolayısıyla $i$ olan terim, $v_p(a_i) \geq 1$ olmak üzere $p\,v_p(a_i) + i - 1$'dir. $i = p$ olan terim $2p - 1$'dir. $2p - 1$'in altındaki terimler $v_p(a_i) = 1$ olanlardır. Demek ki $d \in \{p, p + 1, \dots, 2p - 1\}$'dir. Hepsi ortaya çıkar: $x^p + px^i + p$, $1 \leq i \leq p - 1$ için $p + i - 1$'i, $x^p - p$ ise $2p - 1$'i verir.
2. Derecesi $p$ olan bir Galois genişlemesi devirlidir. Tam dallanıyorsa tek bir $t \geq 1$ sıçraması vardır ve $d = (p - 1)(t + 1)$'dir. $p$ tek sayı olsun. $t \geq 2$ için $d \geq 3(p - 1) \geq 2p$'dir ve bu çok büyüktür. Demek ki $t = 1$ ve $d = 2p - 2$'dir. Bu, $\mathbb{Q}_p(\zeta_{p^2})$ içindeki, derecesi $p$ olan cisim için ortaya çıkar. $p = 2$ için her kuadratik genişleme Galois'dır ve $d$, $2$ ya da $3$'tür.
:::

::: solution exr:ldif-s3
$E = \mathbb{Q}(\zeta_3, \sqrt[3]m)$'nin derecesi $6$'dır ve üç karmaşık gömme çifti vardır, dolayısıyla $d_E < 0$'dır. $3m$'yi bölmeyen bir asal, $x^3 - m$'nin ve $x^2 + x + 1$'in diskriminantlarını bölmez. Demek ki dallanmaz.

*$q \mid m$, $q \neq 3$.* $E$'nin tamlaması, derecesi $3$ olan ve tam dallanan $\mathbb{Q}_q(\sqrt[3]m)$ ile dallanmamış $\mathbb{Q}_q(\zeta_3)$ cisminin bileşik cismidir. Demek ki $e = 3$'tür ve yer, $d = 2$ ile uysaldır. $q$'nun üstündeki bütün yerlerin sayıları aynıdır ve $ef$'lerin toplamı $6$'dır. Demek ki $f \cdot d$'lerin toplamı $\frac63 \cdot 2 = 4$'tür.

*$q = 3$.* $M = \mathbb{Q}_3(\sqrt[3]m)$ olsun. $m \not\equiv \pm1 \pmod 9$ ise $M$'nin derecesi $3$'tür ve @thm:ldif-pure ispatı gereğince $d(M/\mathbb{Q}_3)$, $3 \mid m$ için $5$, öteki durumlarda $3$'tür. $L = M(\zeta_3)$ tamlaması, $e = 2$ ile $\mathbb{Q}_3(\zeta_3)$'ü içerir, dolayısıyla $e(L/\mathbb{Q}_3) = 6$'dır ve tek bir yer vardır. $L/M$, $e = 2$ ile uysaldır. Kule kuralı gereğince $d(L/\mathbb{Q}_3) = 1 + 2d(M/\mathbb{Q}_3)$'tür ve bu, $11$ ya da $7$'dir. $m \equiv \pm1 \pmod 9$ ise $m$, $\mathbb{Q}_3$'te bir küptür. Bütün tamlamalar, $d = 1$ ve $f = 1$ ile $\mathbb{Q}_3(\zeta_3)$'tür. Bunlardan üç tane vardır, dolayısıyla $a = 3$'tür.

$m = 2$ için, @ex:ldif-sextic örneğindeki gibi, $-3^7 \cdot 2^4$ elde ederiz.
:::

::: solution exr:ldif-noether
1. @thm:lunr-tame gereğince, $\Pi^e = \pi' \in K$ olan bir $\Pi$ yerel üreteciyle $L = K(\Pi)$'dir. $G$'nin, $\zeta \in K$'nin mertebesi $e$ olmak üzere $\sigma(\Pi) = \zeta\Pi$ olan bir $\sigma$ üreteci vardır. $y = 1 + \Pi + \dots + \Pi^{e - 1}$ olsun. O zaman
$$ \sigma^i(y) = \sum_{j = 0}^{e - 1} \zeta^{ij}\Pi^j \quad \text{şunlar için: } 0 \leq i < e . $$
$\Pi^j$'ler $\mathcal{O}_L$'nin bir tabanıdır. Demek ki $A = (\zeta^{ij})$'nin determinantının bir birim olduğunu göstermeliyiz. $B = (\zeta^{-jk})$ olsun. $AB$'nin $(i, k)$ elemanı $\sum_j \zeta^{(i - k)j}$'dir. Bu, $i = k$ için $e$, öteki durumlarda $0$'dır. Demek ki $\det A \cdot \det B = e^e$'dir. $L/K$ uysal olduğundan bu bir birimdir ve iki çarpan da $\mathcal{O}_K$'dedir.
2. $a_\sigma \in \mathcal{O}_K$ ile $1 = \sum_\sigma a_\sigma\sigma(y)$ yazın. $\tau \in G$'yi uygularsak sol taraf değişmez. Katsayılar biricik olduğundan bütün $a_\sigma$'lar aynı bir $a$'ya eşittir. Demek ki $1 = a\operatorname{Tr}_{L/K}(y)$'dir ve $y$'nin izi bir birimdir. O hâlde $\operatorname{Tr}_{L/K}(\mathcal{O}_L) = \mathcal{O}_K$'dir ve @exr:ldif-trace gereğince $L/K$ uysaldır.
:::

::: solution exr:ldif-index
1. $g(X)$'in diskriminantı, $0 \leq i, j < n$ için $\det(\operatorname{Tr}(x^{i + j}))$'dir. $\mathcal{O}_L$'nin bir $w_1, \dots, w_n$ tabanında bu matris, $T = (\operatorname{Tr}(w_iw_j))$ ile $MTM^{\mathsf T}$'dir. Demek ki $\operatorname{disc}g = (\det M)^2\det T$'dir ve $\det T$, $\mathfrak{d}_{L/K}$'yi üretir.
2. $x^2 - 5$'in diskriminantı, değerlemesi $2$ olan $20$'dir ve $\mathbb{Q}_2(\sqrt5)$ dallanmamıştır. Demek ki $j = 1$'dir. $\frac{1 + \sqrt5}2$ elemanı eksiktir. $x^3 - 12$'nin diskriminantının değerlemesi $4$'tür ve cismin üssü $2$'dir. Demek ki yine $j = 1$'dir. $\frac12\sqrt[3]{12}^{\,2}$ elemanı eksiktir. Değerlemesi $\frac43 - 1 = \frac13$'tür.
:::

::: solution exr:ldif-conductors
1. $G^v$ grubu yalnızca üst sıçramalarda değişir ve sıçramanın kendisinde hâlâ büyük olan gruptur. Demek ki $v(\chi)$ bir sıçramadır ya da $-1$'dir. Değişmeli bir genişlemenin sıçramaları @thm:lrmg-hasse-arf gereğince tam sayıdır.
2. $G^v$'nin mertebesi $-1 < v \leq v_1$ için $p^2$ ve $v_1 < v \leq v_2$ için $p$'dir. Demek ki
$$ d(L/K) = p^2v_K(\mathfrak{D}_{L/K}) = (p^2 - 1)(v_1 + 1) + (p^2 - p)(v_2 - v_1) . $$
$p^2$ homomorfizmadan biri aşikârdır, başka $p - 1$ tanesi mertebesi $p$ olan alt grup üzerinde aşikârdır ve bunlar için $c(\chi) = v_1 + 1$'dir, $p^2 - p$ tanesi için ise $c(\chi) = v_2 + 1$'dir. Toplam $(p - 1)(v_1 + 1) + (p^2 - p)(v_2 + 1)$'dir. $v_2 + 1 = (v_1 + 1) + (v_2 - v_1)$ yazarsak bu aynı sayıdır.
3. @prop:ldif-rules önermesinin 1. maddesi gereğince $v_K(\mathfrak{d}_{L/K}) = f \cdot d(L/K) = \lvert G \rvert \cdot v_K(\mathfrak{D}_{L/K})$'dir. Demek ki @eq:ldif-upper gereğince
$$ v_K(\mathfrak{d}_{L/K}) = \int_{-1}^\infty \Bigl( \lvert G \rvert - \frac{\lvert G \rvert}{\lvert G^v \rvert} \Bigr) dv . $$
$\lvert G/G^v \rvert$ sayısı, $G^v$ üzerinde aşikâr olan $\chi \in \hat G$'leri sayar. Demek ki integrand, $G^v$ üzerinde aşikâr olmayan $\chi$'lerin sayısıdır. $v > -1$ için bunlar, $v \leq v(\chi)$ olan $\chi \neq 1$'lerdir. Bunların her birinin integrale katkısı $v(\chi) + 1 = c(\chi)$'dir.
4. Grubun mertebesi $6$'dır; $\lvert G^0 \rvert = 6$ ve $\lvert G^1 \rvert = 3$'tür. Aşikâr $\chi$ için $c = 0$'dır. Başka bir $\chi$, $v(\chi) = 0$ ve $c(\chi) = 1$ ile, $G^1$ üzerinde aşikârdır. Geri kalan dördü için $v(\chi) = 1$ ve $c(\chi) = 2$'dir. Toplam $1 + 8 = 9$'dur.
:::

::: solution exr:ldif-compute-cubic
$\mathbb{Z}$ üzerindeki monik bir kübik polinom, $d$'nin bölenlerinden hiçbiri bir kök değilse $\mathbb{Q}$ üzerinde indirgenemezdir. $198$ polinomun $159$'u indirgenemezdir. Bunların $132$'si için $\operatorname{disc}h = d_E$'dir ve $\mathbb{Z}[x]/(h)$ tam sayılar halkasıdır. Öteki $27$'si için $\operatorname{disc}h/d_E$ oranı, $j$ indeksiyle bir $j^2$ karesidir: indeks $21$ polinom için $2$, $4$ polinom için $3$'tür, $4$ ve $5$ ise birer kez görülür.

$114$ farklı diskriminant vardır. $\lvert d_E \rvert \leq 100$ olanlar şunlardır:
$$ -23, \quad -31, \quad -44, \quad 49, \quad -59, \quad -76, \quad 81, \quad -83, \quad -87 . $$
Stickelberger teoreminin söylediği gibi hepsi $4$ modülünde $0$ ya da $1$'dir. $49$ ve $81$ kareleri, $\mathbb{Q}(\zeta_7)$ ve $\mathbb{Q}(\zeta_9)$ içindeki devirli cisimlere aittir.
:::

::: solution exr:ldif-lean-gaussian
```lean
import Mathlib.RingTheory.DedekindDomain.Different
import Mathlib.NumberTheory.NumberField.Basic
import Mathlib.Tactic.LinearCombination

open Polynomial NumberField

theorem two_mem_different (L : Type*) [Field L] [NumberField L] (x : 𝓞 L)
    (hx : Algebra.adjoin ℚ {(x : L)} = ⊤) (hm : minpoly ℤ x = X ^ 2 + 1) :
    (2 : 𝓞 L) ∈ differentIdeal ℤ (𝓞 L) := by
  have h := aeval_derivative_mem_differentIdeal ℤ ℚ L x hx
  have hr : x ^ 2 + 1 = 0 := by
    have := minpoly.aeval ℤ x
    rw [hm] at this
    simpa using this
  have hd : derivative (X ^ 2 + 1 : ℤ[X]) = X + X := by simp [two_mul]
  rw [hm, hd, map_add, aeval_X, ← two_mul] at h
  have h3 := Ideal.mul_mem_left _ (-x) h
  have h4 : -x * (2 * x) = 2 := by linear_combination (-2) * hr
  rwa [h4] at h3
```

$X^2 + 1$'in türevi $2X$'tir, dolayısıyla Mathlib'in teoremi $2x$'in diferentte olduğunu verir. Bir ideal, elemanlarının bütün katlarını içerir ve $x^2 = -1$ olduğundan $-x \cdot 2x = 2$'dir.
:::
