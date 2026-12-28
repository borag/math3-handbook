---
title: "Rastgele öznitelikler"
source: content/C5-data-analysis/11-kernel-methods/07-krn-random-features.md
source_hash: "f552fe18"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kesin bir çekirdek yöntemi, $n = 10^5$ için $10^{10}$ elemanı olan $n \times n$ boyutlu Gram matrisini saklar. $D$ öznitelik üzerinde doğrusal bir yöntem yaklaşık $n D^2$ işleme ve $n D$ sayıya mal olur. Bu kısım, Gauss çekirdeği için $\langle z(x), z(y) \rangle \approx k(x, y)$ olan rastgele $z(x) \in \mathbb{R}^D$ öznitelikleri kurar ve hatayı sınırlar.

## Bochner teoremi

$\mathbb{R}^p$ üzerindeki bir çekirdek, Gauss çekirdeği gibi, bir $\kappa$ fonksiyonu için $k(x, y) = \kappa(x - y)$ ise kaydırma altında değişmezdir. Böyle çekirdekler kosinüslerin ortalamalarıdır.

::: proposition prop:krn-bochner (Bochner) {lean="none: Mathlib has the characteristic functions of measures, but not the theorem of Bochner that every continuous positive definite function is one"}
$\kappa \colon \mathbb{R}^p \to \mathbb{R}$, $\kappa(0) = 1$ olan sürekli bir çift fonksiyon olsun. O zaman $k(x, y) = \kappa(x - y)$, ancak ve ancak $w \sim P$ için $\kappa(\delta) = \mathbb{E} \cos \langle w, \delta \rangle$ olan, $\mathbb{R}^p$ üzerinde bir $P$ olasılık dağılımı varsa pozitif tanımlı bir çekirdektir.
:::

