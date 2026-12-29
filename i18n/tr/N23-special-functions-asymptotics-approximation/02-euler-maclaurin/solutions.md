---
title: Çözümler
source: content/N23-special-functions-asymptotics-approximation/02-euler-maclaurin/solutions.md
source_hash: "1c996b69"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:eums-opening
1. Hata $-3.3 \cdot 10^{-7}$'dir, dolayısıyla toplamın altı doğru ondalık basamağı vardır.
2. Burada $f(x) = x^{-3}$ ve $f'(N) = -3 N^{-4}$'tür. Düzeltme $-\frac{B_2}{2!} f'(N) = \frac{1}{4 N^4}$'tür.
3. $k < n$ üzerinden toplam, operatörün iki uçta uygulanmasıdır: $\int_0^n x^2 \, dx - \frac12 n^2 + \frac{1}{12} \cdot 2n = \frac{n^3}{3} - \frac{n^2}{2} + \frac n6$. Bu doğrudur ve sonraki bütün terimler 0'dır.
:::

::: answer chk:eums-bernoulli-polynomials
1. $B_3(\frac14) = \frac{1}{64} - \frac{3}{32} + \frac18 = \frac{3}{64} > 0$. $m = 2$ ile lemma, $(0, \frac12)$ üzerinde $B_3 > 0$ olduğunu söyler.
2. $\tilde B_1(2.75) = B_1(0.75) = 0.25$ ve $\tilde B_2(-0.5) = B_2(0.5) = -\frac{1}{12}$.
3. Sol taraf $-\frac14$, sağ taraf $-\frac1\pi \sum_{k \ge 1} \frac{1}{k} \sin \frac{\pi k}{2}$'dir. Demek ki $\frac\pi4 = 1 - \frac13 + \frac15 - \cdots$; bu, Leibniz serisidir.
:::

::: answer chk:eums-formula
1. Sol taraf $1 + 2 + 3 = 6$'dır. İntegral $\frac92$, $B_1$'li terim $\frac12 (3 - 0) = \frac32$'dir; $f'$ sabit ve $f'' = 0$ olduğundan $B_2$'li terim ve kalan 0'dır.
2. $E_0 = \frac32 - \ln 2 - \frac34 = 0.056853$ ve $T_1 = \frac{1}{12} (1 - \frac14) = 0.0625$'tir, dolayısıyla $\theta = 0.9096$'dır.
3. İki. Bir düzeltmeyle sonraki düzeltme $T_2 = -\frac{1}{720} \cdot 24 (b - a) = -\frac{b - a}{30} \ne 0$'dır. İki düzeltmeden sonra kalan $f^{(6)} = 0$'ı içerir.
:::

::: answer chk:eums-constants
1. Yaklaşık değer $1 - 0 - \frac12 + \frac{1}{12} = 0.58333$'tür. Hata $-\frac{1}{120}$ ile 0 arasındadır. Gerçekte $-0.0061$'dir.
2. Formül $\zeta(s) = \frac12 + \frac{1}{s - 1} + \frac{s}{12} - \frac{s(s + 1)}{2} \int_1^\infty \tilde B_2(x) x^{-s-2} \, dx$'tir. $s = 0$'da $s$ çarpanı 0'dır, dolayısıyla tam olarak $\zeta(0) = -\frac12$'dir. $s = -\frac12$'de ilk parçalar $\frac12 - \frac23 - \frac{1}{24} = -0.2083$ verir, gerçek değer ise $-0.2079$'dur.
3. $\frac{N^{1-s}}{s - 1}$ parçasının orada bir kutbu vardır. Rezidüsü $N^0 = 1$'dir ve öteki bütün parçalar 1'de holomorftur. Demek ki $\zeta$'nın rezidüsü 1'dir.
:::

::: answer chk:eums-stirling
1. $\frac{1}{360 \cdot 10^3} \sec^4 \frac\pi4 = \frac{4}{360000} = 1.1 \cdot 10^{-5}$.
2. $\binom{2n}{n} 4^{-n} = \frac{\Gamma(n + 1/2)}{\sqrt\pi \, \Gamma(n + 1)}$ ve $a = \frac12$, $b = 1$ ile @cor:eums-ratio gereğince limit $\frac{1}{\sqrt\pi}$'dir.
3. $\Gamma(2 + it)$ mutlak değerce daha büyüktür, yaklaşık $|t|^{3}$ katıdır. Üstel çarpanlar aynıdır.
:::

::: answer chk:eums-divergence
1. En küçük terim yaklaşık $e^{-10\pi} / (\pi \sqrt5) = 3.2 \cdot 10^{-15}$'tir, dolayısıyla yaklaşık 14 ondalık basamak.
2. Terimler $\frac{1}{1260}$ ve $-\frac{1}{1680}$'dir; dördüncüsü üçüncünün $0.75$ katıdır. Ardışık terimlerin oranı $(2j - 1)(2j)/(2\pi)^2$'ye yakındır ve $j = 4$'ten $j = 5$'e geçerken bu $1.4 > 1$'dir. Demek ki en küçük terim $j = 4$'tedir.
3. Hayır. Teorem sabit bir $m$'den söz eder ve her $z$ için bir sınır verir. Sınır, bir sektörde $|z| \to \infty$ iken 0'a yakınsar, sabit $z$ için $m \to \infty$ iken sonsuza gider.
:::

