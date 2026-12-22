---
title: Güçlü büyük sayılar yasası
source: content/P1-probability/10-laws-of-large-numbers/04-lln-strong-law.md
source_hash: "7acd565d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Zayıf yasa, sabit ve büyük her $n$ için $\overline{X}_n$ ortalamasının yüksek olasılıkla $\mu$'ye yakın olduğunu söyler. Deneyin tek bir koşusunun yerleştiğini söylemez. İlke olarak bir koşu, @ex:lln-typewriter örneğindeki daktilo gibi, giderek seyrekleşen zamanlarda $\mu \pm \varepsilon$ bandını tekrar tekrar terk edebilir. Güçlü yasa bunu dışlar: 1 olasılıkla $\overline{X}_1, \overline{X}_2, \ldots$ dizisi $\mu$'ye yakınsar. @fig:lln-running-mean ile uyuşan ifade budur; orada her koşu yerleşir.

## Teorem

::: theorem thm:strong-law (Güçlü büyük sayılar yasası)
$X_1, X_2, \ldots$, $\mathbb{E}[|X_1|] < \infty$ koşulunu sağlayan ve ortalaması $\mu$ olan bağımsız ve aynı dağılımlı rastgele değişkenler olsun. O zaman $\overline{X}_n$ hemen hemen kesin olarak $\mu$'ye yakınsar.
:::

::: lean thm:strong-law
:::

Kolmogorov bu teoremi 1930'da ispatladı. Genel ispat N6'nın araçlarını gerektirir ve orada verilir. Burada teoremi daha güçlü bir koşul altında, sınırlı bir dördüncü momentle ispatlayacağız. İspat kısadır ve olayların gösterge değişkenleri gibi sınırlı değişkenleri, ayrıca normal, üstel ve Poisson değişkenlerini kapsar.

::: theorem thm:strong-law-fourth-moment (Dördüncü momentli güçlü yasa)
$X_1, X_2, \ldots$ aynı $\mu$ ortalamasına sahip bağımsız rastgele değişkenler olsun ve bir $K$ sabiti için bütün $i$ değerlerinde $\mathbb{E}[(X_i - \mu)^4] \le K$ olsun. O zaman $\overline{X}_n$ hemen hemen kesin olarak $\mu$'ye yakınsar.
:::

::: proof
$Y_i = X_i - \mu$ olsun. Bu durumda $\mathbb{E}[Y_i] = 0$ ve $\mathbb{E}[Y_i^4] \le K$ olur. Ayrıca $T_n = Y_1 + \cdots + Y_n = S_n - n\mu$ olsun. @prop:exp-lower-moments gereğince $Y_i$'nin birinci, ikinci ve üçüncü mertebeden momentleri sonludur. $\mathbb{E}[T_n^4]$ değerini hesaplayalım. Dördüncü kuvveti açınca şu eşitlik çıkar:
$$ \mathbb{E}[T_n^4] = \sum_{i, j, k, l = 1}^{n} \mathbb{E}[Y_i Y_j Y_k Y_l] . $$
Tek bir terime bakın. Bir indis, örneğin $i$, diğer üçünden farklıysa $Y_i$, diğer üçünün çarpımından bağımsızdır ve terim $\mathbb{E}[Y_i] \, \mathbb{E}[Y_j Y_k Y_l] = 0$ olur (@thm:expectation-product-independent). Böylece yalnızca iki tür terim kalır. Birinci türde dört indis de eşittir: bu türden $n$ terim vardır ve her biri $\mathbb{E}[Y_i^4] \le K$'dir. İkinci türde indisler, değerleri farklı iki çift oluşturur; örneğin $i = k \ne j = l$. Dört yeri iki çifte ayırmanın 3 yolu, iki değeri sırayla seçmenin $n(n-1)$ yolu vardır, dolayısıyla bu türden $3n(n-1)$ terim vardır. Her biri $i \ne j$ için $\mathbb{E}[Y_i^2] \, \mathbb{E}[Y_j^2]$ değerindedir. Jensen eşitsizliğiyle (@thm:jensen) $\mathbb{E}[Y_i^2]^2 \le \mathbb{E}[Y_i^4] \le K$ olur, yani $\mathbb{E}[Y_i^2] \le \sqrt K$ ve terim en çok $K$'dir. Buradan şu sonuç çıkar:
$$ \mathbb{E}[T_n^4] \le nK + 3n(n-1)K \le 3n^2 K . $$
Şimdi $\varepsilon > 0$ sabitleyelim. Markov eşitsizliğini (@thm:markov-inequality) $T_n^4$'e uygularsak şunu buluruz:
$$ \mathbb{P}\big(|\overline{X}_n - \mu| > \varepsilon\big) = \mathbb{P}\big(T_n^4 > n^4 \varepsilon^4\big) \le \frac{3n^2 K}{n^4 \varepsilon^4} = \frac{3K}{\varepsilon^4 n^2} . $$
$\sum_n \frac{1}{n^2}$ serisi yakınsaktır, dolayısıyla her $\varepsilon > 0$ için $\sum_n \mathbb{P}(|\overline{X}_n - \mu| > \varepsilon) < \infty$ olur. @lem:lln-fast-convergence gereğince $\overline{X}_n$ hemen hemen kesin olarak $\mu$'ye yakınsar.
:::

