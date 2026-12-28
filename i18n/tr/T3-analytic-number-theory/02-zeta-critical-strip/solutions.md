---
title: "Çözümler"
source: content/T3-analytic-number-theory/02-zeta-critical-strip/solutions.md
source_hash: "fca85e7d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:anzf-opening
1. Çarpan $X(-3) = 2 (2\pi)^{-4} \sin(-\frac{3\pi}{2}) \, \Gamma(4) = \frac{12}{16\pi^4}$'tür, çünkü $\sin(-\frac{3\pi}{2}) = 1$'dir. Demek ki $\zeta(-3) = \frac{3}{4\pi^4} \cdot \frac{\pi^4}{90} = \frac{1}{120}$'dir.
2. Eşlenik $0.7 - 100i$ ve yansımalar $0.3 - 100i$ ile $0.3 + 100i$.
3. $s = \frac12 + it$ için $1 - s = \frac12 - it$ noktası aynı doğru üzerindedir ve $\zeta(1 - s) = \overline{\zeta(s)}$'dir. Demek ki denklem yalnızca $|X(s)| = 1$ olduğunu söyler.
:::

::: answer chk:anzf-poisson
1. $\theta(\frac19) = \sqrt9 \, \theta(9) = 3 (1 + 2e^{-9\pi} + \cdots) = 3.0000$'dır, çünkü $e^{-9\pi} < 10^{-12}$'dir.
2. $g(x) = f(cx)$ fonksiyonu da, başka bir sabitle, varsayımları sağlar ve $\hat g(n) = \frac1c \hat f(\frac nc)$'dir. Demek ki $\sum_n f(cn) = \frac1c \sum_n \hat f(\frac nc)$'dir.
3. İki taraf da $0$'dır. Her toplamda $n$ ve $-n$ terimleri birbirini götürür ve $n = 0$ terimi $0$'dır.
:::

::: answer chk:anzf-euler-maclaurin
1. Değer $1 + \frac{2^{-2}}{2} + \frac{2^{-3}}{2} + \frac{3}{12} \cdot 2^{-4} = 1 + 0.125 + 0.0625 + 0.015625 = 1.203125$'tir. Sınır $|T_2| = \frac{1}{720} \cdot 3 \cdot 4 \cdot 5 \cdot 2^{-6} = 0.0013$'tür. Gerçek değer $1.2020569\ldots$'dur, dolayısıyla hata $0.0011$'dir.
2. $\gamma = \frac12 + \int_1^\infty \frac{\{x\} - \{x\}^2}{x^3} \, dx$.
3. $m = 4$, çünkü $f$'nin dördüncü türevi $0$'dır. O zaman formül kesindir.
:::

::: answer chk:anzf-stirling
1. @eq:anzf-gamma-size gereğince büyüklük yaklaşık $\sqrt{2\pi} \cdot 100^{5/2} \, e^{-50\pi}$'dir. Bunun $10$ tabanındaki logaritması $0.399 + 5 - 68.219 = -62.82$'dir. Demek ki büyüklük $1.5 \cdot 10^{-63}$'tür ve ondalık noktadan sonra $62$ sıfır gelir.
2. Nokta negatif gerçek eksen üzerindedir; orada $\arg z = \pi$'dir ve $\delta$, $0$ olurdu. Teorem bu ışını içermez.
3. $\sigma > \frac12$ olan bütün doğrularda, çünkü orada $\frac12 - \sigma$ üssü negatiftir.
:::

::: answer chk:anzf-growth
1. $\zeta(\frac34 + it) = O_\varepsilon(|t|^{1/8 + \varepsilon})$.
2. En çok $5$. Büyüme varsayımı $c = 1 < \pi$ ile sağlanır, çünkü $|t| \le e^{|t|}$'dir.
3. Bu şeritte $s = 1$'de bir kutup vardır, dolayısıyla $\zeta$ orada holomorf değildir. Ayrıca $\zeta$, $\sigma = -1$ kenarında sınırlı değildir.
:::

