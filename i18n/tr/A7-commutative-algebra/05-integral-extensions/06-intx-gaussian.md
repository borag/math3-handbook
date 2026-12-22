---
title: "Gauss tam sayıları"
source: content/A7-commutative-algebra/05-integral-extensions/06-intx-gaussian.md
source_hash: "376b86e1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Z} \subseteq \mathbb{Z}[i]$ genişlemesi, @sec:intx-going-up ve @sec:intx-going-down kısımlarındaki teoremlerin modelidir. $i$, $x^2 + 1$'in bir kökü olduğundan tamdır ve $d = -1$ ile @prop:intx-quadratic gereğince $\mathbb{Z}[i]$, $\mathbb{Z}$'nin $\mathbb{Q}(i)$ içindeki tam kapanışıdır. A4, Gauss asallarını buldu (A4, @thm:ufd-gaussian-primes) ve @sec:lclz-fibres, $\mathbb{F}_p[x]/(x^2 + 1)$ lif halkalarını hesapladı. Bu kısım aynı verileri üstte bulunma ve karşılaştırılamazlık olarak okur ve $p$'nin üstündeki asalları katlılıklarıyla sayar.

## İdealler olarak lifler

$(0)$ üzerindeki lif bir tek $(0)$ noktasıdır. $\mathbb{Z}[i]$'nin sıfırdan farklı bir $\mathfrak{q}$ asalı bir $\alpha \ne 0$ içerir ve o zaman $N(\alpha) = \alpha\bar\alpha \ne 0$ tam sayısı $\mathfrak{q} \cap \mathbb{Z}$ içindedir. Demek ki $\mathfrak{q}$ bir $p$ asalının üstünde bulunur, $p$'yi içerir ve $\mathbb{F}_p \subseteq \mathbb{Z}[i]/\mathfrak{q}$'ya uygulanan @prop:intx-field gereğince maksimaldir. Bir $p$ asalının üstünde, $\mathbb{Z}[i]$'nin asalları $p$'yi içeren maksimal ideallerdir. Sıradaki önerme bunları idealler olarak yazar ve $p$'nin bunlara nasıl ayrıldığını söyler. $p$'nin üstündeki bir $\mathfrak{q}$ asalı için sayılar teorisi $f = \dim_{\mathbb{F}_p} \mathbb{Z}[i]/\mathfrak{q}$'ya *kalan sınıfı derecesi*, $\mathfrak{q}$'nun $(p)$'deki $e$ üssüne ise *dallanma indeksi* der.

::: proposition prop:intx-gaussian-fibres ($\mathbb{Z}[i]$'nin $p$'nin üstündeki asalları)
$p$, $\mathbb{Z}$'nin bir asalı olsun ve $\mathbb{Z}[i]$'nin $p$'nin üstündeki asallarının sayısı için $g$ yazın.

1. $p = 2$ için $2$'nin üstündeki biricik asal $\mathfrak{q} = (1 + i)$'dir ve $\mathbb{Z}[i]/\mathfrak{q} \cong \mathbb{F}_2$ olmak üzere $(2) = \mathfrak{q}^2$ olur. Demek ki $e = 2$, $f = 1$ ve $g = 1$ olur.
2. $p \equiv 3 \pmod 4$ için $p$'nin üstündeki biricik asal $(p)$'dir ve $\mathbb{Z}[i]/(p) \cong \mathbb{F}_{p^2}$ olur. Demek ki $e = 1$, $f = 2$ ve $g = 1$ olur.
3. $p \equiv 1 \pmod 4$ için $r^2 \equiv -1 \pmod p$ olan bir $r$ seçin. $p$'nin üstündeki asallar $\mathfrak{q}_1 = (p, i - r)$ ve $\mathfrak{q}_2 = (p, i + r)$'dir. Bunlar farklıdır, $(p) = \mathfrak{q}_1 \mathfrak{q}_2$ olur ve iki kalan sınıfı cismi de $\mathbb{F}_p$'dir. Demek ki $e = 1$, $f = 1$ ve $g = 2$ olur.

Her durumda $efg = 2 = [\mathbb{Q}(i) : \mathbb{Q}]$ olur.
:::

