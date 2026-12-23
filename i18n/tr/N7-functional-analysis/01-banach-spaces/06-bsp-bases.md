---
title: Ayrılabilirlik ve tabanlar
source: content/N7-functional-analysis/01-banach-spaces/06-bsp-bases.md
source_hash: "1e8da29c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir metrik uzayın sayılabilir yoğun bir alt kümesi varsa bu uzay [[separable-space|ayrılabilir]] olur (@def:mtop-separable). Bu kitabın uzaylarının çoğu ayrılabilirdir ve bu durumda basit elemanlardan oluşan sayılabilir bir aile her elemana yaklaşır.

- $p < \infty$ için $\ell^p$ ve $c_0$. $x$ ve $\varepsilon > 0$ verilsin. Kuyruğu $\sum_{k > N} |x_k|^p < \varepsilon^p$ olacak biçimde bir $N$ seçin. $c_0$ içinde ise $k > N$ için $|x_k| < \varepsilon$ olacak biçimde $N$'yi seçin. Sonra $x_1, \dots, x_N$ değerlerini yakın rasyonel sayılarla değiştirin. Böylece $c_{00}$ içindeki, terimleri rasyonel olan diziler yoğundur.
- $C[0, 1]$. Burada rasyonel katsayılı polinomlar yoğundur (@cor:sw-separable).
- $p < \infty$ için $L^p(\mathbb{R}^n)$. Basamak fonksiyonları yoğundur (@thm:lsp-dense) ve her basamak fonksiyonu, köşeleri rasyonel olan kutular üzerinde rasyonel değerler alan bir fonksiyona yakındır.

## Ayrılabilir olmayan bir uzay

N3'te $\ell^\infty$ uzayının ayrılabilir olmadığı ispatlandı (@thm:mtop-linf-not-separable). Sıfır ve birlerden oluşan iki farklı dizi birbirinden $1$ uzaklıktadır ve bu tür diziler sayılamaz çoklukta vardır. @fig:bsp-nonseparable içindeki resim bunlardan sekizini ilk üç terimleriyle gösteriyor.

::: figure fig:bsp-nonseparable {fig=n7-bsp-nonseparable width=0.45}
Sekiz köşesi olan $[0, 1]^3$ küpü. Köşeler $0$ ya da $1$ olan üç basamakla etiketlenmiştir. Bir köşe, sıfır ve birlerden oluşan bir dizinin ilk üç terimini verir. Maksimum normunda herhangi iki köşe arasındaki uzaklık $1$'dir. Bu hem bir ayrıt boyunca hem de $000$'dan $111$'e giden kesikli köşegen boyunca doğrudur.
:::

::: proposition prop:bsp-ellinfty-nonseparable (Ayrılabilir olmayan iki uzay)
$\ell^\infty$ ve $L^\infty[0, 1]$ uzayları ayrılabilir değildir.
:::

::: proof
$\ell^\infty$ durumu @thm:mtop-linf-not-separable teoremidir. $L^\infty[0, 1]$ içinde, $0 < t \le 1$ için $f_t = \mathbf{1}_{[0, t]}$ fonksiyonlarını alın. $s < t$ için, pozitif ölçülü $(s, t]$ aralığında $|f_t - f_s| = 1$ olur, dolayısıyla $\lVert f_t - f_s \rVert_\infty = 1$ bulunur. Bu yüzden $f_t$ merkezli, yarıçapı $\frac12$ olan açık yuvarlar ayrıktır. Yoğun bir kümenin, sayılamaz çoklukta olan bu yuvarların her birinde bir noktası vardır, dolayısıyla bu küme sayılabilir değildir.
:::

::: lean prop:bsp-ellinfty-nonseparable
:::

## Schauder tabanları

::: definition def:bsp-schauder-basis (Schauder tabanı)
Bir $X$ Banach uzayındaki bir $(e_n)_{n \ge 1}$ dizisi için her $x \in X$ elemanının, $a_n$ sayıları gerçek ve serisi normda yakınsak olan tek bir $x = \sum_{n = 1}^\infty a_n e_n$ açılımı varsa bu diziye **Schauder tabanı** (Schauder basis) denir.
:::

