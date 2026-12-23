---
title: "Alıştırmalar"
source: content/N16-ergodic-theory/05-invariant-measures/exercises.md
source_hash: "f2c3a544"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:uqe-permutation {level=1}
$T$, sonlu bir $X$ kümesinin bir permütasyonu olsun. $M(X, T)$'yi ve ergodik ölçülerini bulun. $T$ ne zaman tek türlü ergodiktir?
:::

::: exercise exr:uqe-three-ergodic {level=1}
İkiye katlama dönüşümünün üç ergodik ölçüsünü söyleyin. Bunların hangi ikilileri karşılıklı tekildir?
:::

::: exercise exr:uqe-fibonacci-word {level=1}
@ex:uqe-fibonacci içindeki $\zeta^n(a)$ kelimelerinin her biriyle başlayan sonsuz kelimenin ilk on harfini yazın. Bunların arasında $a$'nın oranı nedir?
:::

::: exercise exr:uqe-torus-rotation {level=1}
$\mathbb{T}^2$'nin $(\sqrt2, 2\sqrt2)$ kadar dönmesi tek türlü ergodik midir? Değilse $C(\mathbb{T}^2)$'de sabit olmayan bir değişmez fonksiyon bulun.
:::

::: exercise exr:uqe-constant-limit {level=2}
$T : X \to X$, kompakt bir metrik uzay üzerinde sürekli olsun. $T$'nin, ancak ve ancak her $f \in C(X)$ için, her $x \in X$ noktasında $A_N f(x) \to c(f)$ olan bir $c(f)$ sayısı varsa tek türlü ergodik olduğunu ispatlayın. Yakınsamanın düzgün olduğu varsayılmıyor.
:::

::: exercise exr:uqe-no-limit {level=2}
$\Sigma_2$'nin hiçbir ölçü için jenerik olmayan bir noktasını bulun. $\frac1N \sum_{n<N} \delta_{\sigma^n x}$ dizisinin alt dizilerinin limiti olan iki ölçüyü betimleyin.
:::

::: exercise exr:uqe-odometer-mixing {level=2}
$2$ tabanındaki odometrenin minimal olduğunu ve zayıf karıştırıcı olmadığını ispatlayın. $e^{2\pi i / 8}$ özdeğeri için bir özfonksiyon bulun.
:::

::: exercise exr:uqe-powers-of-three {level=2}
$n \le 1000$ için $3^{n^2}$ sayılarında $1$'den $9$'a kadar olan ilk basamakların sayımları $309, 173, 132, 88, 71, 74, 64, 51, 38$'dir. Limit oranları nelerdir? Hangi sayım yasadan en uzaktır?
:::

::: exercise exr:uqe-thue-morse-matrix {level=2}
1. Thue-Morse yerine koymasının $Q$ matrisini, bu matrisin özdeğerlerini, Perron vektörünü ve harflerin sıklıklarını bulun.
2. $3$ uzunluğundaki altı kelime için $\zeta_3(w)$ sıralarını yazın ve bunlarla altı kelimenin hepsinin sıklığının $\frac16$ olduğunu ispatlayın.
:::

::: exercise exr:uqe-uncountable {level=3}
İkiye katlama dönüşümünün $M(\mathbb{T}, T)$'de sayılamaz çoklukta ergodik ölçüsü olduğunu ispatlayın.
:::

::: exercise exr:uqe-circle-homeo {level=3}
$f$, çemberin yönü koruyan ve dönme sayısı $\rho$ irrasyonel olan bir homeomorfizması olsun. @thm:erg-circle-homeo gereğince $f$'nin tek bir $\mu$ değişmez ölçüsü vardır.

1. Her $x$ noktası için $\mu(\{x\}) = 0$ olduğunu ispatlayın.
2. $h(x) = \mu([0, x)) \bmod 1$ olsun. $h$'nin sürekli olduğunu ve $h \circ f = R_\rho \circ h$ olduğunu ispatlayın.
3. $f$'nin, ancak ve ancak $h$ bir homeomorfizma ise minimal olduğunu ispatlayın.
:::

