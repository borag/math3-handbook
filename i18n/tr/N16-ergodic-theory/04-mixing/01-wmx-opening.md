---
title: "Kahvedeki süt"
source: content/N16-ergodic-theory/04-mixing/01-wmx-opening.md
source_hash: "ce568d04"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A$, sütün başlangıçta bulunduğu küme ve $B$, sabit bir yerdeki bir kaşık dolusu olsun. $A$'nın $n$ anında $B$'de olan noktaları $A \cap T^{-n}B$ kümesini oluşturur. Bu kümenin kaşık dolusundaki oranı $\mu(A)$ ise, yani $\mu(A \cap T^{-n}B) \approx \mu(A)\mu(B)$ ise süt iyi karışmıştır. Sol tarafı simidin iki dönüşümü için $A = B = [0, \frac12) \times [0, 1)$ ile hesaplarız, dolayısıyla hedef $\frac14$'tür.

::: example ex:wmx-translation (Bir öteleme bir kümeyi dolaştırır)
$R(x, y) = (x + \alpha, y + \beta)$, $\mathbb{T}^2$'nin bir ötelemesi olsun. $R^{-n}A$ kümesi, birinci koordinatta $-n\alpha$ kadar taşınmış $A$'dır. $\lVert t \rVert_{\mathbb{Z}}$, $t$'nin en yakın tam sayıya uzaklığı olsun. Birbirine göre $t$ kadar döndürülmüş iki yarım çember $\frac12 - \lVert t \rVert_{\mathbb{Z}}$ uzunluğunda örtüşür, dolayısıyla
$$ m(A \cap R^{-n}A) = \tfrac12 - \lVert n\alpha \rVert_{\mathbb{Z}} . $$ {#eq:wmx-translation}
İrrasyonel $\alpha$ için $n\alpha \bmod 1$ sayıları $[0, 1)$ içinde yoğundur (@thm:orb-irrational-rotation). Demek ki örtüşme tekrar tekrar $\frac12$'ye ve $0$'a yaklaşır ve limiti yoktur.
:::

::: example ex:wmx-cat (Kedi dönüşümü bir kümeyi yayar)
$T$, satırları $(2, 1)$ ve $(1, 1)$ olan $M$ matrisli kedi dönüşümü olsun. Şunu ileri sürüyoruz:
$$ m(A \cap T^{-n}A) = \tfrac14 \qquad \text{şu değerlerin her biri için: } n \ge 1 . $$ {#eq:wmx-cat}
$1_A$ fonksiyonu $y$'ye bağlı değildir. Demek ki Fourier serisinde yalnızca $l \in \mathbb{Z}$ olmak üzere $e_{(l, 0)}$ dalgaları vardır ve $e_{(0, 0)}$'ın katsayısı $\frac12$'dir. $M$ simetrik olduğundan, @eq:mps-wave-toral gereğince $1_A \circ T^n$ fonksiyonunda yalnızca $k = M^n (l, 0)$ olan $e_k$ dalgaları vardır. $F_0 = 0, F_1 = 1, F_2 = 1, \dots$ Fibonacci sayıları olsun. Tümevarım, $M^n$'nin satırlarının $(F_{2n+1}, F_{2n})$ ve $(F_{2n}, F_{2n-1})$ olduğunu verir, dolayısıyla $M^n (l, 0) = (l F_{2n+1}, l F_{2n})$ olur. $n \ge 1$ ve $l \ne 0$ için ikinci koordinat $0$ değildir. Demek ki $1_A$ ile $1_A \circ T^n$'nin yalnızca sabit dalgası ortaktır ve @thm:hilb-parseval gereğince çarpımlarının integrali $\frac12 \cdot \frac12$'dir.
:::

Bir disk gibi başka kümeler için örtüşme tam değildir, ama ölçülerin çarpımına yakınsar (@sec:wmx-mixing).

$1, \alpha, \beta$'nın $\mathbb{Q}$ üzerinde doğrusal bağımsız olduğunu varsayalım. O zaman $R$ ötelemesi, çember için kullanılan akıl yürütmeyle ergodiktir: $e_k \circ R = e^{2 \pi i (k_1 \alpha + k_2 \beta)} e_k$'dir ve çarpan yalnızca $k = 0$ için $1$'dir. @sec:wmx-averages kısmında ispatladığımız gibi kedi dönüşümü de ergodiktir. Demek ki ergodiklik, fincanı karıştırmakla çevirmek arasındaki farkı görmez.

@fig:wmx-correlations üç sistem için örtüşmeyi gösterir. Birincisi hiçbir zaman oturmaz, ikincisi hızla yakınsar. @sec:wmx-chacon kısmından gelen üçüncüsü zamanın çoğunda çarpıma yakındır ve sonsuza dek, seyrek anlarda ondan uzaktır.

::: figure fig:wmx-correlations {fig=n16-wmx-correlations width=0.95}
$n$'ye karşı $A \cap T^{-n}A$'nın ölçüsü. Solda: çemberin bir dönmesi ve $A = [0, \frac12)$. Ortada: @ex:mps-markov örneğindeki Markov kaydırması ve $A = [0]$. Sağda: Chacon dönüşümü ve ölçüsü $\frac23$ olan bir $A$ kümesi. Kesikli çizgi $\mu(A)^2$'dir.
:::

::: check chk:wmx-opening
1. $A = [0, \frac12)$, $\alpha = \frac13$ ve $n = 1, 2, 3$ için $m(A \cap R_\alpha^{-n}A)$'yı hesaplayın.
2. $T$ kedi dönüşümü ve $B = [0, 1) \times [0, \frac12)$ olsun. $A$ yukarıdaki gibi olmak üzere, her $n \ge 0$ için $m(A \cap T^{-n}B)$'yi bulun.
:::
