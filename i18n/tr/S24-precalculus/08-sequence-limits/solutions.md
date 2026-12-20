---
title: Çözümler
source: content/S24-precalculus/08-sequence-limits/solutions.md
source_hash: "575ef504"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sql-tables
1. Terimler $1, \frac32, \frac53, \frac74, \frac95$'tir. $a_n = 2 - \frac1n$ olduğu için noktalar 2 yüksekliğine doğru yükselir ve ona hiç ulaşmaz.
2. Terimler $0$, $\sqrt2 = 1.414$, $1.848$, $1.962$ ve $1.990$'dır. 2'ye yaklaşıyor gibi görünürler.
3. $x_1 = \frac12\left(2 + \frac32\right) = 1.75$ ve $x_2 = \frac12\left(1.75 + \frac{3}{1.75}\right) = 1.732\,14$. Bunlar $\sqrt3 = 1.732\,05\ldots$ sayısının yaklaşık değerleridir.
4. Yol $(L, L)$ noktasına yaklaşır. Köşeleri sırayla grafik üzerinde ve doğru üzerinde yer alır, bu yüzden yaklaştıkları nokta ikisinin de üzerindedir: $L = g(L)$.
:::

::: answer chk:sql-tends
1. $n > 300$ olduğunda $\frac3n < 0.01$ olur, bu yüzden $N = 301$.
2. $\left|\frac{n}{n + 1} - 1\right| = \frac{1}{n + 1}$ ve bu, $n + 1 > \frac{1}{\varepsilon}$ olduğunda $\varepsilon$'dan küçüktür. $N > \frac1\varepsilon - 1$ olan her doğal sayı işe yarar. $\varepsilon = 0.05$ için $n + 1 > 20$ gerekir, bu yüzden en küçük $N$ 20'dir.
3. Hayır. Dizi $L$'ye yakınsasaydı, $\varepsilon = \frac12$ ile $N$'den sonra hem 1 hem 0 terimi bulunurdu, yani $|1 - L| < \frac12$ ve $|L - 0| < \frac12$ olurdu. O zaman $1 \le |1 - L| + |L| < 1$ çıkar, bu imkânsızdır.
4. $(-1)^n$ dizisi 1 ile sınırlıdır ve limiti yoktur. $a_n = n$ dizisi sınırlı değildir.
:::

::: answer chk:sql-rules
1. $n^3$'e bölmek $\frac{5 - 1/n^2}{2 + 7/n^3} \to \frac52$ verir. $n^2$'ye bölmek $\frac{4/n + 1/n^2}{1 + 1/n^2} \to \frac01 = 0$ verir.
2. $-\frac{1}{\sqrt n} \le \frac{\cos(n^2)}{\sqrt n} \le \frac{1}{\sqrt n}$ ve @sec:sql-tends kısmında gösterildiği gibi $\frac{1}{\sqrt n} \to 0$. Sıkıştırma kuralı 0 limitini verir.
3. $\sqrt{n + 1} - \sqrt n = \frac{(n + 1) - n}{\sqrt{n + 1} + \sqrt n} = \frac{1}{\sqrt{n + 1} + \sqrt n}$ ve bu, 0 ile $\frac{1}{\sqrt n}$ arasındadır. Sıkıştırma kuralı 0 limitini verir.
4. $L = \frac{L}{2} + 3$ denkleminden $L = 6$ bulunur.
:::

::: answer chk:sql-growth
1. $n \ge 5$ için $n^2 - 10n$ arttığından, $n > 5 + \sqrt{1025} = 37.02\ldots$ olduğunda $n^2 - 10n > 1000$ olur. Yani $N = 38$: $38^2 - 380 = 1064$, oysa $37^2 - 370 = 999$.
2. Oran $\frac{(n + 1)^3}{3^{n+1}} \cdot \frac{3^n}{n^3} = \frac13\left(1 + \frac1n\right)^3 \to \frac13 < 1$ olur.
3. @prop:sql-ladder gereğince $k = 100$ ve $b = 1.01$ ile $1.01^n$ daha hızlı büyür. Yine de $n = 100$ için $n^{100} = 10^{200}$ iken $1.01^{100} = 2.70\ldots$ olur.
4. Dizinin bir $L$ limiti vardır. @ex:sql-fixed gereğince $L = 2$.
:::

