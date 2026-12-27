---
title: Üç sayı ve asal bölenleri
source: content/T8-diophantine-approximation/10-thue-s-unit-equations/08-dsun-abc.md
source_hash: "666a8713"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\operatorname{rad}(n)$, $n$'yi bölen farklı asalların çarpımı olsun. $3 + 125 = 128$ için $\operatorname{rad}(abc) = 2 \cdot 3 \cdot 5 = 30$ olur ve bu, $c$'den çok küçüktür. $2 + 3^{10} \cdot 109 = 23^5 = 6\,436\,343$ için bu değer $2 \cdot 3 \cdot 23 \cdot 109 = 15\,042$'dir ve $c = \operatorname{rad}(abc)^{1.6299\ldots}$ olur. Böyle üçlüler seyrektir. Aralarında asal $1 \leq a \leq b$ ve $c < 1000$ olan $151\,896$ tane $a + b = c$ denkleminden yalnızca $31$ tanesinde $\operatorname{rad}(abc) < c$ olur (@fig:dsun-abc).

::: figure fig:dsun-abc {fig=t8-dsun-abc width=0.85}
Aralarında asal pozitif tam sayılardan oluşan, $a + b = c$ ve $c < 1000$ koşullarını sağlayan üçlüler, $(\log\operatorname{rad}(abc), \log c)$ noktasında gösterilmiştir; doğrunun altındakiler seyreltilmiştir. En yüksek $\log c/\log\operatorname{rad}(abc)$ oranı $1.4266$'dır ve $3 + 125 = 128$ için elde edilir.
:::

## Sanı

