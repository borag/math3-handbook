---
title: Yeterlilik
source: content/P2-statistics/03-point-estimation/05-pest-sufficiency.md
source_hash: "27e3489c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan bir madenî parayı 5 kez atar ve 0, 1, 0, 0, 1 dizisini kaydeder. Burada 1 turayı gösterir. Sonuçların sırası ona $p$ hakkında bir şey söyler mi, yoksa tura sayısı yeterli midir? Dizinin olasılığı $p^2(1 - p)^3$'tür. İki turalı $\binom52 = 10$ dizinin her birinin olasılığı aynıdır ve @fig:pest-sufficiency içindeki resim hepsini gösterir. Yani iki tura geldiği bilindiğinde, $p$ ne olursa olsun, 10 dizinin her birinin koşullu olasılığı şudur:
$$ \frac{p^2 (1 - p)^3}{10 \, p^2 (1 - p)^3} = \frac{1}{10} , $$
Canan sayıyı bildiği anda sıra, dağılımı bilinen saf bir rastlantıdır. $p$ hakkında bilgi taşıyamaz.

::: figure fig:pest-sufficiency {fig=p2-pest-sufficiency width=0.75}
Toplamı 2 olan beş Bernoulli denemesinin on dizisi. Dolu bir kare 1'dir. Her dizinin olasılığı $p^2(1 - p)^3$'tür, bu yüzden toplam verildiğinde on dizi her $p$ için eşit olasıdır.
:::

## Yeterli istatistikler

::: definition def:pest-sufficient (Yeterli istatistik)
$\{P_\theta : \theta \in \Theta\}$, $X$ verisi için bir model olsun. $T$ verildiğinde $X$'in koşullu dağılımı bütün $\theta$ değerleri için aynıysa, $T = t(X)$ istatistiğine $\theta$ için **yeterli** (sufficient) denir. Kesikli bir model için bu, $P_\theta(T = s) > 0$ olan bütün $x$ ve $s$ için şu demektir:
$$ P_\theta(X = x \mid T = s) \quad \text{şuna bağlı değildir: } \theta , $$
Genel olarak bu, her $B$ olayı için, $P_\theta(X \in B \mid T) = q_B(T)$ eşitliğini her $\theta$ için sağlayan tek bir $q_B$ fonksiyonunun bulunması demektir (@def:conditional-expectation).
:::

::: lean def:pest-sufficient
:::

Tanımın ne verdiğini görmenin bir yolu şudur. Minh'in yalnızca $T = s$ değerini tuttuğunu ve veriyi attığını düşünün. $T = s$ verildiğinde $X$'in koşullu dağılımı $\theta$'ya bağlı olmadığı için, $\theta$'yı bilmeden bu dağılımdan bir bilgisayarla yeni bir $X'$ veri kümesi çekebilir. O zaman $X'$, her $\theta$ için $X$ ile aynı ortak dağılıma sahiptir:
$$ P_\theta(X' = x) = \sum_s P_\theta(T = s) \, P(X = x \mid T = s) = P_\theta(X = x) . $$
$X$'ten hesaplanan her kestirici, $X'$'den hesaplandığında da aynı dağılıma sahiptir. Yani $\theta$ hakkındaki çıkarım için değerli hiçbir şey kaybolmamıştır. @sec:pest-rao-blackwell kısmında bunu kestiricileri iyileştiren bir yönteme dönüştüreceğiz.

Verinin tamamı olan $X$, $T = X$ alınarak her zaman yeterlidir. Asıl ilgi, $n$ değer yerine bir toplam gibi veriyi küçülten istatistiklerdedir. $T$ yeterliyse ve başka bir $T'$ istatistiği için $T = \phi(T')$ ise, $T'$ de yeterlidir. Özellikle yeterli bir istatistiğin birebir bir fonksiyonu da yeterlidir: $\bar X_n$, $\sum_i X_i$ kadar iyidir.

::: example ex:pest-poisson-sufficient
$X_1, \dots, X_n$ bağımsız ve dağılımları $\operatorname{Poisson}(\lambda)$ olsun, $T = X_1 + \dots + X_n$ alalım. @thm:jd-poisson-sum gereğince $T$'nin dağılımı $\operatorname{Poisson}(n\lambda)$'dır. $x_1 + \dots + x_n = s$ için,
$$ P_\lambda(X = x \mid T = s) = \frac{\prod_i e^{-\lambda} \lambda^{x_i} / x_i!}{e^{-n\lambda} (n\lambda)^s / s!} = \frac{s!}{x_1! \cdots x_n!} \Big( \frac1n \Big)^s . $$
Bu, $\lambda$'ya bağlı değildir, dolayısıyla $T$ yeterlidir. Toplam verildiğinde sayımlar, $s$ topun $n$ kutuya rastgele bırakılması gibi $n$ gözleme dağılır.
:::

## Çarpanlara ayırma teoremi

Bir koşullu dağılımı hesaplamak zahmetlidir. Sıradaki teorem, ortak kütle ya da yoğunluk fonksiyonuna bakarak yeterli istatistikleri bulur.