::: answer chk:eums-trapezoid
1. Üç değerin hepsi $\cos^2 0 = \cos^2 \pi = \cos^2 2\pi = 1$'dir, dolayısıyla kural 1 verir, integral ise $\frac12$'dir. Fonksiyon bir tam fonksiyondur, ama $M$, $a$ ile $\frac14 e^{6\pi a}$ gibi büyür; bu, $n = 3$ ile $e^{2\pi a n}$'nin büyüme hızının aynısıdır. Demek ki sınır hiçbir zaman küçük olmaz.
2. $z = \pm \frac{\pi i}{2}$'de $\cosh z = 0$ olduğundan şerit $|\operatorname{Im} z| < \frac\pi2$'dir. Büyüklük bir sabit çarpı $e^{-\pi^2/h} = e^{-2\pi^2} = 2.7 \cdot 10^{-9}$'dur. Fark gerçekte $3.4 \cdot 10^{-8}$'dir.
3. İki düğümün tam ortasında $|g| \le 1$'dir. Bir düğümün yakınında $g$'nin bir kutbu vardır ve $g$ sınırlı değildir, dolayısıyla $f$'nin küçük değerleri limit için yetmezdi.
:::

::: answer chk:eums-abel-plana
1. $\frac{1}{1 - e^{-c}} - \frac1c - \frac12 = 2 \int_0^\infty \frac{\sin cy}{e^{2\pi y} - 1} \, dy$.
2. Fonksiyon yalnızca $O(1/|z|)$'dir, dolayısıyla hiçbir $\delta > 0$ mümkün değildir. Ayrıca toplam da birinci integral de ıraksar.
3. $j = 1$ ve $B_2 = \frac16$ ile @eq:eums-bose-integral gereğince $\frac{1}{24}$'tür.
:::

::: answer chk:eums-computing
1. $|s| + 2J = 100.001 + 20$ ve $120.001 / \pi = 38.2$'dir. Demek ki $N = 39$'dur.
2. Sınır $\sigma + 2m + 1 > 0$ gerektirir ve algoritma $m = 0$ ile başlar. $\sigma = -3.5$ için $m = 2$ ile başlayın ve sınırı yalnızca oradan sonra kullanın.
3. Doğrudan toplama. $1, 2^{-20}, 3^{-20}, 4^{-20}$ terimleri yeter, çünkü geri kalanı yaklaşık $5^{-20} = 1.0 \cdot 10^{-14}$'tür.
:::

::: answer chk:eums-link-zeta
1. Ana toplamın $\lfloor \sqrt{5000 / 2\pi} \rfloor = 28$ terimi vardır. Euler-Maclaurin formülü $2\pi N$'nin $|s|$'den büyük olmasını gerektirir, dolayısıyla $N$ en az 796'dır.
2. Gerçek fonksiyonun hesaplanan değerlerinin bir hatası vardır. Bir işaret değişimi ancak iki değer de mutlak değerce kendi hata sınırından büyükse kesindir. Sınır olmasa değişim hatadan gelebilirdi.
:::

## Çözümler

::: solution exr:eums-b4
1. $B_0 = 1$, $B_1 = -\frac12$, $B_2 = \frac16$, $B_3 = 0$ ve $B_4 = -\frac{1}{30}$ ile @eq:eums-bernoulli-expansion, $B_4(x) = x^4 + 4 \cdot (-\frac12) x^3 + 6 \cdot \frac16 x^2 - \frac{1}{30}$ verir. Demek ki $B_4(x) - B_4 = x^2 (x^2 - 2x + 1) = x^2 (1 - x)^2$'dir.
2. $m = 3$ ile @eq:eums-power-sums gereğince toplam $\frac14 (B_4(N) - B_4) = \frac14 N^2 (N - 1)^2$'dir.
:::

::: solution exr:eums-harmonic-block
$[100, 200]$ üzerinde $f(x) = \frac1x$'i, $a + 1$'den $b$'ye toplamla kullanın. İntegral $\ln 2$'dir. Birinci düzeltme $\frac12 (\frac{1}{200} - \frac{1}{100}) = -\frac{1}{400}$'dür. İkincisi $T_1 = \frac{1}{12} \big( \frac{1}{100^2} - \frac{1}{200^2} \big) = 6.25 \cdot 10^{-6}$'dır. Toplam şudur:
$$ 0.6931471805599 - 0.0025 + 0.00000625 = 0.6906534305599 . $$
$f$'nin çift mertebeli bütün türevleri pozitiftir, dolayısıyla hata 0 ile $T_2 = -\frac{1}{120} \big( \frac{1}{100^4} - \frac{1}{200^4} \big) = -7.8 \cdot 10^{-11}$ arasındadır. Toplam, son basamağın yuvarlanması dışında, $0.6906534304818$ ile $0.6906534305599$ arasındadır.
:::

