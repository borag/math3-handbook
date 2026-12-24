---
title: "Hidrojenin çizgileri"
source: content/N12-spectral-theory/10-schrodinger-operators/01-schr-opening.md
source_hash: "8b8496af"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Balmer 1885'te hidrojenin görünen dört çizgisinin dalga boylarının, tek bir $B$ sabitiyle, $n = 3, 4, 5, 6$ için $B n^2/(n^2 - 4)$ olduğunu buldu [@balmer1885]. Bunların frekansları şu sayılarla orantılıdır:
$$ \frac14 - \frac1{n^2} , \qquad n = 3, 4, 5, \ldots $$ {#eq:schr-balmer}
$H = -\Delta - 1/|x|$, $L^2(\mathbb{R}^3)$ üzerinde olsun. @sec:schr-hydrogen, negatif özdeğerlerinin $E_n = -1/(4n^2)$ olduğunu ispatlar. O zaman
$$ E_n - E_2 = \frac14 \Big( \frac14 - \frac1{n^2} \Big) , $$
dolayısıyla özdeğerlerin farkları Balmer'in sayılarıdır. Kuantum mekaniğinde $E_n$ enerjili bir durum $E_2$ enerjili duruma düşer ve frekansı $E_n - E_2$ ile orantılı ışık yayar.

Bölüm 9, $H$'nin sonsuz sayıda negatif özdeğeri olduğunu (@thm:mmax-coulomb-infinite), Bölüm 8 ise $\sigma_{ess}(H) = [0, \infty)$ olduğunu gösterdi (@ex:essp-hydrogen). Bu bölüm $-1/(4n^2)$ sayılarının bütün negatif özdeğerler olduğunu ve $E_n$'nin katlılığının $n^2$ olduğunu ispatlar. İspat, $H$'yi küresel harmoniklerle yarı doğru üzerindeki operatörlere indirger ve radyal denklemi, sona ermek zorunda olan bir kuvvet serisiyle çözer. Önce, işi birinci mertebeden operatörlerin yaptığı daha basit salınıcıyı çözüyoruz.

::: check chk:schr-opening
1. @eq:schr-balmer frekanslarının $n$ ile arttığını ve $\frac14$'e yakınsadığını gösterin.
2. Lyman çizgileri $n = 1$'e inen geçişlerdir. $\frac14 - \frac1{n^2}$'nin yerini hangi sayılar alır?
:::