::: theorem thm:pest-factorization (Çarpanlara ayırma teoremi) {lean="none: this library has it only for a finite sample space, not for a countable one or for densities"}
Modelin, sayılabilir bir örnek uzayda $f(x; \theta)$ kütle fonksiyonları olsun. $T = t(X)$ istatistiği ancak ve ancak şu eşitliği sağlayan $g$ ve $h$ fonksiyonları varsa $\theta$ için yeterlidir:
$$ f(x; \theta) = g\big(t(x); \theta\big) \, h(x) \qquad \text{şu değerlerin her biri için: } x \text{ ve } \theta . $$
Aynısı, $\mathbb{R}^n$ üzerinde $f(x; \theta)$ yoğunluklarına sahip bir model için de geçerlidir. Bu durumda koşul hemen her $x$ için aranır.
:::

::: proof
Kesikli durumu ispatlayalım. $f$'nin çarpanlara ayrıldığını varsayalım. $P_\theta(T = s) > 0$ olan $s$ ve $\theta$'yı sabitleyin. $t(x) \ne s$ olan $x$ için koşullu olasılık 0'dır. $t(x) = s$ olan $x$ için şu geçerlidir:
$$ P_\theta(X = x \mid T = s) = \frac{f(x; \theta)}{\sum_{y : t(y) = s} f(y; \theta)} = \frac{g(s; \theta) h(x)}{g(s; \theta) \sum_{y : t(y) = s} h(y)} = \frac{h(x)}{\sum_{y : t(y) = s} h(y)} , $$
Bu ifade $\theta$'ya bağlı değildir. Demek ki $T$ yeterlidir.

Tersine, $T$'nin yeterli olduğunu varsayalım ve $q(x) = P_\theta(X = x \mid T = t(x))$ olsun. Bu, $P_\theta(T = t(x)) > 0$ olan bütün $\theta$ için aynıdır. $g(s; \theta) = P_\theta(T = s)$ ve $h(x) = q(x)$ alın. Bütün $\theta$ için $P_\theta(T = t(x)) = 0$ ise $h(x) = 0$ alın. $P_\theta(T = t(x)) > 0$ ise şu geçerlidir:
$$ f(x; \theta) = P_\theta(X = x, \ T = t(x)) = P_\theta(T = t(x)) \, q(x) = g(t(x); \theta) \, h(x) . $$
$P_\theta(T = t(x)) = 0$ ise $f(x; \theta) = 0$ ve $g(t(x); \theta) = 0$ olur, yani iki taraf da 0'dır.
:::

Yoğunluklar için ispat, olasılığı 0 olan olaylar verilmişken koşullu dağılımlara ihtiyaç duyar ve biz onu vermiyoruz. Çarpanlara ayırma, yeterli istatistikleri ortak yoğunluğun formülünden okumamızı sağlar.

::: example ex:pest-factorization-cases
Bir örneklemin ortak kütle ya da yoğunluk fonksiyonunu bir çarpım olarak yazın ve $\theta$ içeren çarpanları bir araya toplayın.

1. Bernoulli: $\prod_i p^{x_i} (1 - p)^{1 - x_i} = p^s (1 - p)^{n - s}$, burada $s = \sum_i x_i$. Yani $T = \sum_i X_i$ yeterlidir ve $h = 1$'dir.
2. İki parametresi de bilinmeyen normal dağılım:
$$ \prod_i \frac{1}{\sqrt{2\pi}\sigma} e^{-(x_i - \mu)^2/(2\sigma^2)} = (2\pi\sigma^2)^{-n/2} \exp\Big( -\frac{\sum_i x_i^2 - 2\mu \sum_i x_i + n\mu^2}{2\sigma^2} \Big) . $$
Bu, veriye yalnızca $(\sum_i x_i, \sum_i x_i^2)$ üzerinden bağlıdır ve bu ikili yeterlidir. $(\bar X_n, S_n^2)$ ikilisi onun birebir bir fonksiyonudur, dolayısıyla o da yeterlidir.
3. $(0, \theta)$ üzerinde düzgün dağılım: $\prod_i \theta^{-1} 1\{0 < x_i < \theta\} = \theta^{-n} \, 1\{\max_i x_i < \theta\} \cdot 1\{\min_i x_i > 0\}$. İlk iki çarpan $x$'e yalnızca maksimum üzerinden bağlıdır, bu yüzden $M_n$ yeterlidir. $\{\max_i x_i < \theta\}$ olayının [[indicator-variable|gösterge değişkeni]], $\theta$'nın her gözlemi aşması gerektiği bilgisini taşır.
4. Üstel dağılım: $x_i > 0$ için $\prod_i \lambda e^{-\lambda x_i} = \lambda^n e^{-\lambda \sum_i x_i}$, yani $\sum_i X_i$ yeterlidir.
:::

Üçüncü durum, @prop:pest-uniform-max sonucunu açıklar. $2\bar X_n$ kestiricisi toplamı kullanır. Toplam düzgün modelde yeterli değildir ve kestirici bunun bedelini daha büyük bir hatayla öder. Maksimumdan elde edilen kestirici ise yeterli istatistiği kullanır.

::: check chk:pest-sufficiency
1. $X_1, X_2$, parametresi $p$ olan Bernoulli dağılımlı olsun. $X_1$'in tek başına yeterli olmadığını gösterin: $P_p(X = (1, 0) \mid X_1 = 1)$ değerini bulun.
2. Geometrik model $P_p(X = k) = (1 - p)^{k-1}p$ için çarpanlara ayırma teoremini kullanarak yeterli bir istatistik bulun.
3. $\mu$ bilinen bir normal örneklem için, $\sigma^2$'nin tek bileşenli yeterli bir istatistiğini bulun.
:::