::: lean def:bsp-schauder-basis
:::

Seri mutlak yakınsak olmak zorunda olmadığından terimlerin sırası önemlidir. $e_n$ birim vektörleri, $p < \infty$ için $\ell^p$ uzayının ve $c_0$ uzayının bir Schauder tabanıdır. $\sum_{n \le N} x_n e_n$ kısmi toplamı ile $x$ arasındaki fark, $x$'in $0$'a yakınsayan kuyruğudur. Katsayılar tektir, çünkü normda yakınsayan bir $\sum a_n e_n$ toplamının $k$-inci terimi $a_k$'dir. $\ell^\infty$ içinde birim vektörler bir taban değildir: onların her sonlu bileşimi $\mathbf{1} = (1, 1, \ldots)$ vektöründen en az $1$ uzaktadır.

$c$ uzayının $\mathbf{1}, e_1, e_2, \ldots$ Schauder tabanı vardır (@exr:bsp-basis-c).

## Faber-Schauder sistemi

$C[0, 1]$ uzayının bir tabanı şapkalardan kurulur. $j \ge 0$ ve $0 \le k < 2^j$ için, $j$ düzeyindeki ve $k$ konumundaki $h_{j,k}$ şapkası, $[k 2^{-j}, (k + 1) 2^{-j}]$ dışında $0$, bu aralığın orta noktasında $1$ olan ve her yarısında doğrusal olan fonksiyondur. **Faber-Schauder sistemi** (Faber-Schauder system) şu dizidir:
$$ 1, \; x, \; h_{0,0}, \; h_{1,0}, \; h_{1,1}, \; h_{2,0}, \dots, h_{2,3}, \; h_{3,0}, \dots $$
Düzeyler sırayla, bir düzeyin içinde de konumlar sırayla gelir. @fig:bsp-faber-schauder içindeki resim ilk yedi şapkayı gösteriyor.

::: figure fig:bsp-faber-schauder {fig=n7-bsp-faber-schauder width=0.95}
Faber-Schauder sisteminin $0$, $1$ ve $2$ düzeylerindeki şapkaları: $[0, 1]$ üzerinde bir şapka, yarılar üzerinde iki şapka ve dörtte birlik aralıklar üzerinde dört şapka. Her şapkanın yüksekliği, aralığının orta noktasında $1$'dir.
:::

$f \in C[0, 1]$ fonksiyonunun katsayıları, onun $m/2^n$ dyadik noktalarındaki değerlerinden gelir. $L_n f$, $m = 0, \dots, 2^n$ için $(m/2^n, f(m/2^n))$ noktalarından geçen kırık doğru, yani $f$'nin $n$ düzeyindeki interpolantı olsun. O zaman $L_0 f = f(0) + (f(1) - f(0)) x$ olur. $L_{j+1} f - L_j f$ farkı, $m/2^j$ noktalarında sıfır olan bir kırık doğrudur, dolayısıyla $j$ düzeyindeki şapkaların toplamıdır. Bir şapkanın orta noktasındaki değeri şu katsayıyı verir:
$$ a_{j,k} = f\big((2k + 1) 2^{-j-1}\big) - \tfrac12 \big( f(k 2^{-j}) + f((k + 1) 2^{-j}) \big) , $$
ve $L_n f = f(0) + (f(1) - f(0)) x + \sum_{j < n} \sum_k a_{j,k} h_{j,k}$ olur.

::: example ex:bsp-faber-square (Parabol)
$f(x) = x^2$ ve $r - l = 2^{-j}$ olan $[l, r]$ üzerindeki bir şapka için katsayı $\big(\frac{l + r}{2}\big)^2 - \frac{l^2 + r^2}{2} = -\frac{(r - l)^2}{4} = -4^{-j-1}$ olur. Genişliği $2^{-n}$ olan bir $[l, r]$ hücresinde $L_n f(x) - f(x) = (x - l)(r - x)$ olur, dolayısıyla $\lVert L_n f - f \rVert_\infty = 4^{-n-1}$ bulunur. Her yeni düzey hatayı $4$'e böler. @fig:bsp-interpolants içindeki resim $L_1 f$ ile $L_2 f$'yi ve farkları gösteriyor.
:::

