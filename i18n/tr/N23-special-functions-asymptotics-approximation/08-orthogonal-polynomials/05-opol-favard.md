---
title: İndirgeme bağıntısından ölçüye dönüş
source: content/N23-special-functions-asymptotics-approximation/08-orthogonal-polynomials/05-opol-favard.md
source_hash: "c1932c81"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir ölçü $a_n > 0$ ve $b_n \in \mathbb{R}$ olan iki dizi verir. Şimdi öteki yönde gidiyoruz. Böyle herhangi iki dizi seçer ve bir ölçü ararız. Onun nasıl bulunacağını Gauss kuralları gösterir. $N$ düğümlü kural yalnızca $J_N$ matrisinden gelir ve kendisi de $N$ nokta kütlesi olan bir ölçüdür. $N \to \infty$ yaparsak nokta kütlelerinin aradığımız ölçüye yaklaşması beklenir. Bu limit için bir kompaktlık lemması gerekir.

## Bir seçme lemması

::: lemma lem:opol-selection (Seçme) {lean="none: we found no selection theorem for monotone functions in Mathlib"}
$C \ge 0$ olsun ve $F_1, F_2, \dots$, $\mathbb{R}$'den $[-C, C]$'ye azalmayan fonksiyonlar olsun. O zaman bir alt dizi $\mathbb{R}$'nin her noktasında yakınsar. Limit, $\mathbb{R}$'den $[-C, C]$'ye azalmayan bir fonksiyondur.
:::

::: proof
Son cümle her limit için açıktır. @prop:asc-diagonal gereğince bütün rasyonel noktalarda yakınsayan bir alt dizi vardır. Ona yine $(F_k)$, limitine $G \colon \mathbb{Q} \to [-C, C]$ deriz. Gerçek $x$ için şöyle olsun:
$$ H(x) = \sup \{ G(q) : q \in \mathbb{Q}, \; q < x \} . $$
$H$ fonksiyonu azalmayandır.

*Süreklilik noktaları.* $H$, $x$'te sürekli ve $\varepsilon > 0$ olsun. $H(x - \delta) \ge H(x) - \varepsilon$ ve $H(x + \delta) \le H(x) + \varepsilon$ olan bir $\delta > 0$ vardır. $q \in (x - \delta, x)$ ve $r \in (x, x + \delta)$ rasyonel sayılarını seçeriz. O zaman $G(q) \ge H(x - \delta) \ge H(x) - \varepsilon$ ve $G(r) \le H(x + \delta) \le H(x) + \varepsilon$'dur. $F_k(q) \le F_k(x) \le F_k(r)$'den, $(F_k(x))$ dizisinin bütün yığılma noktalarının $[H(x) - \varepsilon, H(x) + \varepsilon]$ içinde olduğunu görürüz. Demek ki $F_k(x) \to H(x)$'tir.

*Öteki noktalar.* Monoton bir fonksiyonun en çok sayılabilir çoklukta süreksizlik noktası vardır (@prop:monotone-discontinuities-countable). @prop:asc-diagonal önermesini yeniden, $(F_k)$'ye ve noktaların bu sayılabilir kümesine uygularız. Yeni alt dizi bu noktalarda da yakınsar.
:::

Fonksiyonlar yalnızca $[0, \infty)$ üzerinde verilmişse her birini $F_n(0)$ sabitiyle sola genişletiriz. Demek ki lemma, $[0, \infty)$ üzerindeki azalmayan fonksiyonlar için de geçerlidir. Bölüm 10 onu bu biçimde kullanır.

## Favard teoremi