::: answer chk:anzf-product
1. $\xi(s) = \xi(1 - s)$'den $\frac{\xi'}{\xi}(\frac12) = -\frac{\xi'}{\xi}(\frac12)$ elde ederiz ve $\xi(\frac12) > 0$'dır. Demek ki değer $0$'dır.
2. $s = -2m$'de sol tarafın rezidüsü $1$ olan bir kutbu vardır. Sağda bu kutup $-\frac12 \frac{\Gamma'}{\Gamma}(\frac s2 + 1)$'den gelir. $\rho$ üzerinden toplamda onun için bir terim yoktur.
3. $0 < t < \gamma_\rho$ için her eksik $\frac{\gamma_\rho^2 - t^2}{\gamma_\rho^2 + 1/4}$ çarpanı $0$ ile $1$ arasındadır. Bu çarpanlar olmadan çarpım fazla büyüktür.
:::

::: answer chk:anzf-mean-square
1. $\zeta(4) = \frac{\pi^4}{90} = 1.0823\ldots$
2. @lem:anzf-approximation, $|t| \le 2x$ gerektirir ve $x = T$ ile bu, $|t| \le 2T$'dir.
3. $a_n = \mu(n)$, çünkü $\sigma > 1$ için $\frac{1}{\zeta(s)} = \sum \mu(n) n^{-s}$'dir. Ortalama $\sum \mu(n)^2 n^{-4} = \frac{\zeta(4)}{\zeta(8)}$'dir.
:::

::: answer chk:anzf-values
1. Bu sıfır $14.2$'nin altındadır, dolayısıyla çifti en az $\frac{1}{1/4 + 14.2^2} = 0.00494$ ekler. Öteki bütün sıfırlara $0.0231 - 0.0049 = 0.0182$'den az kalır. Demek ki $\frac{2}{1 + \gamma_\rho^2} < 0.0182$ ve $|\gamma_\rho| > 10.4$'tür.
2. Yalnızca birkaç sıfır biliyoruz. Bilinmeyen terimler negatif olabilseydi, alçak bir sıfırın büyük terimi onlarla dengelenebilirdi.
3. $(1, \infty)$ üzerinde pozitif, @eq:anzf-negative gereğince $(0, 1)$ üzerinde negatif, $(-2, 0)$ üzerinde negatif. $(-2, 0]$'da sıfır yoktur ve $\zeta(0) = -\frac12$'dir.
:::

::: answer chk:anzf-computing
1. Örneğin $K = 15$ ve $\frac{|t|}{2}$'den biraz fazla olan $N = 1100$. O zaman 4. adımdaki sınır bunun yeterli olup olmadığını söyler.
2. Hayır. Mertebesi tek sayı olan iki sıfır veya mertebesi çift sayı olan bir sıfır, ızgaranın noktaları arasında işaret değişimi vermez. $Z$ fonksiyonu ayrıca kritik doğrunun dışındaki sıfırlar hakkında hiçbir şey göstermez.
3. $m = \lfloor \sqrt{1000/2\pi} \rfloor = \lfloor 12.6 \rfloor = 12$.
:::

## Alıştırmalar