::: solution exr:eums-factorial
$\ln n! = \ln \Gamma(n) + \ln n$ olduğundan $m = 2$ ile @thm:eums-stirling şunu verir:
$$ \ln n! = \Big( n + \frac12 \Big) \ln n - n + \frac12 \ln 2\pi + \frac{1}{12n} - \frac{\theta}{360 n^3} , \qquad 0 \le \theta \le 1 . $$
$n = 100$ için ilk dört parçanın toplamı $363.7393755583$'tür ve son parça en çok $2.8 \cdot 10^{-9}$'dur. Demek ki $\ln 100!$, $363.7393755555$ ile $363.7393755584$ arasındadır ve altı ondalık basamağa kadar $363.739376$'dır.
:::

::: solution exr:eums-polynomial
1. $m > d$ için $f^{(m)} = 0$'dır. $m = d \ge 1$ için $f^{(d)}$ türevi bir $c$ sabitidir ve integral, @prop:eums-bernoulli-rules önermesinin 4. maddesi gereğince $c \, (b - a) \int_0^1 B_d(u) \, du = 0$'dır. Tek sayı olan $d \ge 3$ ve $m = d - 1$ için, $m = d - 1$ ve $m = d$ formüllerinin tek farkı $B_d = 0$'lı terimdir. Demek ki çarpanlarıyla birlikte integralleri eşittir.
2. $f(x) = x^5$, $a = 0$, $b = n$ ve $m = 4$ alın. Düzeltmeler $\frac12 n^5$, $\frac{1}{12} \cdot 5 n^4$ ve $-\frac{1}{720} \cdot 60 n^2$'dir, dolayısıyla
$$ \sum_{k=1}^{n} k^5 = \frac{n^6}{6} + \frac{n^5}{2} + \frac{5 n^4}{12} - \frac{n^2}{12} . $$
$n = 2$ için bu, $\frac{64}{6} + 16 + \frac{80}{12} - \frac13 = 33$'tür ve $1 + 32 = 33$'tür.
:::

::: solution exr:eums-half
1. $u = \frac t2$ olsun. $e^u = (e^u + 1) - 1$ ve $e^{2u} - 1 = (e^u - 1)(e^u + 1)$'den şunu elde ederiz:
$$ \frac{t \, e^{t/2}}{e^t - 1} = \frac{2u \, e^u}{e^{2u} - 1} = 2 \cdot \frac{u}{e^u - 1} - \frac{t}{e^t - 1} . $$
$t^n / n!$'in katsayısı sol tarafta $B_n(\frac12)$, sağ tarafta $2 \cdot 2^{-n} B_n - B_n$'dir.
2. $Q_{2n}$'nin düğümleri $Q_n$'nin düğümleri ile orta noktalardır, dolayısıyla $M_n = 2 Q_{2n}(f) - Q_n(f)$'dir. $m = 2$ ile @eq:eums-step gereğince $Q_n(f) = \int_a^b f \, dx + h^2 T_1 + O(h^4)$'tür. $Q_{2n}$ için adım $\frac h2$'dir. Demek ki
$$ M_n = \int_a^b f \, dx + \Big( \frac24 - 1 \Big) h^2 T_1 + O(h^4) , \qquad T_1 = \frac{f'(b) - f'(a)}{12} . $$
:::

::: solution exr:eums-multiplication
1. @eq:eums-generating eşitliklerini $x + \frac km$ noktalarında toplayın. Geometrik serinin toplamı $\sum_{k=0}^{m-1} e^{kt/m} = \frac{e^t - 1}{e^{t/m} - 1}$'dir, dolayısıyla
$$ \sum_{k=0}^{m-1} \frac{t \, e^{(x + k/m) t}}{e^t - 1} = \frac{t \, e^{xt}}{e^{t/m} - 1} = m \cdot \frac{(t/m) \, e^{mx \cdot t/m}}{e^{t/m} - 1} . $$
$t^n / n!$'in sağ taraftaki katsayısı $m \cdot m^{-n} B_n(mx)$'tir.
2. $x = 0$ ve $m = 3$ alın. Çift $n$ için $B_n(\frac23) = B_n(\frac13)$'tür. Demek ki $B_n = 3^{n-1} (B_n + 2 B_n(\frac13))$ ve $B_n(\frac13) = \frac12 (3^{1-n} - 1) B_n$'dir. $n = 2$ için bu, $-\frac{1}{18}$'dir.
3. Uçlardaki değerlerin ikisi de $B_n$'dir, dolayısıyla kural $\frac1m \sum_{k=0}^{m-1} B_n(\frac km) = m^{-n} B_n$'dir. İntegral 0'dır. Çift $n$ için hata $m^{-n}$ ile tam olarak orantılıdır.
:::