::: lean thm:strong-law-fourth-moment
:::

Chebyshev eşitsizliği $\frac{\sigma^2}{n\varepsilon^2}$ sınırını verirdi ve $\sum \frac1n$ ıraksar. Dördüncü moment, serinin yakınsamasını sağlayan $\frac1n$ çarpanını kazandırır. @fig:lln-borel-cantelli bir koşu için mekanizmayı gösterir: ortalamanın $\mu \pm \varepsilon$ bandının dışında kaldığı $n$ zamanlarının sayısı sonludur.

::: figure fig:lln-borel-cantelli {fig=p1-borel-cantelli-strong width=1}
Hilesiz bir madenî paranın tek bir koşusu, $n$ logaritmik ölçekte 1'den 10 000'e kadar. (a) Tura oranı ve $\frac12 \pm 0.02$ bandı. Eksenin altındaki vurgulu çizgiler, oranın bandın dışında kaldığı $n$ zamanlarını işaretler. Bunlardan 931 tane vardır ve sonuncusu $n = N = 1511$ anında gelir. (b) Oranın $n$ anında bandın dışında olma olasılığı için iki sınır, logaritmik ölçekte. Chebyshev sınırı $\frac{625}{n}$ (gri) için toplam sonsuzdur. İspattaki $\frac{3K}{\varepsilon^4 n^2}$ sınırı için, $K = \frac{1}{16}$ ile (vurgulu), toplam sonludur. Bu sınır $n = 1083$'ten itibaren 1'in altındadır ve iki sınırın eşit olduğu $n = 1875$'ten sonra birinci sınırın altındadır.
:::

## Sıklıklar

Güçlü yasa, olasılığın sıklık anlamına kesin bir biçim verir. Bir deneyi bağımsız olarak tekrarlayın ve $A_i$, verilen bir sonucun $i$ numaralı denemede gerçekleşmesi olayı olsun; her $i$ için $\mathbb{P}(A_i) = p$ olsun. $\mathbf{1}_{A_i}$ gösterge değişkenleri bağımsızdır, $[0, 1]$ aralığında yer alır ve dolayısıyla $\mathbb{E}[(\mathbf{1}_{A_i} - p)^4] \le 1$ olur.

::: corollary cor:lln-frequency (Sıklıklar olasılıklara yakınsar)
$A_1, A_2, \ldots$ aynı $p$ olasılığına sahip bağımsız olaylar olsun ve $N_n$, $A_i$ olayının gerçekleştiği $i \le n$ değerlerinin sayısı olsun. O zaman $\frac{N_n}{n}$ hemen hemen kesin olarak $p$'ye yakınsar.
:::