::: solution exr:anzf-zeta-half
1. $T = a_0 - a_1 + a_2 - \cdots$ olsun. $\Delta a_j$'lerin serisi $T - (a_1 - a_2 + a_3 - \cdots) = T - (a_0 - T) = 2T - a_0$'dır. Demek ki $T = \frac12 a_0 + \frac12 (\Delta a_0 - \Delta a_1 + \cdots)$'dir.
2. Dört kullanım şunu verir:
$$ T = \tfrac12 a_0 + \tfrac14 \Delta a_0 + \tfrac18 \Delta^2 a_0 + \tfrac1{16} \Delta^3 a_0 + \tfrac1{16} \big( \Delta^4 a_0 - \Delta^4 a_1 + \cdots \big) . $$
Son ayraç $0$ ile $\Delta^4 a_0$ arasındadır, çünkü terimleri azalarak $0$'a yakınsar ve işaretleri sırayla değişir. $a_0, \dots, a_4$'ten, yani $n = 10, \dots, 14$'ten, $a_0 = 0.31622777$, $\Delta a_0 = 0.01471642$, $\Delta^2 a_0 = 0.00188021$, $\Delta^3 a_0 = 0.00036904$ ve $\Delta^4 a_0 = 0.00009404$ buluruz. Demek ki $T$, $0.16205108$ ile $0.16205696$ arasındadır. $n \le 9$ olan terimlerin toplamı $0.76695321$'dir ve $n = 10$ teriminin işareti $-$'dir. Demek ki $S = 0.76695321 - T$, $0.604896$ ile $0.604903$ arasındadır.
3. $\zeta(\frac12) = -\frac{S}{\sqrt2 - 1} = -(1 + \sqrt2) S$. Bu, $-1.460365$ ile $-1.460347$ arasındadır. Demek ki $2 \cdot 10^{-5}$'in altında bir hatayla $\zeta(\frac12) = -1.46036$'dır. Gerçek değer $-1.4603545\ldots$'tir.
:::

::: solution exr:anzf-factor-line
$s = \frac12 + it$'de @eq:anzf-factor-symmetric formülündeki iki argüman $\frac{1 - s}{2} = \frac14 - \frac{it}{2}$ ve $\frac s2 = \frac14 + \frac{it}{2}$'dir. Bunlar eşleniktir, dolayısıyla gama değerleri de eşleniktir ve mutlak değerleri aynıdır. $\pi^{s - 1/2} = \pi^{it}$ çarpanının mutlak değeri $1$'dir. Demek ki $|X(\frac12 + it)| = 1$'dir.
:::

::: solution exr:anzf-minus-one-line
@eq:anzf-factor gereğince $|\zeta(-1 + it)| = |X(-1 + it)| \, |\zeta(2 - it)|$'dir. @prop:anzf-factor-size gereğince birinci çarpanın $t^{3/2}$'ye bölümü $(2\pi)^{-3/2} = 0.0635$'e yakınsar. Kısım 2.1'in başı $\frac{\zeta(4)}{\zeta(2)} \le |\zeta(2 - it)| \le \zeta(2)$ olduğunu gösterir. Demek ki şunları alabiliriz:
$$ c = \frac{1}{(2\pi)^{3/2}} \cdot \frac{\zeta(4)}{\zeta(2)} = 0.0417\ldots , \qquad C = \frac{\zeta(2)}{(2\pi)^{3/2}} = 0.1044\ldots $$
:::

::: solution exr:anzf-negative-odd
@eq:anzf-em-remainder formülündeki $s (s + 1) \cdots (s + 2k + 1)$ çarpımı, $s = 1 - 2k$'de $0$ olan $s + 2k - 1$ çarpanını içerir. İntegral yakınsar, çünkü $\sigma = 1 - 2k > -2k - 1$'dir. Demek ki $R_k = 0$'dır. $N = 1$ ile birinci toplam boştur. $T_j$'deki $s (s + 1) \cdots (s + 2j - 2)$ çarpımının $-(2k - 1)$'den $-(2k - 2j + 1)$'e kadar $2j - 1$ çarpanı vardır. Demek ki $1 \le j \le k$ için
$$ T_j = - \frac{B_{2j}}{(2j)!} \cdot \frac{(2k - 1)!}{(2k - 2j)!} = - \frac{1}{2k} \binom{2k}{2j} B_{2j} . $$
İlk iki terim $\frac{1}{s - 1} = -\frac{1}{2k} B_0$ ve $\frac12 = -\frac{1}{2k} \binom{2k}{1} B_1$'dir. İndisi tek sayı olan öteki Bernoulli sayıları $0$'dır. Demek ki
$$ \zeta(1 - 2k) = - \frac{1}{2k} \sum_{i = 0}^{2k} \binom{2k}{i} B_i = - \frac{B_{2k}}{2k} , $$
çünkü toplam $B_{2k}(1) = B_{2k}$'dir. Bu, $n = 2k$ çift sayısı için @prop:gz-zeta-bernoulli önermesidir.
:::