::: exercise exr:uqe-linear-term {level=3}
$n \ge 0$ için $n^2\alpha$, $1$ modülünde eşit dağılımlı olsun. Her gerçek $\beta$ için $n^2 \alpha + n\beta$'nın $1$ modülünde eşit dağılımlı olduğunu ispatlayın. Bütün $\beta$'lar için aynı çarpık çarpımı kullanın ve her $l \ne 0$ tam sayısı için, $e^{2\pi i l (n^2 \alpha + n\beta)}$'nın $n < N$ üzerinden ortalamalarının $\beta$'ya göre düzgün olarak $0$'a yakınsadığını gösterin.
:::

::: exercise exr:uqe-word-count {level=3}
$P(l)$, Thue-Morse yerine koymasının dilinde $l$ uzunluğundaki kelimelerin sayısı olsun.

1. Her $l \ge 1$ için $P(l) \le 8l$ olduğunu ispatlayın.
2. $j \ge 2$ için $P(2j) = P(j) + P(j + 1)$ ve $P(2j + 1) = 2P(j + 1)$ olduğunu ispatlayın.
3. $l \le 8$ için $P(l)$'yi bulun.
:::

::: exercise exr:uqe-skew-k {level=3}
$\alpha$ irrasyonel ve $k \ne 0$ bir tam sayı olsun. $\mathbb{T}^2$ üzerinde $F(x, y) = (x + \alpha, y + kx)$ için Lebesgue ölçüsünün ergodik olduğunu ispatlayın. $F$'nin bütün değişmez ölçüleri nelerdir?
:::

::: exercise exr:uqe-minimal-torus {level=4 source=furstenberg1961}
@thm:uqe-minimal-torus teoremini ispatlayın. $q_1 = 1000$ ve $q_{i+1} = 1000^{i+1} q_i$, ayrıca $\alpha = \sum_{i \ge 1} \frac{1}{q_i}$ olsun. $g_i : \mathbb{T} \to [0, 1]$, periyodu $\frac{1}{q_i}$ olan, $[0, \frac{100^{-i}}{q_i}]$ üzerinde yüksekliği $1$ olan bir çadır, $[0, \frac{1}{q_i}]$'nin geri kalanında ise $0$ olan fonksiyon olsun.

1. $G = \sum_i g_i$'nin hemen her yerde sonlu olduğunu ve $\sum_i (g_i \circ R_\alpha - g_i)$'nin sürekli bir $c$ fonksiyonuna düzgün yakınsadığını gösterin.
2. $m$'nin $F(x, y) = (x + \alpha, y + c(x))$ için ergodik olmadığını gösterin.
3. $F$'nin minimal olmadığını varsayın. Hemen her yerde $h(x) = l \, G(x) \bmod 1$ olan bir $l \ge 1$ tam sayısı ve sürekli bir $h : \mathbb{T} \to \mathbb{T}$ bulun.
4. Bunun olanaksız olduğunu gösterin.
:::

::: exercise exr:uqe-minimal-subshift {level=4 source=oxtoby1952}
@thm:uqe-minimal-subshift teoremini ispatlayın. @eq:uqe-oxtoby içinde $n_i = 2^{i+3}$ alın ve $X$, sonlu kelimelerinin her biri bir $A_i$ ya da $B_i$ içinde bulunan iki yönlü dizilerin kümesi olsun.
:::

::: exercise exr:uqe-discrepancies {level=2 compute=true}
$N = 10^2, 10^3, \dots, 10^6$ için $n^2\sqrt2$, $n^2\pi$ ve $n^3\sqrt2$'nin $1$ modülündeki yıldız sapmasını hesaplayın. $\log N$'ye karşı $\log D_N^*$'ye bir doğru uydurun ve üç eğimi verin. $n^3\sqrt2 \bmod 1$'in yeterli sayıda basamağını nasıl elde edersiniz?
:::

::: exercise exr:uqe-lean {level=2 lean=true}
İki değişmez olasılık ölçüsünün dışbükey bir bileşiminin değişmez bir olasılık ölçüsü olduğunu Lean'de Mathlib ile ispatlayın.
:::

## Konuşalım

Bir program, bir yörüngenin $10^6$ noktasının düz bir histogramını çizer. Bir arkadaşınız şöyle der: “Demek ki dönüşüm tek türlü ergodik.” Histogram neyi destekler? Bundan sonra neyi ispatlardınız?
