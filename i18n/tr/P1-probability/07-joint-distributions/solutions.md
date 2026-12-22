---
title: Çözümler
source: content/P1-probability/07-joint-distributions/solutions.md
source_hash: "a1245103"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:jd-random-vectors
1. $F_{X,Y}(3.5, 2) = \mathbb{P}(X \le 3) \, \mathbb{P}(Y \le 2) = \frac{3 \cdot 2}{36} = \frac16$. Dikdörtgen formülü $\mathbb{P}(2 < X \le 4, \ 1 < Y \le 3) = \frac{4 \cdot 3 - 2 \cdot 3 - 4 \cdot 1 + 2 \cdot 1}{36} = \frac{4}{36} = \frac19$ sonucunu verir.
2. $\{X \le x, X \le y\} = \{X \le \min(x, y)\}$ olduğundan $F_{X,Y}(x, y) = F_X(\min(x, y))$ olur.
3. $x, y \ge 0$ için $F_X(x) = 1 - e^{-x}$ ve $F_Y(y) = 1 - e^{-2y}$. Buradan $\mathbb{P}(X \le 1, Y > 1) = F_X(1) - F(1, 1) = (1 - e^{-1}) e^{-2} \approx 0.086$ bulunur.
:::

::: answer chk:jd-joint-densities
1. $\mathbb{P}(X = Y) = p(0, 0) + p(1, 1) + p(2, 2) = \frac18 + \frac28 + \frac18 = \frac12$ ve $\mathbb{P}(Y - X = 1) = p(0, 1) + p(1, 2) + p(2, 3) = \frac12$.
2. $\int_0^1 \int_0^2 xy \, dy \, dx = \frac12 \cdot 2 = 1$ olduğundan $c = 1$. Sonra $[0, 1]$ üzerinde $f_X(x) = \int_0^2 xy \, dy = 2x$ ve $[0, 2]$ üzerinde $f_Y(y) = \int_0^1 xy \, dx = \frac{y}{2}$ olur.
3. Yoğunluk $0 < x < y < 1$ üçgeni üzerinde 2'dir. $y > 2x$ olan kısım, köşeleri $(0, 0)$, $(0, 1)$ ve $(\frac12, 1)$ olan ve alanı $\frac14$ olan üçgendir. Böylece $\mathbb{P}(Y > 2X) = 2 \cdot \frac14 = \frac12$ olur.
4. $\mathbb{P}(\max(X, Y) = k) = \frac{2k - 1}{36}$ olduğundan $\mathbb{E}[\max(X, Y)] = \frac{1 + 6 + 15 + 28 + 45 + 66}{36} = \frac{161}{36} \approx 4.47$ bulunur.
:::

::: answer chk:jd-independence
1. $(0, 2)$ hücresi: $p(0, 2) = 0$ ama $\mathbb{P}(X = 0) \, \mathbb{P}(Y = 2) = \frac14 \cdot \frac38 > 0$.
2. Evet: $6 e^{-2x - 3y} = 2e^{-2x} \cdot 3 e^{-3y}$, yani marjinal olan iki yoğunluğun çarpımıdır.
3. Hayır. $X + Y > 1.8$ ise $X > 0.8$ ve $Y > 0.8$ olur, dolayısıyla $|X - Y| < 0.2$ olur. Bu yüzden $\mathbb{P}(X + Y > 1.8, \ X - Y > 0.2) = 0$ olur, ama iki olayın da olasılığı pozitiftir.
:::

::: answer chk:jd-sums
1. $s = 0, 1, 2, 3, 4$ için $\mathbb{P}(X + Y = s)$ değerleri sırasıyla $\frac19$, $\frac29$, $\frac39$, $\frac29$, $\frac19$'dur.
2. @thm:jd-poisson-sum gereğince toplam çağrı sayısı $\operatorname{Poisson}(3)$ dağılımına sahiptir, bu yüzden olasılık $e^{-3} \approx 0.050$ olur.
3. Toplamın yoğunluğu $[0, 1]$ üzerinde $s$'dir, dolayısıyla $\mathbb{P}(U_1 + U_2 \le 0.5) = \int_0^{0.5} s \, ds = \frac18$. Birim karede $u_1 + u_2 \le 0.5$ üçgeninin alanı $\frac12 \cdot 0.5^2 = \frac18$'dir.
:::

::: answer chk:jd-covariance
1. $\operatorname{Var}(2X - Y) = 4 \cdot 4 + 9 = 25$ ve $\operatorname{Cov}(X + Y, X - Y) = \operatorname{Var}(X) - \operatorname{Var}(Y) = -5$.
2. $\operatorname{Cov}(X, -3X + 5) = -3 \operatorname{Var}(X)$ ve $\sigma(-3X + 5) = 3 \sigma(X)$ olduğundan $\rho = -1$.
3. $T = 10 - H$ olduğundan $\operatorname{Cov}(H, T) = -\operatorname{Var}(H) = -2.5$ ve $\rho(H, T) = -1$.
:::