::: theorem thm:opol-favard (Favard) {lean="none: Mathlib has no orthogonal polynomials of a measure"}
$b_0, b_1, \dots$ gerçek, $a_1, a_2, \dots$ pozitif olsun. $p_{-1} = 0$, $p_0 = 1$ olsun ve $p_1, p_2, \dots$ şu polinomlar olsun:
$$ a_{n+1} \, p_{n+1}(x) = (x - b_n) \, p_n(x) - a_n \, p_{n-1}(x) \qquad (n \ge 0) . $$ {#eq:opol-favard}

1. @sec:opol-recurrence kısmındaki iki özelliği taşıyan ve $\mu(\mathbb{R}) = 1$ olan öyle bir $\mu$ ölçüsü vardır ki $p_0, p_1, \dots$ onun ortonormal polinomlarıdır.
2. Bütün $n$'ler için $a_n \le A$ ve $|b_n| \le B$ ise böyle yalnızca bir ölçü vardır. Desteği, $L = B + 2A$ ile $[-L, L]$'nin içindedir.
:::

Bu teoreme **Favard teoremi** (Favard's theorem) denir. İspat, sonlu sayıda noktası olan $\mu_N$ ölçülerini kurar. Sonra bunların bir limiti olduğunu ve hiçbir kütlenin ve hiçbir momentin kaybolmadığını gösterir.

::: proof
@eq:opol-favard gereğince $p_n$ polinomunun derecesi $n$, baş katsayısı $1/(a_1 \cdots a_n) > 0$'dır.

*$\mu_N$ ölçüleri.* $N \ge 1$ olsun ve $J = J_N$, @eq:opol-jacobi-matrix içindeki matris olsun. Bu matris gerçek ve simetriktir, dolayısıyla ortogonal bir $Q$ matrisi ve girdileri $t_1, \dots, t_N$ olan köşegen bir $\Lambda$ matrisiyle $J = Q \Lambda Q^T$'dir (@thm:spectral-real). $\mu_N$'nin $k = 1, \dots, N$ için $t_k$'deki kütlesi $Q_{1k}^2$ olsun; eşit noktalardaki kütleler toplanır. O zaman her $f$ polinomu için
$$ \int f \, d\mu_N = \sum_{k=1}^N Q_{1k}^2 \, f(t_k) = e_1^T \, f(J) \, e_1 . $$ {#eq:opol-spectral-measure}
Özel olarak $\mu_N(\mathbb{R}) = 1$'dir. $0 \le j \le N - 1$ için $p_j(J) \, e_1 = e_{j+1}$ olduğunu öne sürüyoruz. Bu, $j = 0$ için doğrudur. $j \le N - 2$'ye kadar doğruysa $J e_{j+1} = a_j e_j + b_j e_{j+1} + a_{j+1} e_{j+2}$'dir; $j = 0$ için ilk terim yoktur. @eq:opol-favard ile $a_{j+1} \, p_{j+1}(J) \, e_1 = J e_{j+1} - b_j e_{j+1} - a_j e_j = a_{j+1} e_{j+2}$ elde ederiz. Bu, iddiayı ispatlar. $p_i(J)$ simetrik olduğundan
$$ \int p_i \, p_j \, d\mu_N = (p_i(J) e_1)^T (p_j(J) e_1) = \begin{cases} 1 & \text{eğer } i = j , \\ 0 & \text{eğer } i \ne j , \end{cases} \qquad (0 \le i, j \le N - 1) . $$ {#eq:opol-orth-finite}

*Momentler.* $x^m = \sum_{j=0}^m c_{mj} \, p_j$ yazarız. $N \ge m + 1$ ise @eq:opol-orth-finite, $i = 0$ ile $\int x^m \, d\mu_N = c_{m0}$ verir. Bu sayı $N$'ye bağlı değildir. Ona $s_m$ deriz.

*Limit.* $F_N(x) = \mu_N((-\infty, x])$ olsun. @lem:opol-selection gereğince bir alt dizi her noktada, değerleri $[0, 1]$ içinde olan azalmayan bir $G$ fonksiyonuna yakınsar. Bundan sonra $N$ bu alt diziyi dolaşır. $F(x) = \lim_{y \to x+} G(y)$ fonksiyonu azalmayan ve sağdan süreklidir ve $G$'nin sürekli olduğu her noktada $F = G$'dir. $E$ bu noktaların kümesi olsun. $E$'nin tümleyeni sayılabilirdir. @thm:omeas-stieltjes gereğince $c < d$ için $\mu((c, d]) = F(d) - F(c)$ olan bir $\mu$ Borel ölçüsü vardır. Demek ki
$$ \mu_N((c, d]) \to \mu((c, d]) \qquad \text{burada } c < d \text{ ve ikisi de şu kümede: } E . $$ {#eq:opol-interval-limit}

*Kütle.* $R > 0$ ve $N \ge 3$ olsun. Markov eşitsizliği (@prop:lint-markov) gereğince $\mu_N(\{ |x| \ge R \}) \le s_2/R^2$'dir. Demek ki $\mu_N((-R, R]) \ge 1 - s_2/R^2$'dir. $\pm R \in E$ için limit $1 \ge \mu((-R, R]) \ge 1 - s_2/R^2$ verir. $R \to \infty$ iken $\mu(\mathbb{R}) = 1$ elde ederiz.

*Limitin momentleri.* $m \ge 0$'ı sabit tutalım. $R \ge 1$, $\pm R \in E$ ve $\varepsilon > 0$ olsun. $E$ içinde öyle $-R = t_0 < t_1 < \dots < t_l = R$ noktaları seçeriz ki $x^m$ her $(t_{i-1}, t_i]$ aralığında en çok $\varepsilon$ kadar değişsin. $g$, $(t_{i-1}, t_i]$ üzerindeki değeri $t_i^m$ olan basamak fonksiyonu olsun. @eq:opol-interval-limit gereğince $\int g \, d\mu_N \to \int g \, d\mu$'dür ve $g$, $(-R, R]$ üzerinde $x^m$'den en çok $\varepsilon$ kadar farklıdır. $\varepsilon$ keyfi olduğundan
$$ \int_{(-R, R]} x^m \, d\mu_N \to \int_{(-R, R]} x^m \, d\mu . $$ {#eq:opol-truncated}
$|x| \ge R \ge 1$ için $|x|^m \le x^{2m+2}/R$'dir. Demek ki $N \ge 2m + 3$ için soldaki integral $s_m$'den en çok $s_{2m+2}/R$ kadar farklıdır. Limitte
$$ \Big| \int_{(-R, R]} x^m \, d\mu - s_m \Big| \le \frac{s_{2m+2}}{R} . $$
Çift $m$ ve $R \to \infty$ için bu, $\int x^m \, d\mu = s_m < \infty$ olduğunu gösterir (@thm:mct-monotone). Demek ki bütün $m$'ler için $\int |x|^m \, d\mu < \infty$'dur ve o zaman $R \to \infty$, bütün $m$'ler için $\int x^m \, d\mu = s_m$ verir.

*1. maddenin sonu.* Her $p$ polinomu için, bütün büyük $N$'lerle $\int p \, d\mu = \int p \, d\mu_N$'dir. Demek ki @eq:opol-orth-finite gereğince $p_j$'ler $\mu$ için ortonormaldir. $\mu$'nün desteği sonsuzdur. Çünkü $M$ noktası olsaydı, onun üzerinde 0 olan $M$. dereceden bir $q \ne 0$ polinomu bulunurdu. $q = \sum c_j \, p_j$ ile $0 = \int q^2 \, d\mu = \sum c_j^2 > 0$ elde ederdik. Demek ki $\mu$ iki özelliği de taşır ve @thm:opol-recurrence gereğince $p_j$'ler onun ortonormal polinomlarıdır.

*Madde 2.* $\nu$, 1. maddedeki gibi herhangi bir ölçü olsun. $j \ge 1$ için $\int p_j \, d\nu = \int p_0 \, p_j \, d\nu = 0$ olduğundan, momentleri $s_m = c_{m0}$ sayılarıdır. @eq:opol-spectral-measure gereğince büyük $N$ için $s_m = e_1^T J_N^m e_1$'dir. $J_N$ matrisi, köşegen bir matris ile bir vektörün girdilerini kaydıran ve $a_n$ sayılarıyla çarpan iki matrisin toplamıdır. Demek ki her $v$ vektörü için $|J_N v| \le (B + A + A) |v|$'dir ve $|s_m| \le L^m$'dir. $r > L$ olsun. O zaman bütün $k$'ler için
$$ \nu(\{ |x| \ge r \}) \le \frac{s_{2k}}{r^{2k}} \le \Big( \frac Lr \Big)^{2k} . $$
$k \to \infty$ iken $\nu(\{ |x| \ge r \}) = 0$ elde edilir. Demek ki $\nu$'nün desteği $[-L, L]$'nin içindedir.

Şimdi $\mu$ ve $\nu$ böyle iki ölçü olsun. Momentleri aynıdır, dolayısıyla her polinoma aynı integrali verirler. Weierstrass teoremi (@thm:weierstrass-approximation) gereğince $[-L, L]$ üzerindeki her sürekli fonksiyona da aynı integrali verirler. $c \in \mathbb{R}$ olsun ve $f_\delta$, $(-\infty, c]$ üzerinde 1, $[c + \delta, \infty)$ üzerinde 0 ve arada doğrusal olsun. $\delta \to 0$ iken baskın yakınsaklık (@thm:mct-dominated) $\mu((-\infty, c]) = \nu((-\infty, c])$ verir. @thm:omeas-stieltjes gereğince $\mu = \nu$'dür.
:::

$\mu_N$ ölçüsü yeni bir şey değildir. @eq:opol-orth-finite gereğince $i, j \le N - 1$ olan bütün $p_i \, p_j$ çarpımlarının integralini $\mu$ ile aynı biçimde verir ve noktaları $p_N$'nin sıfırlarıdır (@prop:opol-jacobi-matrix). Bu, $\mu$'nün $N$ düğümlü Gauss kuralıdır.

## Momentleri aynı olan farklı ölçüler

Sınırsız diziler için ölçü tek olmak zorunda değildir. Stieltjes şu örneği buldu.

::: proposition prop:opol-stieltjes (Stieltjes örneği) {lean="none: Mathlib has no example of an indeterminate moment problem"}
$-1 \le \varepsilon \le 1$ için şöyle olsun:
$$ w_\varepsilon(x) = x^{-\ln x} \big( 1 + \varepsilon \sin(2\pi \ln x) \big) \qquad (x > 0) . $$ {#eq:opol-stieltjes}
O zaman $w_\varepsilon \ge 0$'dır ve her $n \ge 0$ tam sayısı ve her $\varepsilon$ için
$$ \int_0^\infty x^n \, w_\varepsilon(x) \, dx = \sqrt\pi \; e^{(n+1)^2/4} . $$ {#eq:opol-stieltjes-moments}
:::

::: proof
$x = e^t$ koyarız. O zaman $x^{-\ln x} = e^{-t^2}$ ve $dx = e^t \, dt$'dir ve integral şudur:
$$ \int_{-\infty}^\infty e^{(n+1)t - t^2} \big( 1 + \varepsilon \sin(2\pi t) \big) \, dt . $$
Şimdi $t = s + \frac{n+1}{2}$ olsun. Üs $-s^2 + \frac{(n+1)^2}{4}$ olur ve $\sin(2\pi t) = \sin(2\pi s + (n+1)\pi) = (-1)^{n+1} \sin(2\pi s)$'dir. $e^{-s^2} \sin(2\pi s)$ tek fonksiyondur, dolayısıyla integrali 0'dır. Geri kalan, Gauss integralidir (@thm:gaussian-integral).
:::

@fig:opol-stieltjes bu ağırlıkların ikisini gösteriyor. Farklı görünürler, ama hiçbir polinom bu farkı göremez. Bütün $w_\varepsilon(x) \, dx$ ölçülerinin $p_n$ polinomları, $a_n$ ve $b_n$ sayıları ve Gauss kuralları aynıdır. Burada $a_1 = 1.705$, $a_2 = 5.875$, $a_3 = 17.70$, $a_4 = 50.77$ ve $a_5 = 142.2$'dir ve bölümler $e$'ye doğru azalır. Demek ki dizi sınırlı değildir ve @thm:opol-favard teoreminin 2. maddesi uygulanmaz.

::: figure fig:opol-stieltjes {fig=n23-opol-stieltjes width=0.85}
$0 < x \le 6$ için $w_0(x) = x^{-\ln x}$ ve $w_1(x) = w_0(x) (1 + \sin(2\pi \ln x))$ ağırlıkları. Bütün mertebelerden momentleri aynıdır.
:::

Verilen $s_0, s_1, s_2, \dots$ momentlerini taşıyan bütün ölçüleri bulma problemine **moment problemi** (moment problem) denir. Desteği sonsuz olan bir ölçünün ne zaman bulunduğunu artık söyleyebiliriz. $\mu$ böyle bir ölçüyse, bütün $N$'ler ve hepsi 0 olmayan bütün $c_0, \dots, c_N$ gerçek sayıları için
$$ \sum_{i,j=0}^N s_{i+j} \, c_i \, c_j = \int \Big( \sum_{i=0}^N c_i x^i \Big)^2 d\mu > 0 $$ {#eq:opol-moment-condition}
eşitsizliği geçerlidir. Bu koşul aynı zamanda yeterlidir. $\langle x^i, x^j \rangle = s_{i+j}$'nin polinomlar üzerinde bir iç çarpım tanımladığını söyler. @sec:opol-recurrence kısmındaki cebir yalnızca bu iç çarpımı kullanır, dolayısıyla $p_n$ polinomlarını ve $a_n > 0$ olan bir indirgeme bağıntısını verir. @thm:opol-favard, $\sqrt{s_0}$ çarpanı farkıyla bu polinomları olan bir ölçü verir ve $s_0$ çarpı bu ölçünün momentleri $s_n$'dir. Yalnızca bir ölçü varsa probleme *belirli*, daha fazla ölçü varsa *belirsiz* denir. @prop:opol-stieltjes gereğince $e^{(n+1)^2/4}$ sayıları belirsiz bir problem verir. Sınırlı bir indirgeme bağıntısı belirli bir problem verir. $\sum \frac{1}{a_n} = \infty$ koşulu da bunun için yeterlidir ve @exr:opol-carleman bunu ispatlar.

::: check chk:opol-favard
1. Bütün $n$'ler için $b_n = 0$, $a_1 = \frac{1}{\sqrt2}$ ve $n \ge 2$ için $a_n = \frac12$ dizilerine hangi ölçü aittir? Bu ölçü tek midir?
2. @thm:opol-favard ispatında, sınırlı bir aralığın dışında 0 olan sürekli $f$ fonksiyonları için $\int f \, d\mu_N \to \int f \, d\mu$ olması neden yetmez? $s_{2m+2}/R$ sınırı ne ekler?
3. $f(x) = \sin(2\pi \ln x)$ olsun. $w_0(x) \, dx$'in ve $w_1(x) \, dx$'in $n$ düğümlü Gauss kurallarının ikisi de $f$'nin kendi ağırlıklarına göre integraline yakınsar mı?
:::
