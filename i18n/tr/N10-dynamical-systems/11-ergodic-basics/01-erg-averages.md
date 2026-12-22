---
title: Zaman ortalamaları
source: content/N10-dynamical-systems/11-ergodic-basics/01-erg-averages.md
source_hash: "30c290d0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:erg-opening içindeki her eğri, bir fonksiyonun bir yörünge boyunca aldığı birikimli ortalamadır. Bu bölüm boyunca $X$ kompakt bir metrik uzaydır, $f \colon X \to X$ süreklidir ve $C(X)$, $X$ üzerindeki sürekli gerçek fonksiyonların uzayıdır. Bu uzayın normu $\|\varphi\| = \max_X |\varphi|$ ile verilir.

::: definition def:erg-birkhoff-average (Birkhoff ortalaması)
$\varphi \in C(X)$, $x \in X$ ve $n \ge 1$ olsun. $\varphi$ fonksiyonunun $x$ noktasının yörüngesi boyunca **Birkhoff ortalaması** (Birkhoff average) şudur:
$$ A_n \varphi(x) = \frac1n \sum_{k=0}^{n-1} \varphi\bigl(f^k(x)\bigr) . $$ {#eq:erg-average}
$\varphi^*(x) = \lim_{n \to \infty} A_n \varphi(x)$ limiti varsa, bu limit $\varphi$ fonksiyonunun $x$ noktasındaki [zaman ortalaması]{.idx} olur.
:::

Her $A_n$, $\varphi$ bakımından doğrusaldır, $|A_n \varphi(x)| \le \|\varphi\|$ ve $A_n 1 = 1$ olur. Toplamdan hemen iki sonuç çıkar:
$$ A_n(\varphi \circ f)(x) - A_n \varphi(x) = \frac{\varphi(f^n x) - \varphi(x)}{n} , \qquad \bigl| A_n(\varphi \circ f) - A_n \varphi \bigr| \le \frac{2 \|\varphi\|}{n} . $$ {#eq:erg-shift}
Demek ki zaman ortalaması bir yörünge boyunca değişmez: iki taraftan biri varsa $\varphi^*(f x) = \varphi^*(x)$ olur.

$\mathbb{S} = \mathbb{R}/\mathbb{Z}$ çemberinde $e_k(x) = e^{2\pi i k x}$, $k \in \mathbb{Z}$, fonksiyonları $R_\alpha(x) = x + \alpha$ dönmesinin ortalamalarını açık biçimde verir. Burada aynı tanımla karmaşık $\varphi$ fonksiyonlarına da izin veriyoruz. $k \ne 0$ ve $\alpha$ irrasyonel iken $e_k(x + j\alpha) = e_k(x) \, \omega^j$ olur; burada $\omega = e^{2\pi i k \alpha} \ne 1$ ve geometrik toplam şunu verir:
$$ A_n e_k(x) = \frac{e_k(x)}{n} \, \frac{\omega^n - 1}{\omega - 1} , \qquad \bigl| A_n e_k(x) \bigr| \le \frac{2}{n \, |\omega - 1|} = \frac{1}{n \, |\sin \pi k \alpha|} . $$ {#eq:erg-rotation-sum}
$\varphi(x) = \cos 2\pi x$ için, yani $e_1$'in gerçek kısmı için, ve altın oran $\alpha = \frac{\sqrt5 - 1}{2}$ için sınır $1.0729/n$ olur. $x = 0$ noktasından hesaplanan ortalamalar $n = 10$ için $0.0112$, $n = 10^3$ için $-2.98 \times 10^{-5}$ ve $n = 10^6$ için $1.50 \times 10^{-8}$ olur. Her başlangıç noktası $0 = \int_0^1 \cos 2\pi x \, dx$ limitini, yani uzay ortalamasını verir.

İkiye katlama dönüşümü $D(x) = 2x \bmod 1$ başka türlü davranır. $0$ sabit noktasında $\cos 2\pi x$ fonksiyonunun her ortalaması $1$'dir. $\{\frac13, \frac23\}$ $2$-çevriminde ortalama her $n$ için $-\frac12$'dir. İkili açılımında uzun sıfır blokları ile daha uzun $01$ blokları sırayla gelen bir noktanın ortalamaları, sonsuza kadar $1$'e yakın değerlerle $-\frac12$'e yakın değerler arasında gidip gelir (@exr:erg-doubling-many). $\sqrt2 - 1$ noktasının yörüngesi kesin olarak hesaplandığında $n = 10^4$ için $0.0103$ bulunur ve ortalaması $0$'a doğru kayıyor gibi görünür.

Çeken sabit noktaları olan bir dönüşüm üçüncü bir tablo verir. $[0, 1]$ üzerinde $S(x) = x^2(3 - 2x)$ olsun. Sabit noktaları $0$, $\frac12$ ve $1$'dir; $S'(0) = S'(1) = 0$ ve $S'(\frac12) = \frac32$ olur. $[0, \frac12)$ aralığından başlayan yörüngeler $0$'a, $(\frac12, 1]$ aralığından başlayanlar $1$'e yakınsar (@fig:erg-two-integrals). $\varphi(x) = x$ için $0.45$ noktasından ortalama $n = 10$ için $0.21283$, $n = 100$ için $0.021283$ olur. Yörüngenin toplamı yakınsar, bu yüzden ortalama $2.128/n$ gibi azalır. $0.55$ noktasından ortalama $n = 100$ için $0.97872$ olur ve $1$'e yakınsar. Zaman ortalaması her yerde vardır ve $\frac12$ noktasının hangi tarafında olunduğuna bağlıdır.

::: figure fig:erg-two-integrals {fig=n10-erg-two-integrals panels=2 width=1.0}
(a)~$S(x) = x^2(3 - 2x)$ dönüşümü ve $0.45$ ile $0.55$ noktalarından çizilen örümcek ağları. (b)~$\varphi(x) = x$ fonksiyonunun iki yörünge boyunca $n \le 100$ için ortalamaları; $n = 100$ için bunlar $0.021283$ ve $0.97872$'dir.
:::

$L(x) = 4x(1 - x)$ lojistik dönüşümü kaotiktir, yine de ortalamaları oturur. $x = 0.3$ noktasından $\cos 2\pi x$ fonksiyonunun ortalamaları $n = 10$, $10^3$, $10^4$ ve $10^6$ için $0.2408$, $0.2868$, $0.3010$ ve $0.30413$ olur. $x$ fonksiyonunun ortalamaları $n = 10^6$ için $0.50008$'e ulaşır. @fig:erg-histogram bu iki sayıyı açıklar. İlk $10^6$ noktanın $40$ aralığın her birine düşen oranı
$$ \rho(x) = \frac{1}{\pi \sqrt{x(1 - x)}} , \qquad 0 < x < 1 , $$ {#eq:erg-logistic-density}
yoğunluğunu her aralıkta en çok $\%1.4$ farkla izler. Öyleyse $\varphi$ fonksiyonunun ortalaması $\int_0^1 \varphi \rho \, dx$ olmalıdır. $\varphi(x) = x$ için bu, simetriden dolayı $\frac12$'dir. $\cos 2\pi x$ için $x = \sin^2(\pi y/2)$ yerine koymasıyla $\int_0^1 \cos(\pi(1 - \cos \pi y)) \, dy = -J_0(\pi) = 0.30424$ bulunur; burada $J_0$ Bessel fonksiyonudur. @sec:erg-invariant-integrals kısmı $\rho$'nun rolünü ispatlar.

::: figure fig:erg-histogram {fig=n10-erg-histogram panels=1 width=1.0}
$L$ altında $0.3$ noktasının yörüngesinin ilk $10^6$ noktasının, $40$ aralıkta ve alanı $1$ olacak biçimde ölçeklenmiş histogramı ve üstünde $1/(\pi \sqrt{x(1-x)})$ yoğunluğu. Her çubuk, yoğunluğun kendi aralığındaki ortalamasından en çok $\%1.4$ farklıdır.
:::

::: pitfall pit:erg-float-orbit
$L$ dönüşümünün kayan noktalı bir yörüngesi, $0.3$ noktasının yörüngesi değildir. Hatalar her adımda iki katına çıkar, bu yüzden yaklaşık $50$ adım sonra hesaplanan noktaların gerçek noktalarla ilgisi kalmaz. Histogram, hesaplanan sözde yörüngeyi anlatır. Bu yörünge $\rho$ ile uyuşur; son kısmın açıkladığı gibi hemen hemen her başlangıç noktasının gerçek yörüngesi de uyuşur. @fig:erg-opening içinde ikiye katlama dönüşümünde olduğu gibi kesin aritmetik, adım başına bir bit maliyeti getirir.
:::

Uzun toplamlar kayan noktada özen ister. Büyük bir toplama küçük bir terim eklemek, terimin düşük bitlerini kaybettirir ve $10^6$ adım boyunca kayıplar birikir. Telafili toplama bu kayıpları ikinci bir değişkende tutar.

::: algorithm alg:erg-average (Telafili toplamayla Birkhoff ortalamaları)
1. girdi: bir $f$ dönüşümü, bir $\varphi$ fonksiyonu, bir $x$ başlangıcı ve artan $n_1 < n_2 < \cdots$ kontrol noktaları
2. $s \leftarrow 0$, $c \leftarrow 0$, $k \leftarrow 0$ olsun
3. her $n_j$ kontrol noktası için, $k < n_j$ iken: $v \leftarrow \varphi(x)$ ve $t \leftarrow s + v$ olsun; $c$ değişkenine $t$ içinde kaybolan bitleri ekleyin; bunlar $|s| \ge |v|$ ise $(s - t) + v$, değilse $(v - t) + s$ olur
4. sonra $s \leftarrow t$, $x \leftarrow f(x)$, $k \leftarrow k + 1$ olsun ve $k = n_j$ olduğunda $(s + c)/n_j$ değerini çıktı olarak verin
:::

`ergodic` paketinin `Average` fonksiyonu algoritmayı izler.

```go file=examples/N10/ergodic/ergodic.go region=average
out := make([]float64, 0, len(checkpoints))
sum, comp := 0.0, 0.0
k := 0
for _, n := range checkpoints {
    for ; k < n; k++ {
        v := g(x)
        t := sum + v
        if math.Abs(sum) >= math.Abs(v) {
            comp += (sum - t) + v // the bits of v lost in t
        } else {
            comp += (v - t) + sum // the bits of sum lost in t
        }
        sum = t
        x = f(x)
    }
    out = append(out, (sum+comp)/float64(n))
}
return out
```

Test, kesin ikili gösterimi olmayan $0.1$ sabitidir. $10^7$ kopyanın düz toplamı $10^6$ değerini $1.61 \times 10^{-4}$ farkla kaçırır; telafili toplam ise $10^6$ değerini son bite kadar doğru verir.

::: check chk:erg-averages
1. $R_{1/4}$ dönmesi ve $\varphi(x) = \cos 2\pi x$ için her $n$ değerinde $A_n \varphi(0)$ ifadesini bulun.
2. $S$ altında $0.45$ noktasının yörüngesi boyunca $A_n \varphi(x)$ neden pozitif bir sayıya yakınsamak yerine $c/n$ gibi azalır?
3. $|\omega - 1| = 2 |\sin \pi k \alpha|$ eşitliğinden yola çıkarak @eq:erg-rotation-sum eşitliğindeki sınırı çıkarın.
:::