::: answer chk:sql-e
1. $\left(1 + \frac{1}{2n}\right)^{2n} = a_{2n}$, aynı dizinin bir terimidir, bu yüzden $e$'ye yakınsar. Ayrıca $\left(1 + \frac1n\right)^{n+5} = a_n\left(1 + \frac1n\right)^5 \to e \cdot 1 = e$.
2. Hata yaklaşık $\frac{e}{2n}$ kadardır ve dört ondalık basamak için hatanın $0.000\,05$'ten küçük olması gerekir. Yani $n > \frac{e}{0.0001} \approx 27\,000$.
3. $\frac{1}{8! \cdot 8} = 3.1 \cdot 10^{-6}$ fazla büyüktür, $\frac{1}{9! \cdot 9} = 3.1 \cdot 10^{-7}$ ise yeterince küçüktür. Yani $n = 9$.
4. $p_4 = 4 \cdot \frac{\sqrt2}{2} = 2\sqrt2 = 2.828$ ve $p_8 = 8\sin\frac{\pi}{8} = 3.061$. Alt sınırlar $\pi - \frac{\pi^3}{32} = 2.173$ ve $\pi - \frac{\pi^3}{128} = 2.899$'dur ve her iki değer de sınırla $\pi$ arasında yer alır.
:::

## Alıştırmalar

::: solution exr:sql-terms
(a) $0, \frac13, \frac12, \frac35, \frac23$. $a_n = 1 - \frac{2}{n + 1}$ olduğu için noktalar 1'e doğru yükselir. (b) $-2, 4, -8, 16, -32$: noktalar iki yana sıçrar ve büyür, bu yüzden limit yoktur. (c) $-1, 1, -1, 1, -1$: bu $(-1)^n$ dizisidir, limiti yoktur. (d) $d_n = 1 + \frac{(-1)^n}{n}$ dizisi $0, \frac32, \frac23, \frac54, \frac45$ değerlerini verir. Bunlar 1'in çevresinde sıçrar ve ona yaklaşır.
:::

::: solution exr:sql-find-n
$n > 200$ olduğunda $|a_n - 1| = \frac{2}{n} < 0.01$ olur, bu yüzden $N = 201$. Her $\varepsilon > 0$ için $N > \frac{2}{\varepsilon}$ olan bir doğal sayı, her $n \ge N$ için $\frac2n \le \frac2N < \varepsilon$ verir. Yani $a_n \to 1$.
:::

::: solution exr:sql-rational
(a) $n$'ye bölün: $\frac{7 - 2/n}{3 + 4/n} \to \frac73$. (b) $n^3$'e bölün: $\frac{1/n + 1/n^3}{2 - 1/n^2} \to 0$. (c) $\frac{4n^2 + 4n + 1}{n^2 + 5} \to 4$. (d) $\frac{n^3}{n^2 + 1} = n - \frac{n}{n^2 + 1} > n - 1$ ve bu her sınırı aşacak biçimde büyür, bu yüzden limit yoktur.
:::

::: solution exr:sql-cobweb-draw
0'dan başlayınca: $0, 1, 1.5, 1.75, 1.875$. 4'ten başlayınca: $4, 3, 2.5, 2.25, 2.125$. İkisi de, $y = \frac{x}{2} + 1$ doğrusunun $y = x$ doğrusuyla kesiştiği 2'ye yaklaşır. Birinci örümcek ağı aşağıdan bir merdiven çıkar, ikincisi yukarıdan bir merdiven iner. $x_{n+1} - 2 = \frac{x_n}{2} - 1 = \frac{x_n - 2}{2}$ olduğu için $x_n - 2 = \frac{x_0 - 2}{2^n}$ elde ederiz ve bu, @thm:gsq-size gereğince 0'a yakınsar.
:::

::: solution exr:sql-heron5
$x_1 = 2.25$, $x_2 = 2.236\,111$ ve $x_3 = 2.236\,067\,978$. Sırasıyla 1, 3 ve 9 ondalık basamağı doğru verirler. $0.014$, $4.3 \cdot 10^{-5}$ ve $4 \cdot 10^{-10}$ hataları $x_{n+1} - \sqrt5 = \frac{(x_n - \sqrt5)^2}{2x_n}$ kuralına uyar.
:::

