---
title: "Sabit noktalar ve Euler karakteristiği"
source: content/G5-algebraic-topology/12-lefschetz/06-lef-euler.md
source_hash: "c7c31e81"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birim dönüşüme homotop olan bir dönüşüm için Lefschetz sayısı Euler karakteristiğidir. Demek ki teorem $\chi$ hakkında ifadelere dönüşür: her noktayı yerinden oynatan dönüşümler, akışlar ve grupların serbest etkileri hakkında.

## Birim dönüşüme homotop dönüşümler

Sonlu bir simpleksel kompleksin bir $X$ retraktı için $\chi(X) = \sum_k (-1)^k b_k(X)$ alın. $X$ sonlu bir CW kompleksi olduğunda bu, @eq:cell-euler-betti gereğince, @def:cell-euler tanımındaki Euler karakteristiğidir.

::: theorem thm:lef-euler (Birim dönüşüme homotop dönüşümler) {lean="none: the proof needs the Lefschetz fixed point theorem, which Mathlib does not have"}
$X$, sonlu bir simpleksel kompleksin bir retraktı ve $f \colon X \to X$ birim dönüşüme homotop olsun. $\chi(X) \neq 0$ ise $f$'nin bir sabit noktası vardır. Özel olarak, kapalı bir $M$ manifoldunun birim dönüşüme homotop, sabit noktasız bir dönüşümü varsa $\chi(M) = 0$'dır.
:::

::: proof
@prop:lef-homotopy-invariance önermesinin 1. ve 2. maddeleri gereğince $L(f) = L(\mathrm{id}) = \chi(X)$'tir. @thm:lef-lefschetz teoremini uygulayın. Kapalı bir manifold kompakttır, dolayısıyla Kısım 12.4'te alıntılanan olgu gereğince sonlu bir simpleksel kompleksin bir retraktıdır.
:::

Simit için $\chi = 0$'dır ve Kısım 12.1'in ötelemeleri her noktayı yerinden oynatır. $S^{2n}$ küresi için $\chi = 2$'dir, dolayısıyla birim dönüşüme homotop olan her dönüşümün bir sabit noktası vardır. $g \ge 2$ olan kapalı ve yönlendirilebilir bir $M_g$ yüzeyi için $\chi = 2 - 2g < 0$'dır, dolayısıyla aynısı orada da geçerlidir. Hopf, kapalı, bağlantılı ve pürüzsüz manifoldlar için bir karşıtını ispatladı: $\chi(M) = 0$ ise sıfırı olmayan bir teğet alan vardır [@hopf1927]. Her noktayı bu alan boyunca biraz ilerletmek, birim dönüşüme homotop, sabit noktasız bir dönüşüm verir.

## Akışlar

Bir $X$ uzayı üzerindeki bir akış, $\varphi_t(x)$ biçiminde yazılan ve $\varphi_0 = \mathrm{id}$ ve $\varphi_{s + t} = \varphi_s \circ \varphi_t$'yi sağlayan bir $\varphi \colon X \times \mathbb{R} \to X$ dönüşümüdür. Bütün $t$'ler için $\varphi_t(x) = x$ ise $x$ noktası durağandır. Kompakt bir manifold üzerindeki otonom bir diferansiyel denklemin çözümleri bir akış verir ve onun durağan noktaları alanın sıfırlarıdır.

::: corollary cor:lef-flow (Akışlar ve Euler karakteristiği) {lean="none: the proof needs the Lefschetz fixed point theorem, which Mathlib does not have"}
$X$, sonlu bir simpleksel kompleksin, $\chi(X) \neq 0$ olan bir retraktı olsun. O zaman $X$ üzerindeki her akışın bir durağan noktası vardır.
:::

::: proof
Her $\varphi_t$, $s \mapsto \varphi_{s t}$ ile $\varphi_0 = \mathrm{id}$'ye homotoptur. @thm:lef-euler gereğince $\varphi_{1/2^k}$'nin sabit noktalarının $F_k$ kümesi boş değildir. Bir Hausdorff uzayına giden iki dönüşümün aynı değeri aldığı küme olarak kapalıdır. $\varphi_{1/2^{k+1}}$'in bir sabit noktasını $\varphi_{1/2^k} = \varphi_{1/2^{k+1}} \circ \varphi_{1/2^{k+1}}$ sabit bırakır, dolayısıyla $F_{k+1} \subseteq F_k$'dir. $X$ uzayı kompakttır, dolayısıyla bir $x$ noktası bütün $F_k$'lerdedir. O zaman $m \in \mathbb{Z}$ olmak üzere her dyadik $t = m / 2^k$ için $\varphi_t(x) = x$'tir. Dyadik sayılar $\mathbb{R}$'de yoğundur ve $t \mapsto \varphi_t(x)$ süreklidir, dolayısıyla bütün $t$'ler için $\varphi_t(x) = x$'tir.
:::

Demek ki simit üzerindeki bir akışın, @fig:lef-flow içindeki $\varphi_t(x) = x + t c$ akışının gösterdiği gibi, hiç durağan noktası olmayabilir, ama $S^2$ ya da $M_2$ üzerindeki bir akış için bu olanaksızdır. $S^{2n}$ için bu, alanların yerine akışlarla, bir kez daha tüylü top teoremidir. $S^{2n}$ üzerinde sıfırı olmayan bir $v$ alanı, $(x + s v(x)) / |x + s v(x)|$ ile birim dönüşüme homotop olan $f(x) = (x + v(x)) / |x + v(x)|$'i de verirdi. $f$'nin bir sabit noktası, $v(x)$'in $x$'e paralel olmasını, dolayısıyla $v(x) = 0$ olmasını gerektirirdi. O zaman $L(f) = \chi(S^{2n}) = 2$, @thm:lef-lefschetz ile çelişir.