::: solution exr:anzf-trivial-zeros
$\zeta$'nın $m$ mertebeli bir sıfırı, $\frac{\zeta'}{\zeta}$'nın rezidüsü $m$ olan basit bir kutbudur; $\zeta$'nın $m$ mertebeli bir kutbu ise $-m$ rezidüsünü verir. Demek ki @eq:anzf-log-derivative formülünün sağ tarafındaki kutupları ararız.

- $-\frac{1}{s - 1}$ teriminin $s = 1$'deki rezidüsü $-1$'dir. Bu, $\zeta$'nın kutbudur.
- $\rho$ üzerinden toplam, $\rho$ sıfırlarının dışında yerel düzgün yakınsar, dolayısıyla kutupları kritik şeritte olan $\rho$ noktalarıdır.
- $\frac{\Gamma'}{\Gamma}(z)$ fonksiyonunun $z = 0, -1, -2, \dots$'de rezidüsü $-1$ olan basit kutupları vardır, çünkü $\Gamma$'nın orada basit kutupları vardır ve sıfırı yoktur. $z = \frac s2 + 1 = 1 - m$ için $m \ge 1$ olmak üzere $s = -2m$ elde ederiz. Bu noktanın yakınında $z + m - 1 = \frac{s + 2m}{2}$'dir. Demek ki $-\frac12 \frac{\Gamma'}{\Gamma}(\frac s2 + 1)$, $\frac12 \cdot \frac{2}{s + 2m}$ gibi davranır ve rezidüsü $1$'dir.

Demek ki şeridin dışındaki sıfırlar $-2, -4, -6, \dots$'dır ve her birinin mertebesi $1$'dir. $s = 0$'da kutup yoktur, çünkü $\Gamma$'nın $1$'de kutbu yoktur.
:::

::: solution exr:anzf-theta-half
1. @eq:anzf-theta-shift formülünü $a = \frac12$ ile ve $t$ yerine $\frac1t$ ile kullanın. $e(\frac n2) = (-1)^n$ olduğundan
$$ \theta_2\big( \tfrac1t \big) = \sqrt t \sum_{n \in \mathbb{Z}} (-1)^n e^{-\pi n^2 t} . $$
2. $\theta(\frac t4) = \sum_n e^{-\pi (n/2)^2 t}$. $n = 2m$ çift sayıları $\theta(t)$'yi, $n = 2m + 1$ tek sayıları $\sum_m e^{-\pi (m + 1/2)^2 t} = \theta_2(t)$'yi verir.
3. Birinci madde gereğince $\sqrt t \, \theta_2(t) = \sum_n (-1)^n e^{-\pi n^2/t}$'dir. $t \to 0$ için $n \neq 0$ olan bütün terimler $0$'a yakınsar ve $t \le 1$ için toplamları en çok $2 \sum_{n \ge 1} e^{-\pi n/t}$'dir; bu da $0$'a yakınsar. Demek ki limit $1$'dir.
:::

::: solution exr:anzf-pl-strip
1. $\exp(\pi i s) = e^{-\pi t} (\cos \pi\sigma + i \sin \pi\sigma)$. $-i$ çarpı bu sayının gerçek kısmı $e^{-\pi t} \sin \pi\sigma$'dır. Demek ki $|f(\sigma + it)| = \exp(e^{-\pi t} \sin \pi\sigma)$'dır.
2. $\sigma = k$ ve $\sigma = k + 1$ doğrularında sinüs $0$'dır, dolayısıyla her $k$ için orada $|f| = 1$'dir. $k$ çift sayıysa sinüs aralarında pozitiftir ve $t \to -\infty$ iken $|f| \to \infty$ olur. $k$ tek sayıysa sinüs negatiftir ve içeride $|f| < 1$'dir. Demek ki cevap şudur: tam olarak çift sayı olan $k$'ler.
3. Büyüme varsayımı. Böyle bir şeridin orta doğrusunda $t < 0$ için $\log|f| = e^{\pi|t|}$'dir. Demek ki @eq:anzf-pl-growth, $c \ge \pi$ gerektirir, teorem ise $c < \frac{\pi}{b - a} = \pi$ gerektirir.
:::

::: solution exr:anzf-no-zero-six
@eq:anzf-b-sum gereğince $\sum_\rho \operatorname{Re} \frac1\rho = -B < 0.0231$'dir ve bütün terimler pozitiftir. $\rho = \beta_\rho + i\gamma_\rho$, $|\gamma_\rho| \le 6$ olan aşikâr olmayan bir sıfır olsun. Üç durum vardır.

- $\gamma_\rho = 0$ ise $\operatorname{Re} \frac1\rho = \frac{1}{\beta_\rho} > 1$'dir. Bu fazla büyüktür.
- $\gamma_\rho \neq 0$ ve $\beta_\rho = \frac12$ ise $\rho$ ve $\bar\rho$ iki sıfırdır. Bunlar $\frac{1}{1/4 + \gamma_\rho^2} \ge \frac{1}{36.25} > 0.027$ ekler. Bu fazla büyüktür.
- $\gamma_\rho \neq 0$ ve $\beta_\rho \neq \frac12$ ise @prop:anzf-zeros dört farklı sıfır verir. @prop:anzf-no-low-zero içindeki gibi, bunlar en az $\frac{2}{1 + \gamma_\rho^2} \ge \frac{2}{37} > 0.054$ ekler. Bu fazla büyüktür.

Demek ki böyle bir sıfır yoktur.
:::

::: solution exr:anzf-b-value
$s = 0$'da @eq:anzf-log-derivative formülünün sol tarafı $\frac{\zeta'(0)}{\zeta(0)} = \log 2\pi$'dir. Sağda $-\frac{1}{s - 1} = 1$'dir, $\rho$ üzerinden toplamın her terimi $-\frac1\rho + \frac1\rho = 0$'dır ve $\frac{\Gamma'}{\Gamma}(1) = \Gamma'(1) = -\gamma$'dır. Demek ki
$$ \log 2\pi = B + 1 + \tfrac12 \log \pi + \tfrac\gamma2 . $$
$\log 2\pi - \frac12 \log \pi = \log 2 + \frac12 \log \pi = \frac12 \log 4\pi$ olduğundan bu, $B = \frac12 \log 4\pi - 1 - \frac\gamma2$ verir.
:::

