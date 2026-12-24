---
title: Alıştırmalar
source: content/G17-geometric-group-theory/03-growth/exercises.md
source_hash: "00085049"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:grow-line-dihedral {level=1}
$b(n)$'yi $S = \{ \pm 1 \}$ ile $\mathbb{Z}$ için ve mertebesi $2$ olan iki üreteciyle $\mathbb{Z}/2 * \mathbb{Z}/2$ serbest çarpımı için bulun.
:::

::: exercise exr:grow-free-times-z {level=1}
$x^{\pm 1}, y^{\pm 1}, z^{\pm 1}$ üreteçleriyle $F_2 \times \mathbb{Z}$ için $b(n)$'yi ve büyüme hızını hesaplayın.
:::

::: exercise exr:grow-short-ball {level=1}
Bir $n \geq 1$ için $b(n) \leq n$ olan sonlu üreteçli bir grubun sonlu olduğunu gösterin.
:::

::: exercise exr:grow-harmonic-line {level=1}
$\mathbb{Z}$ üzerindeki bütün harmonik fonksiyonları $S = \{ \pm 1 \}$ için ve $S = \{ \pm 1, \pm 2 \}$ için bulun. Bunların hangileri Lipschitz fonksiyonudur?
:::

::: exercise exr:grow-z3-spheres {level=2}
Yarıçapı $n \geq 1$ olan kürenin $\mathbb{Z}^3$ içinde $4n^2 + 2$ elemanı olduğunu ve $b(n) = \frac13 (2n + 1)(2n^2 + 2n + 3)$ olduğunu gösterin.
:::

::: exercise exr:grow-free-subgroup {level=2}
$x, y \in G$ öyle olsun ki $x$ ve $y$ ile ters kullanılmadan yazılan iki farklı kelime her zaman farklı elemanları adlandırsın. $G$'nin üstel büyümeli olduğunu gösterin ve $\omega$ için bir alt sınır verin. Rankı $2$ olan serbest bir alt grubu bulunan sonlu üreteçli bir grubun üstel büyümeli olduğunu gösterin.
:::

::: exercise exr:grow-bs {level=2}
Uzunluğu en çok $2n + 2$ olan $2^{n+1}$ farklı elemanı $BS(1, 2)$ içinde bulun. @prop:wmet-bs-normal içindeki dönüşümleri kullanın.
:::

::: exercise exr:grow-bounded-harmonic {level=2}
$\mathbb{Z}^2$ üzerinde sınırlı bir harmonik $f$ fonksiyonunun sabit olduğunu gösterin. $s \in S$'yi sabit tutalım ve $M$, $f(x + s) - f(x)$ farkının en küçük üst sınırı olsun. $f$'nin ötelemelerinin, bu en küçük üst sınırın bir değer olarak alındığı bir limitini alın.
:::

::: exercise exr:grow-one-sequence {level=3}
$G$ sonlu üreteçli olsun ve sonsuz sayıda $n$ için $b(n) \leq Cn^d$ olsun. $G$'nin sanal nilpotent olduğunu gösterin. @thm:grow-gromov için verilen ispatı baştan sona izleyin ve hangi adımların değiştiğini söyleyin.
:::

::: exercise exr:grow-square-root {level=3}
$\sigma$, bir kelimenin $a, b, c, d$ harflerinin yerine $aca, d, b, c$ koysun. $\sigma(w)$'nin ikinci parçasının $w$ olduğunu ve birinci parçasının $8$ elemanlı bir grupta bulunduğunu gösterin. Buradan $\mathfrak{G}$ için $b(n)^2 \leq 64 \, b(4n + 4)$ olduğu ve bir $c > 0$ ile bütün büyük $n$ için $b(n) \geq 2^{c\sqrt n}$ olduğu sonucunu çıkarın.
:::

::: exercise exr:grow-abac {level=3}
$abac$, $abad$ ve $acad$ elemanlarının $\mathfrak{G}$ içindeki mertebelerini iki parçalarından bulun.
:::

::: exercise exr:grow-linear {level=4 source=wilkievandendries1984}
$G$ sonsuz olsun ve bir $n \geq 8C^2$ için $b(n) \leq Cn$ olsun; burada $C \geq 1$. $G$'nin, indeksi en çok $4C^2$ olan sonsuz devirli bir alt grubu olduğunu analiz kullanmadan gösterin. Önce sonlu parçaları en kısa kelimeler olan ve belli bir $k$ uzunluğundaki parçalarının sayısı en çok $k$ olan sonsuz bir kelime bulun.
:::

::: exercise exr:grow-harmonic-dimension {level=2 compute=true}
$\mathcal{H}_n$, $B(n)$ üzerindeki fonksiyonlardan $B(n - 1)$'in noktalarında harmonik olanların, sabitler farkıyla, uzayı olsun. $E_n(f)$, $|f(xs) - f(x)|^2$ değerlerinin $B(n)$'nin ayrıtları üzerinden toplamının $b(n)$'ye bölümü olsun. $\sum_{|x| \leq 2} (f(x) - f(1))^2$ toplamı, $E_n(f) = 1$ ise ne kadar büyük olabilir? Özdeğerleri bu soruyu cevaplayan simetrik matrisi bulun ve bu özdeğerleri $\mathbb{Z}^2$ ve $H(\mathbb{Z})$ için $n = 3, 5, 9$ ile hesaplayın. Bunlar harmonik Lipschitz fonksiyonları hakkında ne söylüyor?
:::

::: exercise exr:grow-lean-submultiplicative {level=2 lean=true}
Lean'de ispatlayın: $b \colon \mathbb{N} \to \mathbb{N}$ fonksiyonu $b(0) = 1$, $b(1) = 2k + 1$ ve bütün $m, n$ için $b(m + n) \leq b(m) \, b(n)$ koşullarını sağlıyorsa, bütün $n$ için $b(n) \leq (2k + 1)^n$ olur.
:::

## Konuşalım

1. Bir matrisin üç serbest elemanı olduğu hâlde Heisenberg grubundaki bir yuvarın neden yaklaşık $n^4$ elemanı olduğunu bir arkadaşınıza açıklayın. Hangi yol, köşedeki elemanı az adımla çok değiştirir?
2. Küçük bir proje: $a, b, c, d$ harfleriyle yazılan, uzunluğu $10$ olan beş kelime seçin. Her birinin $\mathfrak{G}$ içindeki mertebesini parçaları kullanarak elle bulun ve $d$ harfini içeren kelimeler ile içermeyen kelimeler için gereken işi karşılaştırın.
