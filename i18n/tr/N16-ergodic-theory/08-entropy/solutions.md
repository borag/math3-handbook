---
title: "Çözümler"
source: content/N16-ergodic-theory/08-entropy/solutions.md
source_hash: "e32d76af"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:kse-opening
1. Bütün $6^n$ kelimenin olasılığı aynıdır, dolayısıyla sembol başına $\log_2 6 = 2.585$ bit gerekir.
2. Olasılığı $0.9^n$ olan $00 \dots 0$ kelimesi. Tipik değildir: tipik bir kelimede yaklaşık $\frac{n}{10}$ tane 1 vardır.
:::

::: answer chk:kse-partitions
1. $\xi$'nin hücrelerinin ölçüleri $\frac12, \frac14, \frac14$'tür, dolayısıyla $H(\xi) = 1.5$ bittir. $\eta$'nın hücrelerinin ölçüleri $\frac12, \frac12$'dir, dolayısıyla $H(\eta) = 1$ bittir. Ortak incelmedeki ölçüler $\frac5{16}, \frac3{16}, \frac3{16}, \frac1{16}, \frac14$'tür, dolayısıyla $H(\xi \vee \eta) = \frac5{16} \log_2 \frac{16}5 + \frac38 \log_2 \frac{16}3 + \frac14 + \frac12 = 2.1800$ bittir. Bu, $2.5$'ten küçüktür, dolayısıyla bölüntüler bağımsız değildir.
2. Zincir kuralı gereğince $H(\xi \vee \eta) = H(\eta) + H(\xi \mid \eta)$'dır. Sonlu entropiler için eşitlik, ancak ve ancak $H(\eta) = 0$ ise, yani $\eta$'nın sıfır ölçülü kümeler farkıyla yalnızca bir hücresi varsa geçerlidir.
3. $[0, 1)$'i $n \ge 2$ için uzunlukları $p_n = \frac{c}{n (\log n)^2}$ olan aralıklara kesin; $c$, toplam $1$ olacak biçimde seçilir. Burada $-\log p_n = \log n + 2 \log \log n - \log c$'dir. Bu, büyük $n$ için en az $\frac12 \log n$'dir, dolayısıyla $-p_n \log p_n \ge \frac{c}{2 n \log n}$'dir ve toplam ıraksar.
:::

::: answer chk:kse-entropy
1. $0$'dır. Bütün $\xi_0^{n-1}$ ortak incelmeleri $\xi$'dir ve $\frac1n H(\xi) \to 0$'dır.
2. $a_1 = 1$, $1$ sınırını; $a_2 = 1.4$, $\frac{a_2}{2} = 0.7$ sınırını verir; $b_1 = a_2 - a_1 = 0.4$ ise en iyisidir. Hepsi bit cinsindendir.
3. $H(\xi)$'dir, çünkü $H(\xi_0^{n-1}) = n H(\xi)$'dir.
:::

::: answer chk:kse-generators
1. Birincisi $\log_2 4 = 2$ bittir. İkincisi $\frac12 \cdot 1 + 4 \cdot \frac18 \cdot 3 = 2$ bittir.
2. Hayır. İki hücreli bir üreteç en çok $\log 2$ entropi verir.
3. Durağan vektör $\pi = (\frac13, \frac23)$'tür. Birinci satırın entropisi $0$, ikincininki $1$ bittir. Demek ki entropi $\frac23$ bit, yani $0.4621$'dir.
:::

::: answer chk:kse-rules
1. Karesi için $2 \cdot 0.9624 = 1.9248$, tersi için $0.9624$, bir dönmeyle çarpımı için $0.9624$.
2. Mutlak değeri en büyük olan özdeğer $\frac{1 + \sqrt 5}{2}$'dir, dolayısıyla entropi $0.4812$'dir. Matrisin karesi kedi dönüşümünün matrisidir, dolayısıyla kedi dönüşümünün entropisi bunun iki katıdır.
3. $A$'nın üstel bir hızla uzattığı bir yön yoktur. Aynı hücredeki iki noktanın farkı yalnızca doğrusal olarak büyür. Demek ki $\xi_0^{n-1}$'in bir hücresinin ölçüsü üstel olarak küçük değildir.
:::

::: answer chk:kse-smb
1. $s$, 1'lerin oranı olmak üzere bu, $-s \log 0.1 - (1 - s) \log 0.9$'dur. Büyük sayıların güçlü yasası $s \to 0.1$ verir.
2. İki paranın sistemleri ergodik parçalardır. Limit $\frac12$ olasılıkla $\log 2$, $\frac12$ olasılıkla $0.3251$'dir. $\mu$'nün entropisi ikisinin ortalamasıdır: $0.5091$.
:::

