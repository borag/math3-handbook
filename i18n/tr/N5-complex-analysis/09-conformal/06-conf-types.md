---
title: Sabit noktalar ve türler
source: content/N5-complex-analysis/09-conformal/06-conf-types.md
source_hash: "63e49e5e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir Möbius dönüşümü üç noktayla belirlenir ve üç sabit noktası olan tek dönüşüm birim dönüşümdür. Bu yüzden diğer her Möbius dönüşümünün $\hat{\mathbb{C}}$ içinde bir ya da iki sabit noktası vardır ve dönüşümün nasıl göründüğünü bu sabit noktalar belirler.

## Sabit noktalar

$T(z) = \frac{az + b}{cz + d}$ olsun, $ad - bc = 1$ olsun ve $T$ birim dönüşüm olmasın. $z \in \mathbb{C}$ noktası, $cz^2 + (d - a) z - b = 0$ olduğunda sabittir. $c \ne 0$ ise bu ikinci dereceden denklemin çözümleri şunlardır:
$$ z = \frac{a - d \pm \sqrt{(a + d)^2 - 4}}{2c} , $$ {#eq:conf-fixed-points}
Bu durumda $\infty$ sabit değildir. $c = 0$ ise $\infty$ sabittir ve $a \ne d$ olduğunda $T(z) = \frac{a}{d} z + \frac{b}{d}$ dönüşümünün bir sabit noktası daha vardır. Her iki durumda da $(a + d)^2 = 4$ olduğunda $T$'nin tek bir sabit noktası, aksi hâlde iki sabit noktası vardır. $\tau = a + d$ sayısı matrisin [[trace|izidir]]. Bu sayı işaret farkıyla belirlidir, bu yüzden $\tau^2$ yalnızca $T$'ye bağlıdır.

## Normal biçimler

$T$'nin $\mathbb{C}$ içinde $p$ ve $q$ gibi iki sabit noktası varsa $S(z) = \frac{z - p}{z - q}$ olsun. Bu dönüşüm $p$'yi $0$'a, $q$'yu $\infty$'a götürür. O zaman $S \circ T \circ S^{-1}$ dönüşümü $0$ ve $\infty$'u sabit tutar, yani $k \ne 0$, $k \ne 1$ olmak üzere $w \mapsto k w$ dönüşümüdür. $T$ cinsinden bu şu demektir:
$$ \frac{T(z) - p}{T(z) - q} = k \, \frac{z - p}{z - q} . $$ {#eq:conf-normal-two}
$k$ sayısı $T$'nin $p$ noktasındaki çarpanıdır. $T$'nin $\mathbb{C}$ içinde tek bir $p$ sabit noktası varsa $S(z) = \frac{1}{z - p}$ olsun. O zaman $S \circ T \circ S^{-1}$ yalnızca $\infty$'u sabit tutar, yani $\beta \ne 0$ olmak üzere $w \mapsto w + \beta$ ötelemesidir ve şu eşitlik sağlanır:
$$ \frac{1}{T(z) - p} = \frac{1}{z - p} + \beta . $$ {#eq:conf-normal-one}
Bir sabit nokta $\infty$ ise bu dönüşümlerin yerine $S(z) = z - p$ kullanırız.

İz, çarpanı sabit noktalar olmadan bulur. $w \mapsto k w$ dönüşümünün matrisi, determinantı $1$ olan $\operatorname{diag}(\sqrt k, 1/\sqrt k)$ matrisidir. Benzer matrislerin izleri eşittir, bu yüzden şu eşitlik sağlanır:
$$ \tau^2 = \Big( \sqrt k + \frac{1}{\sqrt k} \Big)^2 = k + 2 + \frac1k . $$ {#eq:conf-trace-multiplier}
Bu denklemin $k$ için iki çözümü $k$ ve $\frac1k$'dır. Bunlar $p$ ve $q$ noktalarındaki çarpanlardır.

::: theorem thm:conf-types (Möbius dönüşümlerinin türleri) {lean="none: Mathlib has the types of matrices but not the normal forms up to conjugation"}
$T$, determinantı $1$ ve izi $\tau$ olan bir matrisle verilen, birim dönüşümden farklı bir Möbius dönüşümü olsun. O zaman $T$ aşağıdaki türlerden tam olarak birindendir.

1. Parabolik: $\tau^2 = 4$. O zaman $T$'nin tek bir sabit noktası vardır ve $T$ bir ötelemeyle eşleniktir.
2. Eliptik: $\tau^2$ gerçektir ve $0 \le \tau^2 < 4$. O zaman çarpan $0 < \alpha < 2\pi$ olmak üzere $k = e^{i\alpha}$ olur ve $T$ bir dönmeyle eşleniktir.
3. Hiperbolik: $\tau^2$ gerçektir ve $\tau^2 > 4$. O zaman $k$ çarpanı gerçek ve pozitiftir ve $T$ bir ölçeklemeyle eşleniktir.
4. Loksodromik: $\tau^2$, $[0, \infty)$ içinde değildir. O zaman $|k| \ne 1$ olur, $k$ pozitif bir sayı değildir ve $T$, bir dönmeyle birleşmiş bir ölçeklemeyle eşleniktir.
:::

::: proof
Birinci madde, yukarıdaki sabit nokta sayımıdır. Aksi hâlde @eq:conf-trace-multiplier gereğince $t = k + \frac{1}{k} = \tau^2 - 2$ olur ve $k, \frac1k$ sayıları $k^2 - t k + 1 = 0$ denkleminin kökleridir. $0 < \alpha < 2\pi$ olmak üzere $t = 2\cos\alpha$ ise kökler $e^{\pm i\alpha}$ olur. Bu, $[-2, 2)$ içindeki gerçek $t$ değerlerini, yani $\tau^2 \in [0, 4)$ durumunu kapsar. $t > 2$ gerçekse kökler pozitiftir ve $1$'den farklıdır. Tersine, $|k| = 1$ ise $t = 2 \operatorname{Re} k$ sayısı $[-2, 2]$ içindedir ve $k > 0$ ise $t \ge 2$ olur. Böylece kalan durumda, yani $t$ gerçek değilse ya da $t < -2$ ise, çarpan için $|k| \ne 1$ olur ve çarpan pozitif değildir.
:::

Bazı kitaplar $|k| \ne 1$ olan her dönüşüme loksodromik der, böylece hiperbolik dönüşümler özel bir türden loksodromik dönüşümler olur. Gerçek bir matrisle $\tau^2$ gerçektir ve negatif değildir, bu yüzden $\mathbb{H}$'nin otomorfizmaları hiçbir zaman loksodromik değildir.

## Yineleme

Normal biçim, $T^n = T \circ \dots \circ T$ yinelemelerini hesaplar. @eq:conf-normal-two gereğince $S \circ T^n \circ S^{-1}$ dönüşümü $w \mapsto k^n w$ dönüşümüdür. $|k| < 1$ ise $\infty$ dışındaki her $w$ için $k^n w \to 0$ olur, bu yüzden $q$ dışındaki her $z$ için $T^n(z) \to p$ olur. $p$ noktası çeker, $q$ noktası iter. $|k| = 1$ ise noktalar, $|S(z)|$ değerinin sabit olduğu çemberler üzerinde, yani $p$ ve $q$ noktalarının Apollonius çemberleri üzerinde hareket eder. @eq:conf-normal-one gereğince parabolik bir dönüşümde her $z$ için $T^n(z) \to p$ olur, ama daha yavaş, $\frac{1}{n\beta}$ gibi.

@fig:conf-types, sabit noktaları $\pm 1$ olan bir eliptik ve bir hiperbolik dönüşümün yörüngelerini gösteriyor. Eliptik durumda her yörünge, sabit noktalardan birinin çevresindeki bir çember üzerinde kalır. Hiperbolik durumda her yörünge, iki sabit noktadan geçen bir çemberin yayı boyunca $-1$'den $1$'e doğru ilerler.

::: figure fig:conf-types {fig=n5-conf-types width=0.66 panels=2}
(a) Sabit noktaları $1$ ve $-1$, çarpanı $e^{i\pi/6}$ olan eliptik dönüşüm. $0.4$, $1.8$ ve $-1.8$ noktalarının yörüngelerinin periyodu $12$'dir ve bu yörüngeler $\lambda = \frac37, \frac27, \frac72$ için $|z - 1| = \lambda |z + 1|$ çemberleri üzerindedir. (b) Aynı sabit noktalara sahip ve $1$ noktasındaki çarpanı $k = \frac23$ olan hiperbolik dönüşüm. $-0.95 \pm 0.4i$ ve $-0.9 \pm 1.2i$ noktalarının yörüngeleri, $\pm 1$ noktalarından geçen çemberler boyunca $1$'e doğru ilerler.
:::

::: check chk:conf-types
1. $z \mapsto \frac{1}{z}$ ve $z \mapsto -\frac{1}{z}$ dönüşümlerinin sabit noktalarını ve türünü bulun.
2. $z \mapsto \frac{z}{z + 1}$ dönüşümünün türünü bulun ve $n$. yinelemesini hesaplayın.
3. $z \mapsto 2iz + 1$ dönüşümünün türünü bulun.
:::
