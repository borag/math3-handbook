---
title: "Hesaplama"
source: content/N13-harmonic-analysis/11-restriction/09-hrs-computing.md
source_hash: "c85db81c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir toplamla genişletme operatörü

Birim çember üzerinde $\theta_j = \frac{2\pi j}{M}$ ile $\omega_j = (\cos\theta_j, \sin\theta_j)$ yazarız. $g$ pürüzsüzse $Eg(x)$ integrali, $\theta$'nın pürüzsüz periyodik bir fonksiyonunun integralidir. Böyle integraller için ağırlıkları eşit olan bir toplamın hatası küçüktür.

::: algorithm alg:hrs-extension (Çember üzerindeki bir fonksiyonun genişletilmesi)
Girdi: birim çember üzerinde bir $g$ fonksiyonu, bir $x \in \mathbb{R}^2$ noktası ve bir $M$ düğüm sayısı.

1. $s = 0$ koyun.
2. $j = 0, 1, \dots, M - 1$ için: $s$'ye $g(\omega_j) \, e^{2\pi i x \cdot \omega_j}$'yi ekleyin.
3. $Eg(x)$'in yaklaşık değeri $\frac{2\pi}{M} \, s$'dir.
:::

Kaç düğüm gerekir? İntegrali alınan fonksiyon, $\theta$'nın $e^{2\pi i |x| \cos\theta}$ fonksiyonunu içerir. Bunun Fourier katsayıları yalnızca $2\pi|x|$'in ötesindeki frekanslar için küçüktür. Demek ki $M$, $2\pi|x|$'ten büyük olmalıdır. $g = 1$ ve $|x| = 10$ için kesin değer $2\pi J_0(20\pi) = 0.4463$'tür ve $2\pi|x| \approx 62.8$'dir. $x = (10, 0)$'da $M = 60$ düğümlü toplamın hatası $2$'den büyüktür. $M = 100$ ile $x = (6, 8)$'deki hata $10^{-9}$'un altındadır.

```go file=examples/N13/restriction/extension.go region=extension
var s complex128
for j := range m {
    theta := 2 * math.Pi * float64(j) / float64(m)
    phase := 2 * math.Pi * (x[0]*math.Cos(theta) + x[1]*math.Sin(theta))
    s += g(theta) * cmplx.Rect(1, phase)
}
return complex(2*math.Pi/float64(m), 0) * s
```

Bu toplamla Kısım 11.3'ün iki testini çizebiliriz (@fig:hrs-extension).

::: figure fig:hrs-extension {fig=n13-hrs-extension width=0.95}
$|x_1|, |x_2| \le 6$ karesinde, @alg:hrs-extension algoritmasındaki gibi toplamlarla hesaplanan $|Eg(x)|$ modülü. Solda: $g = 1$. Halkalar her yönde $|x|^{-1/2}$ gibi azalır. Sağda: $|\theta| \le \frac14$ yayı üzerinde $g = 1$, başka yerde $0$. Kütlenin çoğu, yayın ortasının $(1, 0)$ yönü boyunca uzanan bir tüptedir.
:::

$\mathbb{R}^3$'teki bir küre için aynı toplam, küre üzerindeki düğümler ve ağırlıklarla işe yarar. Test bunu @ex:hrs-constant içindeki $\frac{2\sin(2\pi|x|)}{|x|}$ ile karşılaştırır.

## Sayarak dördüncü kuvvet

Frekansları $\mathbb{Z}^2$'de olan polinomlar için integral gerekmez. $P^2$'nin $b_m$ katsayılarını hesaplar ve @eq:hrs-energy eşitliğini kullanırız.

::: algorithm alg:hrs-energy (Toplamları sayarak $L^4$'teki norm)
Girdi: sonlu bir $\Lambda \subset \mathbb{Z}^2$ kümesi ve $k \in \Lambda$ için $c_k$ tam sayıları.

1. Anahtarları $\mathbb{Z}^2$'de olan ve her yeni anahtar için değeri $0$ olan boş bir $b$ tablosu yapın.
2. Bütün $(k, l) \in \Lambda \times \Lambda$ çiftleri için: $b_{k + l}$'ye $c_k c_l$'yi ekleyin.
3. $b_m^2$'nin bütün $m$ anahtarları üzerinden toplamı, $P = \sum c_k e^{2\pi i k \cdot x}$ için $\lVert P \rVert_4^4$'tür.
:::

```go file=examples/N13/restriction/energy.go region=energy
b := map[Point]int{}
for k, ck := range c {
    for l, cl := range c {
        b[Point{k.X + l.X, k.Y + l.Y}] += ck * cl
    }
}
sum := 0
for _, v := range b {
    sum += v * v
}
return sum
```

$N$ nokta için bu, $N^2$ adım alır ve hiç yuvarlama yoktur. $|k| = 5$ çemberi ve $c_k = 1$ için $396$ döndürür.

::: check chk:hrs-computing
1. @alg:hrs-extension, her $M$ için, neyi kesin olarak hesaplar: hangi ölçünün genişletme operatörünü?
2. $|Eg|$'nin $|x| \le 50$ diski üzerindeki bir resmi için $M$ en az ne kadar büyük olmalıdır?
3. @alg:hrs-energy, $c_k = 2$ olan tek bir $k$ noktası için ne döndürür?
:::