::: proof
A4, @prop:ufd-gaussian-mod-p gereğince, $i$, $x$'e gönderilmek üzere $\mathbb{Z}[i]/(p) \cong \mathbb{F}_p[x]/(x^2 + 1)$ olur. $p$'nin üstündeki asallar bu halkanın asallarına, yani $x^2 + 1$'in $\mathbb{F}_p$ üzerindeki monik indirgenemez çarpanlarına karşılık gelir. Bir $h$ çarpanı, kalan sınıfı cismi $\mathbb{F}_p[x]/(h)$ olan $(p, h(i))$ asalını verir.

$p = 2$ için $x^2 + 1 = (x - 1)^2$, dolayısıyla asal $(2, i - 1)$'dir. $(1 + i)^2 = 2i$ ve $i - 1 = i(1 + i)$ olduğundan bu ideal $(1 + i)$'dir ve $(1 + i)^2 = (2)$ olur. $p \equiv 3 \pmod 4$ için A4, @lem:ufd-minus-one-square gereğince $x^2 + 1$'in kökü yoktur, dolayısıyla indirgenemezdir ve bölüm halkası $p^2$ elemanlı bir cisimdir.

$p \equiv 1 \pmod 4$ için $r$ kökü A4, @lem:ufd-minus-one-square gereğince vardır ve $\mathbb{F}_p$ üzerinde $x^2 + 1 = (x - r)(x + r)$ olur. $p$ tek sayı ve $r \not\equiv 0$ olduğundan kökler farklıdır. $\mathfrak{q}_1 \mathfrak{q}_2$ çarpımını $p^2$, $p(i + r)$, $p(i - r)$ ve $(i - r)(i + r) = -(1 + r^2)$ üretir. $p$, $1 + r^2$'yi böldüğünden bunların her biri $p$'nin bir katıdır. Çarpım ayrıca $p(i + r) - p(i - r) = 2rp$'yi ve $p^2$'yi içerir. $2r$ ve $p$ aralarında asal olduğundan $u$ ve $v$ tam sayıları için $1 = 2ru + pv$, dolayısıyla $p = u \cdot 2rp + v \cdot p^2$, $\mathfrak{q}_1 \mathfrak{q}_2$'nin içindedir. Demek ki $\mathfrak{q}_1 \mathfrak{q}_2 = (p)$ olur.
:::

::: lean prop:intx-gaussian-fibres
:::

$p = 5$ için $r = 2$ alın. O zaman $5 = (2 - i)(2 + i)$ ve $i - 2 = -(2 - i)$ olduğundan $\mathfrak{q}_1 = (5, i - 2) = (2 - i)$ olur. Aynı şekilde $\mathfrak{q}_2 = (5, i + 2) = (2 + i)$ olur. A4, $5 = (2 + i)(2 - i)$'yi elemanların bir çarpımı olarak yazdı. Burada aynı çarpım $(5) = \mathfrak{q}_1 \mathfrak{q}_2$, yani ideallerin bir çarpımıdır ve Bölüm 10 bunu, ideallerin çarpanlara ayrıldığı ama elemanların ayrılmadığı halkalara genişletir.

$efg = 2$ sayımının bir nedeni vardır. $1$ ve $i$, $\mathbb{Z}[i]$'nin bir $\mathbb{Z}$-tabanını oluşturduğundan $\mathbb{Z}[i]/(p)$ halkasının $\mathbb{F}_p$-boyutu 2'dir. Parçalanan durumda Çin kalan teoremi (A4, @thm:rcrt-crt), boyutu $1 + 1$ olan $\mathbb{Z}[i]/(p) \cong \mathbb{Z}[i]/\mathfrak{q}_1 \times \mathbb{Z}[i]/\mathfrak{q}_2$'yi verir. Dallanan durumda $\mathfrak{q}^2 \subset \mathfrak{q} \subset \mathbb{Z}[i]$ zincirinin, her birinin boyutu $1$ olan iki adımı vardır.

## Spec Z üzerinde Gauss tam sayılarının Spec'i

@fig:intx-gaussian, $\operatorname{Spec}\mathbb{Z}[i]$'yi $\operatorname{Spec}\mathbb{Z}$ doğrusu üzerinde bir eğri olarak, Mumford'un tarzında çizer. Son iki kısmın her parçası onda görülür. Yalnızca $(0)$ jenerik noktaları çizilmemiştir.

