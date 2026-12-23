---
title: FFT ile Chebyshev katsayıları
source: content/C1-numerical-analysis/05-trigonometric-fft/06-tgi-chebyshev.md
source_hash: "eb459137"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 4, Chebyshev interpolasyon polinomunun $c_0, \dots, c_n$ katsayılarını @eq:bap-coeff-sum toplamıyla ve $O(n^{2})$ işlem maliyetiyle hesapladı. İnce ayrıntılı fonksiyonlarda görülen bir derece olan $n = 10^{4}$ için bu, $10^{8}$ kosinüs ve çarpım demektir. $x = \cos \theta$ değişken değiştirmesi problemi bu bölümdeki trigonometrik interpolasyona çevirir ve işi bundan sonra FFT $O(n \log n)$ işlemle yapar.

## Aralıktan çembere

$f$, $[-1, 1]$ üzerinde sürekli olsun ve $F(\theta) = f(\cos \theta)$ alalım. O zaman $F$, $2\pi$-periyodik ve çifttir: $F(-\theta) = F(\theta)$. @def:itp-chebyshev-points içindeki $x_j = \cos(j\pi/n)$ Chebyshev noktaları, @fig:tgi-chebyshev ile gösterildiği gibi, eşit aralıklı $\theta_j = j\pi/n$ açılarının görüntüleridir.

::: figure fig:tgi-chebyshev {fig=c1-tgi-chebyshev width=0.85}
$x = \cos \theta$ dönüşümü. Birim çemberin üst yarısında eşit aralıklı olan 9 açı, $\theta_j = j\pi/8$, $[-1, 1]$ üzerindeki $x_j = \cos \theta_j$ Chebyshev noktalarına (vurgulu) izdüşer. Noktalar arasındaki aralık uçlarda $1 - \cos \frac{\pi}{8} = 0.076$, ortada $0.38$'dir.
:::

Açıları bütün çembere genişletin: $j = 0, \dots, 2n - 1$ için $\theta_j = j\pi/n$. Bunlar @eq:tgi-points içindeki $N = 2n$ eşit aralıklı noktadır. $\cos(2\pi - \theta) = \cos \theta$ olduğundan $g_j = F(\theta_j)$ örnekleri $g_{2n - j} = g_j$ eşitliğini sağlar. Yani $f$'nin Chebyshev noktalarındaki $n + 1$ değeri, $F$'nin çember üzerindeki $2n$ örneğini verir. Bu örneklerin trigonometrik interpolasyon polinomu yalnızca kosinüs içerir ve $\cos k\theta = T_k(\cos \theta)$ olur. Dolayısıyla bu, $x = \cos \theta$ cinsinden $n$. dereceden bir polinomdur ve $f(x_j)$ değerlerini alır. Bölüm 3'teki teklik sonucuna göre bu, Chebyshev interpolasyon polinomudur. Başka bir deyişle, $[-1, 1]$ üzerindeki Chebyshev interpolasyonu, $F$'nin çember üzerindeki trigonometrik interpolasyonudur. Eşit aralıklı noktalar periyodik fonksiyonlar için neden iyi çalışıyorsa, aynı nedenle Runge olayı da ortaya çıkamaz.

## Kosinüs dönüşümü

Çift bir dizinin dönüşümü, kosinüslerin toplamıdır.

::: definition def:tgi-dct (Ayrık kosinüs dönüşümü)
$y_0, \dots, y_n$ gerçek sayılarının **ayrık kosinüs dönüşümü** (discrete cosine transform), şu listedir:
$$ Y_k = \sum_{j = 0}^{n}{}'' \, y_j \cos \frac{jk\pi}{n}, \qquad k = 0, \dots, n , $$
Burada çift üs işareti, $j = 0$ ve $j = n$ terimlerini yarıya indirir.
:::

::: lean def:tgi-dct
:::

Başka kosinüs dönüşümleri örnekleri $(j + \frac{1}{2})\pi/n$ orta noktalarına yerleştirir. Resimler için kullanılan JPEG biçimi bunlardan birini kullanır.

::: proposition prop:tgi-chebyshev-dct (Chebyshev katsayıları tek bir FFT ile)
$j = 0, \dots, n$ için $g_j = f(\cos(j\pi/n))$ olsun. Bu dizi $g_{2n - j} = g_j$ ile $j = 0, \dots, 2n - 1$ değerlerine genişletilsin ve $G$, $g$'nin $2n$ uzunluğundaki ölçeklenmemiş dönüşümü olsun. O zaman $G_k = 2 Y_k$ gerçektir; burada $Y$, $g_0, \dots, g_n$ dizisinin ayrık kosinüs dönüşümüdür. @eq:bap-coeff-sum katsayıları, $0 < k < n$ için $c_k = G_k/n$ ve $c_0 = G_0/(2n)$, $c_n = G_n/(2n)$ olur.
:::

