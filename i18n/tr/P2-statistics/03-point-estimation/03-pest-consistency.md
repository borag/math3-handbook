---
title: Tutarlılık
source: content/P2-statistics/03-point-estimation/03-pest-consistency.md
source_hash: "50615a56"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Küçük bir örneklemden hesaplanan bir kestirici, kalitesi ne olursa olsun gerçek değerden uzak olabilir. Ama daha fazla veri yardımcı olmalıdır. Canan gözlem eklemeye devam ederse kestirim gerçek değerin yakınına yerleşmelidir ve gerçek değer ne olursa olsun bunu yapmalıdır. @fig:pest-consistency içindeki resim, varyansı 1 olan üstel veriler için $\hat\sigma_n^2$ varyans kestiricisinin üç ayrı gidişini gösterir. $n$ büyüdükçe bu gidişler, genişliği $\frac{1}{\sqrt n}$ ile orantılı bir huninin içinde 1'e yaklaşır.

::: figure fig:pest-consistency {fig=p2-pest-consistency width=0.75}
$n$ bölenli varyans $\hat\sigma_n^2$ kestiricisinin $n = 2, \dots, 1000$ için üç yolu. Gözlemler, hızı 1 olan bağımsız üstel gözlemlerdir, yani $\sigma^2 = 1$. $n = 50$'den başlayarak çizilen gri $1 \pm 2\sqrt{8/n}$ eğrileri yaklaşık iki standart hatayı gösterir, çünkü bu dağılım için $\operatorname{Var} \hat\sigma_n^2 \approx \frac{8}{n}$ olur.
:::

## Tutarlı kestiriciler

Bir kestirici artık her örneklem büyüklüğü için bir tane olmak üzere $T_n = t_n(X_1, \dots, X_n)$ dizisidir. P1'deki [[convergence-in-probability|olasılıkta yakınsama]] kavramını (@def:convergence-in-probability) modelin her dağılımı altında kullanırız.

::: definition def:pest-consistent (Tutarlı kestirici)
$g(\theta)$ için bir $T_n$ kestiriciler dizisi her $\theta \in \Theta$ ve her $\varepsilon > 0$ için şu koşulu sağlıyorsa, bu diziye $g(\theta)$ için bir **tutarlı kestirici** (consistent estimator), kısaca tutarlı denir:
$$ \lim_{n \to \infty} P_\theta \big( |T_n - g(\theta)| > \varepsilon \big) = 0 . $$
Her $\theta$ için $P_\theta$ altında hemen hemen kesin olarak $T_n \to g(\theta)$ oluyorsa diziye **güçlü tutarlı** (strongly consistent) denir (@def:almost-sure-convergence).
:::

::: lean def:pest-consistent
:::

Güçlü tutarlılık tutarlılığı gerektirir (@prop:as-implies-probability). Bu kitapta nitelemesiz “tutarlı” sözcüğü birinci türü anlatır. Koşul, yansızlıkta olduğu gibi her $\theta$ için sağlanmalıdır, çünkü hangi $\theta$'nın doğru olduğunu bilmiyoruz. Tutarlılık zayıf bir istektir: verilen bir $n$ için hatanın büyüklüğü hakkında hiçbir şey söylemez.

## Hata kareler ortalamasından tutarlılık

İlk yöntem Chebyshev'in fikrini kullanır: küçük bir hata kareler ortalaması büyük hatalara az yer bırakır.

::: proposition prop:pest-mse-consistent (Hata kareler ortalaması ve tutarlılık)
Her $\theta \in \Theta$ için $n \to \infty$ iken $\operatorname{MSE}_{T_n}(\theta) \to 0$ ise $T_n$, $g(\theta)$ için tutarlıdır. Bu koşul ancak ve ancak her $\theta$ için $T_n$'nin yanlılığı ve varyansı ikisi birden 0'a yakınsıyorsa sağlanır.
:::