::: solution exr:sql-sign
$L < 0$ olsun ve $\varepsilon = -L > 0$ alın. Bir $N$'den sonra $|a_n - L| < -L$ olur, yani $a_n < L + (-L) = 0$. Bu $a_n \ge 0$ ile çelişir. Demek ki $L \ge 0$. İkinci kısım için $b_n - a_n \ge 0$ ve @thm:sql-rules gereğince $b_n - a_n \to B - A$, yani $B - A \ge 0$. $a_n = 0$ ve $b_n = \frac1n$ ile her $n$ için $a_n < b_n$ olur ama iki limit de 0'dır.
:::

::: solution exr:sql-squeeze-use
(a) $\frac{1}{n^2} \le \frac{2 + \sin n}{n^2} \le \frac{3}{n^2}$, bu yüzden limit 0'dır. (b) Terimler $-\frac{1}{\sqrt n}$ ile $\frac{1}{\sqrt n}$ arasındadır, bu yüzden limit 0'dır. (c) $1 - \frac1n \le \frac{n + \cos n}{n} \le 1 + \frac1n$, bu yüzden limit 1'dir. (d) $\frac{10n}{3} - 1 < \lfloor \frac{10n}{3} \rfloor \le \frac{10n}{3}$, bu yüzden terimler $\frac{10}{3} - \frac1n$ ile $\frac{10}{3}$ arasındadır ve limit $\frac{10}{3}$'tür.
:::

::: solution exr:sql-conjugate
$$ \sqrt{n^2 + n} - n = \frac{(n^2 + n) - n^2}{\sqrt{n^2 + n} + n} = \frac{n}{\sqrt{n^2 + n} + n} = \frac{1}{\sqrt{1 + \frac1n} + 1}. $$
@prop:sql-inside gereğince $\sqrt{1 + \frac1n} \to 1$, bu yüzden limit $\frac12$'dir. “İkisi de yaklaşık $n$” savı hatanın büyüklüğünü yok sayar. İki sayı da büyüktür ve $n$'ye göre küçük bir hata yine de $\frac12$ olabilir. Gerçekte $\sqrt{n^2 + n}$ sayısı $n + \frac12$'ye yakındır.
:::

::: solution exr:sql-infinity
$n \ge 4$ için $n^2 - 3n = n(n - 3) \ge n$. Bir $M$ düzeyi verildiğinde, $N \ge 4$ ve $N > M$ olan bir doğal sayı alın. O zaman her $n \ge N$ için $n^2 - 3n \ge n \ge N > M$ olur. İkinci dizi için $(n + 1)(n - 1) + 2 = n^2 + 1$, bu yüzden $\frac{n^2 + 1}{n + 1} = n - 1 + \frac{2}{n + 1} > n - 1$ ve bu, her $n > M + 1$ için $M$'nin üstündedir.
:::

::: solution exr:sql-geometric
$S_n = \frac{a}{1 - r} - \frac{a}{1 - r}\,r^n$. $|r| < 1$ olduğu için @thm:gsq-size teoremi ve sıkıştırma kuralı gereğince $r^n \to 0$. @thm:sql-rules teoreminin 1. ve 2. maddeleri gereğince $S_n \to \frac{a}{1 - r} - 0 = \frac{a}{1 - r}$.
:::

::: solution exr:sql-compare
(a) $\log_2 n$, $\sqrt n$, $n^3$, $1.5^n$, $3^n$, $n!$, $n^n$. İlk çift için $2^k \le n < 2^{k+1}$ olan $k$'yı alın: o zaman $\frac{\log_2 n}{\sqrt n} < \frac{k + 1}{(\sqrt2)^k}$ ve bu, @prop:sql-ladder gereğince $b = \sqrt2$ ile 0'a yakınsar. Ayrıca $\frac{1.5^n}{3^n} = \left(\frac12\right)^n \to 0$. Öbür adımlar @prop:sql-ladder önermesindedir. (b) $\frac{n^5}{2^n} \to 0$, bu yüzden @prop:sql-reciprocal gereğince $\frac{2^n}{n^5} \to \infty$. $\frac{10^n}{n!} \to 0$. Ayrıca $\frac{n^2 \cdot 2^n}{3^n} = \frac{n^2}{1.5^n} \to 0$.
:::

