---
title: "Kanonik komütasyon bağıntıları"
source: content/N12-spectral-theory/10-schrodinger-operators/04-schr-ccr.md
source_hash: "952de9a3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$Q$, $L^2(\mathbb{R})$'deki en büyük tanım kümesi üzerinde $x$ ile çarpma, $P$ de $H^1(\mathbb{R})$ üzerinde $-i \frac{d}{dx}$, yani $2\pi\xi$ çarpanı olsun. İkisi de öz-eşleniktir ve $\mathcal{S}(\mathbb{R})$ üzerinde
$$ (QP - PQ) f = -i x f' + i (x f)' = i f , \qquad a = \frac{Q + iP}{\sqrt 2} , \qquad H = P^2 + Q^2 . $$
Kuantum mekaniğinde $Q$, bir doğru üzerindeki bir parçacığın konumu, $P$ momentumudur. $[Q, P] = i$ bağıntısının, Wielandt teoremi (@thm:ubd-wielandt) gereğince, sınırlı çözümü yoktur ve sınırsız operatörler için bu bağıntı tanım kümelerini göz ardı eder. Üstel biçimi iki sorunu da ortadan kaldırır. Gruplar $(e^{itQ} f)(x) = e^{itx} f(x)$ ve $(e^{isP} f)(x) = f(x + s)$'dir, çünkü $P$, $2\pi\xi$ çarpanıdır ve $e^{2\pi i s\xi}$, $s$ kadar ötelemenin çarpanıdır. Demek ki
$$ (e^{isP} e^{itQ} f)(x) = e^{it(x + s)} f(x + s) = e^{ist} (e^{itQ} e^{isP} f)(x) . $$

