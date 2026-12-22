---
title: "Bir tipi hesaplamak"
source: content/N9-partial-differential-equations/01-examples-classification/08-pcl-computing.md
source_hash: "1b8a0ac8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

`examples/N9/classify` paketi, bir denklemin bir noktadaki tipini ve Hadamard'ın problemindeki hataların büyümesini bulur.

::: algorithm alg:pcl-type (Özdeğerlerden tip)
Girdi: sembolün bir noktadaki $M = (a_{ij})$ simetrik matrisi ve bir $\varepsilon > 0$ toleransı. Çıktı: $n_+$, $n_-$, $n_0$ sayıları ve tip.

1. $M$'nin $\lambda_1, \dots, \lambda_n$ özdeğerlerini Jacobi dönmeleriyle hesaplayın.
2. $m = \max_i |\lambda_i|$ olsun. $m = 0$ ise “mertebesi 2 değil” döndürün.
3. $|\lambda_i| \le \varepsilon m$ ise $\lambda_i$'yi sıfır sayın ve ötekilerin işaretlerini sayın.
4. @def:pcl-types-n tanımındaki tipi, sayılar hiçbir tipe uymuyorsa “hiçbiri” döndürün.
:::

Bir Jacobi dönmesi, köşegenin dışındaki bir elemanı $0$ yapar. Bütün ikililer üzerinden birkaç taramadan sonra matris, yuvarlama farkıyla köşegendir. Tolerans olmasa yuvarlama, parabolik bir matrisin tipini değiştirebilirdi. `classify` fonksiyonu 4. adımı yapar.

```go file=examples/N9/classify/classify.go region=type
// classify returns the type for the numbers of positive, negative and
// zero eigenvalues.
func classify(pos, neg, zero int) string {
    n := pos + neg + zero
    switch {
    case zero == n:
        return "not of order 2"
    case pos == n || neg == n:
        return "elliptic"
    case zero == 0 && (pos == 1 || neg == 1):
        return "hyperbolic"
    case zero == 1 && (pos == n-1 || neg == n-1):
        return "parabolic"
    }
    return "none"
}
```

Sonraki tablo, programın $\varepsilon = 10^{-12}$ ile verdiği sonuçları gösteriyor. Son satır, @exr:pcl-mach alıştırmasındaki, Mach sayısı $M$ olan bir gazın durağan akışıdır.

| Denklem | Özdeğerler | Tip |
| --- | --- | --- |
| $u_{xx} + 4u_{xy} + u_{yy} = 0$ | $3$, $-1$ | hiperbolik |
| $u_{xx} - 2u_{xy} + u_{yy} = u_x$ | $2$, $0$ | parabolik |
| $y u_{xx} + u_{yy} = 0$, $y = -0.25$'te | $1$, $-0.25$ | hiperbolik |
| $2(u_{xy} + u_{yz} + u_{zx}) = 0$ | $2$, $-1$, $-1$ | hiperbolik |
| $(1 - M^2) u_{xx} + u_{yy} = 0$, $M = 0.8$'de | $1$, $0.36$ | eliptik |

Paketin bir testi @prop:pcl-sylvester önermesini kontrol eder: $100$ rastgele $M$ ve $J$ ikilisi için $M$ ile $J M J^{\mathsf T}$'nin tiplerini karşılaştırır.

## Bir hatanın büyümesi

::: algorithm alg:pcl-hadamard (Hadamard'ın problemindeki büyüme çarpanı)
Girdi: bir $n \ge 1$ frekansı ve bir $y > 0$ yüksekliği. Çıktı: $G = \sinh(ny)/n$ büyüme çarpanının 10 tabanında logaritması.

1. Büyük $ny$ için taşma yapmayan $\log G = ny + \log \frac{1 - e^{-2ny}}{2n}$ değerini hesaplayın.
2. $\log G / \log 10$ değerini döndürün.
:::

```go file=examples/N9/classify/classify.go region=growth
// Growth returns the decimal logarithm of sinh(ny)/n for n >= 1, y > 0.
func Growth(n, y float64) float64 {
    return (n*y + math.Log(-math.Expm1(-2*n*y)/(2*n))) / math.Ln10
}
```

$u_y(x, 0)$ verisindeki bir $\varepsilon \sin nx$ hatası, $y$ yüksekliğinde çözümde $\varepsilon G \sin nx$ hatasını verir. $y = 1$ için program $n = 10$'da $G = 1.1 \cdot 10^3$, $n = 100$'de $G = 1.3 \cdot 10^{41}$ verir. Hadamard'ın verilerinin $e^{-10}$ çarpanıyla ikinci sayı $6.1 \cdot 10^{36}$ olur.

$x$'te adımı $h$ olan bir ızgara, frekansı $\pi/h$'ye kadar olan sinüsleri taşıyabilir. $h = 0.1$ için en büyük $n$, $31$'dir ve $y = 1$'de $G = 4.7 \cdot 10^{11}$'dir. $h = 0.01$ için $314$'tür ve $G = 3.7 \cdot 10^{133}$'tür. Çift duyarlıkta bağıl hata $10^{-16}$'dır. Demek ki daha ince ızgara daha kötü bir sonuç verir.

::: pitfall pit:pcl-grid (Pürüzsüz bir resim hiçbir şey ispatlamaz)
Kaba bir ızgarada Hadamard'ın probleminin hesaplanan çözümü pürüzsüz ve doğru görünebilir, çünkü ızgara yüksek frekansları taşımaz. Önce denklemin tipini bulun ve verilerin ona uyduğunu kontrol edin. Adımı yarıya indirin ve karşılaştırın.
:::

::: check chk:pcl-computing
1. @alg:pcl-type neden $|\lambda_i|$'yi $\varepsilon$ ile değil de $\varepsilon m$ ile karşılaştırır?
2. $y = 0.1$ ve $n = 100$ için $G$'yi program kullanmadan tahmin edin.
3. $M$ ile $J M J^{\mathsf T}$'nin özdeğerleri eşit olmak zorunda mıdır?
:::
