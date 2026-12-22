---
title: Çözümler
source: content/P1-probability/08-conditional-expectation/solutions.md
source_hash: "f50e2770"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ce-discrete
1. $X = 0$ verildiğinde son iki atış $Y$'yi belirler, bu yüzden $Y$'nin 0, 1, 2 değerlerini alma olasılıkları $\frac14, \frac12, \frac14$'tür. $Y = 3$ verildiğinde @fig:ce-table içindeki $(1, 3)$ ve $(2, 3)$ hücrelerinin ikisi de $\frac{2}{16}$ içerir, bu yüzden $X$'in 1 ya da 2 olma olasılıkları $\frac12$'şerdir.
2. $(1, 6), \ldots, (6, 1)$ altı ikilisinin toplamı 7'dir ve olasılıkları eşittir, bu yüzden $x = 1, \ldots, 6$ için $p_{X \mid S}(x \mid 7) = \frac16$ ve $\mathbb{E}[X \mid S = 7] = 3.5$ olur.
3. Hayır. Her $x$ için $y$ üzerinden toplam 1'dir ama $x$ üzerinden toplamın 1 olması gerekmez. @fig:ce-table içinde $x = 0, 1, 2$ için $p_{Y \mid X}(0 \mid x)$ değerleri $\frac14, 0, 0$'dır ve toplamları $\frac14$'tür.
:::

::: answer chk:ce-densities
1. $0 < x < 1$ için $f_X(x) = \int_0^x 2 \, dy = 2x$. Böylece $0 < y < x$ için $f_{Y \mid X}(y \mid x) = \frac{2}{2x} = \frac1x$ olur: $X = x$ verildiğinde $Y$, $(0, x)$ üzerinde düzgündür ve $\mathbb{E}[Y \mid X = x] = \frac x2$.
2. $0 < y < x < 1$ için $f_{X,Y}(x, y) = f_X(x) f_{Y \mid X}(y \mid x) = \frac1x$. Sonra $0 < y < 1$ için $f_Y(y) = \int_y^1 \frac{dx}{x} = -\ln y$.
3. $\mathbb{P}(K = 1) = \int_0^1 p \, dp = \frac12$ ve $\mathbb{P}(K = 0) = \int_0^1 (1 - p) \, dp = \frac12$.
:::

::: answer chk:ce-tower
1. $\mathbb{E}[XY] = \mathbb{E}[\mathbb{E}[XY \mid X]] = \mathbb{E}[X \, \mathbb{E}[Y \mid X]] = \mathbb{E}[X(X + 1)]$. Burada $X$, $n = 2$ ve $p = \frac12$ ile binomdur, bu yüzden $\mathbb{E}[X] = 1$ ve $\mathbb{E}[X^2] = \frac12 + 1 = \frac32$. Böylece $\mathbb{E}[XY] = \frac52$.
2. $N = n$ verildiğinde satışların ortalaması $20n$'dir, bu yüzden $\mathbb{E}[\text{satışlar}] = \mathbb{E}[20N] = 1000$ avro.
3. Doğrusallık ve kule kuralıyla $\mathbb{E}[Y - \mathbb{E}[Y \mid X]] = \mathbb{E}[Y] - \mathbb{E}[\mathbb{E}[Y \mid X]] = \mathbb{E}[Y] - \mathbb{E}[Y] = 0$.
:::

::: answer chk:ce-variance
1. 3, 6, 9 toprak ortalamalarından sapmaların kareleri 1, 0, 0, 1 ile 4, 1, 1, 4 ile 9, 1, 1, 9'dur, bu yüzden varyanslar $\frac12$, $\frac52$ ve 5'tir. Grup içi kısım $\frac13 (\frac12 + \frac52 + 5) = \frac83$'tür. Gruplar arası kısım $\frac13 (9 + 0 + 9) = 6$'dır. 6'dan on iki sapmanın kareleri toplamı 104 eder, bu yüzden toplam $\frac{104}{12} = \frac{26}{3} = \frac83 + 6$ olur.
2. $\mathbb{E}[Y \mid X] = \frac X2$ ve $\operatorname{Var}(Y \mid X) = \frac{X^2}{12}$. Böylece $\operatorname{Var}(Y) = \mathbb{E}[\frac{X^2}{12}] + \operatorname{Var}(\frac X2) = \frac{1}{36} + \frac{1}{48} = \frac{7}{144}$.
3. Bağımsız $X$ ve $Y$ için $\mathbb{E}[Y \mid X] = \mathbb{E}[Y]$ sabittir, bu yüzden varyansı 0'dır. Eşitlik yalnızca $\operatorname{Var}(Y) = 0$ olduğunda, yani $Y$ 1 olasılıkla sabit olduğunda geçerlidir.
:::