::: solution exr:anzf-divergent
$\sum_\rho \frac{1}{|\rho|} = M < \infty$ olduğunu varsayın. O zaman $b = \sum_\rho \frac1\rho$ mutlak yakınsar ve @eq:anzf-product, $\xi(s) = \frac12 e^{(B + b) s} \prod_\rho (1 - \frac s\rho)$ olur. $|1 - \frac s\rho| \le 1 + \frac{|s|}{|\rho|} \le e^{|s|/|\rho|}$ olduğundan çarpımın mutlak değeri en çok $e^{M|s|}$'dir. Demek ki $\sigma \ge 2$ için $\log \xi(\sigma) \le (|B + b| + M) \sigma$'dır. Ama @lem:anzf-xi-order gereğince $\frac{\log \xi(\sigma)}{\sigma} \to \infty$'dur. Bu çelişki toplamın ıraksadığını gösterir.
:::

::: solution exr:anzf-unbounded
1. Seri $S \le \zeta(\sigma)$ verir. Öteki yön için $\zeta(s)^k = \sum_n d_k(n) n^{-s}$ yazın; burada $d_k(n) \ge 1$, $n$'yi $k$ çarpanın sıralı bir çarpımı olarak yazmanın yollarını sayar. Bu seri $\sigma > 1$ için mutlak yakınsar. $|\zeta(\sigma + it)|^{2k}$'nin ortalaması en çok $S^{2k}$'dir, dolayısıyla @prop:anzf-mean-dirichlet şunu verir:
$$ \sum_{n = 1}^\infty d_k(n)^2 n^{-2\sigma} \le S^{2k} . $$
$N \ge 2$'yi sabit tutun ve $2^L \ge N$ olan bir $L$ seçin. O zaman $\big( \sum_{n \le N} n^{-\sigma} \big)^k = \sum_n c_n n^{-\sigma}$'dır; burada $c_n \le d_k(n)$, bütün çarpanları en çok $N$ olan çarpımları sayar. $c_n \neq 0$ ise $n$'nin yalnızca $p \le N$ asal çarpanları vardır ve her birinin üssü en çok $kL$'dir, çünkü $p^e \le N$, $e \le L$ verir. Demek ki en çok $(kL + 1)^N$ tane $c_n$ sayısı $0$'dan farklıdır. Cauchy ve Schwarz eşitsizliği gereğince
$$ \Big( \sum_{n \le N} n^{-\sigma} \Big)^{2k} \le (kL + 1)^N \sum_n d_k(n)^2 n^{-2\sigma} \le (kL + 1)^N S^{2k} . $$
$2k$. dereceden kökü alın ve $k \to \infty$ yapın. $(kL + 1)^{N/2k} \to 1$ olduğundan $\sum_{n \le N} n^{-\sigma} \le S$ elde ederiz. Şimdi $N \to \infty$ alın. Demek ki $\zeta(\sigma) \le S$'dir.
2. $t \ge 1$ için $|\zeta(\frac12 + it)| \le M_1$ olduğunu varsayın. $\frac12 \le \sigma \le 2$, $t \ge 1$ yarım şeridinde $\zeta$ fonksiyonu holomorftur ve @cor:anzf-polynomial-growth gereğince büyümesi polinom büyümesidir. $\sigma = 2$ üzerinde en çok $\zeta(2)$'dir ve $t = 1$'deki doğru parçası üzerinde sınırlıdır. Demek ki @thm:anzf-phragmen-lindelof, yarım şeritte $|\zeta(s)| \le M$ olan tek bir $M$ sabiti verir. Birinci madde gereğince $(1, 2]$ içindeki bütün $\sigma$'lar için $\zeta(\sigma) \le M$'dir. Ama $\sigma \to 1^+$ iken $\zeta(\sigma) \to \infty$'dur. Bu bir çelişkidir.
:::