::: solution exr:eums-simpson
1. $h$ ve $\frac h2$ adımları için $m = 3$ ile @eq:eums-step eşitliğini kullanın. $S_n$'de $h^{2j} T_j$'nin katsayısı $\frac{4 \cdot 4^{-j} - 1}{3}$'tür. Bu, $j = 1$ için 0, $j = 2$ için $-\frac14$'tür. $T_2 = -\frac{1}{720} (f'''(b) - f'''(a))$ olduğundan $S_n - \int_a^b f \, dx$'in ana parçası $\frac{h^4}{2880} (f'''(b) - f'''(a))$'dır. Öteki parçalar $O(h^6)$'dır.
2. Burada $f'''(x) = -6 x^{-4}$'tür, dolayısıyla $f'''(2) - f'''(1) = 5.625$ ve ana parça $\frac{5.625}{256 \cdot 2880} = 7.63 \cdot 10^{-6}$'dır. Kural $\ln 2 = 0.6931471806$'yı $7.35 \cdot 10^{-6}$ aşar. Çıkarma işleminden sonra $2.8 \cdot 10^{-7}$ hatayla $0.6931469013$ elde ederiz. Doğru ondalık basamakların sayısı beşten altıya çıkar ve daha büyük $n$ için kazanç daha büyüktür.
:::

::: solution exr:eums-sqrt
1. Bu, $s = -\frac12$ için @eq:eums-zeta-constant eşitliğidir. Oradaki son parça $O(n^{-1/2})$'dir.
2. @prop:eums-zeta-error önermesinde $s = -\frac12$, $N = 4$ ve $m = 1$ alın. Yaklaşık değer şudur:
$$ 1 + \sqrt2 + \sqrt3 + 2 - \frac23 \cdot 8 - \frac12 \cdot 2 - \frac{1}{24 \cdot 2} = -0.207902 . $$
Sınır $|T_2(-\frac12)| = \frac{1}{720} \cdot \frac12 \cdot \frac12 \cdot \frac32 \cdot 4^{-5/2} = \frac{1}{1920 \cdot 32} = 1.63 \cdot 10^{-5}$'tir. Gerçek değer $-0.207886$'dır.
3. $s = \frac32$ ile @eq:gz-asymmetric şunu verir: $\zeta(-\frac12) = 2 (2\pi)^{-3/2} \cos \frac{3\pi}{4} \, \Gamma(\frac32) \, \zeta(\frac32) = -\frac{1}{4\pi} \zeta(\frac32)$.
:::

::: solution exr:eums-glaisher
1. $[1, \infty)$ üzerinde $f(x) = x \ln x$ olsun. O zaman $f'(x) = \ln x + 1$, $f''(x) = \frac1x$, $f'''(x) = -\frac{1}{x^2}$ ve $f^{(4)}(x) = \frac{2}{x^3}$'tür. Demek ki @prop:eums-constant önermesinin 1. maddesi $m = 2$ ile uygulanır. $f$'nin $[1, n]$ üzerindeki integrali $\frac{n^2}{2} \ln n - \frac{n^2}{4} + \frac14$'tür ve
$$ \sum_{k=1}^{n} k \ln k = C + \frac{n^2}{2} \ln n - \frac{n^2}{4} + \frac14 + \frac{n \ln n}{2} + \frac{\ln n + 1}{12} + O \Big( \frac{1}{n^2} \Big) . $$
$\ln A = C + \frac14 + \frac{1}{12}$ ile üstelini alın.
2. $k \ge 2$ için $f^{(k)}(x) = (-1)^k (k - 2)! \, x^{1-k}$ olduğundan $m = 2$ için önermenin 2. maddesi de uygulanır. Şunu verir:
$$ \ln A = \sum_{k=1}^{n} k \ln k - \Big( \frac{n^2}{2} + \frac n2 + \frac{1}{12} \Big) \ln n + \frac{n^2}{4} - \frac{1}{720 n^2} + \frac{\theta}{5040 n^4} , \qquad 0 \le \theta \le 1 . $$
$n = 10$ için $\theta$'sız parçalar $0.2487544573$ verir ve son parça en çok $2.0 \cdot 10^{-8}$'dir. Demek ki $A$, $1.28242710$ ile $1.28242714$ arasındadır ve altı ondalık basamağa kadar $1.282427$'dir. Bu sayıya Glaisher sabiti denir.
:::

