---
title: Sinüs çarpımı
source: content/N5-complex-analysis/11-entire/02-ent-sine.md
source_hash: "9e0f052f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sinüsün basit sıfırları $0, \pm 1, \pm 2, \dots$ sayılarıdır (@prop:cps-trig-zeros). Euler'in çarpımı, $n$ ve $-n$ için olan çarpanları eşler, çünkü $(1 - z/n)(1 + z/n) = 1 - z^2/n^2$. İspat logaritmik türevleri karşılaştırır ve bunun için kotanjantın basit kesirlerin toplamı olarak yazılmasına ihtiyaç duyar.

## Kotanjant

::: proposition prop:ent-cotangent (Kotanjantın basit kesirleri)
$z \in \mathbb{C} \setminus \mathbb{Z}$ için şu eşitlik geçerlidir:
$$ \pi \cot \pi z = \frac{1}{z} + \sum_{n=1}^{\infty} \frac{2z}{z^2 - n^2} = \lim_{N \to \infty} \sum_{n = -N}^{N} \frac{1}{z - n} , $$ {#eq:ent-cotangent}
ve seri $\mathbb{C} \setminus \mathbb{Z}$ üzerinde yerel düzgün yakınsar.
:::

::: proof
$|z| \le r$ ve $n \ge 2r$ olsun. O zaman $|z^2 - n^2| \ge n^2 - r^2 \ge \frac{3}{4} n^2$ olur, dolayısıyla $n$ indisli terimin modülü en çok $\frac{8r}{3n^2}$'dir. M-testi (@prop:cps-m-test) gereğince seri, $\mathbb{C} \setminus \mathbb{Z}$ kümesinin her kompakt alt kümesi üzerinde düzgün yakınsar. Toplama $h(z)$ deyin. $\frac{2z}{z^2 - n^2} = \frac{1}{z - n} + \frac{1}{z + n}$ olduğundan @eq:ent-cotangent içindeki ikinci biçim aynı toplamdır.

@cor:cif-series gereğince terim terim türev alabiliriz:
$$ h'(z) = -\sum_{n \in \mathbb{Z}} \frac{1}{(z - n)^2} . $$
Bölüm 6, gerçek $a$ için $\sum_{n \in \mathbb{Z}} (n + a)^{-2} = \pi^2/\sin^2 \pi a$ eşitliğini ispatladı (@eq:res-shifted-squares). İspat yalnızca $a$'nın tam sayı olmadığını kullanır, bu yüzden formül her $a \in \mathbb{C} \setminus \mathbb{Z}$ için geçerlidir. $a = -z$ ile $h'(z) = -\pi^2/\sin^2 \pi z$ bulunur ve bu, $\pi \cot \pi z$ fonksiyonunun türevidir. Böylece $\pi \cot \pi z - h(z)$, $\mathbb{C} \setminus \mathbb{Z}$ bölgesinde sabittir (@thm:hol-zero-derivative). İki fonksiyon da tek fonksiyondur, bu yüzden $c$ sabiti $c = -c$ eşitliğini sağlar ve $c = 0$ olur.
:::

::: lean prop:ent-cotangent
:::

@fig:ent-cotangent içindeki resim, kısmi toplamları gösteriyor. Yavaş yakınsarlar: $\sum_{n > N} \frac{2x}{x^2 - n^2}$ kuyruğu $-\frac{2x}{N}$'ye yakındır.

::: figure fig:ent-cotangent {fig=n5-ent-cotangent width=0.56}
$0 < x < 2$ için $\pi \cot \pi x$ fonksiyonu (kalın) ve $N = 1$ ile $4$ için $\frac{1}{x} + \sum_{n=1}^{N} \frac{2x}{x^2 - n^2}$ kısmi toplamları (ince). Hepsinin $0$ ve $1$'de kutupları vardır. $x = 1/2$'de kotanjant $0$'dır ve $N = 1$, $4$ ve $20$ için kısmi toplamlar $0.667$, $0.222$ ve $0.049$'dur.
:::

## Euler'in çarpımı

::: theorem thm:ent-sine-product (Sinüs çarpımı)
Her $z \in \mathbb{C}$ için şu eşitlik geçerlidir:
$$ \sin \pi z = \pi z \prod_{n=1}^{\infty} \Big( 1 - \frac{z^2}{n^2} \Big) , $$ {#eq:ent-sine-product}
ve kısmi çarpımlar $\mathbb{C}$ üzerinde yerel düzgün yakınsar.
:::

::: proof
$S(z)$ sağ taraf olsun. $|z| \le r$ üzerinde $g_n = -z^2/n^2$ terimleri için $\sup |g_n| = r^2/n^2$ olur ve $\sum r^2/n^2 < \infty$ olur. @thm:ent-product-holomorphic gereğince çarpım yerel düzgün yakınsar, $S$ tam fonksiyondur ve sıfırları tam sayılardır, her biri basit. $\mathbb{C} \setminus \mathbb{Z}$ üzerinde @eq:ent-log-derivative ve @eq:ent-cotangent şunu verir:
$$ \frac{S'(z)}{S(z)} = \frac{1}{z} + \sum_{n=1}^{\infty} \frac{-2z/n^2}{1 - z^2/n^2} = \frac{1}{z} + \sum_{n=1}^{\infty} \frac{2z}{z^2 - n^2} = \pi \cot \pi z . $$
$\mathbb{C} \setminus \mathbb{Z}$ üzerinde $q = S/\sin \pi z$ olsun. O zaman şu eşitlik geçerlidir:
$$ q' = q \Big( \frac{S'}{S} - \frac{\pi \cos \pi z}{\sin \pi z} \Big) = 0 , $$
dolayısıyla $q$ bu bölgede bir $c$ sabitidir. $z \to 0$ iken $S(z)/(\pi z)$ ve $\sin(\pi z)/(\pi z)$ ikisi de $1$'e yakınsar, bu yüzden $c = 1$ olur. Böylece tam sayıların dışında $S = \sin \pi z$ olur ve tam sayılarda iki taraf da $0$'dır.
:::

::: lean thm:ent-sine-product
:::

## Wallis ve Euler

@eq:ent-sine-product içine $z = \frac{1}{2}$ koyun. $1 - \frac{1}{4n^2} = \frac{(2n - 1)(2n + 1)}{(2n)^2}$ olduğundan şu eşitlikler elde edilir:
$$ 1 = \frac{\pi}{2} \prod_{n=1}^{\infty} \frac{(2n - 1)(2n + 1)}{2n \cdot 2n} , \qquad \frac{\pi}{2} = \frac{2}{1} \cdot \frac{2}{3} \cdot \frac{4}{3} \cdot \frac{4}{5} \cdot \frac{6}{5} \cdot \frac{6}{7} \cdots . $$
Bu, N1'in $\sin^n x$ integrallerinden bulduğu Wallis çarpımıdır (@thm:wallis-product).

Euler, $1/n^2$ toplamını da bu formülden okudu. $P_N(z) = \pi z \prod_{n \le N} (1 - z^2/n^2)$ kısmi çarpımı bir polinomdur ve $z^3$ katsayısı $-\pi \sum_{n \le N} 1/n^2$'dir. $P_N$ polinomunun katsayıları $|z| = 1$ çemberi üzerindeki integrallerdir (@eq:cif-coefficients) ve orada $P_N \to \sin \pi z$ düzgün yakınsar. Dolayısıyla katsayılar, $\sin \pi z = \pi z - \frac{\pi^3 z^3}{6} + \cdots$ fonksiyonunun Taylor katsayılarına yakınsar. Böylece şu eşitlik elde edilir:
$$ \sum_{n=1}^{\infty} \frac{1}{n^2} = \frac{\pi^2}{6} , $$
yani @prop:res-basel önermesinde rezidülerle bulunan değer. $z^5$ katsayısı aynı yolla $\sum 1/n^4 = \pi^4/90$ verir.

## Çarpımı hesaplamak

Çarpım yakınsar ama yavaş. Tam sayı olmayan gerçek $x$ için $N$'den sonraki çarpanlar şunu verir:
$$ \frac{\sin \pi x}{P_N(x)} = \prod_{n > N} \Big( 1 - \frac{x^2}{n^2} \Big) \approx 1 - x^2 \sum_{n > N} \frac{1}{n^2} \approx 1 - \frac{x^2}{N} . $$
Yani $P_N$'nin bağıl hatası $x^2/N$'ye yakındır.

::: algorithm alg:ent-sine-product (Sinüsün kısmi çarpımları)
Girdi: bir $z$ noktası ve çarpan sayısı $N$.

1. $p = \pi z$ olsun.
2. $n = 1, \dots, N$ için $p$'yi $1 - z^2/n^2$ ile çarpın.
3. $p$'yi ve $|p - \sin \pi z|$ hatasını döndürün.
:::

Aşağıdaki Go fonksiyonu 1. ve 2. adımları yapar.

```go file=examples/N5/products/products.go region=sine
p := complex(math.Pi, 0) * z
for k := 1; k <= n; k++ {
    kk := complex(float64(k)*float64(k), 0)
    p *= 1 - z*z/kk
}
return p
```

$z = \frac{1}{2}$ noktasında $N = 1$, $10$, $100$ ve $1000$ için hatalar $0.178$, $0.0241$, $0.00249$ ve $0.000250$'dir. $N$ her $10$ katına çıktığında bir basamak kazanılır. $z = 2.5$ ve $z = 0.5 + i$ noktalarında, $N = 1000$ için $N$ çarpı bağıl hata $6.27$ ve $1.249$'dur; bunlar $|z|^2 = 6.25$ ve $1.25$'e yakındır. Çarpım ispatlar için bir araçtır, sinüsü hesaplamak için değil.

::: check chk:ent-sine
1. @eq:ent-sine-product içine $z = i$ koyun. $\prod_{n \ge 1} (1 + \frac{1}{n^2})$ kaçtır?
2. $\sin z$ fonksiyonunu bir çarpım olarak yazın. Çarpımın hangi çarpanı $z = 3\pi$'de sıfır olur?
3. $z = 3.5$ noktasında $10^{-3}$ bağıl hata için @alg:ent-sine-product kaç çarpan gerektirir?
:::
