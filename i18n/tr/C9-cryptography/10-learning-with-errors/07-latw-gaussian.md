---
title: Kafesler üzerinde Gauss fonksiyonları
source: content/C9-cryptography/10-learning-with-errors/07-latw-gaussian.md
source_hash: "ce56a6d6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ajtai'nin ve Regev'in ispatları bir kafesi düzgün dağılımlı rastgeleliğe dönüştürür. Kafesin rastgele bir noktasını seçer, onu daha kaba bir kafes modülünde indirger ve sonucun düzgün dağılıma yakın olmasına gerek duyarlar. Araç, bir kafes üzerindeki Gauss fonksiyonudur. Genişliği bir eşiği, yani düzleştirme parametresini geçtiğinde, kafesin her yan kümesinin Gauss kütlesi çok küçük bir hata farkıyla aynıdır. Bu kısım bu olguyu Poisson toplama formülünün bir biçiminden ispatlar.

## Gauss fonksiyonu

$s > 0$ ve $x \in \mathbb{R}^n$ için şunu koyun:
$$ \rho_s(x) = e^{-\pi \lvert x \rvert^2 / s^2} , \qquad \rho_s(S) = \sum_{x \in S} \rho_s(x) $$ {#eq:latw-rho}
Burada $S$ sayılabilir bir kümedir. $\rho_s$'nin $\mathbb{R}^n$ üzerindeki integrali $s^n$'dir. Demek ki $s^{-n} \rho_s$ bir yoğunluktur ve $\pi \lvert x \rvert^2 / s^2 = \lvert x \rvert^2/(2\sigma^2)$ olduğundan, @def:normal-law ile tanımlanan ve $\sigma = s/\sqrt{2\pi}$ olan $n$ bağımsız $\mathcal{N}(0, \sigma^2)$ normal dağılımının yoğunluğudur. Kafes kriptografisi $\sigma$ değil $s$ yazar, çünkü o zaman aşağıdaki formüllerden $\pi$ çarpanı kaybolur.

::: definition def:latw-discrete-gaussian (Ayrık Gauss dağılımı)
$L$ bir kafes, $c \in \mathbb{R}^n$ ve $s > 0$ olsun. $L + c$ yan kümesi üzerindeki şu $D_{L + c, s}$ dağılımına **ayrık Gauss dağılımı** (discrete Gaussian) denir:
$$ D_{L + c, s}(x) = \frac{\rho_s(x)}{\rho_s(L + c)} \qquad (x \in L + c) . $$
:::

$\rho_s(L + c)$ toplamı sonludur, çünkü $r$ yarıçaplı bir yuvar $L + c$'nin en çok bir sabit kere $r^n$ noktasını içerir. Geniş bir Gauss için $D_{L,s}$, sürekli normal dağılımın kafese yuvarlanmış bir örneği gibi görünür. Dar bir Gauss için neredeyse her zaman $0$'dır. $L = \mathbb{Z}$ üzerinde $D_{\mathbb{Z}, 1}$ dağılımı $0$ değerini $0.9204$ olasılıkla alır. $D_{\mathbb{Z}, 2}$ dağılımı onu $0.49999651$ olasılıkla alır ve varyansı $0.636508$'dir; sürekli dağılım için bu $\sigma^2 = 4/(2\pi) = 0.636620$'dir.

## Gauss fonksiyonu için Poisson toplaması

Fourier dönüşümü $\rho_s$'yi $s^n \rho_{1/s}$'ye dönüştürür: geniş bir Gauss fonksiyonu dar bir Gauss fonksiyonu olur. Poisson toplama formülü $L$ üzerindeki bir toplamı $L^*$ dual kafesi üzerindeki bir toplama dönüştürür. İkisi birlikte bu kısmın dayandığı formülü verir.

::: proposition prop:latw-poisson (Bir yan kümenin Gauss kütlesi)
$L$, $\mathbb{R}^n$'de tam ranklı bir kafes, $s > 0$ ve $x \in \mathbb{R}^n$ olsun. O zaman şu geçerlidir:
$$ \rho_s(L + x) = \frac{s^n}{\det L} \sum_{w \in L^*} \rho_{1/s}(w)\, e^{2\pi i \langle w, x \rangle} . $$ {#eq:latw-poisson}
:::

Kısım 10.9, @eq:latw-poisson formülünü, N8'in kafesler için Poisson toplama formülünden ve Gauss fonksiyonunun Fourier dönüşümü altında kendi duali olmasından türetir. Burada onu $L = \mathbb{Z}$, $x = 0$ durumunda kontrol ediyoruz. O zaman $L^* = \mathbb{Z}$'dir ve formül $\sum_k e^{-\pi k^2/s^2} = s \sum_k e^{-\pi s^2 k^2}$ der. @def:gz-theta ile verilen teta fonksiyonuyla bu $\theta(1/s^2) = s\, \theta(s^2)$'dir; bu da $t = s^2$ ile @prop:gz-theta önermesidir.

@eq:latw-poisson formülünün iki özelliği önemlidir. $w = 0$ terimi, her yan küme için aynı olan $s^n / \det L$'yi verir. Diğer her terimin mutlak değeri en çok $\rho_{1/s}(w)$'dir ve $s$, $1 / \lvert w \rvert$'ye göre büyük olduğunda bu çok küçüktür. Demek ki yan kümelerin kütleleri $s^n/\det L$'den en çok $\frac{s^n}{\det L} \rho_{1/s}(L^* \setminus \{0\})$ kadar farklıdır.

## Düzleştirme parametresi

::: definition def:latw-smoothing (Düzleştirme parametresi)
$L$ tam ranklı bir kafes ve $\varepsilon > 0$ olsun. $\eta_\varepsilon(L)$ ile gösterilen **düzleştirme parametresi** (smoothing parameter), $\rho_{1/s}(L^* \setminus \{0\}) \le \varepsilon$ olan en küçük $s > 0$'dır.
:::

En küçük $s$ vardır. $\rho_{1/s}(L^* \setminus \{0\}) = \sum_{w \ne 0} e^{-\pi s^2 \lvert w \rvert^2}$ toplamı $s$'ye göre sürekli ve kesin azalandır. $s \to \infty$ iken $0$'a, $s \to 0$ iken sonsuza gider. Kafesi ölçeklemek parametreyi ölçekler: $(cL)^* = c^{-1} L^*$'dır, bu yüzden $c > 0$ için $\eta_\varepsilon(cL) = c\, \eta_\varepsilon(L)$ olur.

::: lemma lem:latw-smoothing (Düzleştirme)
$L$, $\mathbb{R}^n$'de tam ranklı bir kafes, $0 < \varepsilon < 1$ ve $s \ge \eta_\varepsilon(L)$ olsun.

(a) Her $x \in \mathbb{R}^n$ için $\rho_s(L + x)$, $(1 - \varepsilon) s^n / \det L$ ile $(1 + \varepsilon) s^n / \det L$ arasındadır.

(b) $Y$'nin $\mathbb{R}^n$ üzerindeki yoğunluğu $s^{-n} \rho_s$ olsun ve $\mathcal{P}$, $L$'nin bir hücresi olsun. $\mathcal{P}$'nin $Y \bmod L$ noktasının dağılımının, $\mathcal{P}$ üzerindeki düzgün dağılıma toplam varyasyon uzaklığı en çok $\varepsilon/2$'dir.

(c) $L'$, $L \subseteq L'$ olan bir kafes olsun; o zaman $L$'nin $L'$ içindeki indeksi sonludur. $D_{L', s}$'nin bir $X$ örneğinin $X + L$ yan kümesinin dağılımının, $L'/L$ üzerindeki düzgün dağılıma toplam varyasyon uzaklığı en çok $\varepsilon/(1 - \varepsilon)$'dur.

(d) $\eta_\varepsilon(L) \ge \sqrt{\ln(2/\varepsilon)/\pi} \, / \lambda_1(L^*)$.
:::

::: proof
(a) @eq:latw-poisson formülünde $w = 0$ terimi $1$'dir ve diğer terimlerin toplam mutlak değeri en çok $\rho_{1/s}(L^* \setminus \{0\})$'dır. $s \ge \eta_\varepsilon(L)$ olduğundan ve toplam $s$ büyüdükçe azaldığından bu sayı en çok $\varepsilon$'dur. $w$ ve $-w$ için olan terimler eşlenik olduğundan toplam gerçektir.

(b) $Y \bmod L$'nin $x \in \mathcal{P}$'deki yoğunluğu, $Y$'nin yoğunluğunun $x + L$ üzerindeki toplamıdır, yani $f(x) = s^{-n} \rho_s(L + x)$'tir. (a) gereğince $\lvert f(x) - 1/\det L \rvert \le \varepsilon / \det L$'dir. Hacmi $\det L$ olan $\mathcal{P}$ üzerinde integral alın: toplam varyasyon uzaklığı $\frac12 \int_{\mathcal{P}} \lvert f(x) - \frac{1}{\det L} \rvert \, dx \le \frac{\varepsilon}{2}$'dir.

(c) $k = [L' : L]$ olsun. $c \in L'$ olan $c + L$ yan kümesinin olasılığı $\rho_s(c + L) / \rho_s(L')$'dür. (a) gereğince payı $[1 - \varepsilon, 1 + \varepsilon]\, s^n/\det L$ içindedir. Payda $k$ payın toplamıdır, bu yüzden $[1 - \varepsilon, 1 + \varepsilon]\, k s^n/\det L$ içindedir. Demek ki olasılık $\frac{1 - \varepsilon}{1 + \varepsilon} \frac1k$ ile $\frac{1 + \varepsilon}{1 - \varepsilon} \frac1k$ arasındadır ve $\frac1k$'den en çok $\frac{2\varepsilon}{1 - \varepsilon} \frac1k$ kadar farklıdır. $k$ yan küme üzerindeki toplamın yarısı en çok $\frac{\varepsilon}{1 - \varepsilon}$'dur.

(d) $w \in L^*$ için $\lvert w \rvert = \lambda_1(L^*)$ olsun ve $s = \eta_\varepsilon(L)$ koyun. Yalnızca $w$ ve $-w$ vektörleri bile $\varepsilon \ge \rho_{1/s}(L^* \setminus \{0\}) \ge 2 e^{-\pi s^2 \lambda_1(L^*)^2}$ verir. Logaritma alın ve $s$ için çözün.
:::

(c) maddesi indirgemelerin kullandığı biçimdir. $L'$ olarak bir $\Lambda$ kafesini, $L$ olarak $q\Lambda$'yı alın. O zaman $\Lambda / q\Lambda$, $\mathbb{Z}_q^n$ grubudur: $B$ taban olmak üzere $\Lambda$'nın bir $v = aB$ noktasının sınıfı $a \bmod q$'dur. Demek ki $s \ge \eta_\varepsilon(q\Lambda) = q\, \eta_\varepsilon(\Lambda)$ ise $D_{\Lambda, s}$'nin bir örneğinin $q$ modülündeki katsayılarının, $\mathbb{Z}_q^n$ üzerindeki düzgün dağılıma uzaklığı en çok $\varepsilon/(1-\varepsilon)$'dur. Bir kafes noktası $A$'nın bir sütununa böyle dönüşür.

(d) maddesi bir alt sınır verir. $L$'nin kendi ardışık minimumları cinsinden bir üst sınır da bilinmektedir. Micciancio ve Regev şunu ispatladı:
$$ \eta_\varepsilon(L) \le \sqrt{\frac{\ln(2n(1 + 1/\varepsilon))}{\pi}} \; \lambda_n(L) $$ {#eq:latw-smoothing-upper}
Bu, rankı $n$ olan her $L$ kafesi için geçerlidir [@micciancioregev2007]. $\varepsilon = 2^{-n}$ gibi ihmal edilebilir bir $\varepsilon$ için çarpan yaklaşık $\sqrt n$'dir. Demek ki düzleştirme parametresi hiçbir zaman $\lambda_n(L)$'nin çok üstünde değildir. @eq:latw-smoothing-upper eşitsizliğini ispatsız kullanıyoruz.

## Örnek olarak tam sayılar

$L = \mathbb{Z}$ için dual $\mathbb{Z}$'dir ve $\rho_{1/s}(\mathbb{Z} \setminus \{0\}) = 2 \sum_{k \ge 1} e^{-\pi s^2 k^2}$'dir. Go fonksiyonu bu toplamı hesaplar.

```go file=examples/C9/lattices/regev.go region=gauss
// GaussTail returns the sum of exp(-pi s^2 k^2) over the nonzero integers k.
// It is the mass of the Gaussian of width 1/s on the nonzero points of the
// dual lattice of Z, which is Z again.
func GaussTail(s float64) float64 {
    sum := 0.0
    for k := 1.0; ; k++ {
        term := math.Exp(-math.Pi * s * s * k * k)
        if term < 1e-300 {
            return 2 * sum
        }
        sum += term
    }
}
```

Fonksiyon $s = 0.4$'te $1.5000$, $s = 1$'de $0.0864348$, $s = 1.5$'te $0.00170288$ ve $s = 2$'de $6.97468 \cdot 10^{-6}$ verir. Demek ki $\varepsilon = 6.97 \cdot 10^{-6}$ için $\eta_\varepsilon(\mathbb{Z}) = 2$'dir. (d) sınırı burada yakındır: $\varepsilon = 2^{-20}$ için gerçek değer $\eta_\varepsilon(\mathbb{Z}) = 2.15252$'dir ve (d) de $\sqrt{\ln(2^{21})/\pi} = 2.15252$ verir, çünkü toplamın neredeyse tamamını $k = \pm 1$ terimleri taşır. @fig:latw-smoothing yan kümelerin kütlelerini gösterir.

::: figure fig:latw-smoothing {fig=c9-latw-smoothing width=0.86}
$0 \le x \le 1$ ve üç genişlik için $\rho_s(\mathbb{Z} + x)/s$ yan küme kütlesi. $s = 0.4$ için (siyah, noktalı) $x = 0$'daki $2.5$'ten $x = \frac12$'deki $0.037$'ye iner. $s = 1$ için (siyah) $1$'den en çok $0.0864$ uzaklaşır. $s = 2$ için (vurgu rengi) $1$'den farkı $7 \cdot 10^{-6}$'dan küçüktür ve bu görülmez: her yan kümenin kütlesi aynıdır.
:::

::: example ex:latw-smoothing (Örnek kafesi düzleştirme)
$L$ örnek kafesi için $L^* = \frac{1}{11}\{(u, v) \in \mathbb{Z}^2 : u + 3v \equiv 0 \pmod{11}\}$'dir ve en kısa dual vektörler, uzunluğu $0.2875$ olan $\pm\frac{1}{11}(3, -1)$'dir. (d) gereğince $\eta_\varepsilon(L) \ge \sqrt{\ln(2/\varepsilon)/\pi}/0.2875$'tir; $\varepsilon = 2^{-20}$ için bu $7.49$'dur. $n = 2$ ve $\lambda_2(L) = \sqrt{13}$ ile @eq:latw-smoothing-upper üst sınırı $\eta_\varepsilon(L) \le \sqrt{\ln(4(1 + 2^{20}))/\pi} \cdot 3.6056 = 7.94$ verir. Dual kafes üzerinde sayısal bir arama, alt sınırın biraz üstünde olan $7.4908$ gerçek değerini verir. Demek ki örnek kafes üzerinde genişliği $s = 7.5$ olan bir Gauss fonksiyonunun kütlesi, $2^{-20}$ bağıl hata farkıyla, her yan kümede aynıdır.
:::

::: pitfall pit:latw-sigma-s (Genişlik standart sapma değildir)
$\rho_s$'nin $s$ parametresi, karşılık gelen normal dağılımın $\sigma$ standart sapmasının $\sqrt{2\pi}$ katıdır. Makaleler ve kütüphaneler farklıdır: bazıları $D_{L,\sigma}$'yı standart sapmayla, bazıları $s$ ile yazar. Hataların genişliğinde $\sqrt{2\pi} \approx 2.5$ kadar bir çarpan bir şemanın güvenliğini değiştirir, bu yüzden bir kaynağın parametrelerini kopyalamadan önce hangisini kastettiğini kontrol edin.
:::

::: check chk:latw-gaussian
1. Yukarıdaki sayılardan $s = 1$ için $\rho_s(\mathbb{Z})$'yi ve $D_{\mathbb{Z}, 1}$'in $0$ değerini alma olasılığını hesaplayın.
2. $\eta_\varepsilon(2\mathbb{Z}) = 2\eta_\varepsilon(\mathbb{Z})$ olduğunu doğrudan tanımdan gösterin.
3. @lem:latw-smoothing lemmasının (c) maddesi, hangi $s$ değerleri için $D_{\mathbb{Z}, s} \bmod 2$'nin hilesiz bir bite uzaklığının en çok $0.01$ olduğunu söyler?
:::