::: answer chk:ce-best-predictor
1. En iyi kestirici $\mathbb{E}[Y \mid X] = X + 1$'dir. Hata kareler ortalaması $\mathbb{E}[\operatorname{Var}(Y \mid X)] = \frac12$'dir, çünkü son iki atışın varyansı $X$ ne olursa olsun $\frac12$'dir.
2. $\mathbb{E}[Y \mid X = 2] = 0.5 \cdot 2 = 1$ ve hata kareler ortalaması $1 - 0.25 = 0.75$'tir. Simetri nedeniyle $\mathbb{E}[X \mid Y = 2] = 1$ de olur.
3. En iyi doğrusal kestirici, $a + bX$ biçimindeki daha küçük fonksiyon ailesindeki en iyi kestiricidir. Diskte $\operatorname{Cov}(X, Y) = 0$'dır, bu yüzden en iyi doğrusal kestirici $\mathbb{E}[Y] = \frac{4}{3\pi}$ sabitidir ve hatası $\operatorname{Var}(Y) \approx 0.0699$'dur. $\frac12 \sqrt{1 - x^2}$ eğrisinin hatası $\frac{1}{16} = 0.0625$'tir.
:::

::: answer chk:ce-general
1. $B = \{x\}$ için 2. özellik $\mathbb{E}[Y \mathbf{1}_{\{X = x\}}] = g(x) \, p_X(x)$ der. $p_X(x) > 0$'a bölün: $g(x) = \mathbb{E}[Y \mathbf{1}_{\{X = x\}}] / \mathbb{P}(X = x) = \mathbb{E}[Y \mid X = x]$.
2. $x \mapsto x^3$ dönüşümünün sürekli tersi $t \mapsto t^{1/3}$'tür, bu yüzden $X$ ve $X^3$ aynı olayları belirler. $x \mapsto x^2$ dönüşümü işareti kaybeder. Olasılıkları $\frac12$ olan $X = \pm 1$ ve $Y = X$ için $\mathbb{E}[Y \mid X] = X$ ama $\mathbb{E}[Y \mid X^2] = 0$.
3. Bandın olasılığı $\frac{1}{4\pi} \cdot 2\pi \int_{-\varepsilon}^{\varepsilon} \cos \varphi \, d\varphi = \sin \varepsilon$'dur. İki dilimin olasılığı $\frac{1}{4\pi} \cdot 4\varepsilon \int_{-\pi/2}^{\pi/2} \cos \varphi \, d\varphi = \frac{2\varepsilon}{\pi}$'dir.
:::

::: answer chk:ce-random-sums
1. Hasılat $2N$'dir, ortalaması 60 avro ve varyansı $4 \cdot 25 = 100$'dür. 2 ya da 3 avro için $\mu = 2.5$ ve $\sigma^2 = 0.25$'tir, bu yüzden @thm:wald-identity ortalamayı $30 \cdot 2.5 = 75$ ve varyansı $30 \cdot 0.25 + 6.25 \cdot 25 = 163.75$ verir.
2. $N$, ilk turanın geldiği atış olsun. Bu, $\mathbb{E}[N] = 2$ olan bir durma zamanıdır. Yazı sayısı $S = X_1 + \cdots + X_N$'dir ve Wald özdeşliği $\mathbb{E}[S] = 2 \cdot \frac12 = 1$ verir.
3. $n$'inci atışın ilk turadan hemen önce geldiğini bilmek için $(n + 1)$'inci atışı görmemiz gerekir. $\{N = n\}$ olayı $X_1, \ldots, X_n$ ile belirlenmez.
:::

## Alıştırmalar

