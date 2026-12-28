---
title: İnterpolasyon problemi
source: content/C1-numerical-analysis/03-interpolation/01-itp-problem.md
source_hash: "5bc4143d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir tablo $\sin x$ değerlerini $x = 0, 0.5, 1, 1.5$ için veriyor ve biz $\sin 0.7$ değerini istiyoruz. Dört noktadan geçen kübik polinom $0.64329$ verir, oysa $\sin 0.7 = 0.64422$'dir. Bu tür tablolar interpolasyonun ilk kullanımıydı. Bugün interpolasyon, kuadratürün (Bölüm 6), diferansiyel denklemler için yöntemlerin (Bölüm 11) ve fonksiyonların bilgisayarda gösteriminin temelidir.

## Vandermonde sistemi

$x_0, \dots, x_n$ birbirinden farklı gerçek sayılar olsun, bunlara düğümler diyoruz, ve $f_0, \dots, f_n$ de değerler olsun. Derecesi en çok $n$ olan ve şu koşulu sağlayan bir $p$ polinomu arıyoruz:
$$ p(x_i) = f_i \qquad (i = 0, \dots, n) . $$ {#eq:itp-problem}
S17'ye göre bu interpolasyon polinomu vardır ve tektir (@thm:rft-interpolation). Derecesi en çok $n$ olan polinomlar için $\mathcal{P}_n$ yazın. $p(x) = a_0 + a_1 x + \dots + a_n x^n$ için @eq:itp-problem koşulları, katsayılar için bir doğrusal denklem sistemidir.

::: definition def:itp-vandermonde (Vandermonde matrisi)
$x_0, \dots, x_n$ düğümlerinin **Vandermonde matrisi** (Vandermonde matrix), $V_{ij} = x_i^{j}$, $i, j = 0, \dots, n$ elemanlarıyla tanımlanan $(n + 1) \times (n + 1)$ boyutlu $V$ matrisidir:
$$ V = \begin{pmatrix} 1 & x_0 & x_0^2 & \cdots & x_0^n \\ \vdots & \vdots & \vdots & & \vdots \\ 1 & x_n & x_n^2 & \cdots & x_n^n \end{pmatrix} , \qquad V \mathbf{a} = \mathbf{f} . $$ {#eq:itp-vandermonde}
:::

::: lean def:itp-vandermonde
:::

::: proposition prop:itp-vandermonde-det (Vandermonde determinantı)
$$ \det V = \prod_{0 \le i < j \le n} (x_j - x_i) . $$
Demek ki $V$ ancak ve ancak düğümler birbirinden farklıysa tersinirdir ve o zaman @eq:itp-problem sisteminin $\mathcal{P}_n$ içinde tek bir çözümü vardır.
:::

::: proof
$n$ üzerinden tümevarımla ilerleriz; $n = 0$ için iki taraf da $1$'dir. Son satırda $x_n$ yerine bir $t$ değişkeni yazın. Bu satır boyunca açılım, $D(t) = \det V$ ifadesinin $t$ cinsinden derecesi en çok $n$ olan bir polinom olduğunu ve $t^n$ katsayısının $x_0, \dots, x_{n - 1}$ düğümlerinin Vandermonde determinantı olduğunu gösterir. $t = x_i$, $i < n$ için iki satır eşittir, dolayısıyla $D(x_i) = 0$ olur. Buradan $D(t) = c \prod_{i < n} (t - x_i)$ bulunur; $c$ burada $t^n$ katsayısıdır ve tümevarım hipotezi $c = \prod_{0 \le i < j \le n - 1} (x_j - x_i)$ verir. $t = x_n$ koyun.
:::

::: lean prop:itp-vandermonde-det
:::

::: example ex:itp-four-points (Vandermonde sisteminden bir kübik polinom)
$-1, 0, 1, 2$ düğümleri ve $2, 1, 2, 7$ değerleri için sistem şudur:
$$ \begin{pmatrix} 1 & -1 & 1 & -1 \\ 1 & 0 & 0 & 0 \\ 1 & 1 & 1 & 1 \\ 1 & 2 & 4 & 8 \end{pmatrix} \mathbf{a} = \begin{pmatrix} 2 \\ 1 \\ 2 \\ 7 \end{pmatrix} . $$
İkinci satır $a_0 = 1$ verir. Birinci ve üçüncü satır $a_2 = 1$ ve $a_1 + a_3 = 0$ verir, sonuncu satır ise $2 a_1 + 8 a_3 = 2$ verir. Böylece $a_3 = 1/3$, $a_1 = -1/3$ ve $p(x) = 1 - x/3 + x^2 + x^3/3$ olur. Determinant $1 \cdot 2 \cdot 3 \cdot 1 \cdot 2 \cdot 1 = 12$'dir.
:::

Bir karşı örnek: beş veri noktası ve bir kübik polinom olduğunda @eq:itp-vandermonde sisteminin beş satırı ve dört sütunu vardır. Genel olarak çözümü yoktur ve en küçük kareler anlamındaki en iyi uyum (A1) noktalardan geçmez. İnterpolasyon, koşul sayısı kadar katsayı ister.

## Lagrange tabanı

A2'deki [[lagrange-basis|Lagrange tabanı]], @eq:itp-problem problemini bir sistem çözmeden çözer. $x_0, \dots, x_n$ düğümleri için $\ell_j$ şöyle tanımlansın:
$$ \ell_j(x) = \prod_{k \ne j} \frac{x - x_k}{x_j - x_k} \qquad (j = 0, \dots, n) . $$ {#eq:itp-lagrange}
O zaman $i = j$ ise $\ell_j(x_i) = 1$, aksi hâlde $0$ olur, dolayısıyla
$$ p(x) = \sum_{j = 0}^{n} f_j \, \ell_j(x) $$ {#eq:itp-lagrange-form}
problemi çözer. Bu tabanda @eq:itp-problem koşullarının matrisi birim matristir. @fig:itp-lagrange-basis içindeki resim, $0, 1, \dots, 5$ düğümlerinin altı taban polinomunu gösterir.

::: figure fig:itp-lagrange-basis {fig=c1-itp-lagrange-basis width=0.9}
$0, 1, \dots, 5$ düğümlerinin $\ell_0, \dots, \ell_5$ Lagrange taban polinomları; $\ell_2$ vurgu renginde çizilmiştir. Her biri kendi düğümünde $1$, diğerlerinde $0$ değerini alır. Aralığın uçlarına yakın yerlerde $-0.86$ ile $1.26$ arasında salınırlar; @sec:itp-runge bu salınımı ölçer.
:::

@eq:itp-lagrange-form formülü $f = 1$ için uygulanınca her $x$ için $\sum_j \ell_j(x) = 1$ verir, çünkü $1$ sabiti kendi interpolasyon polinomudur. @sec:itp-barycentric bu özdeşliği kullanır.

## Tek terimli taban kötü koşulludur

Teklik, üç yolun tek bir polinomu tarif ettiğini söyler. Ama bilgisayarda bu yollar eşit değildir. @eq:itp-vandermonde matrisinin $x^{j}$ sütunları, $j$ büyüdükçe $[0, 1]$ üzerinde giderek birbirine benzer, bu yüzden matris tekil bir matrise yakındır. @fig:itp-vandermonde içindeki resim, $n$ ile geometrik olarak büyüyen $\kappa_2(V)$ koşul sayısını gösterir.

::: figure fig:itp-vandermonde {fig=c1-itp-vandermonde width=0.9}
Vandermonde matrisinin $\kappa_2(V)$ koşul sayısının $n$'ye göre değişimi, 10'un kuvvetleriyle ölçeklenmiş eksende: $[0, 1]$ aralığının ve $[-1, 1]$ aralığının (kesikli) $n + 1$ eşit aralıklı düğümü için ve @sec:itp-runge içindeki Chebyshev noktaları (vurgulu) için. Her eğri geometrik olarak büyür. $[0, 1]$ eğrisi $n = 17$ için $10^{14}$'ü geçer.
:::

A1'e göre, $V \mathbf{a} = \mathbf{f}$ sisteminin geriye doğru kararlı bir çözücüsü $\mathbf{a}$ içinde yaklaşık $\log_{10} \kappa_2(V)$ basamak kaybeder. $u = 2^{-53}$ (Bölüm 1) ve $[0, 1]$ içinde 20 eşit aralıklı düğüm olduğunda hiçbir şey kalmaz. İnterpolasyonun kendisi kötü koşullu değildir: @sec:itp-runge, iyi noktalarda $p$'nin değerlerinin veriye iyi bağlı olduğunu gösterir. Kusur tabandadır.

::: pitfall pit:itp-monomial
Bir interpolasyon polinomunu, Vandermonde sistemini çözüp sonra $\sum a_j x^{j}$ ifadesini hesaplayarak bulmayın. Sonraki iki kısımdaki barisentrik formülü ya da Newton biçimini kullanın.
:::

::: check chk:itp-problem
1. $0, 1, 3$ düğümleri için $\det V$ değerini hesaplayın.
2. $0, 1, 3$ düğümleri için $\ell_1$ polinomunu yazın ve $\ell_1(0) = \ell_1(3) = 0$ olduğunu kontrol edin.
3. Derecesi en çok $n$ olan interpolasyon polinomu, $q \in \mathcal{P}_n$ polinomunun grafiğinin $n + 1$ noktasından geçtiğinde neden $q$'ya eşittir?
:::
