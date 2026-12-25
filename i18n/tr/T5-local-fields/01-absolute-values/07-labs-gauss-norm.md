---
title: "Gauss normu"
source: content/T5-local-fields/01-absolute-values/07-labs-gauss-norm.md
source_hash: "9257e51b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## En büyük terim

Şimdi sabitler cisminin, $\mathbb{Q}_2$ gibi, kendine ait bir mutlak değeri olsun. Bir polinom ne kadar büyük olmalıdır? $x$'in ne kadar büyük olduğuna karar veriyor, sonra en büyük terimin büyüklüğünü alıyoruz.

$K$, Arşimetçi olmayan bir değerlemeli cisim ve $r > 0$ bir gerçek sayı olsun. $g = a_0 + a_1x + \dots + a_nx^n \in K[x]$ için şunu koyuyoruz:
$$ \lVert g \rVert_r = \max_{0 \leq i \leq n} \lvert a_i \rvert r^i . $$ {#eq:labs-gauss-norm}
$r = 1$ için $\lVert g \rVert$ yazıyoruz; bu, bir katsayının en büyük büyüklüğüdür.

::: example ex:labs-gauss-two ($2x^2 + x + 2$'nin normları)
$K = \mathbb{Q}_2$ ve $g = 2x^2 + x + 2$ olsun. Üç terimin büyüklükleri $\frac12$, $r$ ve $\frac{r^2}{2}$'dir. Demek ki şu geçerlidir:
$$ \lVert g \rVert_r = \begin{cases} \frac12 & \text{eğer } r \leq \frac12 , \\ r & \text{eğer } \frac12 \leq r \leq 2 , \\ \frac{r^2}{2} & \text{eğer } r \geq 2 . \end{cases} $$
$r = \frac12$'de $2$ ve $x$ terimleri, $r = 2$'de ise $x$ ve $2x^2$ terimleri eşit büyüklüktedir. Öteki bütün $r$'ler için tam olarak bir terim en büyüktür. Logaritmik bir ölçekte norm, eğimleri $0$, $1$, $2$ olan üç doğru parçasından oluşan bir zincirdir (@fig:labs-gauss-norm).
:::

::: figure fig:labs-gauss-norm {fig=t5-labs-gauss-norm width=0.8}
$2x^2 + x + 2$'nin $\mathbb{Q}_2$ üzerindeki Gauss normu. Yatay: $\log_2 r$. Düşey: her terimin büyüklüğünün $\log_2$'si, yani $-1$, $\log_2 r$ ve $2\log_2 r - 1$. Norm, köşeleri $r = \frac12$ ve $r = 2$'de olan kalın üst kenardır.
:::

İki köşenin bir anlamı vardır. $\xi$, $g$'nin $\mathbb{Q}_2$'deki ya da daha büyük bir değerlemeli cisimdeki bir sıfırı olsun. Toplamı $0$ olan üç terimin tam olarak bir en büyük terimi olamaz. Demek ki $\lvert \xi \rvert$, $\frac12$ ya da $2$'dir. İkisi de ortaya çıkar: $-15$ diskriminantı $8$ modülünde $1$'dir, dolayısıyla $\mathbb{Q}_2$'de bir karedir (@prop:padl-squares). İki sıfırın çarpımı $1$'dir, toplamı ise büyüklüğü $2$ olan $-\frac12$'dir; dolayısıyla büyüklükleri $2$ ve $\frac12$'dir. Bölüm 5 bunu bir yönteme, Newton çokgenine dönüştürür.

## Norm çarpımsaldır

::: theorem thm:labs-gauss-norm (Gauss normu)
$K$, Arşimetçi olmayan bir değerlemeli cisim ve $r > 0$ olsun.

1. Bütün $g, h \in K[x]$ için $\lVert gh \rVert_r = \lVert g \rVert_r \lVert h \rVert_r$ ve $\lVert g + h \rVert_r \leq \max(\lVert g \rVert_r, \lVert h \rVert_r)$ olur. Demek ki $\bigl\lVert \frac gh \bigr\rVert_r = \frac{\lVert g \rVert_r}{\lVert h \rVert_r}$, $K(x)$ üzerinde iyi tanımlı, Arşimetçi olmayan bir mutlak değerdir. $K$'ninkini genişletir ve $\lVert x \rVert_r = r$'dir.
2. $\lvert f \rvert'$, $K(x)$ üzerinde $K$'ninkini genişleten ve $\lvert x \rvert' \leq r$ olan, Arşimetçi olmayan bir mutlak değer olsun. O zaman bütün $g \in K[x]$ için $\lvert g \rvert' \leq \lVert g \rVert_r$ olur.
3. $r = 1$ için $K(x)$'in kalan sınıfı cismi $k(\bar x)$'tir; burada $k$, $K$'nin kalan sınıfı cismidir ve $\bar x$, $k$ üzerinde aşkındır.
:::

::: lean thm:labs-gauss-norm
:::

Bu mutlak değere $r$ yarıçapı için **Gauss normu** (Gauss norm) denir. Yalnızca çarpım kuralı bir fikir gerektirir. $gh$'nin bir katsayısındaki çarpımlar birbirini götürebilir. Bu yüzden, bir çarpımın ötekilerin hepsinden büyük olduğu bir katsayı arıyoruz.

::: proof
1. Toplam için kural, her katsayı için güçlü üçgen eşitsizliğinden çıkar. $g = 0$ ya da $h = 0$ için çarpım kuralı doğrudur. $g = \sum a_ix^i$ ve $h = \sum b_jx^j$ sıfırdan farklı olsun. Her çarpım $\lvert a_ib_j \rvert r^{i + j} \leq \lVert g \rVert_r \lVert h \rVert_r$ eşitsizliğini sağlar, dolayısıyla $\lVert gh \rVert_r \leq \lVert g \rVert_r \lVert h \rVert_r$ olur.

Öteki yön için $m$, $\lvert a_m \rvert r^m = \lVert g \rVert_r$ olan en küçük indis, $n$ de $\lvert b_n \rvert r^n = \lVert h \rVert_r$ olan en küçük indis olsun. $gh$'deki $x^{m + n}$'nin katsayısı, $i + j = m + n$ olan bütün $a_ib_j$'lerin toplamıdır. $(i, j) \neq (m, n)$ ise $i < m$ ya da $j < n$'dir. Demek ki $\lvert a_i \rvert r^i$, $\lvert b_j \rvert r^j$ çarpanlarından biri normdan küçüktür ve şu geçerlidir:
$$ \lvert a_ib_j \rvert r^{m + n} < \lVert g \rVert_r \lVert h \rVert_r = \lvert a_mb_n \rvert r^{m + n} . $$
Toplamın tam olarak bir en büyük terimi vardır. @eq:padl-isosceles gereğince büyüklüğü $\lvert a_mb_n \rvert$'dir. Demek ki $\lVert gh \rVert_r \geq \lVert g \rVert_r \lVert h \rVert_r$ olur.

$\frac gh = \frac{g_1}{h_1}$ ise $gh_1 = g_1h$'dir ve çarpım kuralı normların oranının aynı olduğunu gösterir. Bir toplam için iki kesri ortak bir $h$ paydasıyla yazıyoruz. O zaman $\bigl\lVert \frac{g + g_1}{h} \bigr\rVert_r \leq \max\bigl(\bigl\lVert \frac gh \bigr\rVert_r, \bigl\lVert \frac{g_1}{h} \bigr\rVert_r\bigr)$ olur.

2. Güçlü üçgen eşitsizliği gereğince $\lvert g \rvert' \leq \max_i \lvert a_i \rvert (\lvert x \rvert')^i \leq \lVert g \rVert_r$ olur.

3. $\lVert f \rVert \leq 1$ olan bir $f \in K(x)$ alalım. $f = \frac gh$ yazıyor ve $g$ ile $h$'yi, $h$'nin en büyük bir katsayısına bölüyoruz. O zaman $\lVert h \rVert = 1$ ve $\lVert g \rVert \leq 1$ olur. Demek ki ikisinin de katsayıları $\mathcal{O}_K$'dedir ve onları, $\bar h \neq 0$ olmak üzere $\bar g, \bar h \in k[\bar x]$'e indirgeyebiliriz. $\bar f = \frac{\bar g}{\bar h} \in k(\bar x)$ kesri yalnızca $f$'ye bağlıdır, çünkü $gh_1 = g_1h$, $\bar g\bar h_1 = \bar g_1\bar h$ verir. $f \mapsto \bar f$ dönüşümü, $k(\bar x)$ üzerine örten bir halka homomorfizmasıdır. Çekirdeği $\bar g = 0$ ile, yani $\lVert f \rVert < 1$ ile verilir.
:::

Teorem $K$ üzerinde aşikâr mutlak değere izin verir. O zaman $\lVert g \rVert_r$, $a_i \neq 0$ olan en büyük $r^i$'dir. $r < 1$ için bu $K(x)$'in $x$ yeri, $r > 1$ için $\infty$ yeridir ve $r = 1$ için aşikârdır. $\lvert x \rvert_p$ ile $K = \mathbb{Q}$ için her $r > 0$ yarıçapına $\mathbb{Q}(x)$'in bir yerini elde ederiz. Bunlar tek bir $p$ asalının üstünde sayılamaz sayıda yerdir.

## Tek satırda Gauss lemması

$R$, kesirler cismi $K$ olan bir tek türlü çarpanlama bölgesi olsun. $R$'nin bir $\pi$ asal elemanı için $\lVert g \rVert$, $\pi$-adik mutlak değer için Gauss normu olsun. $g \in R[x]$ için bu norm, $g$'nin [[polynomial-content|içeriğinin]] $\pi$-adik büyüklüğüdür (@def:pring-content). Demek ki bütün $\pi$'ler için çarpım kuralı, $\operatorname{cont}(gh)$ ile $\operatorname{cont}(g)\operatorname{cont}(h)$'nin ilişkili olduğunu söyler (@prop:pring-content-product). Özel olarak iki ilkel polinomun çarpımı ilkeldir ve bu, @thm:pring-gauss-lemma teoremidir.

::: corollary cor:labs-monic-factors (Monik çarpanlar tamdır)
$K$, Arşimetçi olmayan bir değerlemeli cisim, $g \in \mathcal{O}_K[x]$ monik ve $g_1, g_2 \in K[x]$ monik olmak üzere $g = g_1g_2$ olsun. O zaman $g_1$ ve $g_2$'nin katsayıları $\mathcal{O}_K$'dedir.
:::

::: proof
Monik bir polinomun bir katsayısı $1$'dir, dolayısıyla $\lVert g_1 \rVert \geq 1$ ve $\lVert g_2 \rVert \geq 1$ olur. Çarpım $\lVert g \rVert = 1$'dir. Demek ki her iki norm da $1$'dir.
:::

::: lean cor:labs-monic-factors
:::

::: pitfall pit:labs-max-points (Norm en büyük değer değildir)
$x_0 \in \mathcal{O}_K$ için $\lvert g(x_0) \rvert \leq \lVert g \rVert$'dir, ama sınıra ulaşılmayabilir. $\mathbb{Q}_2$ üzerinde $g = x^2 - x$ polinomu için $\lVert g \rVert = 1$'dir. $x_0 \in \mathbb{Z}_2$ için $x_0(x_0 - 1)$ sayısı çifttir, dolayısıyla bütün değerlerin büyüklüğü en çok $\frac12$'dir. Neden şudur: $\bar g = \bar x^2 - \bar x$ sıfır değildir ama bütün $\mathbb{F}_2$ üzerinde sıfır olur. Kalan sınıfı cismi sonsuzsa $\lvert g(x_0) \rvert = \lVert g \rVert$ olan bir $x_0 \in \mathcal{O}_K$ vardır.
:::

::: check chk:labs-gauss-norm
1. $\mathbb{Q}_2$ üzerinde $r = \frac14$, $1$ ve $4$ için $\lVert 6x^3 + x + 4 \rVert_r$'yi hesaplayın.
2. Hangi $r$'ler için bu polinomun iki terimi en büyük büyüklüktedir?
3. 1\. maddenin ispatı, $\mathbb{Q}$ üzerindeki alışılmış mutlak değer için nerede geçersizdir? $r = 1$ ile $g = h = x + 1$'i test edin.
:::