::: figure fig:bsp-interpolants {fig=n7-bsp-interpolants width=0.95}
Solda: $f(x) = x^2$ ve dyadik noktalarda $f$ ile çakışan $L_1 f$ ve $L_2 f$ kırık doğruları. Sağda: $n = 1, \dots, 4$ için $L_n f - f$ farkları. Her eğrinin kemer sayısı bir önceki satırdakinin iki katı, kemer yüksekliği ise dörtte biridir: $\frac1{16}$, $\frac1{64}$, $\frac1{256}$ ve $\frac1{1024}$.
:::

::: theorem thm:bsp-faber-schauder (Faber-Schauder tabanı)
Faber-Schauder sistemi $C[0, 1]$ uzayının bir Schauder tabanıdır. $f$'nin katsayıları $f(0)$, $f(1) - f(0)$ ve $a_{j,k}$ sayılarıdır.
:::

::: proof
1. $f$'nin serisinin, en az bir şapka içeren bir kısmi toplamı, bir $h_{n,k}$ şapkasından sonra durur. Bu toplam, $L_n f$ ile katsayılarıyla birlikte $h_{n,0}, \dots, h_{n,k}$ şapkalarının toplamıdır. Dolayısıyla $f$'nin, $[0, (k + 1) 2^{-n}]$ içindeki $m 2^{-n-1}$ dyadik noktalarındaki ve $[0, 1]$'in geri kalanındaki $m 2^{-n}$ dyadik noktalarındaki değerlerinden geçen kırık doğrudur. Komşu noktalar birbirinden en çok $2^{-n}$ uzaktadır.
2. $g$, düğümleri birbirinden en çok $\eta$ uzak olan ve $f$'nin noktalarından geçen bir kırık doğru olsun. Bir $[u, v]$ parçasında $g(x)$ değeri $f(u)$ ile $f(v)$ arasındadır, dolayısıyla $|g(x) - f(x)| \le \max(|f(u) - f(x)|, |f(v) - f(x)|)$ olur. Düzgün süreklilik gereğince bu, $x$'e göre düzgün olarak $\eta$ ile birlikte $0$'a yakınsar. 1. adımla birlikte kısmi toplamlar $C[0, 1]$ içinde $f$'ye yakınsar.
3. Teklik için, sistemin sırasıyla yazılmış $b_0 + b_1 x + \sum b_{j,k} h_{j,k}$ serisi $0$'a düzgün yakınsasın. Bütün şapkalar $0$ ve $1$'de sıfırdır, dolayısıyla $b_0 = 0$ ve $b_0 + b_1 = 0$ olur. $h_{j,k}$'nin $t = (2k + 1) 2^{-j-1}$ orta noktasında sonraki her şapka sıfırdır. $k' > k$ için $h_{j,k'}$ şapkası $[k' 2^{-j}, (k' + 1) 2^{-j}]$ dışında $0$'dır ve bu aralık $t$'yi içermez. $j' > j$ düzeyindeki bir şapka $t$'de $0$'dır, çünkü $t$, $2^{-j'}$'nin bir katıdır. Böylece serinin $t$'deki değeri, $b_{j,k}$ ile önceki terimlerin toplamıdır. Sıra boyunca tümevarımla her katsayının $0$ olduğu çıkar. Bunu $f$'nin iki açılımının farkına uygulayın.
:::

::: lean thm:bsp-faber-schauder
:::

Algoritma, $n$ düzeyinin altındaki düzeylerin katsayılarını $f(m/2^n)$ biçimindeki $2^n + 1$ değerden hesaplar.

::: algorithm alg:bsp-faber (Faber-Schauder katsayıları)
1. girdi: $[0, 1]$ üzerinde $f$ ve bir $n$ düzeyi
2. $a_0 = f(0)$ ve $a_1 = f(1) - f(0)$ olsun
3. $j = 0, \dots, n - 1$ için:
4. | $w = 2^{-j}$ olsun
5. | $k = 0, \dots, 2^j - 1$ için:
6. | | $a_{j,k} = f(kw + w/2) - \frac12 (f(kw) + f(kw + w))$ olsun
7. $a_0$, $a_1$ ve $a_{j,k}$ değerlerini döndürün
:::

```go file=examples/N7/normspace/normspace.go region=faber
a0, a1 = f(0), f(1)-f(0)
c = make([][]float64, n)
for j := 0; j < n; j++ {
    w := math.Ldexp(1, -j) // the width of a hat of level j
    c[j] = make([]float64, 1<<j)
    for k := range c[j] {
        l := float64(k) * w
        c[j][k] = f(l+w/2) - (f(l)+f(l+w))/2
    }
}
return a0, a1, c
```

Testler şunları kontrol eder: bu katsayıların serisi $L_n f$'ye eşittir, $x^2$'nin $j$ düzeyindeki her katsayısı $-4^{-j-1}$'dir ve $\lVert L_n x^2 - x^2 \rVert_\infty = 4^{-n-1}$'dir.

## Tabanlar ayrılabilirlik verir

::: theorem thm:bsp-basis-separable (Taban bir uzayı ayrılabilir yapar)
Schauder tabanı olan bir Banach uzayı ayrılabilirdir.
:::

::: proof
$(e_n)$, $X$'in bir Schauder tabanı olsun. $q_n$ rasyonel olmak üzere $\sum_{n \le N} q_n e_n$ sonlu toplamları sayılabilir bir $D$ kümesi oluşturur. $x = \sum a_n e_n$ ve $\varepsilon > 0$ verilsin. $\lVert x - \sum_{n \le N} a_n e_n \rVert < \varepsilon/2$ olacak biçimde $N$'yi seçin. Sonra $n \le N$ için $|a_n - q_n| \, \lVert e_n \rVert < \varepsilon/(2N)$ olacak biçimde rasyonel $q_n$ sayılarını seçin. Üçgen eşitsizliği $\lVert x - \sum_{n \le N} q_n e_n \rVert < \varepsilon$ verir, dolayısıyla $D$ yoğundur.
:::

::: lean thm:bsp-basis-separable
:::

Demek ki $\ell^\infty$ ve $L^\infty[0, 1]$ uzaylarının Schauder tabanı yoktur. Banach, 1932 tarihli kitabında her ayrılabilir Banach uzayının bir Schauder tabanı olup olmadığını sordu [@banach1932]. Enflo 1973'te hayır yanıtını verdi [@enflo1973]. Aşağıdaki daha zayıf özelliği taşımayan, ayrılabilir bir Banach uzayı kurdu. Bir $X$ Banach uzayı, her $K \subseteq X$ kompakt kümesi ve her $\varepsilon > 0$ için şu özelliği taşıyorsa $X$'in **yaklaşım özelliği** (approximation property) vardır: $X$ üzerinde, görüntü kümesi sonlu boyutlu olan ve her $x \in K$ için $\lVert T x - x \rVert < \varepsilon$ sağlayan sınırlı bir $T$ operatörü vardır. Schauder tabanı olan bir uzay yaklaşım özelliğine sahiptir. İspat, kısmi toplam dönüşümlerini Bölüm 5'teki açık dönüşüm teoremi ve düzgün sınırlılık ilkesi ile sınırlar; burada yalnızca sonucu veriyoruz.

::: check chk:bsp-bases
1. $f(x) = |2x - 1|$ fonksiyonunun Faber-Schauder katsayılarını bulun.
2. Yalnızca sonlu sayıda terimi 1 olan, sıfır ve birlerden oluşan dizilerin sayılabilir bir küme oluşturduğunu gösterin. Bu neden @prop:bsp-ellinfty-nonseparable ile çelişmez?
3. $(e_1, e_1 + e_2, e_1 + e_2 + e_3, \ldots)$ dizisi $c_0$ uzayının bir Schauder tabanı mıdır?
:::
