---
title: Bağımsız değişkenlerin toplamları
source: content/P1-probability/07-joint-distributions/04-jd-sums.md
source_hash: "f9a64e3c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki zar atın ve sayıları toplayın. Toplam, $6 \times 6$ boyutundaki sonuç tablosunun bir köşegeni üzerinde yer alan $(1, 6), (2, 5), \ldots, (6, 1)$ sonuçlarının altısı için 7 olur. Yani $\mathbb{P}(S = 7) = \frac{6}{36}$. Genel olarak, bir $s$ toplamının olasılığını bulmak için $x + y = s$ köşegeni boyunca yürür ve hücrelerin olasılıklarını toplarız. Zarlar bağımsız olduğunda her hücre iki olasılığın çarpımıdır. İki dağılım üzerindeki bu “köşegenler boyunca çarp ve topla” işleminin bir adı vardır.

## Evrişim

::: definition def:jd-convolution (Evrişim)
1. $p$ ve $q$, $\mathbb{Z}$ tam sayılar kümesi üzerinde tanımlı ve $\sum_j |p(j)| < \infty$, $\sum_j |q(j)| < \infty$ koşullarını sağlayan fonksiyonlar olsun. Bunların **evrişim**i (convolution) şu fonksiyondur:
$$ (p * q)(k) = \sum_{j \in \mathbb{Z}} p(j) \, q(k - j) , \qquad k \in \mathbb{Z} . $$
2. $f$ ve $g$, $\mathbb{R}$ üzerinde parçalı sürekli ve $\int |f| < \infty$, $\int |g| < \infty$ koşullarını sağlayan fonksiyonlar olsun. Bunların evrişimi, integralin yakınsadığı her $s$ için şu fonksiyondur:
$$ (f * g)(s) = \int_{-\infty}^{\infty} f(x) \, g(s - x) \, dx , \qquad s \in \mathbb{R} , $$
:::

$j \mapsto k - j$ dönüşümü $p * q = q * p$ olduğunu gösterir. Yoğunluklar için de $x \mapsto s - x$ ile aynı sonuç geçerlidir.

::: proposition prop:jd-convolution-pmf (Toplamın olasılık kütle fonksiyonu)
$X$ ve $Y$, değerleri $\mathbb{Z}$ içinde olan bağımsız rastgele değişkenler olsun. O zaman $X + Y$ değişkeninin olasılık kütle fonksiyonu $p_{X+Y} = p_X * p_Y$ olur:
$$ \mathbb{P}(X + Y = k) = \sum_{j \in \mathbb{Z}} \mathbb{P}(X = j) \, \mathbb{P}(Y = k - j) . $$
:::

::: proof
$\{X + Y = k\}$ olayı, $j \in \mathbb{Z}$ için $\{X = j, Y = k - j\}$ olaylarının ayrık birleşimidir. Sayılabilir toplamsallık ve bağımsızlık ile $\mathbb{P}(X + Y = k) = \sum_j \mathbb{P}(X = j) \, \mathbb{P}(Y = k - j)$ elde edilir.
:::

::: lean prop:jd-convolution-pmf
:::

İki hilesiz zar için $p * p (k)$, $x + y = k$ köşegenindeki hücrelerin sayısının 36'ya bölümüdür: $2 \le k \le 7$ için $(k - 1)/36$, $7 \le k \le 12$ için $(13 - k)/36$ olur.

## Poisson değişkenlerinin toplamları

Çağrılar, sayıları Poisson dağılımına uyan iki bağımsız kaynaktan geliyor ve ortalama olarak dakikada 2 ve 1 çağrı geliyor. Toplam çağrı sayısı, ortalaması 3 olan bir Poisson dağılımına uyar. Bölüm 5 bunu @exr:dl-poisson-sum olarak bıraktı, şimdi ispatlıyoruz.

::: theorem thm:jd-poisson-sum (Bağımsız Poisson değişkenlerinin toplamları)
$X \sim \operatorname{Poisson}(\lambda)$ ve $Y \sim \operatorname{Poisson}(\mu)$ bağımsız olsun. O zaman $X + Y \sim \operatorname{Poisson}(\lambda + \mu)$ olur. Daha genel olarak, $X_1, \ldots, X_n$ bağımsızsa ve $X_i \sim \operatorname{Poisson}(\lambda_i)$ ise $X_1 + \cdots + X_n \sim \operatorname{Poisson}(\lambda_1 + \cdots + \lambda_n)$ olur.
:::