::: hint exr:sql-nth-root
$(1 + d_n)^n$ binom açılımının bütün terimleri en az 0'dır. Yalnızca $\binom{n}{2} d_n^2$ terimini tutun.
:::

::: solution exr:sql-nth-root
$n \ge 2$ için binom teoremi $n = (1 + d_n)^n \ge \binom{n}{2} d_n^2 = \frac{n(n - 1)}{2}\,d_n^2$ verir. Yani $d_n^2 \le \frac{2}{n - 1}$ ve $0 \le d_n \le \sqrt{\frac{2}{n - 1}}$. Sağ taraf @prop:sql-inside gereğince 0'a yakınsar, bu yüzden sıkıştırma kuralıyla $d_n \to 0$ ve $n^{1/n} = 1 + d_n \to 1$.
:::

::: hint exr:sql-nested
$a < b$ ise $\sqrt{2 + a} < \sqrt{2 + b}$ olur ve $b < 2$ ise $\sqrt{2 + b} < 2$ olur.
:::

::: solution exr:sql-nested
$n = 1$ için: $x_1 = 1$ ve $x_2 = \sqrt3 = 1.73$, yani $1 \le x_1 < x_2 < 2$. $1 \le x_n < x_{n+1} < 2$ ise $x_{n+2} = \sqrt{2 + x_{n+1}} > \sqrt{2 + x_n} = x_{n+1}$ ve $x_{n+2} < \sqrt{2 + 2} = 2$. Ayrıca $x_{n+1} > x_n \ge 1$. Tümevarımla önerme her $n$ için doğrudur. Dizi artandır ve 2 ile üstten sınırlıdır, bu yüzden @thm:sql-monotone gereğince bir limiti vardır ve @ex:sql-fixed gereğince limit 2'dir. $x_1 = 3$ ile başlarsak $3, \sqrt5 = 2.236, 2.058, \dots$ terimleri azalır ve 2'nin üstünde kalır; bu, eşitsizlikleri ters çevirerek aynı tümevarımla gösterilir. Yine 2'ye yakınsarlar.
:::

::: hint exr:sql-e-squared
$\left(1 + \frac1n\right)^{2n} = a_n \cdot a_n$ ve $\left(1 + \frac{1}{2n}\right)^{n} = \sqrt{a_{2n}}$.
:::

::: solution exr:sql-e-squared
Çarpım kuralı gereğince $a_n^2 \to e^2$. İkincisi için $\varepsilon > 0$ olsun ve $n \ge N$ için $|a_n - e| < \varepsilon$ olacak biçimde $N$ alın. $n \ge N$ için $2n \ge N$ de olur, bu yüzden $|a_{2n} - e| < \varepsilon$. Böylece $a_{2n} \to e$. $\left(1 + \frac{1}{2n}\right)^{n} = \sqrt{a_{2n}}$ olduğundan @prop:sql-inside limiti $\sqrt{e} = 1.648\ldots$ verir.
:::

::: hint exr:sql-fibonacci
$\frac{F_{n+2}}{F_{n+1}} = \frac{F_{n+1} + F_n}{F_{n+1}}$. Eşitsizlik için $r_{n+1} - \varphi = \frac{1}{r_n} - \frac{1}{\varphi}$ ifadesini ortak paydada yazın.
:::

::: solution exr:sql-fibonacci
$r_{n+1} = \frac{F_{n+1} + F_n}{F_{n+1}} = 1 + \frac{F_n}{F_{n+1}} = 1 + \frac{1}{r_n}$ ve $F_{n+1} \ge F_n$ olduğu için $r_n \ge 1$. O zaman
$$ |r_{n+1} - \varphi| = \left|\frac{1}{r_n} - \frac{1}{\varphi}\right| = \frac{|\varphi - r_n|}{r_n\varphi} \le \frac{|r_n - \varphi|}{\varphi}. $$
Tümevarımla $|r_n - \varphi| \le \frac{|r_1 - \varphi|}{\varphi^{n-1}}$. $\frac{1}{\varphi} = 0.618 < 1$ olduğu için sağ taraf @thm:gsq-size gereğince 0'a yakınsar ve $r_n \to \varphi$.
:::

