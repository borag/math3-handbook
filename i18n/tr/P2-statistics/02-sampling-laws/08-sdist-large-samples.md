---
title: Büyük örneklemler
source: content/P2-statistics/02-sampling-laws/08-sdist-large-samples.md
source_hash: "30241a91"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki kısımlardaki kesin dağılımlar normal veri ister. Büyük bir örneklem için merkezî limit teoremi işimize yarar: sonlu varyansı olan her dağılım için $\frac{\sqrt n(\overline{X} - \mu)}{\sigma}$, $\mathcal{N}(0, 1)$'e yakındır. Ama $\sigma$ bilinmez ve onun yerine $S$ kullanırız. Oran yine $\mathcal{N}(0, 1)$'e yakın kalır mı? Bu soruya **Slutsky teoremi** (Slutsky's theorem) evet der ve delta yöntemi bu yanıtı $\overline{X}$'in pürüzsüz fonksiyonlarına genişletir. Dağılımda yakınsama için (@def:convergence-in-distribution) $\xrightarrow{d}$, olasılıkta yakınsama için (@def:convergence-in-probability) $\xrightarrow{\mathbb{P}}$ yazarız.

## Slutsky teoremi

::: theorem thm:sdist-slutsky (Slutsky teoremi)
$X_n \xrightarrow{d} X$ ve $Y_n \xrightarrow{\mathbb{P}} c$ olsun; burada $c$ bir sabittir. O zaman

1. $X_n + Y_n \xrightarrow{d} X + c$;
2. $Y_nX_n \xrightarrow{d} cX$;
3. $c \ne 0$ ise $\frac{X_n}{Y_n} \xrightarrow{d} \frac Xc$.
:::

::: proof
$F_n$ ve $F$, sırasıyla $X_n$ ve $X$'in dağılım fonksiyonları olsun. Bir dağılım fonksiyonunun en çok sayılabilir sayıda süreksizlik noktası vardır, bu yüzden her aralık $F$'nin süreklilik noktaları içerir.

Madde 1. $X + c$'nin dağılım fonksiyonu $x \mapsto F(x - c)$'dir. $x - c$, $F$'nin bir süreklilik noktası olsun ve $\varepsilon > 0$ öyle olsun ki $x - c \pm \varepsilon$ de süreklilik noktaları olsun. $X_n + Y_n \le x$ ve $|Y_n - c| \le \varepsilon$ ise $X_n \le x - c + \varepsilon$ olur. Bu yüzden
$$ \mathbb{P}(X_n + Y_n \le x) \le F_n(x - c + \varepsilon) + \mathbb{P}(|Y_n - c| > \varepsilon) . $$
Aynı biçimde, $X_n \le x - c - \varepsilon$ ve $|Y_n - c| \le \varepsilon$ koşulları $X_n + Y_n \le x$ sonucunu verir, bu yüzden
$$ \mathbb{P}(X_n + Y_n \le x) \ge F_n(x - c - \varepsilon) - \mathbb{P}(|Y_n - c| > \varepsilon) . $$
$n \to \infty$ iken $\mathbb{P}(|Y_n - c| > \varepsilon)$ olasılıkları 0'a yakınsar ve bu iki noktada $F_n \to F$ olur. $\mathbb{P}(X_n + Y_n \le x)$'in bütün yığılma noktaları $[F(x - c - \varepsilon), F(x - c + \varepsilon)]$ içinde yer alır. $\varepsilon$'u uygun değerlerle 0'a götürün; $F$'nin $x - c$ noktasındaki sürekliliği nedeniyle iki uç da $F(x - c)$'ye yakınsar.

Madde 2. Önce $X_n$'in olasılıkta sınırlı kaldığını gösteririz. $\eta > 0$ olsun ve $\pm M$, $F$'nin süreklilik noktaları olacak, ayrıca $F(-M) + 1 - F(M) < \eta$ sağlanacak biçimde bir $M > 0$ seçin. O zaman $\mathbb{P}(|X_n| > M) \le F_n(-M) + 1 - F_n(M)$ olur; bu, $\eta$'dan küçük bir sayıya yakınsar, dolayısıyla yeterince büyük bütün $n$ için $2\eta$'dan küçüktür. Şimdi $Y_nX_n = cX_n + (Y_n - c)X_n$ yazın. $\varepsilon > 0$ için
$$ \mathbb{P}(|(Y_n - c)X_n| > \varepsilon) \le \mathbb{P}(|X_n| > M) + \mathbb{P}\Big(|Y_n - c| > \frac{\varepsilon}{M}\Big) < 3\eta $$
olur; bu, yeterince büyük bütün $n$ için geçerlidir, bu yüzden $(Y_n - c)X_n \xrightarrow{\mathbb{P}} 0$. $c > 0$ için @prop:clt-affine gereğince $cX_n \xrightarrow{d} cX$ olur. $c = 0$ için bu açıktır, $c < 0$ için ise $-X_n \xrightarrow{d} -X$ dizisine uygulanan $c > 0$ durumundan çıkar. Madde 1'i, $X_n$ yerine $cX_n$ ve sabit olarak 0 ile uygularsak $Y_nX_n \xrightarrow{d} cX$ elde ederiz.

Madde 3. $y \mapsto \frac1y$ fonksiyonu $c \ne 0$ noktasında sürekli olduğundan $\frac{1}{Y_n} \xrightarrow{\mathbb{P}} \frac1c$ olur (@exr:sdist-slutsky-quotient). Madde 2'yi $\frac{1}{Y_n}$ ve $X_n$'e uygulayın.
:::

::: lean thm:sdist-slutsky
:::

Teorem, $Y_n$ için sabit bir limit ister. Limit rastgele olursa teorem geçersizdir: $Z$ standart normal olsun; $X_n = Z$ ve $Y_n = -Z$ dizilerinin ikisi de dağılımda $Z$'ye yakınsar, ama $X_n + Y_n = 0$ dağılımda $2Z$'ye yakınsamaz. Evgeny Slutsky sonucu 1925'te, rastgele dizilerin limitleri üzerine bir makalede yayımladı [@slutsky1925].

## Herhangi bir dağılımın studentlaştırılmış ortalaması

::: corollary cor:sdist-studentized-mean (Studentlaştırılmış ortalama yaklaşık olarak normaldir)
$X_1, X_2, \ldots$ b.a.d. olsun; ortalamaları $\mu$, varyansları $\sigma^2$ ve $0 < \sigma^2 < \infty$ olsun. O zaman
$$ \frac{\sqrt n(\overline{X}_n - \mu)}{S_n} \xrightarrow{d} \mathcal{N}(0, 1) . $$
:::

::: proof
Merkezî limit teoremi (@thm:clt) gereğince $Z_n = \frac{\sqrt n(\overline{X}_n - \mu)}{\sigma} \xrightarrow{d} Z$ olur; burada $Z$ standart normaldir. Sonra $S_n^2$ içindeki kareyi açın:
$$ S_n^2 = \frac{n}{n - 1} \Big(\frac1n \sum_{i=1}^n X_i^2 - \overline{X}_n^2\Big) . $$
$X_i^2$ değişkenleri b.a.d.'dir ve ortalamaları sonlu olup $\sigma^2 + \mu^2$'dir. Güçlü büyük sayılar yasası (@thm:strong-law) gereğince hemen hemen kesin olarak $\frac1n\sum_i X_i^2 \to \sigma^2 + \mu^2$ ve $\overline{X}_n \to \mu$ olur. Bu yüzden hemen hemen kesin olarak, dolayısıyla olasılıkta da $S_n^2 \to \sigma^2$ olur (@prop:as-implies-probability). $u \ge 0$ için $|\sqrt u - 1| \le |u - 1|$ olduğundan $\frac{S_n}{\sigma} \xrightarrow{\mathbb{P}} 1$ de olur. @thm:sdist-slutsky teoremindeki madde 3, $\frac{Z_n}{S_n/\sigma} \xrightarrow{d} Z$ verir ve bu oran studentlaştırılmış ortalamadır.
:::

::: lean cor:sdist-studentized-mean
:::

Bu sonuç, $t$ aralıklarının ve $t$ testlerinin normal dağılımdan başka birçok dağılım için de işlemesinin nedenidir. Büyük bir $n$ için $t(n - 1)$ ve $\mathcal{N}(0, 1)$ noktaları birbirine yakındır (@cor:sdist-t-limit) ve ikisi de studentlaştırılmış ortalamayı iyi betimler. Sonuç hız hakkında hiçbir şey söylemez. @fig:sdist-slutsky içindeki resim, çarpık veride hızın düşük olabileceğini gösterir.

::: figure fig:sdist-slutsky {fig=p2-sdist-slutsky width=1}
$n = 5, 20, 80$ büyüklüğündeki üstel örneklemler için studentlaştırılmış ortalama $\frac{\sqrt n(\overline{X} - \mu)}{S}$'nin dağılım fonksiyonu; her biri 40 000 simüle edilmiş örneklemden elde edildi. Kesikli eğri standart normal $\Phi$'dir. Dağılım sola çarpıktır, çünkü ortalaması küçük olan bir örneklemin $S$ değeri de genellikle küçüktür. $\Phi$'ye olan en büyük uzaklık 0.16, 0.07 ve 0.03'tür.
:::

Üstel dağılım için, $n = 20$ iken $\mathbb{P}(T \le -1.96)$ yaklaşık 0.09'dur; normal dağılımda bu değer 0.025'tir. Sol kuyruk fazla ağırdır; nedeni @fig:sdist-opening içinde gösterilmiştir: $\overline{X}$ ve $S$ birlikte hareket eder, bu yüzden küçük bir $\overline{X}$ küçük bir $S$'ye bölünür. Hata $\frac{1}{\sqrt n}$ gibi azalır.

## Delta yöntemi

İlgilenilen nicelik çoğu zaman ortalamanın bir fonksiyonudur. Bir Poisson sürecinin hızı $\frac1\mu$'dür; burada $\mu$ ortalama bekleme süresidir. Pozitif veride log dönüşümü yaygındır. $g(\overline{X})$'in yaklaşık dağılımını birinci mertebeden bir Taylor açılımıyla veren yönteme **delta yöntemi** (delta method) denir.

::: proposition prop:sdist-delta-method (Delta yöntemi)
$\sqrt n(Y_n - \theta) \xrightarrow{d} \mathcal{N}(0, \tau^2)$ olsun ve $g$, $\theta$ noktasında türevlenebilir olsun. O zaman
$$ \sqrt n\big(g(Y_n) - g(\theta)\big) \xrightarrow{d} \mathcal{N}\big(0, g'(\theta)^2\tau^2\big) . $$
$g'(\theta) = 0$ olduğunda limit 0 noktasıdır.
:::

::: proof
$y \ne \theta$ için $r(y) = \frac{g(y) - g(\theta)}{y - \theta} - g'(\theta)$ ve $r(\theta) = 0$ tanımlayın. $g$, $\theta$ noktasında türevlenebilir olduğundan $r$ bu noktada süreklidir ve her $y$ için şu eşitlik geçerlidir:
$$ g(y) - g(\theta) = \big(g'(\theta) + r(y)\big)(y - \theta) . $$
Önce $Y_n \xrightarrow{\mathbb{P}} \theta$ olduğunu gösterelim. Gerçekten, @thm:sdist-slutsky ispatının madde 2'sindeki sınır, $\sqrt n(Y_n - \theta)$'ye uygulandığında, yeterince büyük bütün $n$ için $\mathbb{P}(\sqrt n|Y_n - \theta| > M) < 2\eta$ olacak bir $M$ verir. $\sqrt n\,\varepsilon \ge M$ olduğunda $\mathbb{P}(|Y_n - \theta| > \varepsilon) \le \mathbb{P}(\sqrt n|Y_n - \theta| > M)$ olur. Sonra $r(Y_n) \xrightarrow{\mathbb{P}} 0$ olur: $\varepsilon > 0$ için, $|y - \theta| < \delta$ iken $|r(y)| < \varepsilon$ olacak bir $\delta > 0$ seçin; o zaman $\mathbb{P}(|r(Y_n)| \ge \varepsilon) \le \mathbb{P}(|Y_n - \theta| \ge \delta) \to 0$. Şimdi şu eşitlik geçerlidir:
$$ \sqrt n\big(g(Y_n) - g(\theta)\big) = \big(g'(\theta) + r(Y_n)\big) \cdot \sqrt n(Y_n - \theta) , $$
ve @thm:sdist-slutsky teoremindeki madde 2, $g'(\theta) + r(Y_n) \xrightarrow{\mathbb{P}} g'(\theta)$ çarpanıyla, $W \sim \mathcal{N}(0, \tau^2)$ olmak üzere $g'(\theta)W$ limitini verir. @thm:normal-affine gereğince $g'(\theta)W \sim \mathcal{N}(0, g'(\theta)^2\tau^2)$ olur.
:::

::: lean prop:sdist-delta-method
:::

$\theta$ yakınında $g$'nin grafiği teğetine yakındır ve $\theta$ çevresindeki dar bir dağılım grafiğin yalnızca bu kısmını görür. Teğet doğrusal bir dönüşümdür; normal bir dağılımı, standart sapması $|g'(\theta)|$ ile çarpılmış normal bir dağılıma götürür.

::: example ex:sdist-rate (Bir hızı kestirmek)
Sara bir durakta otobüsler arasındaki süreleri kaydediyor. Bunları hızı $\lambda$ olan b.a.d. üstel değişkenler olarak modelliyor; yani $\mu = \frac1\lambda$ ve $\sigma^2 = \frac{1}{\lambda^2}$. Hız için kestirimi $\frac{1}{\overline{X}}$'dir. Merkezî limit teoremi gereğince $\sqrt n(\overline{X} - \mu) \xrightarrow{d} \mathcal{N}(0, \sigma^2)$ olur ve $g(y) = \frac1y$ ile $g'(\mu) = -\frac{1}{\mu^2} = -\lambda^2$ bulunur. Delta yöntemi şunu verir:
$$ \sqrt n\Big(\frac{1}{\overline{X}} - \lambda\Big) \xrightarrow{d} \mathcal{N}\Big(0, \lambda^4 \cdot \frac{1}{\lambda^2}\Big) = \mathcal{N}(0, \lambda^2) . $$
$n = 50$ bekleme süresi ve 4 dakikalık ortalamayla kestirim dakikada 0.25 otobüstür; yaklaşık standart hata $\frac{0.25}{\sqrt{50}} \approx 0.035$'tir.
:::

## Örneklem kantili

Aynı fikir, büyük bir örneklem için örneklem kantilinin dağılımını verir. $F$ dağılımın dağılım fonksiyonu olsun ve $\xi_p = F^{-1}(p)$ onun $p$ mertebesindeki kantili olsun (@def:quantile-function). Örneklem kantili $\hat\xi_p$, $X_{(\lceil np \rceil)}$ sıra istatistiğidir (@def:desc-order-statistics).

::: proposition prop:sdist-quantile-asymptotic (Örneklem kantili yaklaşık olarak normaldir) {lean="none: Mathlib has no limit law of the sample quantile; needs the central limit theorem for binomial laws whose parameter changes with n"}
$X_1, X_2, \ldots$ dağılım fonksiyonu $F$ olan b.a.d. değişkenler olsun, $0 < p < 1$ olsun ve $F$'nin $\xi_p$ noktasında sürekli ve pozitif bir $f$ yoğunluğu bulunsun. O zaman
$$ \sqrt n(\hat\xi_p - \xi_p) \xrightarrow{d} \mathcal{N}\Big(0, \frac{p(1 - p)}{f(\xi_p)^2}\Big) . $$
:::

Önermeyi ispatsız veriyoruz [@vandervaart1998, Sonuç 21.5].

Normal bir örneklemin ortancası için $f(\mu) = \frac{1}{\sigma\sqrt{2\pi}}$ olur ve limitin varyansı $\frac{\pi}{2}\sigma^2$'dir; ortalama için bu değer $\sigma^2$'dir. Aynı duyarlık için ortanca, ortalamanın yaklaşık 1.57 katı kadar gözlem ister. Kuyrukları ağır olan verilerde bu sıra tersine dönebilir (@exr:sdist-median).

::: check chk:sdist-large-samples
1. $X_n \xrightarrow{d} \mathcal{N}(0, 1)$ ve $Y_n \xrightarrow{\mathbb{P}} 3$ olsun. $X_n + Y_n$ ve $Y_nX_n$ için limit dağılımlarını bulun.
2. Ortalaması $\mu$ olan bir Poisson dağılımı için delta yöntemiyle $\sqrt n(\sqrt{\overline{X}} - \sqrt\mu)$'nin limit dağılımını bulun. Varyansta özel olan nedir?
3. Minh'in verisi $[0, 1]$ üzerindeki düzgün dağılımdan geliyor. Örneklem ortancasının asimptotik varyansını verin ve onu, bir gözlemin varyansı olan ve ölçeklenmiş örneklem ortalamasının da asimptotik varyansı olan $\frac{1}{12}$ ile karşılaştırın.
:::