::: proof
@thm:strong-law-fourth-moment teoremini $X_i = \mathbf{1}_{A_i}$ gösterge değişkenlerine, $\mu = p$ ve $K = 1$ ile uygulayın.
:::

::: lean cor:lln-frequency
:::

Bölüm 1'de olasılık aksiyomlarını, sıklık gibi davranan sayılar için kurallar olarak aldık. Bu sonuç çemberi kapatır: bu aksiyomlar üzerine kurulan modelde sıklıklar olasılıklara yakınsar. Gerçek dünyanın modele uyduğunu ispatlamaz. Modelin, tanımlamak için kurulduğu deneyimle tutarlı olduğunu gösterir.

Aynı argüman her denemenin bir fonksiyonuna da uygulanır. $g$ sınırlı olsun ve $X_1, X_2, \ldots$ bağımsız ve aynı dağılımlı olsun. O zaman hemen hemen kesin olarak $\frac1n \sum_{i \le n} g(X_i) \to \mathbb{E}[g(X_1)]$ olur. $g = \mathbf{1}_{(-\infty, x]}$ almak, Bölüm 3'teki ampirik dağılım fonksiyonunun her $x$ noktasında dağılım fonksiyonuna yakınsadığını gösterir.

::: example ex:lln-bits (Rastgele bir sayının basamakları)
$U$, $[0, 1)$ üzerinde düzgün dağılsın ve $U = 0.B_1 B_2 B_3 \ldots$ biçiminde 2 tabanında yazılsın. $B_1, B_2, \ldots$ bitleri bağımsızdır ve her biri $\frac12$ olasılıkla 1'dir: bu, Bölüm 2'deki yazı tura atma modelidir (@thm:cp-coin-tossing). @cor:lln-frequency gereğince, olasılığı 0 olan bir olayın dışındaki her $U$ için ilk $n$ bit içindeki birlerin oranı $\frac12$'ye yakınsar. Yani $[0, 1)$ içindeki hemen hemen her sayının 2 tabanındaki açılımında, limitte, birler sıfırlar kadar sıktır. Yine de $\frac13 = 0.010101\ldots$ bu özelliğe sahiptir, $\frac14 = 0.01000\ldots$ ise sahip değildir. Borel bu argümanı 1909'da bütün tabanlarda birden kullanarak hemen hemen her sayının normal olduğunu gösterdi (@exr:lln-borel-normal).
:::

::: pitfall pit:lln-almost-surely (Hemen hemen kesin, kesin demek değildir)
“Hemen hemen kesin”, “olasılığı 0 olan bir olayın dışında” demektir ve böyle bir olay boş olmak zorunda değildir. “Hep yazı” koşusu modelin olası bir sonucudur ve bu koşuda tura oranı 0'dır. Güçlü yasa, bütün bu kötü koşuların kümesinin olasılığının 0 olduğunu söyler. Ayrıca güçlü yasa bir hız vermez: $n$'nin ne kadar büyük olması gerektiğini söylemez. Hızlar ve hata çubukları için @sec:lln-weak-law ve @sec:lln-exponential-bounds kısımlarındaki sınırları kullanın.
:::

::: check chk:lln-strong-law
1. $X_i$ bağımsız ve aynı dağılımlı ve $[0, 1]$ üzerinde düzgün dağılımlı olsun. @thm:strong-law-fourth-moment için bir $K$ sabiti bulun.
2. İspatta $\mathbb{E}[Y_1^3 Y_2]$ ve $\mathbb{E}[Y_1^2 Y_2 Y_3]$ terimleri neden 0'a eşittir?
3. $X_i$ bağımsız ve aynı dağılımlı ve ortalaması 1 olan üstel dağılımlı olsun. $\frac1n \sum_{i \le n} X_i^2$ ifadesinin hemen hemen kesin limiti nedir?
:::