Bochner bu teoremi 1932'de ispatladı [@bochner1932]. $\sigma$ genişlikli Gauss çekirdeği için $P$, ortalaması 0 ve kovaryansı $\sigma^{-2} I$ olan normal dağılımdır. Bu durumu doğrudan ispatlarız. $w$'nin dağılımı buysa $\langle w, \delta \rangle$, beklenen değeri 0 ve varyansı $s^2 = \lVert \delta \rVert^2 / \sigma^2$ olan bir normal değişkendir, dolayısıyla $Z$ standart normal olmak üzere dağılımı $s Z$'nin dağılımıdır. Mertebesi çift sayı olan momentler $\mathbb{E} Z^{2m} = (2m)! / (2^m m!)$'dir ve kosinüsün serisi şunu verir:
$$ \mathbb{E} \cos(s Z) = \sum_{m \ge 0} \frac{(-1)^m s^{2m} \, \mathbb{E} Z^{2m}}{(2m)!} = \sum_{m \ge 0} \frac{(-s^2 / 2)^m}{m!} = e^{-s^2/2} = \exp\Big( -\frac{\lVert \delta \rVert^2}{2 \sigma^2} \Big) . $$ {#eq:krn-cos-normal}
Toplam ile beklenen değer yer değiştirebilir, çünkü terimlerin mutlak değerlerinin toplamı, beklenen değeri sonlu olan $\cosh(s Z)$'dir.

## Rastgele Fourier öznitelikleri

::: definition def:krn-random-features (Rastgele Fourier öznitelikleri)
$\sigma > 0$ ve $D \ge 1$ olsun. $w_1, \dots, w_D$'yi, $\mathbb{R}^p$ üzerinde ortalaması 0 ve kovaryansı $\sigma^{-2} I$ olan normal dağılımdan bağımsız olarak, $b_1, \dots, b_D$'yi ise $[0, 2\pi)$ üzerinde düzgün dağılımlı, birbirinden ve $w_j$'lerden bağımsız olarak çekin. $x \in \mathbb{R}^p$'nin **rastgele Fourier öznitelikleri** (random Fourier features) şunlardır:
$$ z(x) = \sqrt{2 / D} \, \big( \cos(\langle w_1, x \rangle + b_1), \dots, \cos(\langle w_D, x \rangle + b_D) \big) . $$
:::

::: lean def:krn-random-features
:::

::: theorem thm:krn-random-features (Sabit bir çift için rastgele öznitelikler) {lean="none: this library has only the average over the phase, not the mean over the frequencies and the tail bound"}
$k$, $\sigma$ genişlikli Gauss çekirdeği olsun ve $x, y \in \mathbb{R}^p$ sabit olsun. O zaman $\mathbb{E} \langle z(x), z(y) \rangle = k(x, y)$ olur ve her $\varepsilon > 0$ için şu geçerlidir:
$$ \mathbb{P}\big( |\langle z(x), z(y) \rangle - k(x, y)| \ge \varepsilon \big) \le 2 \exp(-D \varepsilon^2 / 8) . $$
:::

::: proof
$X_j = 2 \cos(\langle w_j, x \rangle + b_j) \cos(\langle w_j, y \rangle + b_j)$ ile $\langle z(x), z(y) \rangle = \frac1D \sum_j X_j$ yazın. $2 \cos u \cos v = \cos(u - v) + \cos(u + v)$ kuralından şu çıkar:
$$ X_j = \cos \langle w_j, x - y \rangle + \cos\big(\langle w_j, x + y \rangle + 2 b_j\big) . $$
Her sabit $c$ için, $[0, 2\pi)$ üzerinde düzgün dağılımlı $b$ üzerinden $\cos(c + 2 b)$'nin ortalaması 0'dır, çünkü integral iki tam periyodu kapsar. Demek ki ikinci terimin beklenen değeri 0'dır ve $\delta = x - y$ ile @eq:krn-cos-normal gereğince birincinin beklenen değeri $k(x, y)$'dir. $X_j$'ler bağımsızdır, beklenen değerleri $k(x, y)$'dir ve değerleri $[-2, 2]$ içindedir. $b - a = 4$ ile Hoeffding eşitsizliği (@thm:hoeffding), $2 \exp(-2 D \varepsilon^2 / 16)$ sınırını verir.
:::

Bir çift için sınır, en az $1 - \delta$ olasılıkla $\varepsilon$ hatasına ulaşmak için $D \ge 8 \ln(2/\delta) / \varepsilon^2$ ister. Verinin $n^2$ çiftinin tümü üzerinde birleşim sınırı $D \ge 8 \ln(2 n^2 / \delta) / \varepsilon^2$ ister; bu, yalnızca $\ln n$ ile büyür. Rahimi ve Recht, bir kümenin bütün çiftleri için aynı anda geçerli bir sınır ispatladı [@rahimi2007]. Çapı $\operatorname{diam} M$ olan kompakt bir $M \subset \mathbb{R}^p$ kümesi ve $\sigma_p^2 = \mathbb{E} \lVert w \rVert^2 = p / \sigma^2$ için şu geçerlidir:
$$ \mathbb{P}\Big( \sup_{x, y \in M} |\langle z(x), z(y) \rangle - k(x, y)| \ge \varepsilon \Big) \le 2^8 \Big( \frac{\sigma_p \operatorname{diam} M}{\varepsilon} \Big)^2 \exp\Big( -\frac{D \varepsilon^2}{4 (p + 2)} \Big) . $$
Bu sınırı ispatsız veriyoruz.

::: algorithm alg:krn-rff (Rastgele Fourier öznitelikleri)
Girdi: $\sigma$ genişliği, öznitelik sayısı $D$, bir tohum, $x_1, \dots, x_n$ noktaları.
1. $j = 1, \dots, D$ için: koordinatları standart sapması $1/\sigma$ olan bağımsız normal sayılar olan $w_j$'yi, sonra $[0, 2\pi)$ üzerinde düzgün dağılımlı $b_j$'yi çekin
2. her nokta için: $z(x_i) \leftarrow \sqrt{2/D} \, (\cos(\langle w_j, x_i \rangle + b_j))_{j = 1, \dots, D}$
3. $z(x_i)$ satırları üzerinde doğrusal bir yöntem çalıştırın
:::

```go file=examples/C5/kernel/rff.go region=krn-rff
for i, x := range X {
    Z[i] = make([]float64, D)
    for j, w := range f.W {
        Z[i][j] = c * math.Cos(Linear(w, x)+f.B[j])
    }
}
```

@fig:krn-features içindeki resim, $k(x, 0)$'ın kestirimini başlangıç noktasından geçen bir doğru boyunca, 1 genişliği ve üç öznitelik sayısı için çizer (tohum 20261225). Halkaların 300 noktasında, $300^2$ çiftin tümü üzerindeki en büyük hata $D = 10$ ile 0.916, $D = 100$ ile 0.327, $D = 1000$ ile 0.095 ve $D = 10\,000$ ile 0.034'tür. $D$'nin her on katına çıkışı, sınırın öngördüğü gibi, hatayı yaklaşık $\sqrt{10}$'a böler.

::: figure fig:krn-features {fig=c5-krn-features width=0.95}
$0 \le t \le 4$ olmak üzere $x = (t, 0)$'da 1 genişlikli $k(x, 0) = e^{-t^2/2}$ Gauss çekirdeği ve $\langle z(x), z(0) \rangle$ kestirimleri (tohum 20261225). 10 öznitelikle kestirim yaklaşık $-0.85$'e düşer. 100 öznitelikle eğrinin üstündedir ve ondan 0.07 ile 0.13 arası uzaktadır; 1000 öznitelikle ondan en çok 0.05 uzaktadır.
:::

@exr:krn-tumour-cv, rastgele öznitelikleri tümörler üzerinde kesin çekirdekle karşılaştırır. Bu cildin Bölüm 10'u, bir $G$ Gauss matrisiyle $x \mapsto G x$ rastgele izdüşümlerini inceler (@def:jll-random-projection). Yukarıdaki öznitelikler, ardından bir kaydırma ve bir kosinüs gelen böyle bir izdüşümdür. İki bölüm de bir çift için hatayı üstel bir kuyrukla sınırlar ve @thm:jll-lemma teoremindeki gibi çiftler üzerinde bir birleşim sınırı alır, dolayısıyla boyut $\ln n$ ile büyür.

::: check chk:krn-random-features
1. $b_j$ fazları neden rastgele olmalıdır? Bütün $b_j = 0$ iken $\mathbb{E} \langle z(x), z(y) \rangle$'yi bulun.
2. Bir çift için sınır, $\varepsilon = 0.05$ ve $\delta = 0.01$ ile kaç öznitelik ister?
3. $\langle z(x), z(x) \rangle$ ortalamada kaçtır ve 1'den farklı olabilir mi?
:::
