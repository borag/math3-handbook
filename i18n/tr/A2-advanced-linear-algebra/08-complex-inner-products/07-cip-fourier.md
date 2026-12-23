---
title: Fourier toplamları ve ayrık Fourier dönüşümü
source: content/A2-advanced-linear-algebra/08-complex-inner-products/07-cip-fourier.md
source_hash: "efcb386b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@ex:cip-functions örneğinde gördüğümüz gibi $e_k(x) = e^{ikx}$ fonksiyonları @eq:cip-integral iç çarpımına göre ortonormaldir. Bir fonksiyonun bu fonksiyonlar boyunca koordinatları, onun Fourier katsayılarıdır. $N$ noktada örnek aldığımızda $e_k$ fonksiyonları, @fig:cip-opening içindeki resimde görülen $\mathbb{C}^N$ Fourier tabanına dönüşür ve koordinatlar ayrık Fourier dönüşümü olur.

## Fourier katsayıları ve Fourier toplamları

$f$, @eq:cip-integral integralinin anlamlı olduğu, $[0, 2\pi]$ üzerinde tanımlı bir fonksiyon olsun. Bunun [[fourier-coefficient|Fourier katsayıları]] şu iç çarpımlardır:
$$ c_k = \langle e_k, f \rangle = \frac{1}{2\pi}\int_0^{2\pi} e^{-ikx}f(x)\,dx \qquad (k \in \mathbb{Z}) . $$ {#eq:cip-fourier-coefficient}
$e_k$ fonksiyonunun eşleniği $e^{-ikx}$ olduğu için üsteki eksi işareti birinci yuvadan gelir. $N$. mertebeden [Fourier toplamı]{.idx} şudur:
$$ S_Nf = \sum_{k=-N}^{N} c_k\,e_k . $$
@eq:cip-projection gereğince $S_Nf$, $f$'nin $e_{-N}, \dots, e_N$ fonksiyonlarının gerdiği alt uzay üzerindeki ortogonal izdüşümüdür. Yani derecesi en çok $N$ olan bütün trigonometrik polinomlar arasında, @eq:cip-integral uzunluğuna göre $f$'ye en yakın olan $S_Nf$'dir.

::: example ex:cip-sawtooth (Testere dişi)
$0 < x < 2\pi$ için $f(x) = (\pi - x)/2$ olsun. Periyodik bir fonksiyon olarak okunduğunda $f$, $2\pi$'nin her katında $\pi$ kadar sıçrayan bir testere dişidir. O zaman $c_0 = 0$ olur ve $k \neq 0$ için kısmi integrasyon şunu verir:
$$ c_k = -\frac{1}{4\pi}\int_0^{2\pi} x\,e^{-ikx}\,dx = -\frac{i}{2k} . $$
$k$ ve $-k$ terimleri birleşip bir sinüs oluşturur: $c_ke^{ikx} + c_{-k}e^{-ikx} = -\frac{i}{2k}(e^{ikx} - e^{-ikx}) = \frac{\sin kx}{k}$. Dolayısıyla
$$ S_Nf(x) = \sin x + \frac{\sin 2x}{2} + \dots + \frac{\sin Nx}{N} . $$
:::

@fig:cip-fourier-sums içindeki resim $S_1f$, $S_3f$ ve $S_{10}f$ toplamlarını çizer. $N$ büyüdükçe toplamlar $f$'ye yaklaşır ve sıçramaların arasında $f$'ye yakınsar. Her sıçramanın yakınında, her $N$ için toplamlar $f$'yi sıçramanın yaklaşık $\%9$'u kadar aşar. Buna [Gibbs olgusu]{.idx} denir. Aşımın olduğu bölge daralır, bu yüzden bu bölgenin $|f - S_Nf|^2$ integralindeki payı 0'a yakınsar.

::: figure fig:cip-fourier-sums {fig=a2-cip-fourier-sums width=0.95}
$[0, 2\pi]$ üzerinde $f(x) = (\pi - x)/2$ testere dişinin (gri) $S_1f$, $S_3f$ ve $S_{10}f$ Fourier toplamları (renkli). Her toplam, $f$'nin, derecesi bu toplamın derecesini aşmayan trigonometrik polinomlar üzerindeki ortogonal izdüşümüdür. $0$ ve $2\pi$ noktalarındaki sıçramaların yakınında toplamlar $f$'yi aşar.
:::

Testere dişi sürekli değildir ama @eq:cip-integral onun için yine de anlamlıdır. @eq:cip-projection ve @prop:cip-bessel ispatları tanımın 3. maddesini kullanmaz, bu yüzden burada da geçerlidir.

## Fourier katsayıları için Bessel eşitsizliği

Her $N$ için $e_{-N}, \dots, e_N$ listesi ortonormaldir, bu yüzden @prop:cip-bessel şunu verir:
$$ \sum_{k=-N}^{N} |c_k|^2 \le \lVert f \rVert^2 = \frac{1}{2\pi}\int_0^{2\pi} |f(x)|^2\,dx . $$
Sınır $N$'ye bağlı değildir, bu yüzden $\sum_k |c_k|^2$ serisi yakınsar ve $|k| \to \infty$ iken $c_k \to 0$ olur.

Testere dişi için $|c_k|^2 = 1/(4k^2)$ ve $\lVert f \rVert^2 = \frac{1}{2\pi}\int_0^{2\pi} \frac{(\pi - x)^2}{4}\,dx = \frac{\pi^2}{12}$ olur. @fig:cip-bessel-bars içindeki resimde $|c_k|^2$ toplamları $\pi^2/12$'nin altında kalır ve ona yaklaşır. Böyle her $f$ için toplamlar $\lVert f \rVert^2$ değerine yakınsar. Buna [Parseval teoremi]{.idx} denir ve ispatı analize aittir. Teorem testere dişi için $2\sum_{k=1}^{\infty} \frac{1}{4k^2} = \frac{\pi^2}{12}$ sonucunu verir, yani şunu:
$$ \sum_{k=1}^{\infty} \frac{1}{k^2} = \frac{\pi^2}{6} . $$

::: figure fig:cip-bessel-bars {fig=a2-cip-bessel-bars width=0.95}
Testere dişi için Bessel eşitsizliği. Solda: $-8 \le k \le 8$ için $|c_k|^2 = 1/(4k^2)$ sütunları, boyları 10 katına çıkarılarak çizilmiştir. Sağda: $N = 1, \dots, 20$ için $|k| \le N$ üzerindeki sütun toplamları (renkli noktalar, aynı ölçekte), $\lVert f \rVert^2 = \pi^2/12$ düzeyindeki kesikli çizginin altında kalır ve ona yaklaşır.
:::

## $\mathbb{C}^N$ Fourier tabanı

Bir bilgisayar bir sinyali, 0'dan başlayarak numaralanan $N$ örnek değer olarak, $\mathbb{C}^N$ içinde $x = (x_0, \dots, x_{N-1})$ biçiminde saklar. $\omega = e^{2\pi i/N}$ olsun; bu, ilkel bir $N$. dereceden birim köktür. $e_k$ fonksiyonunu $2\pi j/N$ noktalarında örnekleyin ve $\sqrt N$'ye bölün. Bu, elemanları şunlar olan $f_k$ vektörünü verir:
$$ f_k(j) = \frac{\omega^{jk}}{\sqrt N} = \frac{e^{2\pi ijk/N}}{\sqrt N}, \qquad j = 0, \dots, N - 1 . $$
$\omega^N = 1$ olduğu için $f_k$ ve $f_{k+N}$ vektörleri eşittir, dolayısıyla $f_0, \dots, f_{N-1}$ olmak üzere $N$ farklı vektör vardır. @fig:cip-opening içindeki resim bunları $N = 8$ için çizer.

::: proposition prop:cip-dft-unitary (Fourier tabanı ortonormaldir) {lean="none: Mathlib has the discrete Fourier transform on ZMod N, but not the unitary matrix of the Fourier basis of C to the N"}
Her $N \ge 1$ için $f_0, \dots, f_{N-1}$ vektörleri $\mathbb{C}^N$ uzayının bir ortonormal tabanını oluşturur. Dolayısıyla elemanları $U_{jk} = \omega^{jk}/\sqrt N$ olan ve sütunları $f_k$ vektörleri olan $N \times N$ boyutlu $U$ matrisi üniterdir.
:::

::: proof
@eq:cip-standard gereğince şu bulunur:
$$ \langle f_j, f_k \rangle = \frac1N\sum_{m=0}^{N-1} \overline{\omega^{mj}}\,\omega^{mk} = \frac1N\sum_{m=0}^{N-1} q^m, \qquad q = \omega^{k - j} , $$
çünkü $\overline{\omega} = \omega^{-1}$. $j = k$ ise $q = 1$ ve toplam $N$ olur, yani $\langle f_k, f_k \rangle = 1$. $j \neq k$ ise $0 < |k - j| < N$ olduğundan $q \neq 1$ olur, oysa $q^N = 1$'dir. Geometrik toplam $(q^N - 1)/(q - 1) = 0$ olur. Böylece liste ortonormaldir. $\mathbb{C}^N$ içinde $N$ vektörden oluşan ortonormal bir liste bir tabandır ve sütunlarının matrisi, @thm:cip-unitary-equivalent teoreminin 6. testi gereğince üniterdir.
:::

## Ayrık Fourier dönüşümü

::: definition def:cip-dft (Ayrık Fourier dönüşümü)
$\mathbb{C}^N$ içindeki $x$ vektörünün **ayrık Fourier dönüşümü** (discrete Fourier transform), $x$'in Fourier tabanındaki koordinatlarından oluşan $X = U^*x$ vektörüdür:
$$ X_k = \langle f_k, x \rangle = \frac{1}{\sqrt N}\sum_{j=0}^{N-1} e^{-2\pi ijk/N}\,x_j, \qquad k = 0, \dots, N - 1 . $$
:::

::: lean def:cip-dft
:::

$X_k$ koordinatı, sinyalin $f_k$ dalgasından ne kadar taşıdığını ölçer. $U$ üniter olduğu için ters dönüşüm $x = UX = \sum_k X_kf_k$ olur ve bu kez üste artı işareti gelir. @eq:cip-parseval gereğince dönüşüm uzunlukları ve iç çarpımları korur: $\lVert X \rVert = \lVert x \rVert$ ve $\langle X, Y \rangle = \langle x, y \rangle$.

::: example ex:cip-dft-four (4. mertebeden bir dönüşüm)
$N = 4$ için $\omega = i$ ve $\sqrt N = 2$ olur. $x = (1, 2, 3, 4)$ alın. $e^{-2\pi ijk/4} = (-i)^{jk}$ kuvvetleri şunları verir:
$$ X_0 = \tfrac12(1 + 2 + 3 + 4) = 5, \qquad X_1 = \tfrac12(1 - 2i - 3 + 4i) = -1 + i , $$
$$ X_2 = \tfrac12(1 - 2 + 3 - 4) = -1, \qquad X_3 = \tfrac12(1 + 2i - 3 - 4i) = -1 - i . $$
Kontrol olarak $\lVert X \rVert^2 = 25 + 2 + 1 + 2 = 30 = 1 + 4 + 9 + 16 = \lVert x \rVert^2$.
:::

::: check chk:cip-dft-constant
$\mathbb{C}^N$ içindeki $x = (1, 1, \dots, 1)$ sabit vektörünün ayrık Fourier dönüşümünü bulun.
:::

Aralarında numpy'ın da bulunduğu birçok program dönüşüme hiçbir çarpan koymaz, ters dönüşüme ise $1/N$ koyar. Bu programların dönüşümü $\sqrt N\,X$ olur ve matrisi üniter değildir. Her iki yanda $1/\sqrt N$ bulunan bizim biçimimiz, dönüşümü üniter yapan tek ölçeklemedir.

## Dönüşümü hesaplamak

@def:cip-dft formülü her $X_k$ değerini $N$ uzunluğunda bir iç çarpım olarak hesaplar.

::: algorithm alg:cip-dft (Ayrık Fourier dönüşümü)
1. girdi: $\mathbb{C}^N$ içinde bir $x = (x_0, \dots, x_{N-1})$ vektörü
2. $m = 0, \dots, N - 1$ için:
3. | $w_m \leftarrow e^{-2\pi im/N}/\sqrt N$
4. $k = 0, \dots, N - 1$ için:
5. | $X_k \leftarrow \sum_{j=0}^{N-1} w_{jk \bmod N}\,x_j$
6. $X$ değerini döndürün
:::

Algoritmanın 5. adımı $\omega^{-jk} = \omega^{-(jk \bmod N)}$ eşitliğini kullanır, bu yüzden 3. adımdaki $N$ kök, toplamın ihtiyaç duyduğu bütün kuvvetlerdir. Go dilindeki `DFT` fonksiyonu bu adımları izler.

```go file=examples/A2/fourier/fourier.go region=dft
n := len(x)
w := make([]complex128, n) // w[m] = exp(-2 pi i m/N)/sqrt N
for m := range w {
    w[m] = cmplx.Rect(1/math.Sqrt(float64(n)), -2*math.Pi*float64(m)/float64(n))
}
X := make([]complex128, n)
for k := 0; k < n; k++ {
    var sum complex128
    for j := 0; j < n; j++ {
        sum += w[j*k%n] * x[j] // conj(f_k(j)) x_j
    }
    X[k] = sum
}
return X
```

Test, $N \le 32$ için $U^*U = I$ eşitliğini ve @ex:cip-dft-four örneğini kontrol eder. Fonksiyon $N^2$ karmaşık çarpma yapar; saniyede 44 100 örnek alınan bir saniyelik ses için bu yaklaşık $2 \times 10^9$ eder. Cooley ve Tukey'nin hızlı Fourier dönüşümü [@cooley1965], $N$ bir 2 kuvveti olduğunda yaklaşık $N\log_2 N$ çarpım ister. @exr:cip-fft alıştırmasında bu yöntem türetilir.
