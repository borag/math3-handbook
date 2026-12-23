---
title: "İndeksi ve kesim noktalarını hesaplamak"
source: content/G8-riemannian-geometry/07-second-variation/09-svar-computing.md
source_hash: "b4d1163a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İndeks formunun matrisi

$I$'yı kısa parçalar üzerinde doğrusal olan alanlara kısıtlıyor ve orada negatif yönlerini sayıyoruz.

::: algorithm alg:svar-index (Bir jeodeziğin indeksi)
Girdi: $R_\gamma$'nın paralel ve ortonormal bir çatıdaki $r(t)$ matris fonksiyonu, bir $L$ uzunluğu ve bir $N$ parça sayısı.

1. $h = L/N$ olsun. Alanlar, her $[ih, (i+1)h]$ parçası üzerinde doğrusal olan ve $0$'da ve $L$'de $0$ olan sürekli alanlardır. $(N - 1)(n - 1)$ koordinatları vardır; bunlar içerideki düğümlerdeki değerlerdir.
2. $I$'nın bu koordinatlardaki matrisini hesaplayın. $\langle V', W' \rangle$ terimi her parça üzerinde sabittir. $\langle rV, W \rangle$'nin integralini $3$ noktalı Gauss kuralıyla alın.
3. Köşegenin altındaki elemanları yok edin. Negatif pivotların sayısını döndürün. Sylvester yasası gereğince bu, negatif özdeğerlerin sayısıdır. Bir pivot neredeyse $0$ ise bunu bildirin.
:::

```go file=examples/G8/variation/variation.go region=index

// Index returns the number of negative eigenvalues of the matrix of I on the normal fields that vanish at 0 and at
// length and are linear on each of n equal pieces, in a parallel orthonormal frame. There r(t) is the matrix of R_c.
// The integrals over a piece use the 3 points of Gauss. If a pivot is almost 0, the second value is false.
func Index(r func(t float64) [][]float64, length float64, n int) (int, bool) {
    h, m := length/float64(n), len(r(0))
    a := make([][]float64, (n-1)*m)
    for i := range a {
        a[i] = make([]float64, len(a))
    }
    add := func(p, q, b, c int, v float64) { // the nodes 0 and n carry no field
        if p > 0 && q > 0 && p < n && q < n {
            a[(p-1)*m+b][(q-1)*m+c] += v
        }
    }
    for i := range n {
        for b := range m {
            add(i, i, b, b, 1/h)
            add(i+1, i+1, b, b, 1/h)
            add(i, i+1, b, b, -1/h)
            add(i+1, i, b, b, -1/h)
        }
        for g, x := range []float64{0.5 - math.Sqrt(0.15), 0.5, 0.5 + math.Sqrt(0.15)} {
            w, R, f := h*[]float64{5, 8, 5}[g]/18, r((float64(i)+x)*h), []float64{1 - x, x}
            for k := range 4 {
                for b := range m {
                    for c := range m {
                        add(i+k/2, i+k%2, b, c, -w*f[k/2]*f[k%2]*R[b][c])
                    }
                }
            }
        }
    }
    return negative(a, 2*m, 1e-9/h)
}
```

*Sayı neyi ispatlar?* Parçalar üzerinde doğrusal olan alanlar $\mathcal{V}$'nin bir alt uzayıdır. Demek ki integraller tam olarak hesaplandığında negatif özdeğerlerin sayısı, her $N$ için indeksin bir alt sınırıdır. $r$ sabitse Gauss kuralı tam sonucu verir ve yalnızca yuvarlama kalır. Genel olarak integrallerin bir hatası vardır ve sayı bir kanıttır. Sınır fazla küçük olabilir.

$S^3$ üzerinde $N = 200$ ile program $3$, $4$, $7$ ve $10$ uzunlukları için, @ex:svar-sphere-index içindeki gibi, $0$, $2$, $4$ ve $6$ bulur. İlk negatif özdeğer $\pi + 3.23 \cdot 10^{-5}$ uzunluğunda ortaya çıkar. $r$'nin sabit ve $\operatorname{diag}(4, 1, 1)$'e eşit olduğu $\mathbb{C}P^2$ için $1.5, 2, 3, 4, 5$ uzunluklarında $0, 1, 1, 4, 5$ bulur (@exr:svar-cpn-index).

## Bir jeodezik yelpazesinden kesim noktaları

@def:svar-cut-point gereğince $\gamma_\xi$'nin kesim noktasından sonraki noktaları, tam olarak $p$'den daha kısa bir jeodeziği olan noktalardır. Bir yüzey üzerinde böyle bir jeodezik arayabiliriz. Bir *yelpaze*, birçok $\beta$ yönü ve $s$ zamanı için $\exp_p(s \, u(\beta))$ noktalarının bir tablosudur; burada $u(\beta)$, açısı $\beta$ olan birim vektördür.