::: proof
Burada $\omega_{2n}^{-jk} = e^{-ijk\pi/n}$ olur. $G_k = \sum_{j = 0}^{2n - 1} g_j e^{-ijk\pi/n}$ toplamında, $1 \le j \le n - 1$ için $j$ terimini $2n - j$ terimiyle eşleyin. $g_{2n - j} = g_j$ ve $e^{-i(2n - j)k\pi/n} = e^{ijk\pi/n}$ olduğundan çift $2 g_j \cos(jk\pi/n)$ olur. Eşlenmeyen terimler, $g_0$ veren $j = 0$ terimi ile $g_n \cos k\pi$ veren $j = n$ terimidir. Böylece $G_k = 2 \sum''_{j} g_j \cos(jk\pi/n) = 2 Y_k$ bulunur. Bunu, $c_0$ ve $c_n$ yarıya indirilmiş $c_k = \frac{2}{n} Y_k$ olan @eq:bap-coeff-sum ile karşılaştırmak iddiayı verir.
:::

::: lean prop:tgi-chebyshev-dct
:::

Go fonksiyonu çift diziyi kurar, FFT'yi çağırır ve gerçek kısımları okur:

```go file=examples/C1/fourier/fourier.go region=chebyshev-coeffs-fft
g := make([]complex128, 2*n) // g_j = f(cos(j pi/n)), an even sequence of period 2n
for j := 0; j <= n; j++ {
    g[j] = complex(f(math.Cos(float64(j)*math.Pi/float64(n))), 0)
}
for j := n + 1; j < 2*n; j++ {
    g[j] = g[2*n-j]
}
FFT(g)
a := make([]float64, n+1)
for k := 0; k <= n; k++ {
    a[k] = real(g[k]) / float64(n)
}
a[0] /= 2
a[n] /= 2
return a
```

Paketin testi bunu iki yoldan kontrol eder. $n$. dereceden bir polinom için kesin katsayıları verir. $n = 16$ ile $e^{x}$ için katsayılar, @sec:bap-series içindeki $2 I_k(1)$ değerleriyle $10^{-15}$ içinde uyuşur.

## Maliyet

$2n$ uzunluğundaki FFT, $n \log_2 (2n)$ çarpıma mal olur. Doğrudan toplam ise $(n + 1)^{2}$ çarpıma mal olur: $n = 2^{14}$ için yaklaşık $2.5 \cdot 10^{5}$ çarpıma karşılık $2.7 \cdot 10^{8}$ çarpım. Gerçek ve çift bir dizinin karmaşık FFT'si iş israf eder. Özel gerçek ve kosinüs dönüşümleri bu işi yaklaşık dörtte birine indirir. @exr:tgi-dct-half-length bunlardan birini kurar. Geri yol, yani $c_k$ değerlerinden $f(x_j)$ değerlerine geçiş, $j$ ile $k$'nin yerleri değiştirilmiş aynı kosinüs toplamıdır.

Bir karşı örnek: $x_j = -1 + 2j/n$ eşit aralıklı noktalarındaki değerler, $F$'nin eşit aralıklı olmayan $\arccos x_j$ açılarındaki örneklerini verir ve hiçbir FFT uygulanamaz. Bu noktalardaki polinom interpolasyonu, Bölüm 3'ün kararsız olduğunu gösterdiği interpolasyondur da.

::: pitfall pit:tgi-chebyshev-kind
Bölüm 3'ün Chebyshev noktaları $\pm 1$ uçlarını içerir. Bazı programlar bunun yerine $T_{n + 1}$'in sıfırlarını, $\cos((2j + 1)\pi/(2n + 2))$ değerlerini kullanır. Bunlar orta noktalardaki açılara karşılık gelir. Bunların katsayıları, yarıya indirilmiş terimi olmayan öbür kosinüs dönüşümünden çıkar. Bir türün noktalarını öbür türün formülüyle karıştırmak, hiçbir uyarı vermeden yanlış katsayılar verir. Bu yüzden bir programı, katsayıları bilinen bir polinomla kontrol edin.
:::

::: check chk:tgi-chebyshev
1. $n = 2$ için $f(x) = x^2$ fonksiyonunun 4 uzunluğundaki çift $g$ dizisini yazın ve dönüşümünü hesaplayın.
2. Cevabınızdan ve @prop:tgi-chebyshev-dct ile $x^2 = \frac{1}{2} T_0 + \frac{1}{2} T_2$ ifadesinin katsayılarını bulun.
3. Çift ve gerçek bir dizinin $G$ dönüşümü neden gerçektir?
:::
