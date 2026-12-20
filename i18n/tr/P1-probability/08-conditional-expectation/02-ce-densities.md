---
title: Koşullu yoğunluklar
source: content/P1-probability/08-conditional-expectation/02-ce-densities.md
source_hash: "77d9841b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki otobüs bir durağa gelir. Birincisi $X$ anında, ikincisi $Y > X$ anında gelir. $X$ ile $Y - X$ aralığının hızı 1 olan bağımsız üstel süreler olduğunu varsayın (@def:exponential-law). O zaman yoğunluklarının çarpımı olan $e^{-x} e^{-(y - x)}$, $(X, Y)$ ikilisine, başka yerde 0 olan şu ortak yoğunluğu verir:
$$ f_{X,Y}(x, y) = e^{-y} \quad \text{şu değerler için: } 0 < x < y , $$
Birinci otobüsü $X = 1$ anında görüyorsunuz. Şimdi $Y$'nin dağılımı nedir?

@def:conditional-pmf burada uygulanamaz. $\{X = 1\}$ olayının olasılığı 0'dır, bu yüzden $\mathbb{P}(Y \le y \mid X = 1)$ bir $\frac00$ bölümüdür. Ama bir saat hiçbir zaman tam bir anı ölçmez. Yalnızca $X$'in kısa bir $[x, x + h]$ aralığında olduğunu bildiğinizi varsayın. Bu olayın olasılığı pozitiftir ve $y > x + h$ için Bölüm 2'nin tanımı şunu verir:
$$ \mathbb{P}(Y \le y \mid x \le X \le x + h) = \frac{\int_x^{x+h} \int_s^y e^{-t} \, dt \, ds}{\int_x^{x+h} \int_s^\infty e^{-t} \, dt \, ds} = \frac{e^{-x}(1 - e^{-h}) - h e^{-y}}{e^{-x}(1 - e^{-h})} = 1 - \frac{h}{1 - e^{-h}} \, e^{-(y - x)} . $$
$h \to 0$ iken $\frac{h}{1 - e^{-h}}$ çarpanı 1'e, olasılık ise $1 - e^{-(y - x)}$'e yakınsar. Bu limit, modelin vaat ettiği gibi, $x$ ile hızı 1 olan bir üstel sürenin toplamının dağılım fonksiyonudur. Yoğunluğu $y > x$ için $e^{-(y - x)}$'tir.

Bunu $X = x$ doğrusu üzerindeki ortak yoğunlukla karşılaştırın. $y \mapsto f_{X,Y}(x, y) = e^{-y}$ dilimi doğru biçimdedir, ama alanı $\int_x^\infty e^{-y} \, dy = e^{-x}$'tir, 1 değil. Bu alan, marjinal yoğunluk $f_X(x)$'tir (@def:marginal). Dilimi alanına bölün, yukarıdaki limit olan $e^{-y}/e^{-x} = e^{-(y - x)}$'i elde edersiniz. @fig:ce-slice kesimi ve yeniden ölçeklemeyi gösteriyor.

::: figure fig:ce-slice {fig=p1-conditional-slice width=1}
Yeniden ölçeklenmiş bir dilim olarak koşullu yoğunluk. (a) $0 < x < y$ bölgesinde ortak yoğunluk $e^{-y}$, büyük olduğu yerde daha koyu, ve $x = 1$ kesimi. (b) $y > 1$ için $e^{-y}$ dilimi (gri) $f_X(1) = e^{-1}$ alanına sahiptir. Bu alana bölününce, alanı 1 olan koşullu yoğunluk $e^{-(y-1)}$ (renkli) olur.
:::

## Tanım

::: definition def:conditional-density (Koşullu yoğunluk)
$(X, Y)$ ikilisinin $f_{X,Y}$ ortak yoğunluğu olsun (@def:joint-density) ve $x$, $0 < f_X(x) < \infty$ olan bir nokta olsun. $Y$'nin $X = x$ verildiğinde **koşullu yoğunluk**u (conditional density) şu fonksiyondur:
$$ f_{Y \mid X}(y \mid x) = \frac{f_{X,Y}(x, y)}{f_X(x)} . $$
Doğrunun bir $B$ kümesi için $\mathbb{P}(Y \in B \mid X = x) = \int_B f_{Y \mid X}(y \mid x) \, dy$ yazarız.
:::