::: solution exr:anzf-three-lines
$\eta > 0$ olsun ve $m_1 = M(a) + \eta$ ile $m_2 = M(b) + \eta$ koyun. Bu sayılar pozitiftir. Şu olsun:
$$ g(s) = f(s) \, m_1^{-\frac{b - s}{b - a}} \, m_2^{-\frac{s - a}{b - a}} . $$
İki kuvvet $s$'nin üstel fonksiyonlarıdır, dolayısıyla $g$ kapalı şeritte sürekli ve içeride holomorftur. Bir kuvvetin mutlak değeri yalnızca $\sigma$'ya bağlıdır, dolayısıyla $|g(s)| = |f(s)| \, m_1^{-(b - \sigma)/(b - a)} m_2^{-(\sigma - a)/(b - a)}$'dır. $f$ sınırlı olduğundan bu, şeritte sınırlıdır. $\sigma = a$ için $\frac{|f(s)|}{m_1} \le 1$, $\sigma = b$ için $\frac{|f(s)|}{m_2} \le 1$'dir. @thm:anzf-phragmen-lindelof gereğince şeritte $|g| \le 1$'dir. Demek ki $|f(s)|^{b - a} \le m_1^{b - \sigma} m_2^{\sigma - a}$'dır. $\eta \to 0$ alın ve $t$ üzerinden supremum alın.
:::