::: answer chk:kse-interval-maps
1. Semboller bağımsızdır ve olasılıkları $\frac14$ ile $\frac34$'tür, dolayısıyla entropi $H(\frac14, \frac34) = 0.5623$'tür. Eğim, ölçüsü $\frac14$ olan bir küme üzerinde $4$, ölçüsü $\frac34$ olan bir küme üzerinde $\frac43$'tür, dolayısıyla $\int \log T' \, dm = \frac14 \log 4 + \frac34 \log \frac43$'tür. Bu aynı sayıdır.
2. $[\frac1\beta, 1)$ hücresi. Görüntüsü $[0, \beta - 1)$'dir ve $\beta - 1 = 0.618$'dir.
:::

::: answer chk:kse-returns
1. $10$ uzunluğundaki her kelimenin ölçüsü $2^{-10}$'dur. Kac teoremi her silindir üzerinde $1024$ ortalamasını verir, dolayısıyla ortalama $1024$'tür.
2. Öbekler $1$, $11$, $111$, $1111$'dir. $N$ uzunluğu için yaklaşık $\sqrt{2N}$ öbek vardır. Demek ki kestirim yaklaşık $\frac{\sqrt{2N} \log \sqrt{2N}}{N}$'dir ve sabit bir dizinin entropisi olan $0$'a yakınsar.
3. $\frac{\log 10^4}{\log 27} = 2.79$'dur, dolayısıyla $n \ge 3$ için. Üç sembollü $19683$ kelime vardır ve dizinin yalnızca $10^4$ yeri vardır.
:::

::: answer chk:kse-variational
1. Burada $\lambda = k$'dir ve $r = l$ sabittir, dolayısıyla $P_{ij} = \pi_i = \frac1k$'dir. Parry ölçüsü, olasılıkları eşit $k$ sembolün Bernoulli ölçüsüdür ve entropisi $\log k$'dir.
2. Her değişmez ölçünün entropisi $0$'dır. Bu, @ex:kse-rotation ile uyuşur.
3. Bunu $\mu_{n_l}(C) \to \mu(C)$ limiti için kullanırız. Zayıf yakınsama limiti yalnızca sınırı sıfır ölçülü bir küme olan kümeler için verir.
:::

## Çözümler

::: solution exr:kse-dyadic
$H = \frac12 \cdot 1 + \frac14 \cdot 2 + 2 \cdot \frac18 \cdot 3 = 1.75$ bit. Önce ölçüsü $\frac12$ olan hücreyi, sonra ölçüsü $\frac14$ olan hücreyi, sonra son ikisinden birini sorun. Soru sayıları $\frac12, \frac14, \frac18, \frac18$ olasılıklarıyla $1, 2, 3, 3$'tür. Ortalama $1.75$'tir. Hiçbir strateji daha iyi değildir, ama alıştırma bunun ispatını istemiyor.
:::

::: solution exr:kse-permutation
$X$'in her bölüntüsünün en çok $\lvert X \rvert$ hücresi vardır. Demek ki her $n$ için $H(\xi_0^{n-1}) \le \log \lvert X \rvert$'tir ve $\frac1n H(\xi_0^{n-1}) \to 0$'dır.
:::

::: solution exr:kse-die
@cor:kse-bernoulli gereğince entropi $\log 6 = 1.7918$, yani $2.585$ bittir. Hilesiz bir paranın bir atışı $1$ bit taşır. Demek ki zarın $1000$ atışı, paranın yaklaşık $2585$ atışının bilgisini taşır.
:::

::: solution exr:kse-largest
@thm:kse-entropy-rules teoreminin 1. maddesi gereğince bunlar, ölçüsü $\frac1k$ olan $k$ hücreli bölüntülerdir ve entropi $\log k$'dir. İkinci durumda öbür hücrelerin ölçüleri $\frac s2$ ve $\frac{1 - s}{2}$ olsun. $\eta$, ölçüsü $\frac12$ olan hücreye ve onun tümleyenine bölüntü olsun. Zincir kuralı gereğince entropi $H(\eta) + H(\xi \mid \eta) = \log 2 + \frac12 H(s, 1 - s)$'dir. Bu, $s = \frac12$ için en büyüktür. Demek ki ölçüler $\frac12, \frac14, \frac14$'tür ve entropi $1.5$ bittir.
:::

::: solution exr:kse-refines
@eq:kse-conditional-sum içindeki bütün terimler, işaretleriyle, $-\mu(A \cap B) \log \frac{\mu(A \cap B)}{\mu(B)}$, en az $0$'dır. Toplam, ancak ve ancak her terim $0$ ise $0$'dır. Demek ki $\mu(B) > 0$ olan bütün $A$ ve $B$ için ya $\mu(A \cap B) = 0$ ya da $\mu(A \cap B) = \mu(B)$'dir. $\mu(A \cap B)$'nin $A$ üzerinden toplamı $\mu(B)$'dir. Demek ki böyle her $B$ için, sıfır ölçülü bir küme farkıyla $B \subseteq A$ olan yalnız bir $A$ vardır. Bu, her $A$'nın, sıfır ölçülü kümeler farkıyla, $B$ hücrelerinin bir birleşimi olduğunu söyler.
:::

