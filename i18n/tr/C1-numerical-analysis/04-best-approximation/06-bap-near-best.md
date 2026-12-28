---
title: Pratikte en iyiye yakın yaklaşım
source: content/C1-numerical-analysis/04-best-approximation/06-bap-near-best.md
source_hash: "bd1c7a05"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Remez algoritması en iyi polinomu verir, ama doğrusal değildir ve her adımda yoğun bir sistemi çözer ve ekstrem noktaları arar. Chebyshev noktalarında interpolasyon ise tek bir toplama ya da tek bir FFT'ye mal olur. Ucuz yöntem ne kadar doğruluk kaybeder? @fig:bap-near-best içindeki resim iki fonksiyon için yanıt verir: neredeyse hiç.

::: figure fig:bap-near-best {fig=c1-bap-near-best width=0.95}
En iyi hata $E_n(f)$ (noktalar) ve Chebyshev noktalarındaki interpolasyon polinomunun en büyük hatası (içi boş noktalar, birleştirilmiş), 10'un kuvvetleriyle ölçeklenmiş eksende. Fonksiyonlar $n = 1, \dots, 12$ için $e^{x}$ (siyah) ve $40$'a kadar çift $n$ için Runge fonksiyonudur (vurgulu). Her iki durumda da iki hatanın oranı yaklaşık 2 ya da daha azdır.
:::

## En iyiye yakınlık sınırı