::: proof
@prop:jd-convolution-pmf gereğince, $k \ge 0$ için yalnızca $0 \le j \le k$ terimleri katkı yapar ve binom teoremiyle şu bulunur:
$$ \mathbb{P}(X + Y = k) = \sum_{j=0}^{k} e^{-\lambda} \frac{\lambda^j}{j!} \, e^{-\mu} \frac{\mu^{k-j}}{(k - j)!} = \frac{e^{-(\lambda + \mu)}}{k!} \sum_{j=0}^{k} \binom{k}{j} \lambda^j \mu^{k-j} = e^{-(\lambda + \mu)} \frac{(\lambda + \mu)^k}{k!} , $$
$n$ değişken için $n$ üzerinden tümevarım kullanın. $S = X_1 + \cdots + X_{n-1}$ toplamı $(X_1, \ldots, X_{n-1})$'in bir fonksiyonudur, bu yüzden @prop:jd-functions-independent gereğince $X_n$'den bağımsızdır. Tümevarımla $S \sim \operatorname{Poisson}(\lambda_1 + \cdots + \lambda_{n-1})$ olur ve iki değişkenli durum ispatı tamamlar.
:::

Aynı biçimde, bağımsız $\operatorname{Bin}(m, p)$ ve $\operatorname{Bin}(n, p)$ değişkenlerinin toplamı bir $\operatorname{Bin}(m + n, p)$ değişkenidir (@exr:jd-binomial-sum).

## Bir toplamın yoğunluğu

Yoğunluğu olan değişkenlerde, bir köşegen üzerindeki toplam, $x + y = s$ doğrusu boyunca bir integrale dönüşür.

::: theorem thm:convolution-density (Yoğunlukların evrişimi)
$X$ ve $Y$ bağımsız olsun ve yoğunlukları $f_X$ ve $f_Y$ olsun. O zaman $X + Y$ değişkeninin yoğunluğu $f_X * f_Y$ olur:
$$ f_{X+Y}(s) = \int_{-\infty}^{\infty} f_X(x) \, f_Y(s - x) \, dx . $$
:::

::: proof
@thm:independence-product-density gereğince $(X, Y)$ çiftinin ortak yoğunluğu $f_X(x) f_Y(y)$ olur. $\{X + Y \le t\}$ olayı, $(X, Y)$ çiftinin $x + y = t$ doğrusunun altındaki yarı düzlemde olması olayıdır. Bu olayın olasılığını, $y$ üzerindeki integral içeride kalacak biçimde ardışık integral olarak hesaplayın:
$$ \mathbb{P}(X + Y \le t) = \int_{-\infty}^{\infty} f_X(x) \Big( \int_{-\infty}^{t - x} f_Y(y) \, dy \Big) dx = \int_{-\infty}^{\infty} f_X(x) \Big( \int_{-\infty}^{t} f_Y(s - x) \, ds \Big) dx , $$
Burada sabit bir $x$ için iç integralde $y = s - x$ koyduk. $f_X(x) f_Y(s - x)$ integrandı en az 0 olduğu için iki integralin sırasını değiştirebiliriz:
$$ \mathbb{P}(X + Y \le t) = \int_{-\infty}^{t} \Big( \int_{-\infty}^{\infty} f_X(x) f_Y(s - x) \, dx \Big) ds = \int_{-\infty}^{t} (f_X * f_Y)(s) \, ds . $$
Bu her $t$ için geçerlidir, bu yüzden $f_X * f_Y$, $X + Y$ değişkeninin bir yoğunluğudur (@def:density).
:::

::: example ex:jd-uniform-sum (Çözümlü bir örnek: iki düzgün sayının toplamı)
$U_1$ ve $U_2$ bağımsız ve $[0, 1]$ üzerinde düzgün olsun; yoğunlukları $f = \mathbf{1}_{[0, 1]}$ olsun. $f(x) f(s - x)$ integrandı, $0 \le x \le 1$ ve $0 \le s - x \le 1$ olduğunda, yani $x \in [0, 1] \cap [s - 1, s]$ olduğunda 1, diğer durumlarda 0'dır. Bu yüzden $(f * f)(s)$ bu aralığın uzunluğudur:
$$ f_{U_1 + U_2}(s) = \begin{cases} s , & 0 \le s \le 1 , \\ 2 - s , & 1 \le s \le 2 , \\ 0 & \text{aksi hâlde.} \end{cases} $$
Yoğunluk, tepe noktası beklenen değer olan 1'de bulunan bir üçgendir. Üç değişken için üçgenin $f$ ile evrişimini bir kez daha alın: $f_{U_1 + U_2 + U_3}(s) = \int_{s-1}^{s} f_{U_1 + U_2}(x) \, dx$, bu da şunu verir:
$$ f_{U_1 + U_2 + U_3}(s) = \begin{cases} s^2 / 2 , & 0 \le s \le 1 , \\ (-2s^2 + 6s - 3)/2 , & 1 \le s \le 2 , \\ (3 - s)^2 / 2 , & 2 \le s \le 3 . \end{cases} $$
Burada $U_1 + U_2$ değişkeninin $U_3$'ten bağımsız olduğunu kullandık. Üç parça köşesiz birleşir ve grafik, @fig:jd-convolution-uniforms içindeki resimde görüldüğü gibi, şimdiden bir çan eğrisine benzer.
:::