::: hint exr:sql-outside
$\tan\frac{\pi}{n} = \frac{\sin(\pi/n)}{\cos(\pi/n)}$ yazın, böylece $q_n = \frac{p_n}{\cos(\pi/n)}$ olur.
:::

::: solution exr:sql-outside
$q_6 = 6\tan\frac{\pi}{6} = \frac{6}{\sqrt3} = 2\sqrt3 = 3.464$ ve $q_{96} = 3.142\,71$, bu da $3\frac17 = 3.142\,857$'den küçüktür. $\frac{\pi}{n} \to 0$ olduğu için @prop:sql-inside $\cos\frac{\pi}{n} \to \cos 0 = 1$ verir. @prop:sql-pi önermesinden gelen $p_n \to \pi$ ile bölüm kuralı $q_n = \frac{p_n}{\cos(\pi/n)} \to \frac{\pi}{1} = \pi$ verir.
:::

::: hint exr:sql-cesaro
$\varepsilon$ verildiğinde, $n > N$ için $|a_n| < \frac{\varepsilon}{2}$ olacak biçimde $N$ seçin. Toplamı, toplamı sabit bir sayı olan ilk $N$ terim ve geri kalanlar olarak ikiye ayırın.
:::

::: solution exr:sql-cesaro
$\varepsilon > 0$ olsun, $N$'yi ipucundaki gibi seçin ve $C = |a_1| + \dots + |a_N|$ alın. $n > N$ için
$$ |m_n| \le \frac{C}{n} + \frac{|a_{N+1}| + \dots + |a_n|}{n} < \frac{C}{n} + \frac{n - N}{n} \cdot \frac{\varepsilon}{2} < \frac{C}{n} + \frac{\varepsilon}{2}. $$
$n > \frac{2C}{\varepsilon}$ için ayrıca $\frac{C}{n} < \frac{\varepsilon}{2}$, bu yüzden $|m_n| < \varepsilon$. $a_n \to L$ ise bunu $a_n - L \to 0$ dizisine uygulayın: $a_k - L$ terimlerinin ortalaması $m_n - L$'dir, bu yüzden $m_n \to L$. $a_n = (-1)^n$ için $m_n$, $-\frac1n$ ya da 0'dır, bu yüzden $m_n \to 0$ olur, oysa $a_n$'nin limiti yoktur.
:::

::: hint exr:sql-sine-button
Bir basıştan sonra $x_1$, $[-1, 1]$ içindedir. $0 < x_1 \le 1$ için terimlerin azaldığını ve pozitif kaldığını gösterin ve @thm:sql-monotone teoremini kullanın. $x_1 < 0$ için $\sin(-x) = -\sin x$ özelliğini kullanın.
:::

::: solution exr:sql-sine-button
$x_1 = \sin x_0$, $[-1, 1]$ içindedir. $x_1 = 0$ ise sonraki bütün terimler 0'dır. $0 < x_1 \le 1$ ise tümevarımla $0 < x_{n+1} = \sin x_n < x_n \le 1$. Terimler azalır ve 0 ile alttan sınırlıdır, bu yüzden $[0, 1]$ içinde bir $L$ limitleri vardır ve @ex:sql-fixed örneğindeki gibi $\sin L = L$ olur. $L > 0$ ise $\sin L < L$ olur, bu yüzden $L = 0$. $x_1 < 0$ ise terimler, $-x_1$'den başlayan terimlerin negatifleridir ve onlar da 0'a yakınsar.

Kosinüs düğmesinde her basış hatayı en fazla $\sin 1 < 1$ ile çarpar, bu yüzden hata geometrik bir dizi gibi azalır. Sinüs düğmesinde ise @thm:nfo-sinc gereğince $\frac{x_{n+1}}{x_n} = \frac{\sin x_n}{x_n}$ oranı $\cos x_n$ ile 1 arasındadır, bu yüzden 1'e yakınsar. 1'in altında sabit bir çarpan yoktur ve terimler 0'a doğru sürünür: 100 basıştan sonra hâlâ $0.17$ büyüklüğündedirler.
:::