::: solution exr:eums-odd
Toplam $H_{2n} - \frac12 H_n$'dir. $m = 1$ ile @eq:eums-gamma gereğince $H_n = \ln n + \gamma + \frac{1}{2n} - \frac{1}{12 n^2} + O(n^{-4})$'tür. Demek ki toplam
$$ \ln 2n + \gamma + \frac{1}{4n} - \frac{1}{48 n^2} - \frac12 \Big( \ln n + \gamma + \frac{1}{2n} - \frac{1}{12 n^2} \Big) + O(n^{-4}) , $$
ifadesidir ve $\frac1n$'li terimler birbirini götürür. $n = 10$ için formül $2.1332559$ verir, toplam ise $2.1332555$'tir.
:::

::: solution exr:eums-central-binomial
@exr:eums-factorial çözümündeki formül gereğince $\ln n! = (n + \frac12) \ln n - n + \frac12 \ln 2\pi + \frac{1}{12n} + O(n^{-3})$'tür. $\ln (2n)! - 2 \ln n!$ içinde ilk parçalar $2n \ln 2 - \frac12 \ln \pi n$, $\frac1n$'li terimler $\frac{1}{24n} - \frac{1}{6n} = -\frac{1}{8n}$ verir. Demek ki
$$ \binom{2n}{n} = \frac{4^n}{\sqrt{\pi n}} \, e^{-1/(8n) + O(n^{-3})} , $$
ve $u = \frac{1}{8n}$ ile $e^{-u} = 1 - u + \frac{u^2}{2} + O(u^3)$ iddiayı verir. $n = 10$ için formül $184755.1$ verir ve $\binom{20}{10} = 184756$'dır. Bağıl hata $4.9 \cdot 10^{-6}$'dır.
:::

::: solution exr:eums-half-ratio
1. $x + \frac12$'de ve $x$'te $m = 3$ ile @thm:eums-stirling gereğince
$$ \ln q(x) = x \ln \Big( x + \frac12 \Big) - \Big( x - \frac12 \Big) \ln x - \frac12 + v \Big( x + \frac12 \Big) - v(x) + O(x^{-5}) , \qquad v(x) = \frac{1}{12x} - \frac{1}{360 x^3} . $$
$\ln(x + \frac12) = \ln x + \ln(1 + \frac{1}{2x})$ yazın. Logaritmalar $\frac12 \ln x$ artı $x \ln(1 + \frac{1}{2x})$ verir ve bu sonuncusu $\frac12$ ile başlar. Öteki bütün parçalar $\frac1x$'in sabit terimi olmayan kuvvet serileridir.
2. Çarpım $\frac{\Gamma(x + 1)}{\Gamma(x)} = x$'tir. Demek ki $\ln q(x) + \ln q(x + \frac12) = \ln x$'tir ve
$$ \frac12 \ln \Big( 1 + \frac{1}{2x} \Big) + \sum_{j=1}^{3} d_j \Big( \frac{1}{x^j} + \frac{1}{(x + \frac12)^j} \Big) = O(x^{-4}) . $$
$\frac1x$'in kuvvetlerine göre açarız. $\frac1x$'in katsayısı $\frac14 + 2 d_1$'dir, dolayısıyla $d_1 = -\frac18$'dir. $\frac{1}{x^2}$'nin katsayısı $-\frac{1}{16} - \frac12 d_1 + 2 d_2$'dir, dolayısıyla $d_2 = 0$'dır. $\frac{1}{x^3}$'ün katsayısı $\frac{1}{48} + \frac14 d_1 - d_2 + 2 d_3$'tür, dolayısıyla $d_3 = \frac{1}{192}$'dir.
3. $-\frac{1}{8x} + \frac{1}{192 x^3}$'ün üsteli $1 - \frac{1}{8x} + \frac{1}{128 x^2} + \big( \frac{1}{192} - \frac{1}{3072} \big) \frac{1}{x^3} + O(x^{-4})$'tür ve parantez $\frac{15}{3072} = \frac{5}{1024}$'tür.
:::

