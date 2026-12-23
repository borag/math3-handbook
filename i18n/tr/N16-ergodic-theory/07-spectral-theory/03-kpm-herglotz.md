---
title: "Bir fonksiyonun spektral ölçüsü"
source: content/N16-ergodic-theory/07-spectral-theory/03-kpm-herglotz.md
source_hash: "02251494"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{T}$ üzerindeki bir $\sigma$ ölçüsünün Fourier katsayıları, $n \in \mathbb{Z}$ için $\hat\sigma(n) = \int e^{2\pi i n x} \, d\sigma(x)$'tir. Hangi sayı listeleri bir ölçünün katsayılarıdır? Tek bir koşul vardır. Karmaşık $c_0, \dots, c_{N-1}$ sayıları için
$$ \sum_{j,k=0}^{N-1} c_j \overline{c_k} \, \hat\sigma(j - k) = \int_{\mathbb{T}} \Big\lvert \sum_{j=0}^{N-1} c_j e_j \Big\rvert^2 d\sigma \ge 0 . $$ {#eq:kpm-square}
Karmaşık sayılardan oluşan bir $(a(n))_{n \in \mathbb{Z}}$ listesine, her $N$ ve bütün $c_0, \dots, c_{N-1}$ için $\sum_{j,k<N} c_j \overline{c_k} \, a(j - k)$ gerçek ve en az $0$ ise *pozitif tanımlı* deyin. Bu koşul yeterlidir.

::: theorem thm:kpm-herglotz (Herglotz)
$(a(n))_{n \in \mathbb{Z}}$ pozitif tanımlı olsun. O zaman $\mathbb{T}$ üzerinde, bütün $n \in \mathbb{Z}$ için $\hat\sigma(n) = a(n)$ olan yalnız bir $\sigma$ ölçüsü vardır. Toplam kütlesi $a(0)$'dır.
:::

::: proof
*Yoğunluklar.* $N \ge 1$ için koşulda $c_j = e^{-2\pi i j x}$ alın ve $N$'ye bölün. $j - k = n$ olan $N - \lvert n \rvert$ tane $(j, k)$ çifti vardır, dolayısıyla
$$ g_N(x) = \sum_{\lvert n \rvert < N} \Big( 1 - \frac{\lvert n \rvert}{N} \Big) a(n) e^{-2\pi i n x} \ge 0 . $$ {#eq:kpm-fejer}
$g_N m$ ölçüsünün katsayıları $\lvert n \rvert < N$ için $( 1 - \frac{\lvert n \rvert}{N} ) a(n)$'dir, dolayısıyla kütlesi $a(0)$'dır.

*Bir limit.* $\varphi \in C(\mathbb{T})$ için $L_N(\varphi) = \int \varphi g_N \, dm$ olsun. O zaman $\lvert L_N(\varphi) \rvert \le a(0) \lVert \varphi \rVert_\infty$ olur, dolayısıyla $L_N$ fonksiyonelleri $C(\mathbb{T})$'nin dual uzayında sınırlıdır. $C(\mathbb{T})$ uzayı ayrılabilirdir (@cor:sw-separable). @prop:wtop-sequential gereğince, her $\varphi$ için $L_{N_i}(\varphi) \to L(\varphi)$ olan $N_1 < N_2 < \cdots$ sayıları ve bir $L$ fonksiyoneli vardır. $\varphi \ge 0$ ise $L(\varphi) \ge 0$'dır. @thm:rmk-riesz gereğince $L(\varphi) = \int \varphi \, d\sigma$ olan bir $\sigma$ ölçüsü vardır. $\varphi = e_n$ ile $\hat\sigma(n) = a(n)$ elde ederiz.

*Teklik.* Katsayıları aynı olan iki ölçü, her trigonometrik polinoma aynı integrali verir. Bunlar $C(\mathbb{T})$ içinde düzgün yoğundur (@cor:sw-trigonometric), dolayısıyla @thm:rmk-riesz teoremindeki teklik gereğince ölçüler eşittir.
:::

## Bir fonksiyonun ölçüsü

$U$, bir $H$ Hilbert uzayının doğrusal bir izometrisi olsun, örneğin tersinir olsun ya da olmasın bir sistemin operatörü. $f \in H$ ve $n \ge 0$ için $a(n) = \langle U^n f, f \rangle$ ve $a(-n) = \overline{a(n)}$ olsun. $U$ iç çarpımları koruduğundan bütün $j, k \ge 0$ için $\langle U^j f, U^k f \rangle = a(j - k)$'dir. Demek ki
$$ \sum_{j,k<N} c_j \overline{c_k} \, a(j - k) = \Big\lVert \sum_{j<N} c_j U^j f \Big\rVert^2 \ge 0 , $$ {#eq:kpm-positive}
ve liste pozitif tanımlıdır. $U$ üniterse $\langle U^n f, f \rangle = a(n)$ negatif $n$ için de geçerlidir.

::: definition def:kpm-spectral-measure (Fonksiyonun spektral ölçüsü)
$f \in L^2(\mu)$ olsun. $\mathbb{T}$ üzerinde, bütün $n \ge 0$ için $\hat\sigma_f(n) = \langle U^n f, f \rangle$ olan $\sigma_f$ ölçüsüne $f$ için **fonksiyonun spektral ölçüsü** (spectral measure of a function) denir. Bir $U$ izometrisi olan bir Hilbert uzayının bir $f$ vektörü için $\sigma_f$'yi aynı biçimde tanımlarız.
:::

$\sigma_f$'nin kütlesi $\lVert f \rVert^2$'dir (@exr:kpm-mass). $Uf = e^{2\pi i a}f$ ise $\sigma_f = \lVert f \rVert^2 \delta_a$'dır.

::: example ex:kpm-first-measures (Dört sistem)
1. $T$, $\alpha$ kadar dönme ve $f = \sum_k c_k e_k$ olsun. O zaman $\langle U^n f, f \rangle = \sum_k \lvert c_k \rvert^2 e^{2\pi i n k\alpha}$ ve $\sigma_f = \sum_k \lvert c_k \rvert^2 \delta_{k\alpha}$ olur. $\alpha = \frac14$ için yalnızca dört nokta ortaya çıkar. $\frac j4$ noktasının kütlesi $\sum_{k \equiv j \bmod 4} \lvert c_k \rvert^2$'dir.
2. $T$ ikiye katlama dönüşümü ve $k \ne 0$ ile $f = e_k$ olsun. O zaman $U^n f = e_{2^n k}$, $n \ge 1$ için $f$'ye ortogonaldir, dolayısıyla $\sigma_f = m$'dir.
3. $T$ bir Bernoulli kaydırması ve $\int f \, d\mu = 0$ ile $f(x) = u(x_0)$ olsun. $n \ge 1$ için $U^n f$ ve $f$ fonksiyonları bağımsızdır, dolayısıyla $\sigma_f = \lVert f \rVert^2 m$'dir.
4. $T$, matrisi $A$ olan kedi dönüşümü ve $k \ne 0$ ile $f = e_k$ olsun. @thm:wmx-toral teoreminin ispatı gereğince $n \ge 1$ için $(A^{\mathsf T})^n k \ne k$'dir, dolayısıyla yine $\sigma_f = m$'dir.
:::

::: example ex:kpm-markov (Bir Markov kaydırması)
@ex:mps-markov örneğindeki, satırları $(0.9, 0.1)$ ve $(0.5, 0.5)$ olan matrisi ve $\pi = (\frac56, \frac16)$'yı alın. $f = 1_{[1]} - \frac16$ olsun. @ex:wmx-markov örneğinde $P^n = \Pi + 0.4^n(1 - \Pi)$ bulmuştuk, dolayısıyla $\hat\sigma_f(n) = \pi_1 (P^n)_{11} - \pi_1^2 = \frac{5}{36} \, 0.4^{\lvert n \rvert}$'dir. Bu sayıların toplamı sonludur, dolayısıyla $\sigma_f$'nin şu sürekli yoğunluğu vardır:
$$ \sum_{n \in \mathbb{Z}} \tfrac{5}{36} \, 0.4^{\lvert n \rvert} e^{-2\pi i n x} = \tfrac{5}{36} \cdot \frac{0.84}{1.16 - 0.8 \cos 2\pi x} . $$ {#eq:kpm-markov-density}
Bu, iki geometrik serinin toplamıdır. Yoğunluk, $x = \frac12$'deki $0.0595$ ile $x = 0$'daki $0.3241$ arasındadır (@fig:kpm-spectral-measure). Düşük frekansların ağırlığı daha büyüktür, çünkü kaydırma, bulunduğu durumda kalma eğilimindedir. Ağırlıkları $(\frac56, \frac16)$ olan Bernoulli kaydırması üzerinde aynı fonksiyonun yoğunluğu $\frac{5}{36}$ sabitidir.
:::

::: figure fig:kpm-spectral-measure {fig=n16-kpm-spectral-measure width=0.95}
Markov kaydırması üzerinde $1_{[1]} - \frac16$ fonksiyonu. Solda: $\frac{5}{36} \, 0.4^n$ katsayıları. Sağda: spektral ölçüsünün yoğunluğu. Kesikli çizgi, yoğunluğun $\frac{5}{36}$ ortalamasıdır.
:::

::: check chk:kpm-herglotz
1. Hangi ölçünün katsayıları bütün $n$ için $a(n) = 1$'dir?
2. $\hat\sigma(0) = 1$ ve $\hat\sigma(1) = 2$ olan bir ölçü neden olamaz?
3. İkiye katlama dönüşümü ve $f = e_1 + e_2$ için $\sigma_f$'yi bulun.
:::