::: solution exr:kse-metric
Formül simetriktir. @exr:kse-refines gereğince, ancak ve ancak her bölüntü öbürünü inceltirse, yani ancak ve ancak ikisi sıfır ölçülü kümeler farkıyla aynıysa $d(\xi, \eta) = 0$'dır. Üçgen eşitsizliği için @eq:kse-triangle eşitsizliğini $\sigma(\zeta)$ σ-cebiriyle kullanın: $H(\xi \mid \zeta) \le H(\eta \mid \zeta) + H(\xi \mid \eta)$. $\xi$ ile $\zeta$'nın yerlerini değiştirin: $H(\zeta \mid \xi) \le H(\eta \mid \xi) + H(\zeta \mid \eta)$. Toplam $d(\xi, \zeta) \le d(\xi, \eta) + d(\eta, \zeta)$'dır.

@prop:kse-rate önermesinin 3. maddesi $h_\mu(T, \xi) - h_\mu(T, \eta) \le H(\xi \mid \eta) \le d(\xi, \eta)$ verir ve aynısı $\xi$ ile $\eta$'nın yerleri değiştirildiğinde de geçerlidir.
:::

::: solution exr:kse-small-generator
@thm:kse-kolmogorov-sinai ve @prop:kse-rate önermesinin 1. maddesi gereğince $h_\mu(T) = h_\mu(T, \xi) \le H(\xi) \le \log k$'dir.

$h_\mu(T) = \log k$ olsun. $h_\mu(T, \xi)$ sayısı $\frac1n H(\xi_0^{n-1})$'lerin infimumudur. Demek ki her $n$ için $H(\xi_0^{n-1}) \ge n \log k = \log k^n$'dir. $\xi_0^{n-1}$ bölüntüsünün en çok $k^n$ hücresi vardır, dolayısıyla @thm:kse-entropy-rules teoreminin 1. maddesi gereğince ölçüsü $k^{-n}$ olan $k^n$ hücresi vardır. Tersine, bütün hücrelerin ölçüsü $k^{-n}$ ise $H(\xi_0^{n-1}) = n \log k$ ve $h_\mu(T, \xi) = \log k$'dir.
:::

::: solution exr:kse-diagonal
Bir $k \ge 2$ tam sayısı için çember üzerinde $S x = kx$ ve $\xi$, $k$ tane $[\frac ik, \frac{i+1}k)$ aralığına bölüntü olsun. $\xi_0^{n-1}$'in hücreleri, uzunluğu $k^{-n}$ olan $k^n$ aralıktır. Demek ki $\xi$ bir üreteçtir ve $h_m(S) = \lim \frac1n \log k^n = \log k$'dir. $T$ dönüşümü, $k = 2$ ve $k = 3$ için olan dönüşümlerin çarpımıdır ve $\mathbb{T}^2$ üzerindeki $m$ çarpım ölçüsüdür. @prop:kse-rules önermesinin 3. maddesi gereğince $h_m(T) = \log 2 + \log 3 = \log 6 = 1.7918$'dir.
:::

::: solution exr:kse-markov-zero
Entropi, $\pi_i > 0$ ile $\sum_i \pi_i H(P_{i1}, P_{i2})$'dir. Ancak ve ancak iki satırın da entropisi $0$ ise, yani iki satırın her biri $(1, 0)$ ya da $(0, 1)$ ise $0$'dır. Satırları $(1, 0), (1, 0)$ olan matrisin durağan vektörü $(1, 0)$'dır ve bu pozitif değildir; aynısı $(0, 1), (0, 1)$ için de geçerlidir. Geriye iki matris kalır. $(0, 1), (1, 0)$ satırları için $\pi = (\frac12, \frac12)$'dir. Sistemde $0101\dots$ ve $1010\dots$ dizileri vardır ve kaydırma bunların yerlerini değiştirir. $(1, 0), (0, 1)$ satırları her pozitif $\pi$'ye izin verir. Sistemde iki sabit dizi vardır ve sistem ergodik değildir.
:::