::: solution exr:ce-table
1. $x = 0$ satırının toplamı 0.4'tür, bu yüzden $p_{Y \mid X}(\cdot \mid 0)$, $y = 0, 1, 2$ için $\frac14, \frac12, \frac14$ verir. $x = 1$ satırının toplamı 0.6'dır, bu yüzden $p_{Y \mid X}(\cdot \mid 1)$ için $\frac13, \frac16, \frac12$ bulunur.
2. $\mathbb{E}[Y \mid X = 0] = \frac12 + 2 \cdot \frac14 = 1$ ve $\mathbb{E}[Y \mid X = 1] = \frac16 + 2 \cdot \frac12 = \frac76$. Böylece $\mathbb{E}[Y \mid X] = 1 + \frac X6$. Kule kuralı $0.4 \cdot 1 + 0.6 \cdot \frac76 = 1.1$ verir, doğrudan hesapla da $\mathbb{E}[Y] = 0.3 + 2 \cdot 0.4 = 1.1$.
3. $y = 2$ sütununun toplamı 0.4'tür, bu yüzden $p_{X \mid Y}(0 \mid 2) = \frac14$ ve $p_{X \mid Y}(1 \mid 2) = \frac34$.
4. Hayır: madde 1'deki iki koşullu dağılım birbirinden farklıdır. Örneğin $\mathbb{P}(X = 0, Y = 0) = 0.1$ ama $\mathbb{P}(X = 0) \, \mathbb{P}(Y = 0) = 0.4 \cdot 0.3 = 0.12$.
:::

::: solution exr:ce-density
1. $f_X(x) = \int_0^1 (x + y) \, dy = x + \frac12$, bu yüzden $0 \le y \le 1$ için $f_{Y \mid X}(y \mid x) = \frac{x + y}{x + 1/2}$.
2. $\mathbb{E}[Y \mid X = x] = \frac{\int_0^1 y(x + y) \, dy}{x + 1/2} = \frac{x/2 + 1/3}{x + 1/2} = \frac{3x + 2}{6x + 3}$. Kule kuralı $\int_0^1 (\frac x2 + \frac13) \, dx = \frac14 + \frac13 = \frac{7}{12}$ verir. Doğrudan, $f_Y(y) = y + \frac12$ ve $\mathbb{E}[Y] = \frac13 + \frac14 = \frac{7}{12}$.
3. $\mathbb{P}(Y > \frac12 \mid X = 0) = \int_{1/2}^1 2y \, dy = \frac34$ ve $\mathbb{P}(Y > \frac12 \mid X = 1) = \frac23 \int_{1/2}^1 (1 + y) \, dy = \frac23 \cdot \frac78 = \frac{7}{12}$.
:::

::: solution exr:ce-dice
1. $X_2$, $X_1$'den bağımsızdır, bu yüzden $\mathbb{E}[S \mid X_1] = X_1 + \mathbb{E}[X_2] = X_1 + \frac72$ ve $\operatorname{Var}(S \mid X_1) = \operatorname{Var}(X_2) = \frac{35}{12}$.
2. $(3, 6), (4, 5), (5, 4), (6, 3)$ ikililerinin toplamı 9'dur ve olasılıkları eşittir. Böylece $S = 9$ verildiğinde $X_1$, $\{3, 4, 5, 6\}$ üzerinde düzgündür.
3. $(X_1, X_2)$ ve $(X_2, X_1)$ ikililerinin ortak dağılımı aynıdır ve $S$ ikisinin de aynı fonksiyonudur. Bu yüzden $X_1$ ve $X_2$'nin $S = s$ verildiğinde koşullu dağılımı ve koşullu ortalaması aynıdır. Sonra $2 \, \mathbb{E}[X_1 \mid S] = \mathbb{E}[X_1 + X_2 \mid S] = S$.
:::