::: answer chk:jd-change-of-variables
1. $0 \le r \le 1$ için $\mathbb{P}(R \le r) = \frac{\pi r^2}{\pi} = r^2$ olduğundan $R$'nin yoğunluğu $[0, 1]$ üzerinde $2r$'dir.
2. $\mathbb{P}(R > 2) = e^{-2} \approx 0.135$. Açı $R$'den bağımsızdır ve düzgündür, bu yüzden $\mathbb{P}(Y > 0, R \le 1) = \frac12 (1 - e^{-1/2}) \approx 0.197$.
3. $2 |\sin(\Delta / 2)|$ kirişi, $|\sin(\Delta/2)| > \frac12$ olduğunda 1'den uzundur. $\Delta / 2$ açısı $[0, \pi)$ üzerinde düzgündür ve koşul $(\frac{\pi}{6}, \frac{5\pi}{6})$ üzerinde sağlanır. Bu yüzden olasılık $\frac23$'tür.
:::

::: answer chk:jd-bivariate-normal
1. $\operatorname{Var}(X + Y) = 1 + 1 + 2 \cdot 0.6 = 3.2$ ve $X + Y \sim \mathcal{N}(0, 3.2)$. Böylece $\mathbb{P}(X + Y > 2) = 1 - \Phi(2 / \sqrt{3.2}) \approx 1 - \Phi(1.12) \approx 0.13$.
2. $\operatorname{Cov}(X, Y - aX) = \rho - a$ olduğundan $a = \rho$. Evet, @prop:jd-bivariate-normal önermesinin 3. maddesi gereğince.
3. $y = -x$ doğrusu boyunca. Yarı eksenlerin oranı $\sqrt{(1 - \rho)/(1 + \rho)} = \sqrt{1.3 / 0.7} \approx 1.36$'dır.
:::

## Alıştırmalar

::: solution exr:jd-table-marginals
1. $X$, $0, 1, 2$ değerlerini sırasıyla $0.3$, $0.5$, $0.2$ olasılıklarıyla alır; $Y$ ise $0, 1$ değerlerini $0.4$, $0.6$ olasılıklarıyla alır.
2. Hayır: $p(0, 0) = 0.1$ ama $\mathbb{P}(X = 0) \, \mathbb{P}(Y = 0) = 0.12$.
3. $\mathbb{P}(X > Y) = p(1, 0) + p(2, 0) + p(2, 1) = 0.4$. Sonra $\mathbb{E}[XY] = 1 \cdot 0.3 + 2 \cdot 0.1 = 0.5$, $\mathbb{E}[X] = 0.9$ ve $\mathbb{E}[Y] = 0.6$ olduğundan $\operatorname{Cov}(X, Y) = 0.5 - 0.54 = -0.04$.
:::

::: solution exr:jd-cdf-rectangle
1. $0 \le x \le 1$ için $F_X(x) = F(x, 1) = \frac12 x(x + 1)$.
2. $F(1, 1) - F(\frac12, 1) - F(1, \frac12) + F(\frac12, \frac12) = 1 - \frac38 - \frac38 + \frac18 = \frac38$.
3. $F = \frac12 (x^2 y + x y^2)$ olduğundan $\frac{\partial F}{\partial x} = xy + \frac12 y^2$ ve $\frac{\partial^2 F}{\partial x \, \partial y} = x + y$, yani @ex:jd-x-plus-y örneğindeki yoğunluk.
:::

::: solution exr:jd-factor-check
1. $f_X(x) = e^{-x}$ ve $f_Y(y) = e^{-y}$; $f = f_X f_Y$ olduğundan bağımsızdırlar.
2. $(0, 1)$ üzerinde $f_X(x) = \int_x^1 8xy \, dy = 4x(1 - x^2)$ ve $f_Y(y) = \int_0^y 8xy \, dx = 4y^3$. Çarpım $x > y$ için pozitiftir, oysa orada $f = 0$'dır; bu yüzden bağımlıdırlar (@pit:jd-region-not-product).
3. $[-1, 1]$ üzerinde $f_X(x) = \frac14 \int_{-1}^1 (1 + xy) \, dy = \frac12$ ve $f_Y = \frac12$ de aynıdır. Çarpım $\frac14 \ne f$ olduğundan bağımlıdırlar.
:::

