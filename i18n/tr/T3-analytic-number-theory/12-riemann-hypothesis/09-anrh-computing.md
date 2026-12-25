---
title: "Hesaplamak"
source: content/T3-analytic-number-theory/12-riemann-hypothesis/09-anrh-computing.md
source_hash: "bf5e4434"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümün programları `examples/T3/critical` paketindedir.

## Gram noktaları ve Turing sınırı

$\vartheta'(t)$, $\frac12 \log \frac{t}{2\pi}$'ye yakın olduğundan Newton yöntemi $g_n$'yi birkaç adımda bulur:

```go file=examples/T3/critical/gram.go region=gram
t := 2 * math.Pi * math.E * math.Max(math.E, float64(n+1))
for {
    slope := math.Log(t/(2*math.Pi)) / 2
    step := (zeta.Theta(t) - math.Pi*float64(n)) / slope
    t -= step
    if math.Abs(step) < 1e-11*t {
        return t
    }
}
```

@eq:anrh-turing-method üst sınırı için Simpson kuralı pürüzsüz kısmı integraller:

```go file=examples/T3/critical/turing.go region=turing
a, b := x[0], x[len(x)-1]
smooth := func(t float64) float64 { return 1 + zeta.Theta(t)/math.Pi }
area := 2 + math.Log(b)/5 + simpson(smooth, a, b, 200)
for _, u := range x[1:] {
    area -= b - u
}
return area / (b - a)
```

::: algorithm alg:anrh-hardy-z (İki yükseklik arasındaki sıfırlar)
**Girdi:** $0 < a < b$ yükseklikleri ve bir $h$ adımı.

1. $b$'ye kadar $t = a, a + h, a + 2h, \dots$ için $Z(t)$'yi hesaplayın.
2. İşaretleri zıt olan her $t, t'$ komşu çifti için:
   | Aralık istenen duyarlıktan kısa olana kadar aralığı yarıya bölün ve işaret değişimi olan yarıyı tutun.
3. Listenin her iki komşusu arasındaki işaretleri @eq:anzf-em-bound ile ispatlayın.

**Çıktı:** her biri ispatlanmış olan, kritik doğru üzerindeki sıfırların bir listesi. Liste eksik olabilir.
:::

## 1000'e kadar bütün sıfırlar

Program 1000'e kadar 649 sıfır bulur. Komşular arasındaki ve iki uçtaki noktaların işaretleri ispatlanmıştır, dolayısıyla doğrunun üzerinde en az 649 sıfır vardır. 1000'in üstündeki sıfırlarla, $N(1000)$ için $U$ sınırını hesaplarız:

| $x_m$ | 1005 | 1010 | 1020 | 1030 |
| --- | --- | --- | --- | --- |
| $U$ | 650.0475 | 649.8188 | 649.6546 | 649.5989 |

Birinci aralık fazla kısadır. $x_m = 1010$ ile $U < 650$'dir. @alg:anrh-turing gereğince tam olarak 649 sıfır için $0 < \gamma_\rho \le 1000$'dir. Bunların hepsi kritik doğru üzerindedir ve basittir. `go test ./T3/critical/ -args -long` komutu bu kontrolleri ve bölümün öbür tablolarının kontrollerini çalıştırır. 6 çekirdekli bir sunucuda 34 saniye sürdü.

İşaretler, Euler-Maclaurin formülünün hatası için bir sınırla birlikte gelir. Kayan noktalı sayıların yuvarlanması kestirilmiştir, ama ispatlanmamıştır.

## Aralıklar

$t$ yüksekliğinin yakınında sıfırların ortalama uzaklığı yaklaşık $\frac{2\pi}{\log(t/2\pi)}$'dir. Normalleştiririz:
$$ \delta_n = (\gamma_{n+1} - \gamma_n) \, \frac{1}{2\pi} \log \frac{\gamma_n}{2\pi} . $$ {#eq:anrh-spacing}
1000'e kadar olan 649 sıfır, $\delta_n$ için 648 değer verir. Bunların ortalaması 0.998'dir. En küçük değer $\gamma_n = 750.656$'da 0.236, en büyük değer $\gamma_n = 650.669$'da 2.201'dir. 648 değerden yalnızca 45'i $\frac12$'nin altındadır. Bağımsız rastgele noktalar için orada yaklaşık 255 tane beklenirdi. Sıfırlar birbirini itiyor gibi görünür (@fig:anrh-spacing).

::: figure fig:anrh-spacing {fig=t3-anrh-spacing width=0.9}
İlk 1000 sıfırın normalleştirilmiş $\delta_n$ aralıkları. Düz eğri: $\frac{32}{\pi^2} u^2 e^{-4u^2/\pi}$ yoğunluğu. Bu, rastgele Hermite matrislerinin özdeğerlerinin en yakın komşuları için Wigner formülüdür ve kesin yasanın iyi bir yaklaşımıdır. Kesikli eğri: bağımsız noktalar için $e^{-u}$.
:::

Düz eğri komşular içindir. @eq:anrh-pair-density yoğunluğu bütün sıfır çiftlerini sayar, dolayısıyla başka bir fonksiyondur.

İki sıfır birbirine çok daha yakın olabilir. Lehmer 1956'da $Z(t)$'nin $7005.06287$ ve $7005.10056$'da sıfırları olduğunu buldu [@lehmer1956]. Bunların arasında $|Z(t)|$, $0.00397$'nin altında kalır ve normalleştirilmiş aralık 0.0421'dir. Eğri biraz daha erken geri dönseydi, doğrunun üzerinde iki sıfır eksik olurdu.

::: check chk:anrh-computing
1. $x_m = 1005$ ispat için neden yeterli değildir?
2. Adımı 0.1 olan program Lehmer çiftini atlar. Turing yöntemi bunu nasıl gösterir?
:::
