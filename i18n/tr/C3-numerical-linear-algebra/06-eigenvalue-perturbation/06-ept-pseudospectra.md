---
title: Sözde spektrumlar
source: content/C3-numerical-linear-algebra/06-eigenvalue-perturbation/06-ept-pseudospectra.md
source_hash: "bd3b0e37"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:ept-opening, $E$ küçük olmak üzere $A + E$ matrisinin bütün özdeğerlerinin kümesini sormuştu. Bu küme sözde spektrumdur.

## Üç tanım

$(z I - A)^{-1}$ matrisi, $A$'nın $z$ noktasındaki rezolventidir. Özdeğerlerde $\lVert (z I - A)^{-1} \rVert = \infty$ alırız.

::: definition def:ept-pseudospectrum (Sözde spektrum)
$\varepsilon > 0$ olsun. $\Lambda_\varepsilon(A)$ ile gösterilen **sözde spektrum** (pseudospectrum) ya da $\varepsilon$-sözde spektrum, $\lVert (z I - A)^{-1} \rVert > 1 / \varepsilon$ koşulunu sağlayan $z \in \mathbb{C}$ sayılarının kümesidir.
:::

::: lean def:ept-pseudospectrum
:::

::: theorem thm:ept-pseudospectra (Üç denk tanım) {lean="none: the second set needs the smallest singular value of zI - A and the third the 2-norm of the perturbation, and Mathlib has no ordered singular values"}
$\varepsilon > 0$ için şu kümeler eşittir:

1. $\Lambda_\varepsilon(A) = \{ z : \lVert (z I - A)^{-1} \rVert > 1 / \varepsilon \}$;
2. $\{ z : \sigma_{\min}(z I - A) < \varepsilon \}$;
3. $\{ z : z \text{ sayısı, } \lVert E \rVert < \varepsilon \text{ olan bir } E \text{ için } A + E \text{ matrisinin özdeğeridir} \}$.
:::

::: proof
İlk iki küme eşittir, çünkü $\lVert M^{-1} \rVert = 1 / \sigma_{\min}(M)$.

$\lVert v \rVert = 1$ olmak üzere $(A + E) v = z v$ ise $\sigma_{\min}(z I - A) \le \lVert (z I - A) v \rVert = \lVert E v \rVert < \varepsilon$ olur.

Tersine, $u$ ve $v$ birim vektörler olmak üzere $\sigma = \sigma_{\min}(z I - A) < \varepsilon$ ve $(z I - A) v = \sigma u$ olsun. O zaman $E = \sigma u v^{*}$ matrisinin normu $\sigma$'dır ve $(A + E) v = A v + (z I - A) v = z v$ olur.
:::

$z I - A$ matrisinin en küçük tekil üçlüsü, $z$'yi bir özdeğer yapan en küçük pertürbasyonu verir. Bu pertürbasyonun rankı birdir. Kümeler açıktır ve her bileşen bir özdeğer içerir (@exr:ept-pseudospectra-components).

::: proposition prop:ept-normal-pseudospectra (Normal matrislerin sözde spektrumları) {lean="none: the second and third parts need the 2-norm of the resolvent through an eigenbasis and the condition number of V in the 2-norm, and Mathlib has no such bound"}
Her $A$ için $\Lambda_\varepsilon(A)$, özdeğerler çevresindeki $\varepsilon$ yarıçaplı açık disklerin birleşimini içerir. $A$ normal ise bu birleşime eşittir. $A = V \Lambda V^{-1}$ ise $\varepsilon \kappa(V)$ yarıçaplı disklerin birleşiminde kalır.
:::

::: proof
$\lvert z - \lambda_i \rvert < \varepsilon$ ise $z$, $A + (z - \lambda_i) I$ matrisinin özdeğeridir ve üçüncü tanım geçerlidir. $U$ üniter olmak üzere $A = U \Lambda U^{*}$ ise $\lVert (z I - A)^{-1} \rVert = \lVert (z I - \Lambda)^{-1} \rVert = 1 / \min_i \lvert z - \lambda_i \rvert$ olur. Bu değer, $1 / \varepsilon$'u ancak ve ancak $z$ disklerden birinde ise aşar. Son iddia, üçüncü tanıma uygulanan Bauer-Fike teoremidir (@eq:ept-bauer-fike).
:::

Normal olmayan bir matriste sözde spektrumlar bu disklerden çok daha büyük olabilir.

## Jordan bloğu ve Grcar matrisi

$n$ mertebeli $J$ Jordan bloğunun sözde spektrumları, 0 merkezli disklerdir. Üniter $D = \operatorname{diag}(1, e^{i \varphi}, \dots, e^{i (n - 1) \varphi})$ için $D J D^{-1} = e^{-i \varphi} J$ olur, bu yüzden $\sigma_{\min}(z I - J)$ yalnızca $\lvert z \rvert$'ye bağlıdır. @eq:ept-corner içindeki köşe pertürbasyonu, yarıçapın en az $\varepsilon^{1/n}$ olduğunu gösterir.