::: solution exr:anzf-xi-derivative
$\sigma \ge 1$ olsun. O zaman $\xi(s) \neq 0$'dır, çünkü $\xi$'nin bütün sıfırları açık şerittedir. @eq:anzf-xi-log-derivative ve @eq:anzf-b-sum gereğince,
$$ \operatorname{Re} \frac{\xi'}{\xi}(s) = B + \sum_\rho \operatorname{Re} \frac{1}{s - \rho} + \sum_\rho \operatorname{Re} \frac1\rho = \sum_\rho \frac{\sigma - \beta_\rho}{|s - \rho|^2} . $$
$\beta_\rho < 1 \le \sigma$ olduğundan her terim pozitiftir ve en az bir sıfır vardır. Demek ki $\xi'(s) \neq 0$'dır. $\sigma \le 0$ için $\xi(s) = \xi(1 - s)$'den çıkan $\xi'(s) = -\xi'(1 - s)$ eşitliğini kullanın. $1 - s$ noktasının gerçek kısmı en az $1$'dir, dolayısıyla yine $\xi'(s) \neq 0$'dır.
:::

::: solution exr:anzf-fourth-moment
$\sigma > 1$ için $\zeta(s)^2 = \sum_n \tau(n) n^{-s}$ serisi mutlak yakınsar; burada $\tau(n)$, $n$'nin bölenlerinin sayısıdır. $a_n = \tau(n)$ ile @prop:anzf-mean-dirichlet gereğince $|\zeta(\sigma + it)|^4$'ün ortalaması $\sum_n \tau(n)^2 n^{-2\sigma}$'ya yakınsar. $\tau^2$ fonksiyonu çarpımsaldır ve $\tau(p^k)^2 = (k + 1)^2$'dir, dolayısıyla @thm:ands-euler-product gereğince toplam, $x = p^{-2\sigma}$ ile $\sum_k (k + 1)^2 x^k$'nin asallar üzerinden çarpımıdır. $\frac{x}{(1 - x)^2} = \sum_{k \ge 0} (k + 1) x^{k + 1}$'den türev alarak şunu elde ederiz:
$$ \sum_{k = 0}^\infty (k + 1)^2 x^k = \frac{1 + x}{(1 - x)^3} = \frac{1 - x^2}{(1 - x)^4} . $$
$(1 - p^{-2\sigma})^{-4}$ çarpanlarının çarpımı $\zeta(2\sigma)^4$, $1 - p^{-4\sigma}$ çarpanlarının çarpımı $\frac{1}{\zeta(4\sigma)}$'dır.
:::

::: hint exr:anzf-riemann-memoir
Önce şu ifadeleri arayın: devam, iki ispatıyla birlikte fonksiyonel denklem ve kuvvet serisiyle $\xi$ fonksiyonu. Sonra $T$ yüksekliğine kadar olan sıfırların sayısını, bunların gerçek kısımları hakkındaki cümleyi ve sıfırlar üzerinden çarpımı arayın. En son, asalların sayısı için sıfırlar üzerinden toplam içeren formül ve $\pi(x)$'in logaritmik integralle karşılaştırılması gelir. Bunları üç listeye ayırın: yazıda ispatlananlar, kısa bir gerekçeyle ifade edilenler ve olası denilenler. Yazının dışındaki ispatlar için fonksiyonel denklemi N5, Kısım 12.7 ile, çarpımı @thm:anzf-product ile, sıfırların sayımını ve asallar için formülü Bölüm 7 ile karşılaştırın. Gerçek kısımlar hakkındaki cümle Riemann hipotezidir ve Aralık 2026 itibarıyla hakem değerlendirmesinden geçmiş bir ispatı yoktur.
:::

::: hint exr:anzf-siegel
1. Biri, $\zeta(s)$'nin büyük $t$ için bir açılımıdır ve ilk terimleri @eq:anzf-riemann-siegel formülüdür. Öteki, $\zeta(s)$'yi düzlemdeki doğrular üzerinden iki integralle yazar.
2. Önce $X(\frac12 + it) = e^{-2i\vartheta(t)}$ olduğunu gösterin: $Z(t) = e^{i\vartheta(t)} \zeta(\frac12 + it)$'yi eşleniğiyle karşılaştırın veya @eq:anzf-factor-symmetric formülünü kullanın. Sonra formülü $e^{i\vartheta(t)}$ ile çarpın. İki toplam eşlenik sayılar olur ve $2 \operatorname{Re} (n^{-1/2} e^{i\vartheta(t) - it \log n})$, @eq:anzf-riemann-siegel formülündeki toplamın bir terimidir.
:::

::: solution exr:anzf-compute
Sabit tutulan $K$ için @eq:anzf-em-bound sınırı, $N^{-2K - 3/2}$ çarpı $N$'ye bağlı olmayan bir sayıdır. Demek ki $N$'ye göre azalır ve yarıya bölerek yapılan bir arama en küçük $N$'yi bulur (programda `LeastN`).

| $K$ | en küçük $N$ | sınır | $N + K$ adım |
|---|---|---|---|
| $5$ | $1341$ | $4.98 \cdot 10^{-11}$ | $1346$ |
| $10$ | $484$ | $4.84 \cdot 10^{-11}$ | $494$ |
| $20$ | $279$ | $4.70 \cdot 10^{-11}$ | $299$ |

Üç seçim de $\zeta(\frac12 + 1000i) = 0.3563343672 + 0.9319978312i$ ve $|\zeta(\frac12 + 1000i)| = 0.9977946375$ verir. En az işi $K = 20$ seçimi gerektirir.
:::

::: solution exr:anzf-lean
Birinci teorem denkliğin bir yönünü ve aşikâr sıfırlardaki değerleri kullanır; ikincisi iki kütüphane teoremini çelişki yoluyla kullanır.

```lean
import Mathlib

theorem zeros_left :
    {s : ℂ | riemannZeta s = 0 ∧ s.re ≤ 0} =
      Set.range (fun n : ℕ => (-2 * (n + 1) : ℂ)) := by
  ext s
  constructor
  · rintro ⟨h0, hs⟩
    obtain ⟨n, hn⟩ := (riemannZeta_eq_zero_iff_of_re_nonpos hs).mp h0
    exact ⟨n, hn.symm⟩
  · rintro ⟨n, rfl⟩
    refine ⟨riemannZeta_neg_two_mul_nat_add_one n, ?_⟩
    have h : (-2 * ((n : ℂ) + 1)).re = -2 * ((n : ℝ) + 1) := by simp
    show (-2 * ((n : ℂ) + 1)).re ≤ 0
    rw [h]
    have : (0 : ℝ) ≤ n := Nat.cast_nonneg n
    linarith

theorem other_zeros {s : ℂ} (h0 : riemannZeta s = 0)
    (h : ∀ n : ℕ, s ≠ -2 * (n + 1)) : 0 < s.re ∧ s.re < 1 := by
  constructor
  · by_contra hs
    obtain ⟨n, hn⟩ := (riemannZeta_eq_zero_iff_of_re_nonpos (not_lt.mp hs)).mp h0
    exact h n hn
  · by_contra hs
    exact riemannZeta_ne_zero_of_one_le_re (not_lt.mp hs) h0
```
:::
