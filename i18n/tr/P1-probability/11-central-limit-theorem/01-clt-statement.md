---
title: Teoremin söylediği
source: content/P1-probability/11-central-limit-theorem/01-clt-statement.md
source_hash: "b3f20088"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$X_1, X_2, \ldots$, ortalaması $\mu$ ve varyansı $\sigma^2$ olan bağımsız ve aynı dağılımlı rastgele değişkenler olsun. Burada $0 < \sigma^2 < \infty$ olsun ve $S_n = X_1 + \cdots + X_n$ olsun. Doğrusallık ve bağımsız değişkenlerin toplamının varyansı kuralı (@thm:variance-of-sum) gereğince şu eşitlikler vardır:
$$ \mathbb{E}[S_n] = n\mu , \qquad \operatorname{Var}(S_n) = n\sigma^2 . $$
$S_n$'nin dağılımı $n\mu$ gibi sağa kayar ve $\sigma\sqrt n$ gibi yayılır. Biçimini görmek için bu iki etkiyi de geri almalıyız.

## Standartlaştırılmış toplam

::: definition def:standardized-sum (Standartlaştırılmış toplam)
$X_1, X_2, \ldots$, ortalaması $\mu$ ve varyansı $\sigma^2 \in (0, \infty)$ olan bağımsız ve aynı dağılımlı değişkenler olsun ve $S_n = X_1 + \cdots + X_n$ olsun. Şu $Z_n$ değişkenine **standartlaştırılmış toplam** (standardized sum) denir:
$$ Z_n = \frac{S_n - n\mu}{\sigma \sqrt n} = \frac{\sqrt n \, (\overline{X}_n - \mu)}{\sigma} . $$ {#eq:clt-standardized}
:::

::: lean def:standardized-sum
:::

$S_n - n\mu = n(\overline{X}_n - \mu)$ olduğu için iki biçim eşittir. $aX + b$ için ortalama ve varyans kuralları (@prop:variance-formula) şunu verir:
$$ \mathbb{E}[Z_n] = \frac{\mathbb{E}[S_n] - n\mu}{\sigma\sqrt n} = 0 , \qquad \operatorname{Var}(Z_n) = \frac{\operatorname{Var}(S_n)}{\sigma^2 n} = 1 . $$
Demek ki her $Z_n$'nin ortalaması 0 ve varyansı 1'dir. Bunlar standart normal dağılımınkilerle aynıdır. Merkezî limit teoremi, $Z_n$'nin bütün dağılımının standart normal dağılıma yaklaştığını söyler:
$$ \mathbb{P}(Z_n \le x) \to \Phi(x) \quad \text{şu gerçek sayıların her biri için: } x , $$ {#eq:clt-limit}
burada $\Phi$, standart normal dağılım fonksiyonudur (@def:standard-normal-cdf). Bölüm 10'un diliyle, $Z_n$ bir standart normal değişkene dağılımda yakınsar. @sec:clt-mgf-proof kısmı bunu $X_1$'in 0 civarında bir moment üreten fonksiyonu olduğunda ispatlar (@thm:clt-mgf). @sec:clt-general kısmı ise teoremi yalnızca sonlu varyansla ifade eder (@thm:clt).

Koşullar azdır. Değişkenler bağımsız olmalı, aynı dağılıma sahip olmalı ve varyansları sonlu olmalıdır. $X_1$'in dağılımı hakkında başka hiçbir şey önemli değildir: kesikli ya da sürekli, simetrik ya da çarpık olabilir. Standartlaştırma yoluyla yalnızca $\mu$ ve $\sigma$ işin içine girer.

## Normal yaklaşım

Uygulamada @eq:clt-limit ifadesini tersinden okuruz. Büyük bir $n$ ve $a < b$ sayıları için şu yaklaşık eşitlik geçerlidir:
$$ \mathbb{P}(a < S_n \le b) = \mathbb{P}\Big(\frac{a - n\mu}{\sigma\sqrt n} < Z_n \le \frac{b - n\mu}{\sigma\sqrt n}\Big) \approx \Phi\Big(\frac{b - n\mu}{\sigma\sqrt n}\Big) - \Phi\Big(\frac{a - n\mu}{\sigma\sqrt n}\Big) . $$ {#eq:clt-approx}
Bu, kesin dağılımını hesaplamanın zor olabileceği $n$ değişkenin toplamı hakkındaki bir soruyu $\Phi$'nin iki değerine dönüştürür. Üç değeri hatırlamaya değer: $\Phi(1) - \Phi(-1) \approx 0.683$, $\Phi(1.96) - \Phi(-1.96) \approx 0.95$ ve $\Phi(3) - \Phi(-3) \approx 0.997$. Bir toplam, yaklaşık üç seferde iki kez ortalamasına en çok bir standart sapma uzaklıktadır; en çok üç standart sapma uzaklıkta olması ise neredeyse her zaman gerçekleşir.

::: example ex:clt-dice-600 (Çözümlü bir örnek: 600 zar)
600 hilesiz zar atın. Bir zar için $\mu = 3.5$ ve $\sigma^2 = \frac{35}{12}$ olur, bu yüzden toplamın ortalaması 2100, standart sapması $\sqrt{600 \cdot 35/12} = \sqrt{1750} \approx 41.83$'tür. Toplamın en az 2150 olma olasılığı nedir?

2150 değeri, ortalamanın $\frac{50}{41.83} \approx 1.195$ standart sapma üstündedir. @eq:clt-approx gereğince şu yaklaşım vardır:
$$ \mathbb{P}(S_{600} \ge 2150) \approx 1 - \Phi(1.195) \approx 0.116 . $$
Toplamın dağılımının tekrarlı evrişimle bulunduğu kesin bir hesap $0.1184$ verir. Yaklaşımın hatası yaklaşık $0.002$'dir ve @sec:clt-uses bunu nasıl küçülteceğinizi gösterir.

Zayıf yasayla karşılaştırın. @ex:lln-dice örneğinde Chebyshev eşitsizliği $\mathbb{P}(|S_{600} - 2100| \ge 300) \le 0.019$ vermişti. 300 değeri $7.17$ standart sapmadır ve normal yaklaşım $2(1 - \Phi(7.17)) \approx 7.4 \cdot 10^{-13}$ verir. Kesin değer $6.5 \cdot 10^{-13}$'tür. Chebyshev sınırı doğrudur ama gerçek değerin yaklaşık $10^{10}$ katıdır.
:::

## Biçim ve çarpıklık

@fig:clt-dice, dağılımı ortalamasına göre simetrik olan zarları göstermişti. Çarpık bir dağılımda yakınsama daha uzun sürer. $X_i$ ortalaması 1 olan üstel dağılımlı olsun (@def:exponential-law), yani $\mu = \sigma = 1$. $S_n$ toplamı, $x > 0$ için $\frac{x^{n-1} e^{-x}}{(n-1)!}$ gama yoğunluğuna sahiptir (@def:gamma-law). $Z_n = \frac{S_n - n}{\sqrt n}$ ise $\sqrt n \, g_n(n + \sqrt n z)$ yoğunluğuna sahiptir; burada $g_n$ bu gama yoğunluğudur. @fig:clt-exponential bunu çizer. $Z_n$'nin tepesi $z = -\frac{1}{\sqrt n}$ noktasındadır, yani 0'ın solundadır ve sağ kuyruk soldakinden daha uzundur. Her iki kusur da $n$ büyüdükçe azalır ama yavaş azalır.

::: figure fig:clt-exponential {fig=p1-clt-exponential width=1}
Ortalaması 1 olan $n$ üstel değişkenin standartlaştırılmış toplamı $Z_n$'nin yoğunluğu; $n = 1, 3, 10, 50$ için, standart normal yoğunluk $\varphi$ ile birlikte (kesikli çizgi). $n = 1$ için yoğunluk $z = -1$ noktasında 0'dan 1'e sıçrar. Diğer eğriler sağa doğru çarpıktır ve tepeleri $z = -\frac{1}{\sqrt n}$ noktasındadır. $\varphi$'ye en büyük uzaklıkları $0.161$, $0.070$ ve $0.028$'dir.
:::

Çarpıklığı üçüncü moment ölçer. $Y_i = \frac{X_i - \mu}{\sigma}$ ve $\gamma = \mathbb{E}[Y_1^3]$ olsun. O zaman $Z_n = \frac{1}{\sqrt n}(Y_1 + \cdots + Y_n)$ olur. Toplamın küpünü açın. Bir indisi yalnızca bir kez görünen $Y_i Y_j Y_k$ teriminin ortalaması 0'dır, çünkü değişkenler bağımsızdır ve her birinin ortalaması 0'dır (@thm:expectation-product-independent). Yalnızca $n$ tane $Y_i^3$ terimi kalır, bu yüzden şu eşitlik çıkar:
$$ \mathbb{E}[Z_n^3] = \frac{n\gamma}{n^{3/2}} = \frac{\gamma}{\sqrt n} . $$
Standart normal dağılımın üçüncü momenti 0'dır. Üstel dağılım için $\gamma = 2$'dir ve $Z_n$'nin çarpıklığı $\frac{2}{\sqrt n}$'dir. Bu değer $n = 50$ için $0.28$, $n = 10000$ için $0.02$'dir. Simetrik bir dağılım için $\gamma = 0$'dır ve yaklaşım en baştan daha iyidir. @sec:clt-berry-esseen bunu hata için bir sınıra dönüştürür.

::: pitfall pit:clt-not-the-data (Teorem toplamlar hakkındadır, veri hakkında değil)
Merkezî limit teoremi, veri çok olduğunda verinin normal olduğunu söylemez. 10 000 üstel bekleme süresinden oluşan bir örneklemin histogramı normal değil, üstel görünür. Teorem, örneklemden hesaplanan tek bir sayı, yani toplam ya da ortalama hakkındadır; bu sayı, bütün örneklemin birçok kez tekrarlanmasıyla ele alınır. Teorem ayrıca $S_n$'nin yakınsadığını da söylemez: $S_n$, $\sqrt n$ gibi yayılır ve bir limit dağılımı yoktur. Yalnızca standartlaştırılmış $Z_n$'nin vardır.
:::

::: check chk:clt-statement
1. $X_i$, olasılıkları $p$ ve $1 - p$ olan 1 ya da 0 olsun. $Z_n$'yi $S_n$, $n$ ve $p$ cinsinden yazın.
2. Bir gişedeki bekleme süreleri, ortalaması 2 dakika ve standart sapması 2 dakika olan bağımsız ve aynı dağılımlı değişkenlerdir. 100 müşterinin toplamda 230 dakikadan fazla beklemesi olasılığını yaklaşık olarak bulun.
3. Teorem neden $\sigma^2 > 0$ koşulunu ister?
:::
