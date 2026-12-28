---
title: "İzdüşürülmüş bir vektörün uzunluğu"
source: content/C5-data-analysis/10-random-projections/03-jll-norm.md
source_hash: "2385e8f8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^d$'de bir $x \ne 0$ vektörü ve Gauss türünde bir $f$ rastgele izdüşümü sabitleyin. Bu kısım, yalnızca $k$'ye bağlı olan $\lVert f(x) \rVert^2 / \lVert x \rVert^2$ oranının dağılımını bulur ve kuyruklarını sınırlar.

## Ki-kare dağılımı

$g_1, \dots, g_k$, $G$'nin satırları olsun. $Gx$'in $i$ numaralı elemanı $g_i^{\mathsf T} x = \sum_j x_j g_{ij}$'dir; bu, bağımsız standart normal değişkenlerin doğrusal bir fonksiyonudur. @thm:normal-affine gereğince bu eleman, beklenen değeri 0 ve varyansı $\sum_j x_j^2 = \lVert x \rVert^2$ olan bir normal değişkendir. Satırlar bağımsızdır, dolayısıyla $k$ eleman da bağımsızdır. Buradan şu çıkar:
$$ Q = \frac{\lVert Gx \rVert^2}{\lVert x \rVert^2} = \sum_{i=1}^k \Big( \frac{g_i^{\mathsf T} x}{\lVert x \rVert} \Big)^2 \sim \chi^2(k) , \qquad \frac{\lVert f(x) \rVert^2}{\lVert x \rVert^2} = \frac{Q}{k} . $$ {#eq:jll-chi}

@prop:sdist-chi-squared-mgf gereğince $Q$'nun beklenen değeri $k$, varyansı $2k$'dir, dolayısıyla $Q/k$'nin standart sapması $\sqrt{2/k}$'dir. Bölümün başındaki 2000 oran tek bir $G$ matrisini paylaşır, bu yüzden bağımsız değildir, ama her birinin dağılımı $Q/k$'nin dağılımıdır.

## Ki-kare ortalamasının kuyruğu

::: theorem thm:jll-chi-squared (Ki-kare ortalamasının kuyrukları) {lean="none: Mathlib has moment generating functions and Chernoff bounds, but not the chi-squared law or the moment generating function of the square of a normal variable"}
$Q \sim \chi^2(k)$ ve $0 < \varepsilon < 1$ olsun. O zaman
$$ P\big( Q \ge (1 + \varepsilon) k \big) \le e^{-k (\varepsilon^2/2 - \varepsilon^3/3)/2} , \qquad P\big( Q \le (1 - \varepsilon) k \big) \le e^{-k (\varepsilon^2/2 - \varepsilon^3/3)/2} , $$
ve dolayısıyla
$$ P\Big( \Big\lvert \frac{Q}{k} - 1 \Big\rvert \ge \varepsilon \Big) \le 2 e^{-k (\varepsilon^2/2 - \varepsilon^3/3)/2} . $$ {#eq:jll-chi-tail}
:::

::: proof
@prop:sdist-chi-squared-mgf gereğince $t < \frac12$ için $\operatorname{E} e^{tQ} = (1 - 2t)^{-k/2}$'dir.

Üst kuyruk için $0 < \lambda < \frac12$ olsun. Chernoff sınırı (@thm:chernoff-bound) şunu verir:
$$ P\big( Q \ge (1 + \varepsilon) k \big) \le e^{-\lambda (1 + \varepsilon) k} (1 - 2\lambda)^{-k/2} . $$
$\lambda = \varepsilon / (2(1 + \varepsilon))$ alın; o zaman $1 - 2\lambda = 1/(1 + \varepsilon)$ olur. Sınır şu hâle gelir:
$$ \big( e^{-\varepsilon} (1 + \varepsilon) \big)^{k/2} = \exp\Big( -\frac{k}{2} \big( \varepsilon - \ln(1 + \varepsilon) \big) \Big) . $$ {#eq:jll-chi-upper}
$h(\varepsilon) = \varepsilon - \varepsilon^2/2 + \varepsilon^3/3 - \ln(1 + \varepsilon)$ olsun. O zaman $h(0) = 0$'dır ve
$$ h'(\varepsilon) = 1 - \varepsilon + \varepsilon^2 - \frac{1}{1 + \varepsilon} = \frac{\varepsilon^3}{1 + \varepsilon} \ge 0 , $$
olduğundan $\varepsilon \ge 0$ için $h \ge 0$'dır. Yani $\varepsilon - \ln(1 + \varepsilon) \ge \varepsilon^2/2 - \varepsilon^3/3$'tür ve bu, birinci sınırı verir.

Alt kuyruk için $\lambda > 0$ olsun. $Q \le (1 - \varepsilon) k$ olayı, $e^{-\lambda Q} \ge e^{-\lambda (1 - \varepsilon) k}$ olayıdır. Markov eşitsizliği (@thm:markov-inequality) ve moment üreten fonksiyonun $t = -\lambda$ noktasındaki değeri şunu verir:
$$ P\big( Q \le (1 - \varepsilon) k \big) \le e^{\lambda (1 - \varepsilon) k} (1 + 2\lambda)^{-k/2} . $$
$\lambda = \varepsilon / (2(1 - \varepsilon))$ alın; o zaman $1 + 2\lambda = 1/(1 - \varepsilon)$ olur. Sınır $\exp\big( \frac{k}{2} (\varepsilon + \ln(1 - \varepsilon)) \big)$ hâline gelir. $h_2(\varepsilon) = -\varepsilon - \varepsilon^2/2 - \ln(1 - \varepsilon)$ olsun. O zaman $h_2(0) = 0$'dır ve $[0, 1)$ üzerinde $h_2'(\varepsilon) = -1 - \varepsilon + 1/(1 - \varepsilon) = \varepsilon^2/(1 - \varepsilon) \ge 0$'dır. Demek ki $\varepsilon + \ln(1 - \varepsilon) \le -\varepsilon^2/2 \le -(\varepsilon^2/2 - \varepsilon^3/3)$ olur ve bu, ikinci sınırı verir. Birleşim sınırı (@thm:union-bound) ikisini toplar.
:::

Kübik terim üst kuyruktan gelir. @eq:jll-chi-upper içindeki $\varepsilon - \ln(1 + \varepsilon)$ üssü, bu yöntemin verdiği en iyi üstür (@exr:jll-chi-best); $\varepsilon^2/2 - \varepsilon^3/3$ biçimini ise $k$ için çözmek daha kolaydır.

Teorem, @eq:jll-chi ile birlikte, sabit bir vektör için başarısızlığı sınırlar:
$$ P\Big( \big\lvert \lVert f(x) \rVert^2 - \lVert x \rVert^2 \big\rvert \ge \varepsilon \lVert x \rVert^2 \Big) \le 2 e^{-k (\varepsilon^2/2 - \varepsilon^3/3)/2} . $$ {#eq:jll-one-vector}

## Kesin kuyruğa karşı sınır

Çift sayı olan bir $k$ için $\chi^2(k)$'nin kuyruğu sonlu bir toplamdır: $P(Q > x) = e^{-x/2} \sum_{j < k/2} (x/2)^j / j!$. `ChiTail` fonksiyonu kesin iki taraflı kuyruğu bu yolla hesaplar ve @fig:jll-chi içindeki resim onu sınırla karşılaştırır.

::: figure fig:jll-chi {fig=c5-jll-chi width=1}
$\varepsilon = 0.25$ ve $\varepsilon = 0.5$ için, $Q \sim \chi^2(k)$ ve 2'den 400'e kadar çift sayı olan $k$'ler ile kesin $P(\lvert Q/k - 1 \rvert \ge \varepsilon)$ olasılığı (sürekli çizgi) ve @eq:jll-chi-tail sınırı (kesikli çizgi), logaritmik ölçekte. Her sınır kendi kesin kuyruğunun üstündedir.
:::

Tablo $P(\lvert Q/k - 1 \rvert \ge 0.5)$ kuyruğunu, kesin değeri ve sınırıyla verir.

| $k$ | kesin kuyruk | sınır @eq:jll-chi-tail |
| --- | --- | --- |
| 100 | $9.11 \cdot 10^{-4}$ | 0.0310 |
| 200 | $5.9 \cdot 10^{-6}$ | $4.8 \cdot 10^{-4}$ |

Sınır fazla büyüktür ve kesin kuyruğa oranı $k$ ile büyür, ama kesin hıza yakın bir hızla düşer.

## İşaret matrisleri

$R$, bağımsız rastgele işaretlerden oluşan bir $k \times d$ matris olsun. $R$'nin bir $r$ satırı için $(r^{\mathsf T} x)^2 = \sum_j x_j^2 + \sum_{j \ne l} r_j r_l x_j x_l$'dir ve çapraz terimlerin beklenen değeri 0'dır, dolayısıyla $\operatorname{E} \lVert Rx \rVert^2 = k \lVert x \rVert^2$ olur. D. Achlioptas, $(r^{\mathsf T} x)^2$'nin moment üreten fonksiyonunun en çok Gauss durumundaki kadar olduğunu ispatladı; bu, aynı üst kuyruğu verir [@achlioptas2003]. Alt kuyruk ayrı bir akıl yürütme gerektirir (@exr:jll-achlioptas, madde 3 ve 4).

::: proposition prop:jll-signs (İşaret matrisleri) {lean="none: Mathlib has sub-Gaussian sums, but not the bound on the moments of the squared norm of R x for sign entries by those of a chi-squared variable"}
$x_1, \dots, x_n \in \mathbb{R}^d$, $0 < \varepsilon < 1$ ve $\beta > 0$ olsun ve şu koşul sağlansın:
$$ k \ge \frac{(4 + 2\beta) \ln n}{\varepsilon^2/2 - \varepsilon^3/3} . $$
$R$, elemanları bağımsız olan bir $k \times d$ matris olsun. Ya her eleman rastgele bir işarettir ya da her eleman, $1$, $0$ ve $-1$ değerlerini $\frac16$, $\frac23$ ve $\frac16$ olasılıklarıyla alan bir değişkenin $\sqrt{3}$ katıdır. O zaman $x \mapsto Rx/\sqrt{k}$ dönüşümü, en az $1 - n^{-\beta}$ olasılıkla, her $i$ ve $j$ için @eq:jll-keep koşulunu sağlar.
:::

Seyrek elemanlar $\frac23$ olasılıkla sıfırdır, bu yüzden $Rx$ toplamaların üçte birine mal olur.

::: algorithm alg:jll-signs (İşaret izdüşümü)
1. her eleman için rastgele bir bit kullanarak, bağımsız işaretlerden oluşan bir $k \times d$ matris $R$ çekin
2. $i = 1, \dots, n$ için: $z_i \leftarrow R x_i / \sqrt{k}$
3. $z_1, \dots, z_n$ noktalarını döndürün
:::

`Signs` fonksiyonu üretecin her sayısından, her bit için bir tane olmak üzere 64 işaret alır.

```go file=examples/C5/sketch/sketch.go region=jll-signs
// Signs returns a k by d matrix of independent signs +1 and -1, row by row. Each call to the generator gives 64
// signs, from the highest bit down, and a set bit gives +1.
func Signs(r *cluster.Rng, k, d int) [][]float64 {
    S := make([][]float64, k)
    var w uint64
    left := 0
    for i := range S {
        S[i] = make([]float64, d)
        for j := range S[i] {
            if left == 0 {
                w, left = r.Next(), 64
            }
            left--
            if w>>uint(left)&1 == 1 {
                S[i][j] = 1
            } else {
                S[i][j] = -1
            }
        }
    }
    return S
}
```

@fig:jll-distortion içinde işaret matrisi Gauss matrisinden biraz daha iyi sonuç verdi. Her birinden bir çekiliş, hangi türün daha iyi olduğunu göstermez; @exr:jll-bitmaps-draws alıştırması çekilişleri yineler.

::: check chk:jll-norm
1. $k$ satırlı Gauss türünde bir rastgele izdüşüm için $\lVert f(x) \rVert^2$'nin beklenen değeri ve varyansı nedir?
2. @eq:jll-chi-tail sınırı $k = 10$ ve $\varepsilon = 0.5$ için neden hiçbir şey söylemez?
3. $R$, $k$ satırlı bir işaret matrisi ve $x = (1, 1, 0, \dots, 0)$ olsun. Bir $r$ satırı için $(r^{\mathsf T} x)^2$ hangi değerleri alabilir ve $\operatorname{E} \lVert Rx \rVert^2 / k$ kaçtır?
:::