::: figure fig:jd-convolution-uniforms {fig=p1-convolution-uniforms width=1}
(a) $[0, 1]$ üzerindeki düzgün $f$ yoğunluğu için $(f * f)(s)$ evrişimi, $[0, 1]$ ile kaydırılmış $[s - 1, s]$ aralığının örtüşme uzunluğudur; burada $s = 1.4$. (b) $U_1$, $U_1 + U_2$ ve $U_1 + U_2 + U_3$ değişkenlerinin yoğunlukları: bir basamak, bir üçgen ve üç parabol parçası.
:::

Üstel bekleme süreleri için evrişim, Bölüm 6'daki gama dağılımını verir (@def:gamma-law). $X$ ve $Y$ bağımsızsa ve $t > 0$ üzerinde yoğunlukları $\lambda e^{-\lambda t}$ ise $X + Y$ değişkeninin $s > 0$ üzerindeki yoğunluğu $\lambda^2 s e^{-\lambda s}$ olur (@exr:jd-exponential-sum).

::: example ex:jd-normal-sum (Bağımsız normal değişkenlerin toplamları)
$X \sim \mathcal{N}(0, \sigma_1^2)$ ve $Y \sim \mathcal{N}(0, \sigma_2^2)$ bağımsız olsun ve yoğunlukları @def:normal-law içindeki normal yoğunluklar olsun. $\sigma^2 = \sigma_1^2 + \sigma_2^2$ koyun. $f_X(x) f_Y(s - x)$ ifadesinin üssü, şu $Q$ ile $-\frac12 Q$ olur:
$$ Q = \frac{x^2}{\sigma_1^2} + \frac{(s - x)^2}{\sigma_2^2} = \frac{\sigma^2}{\sigma_1^2 \sigma_2^2} \Big( x - \frac{\sigma_1^2}{\sigma^2} s \Big)^2 + \frac{s^2}{\sigma^2} , $$
Bunu iki tarafı açarak kontrol edebilirsiniz. $e^{-\frac12 Q}$ ifadesinin $x$ üzerindeki integrali bir normal integraldir: $\sqrt{2\pi} \, \sigma_1 \sigma_2 / \sigma \cdot e^{-s^2 / (2\sigma^2)}$. İki yoğunluğun $1 / (2\pi \sigma_1 \sigma_2)$ sabitleriyle birlikte şu bulunur:
$$ f_{X+Y}(s) = \frac{1}{\sqrt{2\pi} \, \sigma} e^{-s^2 / (2\sigma^2)} . $$
Yani $X + Y \sim \mathcal{N}(0, \sigma_1^2 + \sigma_2^2)$. Ortalamalar için @thm:normal-affine ile birlikte: bağımsız normal değişkenlerin toplamı normaldir ve beklenen değeri ile varyansı, beklenen değerlerin ve varyansların toplamlarıdır.
:::

::: pitfall pit:jd-convolution-needs-independence (Bir toplamın dağılımı için ortak dağılım gerekir)
Evrişim, $X + Y$ toplamının dağılımını yalnızca bağımsız $X$ ve $Y$ için verir. $[0, 1]$ üzerinde düzgün olan $X$ için $Y = X$ alırsanız $2X$ toplamı $[0, 2]$ üzerinde düzgündür, üçgen değildir. $Y = 1 - X$ için toplam 1 sabitidir. $X$ ve $Y$ değişkenlerinin dağılımları üç durumda da aynıdır. Yalnızca ortak dağılım belirleyicidir.
:::

::: check chk:jd-sums
1. $X$ ve $Y$ bağımsız olsun ve her biri $\{0, 1, 2\}$ üzerinde düzgün olsun. $X + Y$ değişkeninin olasılık kütle fonksiyonunu bulun.
2. Çağrılar, ortalamaları dakikada 0.5, 1 ve 1.5 olan üç bağımsız Poisson kaynağından geliyor. Bir dakikada hiç çağrı gelmemesi olasılığını bulun.
3. @thm:convolution-density ile, iki bağımsız düzgün sayı için $\mathbb{P}(U_1 + U_2 \le 0.5)$ değerini bulun. Sonucu bir üçgenin alanıyla kontrol edin.
:::