::: solution exr:eums-alternating
1. $e^{2t} - 1 = (e^t - 1)(e^t + 1)$'den $\frac{1}{e^t + 1} = \frac{1}{e^t - 1} - \frac{2}{e^{2t} - 1}$ elde ederiz. Demek ki
$$ \frac{2t}{e^t + 1} = 2 \cdot \frac{t}{e^t - 1} - 2 \cdot \frac{2t}{e^{2t} - 1} = \sum_{n=0}^{\infty} \frac{2 (1 - 2^n) B_n}{n!} t^n . $$
$t^{n+1}$'in katsayılarını karşılaştırın: $\frac{E_n(0)}{n!} = \frac{2 (1 - 2^{n+1}) B_{n+1}}{(n + 1)!}$.
2. $g(x) = 2 f(2x)$ olsun. O zaman $\sum_{k=0}^{n} g(k) - \sum_{k=0}^{2n} f(k) = \sum_{k=0}^{2n} (-1)^k f(k)$'dir. $m = 2$ ile @eq:eums-even-form eşitliğini $[0, n]$ üzerinde $g$ için ve $[0, 2n]$ üzerinde $f$ için kullanırız. İntegraller birbirini götürür. $g^{(j)}(x) = 2^{j+1} f^{(j)}(2x)$ olduğundan fark şudur:
$$ \frac{f(0) + f(2n)}{2} + \frac{3}{12} \big( f'(2n) - f'(0) \big) - \frac{15}{720} \big( f'''(2n) - f'''(0) \big) + R(n) . $$
Burada $R(n)$, $\tilde B_4 g^{(4)}$ ve $\tilde B_4 f^{(4)}$'ün integrallerinin farkının $-\frac{1}{24}$ katıdır. $\int_0^n |g^{(4)}(x)| \, dx = 16 \int_0^{2n} |f^{(4)}(x)| \, dx$ olduğundan $|R(n)| \le \frac{1}{720} (16 + 1) \int_0^\infty |f^{(4)}| \, dx$'tir. İntegraller $n \to \infty$ iken yakınsar, dolayısıyla $2n$'ye kadar toplamların bir limiti vardır. $f \to 0$ olduğundan $2n + 1$'e kadar toplamların limiti de aynıdır.
3. $\frac12 E_0(0) = \frac12$, $\frac12 E_1(0) = -\frac14$, $E_2(0) = 0$ ve $\frac{E_3(0)}{2 \cdot 3!} = \frac{1}{12} \cdot \frac14 = \frac{1}{48}$. Bunlar katsayılardır. Onuncudan sonraki terimler, $f(x) = \frac{1}{2x + 21}$ ile $\sum_k (-1)^k f(k)$'dir. Düzeltmeler $\frac{1}{42} + \frac{1}{2 \cdot 21^2} - \frac{1}{21^4}$'tür. Onlarla, on terimin toplamı olan $0.7604599047$ sayısı $0.7853980735$'e çıkar ve bunun dört katı $3.1415922940$'tır. Hata $3.6 \cdot 10^{-7}$'dir. Düzeltmeler olmadan $0.1$'dir.
:::

::: solution exr:eums-binet-second
$J(z)$ sağ taraf olsun. $J$ ile $\mu$'nün ikinci türevlerinin aynı olduğunu, sonra ikisinin sonsuzda uyuştuğunu gösteririz.

*$J$'nin türevi.* $\operatorname{Re} z > 0$ için $\arctan \frac tz = \int_0^t \frac{z}{z^2 + u^2} \, du$ ve $|z^2 + u^2| = |z + iu| \, |z - iu| \ge (\operatorname{Re} z)^2$'dir. Demek ki kompakt bir kümedeki $z$ için $J$'nin integrandı mutlak değerce en çok bir sabit çarpı $\frac{t}{e^{2\pi t} - 1}$'dir. Bu yüzden $J$ holomorftur ve integralin içinde türev alabiliriz:
$$ J''(z) = i \int_0^\infty \frac{(z + it)^{-2} - (z - it)^{-2}}{e^{2\pi t} - 1} \, dt . $$

*$\mu$'nün türevi.* @eq:eums-log-gamma eşitliğinin iki kez türevi $(\operatorname{Log} \Gamma)''(z) = \sum_{n \ge 0} (z + n)^{-2}$ verir. @thm:eums-abel-plana teoremini, hipotezi $\delta = 1$ ile sağlayan $w \mapsto (z + w)^{-2}$ fonksiyonuna uygularız. Demek ki
$$ (\operatorname{Log} \Gamma)''(z) = \frac1z + \frac{1}{2z^2} + J''(z) . $$
$(z - \frac12) \operatorname{Log} z - z$'nin ikinci türevi $\frac1z + \frac{1}{2z^2}$'dir. @eq:eums-binet-definition gereğince $\mu'' = J''$'dür.

*Bitiş.* Demek ki $\alpha, \beta$ sabitleriyle $J(z) - \mu(z) = \alpha z + \beta$'dır. Gerçek $z \to \infty$ için $|\mu(z)| \le \frac{1}{12z}$ ve $0 \le J(z) \le \frac2z \int_0^\infty \frac{t}{e^{2\pi t} - 1} \, dt = \frac{1}{12z}$'dir. Buna göre $\alpha = \beta = 0$'dır.
:::