::: proposition prop:bap-near-best (Chebyshev interpolasyonu en iyiye yakındır) {lean="none: this library has only the bound with the Lebesgue constant, not the bound with the logarithm"}
$p_n$, $f \in C[-1, 1]$ fonksiyonunu $\cos(j\pi/n)$, $j = 0, \dots, n$ Chebyshev noktalarında interpole etsin. O zaman şu eşitsizlik geçerlidir:
$$ \lVert f - p_n \rVert_\infty \le \Bigl( 2 + \frac{2}{\pi} \log(n + 1) \Bigr) E_n(f) . $$ {#eq:bap-near-best}
:::

::: proof
Lebesgue eşitsizliğini (@thm:itp-lebesgue) minimax yaklaşımı $p^*$ ile uygularsak $\lVert f - p_n \rVert_\infty \le (1 + \Lambda_n) E_n(f)$ olur. Chebyshev noktaları için $\Lambda_n \le \frac{2}{\pi} \log(n + 1) + 1$ olur. Bu, @sec:itp-runge içinde [@trefethen2019, Bölüm 15] kaynağından aktarılan sınırdır.
:::

Çarpan $n = 100$ için $4.9$, $n = 1000$ için $6.4$ ve $n \le 10^{5}$ için $10$'dan azdır. Yani Chebyshev interpolasyonu, her sürekli $f$ için aynı dereceli en iyi polinoma göre bir ondalık basamaktan az kayıp verir. Uygulamada kayıp daha da küçüktür. Paketin Go örneği $E_n(e^{x})$ değerini, interpolasyon polinomunun hatasını ve bunların oranını yazdırır:

```text
1  2.7880e-01  5.5760e-01  2.000
2  4.5017e-02  7.8526e-02  1.744
3  5.5284e-03  1.0880e-02  1.968
4  5.4667e-04  1.0660e-03  1.950
5  4.5206e-05  8.9592e-05  1.982
6  3.2109e-06  6.3634e-06  1.982
7  1.9983e-07  3.9737e-07  1.989
8  1.1064e-08  2.2030e-08  1.991
```

Oran 2'ye yakınsar. Nedeni @thm:bap-analytic-decay ispatındadır. Katsayılar hızlı küçülürken $f - f_n$, eşit salınım yapan $a_{n + 1} T_{n + 1}$ terimine yakındır, dolayısıyla $E_n(f) \approx \lvert a_{n + 1} \rvert$ olur. Düğümlerde $T_{n + 1}$, $T_{n - 1}$ ile aynı değerleri alır. Bu yüzden $f - p_n$, $a_{n + 1} (T_{n + 1} - T_{n - 1})$ terimine yakındır ve bunun en büyük değeri $2 \lvert a_{n + 1} \rvert$ değerine yakındır. Bir karşı örnek: eşit aralıklı noktalar için aynı gerekçe $1 + \Lambda_n$ çarpanını verir ve $\Lambda_n$ yaklaşık $2^{n}$ gibi büyür, bu yüzden sınır $n \approx 20$'den sonra işe yaramaz.

## Kaç nokta gerekir?

@thm:bap-analytic-decay, derece için bir kurala dönüşür. $f$, $E_\rho$ içinde analitikse $p_n$'nin hatası yaklaşık $\rho^{-n}$ olur. Bu yüzden $\varepsilon$ bağıl doğruluğu için gereken derece şudur:
$$ n \approx \frac{\log(1/\varepsilon)}{\log \rho} . $$ {#eq:bap-degree}
Runge fonksiyonu ve $\varepsilon = 10^{-16}$ için bu $n \approx 185$ verir ve hatası $10^{-15}$'in altında olan ilk interpolasyon polinomunun derecesi 182'dir. $e^{x}$ için 14. dereceden interpolasyon polinomunun hatası şimdiden $8.9 \cdot 10^{-16}$'dır. $\lvert x \rvert$ için hata $1/n$ gibi azalır ve 16 basamak yaklaşık $10^{15}$ nokta ister. Bu tür fonksiyonlar kötü noktadan bölünür ve her parça pürüzsüzdür.

## Chebyshev interpolasyon polinomlarıyla hesap

$f$, $[-1, 1]$ üzerinde $p_n = \sum_{k = 0}^{n} c_k T_k$ ile değiştirildiğinde, birçok işlem katsayılar üzerinde yapılan işlemlere dönüşür.

*Değerler.* Clenshaw algoritması toplamı $T_k$'leri hesaplamadan değerlendirir. $b_{n + 1} = b_{n + 2} = 0$ ve $k = n, \dots, 1$ için $b_k = c_k + 2x \, b_{k + 1} - b_{k + 2}$ alın. O zaman $p_n(x) = c_0 + x \, b_1 - b_2$ olur. Bunu görmek için toplamda $c_k = b_k - 2x b_{k + 1} + b_{k + 2}$ yazın ve @eq:bap-chebyshev-rec bağıntısını kullanın: toplam teleskop yapar ve yalnızca $T_0$ ve $T_1$ içeren terimler kalır [@clenshaw1955].

```go file=examples/C1/approx/approx.go region=clenshaw
var b1, b2 float64
for k := len(c) - 1; k >= 1; k-- {
    b1, b2 = c[k]+2*x*b1-b2, b1
}
return c[0] + x*b1 - b2
```

*İntegraller.* $T_k(\cos \theta) = \cos k\theta$ eşitliğinden, çift $k$ için $\int_{-1}^{1} T_k \, dx = 2/(1 - k^2)$ ve tek $k$ için $0$ bulunur. Böylece $\int_{-1}^{1} p_n \, dx = \sum_{k \text{ çift}} 2 c_k/(1 - k^2)$ olur. $n = 14$ için $e^{x}$ fonksiyonunda bu $2.350402387287603$ verir ve hata $4.4 \cdot 10^{-16}$'dır. Bu, Bölüm 6'nın bir kısmının konusu olan Clenshaw-Curtis kuadratürüdür.

*Kökler.* $f$ fonksiyonunun $[-1, 1]$ içindeki gerçek sıfırları, $p_n$ fonksiyonunun sıfırlarıyla yaklaşık olarak bulunur. Bunlar, $c_k$ katsayılarından kurulan $n \times n$ boyutlu bir matrisin, yani “meslektaş matrisi”nin (colleague matrix) $[-1, 1]$ içindeki özdeğerleridir. Özdeğerleri Bölüm 9 hesaplar.

*Remez ve interpolasyon.* Remez algoritması, yoğun sistem için her adımda $O(n^3)$ işleme ve ekstrem noktaların aranması için daha fazlasına mal olur. İnterpolasyon polinomu ise Bölüm 5'teki FFT ile $O(n \log n)$ işleme mal olur. En iyi yaklaşım, bir polinom bir kez hesaplanıp milyarlarca kez değerlendirildiğinde maliyetine değer. Bir bilgisayarın matematik kütüphanesi bir örnektir: orada hata üzerindeki düzgün sınır belirtimin parçasıdır. Fonksiyonlarla hesap yapmak için interpolasyon polinomu daha iyi bir araçtır.

::: pitfall pit:bap-near-best-factor
“En iyiye yakın”, $E_n(f)$'ye göre bir ifadedir, küçük hataların güvencesi değildir. $\lvert x \rvert$ için hem $E_n$ hem de interpolasyon polinomunun hatası $1/n$ gibi azalır. Önce $E_n(f)$ değerinin büyüklüğünü $c_k$ katsayılarının azalışından kestirin ve $n$'yi bundan seçin.
:::

::: check chk:bap-near-best
1. $p(x) = 1 + 2T_1(x) + 3T_2(x)$ ifadesini $x = \frac{1}{2}$ noktasında Clenshaw algoritmasıyla değerlendirin ve cevabı $T_2 = 2x^2 - 1$ ile kontrol edin.
2. Bir fonksiyon $E_2$ içinde analitiktir. Yaklaşık kaçıncı derece 12 doğru basamak verir?
3. $\int_{-1}^{1} T_2 \, dx$ değerini yukarıdaki formülden ve doğrudan hesaplayın.
:::
