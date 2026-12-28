---
title: "Dizilerin evrişimi"
source: content/C6-signal-processing/01-lti-systems/03-ltis-convolution.md
source_hash: "e4ea2c4d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kaydırın, çarpın, toplayın

::: definition def:ltis-convolution (Dizilerin evrişimi)
$x$ ve $h$, her $n \in \mathbb{Z}$ için $\sum_k \lvert x[k]\, h[n-k] \rvert < \infty$ olan sinyaller olsun. $x$ ve $h$ için **dizilerin evrişimi** (convolution of sequences) şu sinyaldir:
$$ (x * h)[n] = \sum_{k \in \mathbb{Z}} x[k]\, h[n-k] . $$ {#eq:ltis-convolution}
Koşul bir $n$ için bozulursa $x * h$ yoktur deriz.
:::

::: lean def:ltis-convolution
:::

$x \mapsto x * h$ biçimindeki bir sisteme [filtre]{.idx}, $h$'ye de onun darbe yanıtı denir. Bir filtre, toplamların yakınsadığı her sinyal uzayı üzerinde DZD'dir.

@fig:ltis-impulse içindeki resimde çıktı, $h$'nin kaydırılmış kopyalarının bir toplamıdır. Çıktı değerlerini teker teker de hesaplayabiliriz. $h$'yi tersten yazın, başlangıç noktasını $n$ zamanına koyun, girdiyle örnek örnek çarpın ve toplayın. Bir sonraki çıktı değeri için ters çevrilmiş yanıtı bir adım sağa kaydırın (@fig:ltis-convolution).

::: figure fig:ltis-convolution {fig=c6-ltis-convolution width=1}
Çarpımların bir toplamı olarak bir çıktı değeri. Üstte: $x$ girdisi. Ortada: $k$'nin fonksiyonu olarak ters çevrilmiş $h[n-k]$ yanıtı, solda $n = 2$, sağda $n = 5$ için. Altta: çıktı; $n$ zamanındaki değer işaretlenmiştir.
:::

## Kurallar

::: proposition prop:ltis-convolution-rules (Evrişimin kuralları) {lean="none: this library has only that the convolution is commutative and that the unit impulse does not change a signal, not Young's inequality and the other rules"}
$1 \le p \le \infty$, $g, h \in \ell^1$ ve $x \in \ell^p$ olsun.

(a) $h * x$ vardır, $\ell^p$'dedir ve $\lVert h * x \rVert_p \le \lVert h \rVert_1\, \lVert x \rVert_p$ olur (Young eşitsizliği).

(b) $h * x = x * h$ ve $\delta * x = x$'tir; $h * x$, $h$'ye göre ve $x$'e göre doğrusaldır.

(c) $S(h * x) = (Sh) * x = h * (Sx)$ ve $S^k x = (S^k\delta) * x$.

(d) $(g * h) * x = g * (h * x)$ ve $g * h \in \ell^1$.
:::

::: proof
(a) $\lvert x[n-k] \rvert$ örneği en çok $\lVert x \rVert_\infty \le \lVert x \rVert_p$'dir, dolayısıyla her $n$ için $\sum_k \lvert h[k]\, x[n-k] \rvert \le \lVert h \rVert_1 \lVert x \rVert_p$ olur ve $h * x$ vardır. Norm için $\sum_{\lvert k \rvert \le K} \lvert h[k] \rvert\, \lvert S^k x \rvert$ kısmi toplamlarına bakın; burada $\lvert S^k x \rvert$ büyüklüklerin sinyalidir. Her $S^k$ normu korur. Minkowski eşitsizliği gereğince kısmi toplamların normları en çok $\lVert h \rVert_1 \lVert x \rVert_p$'dir. Her $n$'de $K$ ile artarlar, dolayısıyla limit için de aynı sınır geçerlidir; bu, $p < \infty$ için monoton yakınsaklıktan, $p = \infty$ için ise doğrudan çıkar. Limit her $n$'de en az $\lvert h * x \rvert$'tir.

(b) Toplamda $j = n - k$ koyun. Öteki iddialar tanımdan çıkar.

(c) Üç sinyalin de $n$ zamanındaki değeri $\sum_k h[k]\, x[n-1-k]$'dir. Son formül, $h = \delta$ ile, $\lvert k \rvert$ kez uygulanarak çıkar.

(d) $p = 1$ ile (a) gereğince $g * h \in \ell^1$'dir. Her $n$ için iki taraf da, iki farklı sırayla toplanmış $\sum_{j, k} g[j]\, h[k]\, x[n-j-k]$ iki katlı toplamıdır. Büyüklüklerin toplamı en çok $\lVert g \rVert_1 \lVert h \rVert_1 \lVert x \rVert_\infty$'dur. Demek ki sayma ölçüsü için @thm:fub-fubini iki sıraya da izin verir.
:::

\(a) maddesi, toplamlarla yazılmış @prop:lsp-young-convolution önermesidir. (d) gereğince arka arkaya iki filtre, darbe yanıtı $g * h$ olan tek bir filtredir ve (b) gereğince sıraları önemli değildir.

::: pitfall pit:ltis-associativity (Birleşme özelliğini sağlamayan üç sinyal)
$\mathbf 1$ sabit $1$ sinyali, $d = \delta - S\delta$, $x[n] - x[n-1]$ farkının yanıtı ve $u$, $n \ge 0$ için $u[n] = 1$ ve $n < 0$ için $u[n] = 0$ olan [birim basamak]{.idx} olsun. O zaman $\mathbf 1 * d = \mathbf 1 - S \mathbf 1 = 0$'dır, dolayısıyla $(\mathbf 1 * d) * u = 0$ olur. Ama $d * u = u - Su = \delta$'dır, dolayısıyla $\mathbf 1 * (d * u) = \mathbf 1$ olur. Dört çarpımın hepsi vardır, çünkü her toplamda $0$'dan farklı en çok iki terim bulunur. Kural bozulur, çünkü iki katlı toplam mutlak yakınsamaz. $\mathbf 1 * u$ çarpımı ise hiç yoktur.
:::

## Nedensel, sonlu, sonsuz

Üç komşunun ortalaması, $n$ zamanında $x[n+1]$ örneğine ihtiyaç duyar. Kayıt gelirken bir makinenin elinde bu örnek henüz yoktur.

::: definition def:ltis-causal (Nedensel sistemler, sonlu ve sonsuz yanıtlar)
Bir $T$ sistemi, her $n$ için, bütün $k \le n$'lerde $x[k] = z[k]$ olduğunda $(Tx)[n] = (Tz)[n]$ koşulunu sağlıyorsa **nedensel sistem** (causal system) adını alır. Bir filtrenin $h$'si sonlu bir sinyalse filtrenin **sonlu darbe yanıtı** (finite impulse response, FIR) vardır, değilse **sonsuz darbe yanıtı** (infinite impulse response, IIR) vardır denir. Bir FIR filtrenin $h[k]$ sayıları onun [filtre katsayıları]{.idx}dır.
:::

::: lean def:ltis-causal
:::

Bir filtre, ancak ve ancak bütün $n < 0$'lar için $h[n] = 0$ ise nedenseldir. O zaman @eq:ltis-convolution içinde yalnızca $k \le n$ olanlar hesaba katılır. Tersine, $n < 0$ için $\delta$ ve $0$ sinyalleri bütün $k \le n$ zamanlarında çakışır, dolayısıyla nedensel bir sistem için $h[n] = 0$'dır. [Mertebe]{.idx}si $M$ olan nedensel bir FIR filtrenin $M + 1$ filtre katsayısı vardır: $h[0], \dots, h[M]$. Her FIR filtre, yeterince geciktirildiğinde nedensel olur: $\frac13(x[n] + x[n-1] + x[n-2])$, bir adım geç gelen üçlü ortalamadır.

::: example ex:ltis-polynomial (Polinomların çarpımı olarak sonlu bir filtre)
Sonlu $(h[0], \dots, h[M])$ sinyaline $H(t) = h[0] + h[1] t + \dots + h[M] t^M$ polinomunu verin. $X(t) H(t)$'de $t^n$'nin katsayısı $\sum_k x[k] h[n-k]$'dir. Demek ki sonlu sinyallerin evrişimi, polinomlarının çarpımı gibi yapılır. Örneğin $(1 + 2t + 3t^2)(1 + t) = 1 + 3t + 5t^2 + 3t^3$ eşitliği $(1, 2, 3) * (1, 1) = (1, 3, 5, 3)$ verir.

Nedensel $\frac14, \frac12, \frac14$ ağırlıkları $\frac14 + \frac12 t + \frac14 t^2 = \big(\frac{1 + t}{2}\big)^2$ verir. Demek ki bu yumuşatıcı, iki kez uygulanan iki komşu ortalamasıdır. Cebirin temel teoremi gereğince, mertebesi $M \ge 1$ olan her FIR filtre, iki katsayılı $M$ filtrenin bir zinciridir.
:::

## Bir filtreyi çalıştırmak

Özyinelememizin yanıtı sonsuzdur, ama her adım iki çarpmaya mal olur. Genel biçim, girdi üzerinde $b_0, \dots, b_M$ filtre katsayılarını, önceki çıktılar üzerinde $a_1, \dots, a_N$ katsayılarını kullanır.

::: algorithm alg:ltis-filter (Sonlu ya da özyinelemeli bir filtreyi çalıştırma)
Girdi: bir $x[0], \dots, x[K-1]$ sinyali, $b_0, \dots, b_M$ filtre katsayıları ve $a_1, \dots, a_N$ katsayıları (bir FIR filtre için $N = 0$).
1. $n = 0, 1, \dots, K - 1$ için:
2. | $0 \le k \le \min(M, n)$ olan $k$'ler üzerinden $y[n] = \sum_{k} b_k\, x[n-k]$ koyun
3. | $1 \le j \le \min(N, n)$ olan $j$'ler üzerinden $\sum_j a_j\, y[n-j]$ toplamını $y[n]$'ye ekleyin
4. $y[0], \dots, y[K-1]$ değerlerini döndürün
:::

`examples/C6/lti/` içindeki `Filter` fonksiyonu algoritmayı izler. `a[j-1]` elemanı $a_j$'yi tutar.

```go file=examples/C6/lti/lti.go region=filter
y := make([]float64, len(x))
for n := range x {
    for k := 0; k < len(b) && k <= n; k++ {
        y[n] += b[k] * x[n-k]
    }
    for j := 1; j <= len(a) && j <= n; j++ {
        y[n] += a[j-1] * y[n-j]
    }
}
return y
```

::: remark rem:ltis-many-solutions (Bir denklem, birçok çıktı)
$y$, bütün $n \in \mathbb{Z}$'ler için $y[n] = 0.9\,y[n-1] + 0.1\,x[n]$ denklemini çözüyorsa her $c$ sabiti için $y[n] + c \cdot 0.9^n$ de çözer. Bu terimler $n \to -\infty$ iken sınırsız büyür. Demek ki sınırlı bir $x$ için yalnız bir çözüm sınırlıdır, o da $h * x$'tir. Özyinelemenin çıktısı derken bunu kastederiz. Bir zamanda başlayan bir girdi için bu, durgun hâlden başlayan çözümdür.
:::

::: check chk:ltis-convolution
1. İkisi de $0$ zamanından başlayan $(1, 0, 2) * (1, 1, 1)$'i ters çevrilmiş yanıtla ve polinomlarla hesaplayın.
2. @eq:ltis-three içindeki üç yumuşatıcıdan hangileri nedenseldir? Hangileri FIR'dir?
:::
