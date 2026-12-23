---
title: "Denkliklerin durduğu yer"
source: content/T2-algebraic-number-theory/08-quadratic-fields/08-qfld-limits.md
source_hash: "3351eb7c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n = 5$ için $x^2 + ny^2$ biçimindeki asalları bir denklik verir. $n = 14$ için esas cinsin iki sınıfı vardır; bunlar $x^2 + 14y^2$ ve $2x^2 + 7y^2$'nin sınıflarıdır. Daha ince bir denklik bunları ayırabilir mi?

## Aynı kalanlar

::: proposition prop:qfld-same-residues (Aynı cinsin formları aynı kalanları alır) {lean="none: the proposition uses the genera of binary quadratic forms, which Mathlib does not have"}
$f$ ve $g$ aynı cinste formlar ve $N \geq 1$ olsun. Her $f(x, y)$ değeri için bir $g(x_1, y_1) \equiv f(x, y) \pmod N$ değeri vardır.
:::

::: proof
$f$, $\mathfrak{a}$ idealinin formu olsun. @thm:qfld-genus gereğince $g$'nin sınıfı, bir $\mathfrak{c}$ ideali için $[\mathfrak{a}]^+([\mathfrak{c}]^+)^2$'dir. $\mathfrak{c}$'nin formunun, @sec:qfld-genus kısmındaki $d$ için olan argüman gereğince, $N$ ile aralarında asal olan pozitif bir değeri vardır. Demek ki @lem:qfld-values gereğince, $k = \operatorname{N}\mathfrak{c}$, $N$ ile aralarında asal olmak üzere $\mathfrak{c} \subseteq \mathcal{O}_K$ alabiliriz. $\mathfrak{c}$'nin sınıfı $\mathfrak{c}'$'nünkinin tersidir, dolayısıyla $g$, $\mathfrak{b} = \mathfrak{a}\mathfrak{c}/\mathfrak{c}'$'nün formuna denktir. Bu idealin normu $\operatorname{N}\mathfrak{a}$'dır ve bu ideal $\mathfrak{a}\mathfrak{c} \supseteq \mathfrak{a}\mathfrak{c}\mathfrak{c}' = k\mathfrak{a}$'yı içerir.

$kl \equiv 1 \pmod N$ olsun ve $\xi \in \mathfrak{a}$, $f(x, y) = \operatorname{N}(\xi)/\operatorname{N}\mathfrak{a}$ olan eleman olsun. O zaman $kl\xi$, $\mathfrak{b}$'dedir. Demek ki $g$, $\operatorname{N}(kl\xi)/\operatorname{N}\mathfrak{b} = (kl)^2f(x, y) \equiv f(x, y) \pmod N$ değerini alır.
:::

Demek ki bir denklik $f$'nin bir değerinin $g$'nin bir değeri olmadığını gösteriyorsa $f$ ve $g$ farklı cinslerdedir. Bu anlamda cins teorisi denkliklerin verebildiği cevabın tamamıdır.

## 56 modülünde aynı sınıftaki asallar

Önerme bütün değerler hakkında konuşur. Asallar ve $56$ modülü için bir tablo yeter. Esas cinsin her kalanı her iki biçimden asallara aittir.

| $56$ modülünde $p$ | $1$ | $9$ | $15$ | $23$ | $25$ | $39$ |
|---|---|---|---|---|---|---|
| en küçük $x^2 + 14y^2$ asalı | $281$ | $233$ | $127$ | $23$ | $137$ | $151$ |
| en küçük $2x^2 + 7y^2$ asalı | $113$ | $401$ | $71$ | $79$ | $193$ | $263$ |

Demek ki $56$ modülündeki hiçbir denklik iki formun asallarını ayırmaz. Hiçbir asal iki biçimde birden değildir, çünkü iki formun sınıfları farklıdır ve her biri kendisinin tersidir (@lem:qfld-values).

Bunları başka bir şey ayırır. Bir $p \neq 2, 7$ asalı ancak ve ancak şu koşullar sağlanıyorsa $x^2 + 14y^2$ biçimindedir:
$$ \left(\frac{-14}{p}\right) = 1 \quad\text{ve}\quad (x^2 + 1)^2 \equiv 8 \pmod p \ \text{ denkliğinin bir çözümü vardır.} $$ {#eq:qfld-fourteen}
Birinci koşul $p$'nin $K$'de parçalandığını söyler. İkincisi, derecesi $4$ olan bir polinomun $p$ modülünde bir kökünü ister. Bu, sınıf cismi teorisinin bir teoremidir ve onu ispatsız ifade ediyoruz [@cox2013]. Yalnızca test ediyoruz. $p = 23$ için $8 \equiv 10^2$ ve $10 - 1 = 3^2$'dir, dolayısıyla $x = 3$ bir çözümdür. $p = 79$ için $8$'in karekökleri $\pm 18$'dir. $17$ ve $-19$ sayıları $79$ modülünde kare değildir, dolayısıyla çözüm yoktur. Bu, $23 = 3^2 + 14$ ve $79 = 2 \cdot 6^2 + 7$ ile uyuşur.

::: check chk:qfld-limits
1. $71$ ve $127$ asalları $56$ modülünde aynı sınıftadır. Biçimlerini bulun.
2. $p = 71$ için @eq:qfld-fourteen koşulunu test edin.
3. $d = -20$ için, farklı cinslerdeki iki formun $20$ modülünde, $20$ ile aralarında asal olan hiçbir ortak kalan almadığını gösterin. Bu neden @prop:qfld-same-residues ile çelişmez?
:::
