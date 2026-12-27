---
title: Tek bir determinantla gerçek durum
source: content/T8-diophantine-approximation/05-gelfond-schneider/04-dgsc-real.md
source_hash: "607761e5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\alpha > 0$, $\alpha \neq 1$ olan bir gerçek cebirsel sayı, $\beta$ da irrasyonel olan bir gerçek cebirsel sayı olsun. Bu kısımda $\alpha^\beta$, pozitif $e^{\beta\log\alpha}$ sayısıdır. Bu sayının aşkın olduğunu ispatlıyoruz.

$\gamma = \alpha^\beta$ sayısının cebirsel olduğunu varsayalım. $T_0, T_1, S \geq 2$, $T_0T_1 = S^2$ koşulunu sağlayan tam sayılar olsun ve $L = S^2$ olsun. Şu $L$ fonksiyonu alıyoruz:
$$ f_{ij}(x) = x^i\alpha^{jx} \qquad (0 \leq i < T_0, \ 0 \leq j < T_1) $$ {#eq:dgsc-functions}
Ayrıca $0 \leq s, t < S$ olmak üzere $L$ tane $\xi = s + t\beta$ noktasını alıyoruz. Bu noktalar birbirinden farklıdır. $t \neq t'$ iken $s + t\beta = s' + t'\beta$ olsaydı, $\beta = (s' - s)/(t - t')$ rasyonel olurdu. $t = t'$ ise $s = s'$ olur. @fig:dgsc-points bu noktaları gösteriyor. Bütün değerler cebirseldir:
$$ f_{ij}(s + t\beta) = (s + t\beta)^i\alpha^{js}\gamma^{jt} . $$ {#eq:dgsc-values}

::: figure fig:dgsc-points {fig=t8-dgsc-points width=0.9}
$0 \leq s, t \leq 3$ olmak üzere $16$ tane $s + t\sqrt2$ noktası. Her satırda $t$'nin bir değeri vardır. Alttaki doğruda bütün noktalar bir aradadır ve hiçbir ikisi çakışmaz.
:::

$\Delta$, elemanları $f_{ij}(\xi)$ olan $L \times L$ matrisin determinantı olsun. $L$ fonksiyonun $L$ noktadaki değerlerinin determinantına **interpolasyon determinantı** (interpolation determinant) denir. Planın dört adımı vardır.

1. $\Delta$ determinantı bir sayı cisminin elemanıdır.
2. Sıfır değildir, çünkü fonksiyonların az sayıda ortak gerçek sıfırı vardır.
3. Küçüktür, çünkü $0$'da yüksek mertebeden bir sıfırı olan bir analitik fonksiyonun $1$'deki değeridir.
4. Liouville eşitsizliği gereğince o kadar da küçük değildir.

Bu, Laurent'ın yöntemidir [@laurent1994]. Daha eski ispatlar Siegel lemması ile bir yardımcı fonksiyon kurar. Burada böyle bir fonksiyona gerek yoktur.

## Sıfır değil

Gerçek sıfırları katlılıklarıyla sayıyoruz. Bir fonksiyonun kendisi ve ilk $m - 1$ türevi $x$'te sıfırsa, fonksiyonun $x$'te katlılığı en az $m$ olan bir sıfırı vardır.

::: lemma lem:dgsc-real-zeros (Az sayıda gerçek sıfır) {lean="none: Mathlib has Rolle's theorem but no count for exponential polynomials"}
$w_1, \dots, w_k$ birbirinden farklı gerçek sayılar, $P_1, \dots, P_k$ da gerçek katsayılı, sıfırdan farklı polinomlar olsun, $k \geq 1$. $D = \sum_j(1 + \deg P_j)$ olsun. O zaman
$$ F(x) = P_1(x)e^{w_1x} + \dots + P_k(x)e^{w_kx} $$
fonksiyonunun, katlılıklarıyla sayıldığında, en çok $D - 1$ gerçek sıfırı vardır.
:::

::: proof
$D$ üzerinde tümevarım kullanıyoruz. $D = 1$ ise $c \neq 0$ olmak üzere $F(x) = ce^{w_1x}$ olur ve hiç sıfır yoktur. $D \geq 2$ olsun. $e^{-w_1x}$ çarpanı ne sıfırları ne de katlılıklarını değiştirir. Bu yüzden $w_1 = 0$ varsayabiliriz ve o zaman öbür $w_j$ sayıları $0$ değildir. Şu eşitlik vardır:
$$ F'(x) = P_1'(x) + \sum_{j \geq 2}\bigl(P_j' + w_jP_j\bigr)(x)\,e^{w_jx} . $$
$j \geq 2$ için $P_j' + w_jP_j$ polinomunun derecesi $P_j$'nin derecesidir. $\deg P_1 \geq 1$ ise $P_1'$ polinomunun derecesi bir eksiktir. $P_1$ sabitse bu terim yok olur ve $k \geq 2$'dir. Her iki durumda da $F'$, $D$ yerine $D - 1$ ile aynı türden bir fonksiyondur. Demek ki $F'$ fonksiyonunun en çok $D - 2$ sıfırı vardır.

$F$'nin katlılıklarıyla $D$ sıfırı olduğunu varsayalım. O zaman öyle $x_1 < \dots < x_r$ noktaları ve toplamı $D$ olan öyle $m_i \geq 1$ tam sayıları vardır ki $F$'nin $x_i$'de katlılığı en az $m_i$ olan bir sıfırı vardır. Türevin $x_i$'de katlılığı en az $m_i - 1$ olan bir sıfırı vardır. Rolle teoremi (@thm:rolle) gereğince türevin $r - 1$ boşluğun her birinde bir sıfırı daha vardır. Bu, $F'$ için $\sum(m_i - 1) + (r - 1) = D - 1$ sıfır verir, bu bir çelişkidir.
:::

@fig:dgsc-real-zeros içinde polinomlar $1$ ve $-x^2$'dir, dolayısıyla $D = 1 + 3 = 4$ olur ve en çok üç gerçek sıfır vardır. Bunlar $2$, $4$ ve $-0.76666\ldots$ sayılarıdır, yani sınıra ulaşılır. Karmaşık sıfırlar için böyle bir sınır yoktur: $e^x - 1$ fonksiyonunun sıfırları $2\pi ik$ sayılarıdır. Bu kısmın yönteminin gerçek $\alpha$ ve $\beta$ için olmasının nedeni budur.

::: figure fig:dgsc-real-zeros {fig=t8-dgsc-real-zeros width=0.9}
Solda: üç sıfırıyla $F(x) = 2^x - x^2$. Sağda: $1 - x^22^{-x}$ bölümünün sıfırları aynıdır. Türevinin her boşlukta bir sıfırı vardır: $0$'da ve $2/\log2 = 2.885\ldots$ noktasında.
:::

::: lemma lem:dgsc-nonzero (Determinant sıfır değildir) {lean="none: a step of the proof on paper"}
$\alpha > 0$ ve $\alpha \neq 1$ olsun, $L = T_0T_1$ olsun ve $\xi_1, \dots, \xi_L$ birbirinden farklı gerçek sayılar olsun. O zaman @eq:dgsc-functions ile verilen $L$ fonksiyonun bu noktalardaki interpolasyon determinantı sıfır değildir.
:::

::: proof
Determinant sıfırsa satırlar doğrusal bağımlıdır. Demek ki hepsi birden sıfır olmayan öyle $c_{ij}$ gerçek sayıları vardır ki $F(x) = \sum c_{ij}x^i\alpha^{jx}$ bütün $\xi_\mu$ noktalarında sıfırdır. Aynı $j$'yi içeren terimleri bir araya toplayalım. Derecesi $T_0$'dan küçük polinomlar çarpı $e^{jx\log\alpha}$ elde ederiz. $j\log\alpha$ sayıları birbirinden farklıdır, çünkü $\log\alpha \neq 0$'dır. Polinomların en çok $T_1$ tanesi sıfırdan farklıdır. Dolayısıyla $D \leq T_0T_1 = L$ olur ve $F$'nin en çok $L - 1$ gerçek sıfırı vardır. Ama $F$'nin $L$ sıfırı vardır.
:::

## Küçük

::: lemma lem:dgsc-small (Bir interpolasyon determinantı küçüktür) {lean="none: a step of the proof on paper; the maximum principle is in Mathlib"}
$f_1, \dots, f_L$ tam fonksiyonlar olsun, $\xi_1, \dots, \xi_L \in \mathbb{C}$ olsun ve $R \geq \max_\mu\lvert\xi_\mu\rvert$ olsun. $\Delta = \det\bigl(f_\nu(\xi_\mu)\bigr)$ ve $E \geq 1$ olsun. O zaman
$$ \lvert\Delta\rvert \leq E^{-L(L-1)/2}\,L!\,\prod_{\nu=1}^L\max_{\lvert z\rvert \leq ER}\lvert f_\nu(z)\rvert . $$ {#eq:dgsc-small}
:::

::: proof
Tek değişkenli $\Psi(z) = \det\bigl(f_\nu(z\xi_\mu)\bigr)$ tam fonksiyonunu ele alalım. O zaman $\Psi(1) = \Delta$ olur.

*$0$'daki sıfır.* $f_\nu(z) = \sum_na_{\nu n}z^n$ olsun. Matrisin $\nu$ numaralı satırı $\sum_na_{\nu n}z^n(\xi_1^n, \dots, \xi_L^n)$ olur. Determinant her satırda doğrusaldır. Bu yüzden $\Psi$ içindeki $z^m$ katsayısı şu sayıların toplamıdır:
$$ a_{1n_1}a_{2n_2} \cdots a_{Ln_L}\det\bigl(\xi_\mu^{n_\nu}\bigr) \qquad (n_1 + \dots + n_L = m) . $$
$n_\nu$ sayılarından ikisi eşitse bu determinantın iki satırı eşittir ve determinant sıfırdır. Hepsi birbirinden farklıysa $m \geq 0 + 1 + \dots + (L-1) = L(L-1)/2$ olur. Demek ki $\Psi$'nin $0$'da mertebesi en az $L(L-1)/2$ olan bir sıfırı vardır ya da $\Psi$ her yerde sıfırdır.

*Maksimum ilkesi.* $\Psi \neq 0$ varsayabiliriz. @prop:cif-factor gereğince, $G$ bir tam fonksiyon olmak üzere $\Psi(z) = z^{L(L-1)/2}G(z)$ olur. $\lvert z\rvert \leq E$ diskinde $\lvert G\rvert$'nin en büyük değeri çember üzerindedir (@cor:cif-maximum-boundary). Dolayısıyla
$$ \lvert\Delta\rvert = \lvert G(1)\rvert \leq \max_{\lvert z\rvert = E}\lvert G(z)\rvert = E^{-L(L-1)/2}\max_{\lvert z\rvert = E}\lvert\Psi(z)\rvert . $$
$\Psi(z)$ determinantı, her satırdan bir çarpan içeren $L!$ çarpımın toplamıdır (@thm:det-formula). $\lvert z\rvert = E$ için $\nu$ numaralı satırdan gelen çarpan, $f_\nu$'nün mutlak değeri en çok $ER$ olan bir noktadaki değeridir.
:::

::: example ex:dgsc-four-points (Dört fonksiyon ve dört nokta)
$\alpha = 2$, $\beta = \sqrt2$ ve $T_0 = T_1 = S = 2$ olsun. Fonksiyonlar $1$, $x$, $2^x$, $x2^x$, noktalar da $0$, $1$, $\sqrt2$, $1 + \sqrt2$'dir. Determinant $\Delta = 0.21512\ldots$ olur. @lem:dgsc-nonzero içinde söylendiği gibi sıfır değildir. $\Psi$'nin $0$'daki sıfırının mertebesi en az $4 \cdot 3/2 = 6$'dır. Bu yüzden $z$ küçükse, $z$'yi yarıya indirmek $\Psi(z)$'yi yaklaşık $2^6 = 64$'e bölmelidir. Değerler şunlardır:
$$ \Psi(\tfrac12) = 1.40461\ldots \cdot 10^{-3}, \quad \Psi(\tfrac14) = 1.43146\ldots \cdot 10^{-5}, \quad \Psi(\tfrac18) = 1.81042\ldots \cdot 10^{-7} . $$
Son oran $79.06\ldots$ olur. Program $\Delta$'yı aralıklarla hesaplar, dolayısıyla işareti ispatlanmıştır.
:::

## Büyük ve çelişki

::: lemma lem:dgsc-large (Determinant için Liouville eşitsizliği) {lean="none: a step of the proof on paper"}
$K = \mathbb{Q}(\alpha, \beta, \gamma)$ ve $d = [K : \mathbb{Q}]$ olsun. $b \geq 1$, $b\alpha$, $b\beta$ ve $b\gamma$ sayılarını cebirsel tam sayı yapan bir tam sayı olsun. $H \geq 1$ sayısı en az $\operatorname{house}(\alpha)$, $\operatorname{house}(\gamma)$ ve $1 + \operatorname{house}(\beta)$ kadar olsun. $\Delta \neq 0$ ise
$$ \frac{\log\lvert\Delta\rvert}{L} \geq -d(T_0 + 2T_1S)\log b - (d-1)\bigl(\log L + T_0\log(SH) + 2T_1S\log H\bigr) . $$ {#eq:dgsc-large}
:::

::: proof
@eq:dgsc-values ile verilen eleman; $\alpha$, $\beta$, $\gamma$ cinsinden tam sayı katsayılı bir polinomdur. Derecesi en çok $T_0 + 2T_1S$'dir. Bu yüzden $b^{T_0 + 2T_1S}$ çarpı eleman bir cebirsel tam sayıdır ve $b^{L(T_0 + 2T_1S)}\Delta$ da öyledir. $K$'nin bir gömmesi, elemanı mutlak değeri en çok $(SH)^{T_0}H^{2T_1S}$ olan bir sayıya gönderir, çünkü $\lvert s + t\sigma(\beta)\rvert \leq SH$ olur. Determinantta, her biri $L$ elemanın çarpımı olan $L! \leq L^L$ çarpım vardır. Dolayısıyla $\operatorname{house}(\Delta) \leq \bigl(L(SH)^{T_0}H^{2T_1S}\bigr)^L$ olur. Şimdi @lem:dgsc-liouville sonucunu kullanalım.
:::

::: proposition prop:dgsc-real-case (Gerçek durum) {lean="none: not in Mathlib"}
$\alpha > 0$ ve $\beta$, $\alpha \neq 1$ ve $\beta$ irrasyonel olmak üzere gerçek cebirsel sayılar olsun. O zaman pozitif $\alpha^\beta$ sayısı aşkındır.
:::

::: proof
$\gamma = \alpha^\beta$ sayısının cebirsel olduğunu varsayalım. $E = e$ ve $R = S(1 + \lvert\beta\rvert)$ alalım. $\lvert z\rvert \leq eR$ için $\lvert f_{ij}(z)\rvert \leq (eR)^{T_0}e^{T_1eR\lvert\log\alpha\rvert}$ olur. $L! \leq L^L$ ile birlikte @lem:dgsc-small şunu verir:
$$ \frac{\log\lvert\Delta\rvert}{L} \leq -\frac{L-1}{2} + \log L + T_0\log(eR) + eT_1R\lvert\log\alpha\rvert . $$ {#eq:dgsc-upper}
@lem:dgsc-nonzero gereğince $\Delta \neq 0$'dır, dolayısıyla @eq:dgsc-large de doğrudur. Şimdi bir $n \geq 2$ tam sayısı için şu seçimi yapalım:
$$ S = n^2, \qquad T_0 = n^3, \qquad T_1 = n, \qquad L = n^4 . $$ {#eq:dgsc-choice}
O zaman $T_0T_1 = S^2 = L$ olur. $T_0$ ve $T_1S$ sayılarının her ikisi de $n^3$'tür ve $\log S = 2\log n$'dir. İki sınır birlikte şunu verir:
$$ \frac{n^4 - 1}{2} \leq Cn^3\log n $$
Burada $C$; $\alpha$, $\beta$, $d$, $b$ ve $H$'ye bağlı olan ama $n$'ye bağlı olmayan bir sabittir. Bu, büyük $n$ için yanlıştır.
:::

@eq:dgsc-choice ile verilen seçim bir uzlaşmadır. Kazanç, üsteki $L/2$'dir. Maliyetler, $x$'in kuvvetlerinden gelen $T_0\log S$ ile üstel fonksiyonlardan gelen $T_1S$'dir. Her ikisi de $L = T_0T_1 = S^2$'den küçük olmalıdır. Bu yüzden $T_1$, $\log S$'den büyük ve $S$'den küçük olmalıdır.

::: example ex:dgsc-large-n (Büyük ne kadar büyüktür?)
$\alpha = 2$ ve $\beta = \sqrt2$ olsun. $\gamma = 2^{\sqrt2}$ sayısının, derecesi $4$ olan bir $K$ cisminde $\operatorname{house}(\gamma) \leq 3$ koşulunu sağlayan bir cebirsel tam sayı olduğunu varsayalım. O zaman $b = 1$ ve $H = 3$ alınabilir. Tablo, $\frac1L\log\lvert\Delta\rvert$ için iki sınırı veriyor.

| $n$ | $L$ | alt sınır @eq:dgsc-large | üst sınır @eq:dgsc-upper |
| --- | --- | --- | --- |
| $10$ | $10^4$ | $-2.3731 \cdot 10^4$ | $6.045 \cdot 10^3$ |
| $50$ | $6\,250\,000$ | $-4.1700 \cdot 10^6$ | $-1.3432 \cdot 10^6$ |
| $100$ | $10^8$ | $-3.7519 \cdot 10^7$ | $-3.4359 \cdot 10^7$ |
| $108$ | $136\,048\,896$ | $-4.7844 \cdot 10^7$ | $-4.8128 \cdot 10^7$ |
| $200$ | $1.6 \cdot 10^9$ | $-3.3342 \cdot 10^8$ | $-6.6379 \cdot 10^8$ |

$n = 108$ iken üst sınır ilk kez alt sınırdan küçüktür. Demek ki böyle bir $\gamma$ yoktur. İspat, $10^8$'den fazla satırı olan bir determinant kullanır. Onu hiçbir zaman hesaplamayız.
:::

::: check chk:dgsc-real
1. $x^2 + (x + 1)3^x - 5^x$ için @lem:dgsc-real-zeros içindeki $D$ kaçtır ve lemma ne söyler?
2. @prop:dgsc-real-case ispatı, $\alpha$'nın gerçek olduğunu nerede kullanır?
3. $T_0 = T_1 = S$ seçimi neden bir çelişki vermezdi?
:::