::: algorithm alg:svar-cut (Bir yüzey üzerinde kesim noktası)
Girdi: $F(\beta, s) = \exp_p(s \, u(\beta))$ fonksiyonu, zaman adımı $h$ olan yelpazesi ve bir $\alpha$ yönü.

1. Bir $t = mh$ anı için $q = F(\alpha, t)$'ye daha kısa bir jeodezik arayın. Yelpazenin, $q$'ya komşularından daha yakın olan ve $2h$'den uzak olmayan her noktasında, $F(\beta, s) = q$ için Newton yöntemini başlatın. Doğrusal denklemleri en küçük karelerle çözülür. $s < t$ olan ve $\beta$'sı $\alpha$'ya yakın olmayan bir çözümü kabul edin.
2. Böyle bir çözümün bulunduğu ilk $m$'yi bulmak için $m$ üzerinde ikiye bölme yapın. Bu, kesim noktasından biraz sonradır.
3. Bu çözümden, $\beta$ ve $c$ bilinmeyenlerindeki $F(\alpha, c) = F(\beta, c)$ için Newton yöntemini başlatın. $c$'yi ve $\beta$'yı döndürün.
:::

`examples/G8/variation/cut.go` içindeki `Fan.Cut` yöntemi bu adımları yapar. Sonuç bir kanıttır, ispat değildir. Yelpaze fazla kabaysa program daha kısa bir jeodeziği kaçırabilir ve o zaman $c$ fazla büyük olur. Yalnızca iki farklı en kısa jeodeziği olan kesim noktalarını bulur.

$\mathbb{R}^2/\mathbb{Z}^2$ simidi üzerinde, $72$ yön ve en çok $0.75$ olan $30$ zamanla, $144$ yöndeki kesim uzaklıkları $\frac{1}{2 \max(|\xi_1|, |\xi_2|)}$ ile en çok $3 \cdot 10^{-16}$ hatayla uyuşur.

## Bir elipsoidin bir noktasının kesim noktaları kümesi

Yarı eksenleri $1$, $1.2$, $1.5$ olan elipsoidi ve @sec:jac-computing kısmındaki $p = (0.7821, 0.5127, 0.6804)$ noktasını alıyoruz. Bir yön, teğet düzlemdeki açısıyla verilir: $0$ yataydır ve doğuyu gösterir, $\frac{\pi}{2}$ yukarıyı gösterir. Yelpazenin $90$ yönü ve en çok $4.2$ olan $60$ zamanı vardır ve jeodezikler $0.05$ uzunluğunda adımlarla hesaplanır. Eşit açılı $20$ yön için kesim uzaklıkları $2.93808$ ile $3.62195$ arasındadır (@fig:svar-cut-ellipsoid). Her biri ilk eşlenik noktaya uzaklıktan küçüktür; fark en az $0.0128$'dir. $1$ yönü için program $3.1524465$ verir ve yarı büyüklükteki adımla sonuç $3 \cdot 10^{-7}$'den az değişir.

::: figure fig:svar-cut-ellipsoid {fig=g8-svar-cut-ellipsoid width=1.0}
(a) Karşı taraftan bakıldığında, dört sivri noktasıyla eşlenik noktalar kümesinin içinde $p$'nin kesim noktaları kümesi (kalın) ve aynı kesim noktasına aynı uzunlukta iki jeodezik. (b) Yönün fonksiyonları olarak kesim uzaklığı ve ilk eşlenik noktaya uzaklık. $1.7209$ ve $4.8625$ yönlerinde birbirine değerler.
:::

Hesaplanan noktalar bir yay oluşturur. Bir kesim noktasına giden iki jeodeziğin $\alpha$ ve $\beta$ yönleri için $2\pi$ modülüne göre $\alpha + \beta = 3.4419$'dur, dolayısıyla açısı $1.7209$ olan doğruya göre simetriktirler. $\alpha = 1.7209$ için ve zıt yön için ikisi tek bir jeodezik olur ve kesim noktası, $2.92666$ ve $3.45612$ uzaklıklarında, ilk eşlenik noktadır. Bunlar yayın iki ucudur. Itoh ve Kiyohara, farklı üç ekseni olan bir elipsoit üzerinde, göbek noktası olmayan bir noktanın kesim noktaları kümesinin, karşıdaki $-p$ noktasından geçen eğrilik çizgisinin bir yayı olduğunu ispatladı [@itohkiyohara2004]. Bu, @thm:svar-cut-domain ile uyuşur: bir yayı çıkarılmış küre açık bir disktir.

::: check chk:svar-computing
1. $S^2$ üzerinde, $[0, L]$'de $N = 2$ parçası olan tek bir parçalı doğrusal alan kullanın. Hangi $L$ için bu, indeksin en az $1$ olduğunu gösterir?
2. @alg:svar-cut yuvarlak küre üzerinde neden başarısız olur?
3. Algoritma yelpazeyi yalnızca Newton yöntemini başlatmak için kullanır. Yelpazenin $4$ yönü varsa ne ters gider?
:::