- Üstte bulunma (@thm:intx-lying-over): $\operatorname{Spec}\mathbb{Z}$'nin her noktasının üstünde bir nokta vardır, dolayısıyla dönüşüm örtendir.
- Karşılaştırılamazlık (@prop:intx-incomparability): $p$'nin üstündeki noktalar maksimaldir ve bunların hiçbir ikisi iç içe değildir.
- Yukarı çıkma ve aşağı inme: $(0) \subset (p)$ zinciri, $p$'nin üstündeki her $\mathfrak{q}$ için $(0) \subset \mathfrak{q}$'ya yükseltilir. $\mathbb{Z}$ tam kapalı olduğundan aşağı inme @thm:intx-going-down gereğince geçerlidir.
- Boyut (@cor:intx-dimension): $\dim \mathbb{Z}[i] = \dim \mathbb{Z} = 1$.

Bir $p \equiv 1 \pmod 4$ asalının üstünde eğrinin iki ayrı noktası vardır. İki yaprak $2$'nin üstünde buluşur; orada $\mathbb{F}_2[x]/((x + 1)^2)$ lif halkasının bir nilpotent elemanı vardır. Bir $p \equiv 3 \pmod 4$ asalının üstünde bir tek noktadan geçerler. Onun kalan sınıfı cisminin $p^2$ elemanı vardır, dolayısıyla $\mathbb{F}_p$ üzerindeki derecesi $2$'dir. $(0)$ jenerik noktası $\operatorname{Spec}\mathbb{Z}$'nin jenerik noktasının üstünde bulunur ve kalan sınıfı cismi, $\mathbb{Q}$ üzerindeki derecesi 2 olan $\mathbb{Q}(i)$'dir.

::: figure fig:intx-gaussian {fig=a7-intx-gaussian width=0.95}
$\operatorname{Spec}\mathbb{Z}$ üzerinde iki katlı bir örtü olarak $\operatorname{Spec}\mathbb{Z}[i]$. İki yaprak, $(2) = (1 + i)^2$ olan $2$'nin üstünde birbirine değer. $3$, $7$ ve $11$'in üstünde, kalan sınıfı cismi $\mathbb{F}_{p^2}$ olan büyük bir tek noktadan geçerler. $5$ ve $13$'ün üstünde iki nokta taşırlar: $(2 \pm i)$ ve $(3 \pm 2i)$. İşaretlenmiş asalların arasında eğrilerin bir anlamı yoktur.
:::

Aşağıdaki program lifi, ispattaki gibi, $x^2 + 1$'in $p$ modülündeki köklerinden okur. Her biri $(p, i - r)$ asalını adlandıran $r$ köklerini $e$, $f$ ve $g$ ile birlikte döndürür. Testler onu $30$'dan küçük bütün asallar üzerinde çalıştırır ve $2$'nin dallanan, $3$'ün atıl ve $5$'in $2$ ve $3$ kökleriyle parçalanan olduğunu kontrol eder.

::: algorithm alg:intx-fibre ($\mathbb{Z}[i]$'nin $p$'nin üstündeki asalları)
Girdi: bir $p$ asalı. Çıktı: parçalanan, atıl ya da dallanan yanıtı, $x^2 + 1$'in $p$ modülündeki $r$ kökleri ve $e$, $f$ ve $g$.

```go file=examples/A7/integral/integral.go region=fibre
pts := rings.Fibre(0, 1, p) // the roots of x^2 + 1 in F_p, or one point with Root -1 when there is none
switch {
case pts[0].Root < 0:
    return Over{Kind: "inert", E: 1, F: 2, G: 1} // the fibre ring F_p[x]/(x^2 + 1) is a field of p^2 elements
case pts[0].Double:
    r := pts[0].Root // x^2 + 1 = (x - r)^2: (p) = (p, i - r)^2
    return Over{Kind: "ramified", Roots: []int{r}, E: 2, F: 1, G: 1}
default:
    r, s := pts[0].Root, pts[1].Root // (p) = (p, i - r)(p, i - s), two primes with residue field F_p
    return Over{Kind: "split", Roots: []int{r, s}, E: 1, F: 1, G: 2}
}
```
:::

::: check chk:intx-gaussian
1. $\mathbb{Z}[i]$'nin $13$'ün üstündeki iki asalını $(13, i - r)$ olarak yazın ve $a + bi$ üreteçlerini bulun.
2. $(3)$'ün $\mathbb{Z}[i]$'nin iki has idealinin bir çarpımı olmadığını gösterin.
3. $\mathbb{Z}[\sqrt{-5}]$ içinde, $x^2 + 5$'in $p$ modülündeki çarpanlara ayrılışından, $7$'nin ve $11$'in üstünde $g$ ve $f$'yi bulun.
:::