::: proof
$\theta$ ve $\varepsilon > 0$ sabit olsun. Markov eşitsizliğini (@thm:markov-inequality) $(T_n - g(\theta))^2$ için uygularsak şunu elde ederiz:
$$ P_\theta \big( |T_n - g(\theta)| > \varepsilon \big) \le P_\theta \big( (T_n - g(\theta))^2 \ge \varepsilon^2 \big) \le \frac{\operatorname{MSE}_{T_n}(\theta)}{\varepsilon^2} \to 0 . $$
@thm:pest-bias-variance gereğince hata kareler ortalaması $\operatorname{Var}_\theta T_n \ge 0$ ve $b_{T_n}(\theta)^2 \ge 0$ terimlerinin toplamıdır. Negatif olmayan iki terimin toplamı ancak ve ancak iki terim de 0'a yakınsıyorsa 0'a yakınsar.
:::

::: lean prop:pest-mse-consistent
:::

::: example ex:pest-mse-consistent-cases
1. $X_i$'lerin varyansı $\sigma^2 < \infty$ ise $\bar X_n$ yansızdır ve varyansı $\frac{\sigma^2}{n} \to 0$ olur, dolayısıyla ortalama için tutarlıdır. Bu, varyansı sonlu dağılımlar için zayıf büyük sayılar yasasıdır (@thm:weak-law).
2. Normal bir örneklemde $S_n^2$'nin hata kareler ortalaması $\frac{2\sigma^4}{n-1}$, $\hat\sigma_n^2$'nin ise $\frac{2n-1}{n^2}\sigma^4$ olur (@prop:pest-s2-mse). İkisi de 0'a yakınsar, dolayısıyla iki kestirici de tutarlıdır.
3. Düzgün modelde $M_n$'nin yanlılığı $-\frac{\theta}{n+1}$, varyansı $\frac{n\theta^2}{(n+1)^2(n+2)}$ olur. Bu yüzden her $n$ için yanlı olmasına rağmen $\theta$ için tutarlıdır.
:::

Üçüncü durum, yanlı bir kestiricinin tutarlı olabileceğini gösterir. Yanlılığın yalnızca limitte yok olması yeter. Böyle bir kestiriciye asimptotik olarak yansız denir.

## Büyük sayılar yasasından tutarlılık

İkinci yöntem hiçbir varyansa ihtiyaç duymaz. Güçlü büyük sayılar yasasına (@thm:strong-law) göre $E_\theta |X_1|^k < \infty$ ise $k$'inci örneklem momenti yakınsar:
$$ \hat m_k = \frac1n \sum_{i=1}^n X_i^k \to E_\theta X_1^k \quad \text{hemen hemen kesin olarak.} $$
Yani her örneklem [[moment|momenti]], dağılımın karşılık gelen momenti için güçlü tutarlı bir kestiricidir. Çoğu kestirici birkaç örneklem momentinin fonksiyonudur ve sonraki lemma tutarlılığı bu tür fonksiyonlardan geçirir.

::: lemma lem:pest-continuous-map (Sürekli dönüşümler tutarlılığı korur)
$U_n$ ve $V_n$ rastgele değişkenler olsun ve $a$, $b$ sayıları için olasılıkta $U_n \to a$, $V_n \to b$ olsun. $h$, $\mathbb{R}^2$ üzerinde $(a, b)$ noktasında sürekli bir fonksiyon ise olasılıkta $h(U_n, V_n) \to h(a, b)$ olur. Aynısı hemen hemen kesin yakınsama için ve herhangi sonlu sayıda dizi için de geçerlidir.
:::

::: proof
$\varepsilon > 0$ olsun. Süreklilik gereğince, $|u - a| < \delta$ ve $|v - b| < \delta$ olduğunda $|h(u, v) - h(a, b)| \le \varepsilon$ olacak şekilde bir $\delta > 0$ vardır. Bu yüzden $\{|h(U_n, V_n) - h(a, b)| > \varepsilon\}$ olayı $\{|U_n - a| \ge \delta\} \cup \{|V_n - b| \ge \delta\}$ olayının içindedir ve dolayısıyla şu geçerlidir:
$$ \mathbb{P} \big( |h(U_n, V_n) - h(a, b)| > \varepsilon \big) \le \mathbb{P}(|U_n - a| \ge \delta) + \mathbb{P}(|V_n - b| \ge \delta) \to 0 . $$
Hemen hemen kesin yakınsama için $U_n(\omega) \to a$ ve $V_n(\omega) \to b$ olan bir $\omega$ sonucunu sabitleyin. O zaman süreklilikten $h(U_n(\omega), V_n(\omega)) \to h(a, b)$ olur ve bu tür sonuçların olasılığı 1'dir. Daha çok dizi için birleşimde daha çok terim almak yeter.
:::