::: solution exr:kse-affine
$\zeta$ sonlu bir bölüntü olsun. $\phi$ içbükey olduğundan her $C$ hücresi için $\phi(\lambda(C)) \ge a \, \phi(\mu(C)) + (1 - a) \, \phi(\nu(C))$'dir. Demek ki $H_\lambda(\zeta) \ge a H_\mu(\zeta) + (1 - a) H_\nu(\zeta)$'dır. Öte yandan $\lambda(C) \ge a\mu(C)$ ve $\lambda(C) \ge (1 - a)\nu(C)$'dir ve $-\log$ azalır. Demek ki
$$ \phi(\lambda(C)) \le -a \mu(C) \log\big( a \mu(C) \big) - (1 - a) \nu(C) \log\big( (1 - a) \nu(C) \big) . $$
$C$ üzerinden toplayın: $H_\lambda(\zeta) \le a H_\mu(\zeta) + (1 - a) H_\nu(\zeta) + H(a, 1 - a)$ ve son terim en çok $\log 2$'dir. İki eşitsizliği de $\zeta = \xi_0^{n-1}$ için kullanın, $n$'ye bölün ve $n \to \infty$ alın:
$$ h_\lambda(T, \xi) = a \, h_\mu(T, \xi) + (1 - a) \, h_\nu(T, \xi) . $$
Demek ki $h_\lambda(T) \le a \, h_\mu(T) + (1 - a) \, h_\nu(T)$'dir. Öbür eşitsizlik için $s < h_\mu(T)$ ve $t < h_\nu(T)$ olsun. $h_\mu(T, \xi_1) > s$ ve $h_\nu(T, \xi_2) > t$ olan sonlu $\xi_1$ ve $\xi_2$ bölüntüleri seçin. $\xi = \xi_1 \vee \xi_2$ ortak incelmesi ikisini de inceltir, dolayısıyla $h_\lambda(T) \ge h_\lambda(T, \xi) \ge a s + (1 - a) t$'dir. Bu, böyle bütün $s$ ve $t$ için geçerlidir.
:::

::: solution exr:kse-zero
@prop:kse-rate önermesinin 2. maddesi gereğince $h_\mu(T, \xi) = H(\xi \mid \xi_1^\infty)$'dur. @thm:kse-entropy-rules teoreminin 5. maddesi gereğince bu, ancak ve ancak $\xi$'nin her hücresi sıfır ölçülü bir küme farkıyla $\xi_1^\infty$'a aitse $0$'dır.

$h_\mu(T) = 0$ ve $B \in \mathcal{B}$ olsun. $\xi = \{ B, X \setminus B \}$ alın. O zaman $B$, sıfır ölçülü bir küme farkıyla $\xi_1^\infty$'a aittir. $T^{-1}C$ kümelerinin $T^{-1}\mathcal{B}$ σ-cebiri, $j \ge 1$ olan bütün $T^{-j}B$ kümelerini, dolayısıyla $\xi_1^\infty$'u içerir. Buna göre sıfır ölçülü bir küme farkıyla $B = T^{-1}C$'dir. Demek ki ikiye katlama dönüşümü gibi, bir adımda bilgi yitiren bir sistemin entropisi pozitiftir.
:::

::: solution exr:kse-not-continuous
$\mu$, $(\frac12, \frac12)$ için Bernoulli ölçüsü olsun. @thm:uqe-periodic-dense gereğince, $\mu_j$ ölçüleri $\mu$'ye zayıf yakınsayan periyodik noktalar vardır. $\mu_j$'nin sistemi sonlu bir kümenin devirli bir permütasyonudur, dolayısıyla @exr:kse-permutation gereğince $h_{\mu_j}(\sigma) = 0$'dır. Ama $h_\mu(\sigma) = \log 2$'dir.

Eşitsizlik için $\mu_j \to \mu$ yakınsak herhangi bir dizi ve $\xi$, $x_0$'a göre bölüntü olsun. $\xi_0^{n-1}$'in hücreleri silindirlerdir ve gösterge fonksiyonları süreklidir. Demek ki her hücre için $\mu_j(C) \to \mu(C)$'dir ve sabit tutulan $n$ için $H_{\mu_j}(\xi_0^{n-1}) \to H_\mu(\xi_0^{n-1})$'dir. $\xi$ bir üreteç olduğundan $h_{\mu_j}(\sigma) \le \frac1n H_{\mu_j}(\xi_0^{n-1})$'dir. Demek ki her $n$ için $\limsup_j h_{\mu_j}(\sigma) \le \frac1n H_\mu(\xi_0^{n-1})$'dir ve sağ taraf $h_\mu(\sigma)$'ya yakınsar. Entropi limitte yukarı sıçrayabilir, ama aşağı sıçrayamaz.
:::

