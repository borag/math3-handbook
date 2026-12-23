---
title: Alıştırmalar
source: content/N16-ergodic-theory/11-multiple-recurrence/exercises.md
source_hash: "e15e2527"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:fmr-five {level=1}
$\{1, \dots, 9\}$ kümesinin, beş elemanlı olan ve üç terimli aritmetik dizi içermeyen bir alt kümesini bulun. Bunu, paritesi aynı olan eleman çiftleriyle kontrol edin.
:::

::: exercise exr:fmr-digits {level=1}
$3$'ün katlarının kümesinin üst yoğunluğunu ve ondalık basamaklarının sayısı çift sayı olan pozitif tam sayıların kümesinin üst yoğunluğunu hesaplayın. İkinci kümenin üst Banach yoğunluğu nedir?
:::

::: exercise exr:fmr-longer-blocks {level=1}
$E$, $m \ge 1$ olmak üzere $[m^3, m^3 + m^2]$ aralıklarının birleşimi olsun. İki yoğunluğu da hesaplayın ve @ex:fmr-blocks ile karşılaştırın.
:::

::: exercise exr:fmr-density-zero {level=1}
$E$, $k \ge 1$ ve $0 \le j < k$ olmak üzere $4^k + j \cdot 2^k$ sayılarının kümesi olsun. $E$'nin her uzunlukta aritmetik dizi içerdiğini ve $d^*(E) = 0$ olduğunu gösterin.
:::

::: exercise exr:fmr-base-three {level=2}
@ex:fmr-base-three içindeki $S$ kümesinin üç terimli aritmetik dizi içermediğini ispatlayın.
:::

::: exercise exr:fmr-finite-back {level=2}
@thm:fmr-szemeredi teoremini, bütün $a$'ların kümesi üzerine olan ifadesiyle birlikte, @cor:fmr-finite sonucundan ispatlayın.
:::

::: exercise exr:fmr-van-der-waerden {level=2}
Van der Waerden teoremini (@thm:prc-vdw), @thm:fmr-szemeredi teoreminden türetin. Ek olarak ne elde edersiniz? Bu, van der Waerden teoreminin yeni bir ispatı mıdır?
:::

::: exercise exr:fmr-rotation {level=2}
$T$, irrasyonel bir $\alpha$ kadar dönme olsun ve $0 < \delta \le \frac12$ ile $A = [0, \delta)$ olsun. @thm:fmr-compact olmadan, her $k \ge 2$ için @eq:fmr-positive içindeki ortalamaların limitini hesaplayın. Bunu zayıf karıştırıcı bir dönüşüm için olan limitle karşılaştırın.
:::

::: exercise exr:fmr-more-than-half {level=2}
$d^*(E) > \frac12$ olsun. Her $n$ tam sayısı için $E \cap (E - n) \ne \emptyset$ olduğunu ispatlayın. $\frac12$ yerine daha küçük bir sayı konamayacağını gösterin.
:::

::: exercise exr:fmr-one-is-enough {level=2}
$\delta > 0$ olsun ve bir $N$ için $r_3(N) < \delta N$ olduğunu varsayın. Bütün büyük $M$'ler için $r_3(M) < \delta M$ olduğunu ispatlayın. $r_3(27) = 11$ değerini kullanarak, bütün $M \ge M_0$ için $r_3(M) < 0.41 \, M$ olacak biçimde bir $M_0$ bulun.
:::

::: exercise exr:fmr-squares {level=3}
$(X, \mathcal{B}, \mu, T)$ bir sistem ve $\mu(A) > 0$ olsun. $\mu(A \cap T^{-n^2}A) > 0$ olan bir $n \ge 1$ bulunduğunu ispatlayın. $1_A$ fonksiyonu için @thm:kpm-herglotz içindeki ölçüyü ve Weyl'in polinomlar üzerine teoremini (@thm:uqe-weyl-polynomial) kullanın. $d^*(E) > 0$ olan bir $E$ tam sayılar kümesi için bundan ne çıkar?
:::