::: lean lem:pest-continuous-map
:::

::: example ex:pest-variance-consistent
$X_1, X_2, \dots$, sonlu $\sigma^2$ varyanslı herhangi bir dağılımdan bir örneklem olsun. O zaman $\hat\sigma_n^2 = \frac1n \sum_i X_i^2 - \bar X_n^2 = \hat m_2 - \hat m_1^2$ olur. Burada hemen hemen kesin olarak $\hat m_2 \to \sigma^2 + \mu^2$ ve $\hat m_1 \to \mu$ olur, $h(u, v) = u - v^2$ de süreklidir. Dolayısıyla hemen hemen kesin olarak $\hat\sigma_n^2 \to \sigma^2$ olur. O zaman $S_n^2 = \frac{n}{n-1} \hat\sigma_n^2 \to \sigma^2$ de olur ve karekök sürekli olduğundan $S_n = \sqrt{S_n^2} \to \sigma$ olur. Bu ispat yalnızca $E X_1^2 < \infty$ koşulunu ister. Hızı 1 olan üstel dağılım için dördüncü merkezî moment 9'dur ve $\operatorname{Var} \hat\sigma_n^2$ yaklaşık $\frac{9 - 1}{n} = \frac{8}{n}$ olur. Bu, @fig:pest-consistency içindeki huninin genişliğidir.
:::

## Tutarlılık tanımlanabilirlik ister

$\theta \ne \theta'$ için $P_\theta = P_{\theta'}$ olsun ve $g(\theta) \ne g(\theta')$ olsun. O zaman $g$ için hiçbir kestirici tutarlı değildir. Gerçekten, $\varepsilon = \frac13 |g(\theta) - g(\theta')|$ alın. $A_n = \{|T_n - g(\theta)| \le \varepsilon\}$ ve $B_n = \{|T_n - g(\theta')| \le \varepsilon\}$ olayları ayrıktır ve her birinin olasılığı $P_\theta$ altında ile $P_{\theta'}$ altında aynıdır. Tutarlılık $P_\theta(A_n) \to 1$ ve $P_{\theta'}(B_n) = P_\theta(B_n) \to 1$ verirdi. O zaman $P_\theta(A_n \cup B_n) \to 2$ olurdu, bu da olanaksızdır. Tom'un karışımının balık modelinde (@ex:pest-mixture-labels) hiçbir kestirici, $(0, 1) \times \mathbb{R}^2$ kümesinin tamamında $\lambda$'yı tutarlı biçimde kestiremez.

::: pitfall pit:pest-fisher-consistency (Tutarlılığın iki anlamı)
R. A. Fisher sözcüğü 1922'de farklı bir anlamla getirdi. İstatistiğin, bütün evrenden hesaplandığında parametreye eşit olmasını istedi [@fisher1922, s. 309]. Bu, kuralın dağılımın kendisine uygulanmasıyla ilgili bir koşuldur ve şimdi Fisher tutarlılığı denir. P2 bu kısımdaki tanımı kullanır. Örneklem momentlerinin fonksiyonları için ikisi, @lem:pest-continuous-map gereğince örtüşür. Genel olarak ikisi farklı koşullardır, bu yüzden bir metnin hangisini kastettiğini kontrol edin.
:::

::: check chk:pest-consistency
1. İlk gözlem $X_1$, $\mu$ ortalaması için tutarlı bir kestirici midir? Neden ya da neden değil?
2. $X_1, X_2, \dots$, parametresi $p$ olan Bernoulli dağılımlı olsun. $\bar X_n (1 - \bar X_n)$ kestiricisinin $p(1 - p)$ için tutarlı olduğunu gösterin.
3. Varyans sonlu iken $\frac{n}{n+3}\bar X_n + \frac{5}{n}$ kestiricisinin $\mu$ için tutarlı olduğunu gösterin.
:::