::: solution exr:kse-skew
Tümevarımla $T^j(x, y) = \big( x + j\alpha, \ y + jx + \tfrac{j(j-1)}{2}\alpha \big)$'dır. $\xi$, $\mathbb{T}^2$'nin $N^2$ kareye bölüntüsü olsun. $T^j(x, y)$ noktası, ancak ve ancak $x + j\alpha$ ya da $y + jx + \frac{j(j-1)}{2}\alpha$, $\frac1N$'nin bir katıysa bir karenin bir kenarı üzerindedir. Birim karede birinci koşul en çok $N$ doğru parçası verir. İkincisi, eğimi $-j$ olan doğruların parçalarını verir. $(x, y) \in [0, 1)^2$ için $y + jx$ sayısı $[0, j + 1)$ içindedir, dolayısıyla böyle en çok $N(j + 1)$ doğru vardır. Bütün $j < n$'ler için birlikte en çok
$$ L \le \sum_{j=0}^{n-1} N (j + 2) \le 2 N n^2 $$
doğru vardır. Öte yandan $L$ doğru düzlemi en çok $1 + L + \frac{L(L-1)}{2} \le 1 + L + L^2$ bölgeye keser, çünkü yeni bir doğru, kendinden önceki doğruların sayısından en çok bir fazla bölge ekler. Birim kare dışbükeydir, dolayısıyla bir bölgeyle kesişimi bağlantılıdır. Bu kesişim üzerinde $j < n$ olan hiçbir $T^j(x, y)$ karesini değiştirmez. Demek ki $\xi_0^{n-1}$'in, sıfır ölçülü kümeler farkıyla, en çok $1 + L + L^2$ hücresi vardır ve
$$ \frac1n H(\xi_0^{n-1}) \le \frac1n \log(1 + 2Nn^2 + 4N^2n^4) \to 0 . $$
$N = 1, 2, 4, 8, \dots$ için bu bölüntüler birbirini inceltir ve Borel kümelerini üretir. @thm:kse-kolmogorov-sinai teoreminin 3. maddesi gereğince $h_m(T) = 0$'dır.
:::

::: solution exr:kse-typical
*Madde 1.* @thm:kse-smb gereğince $-\frac1n \log \mu(\xi_0^{n-1}(x))$ fonksiyonları $h$'ye hemen her yerde, dolayısıyla ölçüde yakınsar. Büyük $n$ için bunların $h$'den $\varepsilon$'dan fazla ayrıldığı kümenin ölçüsü $\varepsilon$'dan küçüktür. Tipik hücrelerin birleşimi bunun tümleyenidir. $M$, tipik hücrelerin sayısı olsun. Her birinin ölçüsü en az $e^{-n(h + \varepsilon)}$, toplam ölçüleri en çok $1$'dir. Demek ki $M \le e^{n(h + \varepsilon)}$'dir. Her birinin ölçüsü en çok $e^{-n(h - \varepsilon)}$'dir ve toplam ölçüleri $1 - \varepsilon$'dan büyüktür. Demek ki $M \ge (1 - \varepsilon) \, e^{n(h - \varepsilon)}$'dir.

*Madde 2.* En çok $e^{n(h - 2\varepsilon)}$ hücre alın. Bunların tipik olanlarının toplam ölçüsü en çok $e^{n(h - 2\varepsilon)} e^{-n(h - \varepsilon)} = e^{-n\varepsilon}$'dur. Öbürlerininki, 1. madde gereğince, $\varepsilon$'dan küçüktür. Büyük $n$ için toplam $2\varepsilon$'dan küçüktür.
:::

::: solution exr:kse-abramov
$\tau$, $A$'ya dönüş zamanı ve $\tau_n(x) = \tau(x) + \tau(T_A x) + \dots + \tau(T_A^{n-1}x)$, yani $n$ numaralı dönüşün zamanı olsun. $T_A$ ve $\mu_A$'nın sistemi ergodiktir (@exr:prc-induced-ergodic).

*Dönüş zamanını bilen bir bölüntü.* $\alpha$, $A$'nın sonlu bir bölüntüsü ve $\beta$, $A$'nın, $B \in \alpha$ ve $k \ge 1$ olan $B \cap \{ \tau = k \}$ kümelerine bölüntüsü olsun. $H_{\mu_A}(\beta) < \infty$ olduğunu gösteriyoruz. $p_k = \mu_A \{ \tau = k \}$ olsun. $\log t \le t - 1$ olduğundan, Kac teoremi gereğince
$$ -\sum_k p_k \log p_k = \sum_k p_k \log \frac{2^{-k}}{p_k} + \sum_k p_k \, k \log 2 \le \sum_k (2^{-k} - p_k) + \log 2 \int \tau \, d\mu_A \le \frac{\log 2}{\mu(A)} $$
olur; burada toplamlar $p_k > 0$ olan $k$'ler üzerindendir. $\alpha$ ile ortak incelme en çok $\log \lvert \alpha \rvert$ ekler. $\bar\beta$, $X$'in, hücreleri $\beta$'nın hücreleri ve $X \setminus A$ hücresi olan bölüntüsü olsun. Onun entropisi de sonludur.