::: solution exr:jd-exponential-sum
1. $s > 0$ için $f_{X+Y}(s) = \int_0^s \lambda e^{-\lambda x} \lambda e^{-\lambda (s - x)} \, dx = \lambda^2 e^{-\lambda s} \int_0^s dx = \lambda^2 s e^{-\lambda s}$.
2. İlk $n$ değişkenin toplamı $S_n$, @prop:jd-functions-independent gereğince $X_{n+1}$'den bağımsızdır. $S_n$ belirtilen yoğunluğa sahipse $f_{S_{n+1}}(s) = \int_0^s \frac{\lambda^n x^{n-1} e^{-\lambda x}}{(n-1)!} \lambda e^{-\lambda (s - x)} dx = \frac{\lambda^{n+1} e^{-\lambda s}}{(n-1)!} \cdot \frac{s^n}{n}$ olur ve bu, $n + 1$ için formüldür.
3. $\lambda = 1$ ile $\mathbb{P}(X + Y > 3) = \int_3^\infty s e^{-s} \, ds = (1 + 3) e^{-3} \approx 0.199$.
:::

::: solution exr:jd-indicator-covariance
1. Topların her sıralaması eşit olasılıklıdır, bu yüzden $i$'inci çekilişteki top, her top için $\frac1N$ olasılıkla o toptur. $i$'inci ve $j$'inci çekilişlerdeki top çifti, her sıralı çift için $\frac{1}{N(N-1)}$ olasılıkla o çifttir. Kırmızı topları ve kırmızı topların sıralı ikililerini sayın.
2. $\operatorname{Cov}(I_i, I_j) = \frac{K(K-1)}{N(N-1)} - \frac{K^2}{N^2} = -\frac{p(1 - p)}{N - 1}$. $i$'inci çekilişte gelen kırmızı top, $j$'inci çekiliş için daha az kırmızı top bırakır.
3. $\operatorname{Var}\big( \sum_i I_i \big) = np(1-p) - n(n-1) \frac{p(1-p)}{N-1} = np(1 - p) \frac{N - n}{N - 1}$.
:::

::: solution exr:jd-min-max
1. $\mathbb{E}[m] = \int_0^1 x \cdot 2(1 - x) \, dx = \frac13$ ve $\mathbb{E}[M] = \int_0^1 y \cdot 2y \, dy = \frac23$.
2. $\{m, M\} = \{U, V\}$ olduğundan $mM = UV$ ve $\mathbb{E}[mM] = \mathbb{E}[U] \, \mathbb{E}[V] = \frac14$. Böylece $\operatorname{Cov}(m, M) = \frac14 - \frac29 = \frac{1}{36}$.
3. $\mathbb{E}[m^2] = \int_0^1 x^2 \cdot 2(1 - x) \, dx = \frac16$ olduğundan $\operatorname{Var}(m) = \frac16 - \frac19 = \frac{1}{18}$. Aynı şekilde $\operatorname{Var}(M) = \frac12 - \frac49 = \frac{1}{18}$. Böylece $\rho(m, M) = \frac{1/36}{1/18} = \frac12$.
:::

::: solution exr:jd-binomial-sum
1. $q = 1 - p$ ile $\mathbb{P}(X + Y = j) = \sum_k \binom{m}{k} p^k q^{m-k} \binom{n}{j-k} p^{j-k} q^{n-j+k} = p^j q^{m+n-j} \sum_k \binom{m}{k} \binom{n}{j-k} = \binom{m+n}{j} p^j q^{m+n-j}$.
2. $j$ kişilik bir grupta belirli bir $k$ için $k$ kadın ve $j - k$ erkek vardır ve böyle $\binom{m}{k} \binom{n}{j-k}$ grup bulunur.
3. $X$, $m + n$ bağımsız denemenin ilk $m$ tanesindeki başarıları, $Y$ ise son $n$ tanesindeki başarıları saysın. @prop:jd-functions-independent gereğince bağımsızdırlar ve $X + Y$ bütün başarıları sayar.
:::

::: solution exr:jd-lean-covariance
```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} [MeasurableSpace Ω] {μ : Measure Ω} {X Y : Ω → ℝ}
    (h : IndepFun X Y μ) (hX : MemLp X 2 μ) (hY : MemLp Y 2 μ) :
    cov[X, Y; μ] = 0 := by
  exact h.covariance_eq_zero hX hY
```

`MemLp X 2 μ`, $X$'in bir sıfır kümesi farkıyla ölçülebilir olduğunu ve $\mathbb{E}[X^2] < \infty$ olduğunu söyler: yani @prop:jd-covariance-rules önermesindeki sonlu ikinci moment.
:::