::: solution exr:ce-two-heads
1. İlk atış yazıysa bir atıştan sonra yeniden başlarız: ortalama $1 + m$ olur. İlk iki atış turaysa $T = 2$. Tura, yazı gelirse iki atıştan sonra yeniden başlarız: ortalama $2 + m$ olur. Bu durumların olasılıkları $\frac12, \frac14, \frac14$'tür. Böylece $m = \frac12 + \frac m2 + \frac12 + \frac12 + \frac m4$, yani $\frac m4 = \frac32$ ve $m = 6$.
2. $(1, 2), (3, 4), \ldots$ atış çiftleri bağımsızdır ve her çift $\frac14$ olasılıkla iki turadır. $T > 2k$ ise ilk $k$ çiftin hiçbiri iki tura değildir, bu yüzden $\mathbb{P}(T > 2k) \le (\frac34)^k$. @prop:tail-formula ile $\mathbb{E}[T] = \sum_{n \ge 0} \mathbb{P}(T > n) \le 2 \sum_{k \ge 0} (\frac34)^k = 8$.
3. İlk turayı bekleyin (ortalama 2), sonra ilk yazıyı bekleyin (ortalama 2 daha): ortalama 4 olur. Tura, tura için bir turadan sonra gelen yazı ilerlemeyi kaybettirir. Tura, yazı için ikinci bir tura ilerlemeyi korur.
4. $q = 1 - p$ ile aynı akıl yürütme $m = q(1 + m) + 2p^2 + pq(2 + m)$ verir. Sonra $m(1 - q - pq) = q + 2p^2 + 2pq = 1 + p$ ve $1 - q - pq = p^2$. Böylece $\mathbb{E}[T] = \frac{1 + p}{p^2}$ olur ve bu $p = \frac12$ için 6'dır.
:::

::: solution exr:ce-normal-regression
1. Standart birimlerle $x = \frac{189 - 175}{7} = 2$, bu yüzden oğlun ortalaması $175 + 0.5 \cdot 2 \cdot 7 = 182$ cm'dir. Koşullu standart sapma $7 \sqrt{1 - 0.25} \approx 6.06$ cm'dir.
2. $\mathbb{P}(Y > 189 \mid X = 189) = 1 - \Phi\big(\frac{7}{6.06}\big) \approx 1 - \Phi(1.15) \approx 0.125$.
3. Dağılım $X$ ve $Y$ bakımından simetriktir, bu yüzden babanın ortalaması da 182 cm'dir.
4. $y - 175 = 0.5(x - 175)$ ve $x - 175 = 0.5(y - 175)$ regresyon doğruları farklı doğrulardır ve $|\rho| < 1$ olduğu için ikisi de ortalamaya doğru çeker. Boyların yayılımı aynı kalır, çünkü koşullu dağılımların kendi yayılımı vardır.
:::

::: solution exr:ce-binning-sim
1. $\{a \le X < b\}$ olayının olasılığı $\frac2\pi \int_a^b \sqrt{1 - x^2} \, dx$'tir. Ayrıca $\mathbb{E}[Y \mathbf{1}_{\{a \le X < b\}}] = \frac2\pi \int_a^b \int_0^{\sqrt{1 - x^2}} y \, dy \, dx = \frac2\pi \int_a^b \frac{1 - x^2}{2} \, dx$. İkinciyi birinciye bölün. Bu, paketteki `BinExact`'tır.
2. Testlerin tohumuyla `BinExact`'a göre en büyük hata $10^3$ nokta için yaklaşık 0.05, $10^5$ nokta için yaklaşık 0.002'dir. Her kutu ortalaması bağımsız terimlerin ortalamasıdır, bu yüzden standart sapması @thm:variance-of-sum ile $\sigma / \sqrt{\text{sayı}}$'dır. Yüz kat daha fazla nokta, yaklaşık on kat daha küçük hata verir. Bu tohum biraz şanslıydı.
3. Bir kutudaki nokta sayısı öncekinin yaklaşık beşte biridir, bu yüzden hatalar yaklaşık $\sqrt 5$ kat büyüyerek yaklaşık 0.01 olur. `BinExact`'a göre en büyük hata, $Y$'nin en çok yayıldığı bir orta kutuya düşer. Kutunun merkezindeki eğriye göre en kötü kutular uçlardakilerdir, çünkü eğri orada diktir.
4. `y`'ye göre kutulayın, $0 \le y < 1$ için `j := int(y * float64(k))` yazın ve `math.Abs(x)` değerini `sum[j]`'ye ekleyin. $Y = y$ verildiğinde $X$, $(-\sqrt{1 - y^2}, \sqrt{1 - y^2})$ üzerinde düzgündür, bu yüzden $|X|$, $(0, \sqrt{1 - y^2})$ üzerinde düzgündür ve $\mathbb{E}[\,|X| \mid Y = y] = \frac12 \sqrt{1 - y^2}$. Bu, öncekiyle aynı fonksiyondur, çünkü $(|X|, Y)$ noktalarının yarım diski eksenler değişince değişmez.
:::