*Kelimeler uyuşur.* $x \in A$ olsun. Şunu ileri sürüyoruz:
$$ \bar\beta_0^{\tau_n(x) - 1}(x) \ \text{dönüşüm: } T \quad \text{şununla aynı kümedir:} \quad \beta_0^{n-1}(x) \ \text{dönüşüm: } T_A . $$
$x$'in $\tau_n(x)$ uzunluğundaki $T$-kelimesinde $0, \tau_1(x), \dots, \tau_{n-1}(x)$ anlarında $\beta$'nın hücreleri, öbür bütün anlarda $X \setminus A$ hücresi vardır. $y$'nin $T$-kelimesi aynıysa $y$, $A$'ya aynı anlarda uğrar ve bu anlarda $\beta$'nın aynı hücrelerindedir. Demek ki $y$'nin $n$ uzunluğundaki $T_A$-kelimesi de aynıdır. Tersine, $y$'nin $n$ uzunluğundaki $T_A$-kelimesi aynı olsun. $\beta$'nın hücreleri dönüş zamanını bilir, dolayısıyla $y$, $\tau_n(x)$ anına kadar $x$ ile aynı anlarda döner. Demek ki iki $T$-kelimesi aynıdır.

*Tek bir bölüntü için formül.* @thm:kse-smb teoremini $T_A$ ve $\beta$ için, ayrıca $T$ ve $\bar\beta$ için $\tau_n(x) \to \infty$ uzunlukları boyunca uygulayın. İddianın ortak hücresi $C_n$ ile, hemen hemen her $x \in A$ için
$$ -\frac1n \log \mu_A(C_n) \to h_{\mu_A}(T_A, \beta) , \qquad -\frac{1}{\tau_n(x)} \log \mu(C_n) \to h_\mu(T, \bar\beta) . $$
$A$ üzerinde $\mu$ ve $\mu_A$ ölçüleri arasındaki çarpan $\mu(A)$'dır. $T_A$ için @thm:bkh-birkhoff ve Kac teoremi gereğince $\frac{\tau_n(x)}{n} \to \frac{1}{\mu(A)}$'dır. Demek ki $h_{\mu_A}(T_A, \beta) = \frac{h_\mu(T, \bar\beta)}{\mu(A)}$'dır.

*Bütün bölüntüler.* Uzay standarttır, dolayısıyla $A$'nın, $\alpha_{k+1}$'in $\alpha_k$'yi incelttiği ve $A$'nın Borel kümelerini üreten sonlu $\alpha_1, \alpha_2, \dots$ bölüntüleri vardır. $\beta_k$ ve $\bar\beta_k$, $\alpha_k$'ye karşılık gelsin. @thm:kse-kolmogorov-sinai teoreminin 3. maddesi gereğince $h_{\mu_A}(T_A, \beta_k) \to h_{\mu_A}(T_A)$'dır. $h_\mu(T, \bar\beta_k) \to h_\mu(T)$ olduğunu gösteriyoruz. $\zeta_k$, $\lvert j \rvert \le k$ olan $T^j \bar\beta_k$'lerin ortak incelmesi olsun. O zaman $\zeta_{k+1}$, $\zeta_k$'yi inceltir. Bu bölüntüler birlikte, $E \subseteq A$ bir Borel kümesi ve $j \in \mathbb{Z}$ olmak üzere bütün $T^j E$ kümelerini içeren bir σ-cebir üretir. Sistem ergodik olduğundan $j \ge 0$ olan $T^j A$ kümeleri, sıfır ölçülü bir küme farkıyla $X$'i örter. Demek ki her $D$ Borel kümesi, $D \cap T^j A = T^j(T^{-j}D \cap A)$ kümelerinin sayılabilir bir birleşimidir ve $\zeta_k$'ler $\mathcal{B}$'yi sıfır ölçülü kümeler farkıyla üretir. @thm:kse-kolmogorov-sinai teoreminin ispatının 2. maddesindeki gibi $h_\mu(T, \zeta_k) = h_\mu(T, \bar\beta_k)$'dir. Demek ki limit $h_\mu(T)$'dir ve $\beta_k$ için formül, limitte @eq:kse-abramov formülünü verir.
:::

::: solution exr:kse-krieger
$h = h_\mu(T, \eta)$ yazın ve $l$, $\eta$'nın hücrelerinin sayısı olsun. $k$ sembol $0, 1, \dots, k - 1$ olsun. Burada $k \ge 2$'dir, çünkü $\log k > h \ge 0$'dır.

*Seçimler.* $H(2\delta, 1 - 2\delta) + 2\delta \log l < \varepsilon$ olan bir $\delta < \frac14$ seçin. $h + \varepsilon' < (1 - \frac1m) \log k$ olan $m \ge 2$ ve $\varepsilon' > 0$ seçin. $n$ uzunluğu en son gelir ve büyüktür.

