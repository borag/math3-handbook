---
title: "Uygulamalar"
source: content/N8-fourier-analysis/09-finite-abelian-groups/05-fagr-uses.md
source_hash: "8f28a1d0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Dolaşımlı matrisler

Bir grubun ötelemeleri birbiriyle değişmelidir ve karakterler onların hepsinin birden özvektörleridir: $\chi(x - a) = \overline{\chi(a)} \chi(x)$. Demek ki her ötelemeyle değişmeli olan bir doğrusal dönüşümün karakterler tabanında köşegen olması beklenir.

::: proposition prop:fagr-circulant (Ötelemelerle değişmeli olan dönüşümler) {lean="none: Mathlib has no circulant operators diagonalized by characters"}
$T$, $G$ üzerindeki fonksiyonların uzayının bir doğrusal dönüşümü olsun. $T$ dönüşümü bütün $(\tau_a f)(x) = f(x - a)$ ötelemeleriyle, ancak ve ancak $G$ üzerinde şu eşitliği sağlayan bir $c$ fonksiyonu varsa değişmelidir:
$$ (Tf)(x) = \sum_{y \in G} c(x - y) f(y) . $$ {#eq:fagr-circulant}
O zaman her $\chi$ karakteri $T$'nin, özdeğeri şu olan bir özvektörüdür:
$$ \lambda_\chi = \sum_{y \in G} c(y) \, \overline{\chi(y)} = |G| \, \hat c(\chi) . $$ {#eq:fagr-eigenvalue}
:::

::: proof
$T$ ötelemelerle değişmeli olsun ve $c = T\delta_0$ olsun. $\delta_y = \tau_y \delta_0$ olduğundan $(T\delta_y)(x) = c(x - y)$ elde ederiz ve $f = \sum_y f(y) \delta_y$ açılımı @eq:fagr-circulant eşitliğini verir. Tersine, @eq:fagr-circulant içindeki gibi bir $T$ için $(T\tau_a f)(x) = \sum_z c(x - z) f(z - a)$ toplamında $y = z - a$ koyun. Toplam $\sum_y c(x - a - y) f(y) = (Tf)(x - a)$ olur.

$f = \chi$ için $y = x - z$ koyun: $(T\chi)(x) = \sum_z c(z) \chi(x - z) = \chi(x) \sum_z c(z) \overline{\chi(z)}$.
:::

$G = \mathbb{Z}/N\mathbb{Z}$ için $T$'nin matrisinin $x$ satırı ve $y$ sütunundaki elemanı $c(x - y)$'dir. Her satır, üstündeki satırın bir yer sağa kaydırılmış hâlidir ve son eleman başa döner: matris dolaşımlıdır. Birinci sütunu $c$'dir. A2'deki @exr:spec-circulant alıştırmasında $c_0, \dots, c_{N-1}$ sayıları birinci satırdır, dolayısıyla orada $c(-j) = c_j$'dir ve $\chi_k$'deki özdeğer, artı işaretiyle, $\sum_j c_j e^{2\pi i jk/N}$'dir.

## Yalnızca işaretler

$G = (\mathbb{Z}/2\mathbb{Z})^n$ üzerinde elemanlar bitlerin $x = (x_1, \dots, x_n)$ listeleridir. @prop:fagr-product gereğince karakterler şunlardır:
$$ \chi_a(x) = (-1)^{a \cdot x} , \qquad a \cdot x = a_1 x_1 + \dots + a_n x_n , \qquad a \in (\mathbb{Z}/2\mathbb{Z})^n . $$ {#eq:fagr-walsh-character}
Elemanları $(-1)^{a \cdot x}$ olan $2^n \times 2^n$ $W_n$ matrisinin yalnızca $1$ ve $-1$ elemanları vardır. $f \mapsto W_n f$ dönüşümüne **Walsh-Hadamard dönüşümü** (Walsh-Hadamard transform) denir:
$$ (W_n f)(a) = \sum_{x} (-1)^{a \cdot x} f(x) = 2^n \hat f(\chi_a) . $$ {#eq:fagr-walsh}
@fig:fagr-walsh içindeki resim $n = 3$ için matrisi gösteriyor.

::: figure fig:fagr-walsh {fig=n8-fagr-walsh width=0.8}
Satırları ve sütunları üç bitle numaralanmış $W_3$ matrisi. $-1$ olan hücreler gölgelidir. Kalın çizgiler onu $W_2$, $W_2$, $W_2$ ve $-W_2$ bloklarına ayırır.
:::

::: proposition prop:fagr-walsh (Walsh-Hadamard dönüşümü) {lean="none: Mathlib has no Walsh-Hadamard transform"}
1. $W_n$ simetriktir ve $W_n^2 = 2^n I$'dır. Demek ki $f = 2^{-n} W_n (W_n f)$ olur.
2. Listeleri, $x_1$ ilk basamak olmak üzere, ikili sayılar olarak sıralayın. O zaman $W_0 = (1)$'dir ve şu geçerlidir:
$$ W_n = \begin{pmatrix} W_{n-1} & W_{n-1} \\ W_{n-1} & -W_{n-1} \end{pmatrix} . $$ {#eq:fagr-walsh-blocks}
3. $W_n f$, $n 2^n$ toplama ve çıkarmayla ve hiç çarpma yapmadan hesaplanabilir.
:::

::: proof
1. $a \cdot x = x \cdot a$ olduğundan matris simetriktir. $W_n^2$'nin $(a, b)$'deki elemanı $\sum_x \chi_a(x) \chi_b(x) = 2^n \langle \chi_a, \chi_b \rangle$'dir; bu, $a = b$ için $2^n$, diğer durumlarda $0$'dır.
2. İlk basamağı ayırın: $(-1)^{a \cdot x} = (-1)^{a_1 x_1} (-1)^{a_2 x_2 + \dots + a_n x_n}$. $(-1)^{a_1 x_1}$ çarpanı yalnızca $a_1 = x_1 = 1$ olan blokta $-1$'dir.
3. $u$ ve $v$, $f$'nin birinci ve ikinci yarısı olsun. @eq:fagr-walsh-blocks gereğince $W_n f$'nin yarıları $W_{n-1} u + W_{n-1} v$ ve $W_{n-1} u - W_{n-1} v$'dir. Demek ki işlemlerin sayısı $c_0 = 0$ ile $c_n = 2c_{n-1} + 2^n$ eşitliğini sağlar ve $c_n = n 2^n$ tümevarımla çıkar: $2(n - 1)2^{n-1} + 2^n = n 2^n$.
:::

::: algorithm alg:fagr-walsh (Hızlı Walsh-Hadamard dönüşümü)
1. girdi: $N = 2^n$ sayılık bir $f$ listesi.
2. $m = 1, 2, 4, \dots, \frac N2$ için: $f$'yi $2m$ uzunluğunda bloklara ayırın. Her blokta, $k = 0, \dots, m - 1$ için, $k$ ve $k + m$ yerlerindeki $u, v$ elemanlarının yerine $u + v$ ve $u - v$ koyun.
3. çıktı: artık $W_n f$'yi içeren $f$.
:::

```go file=examples/N8/fft/fft.go region=walsh
for m := 1; m < N; m *= 2 {
    for s := 0; s < N; s += 2 * m {
        for k := s; k < s+m; k++ {
            f[k], f[k+m] = f[k]+f[k+m], f[k]-f[k+m]
            count += 2
        }
    }
}
return count
```

$f = (1, 0, 1, 0, 0, 1, 1, 0)$ için üç geçiş önce $(1, 1, 1, 1, 1, -1, 1, 1)$, sonra $(2, 2, 0, 0, 2, 0, 0, -2)$, sonra da $W_3 f = (4, 2, 0, -2, 0, 2, 0, 2)$ verir.

## Bir rastgele yürüyüş

$\mathbb{Z}/N\mathbb{Z}$ üzerinde bir yürüyen $0$'dan başlar. Her adımda $\frac12$ olasılıkla yerinde kalır, $1$ kadar ve $-1$ kadar hareket etmesinin olasılığı ise ayrı ayrı $\frac14$'tür. $p_n(x)$, $n$ adımdan sonra $x$'te olma olasılığı olsun. Bütün yerlerin yaklaşık eşit olasılıklı olması ne kadar sürer?

Bir adım, $N \ge 3$ için $\mu(0) = \frac12$ ve $\mu(1) = \mu(-1) = \frac14$ olmak üzere $p_{n+1}(x) = \sum_y \mu(x - y) p_n(y)$'dir. @prop:fagr-circulant gereğince adım, $\chi_k$'nin katsayısını şununla çarpar:
$$ \lambda_k = \frac12 + \frac14 \Big( e^{2\pi i k/N} + e^{-2\pi i k/N} \Big) = \frac{1 + \cos(2\pi k/N)}{2} = \cos^2 \frac{\pi k}{N} . $$ {#eq:fagr-walk-eigenvalue}
$\hat p_0(k) = \frac1N$ olduğundan ters çevirme şunu verir:
$$ p_n(x) = \frac1N \sum_{k=0}^{N-1} \Big( \cos \frac{\pi k}{N} \Big)^{2n} e^{2\pi i kx/N} . $$ {#eq:fagr-walk}
$k = 0$ terimi $\frac1N$'dir ve bütün öbürleri $0$'a yakınsar. Eşit olasılıklı dağılıma uzaklık $d_n = \frac12 \sum_x \big| p_n(x) - \frac1N \big|$ ile ölçülür; bu, $\big| p_n(S) - \frac{|S|}{N} \big|$'nin, yerlerin bütün $S$ kümeleri üzerinden en büyük değeridir. Burada $p_n(S)$, yürüyenin $n$ adımdan sonra $S$'de olma olasılığıdır. @fig:fagr-random-walk içindeki resim dağılımların üçünü gösteriyor.

::: figure fig:fagr-random-walk {fig=n8-fagr-random-walk width=1.0}
$\mathbb{Z}/12\mathbb{Z}$ üzerinde $\frac12$ olasılıkla yerinde kalan yürüyüş: $1$, $5$ ve $25$ adımdan sonra $p_n$ dağılımı. Kesikli çizginin yüksekliği $\frac{1}{12}$'dir. $d_n$ uzaklıkları $0.7500$, $0.4740$ ve $0.1100$'dür.
:::

Cauchy-Schwarz eşitsizliği ve Plancherel özdeşliği gereğince şu geçerlidir:
$$ d_n^2 \le \frac N4 \sum_x \Big| p_n(x) - \frac1N \Big|^2 = \frac14 \sum_{k=1}^{N-1} \Big( \cos \frac{\pi k}{N} \Big)^{4n} . $$ {#eq:fagr-walk-upper}
$0 \le u < \frac{\pi}{2}$ için $\cos u \le e^{-u^2/2}$'dir: $\frac{u^2}{2} + \log \cos u$ fonksiyonu $0$'da sıfırdır ve $u - \tan u$ türevi pozitif değildir. $k$ ve $N - k$ terimleri eşittir, dolayısıyla $d_n^2 \le \frac12 \sum_{k \ge 1} e^{-2\pi^2 k^2 n/N^2}$ olur. $n$, $N^2$'nin büyük bir katı olduğu anda bu küçüktür. Öbür yönde, $\sum_x p_n(x) \overline{\chi_1(x)} = \lambda_1^n$ ve $\sum_x \overline{\chi_1(x)} = 0$ şunu verir:
$$ \Big( \cos \frac{\pi}{N} \Big)^{2n} = \Big| \sum_x \Big( p_n(x) - \frac1N \Big) \overline{\chi_1(x)} \Big| \le 2 d_n , $$ {#eq:fagr-walk-lower}
dolayısıyla $n$, $N^2$ ile karşılaştırılabilir olmadan $d_n$ küçük değildir. Karışma zamanı, yani $d_n \le \frac14$ olan ilk $n$, $N = 12$ için $14$, $N = 24$ için $55$ ve $N = 48$ için $219$'dur. $N$ iki katına çıktığında süre yaklaşık dört katına çıkar. [@levin2017] böyle süreleri birçok zincir için inceler.

Yürüyenin yerinde kalabilmesi kuralı çift sayı olan $N$'ler için gereklidir. Her zaman $1$ ya da $-1$ kadar hareket eden yürüyüşün özdeğerleri $\cos \frac{2\pi k}{N}$'dir ve $k = \frac N2$'de bu $-1$'dir. Toplamdaki terimi $0$'a yakınsamaz: tek sayıda adımdan sonra yürüyen her zaman numarası tek sayı olan bir yerdedir.

## JPEG biçiminin kosinüsleri

A1, Kısım 13.7'de, JPEG biçiminin $8 \times 8$ piksellik bir bloğu bir kosinüs tabanında yazdığından söz etmişti. Bu taban, noktalarının sayısı bunun iki katı olan bir grubun karakterlerinden gelir. $x_0, \dots, x_{n-1}$ bir satırdaki değerler olsun. $\mathbb{Z}/n\mathbb{Z}$ üzerindeki dönüşüm satırı periyodik sayar ve $x_{n-1}$'den $x_0$'a geri sıçrama birçok dalga gerektirir. Bu yüzden önce satırı yansıtın: $0 \le j < n$ için $y_j = x_j$ ve $y_{2n-1-j} = x_j$ olsun. $\mathbb{Z}/2n\mathbb{Z}$ üzerindeki yalın toplam $j$ ve $2n - 1 - j$ terimlerini birleştirir ve $e^{-2\pi i(2n - 1 - j)k/2n} = e^{\pi i(j + 1)k/n}$'dir. Demek ki şu geçerlidir:
$$ Y_k = \sum_{j=0}^{n-1} x_j \Big( e^{-\pi i jk/n} + e^{\pi i(j + 1)k/n} \Big) = 2 e^{\pi i k/2n} \sum_{j=0}^{n-1} x_j \cos \frac{\pi k (j + \frac12)}{n} . $$ {#eq:fagr-cosine}
Son toplam, $k = 0, \dots, n - 1$ için, satırın ayrık kosinüs dönüşümüdür. JPEG onu $n = 8$ ile bir bloğun önce satırlarına, sonra sütunlarına, sabit çarpanlar farkıyla, uygular. Yansıtılmış satırın uçlarında sıçrama yoktur. O zaman pürüzsüz resimlerde büyük $k$'li katsayıların çoğu küçüktür ve biçim onları az basamakla saklar.

::: check chk:fagr-uses
1. Birinci sütunu $(0, 1, 0)$ olan dolaşımlı matris $\mathbb{Z}/3\mathbb{Z}$ üzerindeki fonksiyonlara etki eder. Özdeğerleri nedir?
2. $f$ her yerde $1$ ise $W_n f$ nedir?
3. @eq:fagr-walk içinde hangi $k \ne 0$ terimi en yavaş azalır?
:::
