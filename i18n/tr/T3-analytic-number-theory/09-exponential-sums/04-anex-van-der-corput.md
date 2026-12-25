---
title: "Van der Corput yöntemi"
source: content/T3-analytic-number-theory/09-exponential-sums/04-anex-van-der-corput.md
source_hash: "6bc4ace5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi $f$, türevi birçok tam sayının üzerinden geçen pürüzsüz bir fonksiyon olsun. $f''$ küçükse aralığı, $f'$'nün bir tam sayıya yakın olduğu yerlerden böleriz. $f''$ küçük değilse önce $f$'nin yerine, türevleri daha küçük olan bir $f(x + h) - f(x)$ farkı koyarız.

## İkinci türev

::: theorem thm:anex-second-derivative (İkinci türev testi)
$a \le b$ ve $N \ge b - a + 1$ tam sayılar, $\lambda > 0$ ve $R \ge 1$ olsun. $f$, $[a, b]$ üzerinde iki kez türevlenebilir olsun; $[a, b]$'deki bütün $x$'ler için $\lambda \le f''(x) \le R\lambda$ ya da bütün $x$'ler için $\lambda \le -f''(x) \le R\lambda$ olsun. O zaman
$$ \Big|\sum_{n = a}^b e(f(n)) \Big| \le 3 R N \sqrt\lambda + \frac{6}{\sqrt\lambda} . $$ {#eq:anex-second-derivative}
:::

::: proof
$\lambda \ge \frac14$ ise ilk terim en az $\frac32 N$'dir ve aşikâr sınır yeter. $\lambda < \frac14$ olsun. $f$'den $-f$'ye geçmek toplamı karmaşık eşleniğine dönüştürür, bu yüzden $f'' \ge \lambda$ olsun. O zaman $f'$ kesin artandır. Ortalama değer teoremine göre değerlerinin aralığının $L$ uzunluğu en çok $R \lambda N$'dir.

$\delta = \sqrt{\lambda / \pi}$ koyun; demek ki $\delta < \frac12$'dir. Bir $k$ tam sayısı için $|f'(x) - k| < \delta$ olan noktalar, varsa, bir aralık oluşturur. $f'' \ge \lambda$ olduğundan bu aralığın uzunluğu en çok $\frac{2\delta}{\lambda}$'dır. Demek ki içinde en çok $\frac{2\delta}{\lambda} + 1$ tam sayı vardır ve orada aşikâr sınırı kullanırız. En çok $L + 1 + 2\delta \le L + 2$ tane $k$ tam sayısı ortaya çıkar.

Öbür noktalar, her birinde bir $k$ için $k + \delta \le f'(x) \le k + 1 - \delta$ olan en çok $L + 2$ aralıkta bulunur. Bunların her biri üzerinde @thm:anex-kusmin-landau en çok $\frac{2}{\pi\delta}$ verir. Bizim $\delta$'mızla hem $\frac{2\delta}{\lambda}$ hem $\frac{2}{\pi\delta}$, $\frac{2}{\sqrt{\pi\lambda}}$'ya eşittir. $1 < \frac{1}{2\sqrt\lambda}$ olduğundan toplamın mutlak değeri en çok $(R \lambda N + 2) (\frac{4}{\sqrt{\pi\lambda}} + 1) \le (R\lambda N + 2) \frac{2.8}{\sqrt\lambda}$'dır. Bu, sınırı ispatlar.
:::

İlk terim, $f'$'nün rastladığı $k$ tam sayılarını sayar; bunlardan yaklaşık $\lambda N$ tane vardır. Her biri, hemen hemen aynı yönde olan yaklaşık $\frac{1}{\sqrt\lambda}$ terim verir.

## Van der Corput eşitsizliği

$|S|^2 = \sum_n \sum_m z_n \bar z_m$ karesinde $N$'ye kadar bütün $h = n - m$ farkları ortaya çıkar. Van der Corput eşitsizliği yalnız $|h| < H$ olanları kullanır ve $H$'yi biz seçebiliriz.

::: lemma lem:anex-van-der-corput (Van der Corput eşitsizliği)
$1 \le H \le N$ tam sayılar olsun. Her $n$ tam sayısı için $z_n$ bir karmaşık sayı olsun ve ardışık $N$ tam sayıdan oluşan bir kümenin dışında $z_n = 0$ olsun. O zaman
$$ \Big|\sum_n z_n \Big|^2 \le \frac{N + H - 1}{H} \sum_{|h| < H} \Big( 1 - \frac{|h|}{H} \Big) \sum_n z_{n + h} \, \overline{z_n} . $$ {#eq:anex-van-der-corput}
:::

::: proof
Her $z_n$, $\sum_m \sum_{0 \le r < H} z_{m + r}$ iki katlı toplamında $H$ kez gelir. Demek ki bu iki katlı toplam $H \sum_n z_n$'dir. İçteki toplam, $m$'nin en çok $N + H - 1$ değeri için 0'dan farklıdır. Cauchy-Schwarz eşitsizliği gereğince
$$ H^2 \Big|\sum_n z_n \Big|^2 \le (N + H - 1) \sum_m \Big|\sum_{0 \le r < H} z_{m + r} \Big|^2 = (N + H - 1) \sum_{0 \le r, s < H} \sum_m z_{m + r} \, \overline{z_{m + s}} . $$
$m$ üzerinden toplam yalnız $h = r - s$'ye bağlıdır ve $\sum_n z_{n + h} \overline{z_n}$'dir. Farkı $h$ olan $H - |h|$ tane $(r, s)$ ikilisi vardır. $H^2$'ye bölün.
:::

Buna **van der Corput eşitsizliği** (van der Corput inequality) deriz. $[a, b]$'deki tam sayılar üzerinde $z_n = e(f(n))$ için $h = 0$ terimi en çok $N$'dir, $h$ ile $-h$ de eşlenik değerler verir. $N + H - 1 \le 2N$ olduğundan şunu elde ederiz:
$$ \Big|\sum_{n = a}^b e(f(n)) \Big|^2 \le \frac{2N^2}{H} + \frac{4N}{H} \sum_{h = 1}^{H - 1} \Big|\sum_{n = a}^{b - h} e(f(n + h) - f(n)) \Big| . $$ {#eq:anex-difference-step}
Boş bir iç toplam 0'dır. Kazanç ikinci terimdedir. $f(x + h) - f(x)$'in $j$. türevi, $x$ ile $x + h$ arasındaki bir $\xi$ ile $h f^{(j + 1)}(\xi)$'dir. $f$ bir kuvvete ya da bir logaritmaya benziyorsa bu, $f^{(j)}$'den çok daha küçüktür.

## Daha yüksek türevler

::: theorem thm:anex-kth-derivative (k. mertebe türev testi)
$k \ge 2$ bir tam sayı ve $K = 2^{k - 1}$ olsun. $a \le b$ ve $N \ge b - a + 1$ tam sayılar, $\lambda > 0$ ve $R \ge 1$ olsun. $f$, $[a, b]$ üzerinde $k$ kez türevlenebilir olsun; $[a, b]$'deki bütün $x$'ler için $\lambda \le f^{(k)}(x) \le R\lambda$ ya da bütün $x$'ler için $\lambda \le -f^{(k)}(x) \le R\lambda$ olsun. O zaman
$$ \Big|\sum_{n = a}^b e(f(n)) \Big| \le 6 R^{2/K} N \lambda^{\frac{1}{2K - 2}} + 8 N^{1 - \frac 2K} \lambda^{- \frac{1}{2K - 2}} . $$ {#eq:anex-kth-derivative}
:::

6 ve 8 sabitleri $k$'ye bağlı değildir. Sonraki kısım buna gerek duyar. $k = 3$ için sabitler biraz daha iyidir.

::: theorem thm:anex-third-derivative (Üçüncü türev testi)
@thm:anex-kth-derivative teoreminde $k = 3$ olsun; demek ki $[a, b]$ üzerinde $\lambda \le f''' \le R\lambda$ ya da $\lambda \le -f''' \le R\lambda$'dır. O zaman $e(f(n))$'nin $a \le n \le b$ üzerinden toplamı mutlak değerce en çok $5 \sqrt R \, N \lambda^{1/6} + 7 \sqrt N \, \lambda^{-1/6}$'dır.
:::

::: proof
İki teoremi birlikte, $k$ üzerinden tümevarımla ispatlarız. $k = 2$ için $K = 2$'dir ve @thm:anex-second-derivative sınırı, 6 ve 8 yerine $C_1 = 3$ ve $C_2 = 6$ sabitleriyle verir.

$k \ge 3$, dolayısıyla $K \ge 4$ olsun ve sınırın $k - 1$ için $C_1$ ve $C_2$ sabitleriyle geçerli olduğunu varsayın. $f^{(k)} \ge \lambda$ alabiliriz.

*Adım 1: kolay durumlar.* $\lambda \ge 1$ ise ilk terim en az $N$'dir. $\lambda < 1$ olsun ve $H = \lceil \lambda^{-1/(K - 1)} \rceil$ koyun. $H > N$ ise $\lambda^{-1/(K - 1)} > N$'dir ve ikinci terim en az $N^{1 - 2/K} N^{1/2} \ge N$'dir. Bu yüzden $H \le N$ olsun. $\lambda^{-1/(K - 1)} \le H \le 2 \lambda^{-1/(K - 1)}$ olduğuna dikkat edin.

*Adım 2: farklar.* $1 \le h < H$ için $[a, b - h]$ üzerinde $f(x + h) - f(x)$ fonksiyonunun, $h\lambda$ ile $R h\lambda$ arasında kalan bir $k - 1$. mertebe türevi vardır. $k - 1$ için $K$ sayısının yerine $\frac K2$ gelir ve $2 \cdot \frac K2 - 2 = K - 2$'dir. Demek ki $c = \frac{1}{K - 2} \le \frac12$ olmak üzere, @eq:anex-difference-step içindeki iç toplam en çok $C_1 R^{4/K} N (h\lambda)^c + C_2 N^{1 - 4/K} (h\lambda)^{-c}$'dir.

*Adım 3: $h$ üzerinden toplam.* $\sum_{h < H} h^c \le H^{1 + c}$ ve $\sum_{h < H} h^{-c} \le 2 H^{1 - c}$ olur. Demek ki @eq:anex-difference-step şunu verir: $|S|^2 \le \frac{2N^2}{H} + 4 C_1 R^{4/K} N^2 (H\lambda)^c + 8 C_2 N^{2 - 4/K} (H\lambda)^{-c}$.

*Adım 4: $H$'nin seçimi.* Adım 1'e göre $H\lambda$ sayısı, $\lambda^{(K - 2)/(K - 1)}$ ile bu sayının iki katı arasındadır. Demek ki $(H\lambda)^{-c} \le \lambda^{-1/(K - 1)}$ ve $(H\lambda)^c \le \sqrt2 \, \lambda^{1/(K - 1)}$'dir. Ayrıca $\frac1H \le \lambda^{1/(K - 1)}$'dir. Hepsi birlikte:
$$ |S|^2 \le (2 + 4 \sqrt2 \, C_1) R^{4/K} N^2 \lambda^{\frac{1}{K - 1}} + 8 C_2 N^{2 - \frac 4K} \lambda^{- \frac{1}{K - 1}} . $$
Karekök alın ve $\sqrt{u + v} \le \sqrt u + \sqrt v$'yi kullanın. Bu, $\sqrt{2 + 4 \sqrt2 \, C_1}$ ve $\sqrt{8 C_2}$ sabitleriyle $k$ için sınırdır.

*Adım 5: sabitler.* $C_1 = 3$ ve $C_2 = 6$'dan $\sqrt{2 + 12\sqrt2} < 5$ ve $\sqrt{48} < 7$ elde ederiz. Bu, @thm:anex-third-derivative teoremidir. $C_1 \le 6$ ve $C_2 \le 8$ ise $2 + 4\sqrt2 \cdot 6 < 36$ ve $8 \cdot 8 = 64$'tür, dolayısıyla yeni sabitler yine en çok 6 ve 8'dir. Bu, @thm:anex-kth-derivative teoremini bütün $k$'ler için ispatlar.
:::

::: example ex:anex-zeta-block (Bir zeta toplamının bir bloğu)
$[N + 1, 2N]$ üzerinde $f(u) = -\frac{t}{2\pi} \log u$ olsun. O zaman $|f^{(k)}(u)| = \frac{(k - 1)! \, t}{2\pi u^k}$'dir, dolayısıyla $R = 2^k$ alabiliriz. İkinci test $O(t^{1/2} + N t^{-1/2})$, üçüncü test $O(N^{1/2} t^{1/6} + N t^{-1/6})$ verir. Üçüncüsü $N < t^{2/3}$ için daha iyidir. Sabitler iyi değildir: $t = 10^6$ ve $N = 10^4$ için toplamın büyüklüğü 54.0'dır, ikinci test ise 2694 verir.
:::

::: pitfall pit:anex-one-sign
$f^{(k)}$ türevinin tek bir işareti olmalıdır ve büyüklüğü en çok $R$ çarpanıyla değişebilir. $[1, N]$ gibi uzun bir aralıkta bir logaritmanın türevleri büyük bir çarpanla değişir. Bu yüzden önce aralığı $M < n \le 2M$ bloklarına ayırın.
:::

## İkinci süreç

$f$'den $f(x + h) - f(x)$'e geçen adım, van der Corput'un birinci sürecidir. İkinci süreci, toplamı çoğu zaman daha kısa olan başka bir toplama dönüştürür. Poisson formülüne göre (@thm:anzf-poisson) $e(f(n))$'nin toplamı yaklaşık olarak, $e(f(x) - \nu x)$'in integrallerinin $\nu$ üzerinden toplamıdır. $f'' > 0$ olsun. $f'(x) = \nu$ denkleminin $[a, b]$'de bir $x_\nu$ çözümü yoksa integral küçüktür. Böyle bir noktanın yakınında integral, bir Gauss fonksiyonununki gibidir ve sonuç şudur:
$$ \sum_{a < n \le b} e(f(n)) = e(\tfrac18) \sum_{f'(a) \le \nu \le f'(b)} \frac{e(f(x_\nu) - \nu x_\nu)}{\sqrt{f''(x_\nu)}} + \text{hatalar} . $$ {#eq:anex-process-b}
Bunu ispatsız ifade ediyoruz ve kullanmıyoruz. Varsayımlar ve hatalar [@titchmarsh1986, Bölüm 4] içindedir. İki süreç dönüşümlü olarak kullanılabilir (@exr:anex-exponent-pairs).

::: check chk:anex-van-der-corput
1. $f(n) = \frac{n^2}{200}$ ve $N = 1000$ olsun. @thm:anex-second-derivative ne verir?
2. @thm:anex-kth-derivative ispatında, $k - 1$ için sınıra neden yalnız küçük $\lambda$'lar için değil de bütün $\lambda > 0$ için gerek duyarız?
:::