Son satır bir tanımdır, teorem değildir: sol tarafın Bölüm 2'den gelen bir anlamı yoktur. Kısa aralıklarla yapılan hesap tanımın nedenidir ve $f_{X,Y}$, $X = x$ doğrusunun yakınında sürekli olduğu sürece aynı hesap işler (@exr:ce-slice-limit). “$X = x$ verildiğinde” sözlerinin neden bu özeni gerektirdiğini Kısım 6 gösterir.

::: proposition prop:ce-conditional-density (Koşullu yoğunluk bir yoğunluktur)
$0 < f_X(x) < \infty$ olsun, burada $f_X(x) = \int f_{X,Y}(x, y) \, dy$. O zaman $f_{Y \mid X}(\cdot \mid x) \ge 0$ ve $\int_{-\infty}^{\infty} f_{Y \mid X}(y \mid x) \, dy = 1$.
:::

::: proof
Negatif olmayan bir sayının pozitif bir sayıya bölümü negatif değildir ve $\int f_{Y \mid X}(y \mid x) \, dy = \frac{1}{f_X(x)} \int f_{X,Y}(x, y) \, dy = \frac{f_X(x)}{f_X(x)} = 1$.
:::

::: lean prop:ce-conditional-density
:::

Kısım 1'in formülleri toplamların yerine integrallerle geçerlidir. Çarpma kuralı $f_{X,Y}(x, y) = f_X(x) \, f_{Y \mid X}(y \mid x)$'tir. Bunu $x$ üzerinden integre edin, yoğunluklar için toplam olasılık kuralını elde edersiniz:
$$ f_Y(y) = \int_{-\infty}^{\infty} f_{Y \mid X}(y \mid x) \, f_X(x) \, dx , $$
Bölerek de $f_Y(y) > 0$ için Bayes kuralını elde edersiniz: $f_{X \mid Y}(x \mid y) = f_{Y \mid X}(y \mid x) \, f_X(x) / f_Y(y)$. Bir kez daha, bir model çoğu zaman önce $f_X$ ve $f_{Y \mid X}$ verir ve çarpma kuralı ortak yoğunluğu kurar.

::: example ex:ce-density-examples (Koşullu yoğunluklar)
1. İki otobüs: $x > 0$ için $f_X(x) = e^{-x}$ ve $y > x$ için $f_{Y \mid X}(y \mid x) = e^{-(y - x)}$. Öbür yönde, $y > 0$ için $f_Y(y) = \int_0^y e^{-y} \, dx = y e^{-y}$, bu yüzden $0 < x < y$ için $f_{X \mid Y}(x \mid y) = \frac{e^{-y}}{y e^{-y}} = \frac1y$. İkinci otobüsün $y$ anında geldiği bilindiğinde, birincisi $(0, y)$ aralığında düzgün dağılmış bir anda gelmiştir.
2. Birim daire içinde düzgün seçilen bir noktanın daire üzerindeki yoğunluğu $\frac1\pi$'dir. $X$ onun birinci koordinatı olsun. O zaman $(-1, 1)$ üzerinde $f_X(x) = \frac2\pi \sqrt{1 - x^2}$'dir ve $X = x$ verildiğinde ikinci koordinat $\big(-\sqrt{1 - x^2}, \sqrt{1 - x^2}\big)$ kirişi üzerinde düzgündür.
3. $X$ ve $Y$ yoğunlukları olan bağımsız değişkenlerse, $f_{X,Y}(x, y) = f_X(x) f_Y(y)$ (@thm:independence-product-density) ve $f_{Y \mid X}(y \mid x) = f_Y(y)$'dir.
:::

İşte bir karşı örnek. $X$, $(0, 1)$ üzerinde düzgün olsun ve $Y = X$ olsun. İkilinin bütün kütlesi karenin köşegeni üzerindedir, alanı 0 olan bir kümedir. Bu yüzden ikilinin ortak yoğunluğu yoktur ve @def:conditional-density uygulanamaz. Yine de cevap açıktır: $X = x$ verildiğinde $Y$ değişkeni $x$ sayısıdır. Kısım 6, bu durumu da kapsayan bir tanım verir.