::: solution exr:eums-smooth-periodic
1. $c_j$, $f$'nin Fourier katsayıları olsun. $k$ kez kısmi integrasyon $j \ne 0$ için $c_j = (2\pi i j)^{-k} \int_0^1 f^{(k)}(x) e^{-2\pi i j x} \, dx$ verir. $k \ge 2$ olduğundan $|c_j|$'lerin toplamı sonludur ve $f$, Fourier serisinin toplamıdır (@thm:fser-absolute-convergence). $e^{2\pi i j x}$'in düğümler üzerindeki ortalaması, $n$ sayısı $j$'yi bölerse 1, bölmezse 0'dır. Demek ki $D_n = \sum_{l \ne 0} c_{ln}$'dir ve
$$ |D_n| \le \int_0^1 |f^{(k)}(x)| \, dx \cdot 2 \sum_{l=1}^{\infty} \frac{1}{(2\pi l n)^k} . $$
2. @eq:eums-periodic-derivative gereğince $\tilde B_{k+2}$ fonksiyonunun $k$ sürekli türevi vardır. @exr:eums-multiplication alıştırmasına göre onun $D_n$'si $B_{k+2} \, n^{-k-2}$'dir ve $k + 2$ çift olduğundan $B_{k+2} \ne 0$'dır.
3. $j^p e^{-\sqrt j}$'nin $j$ üzerinden toplamı sonlu olduğundan her mertebeden türevin serisi düzgün yakınsar. Demek ki $f$ pürüzsüzdür ve 1. madde her $k$ için geçerlidir. Bu yüzden $n^p D_n \to 0$'dır. Madde 1'deki formül gereğince $D_n = \sum_{l \ge 1} e^{-\sqrt{ln}} \ge e^{-\sqrt n}$'dir. $0 < q < 1$ için $q^n e^{\sqrt n} \to 0$'dır. Demek ki $D_n = O(q^n)$ yanlıştır.
:::

::: solution exr:eums-abel-plana-sharp
1. $x \ge 0$ ile $z = x + iy$ için $|\sin 2\pi z| \le e^{2\pi |y|}$ ve $|1 + z| \ge \frac{1}{\sqrt2} (1 + |z|)$'dir. Bu, $\delta = 0$ ve $C = \sqrt2$ ile sınırdır. $z = iy$ ve $y \to \infty$ için $|f(iy)| \, e^{-2\pi y}$ yaklaşık $\frac{1}{2y}$'dir ve bu, hiçbir $\delta > 0$ için $O(y^{-1-\delta})$ değildir.
2. $\frac{e^{2\pi i z}}{1 + z}$'nin, $|z| \le X$, $\operatorname{Re} z \ge 0$, $\operatorname{Im} z \ge 0$ çeyrek diskinin sınırı üzerindeki integralini alın. Yay üzerinde $|1 + z| \ge X$ ve $\sin \varphi \ge \frac{2\varphi}{\pi}$'dir, dolayısıyla yay üzerindeki integral mutlak değerce en çok $\int_0^{\pi/2} e^{-4 X \varphi} \, d\varphi \le \frac{1}{4X}$'tir. $X \to \infty$ iken
$$ \int_0^\infty \frac{e^{2\pi i x}}{1 + x} \, dx = \int_0^\infty \frac{i \, e^{-2\pi y}}{1 + iy} \, dy = \int_0^\infty \frac{(i + y) \, e^{-2\pi y}}{1 + y^2} \, dy . $$
Sanal kısımları alın.
3. Bütün $f(n)$'ler 0'dır. $K$, 2. maddedeki integral olsun. $f(\pm iy) = \pm \frac{i \sinh 2\pi y}{1 \pm iy}$ olduğundan $i (f(iy) - f(-iy)) = -\frac{2 \sinh 2\pi y}{1 + y^2}$'dir. Ayrıca $\frac{2 \sinh 2\pi y}{e^{2\pi y} - 1} = 1 + e^{-2\pi y}$'dir. Demek ki formülün son integrali, $i$ çarpanıyla birlikte, $-\int_0^\infty \frac{1 + e^{-2\pi y}}{1 + y^2} \, dy = -\frac\pi2 - K$'dir. Sağ taraf $K + 0 - \frac\pi2 - K$'dir.
4. Dikdörtgenin sağ kenarıyla ilgili adım. $\delta = 0$ için @eq:eums-abel-plana-right içindeki sınır ıraksak bir integraldir. Birinci integral bir limit olarak alınırsa öteki adımlar yine doğrudur. Demek ki $N \to \infty$ limitinde dikdörtgenin sağ kenarının katkısı $\frac\pi2$'dir.
:::

::: solution exr:eums-exponential-sum
$F(z) = z \cot(\pi z) \coth(\pi z)$ ve $S_N = \sum_{n=1}^{N} \frac{n}{e^{2\pi n} - 1}$ olsun. $F$'nin, $X = N + \frac12$ olmak üzere köşeleri $\pm X \pm iX$ olan karenin sınırı üzerindeki integralini alırız.

*Rezidüler.* 0'da fonksiyon $\frac{1}{\pi^2 z}$ artı holomorf bir fonksiyondur, dolayısıyla rezidü $\frac{1}{\pi^2}$'dir. $z = \pm n$'de rezidü $\frac1\pi n \coth \pi n$'dir. $\cot ix = -i \coth x$ olduğundan $z = \pm in$'de de aynı sayıdır. $\coth \pi n = 1 + \frac{2}{e^{2\pi n} - 1}$ ile karedeki bütün rezidülerin toplamı şudur:
$$ \frac{1}{\pi^2} + \frac4\pi \sum_{n=1}^{N} n \coth \pi n = \frac{1}{\pi^2} + \frac{2 N (N + 1)}{\pi} + \frac{8 S_N}{\pi} . $$