::: figure fig:lef-flow {fig=g5-lef-flow width=0.85}
(a) $\mathbb{R}^2 / \mathbb{Z}^2$ simidi üzerinde, birim kareye çizilmiş, $c = (1, \sqrt{2})$ olan $\varphi_t(x) = x + t c$ akışı. Her yörünge eğimi $\sqrt{2}$ olan bir doğrudur ve hiçbir nokta durağan değildir. (b) $S^2$ üzerinde, düşey eksen etrafında dönen $v(x) = (-x_2, x_1, 0)$ alanının akışı. $\chi(S^2) = 2$ için @cor:lef-flow sonucunun gerektirdiği gibi, kutuplar durağandır.
:::

## Sonlu grupların serbest etkileri

Bütün $x$'ler ve bütün $g \neq 1$'ler için $g x \neq x$ ise bir $G$ grubu $X$ üzerinde serbest etki eder. O zaman $g \neq 1$ olan her $x \mapsto g x$ dönüşümünün sabit noktası yoktur. $G$ sonlu ve $X$ Hausdorff ise $X \to X / G$ bölüm dönüşümü bir örtü dönüşümüdür (@lem:covr-finite-free).

::: proposition prop:lef-free-action (Serbest etkiler) {lean="none: the proof needs the Lefschetz fixed point theorem, which Mathlib does not have"}
Sonlu bir $G$ grubu, sonlu bir simpleksel kompleksin bir $X$ retraktı üzerinde serbest etki etsin.

1. Her $g \neq 1$ için $x \mapsto g x$ dönüşümünün Lefschetz sayısı $L(g) = 0$'dır.
2. $X$ bağlantılı ve sonlu bir CW kompleksi olsun. Her $g \in G$'nin her hücreyi bir hücre üzerine gönderdiğini ve hiçbir $g \neq 1$'in bir hücreyi kendi üzerine göndermediğini varsayın. O zaman $X / G$, hücreleri $X$'in hücrelerinin görüntüleri olan sonlu bir CW kompleksidir ve $\chi(X) = |G| \, \chi(X / G)$'dir.
3. $n \ge 1$ olmak üzere $X = S^{2n}$ ise $|G| \le 2$'dir. Demek ki mertebesi en az $3$ olan bir grubun $S^{2n}$ üzerinde serbest etkisi yoktur.
:::

::: proof
Madde 1, @thm:lef-lefschetz teoremidir. Madde 2'de $G$, $X$'in $n$-hücrelerini permüte eder ve hiçbir $g \neq 1$ bir hücreyi sabit bırakmadığından her yörüngede $|G|$ hücre vardır. Yörüngelerin, $X / G$ üzerindeki bir CW yapısının hücreleri olduğunu biliniyor sayıyoruz. Demek ki $c_n$, $X$'in $n$-hücrelerinin sayısı olmak üzere, $X / G$'nin $n$ boyutlu $c_n / |G|$ hücresi vardır ve formül çıkar. Bu, $|G|$ yapraklı $X \to X / G$ örtüsü için @prop:cell-covering-euler ile uyumludur. Madde 3 için, her $g$, $S^{2n}$'nin, derecesi $\pm 1$ olan bir homeomorfizmasıyla etki eder. Madde 1 ve @eq:lef-sphere gereğince $g \neq 1$ için $0 = L(g) = 1 + \deg g$'dir, dolayısıyla $\deg g = -1$'dir. $G$'den $\{ \pm 1 \}$'e giden $g \mapsto \deg g$ dönüşümü @thm:cell-degree-properties gereğince bir homomorfizmadır ve çekirdeği $\{ 1 \}$'dir. Demek ki $|G| \le 2$'dir.
:::

Antipodal dönüşüm, $\mathbb{Z}/2$'nin $S^{2n}$ üzerinde, bölüm uzayı $\mathbb{R}P^{2n}$ olan bir serbest etkisini verir. Her boyutta, antipodal dönüşümün yerlerini değiştirdiği iki hücresi olan CW yapısıyla madde 2, $2 = 2 \cdot 1$ demektir. Boyutu tek sayı olan küreler için sınır geçersizdir: $\mathbb{Z}/m$, $S^3 \subseteq \mathbb{C}^2$ üzerinde, $\zeta = e^{2 \pi i / m}$ olmak üzere $(z_1, z_2) \mapsto (\zeta z_1, \zeta z_2)$ ile serbest etki eder ve bölüm uzayı bir mercek uzayıdır (@eq:covr-lens-action). Orada her $g$'nin derecesi $1$'dir ve $L(g) = 1 - 1 = 0$'dır.

::: check chk:lef-euler
1. Hangi kapalı ve yönlendirilebilir yüzeylerin durağan noktası olmayan bir akışı vardır?
2. $\mathbb{Z}/2 \times \mathbb{Z}/2$'nin $S^2$ üzerinde serbest etkisi olmadığını gösterin.
3. $\mathbb{Z}/3$, bağlantılı ve sonlu bir $X$ CW kompleksi üzerinde, her eleman her hücreyi bir hücre üzerine göndererek, serbest etki etsin. $3$'ün $\chi(X)$'i böldüğünü gösterin.
:::