## Karma ikililer ve Bayes kuralı

Koşul olarak aldığımız değişken sürekli, öbürü kesikli olabilir. Aynı kurallar, bir tarafta toplam, öbür tarafta integral ile geçerlidir. İşte klasik bir durum. Bir madenî paranın tura gelme olasılığı $P$ bilinmiyor ve bilgisizliğimizi $(0, 1)$ üzerinde düzgün bir $P$ ile modelliyoruz. $P = p$ verildiğinde parayı $n$ kez atıyoruz ve tura sayısı $K$, $n$ denemeli ve $p$ olasılıklı binom dağılımına sahiptir. $n$ atışın hepsinin tura geldiğini varsayın. Toplam olasılık kuralıyla şu bulunur:
$$ \mathbb{P}(K = n) = \int_0^1 p^n \, dp = \frac{1}{n + 1} , $$
Bayes kuralıyla $K = n$ verildiğinde $P$'nin koşullu yoğunluğu $(0, 1)$ üzerinde $p^n \cdot 1 / \frac{1}{n+1} = (n + 1) p^n$'dir. Sonraki atış şu koşullu olasılıkla turadır:
$$ \int_0^1 p \, (n + 1) p^n \, dp = \frac{n + 1}{n + 2} . $$
Üst üste on tura geldikten sonra, hakkında hiçbir şey bilmediğimiz bir para $\frac{11}{12}$ olasılıkla tura verir.

## Bir değer verildiğinde koşullu beklenen değer

::: definition def:ce-value-density (Bir değer verildiğinde koşullu beklenen değer, yoğunlukla)
$(X, Y)$ ikilisinin bir ortak yoğunluğu olsun ve $0 < f_X(x) < \infty$ olsun. $\int |y| \, f_{Y \mid X}(y \mid x) \, dy < \infty$ ise $Y$'nin $X = x$ verildiğinde koşullu beklenen değeri şudur:
$$ \mathbb{E}[Y \mid X = x] = \int_{-\infty}^{\infty} y \, f_{Y \mid X}(y \mid x) \, dy . $$
:::

Kısım 1'deki gibi sonuç, $x$'in bir $g(x) = \mathbb{E}[Y \mid X = x]$ fonksiyonudur: $Y$'nin $X$ üzerine regresyon fonksiyonu. İki otobüs için $\mathbb{E}[Y \mid X = x] = \int_x^\infty y e^{-(y - x)} \, dy = x + 1$: birinci otobüs ne zaman gelirse gelsin, ikinci otobüs ortalama bir birim sonra gelir. Ayrıca $\mathbb{E}[X \mid Y = y] = \frac{y}{2}$, yani $(0, y)$ aralığının orta noktasıdır.

::: example ex:ce-disc-regression (Daire içinde eksenin üstündeki yükseklik)
$(X, Z)$ noktası birim daire içinde düzgün olsun ve $Y = |Z|$ onun yatay eksene uzaklığı olsun. $X = x$ verildiğinde $Z$ kiriş üzerinde düzgündür, bu yüzden $Y$, $\big[0, \sqrt{1 - x^2}\big]$ üzerinde düzgündür. Dolayısıyla şu bulunur:
$$ \mathbb{E}[Y \mid X = x] = \frac{\sqrt{1 - x^2}}{2} \quad \text{şu değerler için: } -1 < x < 1 . $$
Regresyon fonksiyonu, @fig:ce-regression içindeki resmin gösterdiği gibi, yüksekliği $\frac12$ olan yarım bir elipstir.
:::

Regresyon fonksiyonunu veride nasıl görürsünüz? Bir $(x_i, y_i)$ nokta bulutunda aynı $x$'e sahip iki nokta yoktur, bu yüzden bir $x$ noktasında $y_i$'lerin ortalamasını alamazsınız. Ama $x_i$'leri kısa bir aralığa, yani bir kutuya düşen noktaların $y_i$'lerinin ortalamasını alabilirsiniz. Çok nokta ve kısa kutularla, kutu ortalamaları eğriyi izler. `examples/P1/condmean` Go paketi bunu daire için yapar. $[-1, 1]$ aralığını $k$ kutuya böler ve her örnek için $y$'yi $x$'in kutusunun toplamına ekler:

