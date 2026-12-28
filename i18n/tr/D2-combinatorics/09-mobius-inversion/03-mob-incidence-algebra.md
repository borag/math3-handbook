---
title: Insidans cebiri
source: content/D2-combinatorics/09-mobius-inversion/03-mob-incidence-algebra.md
source_hash: "eb285810"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonlu bir kısmi sıralı küme üzerinde iki değişkenli bir fonksiyon, birinci değişken ikincinin altında değilken 0 değerini alıyorsa, çok sayıda sıfırı olan bir kare matristir. Elemanlar, her biri kendinden küçük elemanlardan sonra gelecek biçimde sıralanırsa matris üst üçgendir. Bu tür iki matrisin çarpımı yine aynı biçimdedir ve çarpımdaki toplamlar aralıklar üzerinden alınır. Bu kısım bu gözlemleri bir cebire dönüştürür.

## Aralıklar üzerinde fonksiyonlar

::: definition def:mob-incidence-algebra (Geliş cebiri)
$P$ yerel sonlu bir kısmi sıralı küme olsun. $P$ içindeki her $s \le t$ ikilisine bir $f(s, t)$ rasyonel sayısı veren $f$ fonksiyonlarının kümesine **geliş cebiri** (incidence algebra) denir ve bu küme $I(P)$ ile gösterilir. İki fonksiyon değer değer toplanır ve evrişimleri şöyledir:
$$ (f g)(s, t) = \sum_{s \le u \le t} f(s, u) \, g(u, t) . $$ {#eq:mob-convolution}
:::

::: lean def:mob-incidence-algebra
:::

@eq:mob-convolution içindeki toplam, sonlu olan $[s, t]$ aralığı üzerinden alınır, bu yüzden $f g$ yine $I(P)$ içindedir. Evrişim birleşmelidir: $(f g) h$ ve $f (g h)$ ikisi de $(s, t)$ noktasında, $s \le u \le v \le t$ koşulunu sağlayan ikililer üzerinden $f(s, u) g(u, v) h(v, t)$ toplamını verir. Evrişimin toplama üzerine dağılma özelliği vardır ve evrişim genel olarak değişmeli değildir. Şu fonksiyon
$$ \delta(s, t) = \begin{cases} 1 & \text{eğer } s = t, \\ 0 & \text{eğer } s < t \end{cases} $$
her $f$ için $\delta f = f \delta = f$ eşitliğini sağlar, bu yüzden $I(P)$'nin birim elemanıdır.

Sonlu bir kısmi sıralı küme için elemanları, $s_i < s_j$ olduğunda $i < j$ olacak biçimde $s_1, \dots, s_N$ diye sıralayın. Böyle bir sıralama vardır: önce bir minimal eleman, sonra geri kalanın bir minimal elemanı alınır ve böyle sürer. O zaman $f \in I(P)$ fonksiyonu, $(i, j)$ elemanı $s_i \le s_j$ iken $f(s_i, s_j)$, aksi hâlde 0 olan $N \times N$ matristir. Bu matris üst üçgendir ve @eq:mob-convolution gereğince evrişim, A1'deki [[matrix-product|matris çarpımıyla]] aynıdır. Yani $I(P)$, sıfırlarının yerleri sabit olan üst üçgen matrislerden oluşan bir cebirdir.

## Zeta fonksiyonu

::: definition def:mob-zeta (Zeta fonksiyonu)
Yerel sonlu bir $P$ kısmi sıralı kümesinin **zeta fonksiyonu** (zeta function), her $s \le t$ için $\zeta(s, t) = 1$ olan $\zeta \in I(P)$ fonksiyonudur.
:::

::: lean def:mob-zeta
:::

$\zeta$ matrisi, sıralamanın izin verdiği her yerde 1 içerir. Kuvvetleri zincirleri sayar. $s$'den $t$'ye $k$ uzunluğunda bir çoklu zincir, tekrarlara izin verilen $s = u_0 \le u_1 \le \dots \le u_k = t$ dizisidir.

::: proposition prop:mob-zeta-powers (Zeta fonksiyonunun kuvvetleri) {lean="none: this library has only the square of the zeta function, not the general powers"}
Yerel sonlu bir kısmi sıralı kümede $s \le t$ olsun ve $k \ge 1$ olsun.

1. $\zeta^k(s, t)$, $s = u_0 \le u_1 \le \dots \le u_k = t$ çoklu zincirlerinin sayısıdır. Özel olarak $\zeta^2(s, t)$, $[s, t]$ aralığının eleman sayısıdır.
2. $(\zeta - \delta)^k(s, t)$, $s = u_0 < u_1 < \dots < u_k = t$ zincirlerinin sayısıdır.
:::

::: proof
@eq:mob-convolution ve $k$ üzerinden tümevarımla, $f^k(s, t)$, $s$'den $t$'ye $k$ uzunluğundaki çoklu zincirler üzerinden $f(u_0, u_1) f(u_1, u_2) \cdots f(u_{k-1}, u_k)$ çarpımlarının toplamıdır. $f = \zeta$ için her terim 1'dir. $f = \zeta - \delta$ için her terim, bütün adımları kesin ise 1, değilse 0'dır. $s \le u \le t$ biçimindeki 2 uzunluğundaki bir çoklu zincir, $u \in [s, t]$ seçimidir.
:::

## Tersinir fonksiyonlar

::: theorem thm:mob-incidence-inverse (Tersinir fonksiyonlar) {lean="none: this library has only the inverse of the zeta function, not the criterion for a general function"}
$P$ yerel sonlu bir kısmi sıralı küme ve $f \in I(P)$ olsun. O zaman ancak ve ancak her $s \in P$ için $f(s, s) \ne 0$ ise $f$'nin $I(P)$ içinde bir tersi vardır. Ters $g$ tektir, $f g = g f = \delta$ eşitliğini sağlar ve değerleri $g(s, s) = 1/f(s, s)$ eşitliğinden ve şu formülden bulunur:
$$ g(s, t) = -\frac{1}{f(s, s)} \sum_{s < u \le t} f(s, u) \, g(u, t) \quad \text{şu durumda: } s < t . $$ {#eq:mob-inverse}
:::

::: proof
$f g = \delta$ ise $f(s, s) g(s, s) = (f g)(s, s) = 1$ olur, yani $f(s, s) \ne 0$.

Şimdi her $s$ için $f(s, s) \ne 0$ olsun. $g(s, t)$'yi, $[s, t]$ aralığının eleman sayısı üzerinden tümevarımla @eq:mob-inverse ile tanımlayın. Sağ taraf yalnızca $[u, t] \subset [s, t]$ olan $g(u, t)$ değerlerini kullanır ve bunlar zaten tanımlıdır. @eq:mob-inverse denklemi $s < t$ için $(f g)(s, t) = 0$ olduğunu, $g(s, s) = 1/f(s, s)$ ise $(f g)(s, s) = 1$ olduğunu söyler. Yani $f g = \delta$. Aynı biçimde, soldan kurulan bir indirgeme bağıntısı $h f = \delta$ olan bir $h$ verir. O zaman $h = h (f g) = (h f) g = g$ olur, yani $g$ iki yanlı bir terstir. $g'$ başka bir ters ise $g' = g' (f g) = (g' f) g = g$ olur.
:::

Sonlu bir kısmi sıralı küme için teorem, A1'deki bir olgunun yeni bir görünüşüdür: üst üçgen bir matris ancak ve ancak köşegeninde sıfır yoksa tersinirdir ve ters yine üst üçgendir. Yeni olan, tersin sıfırlarının yerlerinin aynı olması, dolayısıyla $I(P)$ içinde bulunması ve formülün sonsuz kısmi sıralı kümelerde de işlemesidir.

::: example ex:mob-zeta-d12 (12'nin bölenlerinin zeta matrisi)
12'nin bölenlerini $1, 2, 3, 4, 6, 12$ diye sıralayın. O zaman $\zeta$, @fig:mob-incidence-matrix içindeki soldaki matristir. Tersi, yani sağdaki matris, $f = \zeta$ için @eq:mob-inverse ile satır satır bulunur. Sonraki kısım ona bir ad verir.
:::

::: figure fig:mob-incidence-matrix {fig=d2-mob-incidence-matrix width=1.0}
12'nin bölenleri üzerinde zeta fonksiyonu ve tersi; satırlar ve sütunlar $1, 2, 3, 4, 6, 12$ sırasında olan $6 \times 6$ matrisler olarak. Aralıkların dışındaki elemanlar 0'dır ve boş bırakılmıştır. Tersin renkli elemanları $\mu(1, d)$ değerleridir, yani klasik Möbius sayıları $1, -1, -1, 0, 1, 0$.
:::

::: check chk:mob-incidence
1. $D_{12}$ içinde $\zeta^2(1, 12)$ ve $(\zeta - \delta)^2(1, 12)$ değerlerini hesaplayın ve ikinci sayının saydığı zincirleri listeleyin.
2. $P$, $C_n$ zinciri olsun. $\zeta^k(0, n)$ nedir?
3. $C_n$ zincirinde $f(i, i) = 1$, $f(i, i + 1) = -1$ ve $j \ge i + 2$ için $f(i, j) = 0$ olsun. $\zeta f = \delta$ olduğunu kontrol edin.
:::