::: definition def:schr-ccr (Kanonik komütasyon bağıntıları)
Bir $\mathcal{H}$ Hilbert uzayı üzerindeki öz-eşlenik $P$ ve $Q$ operatörleri şunu sağlıyorsa Weyl biçimindeki **kanonik komütasyon bağıntıları**nı (canonical commutation relations) sağlar:
$$ e^{isP} e^{itQ} = e^{ist} e^{itQ} e^{isP} \qquad \text{şunların hepsi için: } s, t \in \mathbb{R} . $$ {#eq:schr-weyl}
$0$ ve $\mathcal{H}$ dışında hiçbir kapalı alt uzay bütün $e^{isP}$ ve $e^{itQ}$'lar altında değişmez değilse çift indirgenemezdir.
:::

@eq:schr-weyl eşitliğinin $s$ ve $t$'ye göre $0$'da türevini almak, bunun anlamlı olduğu yerde, $[Q, P] = i$'yi geri verir. Yukarıdaki çift indirgenemezdir ve üniter denklik farkıyla tek örnek odur.

*Stone ve von Neumann teoremi.* $P, Q$, ayrılabilir bir $\mathcal{H}$ Hilbert uzayı üzerinde @eq:schr-weyl eşitliğini sağlayan indirgenemez bir çift olsun. O zaman $U e^{isP} U^{-1} f = f(\cdot + s)$ ve $U e^{itQ} U^{-1} f = e^{itx} f$ olan üniter bir $U : \mathcal{H} \to L^2(\mathbb{R})$ vardır. İndirgenemez olmayan bir çift, bunun kopyalarının ortogonal toplamıdır.

Bunu von Neumann 1931'de ispatladı [@vonneumann1931]; [@hall2013, Bölüm 14] bir ispat verir. Teorem, Heisenberg'in matrislerinin [@heisenberg1925] ve Schrödinger'in dalgalarının neden aynı cevapları verdiğini açıklar. $\varphi_n$ tabanında @chk:schr-ladder, $Q$'nun köşegene komşu elemanlarının $\sqrt{n/2}$ ve $\sqrt{(n+1)/2}$ olduğunu verir ve $H$, Heisenberg'in bulduğu gibi, elemanları $2n + 1$ olan köşegen bir matristir.

$\mathbb{R}^n$'deki salınıcı, $\mathcal{S}(\mathbb{R}^n)$ üzerinde $H = -\Delta + |x|^2 = \sum_j \big( -\partial_j^2 + x_j^2 \big)$'dir, yani doğru üzerindeki salınıcının $n$ kopyasının toplamıdır. $|k| = k_1 + \cdots + k_n$ olan bir $k = (k_1, \ldots, k_n)$ çoklu indisi için $\varphi_k(x) = \varphi_{k_1}(x_1) \cdots \varphi_{k_n}(x_n)$ olsun. O zaman $H \varphi_k = (2|k| + n) \varphi_k$'dir.

::: proposition prop:schr-oscillator-n ($n$ boyutta salınıcı)
$\mathcal{S}(\mathbb{R}^n)$ üzerindeki $-\Delta + |x|^2$'nin $\bar H$ kapanışı öz-eşleniktir ve $\varphi_k$'ler özvektörlerden oluşan bir ortonormal taban oluşturur. Spektrumu $\{ 2N + n : N \ge 0 \}$'dır ve $2N + n$ özdeğerinin katlılığı şudur:
$$ \# \{ k : |k| = N \} = \binom{N + n - 1}{n - 1} . $$ {#eq:schr-oscillator-multiplicity}
:::

Bunu @exr:schr-oscillator-n, @prop:spub-oscillator ispatındaki gibi ispatlar.

::: example ex:schr-degeneracy-three ($\mathbb{R}^3$'te dejenerelikler)
$n = 3$ için $2N + 3$'ün katlılığı $\binom{N + 2}{2} = \frac{(N + 1)(N + 2)}{2}$'dir: $3, 5, 7, 9$ düzeylerinin katlılıkları $1, 3, 6, 10$'dur (@fig:schr-degeneracy). $\varphi_0(x_1)\varphi_0(x_2)\varphi_0(x_3) = \pi^{-3/4} e^{-|x|^2/2}$ ve @ex:schr-first-hermite ile, $5$ düzeyini $j = 1, 2, 3$ için $x_j e^{-|x|^2/2}$'ler, $7$ düzeyini de $(2x_j^2 - 1) e^{-|x|^2/2}$'ler ve $i < j$ için $x_i x_j e^{-|x|^2/2}$'ler gerer. Dönmeler $H$ ile değişmelidir ve her özuzayı korur; $7$ düzeyi onların altında $6 = 5 + 1$ olarak parçalanır: her biri $e^{-|x|^2/2}$ ile çarpılmış, $2$. dereceden $x_i x_j$ ve $x_1^2 - x_2^2$, $x_1^2 + x_2^2 - 2x_3^2$ harmonik polinomları ve $|x|^2 - \frac32$. @sec:schr-radial, $5$ ve $1$ sayılarını açıklar.
:::

::: figure fig:schr-degeneracy {fig=n12-schr-degeneracy width=0.95}
(a) $\mathbb{R}^3$'teki salınıcının $N = 0, \ldots, 3$ için $2N + 3$ düzeyleri; her birinde, $|k| = N$ olan her $k$ çoklu indisi için bir nokta vardır: $1, 3, 6, 10$ nokta. (b) $|k| = 3$ olan $10$ çoklu indis, bir üçgenin $(k_1, k_2)$ noktaları olarak, $k_3 = 3 - k_1 - k_2$ ile etiketlenmiş.
:::

::: check chk:schr-ccr
1. @eq:schr-weyl eşitliğini $P = -i \frac{d}{dx}$ ve $Q = x$ için, $f = \varphi_0$ üzerinde, $x = 0$'da kontrol edin.
2. $\mathbb{R}^1$'deki salınıcının $2N + 1$ özdeğerinin katlılığını @eq:schr-oscillator-multiplicity eşitliğinden bulun.
:::