::: solution exr:ce-lean-tower
Mathlib'deki teorem şudur:

```lean
theorem MeasureTheory.integral_condExp (hm : m ≤ m₀) [hμm : SigmaFinite (μ.trim hm)] :
    ∫ x, (μ[f | m]) x ∂μ = ∫ x, f x ∂μ
```

Bir olasılık ölçüsü sonludur, bu yüzden onun `m` üzerindeki kısıtlaması sonludur ve dolayısıyla σ-sonludur. Lean bu örneği kendisi bulur. İspat tek satırdır:

```lean
  exact integral_condExp hm
```

Teorem `Y`'nin integrallenebilir olmasını gerektirmez: `Y` integrallenebilir değilse, Mathlib'in kurallarına göre iki taraf da 0'dır.
:::

::: solution exr:ce-prediction
1. Ortalamalar için $\mu_X, \mu_Y$ yazın. Sabit bir $b$ için en iyi $a$, @exr:exp-best-constant ile $Y - bX$'in ortalamasıdır, yani $a = \mu_Y - b \mu_X$. Sonra hata $\mathbb{E}[((Y - \mu_Y) - b(X - \mu_X))^2] = \operatorname{Var}(Y) - 2b \operatorname{Cov}(X, Y) + b^2 \operatorname{Var}(X)$ olur. $b$'ye göre bu ikinci dereceden ifade $b = \operatorname{Cov}(X, Y) / \operatorname{Var}(X)$ için en küçüktür ve değeri $\operatorname{Var}(Y) - \operatorname{Cov}(X, Y)^2 / \operatorname{Var}(X) = \operatorname{Var}(Y)(1 - \rho^2)$'dir.
2. Kule kuralı $\mu_Y = \alpha + \beta \mu_X$ verir. @prop:ce-take-out ile $\mathbb{E}[XY] = \mathbb{E}[X(\alpha + \beta X)] = \alpha \mu_X + \beta \mathbb{E}[X^2]$. Bundan $\mu_X \mu_Y = \alpha \mu_X + \beta \mu_X^2$'yi çıkarın: $\operatorname{Cov}(X, Y) = \beta \operatorname{Var}(X)$. Böylece $\beta = b$ ve $\alpha = a$.
3. $\mathbb{E}[Y \mid X] = X + 1$ doğrusaldır, bu yüzden madde 2 gereğince en iyi doğrusal kestirici $1 + X$'tir. Kontrol: $\operatorname{Cov}(X, Y) = \operatorname{Var}(X) = \frac12$, bu yüzden $b = 1$ ve $a = 2 - 1 = 1$.
:::

::: solution exr:ce-poisson-split
1. $\mathbb{P}(K = k, L = l) = \mathbb{P}(N = k + l) \binom{k + l}{k} p^k q^l = e^{-\lambda} \frac{\lambda^{k + l}}{(k + l)!} \cdot \frac{(k + l)!}{k! \, l!} p^k q^l$. Formülü elde etmek için $e^{-\lambda} = e^{-p\lambda} e^{-q\lambda}$ yazın. Bu, $k$'nin bir fonksiyonu ile $l$'nin bir fonksiyonunun çarpımıdır, bu yüzden $K$ ve $L$ bağımsızdır ve ortalamaları $p\lambda$ ve $q\lambda$ olan Poisson dağılımına sahiptir.
2. $N = n$ verildiğinde $K$, $n$ ve $p$ ile binomdur, bu yüzden $\mathbb{E}[K \mid N] = pN$. Ayrıca $N = K + L$ ve $L$, $K$'den bağımsızdır, bu yüzden $\mathbb{E}[N \mid K] = K + q\lambda$.
:::