@fig:ept-pseudospectra-jordan içindeki resimde her yarıçap, $\varepsilon^{1/16}$'nın biraz üstündedir. Bu değerler $0.750$, $0.562$, $0.422$ ve $0.316$'dır. $\varepsilon = 10^{-16}$ için yarıçap $0.10006$'dır. Bu, @sec:ept-opening kısmındaki disktir: geriye doğru kararlı bir algoritma bu diskin herhangi bir noktasını döndürebilir.

::: figure fig:ept-pseudospectra-jordan {fig=c3-ept-pseudospectra-jordan width=0.75}
16 mertebeli Jordan bloğu için $\Lambda_\varepsilon(J)$ sınırları, $\varepsilon = 10^{-2}$, $10^{-4}$, $10^{-6}$ ve $10^{-8}$ değerlerinde, dıştan içe doğru, yarıçapları $0.799$, $0.577$, $0.427$ ve $0.318$ olan çemberlerdir. Bunlar ikiye bölme yöntemiyle bulundu ve $61 \times 61$ noktalık bir ızgaradaki eş düzey eğrileriyle kontrol edildi. Yarıçapı $0.1$ olan noktalı çember, $\varepsilon = 10^{-16}$ için sınırdır.
:::

$N$ mertebeli Grcar matrisi $G$'nin köşegen altında $-1$ vardır; köşegende ve üstündeki üç köşegende 1 vardır. $N = 32$ için özdeğerlerinin gerçek kısımları $[0.08, 1.66]$ aralığındadır ve sanal kısımları mutlak değerce $2.25$'e kadar çıkar.

@fig:ept-pseudospectra-grcar içindeki resimde $\varepsilon = 10^{-1}$ kümesi sanal eksen boyunca $2.9$'a kadar uzanır, yani özdeğerlerin hayli üstüne çıkar, ama 0'ı içermez, çünkü $\sigma_{\min}(G) = 0.95$'tir. $\varepsilon = 10^{-5}$ kümesinde hâlâ her özdeğerden $0.11$ uzakta noktalar vardır, bu da $\varepsilon$'un $10^{4}$ katıdır. $N$ büyüdükçe özdeğerler yer değiştirir, sözde spektrumlar ise sabit bir bölgeye yerleşir [@trefethen2005].

::: figure fig:ept-pseudospectra-grcar {fig=c3-ept-pseudospectra-grcar width=0.9}
32 mertebeli Grcar matrisi için $\Lambda_\varepsilon(G)$ sınırları, $\varepsilon = 10^{-1}$, $10^{-3}$ ve $10^{-5}$ değerlerinde, $81 \times 71$ noktalık bir ızgaradan alındı. $G$ gerçek olduğu için resim yansıtıldı. Siyah noktalar özdeğerlerdir.
:::

## Izgara üzerinde hesaplama

İkinci tanım, bir ızgara üzerinde $\sigma_{\min}(z I - A)$ eş düzey eğrilerini çizmeyi önerir. Her noktada tam bir tekil değer ayrışımı $O(n^{3})$ flop tutar. $A = Q T Q^{*}$ bir Schur biçimi ise $z I - A$ matrisinin tekil değerleri, üçgensel $z I - T$ matrisinin tekil değerleridir. $(z I - T)^{*} (z I - T)$ üzerinde ters yineleme, adım başına $O(n^{2})$ flop tutar.

::: algorithm alg:ept-pseudospectra-grid (Izgara üzerinde sözde spektrumlar)
1. karmaşık bir Schur biçimini hesaplayın: $A = Q T Q^{*}$
2. her ızgara noktası $z$ için:
3. | $v \leftarrow$ bir birim başlangıç vektörü
4. | kestirim yerine oturana kadar yineleyin:
5. | | $(z I - T)^{*} w = v$ (alt üçgensel) ve $(z I - T) u = w$ (üst üçgensel) sistemlerini çözün
6. | | $s \leftarrow \lVert u \rVert$, $v \leftarrow u / s$
7. | $\sigma_{\min}(z I - A) \leftarrow 1 / \sqrt{s}$
8. $\log_{10} \varepsilon$ düzeylerinde $\log_{10} \sigma_{\min}$ eş düzey eğrilerini çizin
:::

`examples/C3/pspec/` içindeki `Schur`, $T$'yi C1'in kaydırmalı QR algoritmasıyla hesaplar, `SigmaMin` 3. satırdan 7. satıra kadar olan adımları yapar, `Grid` ise bir ızgara üzerinde dolaşır. Testler, $\varepsilon = 10^{-8}$ için yarıçapı ve $\sigma_{\min}(z I - J)$'nin yalnızca $\lvert z \rvert$'ye bağlı olduğunu kontrol eder.

$A$'yı önce dengelemeyin. Dengeleme, üniter olmayan bir köşegen benzerliktir ve sözde spektrumları değiştirir.

::: check chk:ept-pseudospectra
1. $A = \operatorname{diag}(0, 1)$ ve $\varepsilon = 0.6$ için $\Lambda_\varepsilon(A)$ kümesini tarif edin.
2. $0.1$'i $J_{16} + E$ matrisinin özdeğeri yapan, normu $10^{-16}$ olan bir $E$ matrisi bulun.
3. Üniter bir benzerlik sözde spektrumları neden değiştirmez?
:::
