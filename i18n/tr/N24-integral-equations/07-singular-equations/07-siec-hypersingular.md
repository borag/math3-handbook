---
title: Bir çatlak
source: content/N24-integral-equations/07-singular-equations/07-siec-hypersingular.md
source_hash: "194f823e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Büyük, esnek bir levhada $x$ ekseninin $[-1, 1]$ aralığında ince bir çatlak var. Çatlağın içindeki bir $p$ basıncı, onun iki yüzünü birbirinden uzaklaştırıyor. Çatlak ne kadar açılır ve malzemede, uçlarının önünde, gerilme ne kadar büyüktür?

$\delta(x)$, $x$'teki açıklığın genişliği olsun. Uçlarda 0'dır. Esneklik teorisi, açıklığın $x$ ekseni üzerinde bir normal gerilme oluşturduğunu söyler ve şu formülü bir olgu olarak alırız:
$$ \sigma(x) = \frac{\kappa}{\pi} \operatorname{PV} \int_{-1}^1 \frac{\delta'(t)}{t - x} \, dt , $$ {#eq:siec-stress}
burada $\kappa > 0$ malzemenin bir sabitidir ve çekme pozitiftir. Çatlağın yüzlerinde gerilme $-p$'dir. $\delta$ cinsinden bu, $\delta'$ türevi için bir denklemdir. Kısmi integrasyon türevi çekirdeğe taşırdı. Bu, $\int \frac{\delta(t)}{(t - x)^2} \, dt$'yi verir ve bu integral, esas değer olarak da, ıraksar. Ama ıraksayan parçanın basit bir biçimi vardır ve onu çıkarabiliriz.

## Sonlu kısım

::: definition def:siec-finite-part (Sonlu kısım integrali) {lean="none: Mathlib has no finite part integrals"}
$\varphi$, $(-1, 1)$ üzerinde integrallenebilir olsun ve $x \in (-1, 1)$ noktasının yakınında, bir Hölder koşulunu sağlayan bir türevi olsun. Buradaki **sonlu kısım integrali** (finite part integral) şudur:
$$ \operatorname{FP} \int_{-1}^1 \frac{\varphi(t)}{(t - x)^2} \, dt = \lim_{\varepsilon \to 0} \bigg( \int_{|t - x| > \varepsilon} \frac{\varphi(t)}{(t - x)^2} \, dt - \frac{2\varphi(x)}{\varepsilon} \bigg) , $$ {#eq:siec-finite-part}
burada integral, $|t - x| > \varepsilon$ olan $t \in (-1, 1)$'ler üzerindendir.
:::

Limit vardır. $\varphi = 1$ için $|t - x| > \varepsilon$ üzerindeki integral $\frac2\varepsilon - \frac{1}{1 + x} - \frac{1}{1 - x}$'tir ve $\frac2\varepsilon$'u çıkarırız. $\varphi(t) = t - x$ için bir esas değerdir. Genel olarak $\varphi(t) = \varphi(x) + \varphi'(x)(t - x) + O(|t - x|^{1 + \alpha})$'dır ve son terimden integrallenebilir bir fonksiyon kalır. Fikir, böyle integralleri dalga denklemi için kullanan Jacques Hadamard'a dayanır [@hadamard1923]. Bilinmeyen fonksiyonun bir sonlu kısım integralinin yer aldığı bir denkleme **hipertekil integral denklemi** (hypersingular integral equation) denir.

::: pitfall pit:siec-finite-part (İntegrali negatif olan pozitif bir fonksiyon)
$\varphi = 1$ ve $x = 0$ için
$$ \operatorname{FP} \int_{-1}^1 \frac{dt}{t^2} = -2 . $$ {#eq:siec-minus-two}
Fonksiyon pozitif, sonlu kısım negatiftir. Sonsuz büyük, pozitif bir terimi çıkardık. Demek ki bir sonlu kısım integrali eşitsizlikleri korumaz ve onu modülün integraliyle sınırlayamazsınız. Ters türevle yazılan $-\frac1t \big|_{-1}^1 = -2$ formülü, olağan integral için yanlış, sonlu kısım için doğrudur.
:::

$\mathcal{D}$, $[-1, 1]$ üzerinde sürekli, $\varphi(-1) = \varphi(1) = 0$ olan, $(-1, 1)$ üzerinde yerel Hölder sürekli bir türevi bulunan ve bu türev için $\varphi' \in \mathcal{L}$ olan $\varphi$ fonksiyonlarının kümesi olsun. $\sqrt{1 - t^2}$ fonksiyonu $\mathcal{D}$'dedir, çünkü $-\frac{t}{\sqrt{1 - t^2}}$ türevi $\mathcal{L}$'dedir.

::: proposition prop:siec-hypersingular (Sonlu kısım operatörü) {lean="none: Mathlib has no finite part integrals"}
1. $\varphi \in \mathcal{D}$ ve $-1 < x < 1$ için
$$ \operatorname{FP} \int_{-1}^1 \frac{\varphi(t)}{(t - x)^2} \, dt = \operatorname{PV} \int_{-1}^1 \frac{\varphi'(t)}{t - x} \, dt = \frac{d}{dx} \operatorname{PV} \int_{-1}^1 \frac{\varphi(t)}{t - x} \, dt . $$ {#eq:siec-finite-part-derivative}
2. $n \ge 0$ ve $-1 < x < 1$ için
$$ \frac1\pi \operatorname{FP} \int_{-1}^1 \frac{\sqrt{1 - t^2} \, U_n(t)}{(t - x)^2} \, dt = -(n + 1) \, U_n(x) . $$ {#eq:siec-hypersingular}
3. $f$, $[-1, 1]$ üzerinde bir Hölder koşulunu sağlasın ve $\mathcal{L}$'deki açılımı $f = \sum_{n \ge 0} f_n U_n$ olsun. O zaman şu denklemin
$$ \frac1\pi \operatorname{FP} \int_{-1}^1 \frac{\varphi(t)}{(t - x)^2} \, dt = f(x) \qquad (-1 < x < 1) $$ {#eq:siec-hypersingular-equation}
$\mathcal{D}$'de tam olarak bir çözümü vardır:
$$ \varphi(x) = -\sqrt{1 - x^2} \sum_{n=0}^\infty \frac{f_n}{n + 1} \, U_n(x) , $$ {#eq:siec-hypersingular-solution}
burada sağ taraf düzgün yakınsar.
:::

::: proof
*Madde 1.* $\varphi'$ fonksiyonu integrallenebilirdir ve $\varphi$ uçlarda 0'dır. Demek ki $|t - x| > \varepsilon$'un iki parçası üzerinde kısmi integrasyon yapabiliriz. $x \pm \varepsilon$'daki sınır terimleri kalır:
$$ \int_{|t - x| > \varepsilon} \frac{\varphi(t)}{(t - x)^2} \, dt = \frac{\varphi(x + \varepsilon) + \varphi(x - \varepsilon)}{\varepsilon} + \int_{|t - x| > \varepsilon} \frac{\varphi'(t)}{t - x} \, dt . $$
$\frac{2\varphi(x)}{\varepsilon}$'i çıkarırız. $\frac{\varphi(x + \varepsilon) + \varphi(x - \varepsilon) - 2\varphi(x)}{\varepsilon}$ oranı $\varphi'(x) - \varphi'(x) = 0$'a yakınsar. Bu, birinci eşitliktir.

İkinci eşitlik için Chebyshev polinomlarını kullanırız. $t = \cos\theta$ ve $n \ge 0$ ile $\sqrt{1 - t^2} \, U_n(t) = \sin(n + 1)\theta$'dır. $t$'ye göre türev şudur:
$$ \frac{d}{dt} \Big( \sqrt{1 - t^2} \, U_n(t) \Big) = -\frac{(n + 1) \cos(n + 1)\theta}{\sin\theta} = -(n + 1) \, \frac{T_{n+1}(t)}{\sqrt{1 - t^2}} . $$ {#eq:siec-root-derivative}
$g = \varphi'$ olsun. $\int_{-1}^1 g \, dt = \varphi(1) - \varphi(-1) = 0$ olduğundan $\mathcal{L}$'deki açılımı $g = \frac{1}{\sqrt{1 - t^2}} \sum_{n \ge 1} a_n T_n$'dir. $g_N$ kısmi toplamlar ve $\varphi_N(x) = \int_{-1}^x g_N \, dt$ olsun. @eq:siec-root-derivative gereğince $\varphi_N = -\sqrt{1 - t^2} \sum_{n=1}^N \frac{a_n}{n} U_{n-1}$'dir ve dolayısıyla @prop:siec-chebyshev gereğince $T\varphi_N = \sum_{n=1}^N \frac{a_n}{n} T_n$'dir. $T_n' = nU_{n-1}$'den $(T\varphi_N)' = \sum_{n=1}^N a_n U_{n-1} = Tg_N$ elde ederiz. Buradan
$$ (T\varphi_N)(x) - (T\varphi_N)(y) = \int_y^x (Tg_N)(v) \, dv . $$
$N \to \infty$ alın. Cauchy-Schwarz eşitsizliği gereğince
$$ |\varphi - \varphi_N| \le \int_{-1}^1 |g - g_N| \, dt \le \sqrt\pi \, \lVert g - g_N \rVert_{\mathcal{L}} \to 0 . $$ {#eq:siec-partial-sums}
Demek ki $\mathcal{L}$'de $T\varphi_N \to T\varphi$ ve $Tg_N \to Tg$'dir ve formül $\varphi$ ve $g$ için, hemen hemen her $x$ ve $y$ için geçerlidir. İki fonksiyon da yerel Hölder süreklidir, dolayısıyla $T\varphi$ ve $Tg$ esas değerdir ve süreklidir (@lem:siec-principal-value). O zaman formül bütün $x$ ve $y$'ler için geçerlidir ve türevini alabiliriz.

*Madde 2.* @eq:siec-root-derivative içindeki fonksiyon $\mathcal{L}$'dedir. Demek ki madde 1 ve @prop:siec-chebyshev, @eq:siec-hypersingular eşitliğini verir.

*Madde 3.* Madde 1 gereğince bir $\varphi \in \mathcal{D}$ fonksiyonu ancak ve ancak $g = \varphi'$, $Tg = f$'yi sağlıyorsa bir çözümdür. Ayrıca $\int_{-1}^1 g \, dt = \varphi(1) - \varphi(-1) = 0$'dır. @thm:siec-finite-hilbert gereğince iki özelliği de olan tam olarak bir $g \in \mathcal{L}$ vardır: $g = \frac{1}{\sqrt{1 - t^2}} \sum_n f_n T_{n+1}$; ve bu, yerel Hölder süreklidir. O zaman $\varphi(x) = \int_{-1}^x g \, dt$, $\mathcal{D}$'dedir ve tek çözümdür. @eq:siec-root-derivative gereğince @eq:siec-hypersingular-solution serisinin kısmi toplamları, 1. maddedeki $\varphi_N$ fonksiyonlarıdır ve @eq:siec-partial-sums gereğince düzgün yakınsarlar.
:::

Logaritmanın tersine burada istisnai uzunluk, $T$'nin tersine de serbest sabit yoktur. $\varphi(\pm 1) = 0$ koşulu onu ortadan kaldırmıştır. Başka bir aralık üzerinde $\frac{1}{(t - x)^2}$ çekirdeği yalnızca bir çarpan alır.

## Üç operatör

Önceki kısımların üç çekirdeği birlikte bir bütündür (@fig:siec-map). Bu parça Kısım 7.6'yı kullanır. Onu atlayan bir okur, $L$'yi kullanmayan sonraki parçaya geçebilir. @eq:siec-hypersingular-equation denkleminin sol tarafı için $N\varphi$ yazın. $\mathcal{D}$'deki fonksiyonlar için
$$ \frac{d}{dx} L = T , \qquad \frac{d}{dx} T = N , \qquad T = L \, \frac{d}{dx} , \qquad N = T \, \frac{d}{dx} . $$ {#eq:siec-three}
Birinci eşitlik @prop:siec-log-chebyshev içindeki madde 2'dir, ikinci ve dördüncü eşitlik yukarıdaki 1. maddedir. Üçüncüsü için $\frac{\varphi(t)}{t - x}$'i, $\log|t - x|$ ters türeviyle, kısmi integrasyonla integralleyin.

| Operatör | Çekirdek | Gönderilen | Görüntü | Sıfır uzayı |
|---|---|---|---|---|
| $L$ | $-\frac1\pi \log \vert x - t \vert$ | $\frac{T_n}{\sqrt{1 - t^2}}$, $n \ge 1$ | $\frac1n T_n$ | $\{0\}$, ama 4 uzunluğu için bir doğru |
| $T$ | $\frac{1}{\pi(t - x)}$ | $\frac{T_n}{\sqrt{1 - t^2}}$ | $U_{n-1}$ | bir doğru |
| $N$ | $\frac{1}{\pi(t - x)^2}$ | $\sqrt{1 - t^2} \, U_n$ | $-(n + 1)U_n$ | $\{0\}$ |

$L$ operatörü fonksiyonları bir türev kadar pürüzsüzleştirir, $T$ mertebeyi korur ve $N$, birinci mertebeden bir diferansiyel operatör gibi, bir türev yitirtir. $L$'li denklemin birinci tür ve kompakt operatörlü olmasının nedeni budur. $N$'li denklem için $\varphi(\pm 1) = 0$ koşulu probleme aittir.

::: figure fig:siec-map {fig=n24-siec-map width=0.72}
$L$, $T$ ve $N$ operatörleri. $\frac{d}{dx}$ türevi onları, değerlerin tarafında ve yoğunlukların tarafında birleştirir. Çarpanlar, $n$. Chebyshev polinomuna ne olduğunu gösterir.
:::

## Açıklık ve gerilme

::: example ex:siec-crack (Sabit basınç)
Yüzlerdeki gerilme $-p$'dir. @eq:siec-stress ve @eq:siec-finite-part-derivative gereğince $\delta$ açıklığı $\kappa N\delta = -p$'yi çözer. Sabit $p$ için $U_0 = 1$ ve $N\sqrt{1 - x^2} = -1$'i kullanırız:
$$ \delta(x) = \frac p\kappa \sqrt{1 - x^2} . $$ {#eq:siec-opening-shape}
Çatlak bir elips olacak biçimde açılır (@fig:siec-crack). $x > 1$ için @eq:siec-stress formülünün tekilliği yoktur. @eq:plem-root gereğince $\frac1\pi \int_{-1}^1 \frac{\sqrt{1 - t^2}}{t - x} \, dt$ integrali orada $\sqrt{x^2 - 1} - x$'tir. Bunun türevi $\frac1\pi \int \frac{\sqrt{1 - t^2}}{(t - x)^2} \, dt$'dir. Demek ki
$$ \sigma(x) = p \, \Big( \frac{x}{\sqrt{x^2 - 1}} - 1 \Big) , \qquad \sigma(1 + d) = \frac{p}{\sqrt{2d}} + O(1) \quad (d \to 0+) . $$ {#eq:siec-stress-ahead}
:::

::: figure fig:siec-crack {fig=n24-siec-crack width=0.95}
Solda: sabit bir basınç için çatlağın iki yüzü. Açıklık çok büyütülerek çizilmiştir. Sağda: eksen üzerinde, ucun önünde $\frac{\sigma(x)}{p}$ gerilmesi ve $\frac{1}{\sqrt{2(x - 1)}}$ ilk terimi.
:::

Uçta modeldeki gerilme, basınç ne kadar küçük olursa olsun, sonsuzdur. Demek ki en büyük gerilmenin malzemenin dayanımından fazla olup olmadığı sorulamaz. Mühendisler $\frac{1}{\sqrt{2\pi d}}$'nin önündeki çarpanı, *gerilme şiddeti çarpanı*nı kullanır. Burada bu $p\sqrt\pi$'dir. $-h$'den $h$'ye giden bir çatlak için $\delta(x) = h \, \delta_1(\frac xh)$ ölçeklemesi, örnekteki $\delta_1$ ve $\sigma_1$ ile, $\sigma_1(\frac xh)$ gerilmesini verir. Ucun yakınında bu $p\sqrt{\frac{h}{2d}}$'dir. Aynı basınç altında uzun bir çatlak, kısa bir çatlaktan daha tehlikelidir.

İlk terim yalnızca uca yakınken iyi bir yaklaşımdır:

| $x$ | 1.01 | 1.1 | 1.5 | 2 |
|---|---|---|---|---|
| $\sigma(x)/p$ | 6.1240 | 1.4004 | 0.3416 | 0.1547 |
| $1/\sqrt{2(x - 1)}$ | 7.0711 | 2.2361 | 1.0000 | 0.7071 |

::: algorithm alg:siec-crack (Chebyshev polinomlarıyla hipertekil bir denklem)
Girdi: `f` sağ tarafı ve katsayıların `n` sayısı. `Sines` fonksiyonu @alg:siec-airfoil içindekidir. Çıktı: $N\varphi = f$'nin $\varphi = \sqrt{1 - x^2} \sum_k c_k U_k$ çözümünün $c_k$ katsayıları. Bu, `examples/N24/singular` paketinin `Crack` fonksiyonudur.

```go file=examples/N24/singular/singular.go region=crack
c := Sines(f, n)
for k := range c {
    c[k] /= -float64(k + 1)
}
return c
```
:::

$p(x) = e^x$ basıncı ve $\kappa = 1$ için program $f = -e^x$ ile çağrılır. $x = -0.5$, 0 ve 0.5'te 0.7480, 1.0865 ve 1.2088 açıklıklarını verir. Çatlak, basıncın daha büyük olduğu tarafta daha geniştir. 1, 2, 4 ve 6 katsayıyla 0.5'teki değer 0.866025, 1.202194, 1.209323 ve 1.208795'tir.

::: check chk:siec-hypersingular
1. $N \big( x\sqrt{1 - x^2} \big)$'yi hesaplayın.
2. $\varphi(t) = 1 - |t|$, $\mathcal{D}$'de midir? $x = 0$'da ne bozulur?
3. Çatlaktaki basınç $p(x) = p_0 + p_1 x$'tir. $\delta$'yı bulun. Hangi $p_1$ için her yerde $\delta \ge 0$'dır; yani yüzler birbirine değmez?
:::