*Kod kelimeleri.* Bir kod kelimesinin uzunluğu $n$'dir. $m$ tane sıfırdan oluşan işaretçiyle başlar, sonra bir $1$ gelir. Ondan sonra, $1$'den başlayarak numaralanan $n - m - 1$ yer gelir. $m, 2m, 3m, \dots$ yerlerinde ve son yerde bir $1$ vardır. Öbür yerler serbesttir. En az $(1 - \frac1m)(n - m - 1) - 1$ yer serbesttir. Demek ki en az $k^{(1 - \frac1m)(n - m - 1) - 1}$ kod kelimesi vardır. $m$ ve $\varepsilon'$'nün seçimi gereğince bu, büyük $n$ için $e^{n(h + \varepsilon')}$'den büyüktür: işaretçinin bedelini serbest yerler öder.

Ayrık kod kelimelerinden oluşan ve onların dışındaki bütün yerlerde $1$ sembolü bulunan bir sembol dizisi düşünün. O zaman art arda $m$ sıfır yalnızca bir kod kelimesinin başında görülür. Gerçekten, böyle bir blok kod kelimelerinin dışındaki hiçbir yeri içermez ve bir kod kelimesinden sonrakine uzanmaz, çünkü bir kod kelimesi $1$ ile biter. İşaretçiden sonraki kısımda art arda her $m$ yerde bir $1$ vardır. Demek ki işaretçi yalnızca bir kod kelimesinin başında görülür.

*Adlar.* $n$'yi o kadar büyük alın ki, $\varepsilon$ yerine $\min(\varepsilon', \delta^2)$ ile @cor:kse-typical gereğince, $\eta_0^{n-1}$'in en çok $e^{n(h + \varepsilon')}$ tipik hücresi olsun ve bunların $G$ birleşimi için $\mu(X \setminus G) < \delta^2$ olsun. Her tipik hücreye kendine ait bir kod kelimesi verin.

*Kule.* @thm:prc-rokhlin gereğince, $B, TB, \dots, T^{n-1}B$ kümeleri ayrık olan ve ölçüsü $1 - \delta$'dan büyük bir kümeyi örten bir $B$ kümesi vardır. $0 \le i < n$ olan $T^iB \setminus G$ kümeleri ayrıktır, dolayısıyla ölçülerinin toplamı $\delta^2$'den küçüktür. $\mu(T^iB \setminus G) \le \frac{\delta^2}{n}$ olan bir $i$ seçin ve $F = T^iB$ olsun. $F, TF, \dots, T^{n-1}F$ kümeleri, ilk kümelerin $T^i$ altındaki görüntüleridir. Demek ki ayrıktırlar ve ölçüsü aynı olan bir kümeyi örterler.

*Bölüntü.* $x \in F \cap G$ ve $0 \le j < n$ için $T^jx$ noktasına, $\eta_0^{n-1}(x)$ hücresinin kod kelimesinin $j$ numaralı sembolünü verin; semboller $0$'dan başlayarak numaralanır. Öbür bütün noktalara $1$ sembolünü verin. $\xi$, sembole göre bölüntü olsun. $k$ hücresi vardır ve bunların bazıları boş olabilir.

*$\eta$'yı $\xi$'den okumak.* $\xi$'nin bir yörünge boyunca sembolleri, ayrık kod kelimelerinden oluşan ve onların dışında $1$ olan bir dizi oluşturur. $x \in F \cap G$ ve $0 \le j < n$ ile $y = T^jx$ olsun. $y$'nin $-n$'den $n$'ye kadar anlardaki sembollerine bakın. $(-n, 0]$ içindeki bir anda bir işaretçinin son başlangıcı $-j$ anıdır. Oradan başlayarak kod kelimesini okur, $\eta_0^{n-1}(x)$ hücresini, dolayısıyla $T^jx = y$'nin $\eta$ içindeki hücresini buluruz. $\eta'$, kuralın işlemediği yerde cevap $\eta$'nın ilk hücresi olmak üzere, bu kuralın verdiği bölüntü olsun. Yalnızca $-n$'den $n$'ye kadar anlardaki sembollere bağlıdır. Demek ki $\lvert j \rvert \le n$ olan $T^{-j}\xi$'lerin ortak incelmesi $\eta'$'yü inceltir. Cevap, $0 \le j < n$ olan $T^j(F \cap G)$'ler üzerinde doğrudur. Demek ki en çok, ölçüsü $\delta + n \cdot \frac{\delta^2}{n} \le 2\delta$ olan bir $E$ kümesi üzerinde yanlıştır.

*Koşullu entropi.* $\gamma = \{ E, X \setminus E \}$ olsun. @thm:kse-entropy-rules gereğince
$$ H(\eta \mid \eta') \le H(\gamma) + H(\eta \mid \gamma \vee \eta') \le H(2\delta, 1 - 2\delta) + 2\delta \log l < \varepsilon . $$
İkinci adımda $\eta$, $E$'nin dışında $\eta'$'den bilinir ve $E$ üzerinde kuralların 1. maddesi en çok $\log l$ verir. $H(t, 1 - t)$ fonksiyonu $t \le \frac12$ için artar. $N = n$ ile bu, birinci iddiadır, çünkü daha ince bölüntü daha küçük bir koşullu entropi verir.