::: solution exr:ce-general-check
1. $B$ bir Borel kümesi olsun. $\{W \in B\}$ olayı, $\frac12 \in B$ ise $\{U \le \frac12\}$ ile $\{U > \frac12, U \in B\}$ olaylarının birleşimidir. İkinci olayda $g(W) = W = U$'dur, bu yüzden 2. özelliğin iki tarafı orada aynıdır. İlk olayda $\mathbb{E}[U \mathbf{1}_{\{U \le 1/2\}}] = \int_0^{1/2} u \, du = \frac18$ ve $\mathbb{E}[g(W) \mathbf{1}_{\{U \le 1/2\}}] = \frac14 \cdot \frac12 = \frac18$.
2. Evet. $\mathbb{P}(W = 0.7) = \mathbb{P}(U = 0.7) = 0$, bu yüzden 1 olasılıkla $\tilde g(W) = g(W)$ olur ve 2. özellikteki ortalamalar değişmez.
3. Hayır. $B = \{\frac12\}$ kümesi $\frac18 = g(\frac12) \cdot \frac12$ verir, bu yüzden $g(\frac12) = \frac14$ zorunludur, çünkü $\mathbb{P}(W = \frac12) = \frac12 > 0$.
:::

::: solution exr:ce-variance-zero
1. $g(x) = \mathbb{E}[Y \mid X = x]$ olsun. Kesikli durumda $\mathbb{E}[\operatorname{Var}(Y \mid X)] = \sum_x p_X(x) \sum_y (y - g(x))^2 p_{Y \mid X}(y \mid x) = \sum_{x, y} (y - g(x))^2 p_{X,Y}(x, y) = \mathbb{E}[(Y - g(X))^2]$. Yoğunluk varsa toplamları integrallerle değiştirin. Bu, $h(X, Y) = (Y - g(X))^2$ için kule kuralıdır.
2. @thm:total-variance gereğince eşitlik ancak ve ancak $\mathbb{E}[\operatorname{Var}(Y \mid X)] = 0$ ise, yani madde 1 gereğince $\mathbb{E}[(Y - \mathbb{E}[Y \mid X])^2] = 0$ ise geçerlidir. Negatif olmayan bir değişkenin ortalaması, @thm:markov-inequality ile ancak 1 olasılıkla 0 olduğunda 0'dır.
:::

::: hint exr:ce-slice-limit
$\mathbb{P}(Y \le y, \, x \le X \le x + h) = \int_x^{x + h} F(s) \, ds$ ve $\mathbb{P}(x \le X \le x + h) = \int_x^{x + h} f_X(s) \, ds$ yazın. İkisini de $h$'ye bölün. $x$'te süreklilikle iki bölüm $F(x)$'e ve $f_X(x) > 0$'a yakınsar ve $\frac{F(x)}{f_X(x)} = \int_{-\infty}^{y} \frac{f(x, t)}{f_X(x)} \, dt$.
:::

::: hint exr:ce-random-sum-variance
1. Poisson dağılımı için $\mathbb{E}[N] = \operatorname{Var}(N) = \lambda$'dır, bu yüzden @thm:wald-identity $\lambda \sigma^2 + \mu^2 \lambda = \lambda \, \mathbb{E}[X_1^2]$ verir.
2. $\{N = n\}$, $X_1 = \cdots = X_{n-1} = 0$ ve $X_n = 1$ olayıdır. İlk $N$ göstergenin toplamı ilk tura kadarki turaları sayar, bu yüzden $S = 1$ ve $\operatorname{Var}(S) = 0$. $\mu = \frac12$, $\sigma^2 = \frac14$, $\mathbb{E}[N] = 2$ ve $\operatorname{Var}(N) = 2$ ile formül $\frac12 + \frac12 = 1$ verir.
3. İspat, $N = n$ verildiğinde terimlerin dağılımını koruduğunu kullanır. Burada $N = n$ verildiğinde ilk $n$ terim sabittir.
:::

