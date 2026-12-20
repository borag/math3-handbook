---
title: Sonlu boyut
source: content/N7-functional-analysis/01-banach-spaces/03-bsp-finite-dim.md
source_hash: "c994602f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonlu boyutta norm seçimi pek önemli değildir. N3 bunu ispatladı ve bu kısım sonuçları bir araya getiriyor, çünkü kitabın geri kalanı bunları sık sık kullanır.

Sonlu boyutlu bir uzaydaki bütün normlar [[equivalent-norms|denk]] normlardır (@prop:nsp-norms-equivalent): iki norm için $a \lVert x \rVert \le \lVert x \rVert' \le b \lVert x \rVert$ olacak şekilde $a, b > 0$ sabitleri vardır. N2 bunu $\mathbb{R}^n$ üzerinde ispatladı. Dolayısıyla sonlu boyutlu bir normlu uzay tamdır, herhangi bir normlu uzayın sonlu boyutlu bir alt uzayı kapalıdır ve sonlu boyutlu bir uzaydan çıkan her doğrusal dönüşüm sınırlıdır (@cor:nsp-finite-dim). $\mathbb{R}^n$ üzerinde $\lVert x \rVert_\infty \le \lVert x \rVert_2 \le \lVert x \rVert_1 \le n \lVert x \rVert_\infty$ eşitsizlikleri sabitleri doğrudan verir.

Sonsuz boyutta bu önermelerin her biri bozulur. Sup normlu $c_{00}$ üzerinde $f(x) = \sum_k k x_k$ doğrusal fonksiyoneli için $f(e_k) = k$ ve $\lVert e_k \rVert_\infty = 1$ olduğundan fonksiyonel sınırlı değildir. $c_{00}$ üzerindeki $\lVert \cdot \rVert_1$ ve $\lVert \cdot \rVert_\infty$ normları denk değildir, çünkü $x = e_1 + \dots + e_n$ için $\lVert x \rVert_1 = n$ ve $\lVert x \rVert_\infty = 1$ olur. Ayrıca $c_{00}$, $c_0$ uzayının kapalı olmayan bir alt uzayıdır.

## Riesz lemması

$M$, $X$ uzayının $M \ne X$ olan kapalı bir alt uzayı olsun ve $0 < \theta < 1$ alalım. Riesz lemması, $M$'ye uzaklığı en az $\theta$ olan bir birim vektör verir (@thm:nsp-riesz-lemma). @fig:bsp-riesz-lemma içindeki resim, lemmayı $\lVert (a, b) \rVert_1 = |a| + |b|$ normlu düzlemde ve $(2, 1)$ noktasından geçen $M$ doğrusuyla gösteriyor. $(a, b)$ noktasının $M$'ye uzaklığı, $|a - 2t| + |b - t|$ ifadesinin en küçük değeridir. $t$'nin bu dışbükey fonksiyonunun köşeleri $t = a/2$ ve $t = b$ noktalarındadır, bu yüzden uzaklık $|a - 2b|/2$ olur.

::: figure fig:bsp-riesz-lemma {fig=n7-bsp-riesz-lemma width=0.5}
$\lVert (a, b) \rVert_1 = |a| + |b|$ normunun birim küresi ve $(2, 1)$ noktasından geçen $M$ doğrusu. Boyalı şerit, $M$'ye uzaklığı $\theta = 0.9$'dan küçük olan noktaları içerir. Kürenin kalın yayları şeridin dışında kalır. $x = (0, 1)$ ve $-x$ birim vektörlerinin $M$'ye uzaklığı $1$'dir.
:::

Resimdeki kalın yaylar, lemmanın $\theta = 0.9$ için izin verdiği birim vektörlerdir. Sonlu boyutta birim küre kompakttır, bu yüzden $x = (0, 1)$'in gösterdiği gibi uzaklığı tam $1$ olan bir birim vektör vardır. Sonsuz boyutta lemma kompakt yuvar teoremini verir: kapalı birim yuvar ancak ve ancak boyut sonlu ise kompakttır (@cor:nsp-compact-ball). $p < \infty$ olan $\ell^p$ uzayında bu doğrudan görülür: $n \ne m$ için $\lVert e_n - e_m \rVert_p = 2^{1/p}$ olur, dolayısıyla bu birim vektörlerin yakınsak bir alt dizisi yoktur.

## Sayılabilir Hamel tabanı yoktur

Bir [[hamel-basis|Hamel tabanı]], her vektörü sonlu bir doğrusal bileşim olarak tek bir biçimde yazar. Sonsuz boyutlu bir Banach uzayında bir Hamel tabanı hiçbir zaman sayılabilir değildir (@exr:baire-hamel). İspat Baire kategori teoremini kullanır: $e_1, e_2, \ldots$ bir Hamel tabanı olsaydı uzay, $e_1, \dots, e_n$ vektörlerinin kapalı germelerinin sayılabilir birleşimi olurdu ve her germenin içi boştur. Bu yüzden Hamel tabanı $(e_n)$ olan $c_{00}$ uzayının tam bir normu yoktur ve bir Banach uzayının işe yarar tabanları başka türdendir (@sec:bsp-bases).

::: check chk:bsp-finite-dim
1. $\mathbb{R}^n$ üzerinde $a \lVert x \rVert_2 \le \lVert x \rVert_1 \le b \lVert x \rVert_2$ eşitsizliğini sağlayan en iyi $a$, $b$ sabitlerini bulun.
2. $\lVert \cdot \rVert_1$ normlu düzlemde, $(1, 1)$ noktasının $(2, 1)$ noktasından geçen $M$ doğrusuna uzaklığını bulun.
3. $c_{00}$ uzayının tam bir normu olmadığını gösteren ispat, $\ell^2$ için neden çalışmaz?
:::