::: solution exr:jd-bertrand-sim
1. $(2026, 7)$ tohumuyla paketin testi, @sec:jd-change-of-variables kısmındaki tabloyu yazdırır.
2. Bir model fonksiyonu, orta nokta modelindeki gibi reddetme yöntemiyle diskte bir nokta ve $[0, \pi)$ üzerinde düzgün bir $\varphi$ açısı çeker. Kirişin merkeze uzaklığı $|x \sin \varphi - y \cos \varphi|$'dir. $10^6$ kiriş ve $(2026, 11)$ tohumuyla uzun kirişlerin sıklığı $0.6081$'dir.
3. Kiriş, $R |\sin \Phi| < \frac12$ olduğunda uzundur. $R \le \frac12$ için bu her zaman sağlanır. $R = r > \frac12$ için olasılığı $\frac{2}{\pi} \arcsin \frac{1}{2r}$'dir. $R$'nin yoğunluğu $2r$ ile ve kısmi integrasyonla şu bulunur:
$$ \frac14 + \int_{1/2}^1 2r \cdot \frac{2}{\pi} \arcsin \frac{1}{2r} \, dr = \frac13 + \frac{\sqrt3}{2\pi} \approx 0.6090 . $$
Simülasyon bu değere en çok 2 standart sapma uzaklıktadır; bir standart sapma $0.0005$'tir. Her yeni model yeni bir cevap verir.
:::

::: hint exr:jd-convolution-general
1. $\mathbb{P}(S \le t) = \int_{-\infty}^{\infty} \int_{-\infty}^{t - x} f(x, y) \, dy \, dx$. İç integralde $y = s - x$ koyun ve sırayı değiştirin.
2. $s \le 1$ için $f(x, s - x) = s$ integrandı $0 \le x \le s$ aralığında sıfırdan farklıdır; $s \ge 1$ için $s - 1 \le x \le 1$ aralığında.
3. $\mathbb{E}[S] = \frac76$ ve ayrıca $\mathbb{E}[X] + \mathbb{E}[Y] = 2 \cdot \frac{7}{12}$.
:::

::: hint exr:jd-uncorrelated-dependent
1. $\mathbb{E}[XY] = \frac12 \mathbb{E}[\sin 2\Theta] = 0$ ama $X^2 + Y^2 = 1$.
2. $X = a + bI$ ve $Y = c + dJ$ ise ($I$, $J$ gösterge değişkenleri), $\operatorname{Cov}(I, J) = 0$ koşulu $\mathbb{P}(I = 1, J = 1) = \mathbb{P}(I = 1) \, \mathbb{P}(J = 1)$ eşitliğini verir. Diğer üç hücre çıkarmayla bulunur.
3. $(X, Y)$ çiftini $(\pm 1, 0)$ ve $(0, \pm 1)$ olmak üzere dört nokta üzerinde düzgün alın.
:::

::: hint exr:jd-ratio-cauchy
1. $X = R \cos \Theta$ ve $Y = R \sin \Theta$.
2. Tanjantın periyodu $\pi$'dir, bu yüzden $\tan \Theta$, $(-\frac{\pi}{2}, \frac{\pi}{2})$ içinde düzgün bir açının tanjantı ile aynı dağılıma sahiptir. Sonra $\mathbb{P}(\tan \Theta \le t) = \frac12 + \frac{1}{\pi} \arctan t$.
3. $X$ sık sık 0'a yakındır, bu yüzden oran sık sık büyüktür.
:::

::: hint exr:jd-ellipse-probability
1. @prop:jd-bivariate-normal önermesinin 3. maddesi $(X, W)$ çiftine $(Z_1, Z_2)$ dağılımını verir.
2. @eq:jd-complete-square denklemini kullanın.
3. Bölge $X^2 + W^2 \le c$ bölgesidir; @ex:jd-polar-normal örneğini kullanın.
4. $q$ olasılığı için $c = -2 \log(1 - q)$: $0.58$, $1.39$, $2.77$ ve $5.99$.
:::

::: hint exr:jd-bertrand
1. $\ell \in [0, 2]$ için: uç noktalar modelinde $\mathbb{P}(L \le \ell) = \frac{2}{\pi} \arcsin \frac{\ell}{2}$; yarıçap modelinde $1 - \sqrt{1 - \ell^2/4}$; orta nokta modelinde $\ell^2 / 4$. $\ell = \sqrt 3$ için bunlar $\frac23$, $\frac12$ ve $\frac34$'tür ve uzun bir kirişin olasılıkları $1 - \frac23 = \frac13$, $1 - \frac12 = \frac12$ ve $1 - \frac34 = \frac14$'tür.
2. Jaynes, çember döndürüldüğünde, ölçeklendiğinde ya da çubuklara göre biraz kaydırıldığında cevabın değişmemesini ister. Yalnızca cevabı $\frac12$ olan yarıçap modeli bunu sağlar ve onun çubuk deneyi de bununla uyuştu [@jaynes1973].
3. Uzun kirişleri sayın ve oranı $\sqrt{p(1-p)/n}$ standart sapmasıyla $\frac13$, $\frac12$ ve $\frac14$ ile karşılaştırın.
:::