*Sonuç.* $\xi'$, $\lvert j \rvert \le N$ olan $T^{-j}\xi$'lerin ortak incelmesi olsun. @prop:kse-rate önermesinin 3. maddesi ve @eq:kse-same-rate gereğince
$$ h_\mu(T, \eta) \le h_\mu(T, \xi') + H(\eta \mid \xi') < h_\mu(T, \xi) + \varepsilon . $$
Krieger'in teoremi bundan fazlasını söyler: böyle adımların ve giderek küçülen düzeltmelerin bir dizisiyle, iki yönlü bir üreteç olan $k$ hücreli bir bölüntü elde edilir [@krieger1970].
:::

::: solution exr:kse-text
*Alice's Adventures in Wonderland* kitabının ilk üç bölümünü alıyoruz; bunlarda $26$ harf ve boşluktan $N = 29718$ sembol vardır. `examples/N16/entropy/entropy.go` içindeki `BlockEntropy` ve `ReturnRate` fonksiyonları bit cinsinden şu değerleri verir. Dönüş zamanları başlangıç olarak ilk $14859$ yeri kullanır ve son sütun, bu başlangıçlardan dönüşü olmayanların oranıdır.

| $n$ | $\frac1n \widehat{H}_n$ | $\widehat{H}_n - \widehat{H}_{n-1}$ | $\frac1n \log_2 R_n$'nin ortalaması | dönüş yok |
| --- | --- | --- | --- | --- |
| $1$ | $4.0459$ | $4.0459$ | $3.5472$ | $0$ |
| $2$ | $3.6273$ | $3.2087$ | $3.2391$ | $0.002$ |
| $3$ | $3.2137$ | $2.3865$ | $2.8561$ | $0.026$ |
| $4$ | $2.8286$ | $1.6734$ | $2.4617$ | $0.113$ |
| $6$ | $2.2115$ | $0.7984$ | $1.8448$ | $0.415$ |
| $8$ | $1.7705$ | $0.3472$ | $1.4417$ | $0.681$ |

*İkisi neden farklıdır?* Kac teoremi ve Jensen eşitsizliği gereğince $\log R_n$'nin bir $C$ silindiri üzerindeki ortalaması en çok $-\log \mu(C)$'dir. Demek ki dönüş zamanları $\frac1n H(\xi_0^{n-1})$'in altında bir sayıyı hedefler ve dönüşü olmayan başlangıçlar dışarıda bırakılır. Bunlar, seyrek kelimeli ve dönüş zamanı uzun olan başlangıçlardır, dolayısıyla ortalama daha da küçülür.

*$n = 8$ durumu.* İki sayıya da güvenmeyiz. Her durumda $\widehat{H}_8 \le \log_2 29718 = 14.86$ bittir ve $\widehat{H}_8 = 14.16$ bit buna yakındır. Demek ki $\frac18 \widehat{H}_8$ metnin uzunluğunu ölçer. Dönüş zamanları başlangıçların üçte ikisini yitirir. Bu metinle yalnızca $n \le 3$ için olan değerlerin bir anlamı vardır. Bunlar $\frac1n H(\xi_0^{n-1})$ için değerlerdir, dolayısıyla entropinin üstündedirler: harfler, kendilerinden önceki ikiden fazla harfe bağlıdır.
:::

::: solution exr:kse-lean
```lean
import Mathlib.Analysis.SpecialFunctions.Log.NegMulLog
import Mathlib.Analysis.Convex.Jensen

theorem entropy_le_log {k : ℕ} (hk : 0 < k) (p : Fin k → ℝ)
    (h0 : ∀ i, 0 ≤ p i) (h1 : ∑ i, p i = 1) :
    ∑ i, Real.negMulLog (p i) ≤ Real.log k := by
  have hk' : (0 : ℝ) < k := by exact_mod_cast hk
  have h := Real.concaveOn_negMulLog.le_map_sum (t := Finset.univ)
    (w := fun _ => (1 : ℝ) / k) (p := p) (fun _ _ => by positivity)
    (by simp [hk'.ne']) (fun i _ => h0 i)
  simp only [smul_eq_mul, ← Finset.mul_sum, h1, mul_one] at h
  have e : Real.negMulLog (1 / (k : ℝ)) = 1 / k * Real.log k := by
    simp [Real.negMulLog, Real.log_inv]
  rw [e] at h
  exact le_of_mul_le_mul_left h (by positivity)
```

İspat, @thm:kse-entropy-rules teoreminin 1. maddesindeki gibi, içbükey `Real.negMulLog` fonksiyonu için $\frac1k$ ağırlıklarıyla Jensen eşitsizliğidir. Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