```go file=examples/P1/condmean/condmean.go region=binning
sum := make([]float64, k)
cnt := make([]int, k)
for i := 0; i < n; i++ {
    x, y := Sample(rng)
    j := int((x + 1) / 2 * float64(k)) // the bin of x
    if j == k {
        j = k - 1 // x = 1 goes to the last bin
    }
    sum[j] += y
    cnt[j]++
}
```

$Y$'nin bir $[a, b)$ kutusu üzerindeki tam ortalaması, @exr:ce-binning-sim gereğince $\mathbb{E}[Y \mid a \le X < b] = \int_a^b (1 - x^2) \, dx \big/ \big(2 \int_a^b \sqrt{1 - x^2} \, dx\big)$'dir. $10^5$ nokta, 10 kutu ve sabit bir tohumla program, dairenin sağ yarısı için şunu yazdırır; sol yarı da benzerdir.

| kutu | nokta | kutu ortalaması | tam kutu ortalaması | merkezde $g$ |
| --- | --- | --- | --- | --- |
| $[0, 0.2)$ | 12536 | 0.4957 | 0.4967 | 0.4975 |
| $[0.2, 0.4)$ | 12189 | 0.4780 | 0.4762 | 0.4770 |
| $[0.4, 0.6)$ | 11060 | 0.4320 | 0.4324 | 0.4330 |
| $[0.6, 0.8)$ | 8959 | 0.3577 | 0.3571 | 0.3571 |
| $[0.8, 1)$ | 5185 | 0.2277 | 0.2283 | 0.2179 |

Kutu ortalamaları tam kutu ortalamalarıyla yaklaşık $0.002$ kadar uyuşur. Bu, 10 000 noktanın ortalamasının rastgele hatasının büyüklüğüdür. Son kutuda tam kutu ortalaması, merkezdeki $g$ değerinden $0.01$ kadar farklıdır, çünkü $g$, $x = 1$ yakınında hızla bükülür. Bu yüzden kutular, $g$'nin hızlı değiştiği yerde kısa, ama çok nokta içerecek kadar uzun olmalıdır.

::: figure fig:ce-regression {fig=p1-regression-curve width=1}
Bir nokta bulutundan geçen regresyon fonksiyonu. $(X, \pm Y)$ birim daire içinde düzgün olmak üzere 600 nokta $(X, Y)$. $\mathbb{E}[Y \mid X = x] = \frac12 \sqrt{1 - x^2}$ eğrisi (renkli) ve $Y$'nin $X$'in 10 kutusu üzerindeki ortalamaları (kareler). $X = x$ verildiğinde noktalar 0'dan çembere kadar eşit yayılır.
:::

::: pitfall pit:ce-density-not-probability (Koşullu yoğunluk bir olasılık değildir)
$f_{Y \mid X}(y \mid x)$, $y$ cinsinden bir yoğunluktur, olasılığı 0 olan $\{Y = y\}$ olayının olasılığı değildir. 1'den büyük olabilir: dairede $X = 0.99$ verildiğinde, $\big[0, \sqrt{1 - 0.99^2}\big] \approx [0, 0.14]$ üzerindeki düzgün dağılımın yoğunluğu yaklaşık 7'dir. Desteğe de dikkat edin. Otobüs örneğinde $y < x$ için $f_{Y \mid X}(y \mid x) = 0$'dır ve $f_X(x)$, tüm $y > 0$ üzerinden değil, yalnızca $y > x$ üzerinden alınan integraldir.
:::

::: check chk:ce-densities
1. $0 < y < x < 1$ için $f_{X,Y}(x, y) = 2$ olsun. $f_X$, $f_{Y \mid X}(\cdot \mid x)$ ve $\mathbb{E}[Y \mid X = x]$'i bulun.
2. $X$, $(0, 1)$ üzerinde düzgün olsun ve $X = x$ verildiğinde $Y$, $(0, x)$ üzerinde düzgün olsun. $f_{X,Y}$'yi yazın ve $f_Y$'yi bulun.
3. Tura olasılığı düzgün olan para örneğinde, $n = 1$ ve $k = 0, 1$ için $\mathbb{P}(K = k)$'yı bulun.
:::
