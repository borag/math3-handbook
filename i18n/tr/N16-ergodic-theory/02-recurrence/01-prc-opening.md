---
title: "Geri gelen resim"
source: content/N16-ergodic-theory/02-recurrence/01-prc-opening.md
source_hash: "eab40902"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Piksellerin bir permütasyonu

Kedi dönüşümü, $\mathbb{T}^2$ simidinin $T(x, y) = (2x + y, \, x + y)$ dönüşümüdür (@def:sst-cat-map). $A = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$ matrisinin determinantı $1$'dir, dolayısıyla tersinin elemanları da tam sayıdır. Bu yüzden $T$, piksellerimiz olan $(i/N, j/N)$ noktalarını permüte eder.

Sonlu bir kümenin bir permütasyonunun bir kuvveti birim dönüşümdür. Demek ki her resim geri gelir; en geç, $N$ modülünde $A^t \equiv I$ olan en küçük $t \ge 1$'den sonra. Bu, kedi dönüşümünün ızgara üzerindeki periyodudur ve N10 onu hesaplar (@alg:sst-cat-period). $N = 124$ için $15$, $N = 128$ için $96$ ve $N = 150$ için $300$'dür. @fig:prc-periods içinde hiçbir periyot $3N$'nin üstünde değildir ve periyot yalnızca $N = 10$, $50$ ve $250$ için $3N$'dir.

::: figure fig:prc-periods {fig=n16-prc-periods width=0.95}
$N \le 300$ için kedi dönüşümünün $N \times N$ piksellik ızgara üzerindeki periyodu. Kesikli doğru $3N$'dir.
:::

## Simit üzerinde hiçbir resim geri gelmez

Şimdi resim, simidin kendisi üzerinde, $m$ Lebesgue ölçüsü için $0 < m(E) < 1$ olan bir $E$ kümesi olsun. Bölüm 4, $m(E \cap T^{-n}E)$'nin $m(E)^2$'ye yakınsadığını ve $n \ge 1$ olan hiçbir $T^n$'nin, sıfır ölçülü bir küme farkıyla bile, $E$'yi korumadığını ispatlar.

Bir nokta geri gelir mi? Koordinatları rasyonel olan noktalar gelir, çünkü bir ızgara üzerindedirler. Bunlar bütün periyodik noktalardır (@prop:sst-cat-periodic) ve sıfır ölçülü bir küme oluştururlar.

Geriye, başlangıcın *yakınına* bir dönüş kalır. Bir piksel küçük bir $S$ karesidir. $x \in S$ için $T^n x \in S$ olan bir $n \ge 1$ var mıdır? Sonraki kısım, sonlu bir ölçüyü koruyan bütün dönüşümler için, hemen hemen her $x$ için evet der, hem de sonsuz kez. Sonra bir dönüşün ortalama ne kadar sürdüğünü, $S$'nin bazı noktalarının ne kadar erken geri geldiğini ve bir noktanın $n, 2n, \dots, kn$ anlarının hepsinde birden başlangıcının yakınında olup olamayacağını sorarız.

::: check chk:prc-opening
1. Kedi dönüşümünün $N = 2$ olan ızgara üzerindeki periyodunu elle bulun.
2. $N = 150$ olan bir resim neden $300$'den az adımda geri dönebilir?
:::