::: hint exr:ce-wald-proof
1. $\{N \ge i\}$ olayı, $X_1, \ldots, X_{i-1}$ ile belirlenen $\{N \le i - 1\}$ olayının tümleyenidir. Bunlar $X_i$'den bağımsızdır.
2. Madde 1 gereğince $\mathbb{E}[X_i \mathbf{1}_{\{N \ge i\}}] = \mu \, \mathbb{P}(N \ge i)$. $i \le m$ üzerinden toplayın ve @prop:tail-formula önermesini kullanın: $\sum_{i \ge 1} \mathbb{P}(N \ge i) = \mathbb{E}[N]$.
3. $\min(N, m)$ sınırlı bir durma zamanıdır, bu yüzden $\mathbb{E}[X_1 + \cdots + X_{\min(N, m)}] = \mu \, \mathbb{E}[\min(N, m)]$. İki taraf da $m$ ile artar. Sağda limit, kuyruk formülüyle $\mu \, \mathbb{E}[N]$'dir. Solda toplamlar artarak $S$'ye yakınsar ve ortalamalar, N6'nın ispatladığı monoton yakınsaklık teoremiyle $\mathbb{E}[S]$'ye yakınsar.
:::

::: hint exr:ce-mean-independence
1. Bu, @prop:independent-conditioning önermesidir.
2. @prop:ce-take-out ile $\mathbb{E}[XY] = \mathbb{E}[X \, \mathbb{E}[Y \mid X]] = \mathbb{E}[X] \, \mathbb{E}[Y]$.
3. $\operatorname{Cov}(X, X^2) = \mathbb{E}[X^3] - 0 = 0$ ama $\mathbb{E}[Y \mid X] = X^2$ sabit değildir. $Y = 1$ verildiğinde $X = \pm 1$ olasılıkları $\frac12$'şerdir, $Y = 0$ verildiğinde $X = 0$'dır. Böylece $\mathbb{E}[X \mid Y] = 0 = \mathbb{E}[X]$ olur ve $X$, $Y$'den ortalamada bağımsızdır.
4. Bu örnekte $\mathbb{E}[Y \mid X] = 0 = \mathbb{E}[Y]$ ama $\mathbb{P}(X = 0, Y = 0) = \frac13 \ne \frac13 \cdot \frac13$.
:::

::: hint exr:ce-conditional-jensen
1. $p_X(x) > 0$ olan her $x$ için @thm:jensen teoremini dağılımı $p_{Y \mid X}(\cdot \mid x)$ olan bir değişkene uygulayın. Ortalaması $g(x) = \mathbb{E}[Y \mid X = x]$'tir, bu yüzden $\varphi(g(x)) \le \mathbb{E}[\varphi(Y) \mid X = x]$.
2. $\varphi(t) = t^2$ ve $\varphi(t) = |t|$ alın ve kule kuralıyla beklenen değerleri alın.
3. $\mathbb{E}[Y \mid X]$, @fig:ce-projection içinde $Y$'den inen dikmenin ayağıdır, bu yüzden uzunluğu $\sqrt{\mathbb{E}[\mathbb{E}[Y \mid X]^2]}$, $Y$'nin uzunluğundan büyük olamaz.
:::

::: hint exr:ce-borel-kolmogorov
1. Küçük bir açı dikdörtgeninin alanı $\cos \varphi \, d\lambda \, d\varphi$'dir ve kürenin alanı $4\pi$'dir.
2. $|\Phi| < \varepsilon$ verildiğinde $\Lambda$'nın yoğunluğu $\frac{1}{\sin \varepsilon} \int_{-\varepsilon}^{\varepsilon} \frac{\cos \varphi}{4\pi} \, d\varphi = \frac{1}{2\pi}$'dir. Her $\varepsilon$ için düzgündür.
3. $|\Lambda| < \varepsilon$ verildiğinde $\Phi$'nin yoğunluğu her $\varepsilon$ için $\frac12 \cos \varphi$'dir ve ekvatora yakın yerlerde ağırlık daha fazladır.
4. Döndürmeden sonra dilimler, yeni ekvatorun çevresinde iki küresel ikigene dönüşür ve eski kutuplarda inceleşir. Bunlar, bant ile aynı çembere küçülür ama çember boyunca genişlikleri farklıdır.
5. Bir enlem aygıtı bandı ve düzgün dağılımı verir. Bir boylam aygıtı dilimleri ve $\frac12 \cos \varphi$ yoğunluğunu verir.
:::
