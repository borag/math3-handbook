---
title: İnterpolasyonun hatası
source: content/C1-numerical-analysis/03-interpolation/04-itp-error.md
source_hash: "42f077e5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$e^{x}$ fonksiyonunu $0, \frac{1}{4}, \frac{1}{2}, \frac{3}{4}, 1$ noktalarında interpole edin. $[0, 1]$ üzerindeki en büyük hata $5.3 \cdot 10^{-5}$ olur. Bu sayı nereden gelir ve 20 nokta daha iyi sonuç verir mi? Hata formülü iki soruyu da yanıtlar. Formül, Taylor kalanıyla (@thm:taylor-lagrange) aynı biçimdedir. Tek fark, $(x - a)^{n + 1}$ yerine düğüm polinomunun bulunmasıdır.

## Hata formülü

::: theorem thm:itp-error (Polinom interpolasyonunun hatası) {lean="none: the proof needs Rolle's theorem n + 1 times for the function of the error, and it is long"}
$f \in C^{n + 1}[a, b]$ olsun, $x_0, \dots, x_n$ noktaları $[a, b]$ aralığının farklı noktaları olsun ve $p_n \in \mathcal{P}_n$ polinomu $f$'yi bu noktalarda interpole etsin. Her $x \in [a, b]$ için, $x$'i ve düğümleri içeren en küçük aralıkta öyle bir $\xi$ vardır ki
$$ f(x) - p_n(x) = \frac{f^{(n + 1)}(\xi)}{(n + 1)!} \, \ell(x) . $$ {#eq:itp-error}
:::

::: proof
Bir düğümde iki taraf da $0$'dır. Değilse $x$'i $x_{n + 1}$ düğümü olarak ekleyin. Newton biçimine (@prop:itp-newton) göre $x_0, \dots, x_n, x$ noktalarındaki interpolasyon polinomu $p_n(t) + f[x_0, \dots, x_n, x] \, \ell(t)$ olur ve $t = x$ için $f(x)$'e eşittir. Böylece $f(x) - p_n(x) = f[x_0, \dots, x_n, x] \, \ell(x)$ bulunur ve @thm:itp-divided-mean ile bölünmüş fark $f^{(n + 1)}(\xi)/(n + 1)!$ ile değiştirilir.
:::

$[a, b]$ üzerindeki en büyük değerleri alırsak şu sınırı elde ederiz:
$$ \lVert f - p_n \rVert_\infty \le \frac{\lVert f^{(n + 1)} \rVert_\infty}{(n + 1)!} \, \lVert \ell \rVert_\infty . $$ {#eq:itp-error-bound}
Birinci çarpan yalnızca $f$'ye bağlıdır, ikincisi yalnızca düğümlere bağlıdır. Teorem için bir karşı örnek: $[-1, 1]$ üzerinde $f(x) = \lvert x \rvert$ için teorem hiçbir şey söylemez, çünkü $f'$ fonksiyonu $0$'da yoktur. @sec:itp-runge, iyi düğümlerde hatanın yine de $0$'a yakınsadığını gösterir, ama yalnızca $1/n$ hızıyla.

## Eşit aralıklı düğümler

::: proposition prop:itp-ell-equispaced (Eşit aralıklı düğümlerin düğüm polinomu) {lean="none: the proof is long: a count of the factors of the node polynomial on each subinterval"}
$h = (b - a)/n$ olmak üzere $x_j = a + jh$, $j = 0, \dots, n$ düğümleri ve $x \in [a, b]$ için
$$ \lvert \ell(x) \rvert \le \frac{n! \, h^{n + 1}}{4} . $$
:::

::: proof
$x \in [x_i, x_{i + 1}]$ olsun. O zaman $\lvert (x - x_i)(x - x_{i + 1}) \rvert \le h^2/4$ olur. $k < i$ için $\lvert x - x_k \rvert \le (i + 1 - k) h$ ve $k > i + 1$ için $\lvert x - x_k \rvert \le (k - i) h$ olur. Böylece $\lvert \ell(x) \rvert \le \frac{h^2}{4} h^{n - 1} (i + 1)! \, (n - i)!$ bulunur. Son olarak $(i + 1)! \, (n - i)! = (n + 1)!/\binom{n + 1}{i + 1} \le n!$ olur, çünkü binom katsayısı en az $n + 1$'dir.
:::

$[0, 1]$ üzerinde $e^{x}$ için, $n = 4$ iken @eq:itp-error-bound ve önerme $e/(4 \cdot 5 \cdot 4^{5}) = 1.3 \cdot 10^{-4}$ verir. Gerçek hata ise $5.3 \cdot 10^{-5}$'tir. $n = 19$ için sınır $10^{-27}$'nin altındadır: $e^{x}$ fonksiyonunun her türevi en çok $e$'dir ve $(n + 1)!$ baskın gelir. Runge fonksiyonunda türevler $n! \, 5^{n}$ gibi büyür ve sınır sonsuza ıraksar.

## Hata nerede toplanır

@prop:itp-ell-equispaced içindeki sınır uçlardaki aralıklardan gelir. Ortada $\lvert \ell \rvert$ çok daha küçüktür. @fig:itp-node-polynomial içindeki resim bunu 12 düğüm için gösterir.

::: figure fig:itp-node-polynomial {fig=c1-itp-node-polynomial width=0.9}
$[-1, 1]$ üzerinde düğüm polinomunun $\lvert \ell(x) \rvert$ büyüklüğü, 10'un kuvvetleriyle ölçeklenmiş eksende: 12 eşit aralıklı düğüm (siyah) ve 12 Chebyshev noktası (vurgulu) için. Eşit aralıklı yaylar ortada $3 \cdot 10^{-5}$ değerinden uç aralıklarda $6 \cdot 10^{-3}$ değerine çıkar. Ortadaki en yüksek Chebyshev yayı $2^{-10} \approx 10^{-3}$ değerine ulaşır ve yaylar uçlara doğru alçalır.
:::

Potansiyel teorisi bunu kesin hâle getirir [@trefethen2019, Bölüm 12]. $[-1, 1]$ içinde $n + 1$ eşit aralıklı düğüm ve düğümler arasında bir $x$ için $\lvert \ell(x) \rvert$, $e^{n \phi(x)}$ gibi davranır. Burada
$$ \phi(x) = \frac{1}{2} \int_{-1}^{1} \log \lvert x - t \rvert \, dt = \frac{(1 + x) \log(1 + x) + (1 - x) \log(1 - x)}{2} - 1 . $$
Böylece $\phi(0) = -1$ ve $\phi(\pm 1) = \log 2 - 1$ olur: uç aralıklar ortayı yaklaşık $2^{n}$ çarpanıyla geçer. Aynı formül karmaşık $x$ için, $f$'nin analitik olması gereken bölgeyi verir. Eşit aralıklı düğümlerde interpolasyon, $f$ fonksiyonu $x$'ten geçen $\phi$ seviye eğrisinin içinde analitikse $x$ noktasında yakınsar. Runge fonksiyonunun $\pm i/5$ noktalarında kutupları vardır ve $\phi(i/5) = \phi(0.7267)$ olur. Bu yüzden interpolasyon polinomları $\lvert x \rvert < 0.7267$ için yakınsar, ötesinde ıraksar. Chebyshev noktaları için ilgili potansiyel $[-1, 1]$ üzerinde sabittir. Bu yüzden hiçbir yay bir başkasını $n$ ile üstel olarak büyüyen bir çarpanla geçmez ve her yerde $\lvert \ell(x) \rvert \le 2^{1 - n}$ olur.

::: pitfall pit:itp-error-unknown
@eq:itp-error-bound sınırı, çoğu zaman bilinmeyen $\lVert f^{(n + 1)} \rVert_\infty$ değerini ister. Küçük bir $\lVert \ell \rVert_\infty$ değerini küçük bir hata sanmayın: $n + 1$. mertebeden türevler, Runge fonksiyonunda olduğu gibi, $(n + 1)!$ değerinden daha hızlı büyüyebilir.
:::

::: check chk:itp-error
1. $f$ fonksiyonunun $x_0$ ile $x_1 = x_0 + h$ arasındaki doğrusal interpolasyonunun hatasını $\lVert f'' \rVert_\infty$ ile sınırlayın.
2. $\sin$ fonksiyonunun $0, \frac{\pi}{4}, \frac{\pi}{2}$ noktalarındaki ikinci dereceden interpolasyon polinomunun hatasını sınırlamak için @eq:itp-error ve @prop:itp-ell-equispaced kullanın.
3. $f \in \mathcal{P}_{n + 1}$ için hata formülü neden kesindir? Burada $f^{(n + 1)}$ sabittir.
:::