::: exercise exr:fmr-syndetic {level=3}
$T$ ergodik ve $\mu(A) > 0$ olsun. $\mu(A \cap T^{-n}A \cap T^{-2n}A) > 0$ olan $n \ge 1$ sayılarının kümesinin sindetik olduğunu ispatlayın. (İpucu: @thm:fmr-roth içindeki ortalamaları $[M, M + N)$ aralıkları üzerinde inceleyin.)
:::

::: exercise exr:fmr-skew {level=3}
$F(x, y) = (x + \alpha, y + x)$ çarpık çarpımının, birinci koordinatın σ-cebirinin kompakt bir genişlemesi olduğunu ispatlayın. $L^2$'deki bir yörüngeye bakarak $F$'nin ayrık spektrumlu olmadığını ispatlayın.
:::

::: exercise exr:fmr-product {level=3}
$T$ ergodik, $S$ de zayıf karıştırıcı bir dönüşüm olsun; ikisi de standart uzaylar üzerinde tersinir olsun. $T \times S$'nin ergodik olduğunu ve birinci koordinatın $\mathcal{Y}$ σ-cebirinin zayıf karıştırıcı bir genişlemesi olduğunu ispatlayın.
:::

::: exercise exr:fmr-many {level=4 source=varnavides1959}
$\delta > 0$ olsun. Öyle $c > 0$ ve $N_0$ bulunduğunu ispatlayın ki $N \ge N_0$ için $\{1, \dots, N\}$'nin en az $\delta N$ elemanlı her alt kümesi, üç terimli en az $c N^2$ aritmetik dizi içersin. (İpucu: sabit tutulan bir $m$ için, $A$ ile çok sayıda ortak noktası olan $m$ terimli aritmetik dizileri sayın.)
:::

::: exercise exr:fmr-commuting {level=4 source=furstenbergkatznelson1978}
Furstenberg ve Katznelson'un, bu cildin ispatlamadığı şu teoremini kullanın: *$T_1, \dots, T_k$ birbiriyle değişmeli olan ve $\mu$ olasılık ölçüsünü koruyan tersinir dönüşümlerse ve $\mu(A) > 0$ ise $\liminf_{N} \frac1N \sum_{n=1}^{N} \mu(T_1^{-n}A \cap \dots \cap T_k^{-n}A) > 0$'dır.*

1. @thm:fmr-multiple-recurrence teoremini tersinir dönüşümler için türetin.
2. $E \subseteq \mathbb{Z}^d$ için $d^*(E)$, $M \in \mathbb{Z}^d$ olan bir $M + [0, N)^d$ küpündeki en büyük $E$ oranının, $N \to \infty$ iken üst limiti olsun. $d^*(E) > 0$ olsun ve $V \subseteq \mathbb{Z}^d$ sonlu olsun. Öyle $a \in \mathbb{Z}^d$ ve $n \ge 1$ bulunduğunu ispatlayın ki bütün $v \in V$ için $a + nv \in E$ olsun.
3. Demek ki $d^*(E) > 0$ olan bir $E \subseteq \mathbb{Z}^2$ kümesi, $n \ge 1$ olan bir $(a, b), (a + n, b), (a, b + n)$ köşesini içerir. Bundan Roth teoremini türetin. (İpucu: $a + 2b$.)
:::

::: exercise exr:fmr-compute {level=2 compute=true}
$N \le 40$ için $r_3(N)$'yi, her değer için en büyük kümelerden biriyle birlikte hesaplayın. Hangi $N$'ler için $r_3(N) > r_3(N-1)$'dir? $N = 40$ için en büyük kümenin @ex:fmr-base-three ile ne ilgisi vardır?
:::

::: exercise exr:fmr-lean {level=2 lean=true}
$r_3(9) = 5$ olduğunu Lean'de Mathlib ile ispatlayın. Mathlib, $\{0, \dots, n - 1\}$'in üç terimli aritmetik dizi içermeyen alt kümelerinin en büyük eleman sayısına `rothNumberNat n` der.
:::

## Konuşalım

Bir arkadaşınız şöyle diyor: “Sonsuz sayıda asal vardır. Demek ki Szemerédi teoremi, onların her uzunlukta aritmetik dizi içerdiğini gösterir.” Yanlış olan nedir? Bu akıl yürütme hangi asal kümeleri için işe yarardı ve neden böyle bir küme yoktur?