Masser ve Oesterlé 1985'te radikalin $c$'yi denetleyip denetlemediğini sordu. Şu önermeye **abc sanısı** (abc conjecture) denir: her $\varepsilon > 0$ için öyle bir $K_\varepsilon$ sayısı vardır ki $a + b = c$ olan bütün aralarında asal pozitif tam sayılar şunu sağlar:
$$ c < K_\varepsilon\operatorname{rad}(abc)^{1+\varepsilon} . $$ {#eq:dsun-abc}
Tartışmalı bir ispat dışında, bildiğimiz hakemli literatürde bu sanı çözülmemiştir (2026-12-25). Notlar neyin iddia edildiğini anlatır. Sanı $\varepsilon = 0$ için yanlıştır: $a = 1$, $c = 9^{2^k}$ ve $b = c - 1$ için $2^{k+3} \mid b$ olur, dolayısıyla $\operatorname{rad}(abc) \leq 3b/2^{k+2} < 3c/2^{k+2}$.

## Polinomlar için teorem

Polinomlar için sanının benzeri bir teoremdir; burada $\log$ yerine derece gelir. $k[t]$ içindeki $f \neq 0$ için $\operatorname{rad}(f)$, $f$'nin farklı monik indirgenemez çarpanlarının çarpımı olsun. Bir cebirsel kapanış üzerinde bunun derecesi, $f$'nin farklı sıfırlarının sayısıdır.

::: theorem thm:dsun-mason-stothers (Mason ve Stothers) {lean="none: Mathlib has it for a + b + c = 0 as the theorem Polynomial.abc; the tie is not made yet"}
$k$, karakteristiği $0$ olan bir cisim olsun ve $a, b, c \in k[t]$ sıfırdan farklı, aralarında asal ve hepsi birden sabit olmayan polinomlar olsun; ayrıca $a + b = c$ olsun. O zaman şu sağlanır:
$$ \max(\deg a, \deg b, \deg c) \leq \deg\operatorname{rad}(abc) - 1 . $$
:::

::: proof
$W = ab' - a'b$ olsun. $c = a + b$ olduğundan $W = ac' - a'c = cb' - c'b$ de olur. $W = 0$ olduğunu varsayalım. O zaman $a$, $a'b$'yi böler; $a$ ile $b$ aralarında asaldır, dolayısıyla $a$, derecesi daha küçük olan $a'$'yı böler. Demek ki $a' = 0$ ve aynı yolla $b' = 0$ olur. Karakteristik $0$ olduğunda bu durumda üçü de sabittir ve bu, varsayıma aykırıdır. Demek ki $W \neq 0$.

$e \geq 1$ olmak üzere $\pi^e$, indirgenemez bir $\pi$'nin $a$ içindeki kesin kuvveti ise $\pi^{e-1}$ hem $a$'yı hem $a'$'yı böler, dolayısıyla $W$'yi böler. Aynısı $b$ ve $c$ için de geçerlidir. $a$, $b$, $c$ ikişer ikişer aralarında asal olduğundan $abc/\operatorname{rad}(abc)$, $W$'yi böler. Bunun derecesi en çok $\deg W \leq \deg a + \deg b - 1$'dir, dolayısıyla $\deg c \leq \deg\operatorname{rad}(abc) - 1$ olur. $W$ için diğer iki ifade, $\deg b$ ve $\deg a$ için aynı sınırı verir.
:::

Bu sonuca **Mason-Stothers teoremi** (Mason-Stothers theorem) denir [@stothers1981; @mason1984]. Teorem keskindir: $t^2 + (1 - t^2) = 1$ için, bir sabit çarpan farkıyla, $\operatorname{rad}(abc) = t(t^2 - 1)$ olur ve derecesi $3 = 2 + 1$'dir. Karakteristik $p$ olduğunda teorem $t^{p^e} + (1 - t)^{p^e} = 1$ için geçerli değildir, çünkü türevler sıfır olur.

::: corollary cor:dsun-fermat-polynomials (Polinomlar için Fermat denklemi) {lean="none: Mathlib has it as the theorem Polynomial.flt; the tie is not made yet"}
$k$, karakteristiği $0$ olan bir cisim ve $n \geq 3$ olsun. Sıfırdan farklı, aralarında asal, hepsi birden sabit olmayan ve $a^n + b^n = c^n$ eşitliğini sağlayan $a, b, c \in k[t]$ polinomları yoktur.
:::

::: proof
$D$, üç derecenin en büyüğü olsun. $\operatorname{rad}(a^nb^nc^n) = \operatorname{rad}(abc)$ polinomunun derecesi en çok $3D$ olduğundan @thm:dsun-mason-stothers gereğince $nD \leq 3D - 1$ olur ve bu, $n \geq 3$ için yanlıştır.
:::

## Sanının verdikleri

*Roth teoremi.* $\sqrt[3]2$ sayısını alalım; $p/q > 0$ en sade biçimde olsun ve $m = p^3 - 2q^3$ olsun. $p^3$, $2q^3$ ve $\lvert m\rvert$ sayıları, $p$ çift ise $2$ ile bölündükten sonra, bir $a + b = c$ denklemini sağlar. Bunların en büyüğü en az $q^3$'tür, dolayısıyla @eq:dsun-abc eşitsizliğinden $q^3 < K_\varepsilon(2pq\lvert m\rvert)^{1+\varepsilon}$ elde edilir. $\lvert\sqrt[3]2 - p/q\rvert < 1$ ise $p < 3q$ ve böylece $\lvert m\rvert \geq c_\varepsilon q^{3/(1+\varepsilon)-2}$ olur. Sabit tutulan bir $c$ ile $\lvert m\rvert \leq c\,q^3\lvert\sqrt[3]2 - p/q\rvert$ olduğundan bu, $\varepsilon$ farkıyla, Roth'un $2$ üssüdür. $K_\varepsilon$ için bir formül, sabiti hesaplanabilir kılardı. Genel bir cebirsel sayı için, sayı cisimleri üzerindeki sanı aynısını verir [@bombierigubler2006, Bölüm 12].

*Catalan denklemi.* $x, y, p, q \geq 2$ olmak üzere $x^p - y^q = 1$ olsun. $p = q = 2$ için çözüm yoktur. Diğer durumlarda $\frac1p + \frac1q \leq \frac56$ ve $y < x^{p/q}$ olur. Dolayısıyla @eq:dsun-abc eşitsizliği, $\varepsilon = \frac1{10}$ ve $K = K_{1/10}$ ile, $x^p < K(xy)^{11/10} < Kx^{11p/12}$ ve $x^p < K^{12}$ verir. Demek ki sonlu sayıda çözüm vardır. Tijdeman teoremi (@thm:dbak-tijdeman) bunu sanı olmadan verir ve Mihăilescu, $3^2 - 2^3 = 1$ çözümünün biricik çözüm olduğunu göstermiştir [@mihailescu2004]. @exr:dsun-abc-fermat Fermat denklemini ele alır.

::: check chk:dsun-abc
1. $1 + 8 = 9$ için $\operatorname{rad}(abc)$ değerini hesaplayın. Bu değer $9$'dan küçük mü?
2. @thm:dsun-mason-stothers ile verilen teoremi $t^3 + (1 - t^3) = 1$ için kontrol edin.
3. @thm:dsun-mason-stothers için verilen ispat, karakteristiğin $0$ olmasını nerede kullanır?
:::
