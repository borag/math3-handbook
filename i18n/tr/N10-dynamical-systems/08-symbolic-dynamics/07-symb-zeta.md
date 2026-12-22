---
title: Zeta fonksiyonu
source: content/N10-dynamical-systems/08-symbolic-dynamics/07-symb-zeta.md
source_hash: "1f77bac2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f^n(x) = x$ koşulunu sağlayan noktaların sayıları olan $N_n$ bir dizi oluşturur: her $n$ için bir sayı. Artin ve Mazur bu diziyi, Riemann'ın zeta fonksiyonunun asalları bir araya getirmesi gibi, tek bir kuvvet serisinde bir araya getirdi. Sonlu tipte bir alt kaydırma için bu seri bir polinomun tersidir, bu yüzden sonlu sayıda sayı bütün sayımları belirler.

## Bir dönüşümün zeta fonksiyonu

::: definition def:symb-zeta (Zeta fonksiyonu)
$f$, her $n \ge 1$ için $f^n(x) = x$ koşulunu sağlayan $x$ noktaları sonlu sayıda olan bir dönüşüm olsun ve bu noktaların sayısı $N_n$ olsun. $f$ dönüşümünün **Artin-Mazur zeta fonksiyonu** (Artin-Mazur zeta function) şu kuvvet serisidir:
$$ \zeta_f(t) = \exp \Big( \sum_{n = 1}^{\infty} \frac{N_n}{n}\, t^n \Big) . $$ {#eq:symb-zeta}
:::

Bu seri $t$ cinsinden bir formal kuvvet serisidir ve $N_n$ en çok üstel hızla büyüyorsa $0$ yakınında yakınsar. $N$ sembollü tam kaydırma için @thm:symb-shift gereğince $N_n = N^n$ olur, dolayısıyla şu bulunur:
$$ \zeta(t) = \exp \Big( \sum_{n \ge 1} \frac{(Nt)^n}{n} \Big) = \exp\big( -\log(1 - Nt) \big) = \frac{1}{1 - Nt} \qquad \Big( |t| < \frac1N \Big) . $$
Aynı hesabı noktalar yerine yörüngelerle yaparsak bir çarpım elde ederiz. $O_d$, asal periyodu $d$ olan periyodik yörüngelerin sayısı olsun. $f^n(x) = x$ olan bir noktanın asal periyodu $d$, @lem:orb-prime-period gereğince $n$'yi böler. Bu yüzden $N_n = \sum_{d \mid n} d\, O_d$ olur. Bu, yörüngelerle sayılmış @eq:orb-divisor-sum eşitliğidir. Bu durumda şu olur:
$$ \sum_{n \ge 1} \frac{N_n}{n} t^n = \sum_{d \ge 1} O_d \sum_{k \ge 1} \frac{d\, t^{dk}}{dk} = - \sum_{d \ge 1} O_d \log(1 - t^d) , $$
dolayısıyla şu bulunur:
$$ \zeta_f(t) = \prod_{\gamma} \frac{1}{1 - t^{|\gamma|}} , $$ {#eq:symb-euler}
burada çarpım $f$'nin $\gamma$ periyodik yörüngeleri üzerinden alınır ve $|\gamma|$, $\gamma$ yörüngesinin nokta sayısıdır. Bu, Riemann zeta fonksiyonunun asallar üzerindeki Euler çarpımının benzeridir; asalların yerinde periyodik yörüngeler vardır.

## Sonlu tipte alt kaydırmalar

::: theorem thm:symb-zeta (Bowen ve Lanford)
$A$, $0$ ve $1$'lerden oluşan bir matris olsun ve özdeğerlerinin mutlak değerlerinin en büyüğü $\lambda$ olsun. $\Sigma_A$ kaydırmasının zeta fonksiyonu, $|t| < 1/\lambda$ için ve formal kuvvet serisi olarak şudur:
$$ \zeta(t) = \frac{1}{\det(I - tA)} $$ {#eq:symb-zeta-det}
Özel olarak bu fonksiyon, derecesi en çok $N$ olan bir polinomun tersidir.
:::

::: proof
$\lambda_1, \ldots, \lambda_N$, $A$'nın katlılıklarıyla birlikte karmaşık özdeğerleri olsun. $A^n$'nin özdeğerleri $\lambda_k^n$ sayıları olduğundan $\operatorname{tr} A^n = \sum_k \lambda_k^n$ olur ve $\det(I - tA) = \prod_k (1 - \lambda_k t)$ yazılır. @thm:symb-trace gereğince $|t| < 1/\lambda$ için şu olur:
$$ \sum_{n \ge 1} \frac{\operatorname{tr} A^n}{n} t^n = \sum_{k = 1}^{N} \sum_{n \ge 1} \frac{(\lambda_k t)^n}{n} = - \sum_{k = 1}^{N} \log(1 - \lambda_k t) , $$
burada $|\lambda_k t| < 1$ olduğundan logaritmanın esas dalı alınmıştır. Üstelini almak $\prod_k (1 - \lambda_k t)^{-1} = 1/\det(I - tA)$ verir. $0$ çevresindeki bir diskte eşit olan iki kuvvet serisinin katsayıları aynıdır, bu yüzden özdeşlik formal seriler için de geçerlidir.
:::

Altın oran kaydırması için $\det(I - tA) = 1 - t - t^2$ olur, dolayısıyla şu bulunur:
$$ \zeta(t) = \frac{1}{1 - t - t^2} = 1 + t + 2t^2 + 3t^3 + 5t^4 + 8t^5 + \cdots , $$
burada katsayılar Fibonacci sayılarıdır. @eq:symb-euler gereğince bu katsayılar, $n$'yi periyodik yörüngelerin uzunluklarının tekrarlı bir toplamı olarak yazma yollarını da sayar. Altın oran kaydırmasının uzunluğu $1$ olan bir, uzunluğu $2$ olan bir ve uzunluğu $3$ olan bir yörüngesi vardır ve $3 = 1 + 1 + 1 = 1 + 2 = 3$ olduğundan üç yol bulunur. @eq:symb-matrix-b içindeki $B$ matrisi için $\det(I - tB) = 1 - t - t^3$ olur ve $1/(1 - t - t^3)$ ifadesinin katsayıları $1, 1, 1, 2, 3, 4, 6, 9, \ldots$ sayılarıdır. @fig:symb-zeta içindeki resim sayımları izlerle karşılaştırır.

::: figure fig:symb-zeta {fig=n10-symb-zeta panels=1 width=0.8}
@eq:symb-matrix-b içindeki $B$ matrisinin kaydırmasında $\sigma^n(s) = s$ koşulunu sağlayan noktaların $N_n$ sayıları, $n = 1, \ldots, 12$ için. Çubuklar $\operatorname{tr} B^n = 1, 1, 4, 5, 6, 10, 15, 21, 31, 46, 67, 98$ değerleridir. İçi boş noktalar, $3^n$ kelimenin hepsinin taranmasıyla bulunan sayımlardır. Bunlar $N_n = N_{n-1} + N_{n-3}$ eşitliğini sağlar ve kesin aritmetikle $t^{12}$'ye kadar $\exp(\sum N_n t^n/n) = 1/(1 - t - t^3)$ olur. Kesikli eğri, $\lambda = 1.4656$ için $\lambda^n$ eğrisidir.
:::

Teorem, $N_n$ sayılarını $\det(I - tA)$'nın $N$ katsayısından logaritmik türev yoluyla verir: $\sum_{n \ge 1} N_n t^{n-1} = -\frac{d}{dt} \log \det(I - tA)$. `shift` paketinin `Zeta` fonksiyonu ters yönde çalışır. $\det(I - tA)$'nın katsayılarını ilk $N$ izden Newton özdeşlikleriyle bulur ve polinomu bir kuvvet serisi olarak tersine çevirir.

Bir Markov bölüntüsü için alt kaydırmanın zeta fonksiyonu ile dönüşümün zeta fonksiyonu, kodlamanın birebir olmadığı küçük kümede birbirinden farklıdır. @eq:symb-tent-matrix bölüntüsüyle çadır dönüşümü için $\det(I - tM) = (1 - 2t)(1 + t)$ olur, oysa çadır dönüşümünün kendisinde $N_n = 2^n$ ve $\zeta_T(t) = 1/(1 - 2t)$ bulunur. $1/(1 + t)$ çarpanı, $\frac23$ sabit noktasının katkısıdır. Bu nokta, uzunluğu $1$ olan bir yörünge yerine uzunluğu $2$ olan $\{ \overline{23}, \overline{32} \}$ yörüngesiyle kodlanır. @eq:symb-euler gereğince bu, $1/(1 - t)$ çarpanını $1/(1 - t^2)$ ile değiştirir ve $(1 - t)/(1 - t^2) = 1/(1 + t)$ olur.

::: check chk:symb-zeta
1. $A = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ olan $\Sigma_A$ kaydırmasının zeta fonksiyonunu tanımdan ve @eq:symb-zeta-det eşitliğinden bulun.
2. Bir dönüşümün zeta fonksiyonu $\zeta_f(t) = 1/(1 - 3t)$ ise asal periyodu $2$ olan kaç noktası vardır?
3. $1/(1 - t - t^3)$ ifadesinin ilk üç katsayısını ve @eq:symb-euler eşitliğinin bunlar için kullandığı, $B$ kaydırmasının yörüngelerini bulun.
:::