*Kenarlar.* $\cot(iw) = -i \coth w$ ve $\coth(iw) = -i \cot w$'den $F(iz) = -i F(z)$ elde ederiz, dolayısıyla $F(iz) \, d(iz) = F(z) \, dz$'dir. Dört kenar eşit integraller verir. Sağ kenar üzerinde $z = X + iy$ ve $\cot \pi z = -\tan(i \pi y) = -i \tanh \pi y$'dir. Ayrıca $|\coth \pi z - 1| \le \frac{2}{e^{2\pi X} - 1}$'dir. Demek ki bu kenar üzerindeki integral şudur:
$$ \int_{-X}^{X} (X + iy) (-i \tanh \pi y) \, i \, dy + o(1) = 2i \int_0^X y \tanh \pi y \, dy + o(1) , $$
çünkü $X$'li parça tek fonksiyondur. Burada $1 - \tanh \pi y = \frac{2}{e^{2\pi y} + 1}$'dir ve
$$ \int_0^\infty \frac{2y}{e^{2\pi y} + 1} \, dy = \int_0^\infty \Big( \frac{2y}{e^{2\pi y} - 1} - \frac{4y}{e^{4\pi y} - 1} \Big) dy = \frac{2}{24} - \frac{1}{24} = \frac{1}{24} $$
eşitliği @eq:eums-bose-integral formülünden çıkar. Demek ki bir kenar üzerindeki integral $2i \big( \frac{X^2}{2} - \frac{1}{24} \big) + o(1)$'dir.

*Eşitlik.* Rezidü teoremi gereğince rezidülerin toplamı bu integralin $\frac{4}{2\pi i}$ katıdır; bu, $\frac{4}{\pi} \big( \frac{X^2}{2} - \frac{1}{24} \big) + o(1)$'dir. $X^2 = N(N + 1) + \frac14$ olduğundan $N(N + 1)$'li terimler birbirini götürür ve
$$ \frac{1}{\pi^2} + \frac{8 S_N}{\pi} = \frac4\pi \Big( \frac18 - \frac{1}{24} \Big) + o(1) = \frac{1}{3\pi} + o(1) . $$
Demek ki $S_N \to \frac{1}{24} - \frac{1}{8\pi} = 0.0018779$'dur.
:::

::: solution exr:eums-zeta-zero
1. $N = 10$ ve $m = 5$ için:

| $t$ | $\lvert Z_5(\frac12 + it) \rvert$ | Sınır |
| --- | --- | --- |
| $14.1$ | $0.0274632$ | $3.0 \cdot 10^{-8}$ |
| $14.134725$ | $1.24 \cdot 10^{-7}$ | $3.1 \cdot 10^{-8}$ |
| $14.17$ | $0.0280588$ | $3.2 \cdot 10^{-8}$ |

2. Bunlar $|\zeta|$'nın iki dış noktada en az $0.027$, ortadaki noktada en çok $1.6 \cdot 10^{-7}$ olduğunu ispatlar. Bu, bir sıfırın ispatı değildir, çünkü küçük bir değer 0 olmak zorunda değildir. İspat için, mutlak değeri aynı olan gerçek bir fonksiyonun işaret değiştirmesi veya üzerinde $|Z_5|$'in hata sınırından büyük olduğu küçük bir çember üzerinde Rouché teoremi gerekir.
3. $m = 10$ ile değer $1.124 \cdot 10^{-7}$, sınır $4.7 \cdot 10^{-13}$'tür. Değer kalır, çünkü nokta sıfırın kendisi değildir. Sıfır, on ondalık basamağa kadar, $t = 14.1347251417$'dedir.
:::

::: solution exr:eums-lean
$u(x) = x - \frac12$ ve $v = f$ alın. Teorem $u(1) f(1) - u(0) f(0) - \int_0^1 1 \cdot f(x) \, dx$ verir.

```lean
import Mathlib.MeasureTheory.Integral.IntervalIntegral.IntegrationByParts

theorem euler_maclaurin_one (f f' : ℝ → ℝ)
    (hf : ∀ x, HasDerivAt f (f' x) x) (hc : Continuous f') :
    ∫ x in (0 : ℝ)..1, (x - 1 / 2) * f' x =
      (f 0 + f 1) / 2 - ∫ x in (0 : ℝ)..1, f x := by
  have h := intervalIntegral.integral_mul_deriv_eq_deriv_mul
    (a := 0) (b := 1) (u := fun x => x - 1 / 2) (u' := fun _ => 1)
    (v := f) (v' := f')
    (fun x _ => (hasDerivAt_id x).sub_const (1 / 2))
    (fun x _ => hf x) intervalIntegrable_const
    (hc.intervalIntegrable 0 1)
  rw [h]
  simp only [one_mul]
  ring
```
:::
