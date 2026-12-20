---
title: Kovaryans ve korelasyon
source: content/P1-probability/07-joint-distributions/05-jd-covariance.md
source_hash: "fe541b5f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki zar atın. $X$ kırmızı zarın sayısı, $S$ de iki sayının toplamı olsun. $X$ büyük olduğunda $S$ de büyük olma eğilimindedir, ama $S$ sabit değildir: $X = 6$ iken 7'den 12'ye kadar her toplam mümkündür. İki değişken bağımlıdır ve aynı yönde hareket eder. Bu kısımda bunu tek bir sayıyla ölçeceğiz. Önce bir çarpımın beklenen değerine ihtiyacımız var.

## Bir çarpımın beklenen değeri

Bölüm 4, bağımsız değişkenler için $\mathbb{E}[XY] = \mathbb{E}[X] \, \mathbb{E}[Y]$ kuralını vaat etmişti. Şimdi bunu @thm:exp-general-agrees teoreminin 1. maddesiyle ispatlıyoruz.

::: theorem thm:expectation-product-independent (Bağımsız değişkenlerin çarpımının beklenen değeri)
$X$ ve $Y$ bağımsız ve integrallenebilir olsun. O zaman $XY$ integrallenebilirdir ve şu eşitlik geçerlidir:
$$ \mathbb{E}[XY] = \mathbb{E}[X] \, \mathbb{E}[Y] . $$
Aynısı, $X, Y \ge 0$ için integrallenebilirlik koşulu olmadan, $[0, \infty]$ içindeki değerlerle de geçerlidir.
:::

::: proof
Adım 1: sonlu sayıda değer. $X$, $s \in S$ değerlerini ve $Y$, $t \in T$ değerlerini alsın; $S$ ve $T$ sonlu olsun. $XY$ değişkeni $\{X = s, Y = t\}$ olayında $st$ değerini alır, bu yüzden @thm:jd-lotus ve bağımsızlıkla şu bulunur:
$$ \mathbb{E}[XY] = \sum_{s \in S} \sum_{t \in T} st \, \mathbb{P}(X = s) \, \mathbb{P}(Y = t) = \Big( \sum_{s} s \, \mathbb{P}(X = s) \Big) \Big( \sum_{t} t \, \mathbb{P}(Y = t) \Big) . $$

Adım 2: $X, Y \ge 0$. $\psi_n$, @def:expectation-general içindeki yuvarlama fonksiyonları olsun. $\psi_n(X)$ ve $\psi_n(Y)$ değişkenleri @prop:jd-functions-independent gereğince bağımsızdır ve sonlu sayıda değer alır. $\psi_n(X) \psi_n(Y) \ge 0$ çarpımları $n$ ile artar ve $XY$'ye yakınsar. @thm:exp-general-agrees teoreminin 1. maddesi ve Adım 1 ile şu bulunur:
$$ \mathbb{E}[XY] = \lim_n \mathbb{E}[\psi_n(X) \psi_n(Y)] = \lim_n \mathbb{E}[\psi_n(X)] \, \mathbb{E}[\psi_n(Y)] = \mathbb{E}[X] \, \mathbb{E}[Y] . $$

Adım 3: genel durum. Adım 2 gereğince $\mathbb{E}[|XY|] = \mathbb{E}[|X|] \, \mathbb{E}[|Y|] < \infty$, yani $XY$ integrallenebilirdir. $X = X^+ - X^-$ ve $Y = Y^+ - Y^-$ yazın. O zaman $XY = X^+ Y^+ - X^+ Y^- - X^- Y^+ + X^- Y^-$ olur, her $X^\pm$ her $Y^\pm$'den @prop:jd-functions-independent gereğince bağımsızdır ve Adım 2 dört çarpıma uygulanır. Doğrusallık $\mathbb{E}[XY] = (\mathbb{E}[X^+] - \mathbb{E}[X^-])(\mathbb{E}[Y^+] - \mathbb{E}[Y^-])$ eşitliğini verir.
:::

::: lean thm:expectation-product-independent
:::

@prop:jd-functions-independent ile, bağımsız $X$ ve $Y$ ve integrallenebilir $g(X)$, $h(Y)$ için $\mathbb{E}[g(X) h(Y)] = \mathbb{E}[g(X)] \, \mathbb{E}[h(Y)]$ de geçerlidir. Bağımsızlık olmadan kural bozulur: her biri $\frac12$ olasılıkla $\pm 1$ değerini alan $X$ için $\mathbb{E}[X \cdot X] = 1$ ama $\mathbb{E}[X]^2 = 0$.

## Kovaryans

$\mathbb{E}[XY] - \mathbb{E}[X] \, \mathbb{E}[Y]$ farkı, $X$ ve $Y$'nin bu kuraldan ne kadar uzak olduğunu ölçer. Bağımsız değişkenler için bu fark 0'dır.

::: definition def:covariance (Kovaryans)
$X$ ve $Y$'nin ikinci momentleri sonlu olsun: $\mathbb{E}[X^2] < \infty$ ve $\mathbb{E}[Y^2] < \infty$. $X$ ve $Y$'nin **kovaryans**ı (covariance) şudur:
$$ \operatorname{Cov}(X, Y) = \mathbb{E}\big[(X - \mathbb{E}[X])(Y - \mathbb{E}[Y])\big] . $$
$\operatorname{Cov}(X, Y) = 0$ ise bu değişkenlere **korelasyonsuz** (uncorrelated) denir.
:::

Çarpım integrallenebilirdir, çünkü gerçek $a$ ve $b$ sayıları için $|ab| \le \frac12 (a^2 + b^2)$. $X$ ve $Y$ birlikte ortalamalarının üstünde olma eğilimindeyse kovaryans pozitiftir. Biri üstündeyken öbürü altında olma eğilimindeyse negatiftir.

::: proposition prop:jd-covariance-rules (Kovaryans için kurallar)
$X$, $Y$, $Z$'nin ikinci momentleri sonlu olsun ve $a, b, c \in \mathbb{R}$ olsun. O zaman:

1. $\operatorname{Cov}(X, Y) = \mathbb{E}[XY] - \mathbb{E}[X] \, \mathbb{E}[Y]$;
2. $\operatorname{Cov}(X, Y) = \operatorname{Cov}(Y, X)$ ve $\operatorname{Cov}(X, X) = \operatorname{Var}(X)$;
3. $\operatorname{Cov}(aX + bY + c, Z) = a \operatorname{Cov}(X, Z) + b \operatorname{Cov}(Y, Z)$;
4. $X$ ve $Y$ bağımsızsa $\operatorname{Cov}(X, Y) = 0$.
:::

::: proof
$\mu = \mathbb{E}[X]$ ve $\nu = \mathbb{E}[Y]$ olsun. $(X - \mu)(Y - \nu) = XY - \nu X - \mu Y + \mu\nu$ ifadesini açın ve doğrusallıkla beklenen değer alın: $\mathbb{E}[XY] - \nu\mu - \mu\nu + \mu\nu$. Bu, madde 1'dir. Madde 2 tanımdan ve @def:variance tanımından çıkar. Madde 3 için, $aX + bY + c$ ifadesinden ortalamasını çıkarırsak $a(X - \mu) + b(Y - \nu)$ kalır ve doğrusallık iddiayı verir. Madde 4, madde 1'den ve @thm:expectation-product-independent teoreminden çıkar.
:::

::: example ex:jd-die-and-sum (Bir zar ve toplam)
$X$ ve $Y$ iki bağımsız hilesiz zar olsun ve $S = X + Y$ olsun. 3., 4. ve 2. maddeler gereğince $\operatorname{Cov}(X, S) = \operatorname{Cov}(X, X) + \operatorname{Cov}(X, Y) = \operatorname{Var}(X) = \frac{35}{12}$. Kovaryans, beklendiği gibi pozitiftir. Birim kare üzerinde $x + y$ yoğunluğu için (@ex:jd-x-plus-y) $\mathbb{E}[XY] = \frac13$ ve $\mathbb{E}[X] = \mathbb{E}[Y] = \int_0^1 x(x + \frac12) \, dx = \frac{7}{12}$ olur, dolayısıyla $\operatorname{Cov}(X, Y) = \frac13 - \frac{49}{144} = -\frac{1}{144}$, küçük bir negatif değerdir.
:::

## Bir toplamın varyansı

::: theorem thm:variance-of-sum (Toplamın varyansı)
$X_1, \ldots, X_n$'nin ikinci momentleri sonlu olsun. O zaman şu eşitlik geçerlidir:
$$ \operatorname{Var}(X_1 + \cdots + X_n) = \sum_{i=1}^n \operatorname{Var}(X_i) + 2 \sum_{1 \le i < j \le n} \operatorname{Cov}(X_i, X_j) . $$
$X_i$'ler ikişerli korelasyonsuzsa, özellikle bağımsızsa, $\operatorname{Var}(X_1 + \cdots + X_n) = \operatorname{Var}(X_1) + \cdots + \operatorname{Var}(X_n)$ olur.
:::

::: proof
@prop:jd-covariance-rules önermesinin 2. ve 3. maddeleri iki yerde de uygulanırsa şu bulunur:
$$ \operatorname{Var}\Big( \sum_i X_i \Big) = \operatorname{Cov}\Big( \sum_i X_i, \sum_j X_j \Big) = \sum_{i} \sum_{j} \operatorname{Cov}(X_i, X_j) . $$
$i = j$ olan terimler varyanslardır. $i \ne j$ olan terimler çiftler hâlinde gelir: $\operatorname{Cov}(X_i, X_j) = \operatorname{Cov}(X_j, X_i)$. Bağımsız değişkenler, @prop:jd-covariance-rules önermesinin 4. maddesi gereğince korelasyonsuzdur.
:::

İki değişken için: $\operatorname{Var}(X + Y) = \operatorname{Var}(X) + \operatorname{Var}(Y) + 2 \operatorname{Cov}(X, Y)$. Bir toplamın varyansı, ortak dağılıma yalnızca kovaryans üzerinden bağlıdır.

::: example ex:jd-negative-binomial-variance (Negatif binom dağılımının varyansı)
Başarı olasılığı $p$ olan bağımsız denemelerde $N_r$, $r$'inci başarının geldiği deneme olsun; yani $N_r \sim \operatorname{NegBin}(r, p)$. @ex:jd-geometric-gaps gereğince $N_r = G_1 + \cdots + G_r$ olur; burada $G_i \sim \operatorname{Geom}(p)$ bağımsızdır ve her birinin varyansı $(1 - p)/p^2$'dir (@prop:dl-geometric-mean-variance). @thm:variance-of-sum teoremi gereğince şu bulunur:
$$ \operatorname{Var}(N_r) = r \, \frac{1 - p}{p^2} . $$
Aynı biçimde, bir binom değişkeni, her birinin varyansı $p(1 - p)$ olan $n$ bağımsız göstergenin toplamıdır. Bu da $\operatorname{Var}(X) = np(1 - p)$ sonucunu yine verir (@thm:binomial-mean-variance).
:::

::: example ex:jd-sample-mean (Çözümlü bir örnek: birçok ölçümün ortalaması)
$X_1, \ldots, X_n$ bağımsız olsun ve aynı $\mu$ ortalamasına ve aynı $\sigma^2$ varyansına sahip olsun; örneğin bir uzunluğun $n$ ölçümü. Ortalamaları $\bar X = (X_1 + \cdots + X_n)/n$ için $\mathbb{E}[\bar X] = \mu$ olur ve varyans şudur:
$$ \operatorname{Var}(\bar X) = \frac{1}{n^2} \operatorname{Var}(X_1 + \cdots + X_n) = \frac{1}{n^2} \cdot n \sigma^2 = \frac{\sigma^2}{n} . $$
Demek ki ortalamanın standart sapması $\sigma / \sqrt n$'dir: ölçüm sayısı dört katına çıkınca hata yarıya iner. Chebyshev eşitsizliği (@thm:chebyshev-inequality) $\mathbb{P}(|\bar X - \mu| \ge \varepsilon) \le \sigma^2 / (n \varepsilon^2)$ verir ve bu, $n \to \infty$ iken 0'a yakınsar. Bu, Bölüm 10'un konusu olan büyük sayılar zayıf yasasıdır.
:::

## Korelasyon

Kovaryansın birimi vardır: metre cinsinden uzunluklar için metrekaredir. Saf bir sayı elde etmek için standart sapmalara böleriz.

::: definition def:correlation (Korelasyon)
$X$ ve $Y$'nin ikinci momentleri sonlu ve varyansları pozitif olsun. $X$ ve $Y$'nin **korelasyon katsayısı** (correlation coefficient), kısaca **korelasyon**u (correlation) şudur:
$$ \rho(X, Y) = \frac{\operatorname{Cov}(X, Y)}{\sqrt{\operatorname{Var}(X) \operatorname{Var}(Y)}} . $$
:::

$a, c > 0$ için $\rho(aX + b, cY + d) = \rho(X, Y)$ olur: korelasyon birimlerle değişmez. Değerleri $[-1, 1]$ içindedir; bunu, vektörler için Cauchy-Schwarz eşitsizliğinin (@prop:rn-cauchy-schwarz-sums) olasılıksal biçimi olan, beklenen değerler için bir eşitsizlik verir.

::: theorem thm:cauchy-schwarz-expectation (Cauchy-Schwarz eşitsizliği)
$X$ ve $Y$'nin ikinci momentleri sonlu olsun. O zaman şu eşitsizlik geçerlidir:
$$ \mathbb{E}[XY]^2 \le \mathbb{E}[X^2] \, \mathbb{E}[Y^2] . $$
Eşitlik, ancak ve ancak ikisi birden 0 olmayan bazı $a$ ve $b$ sayıları için $\mathbb{P}(aX = bY) = 1$ olduğunda geçerlidir.
:::

::: proof
$\mathbb{E}[X^2] = 0$ ise, Markov eşitsizliği $X^2$'ye ve her $1/k$ düzeyine uygulandığında $X = 0$ olasılık 1 ile bulunur. O zaman $XY = 0$ olasılık 1 ile geçerlidir, iki taraf da 0'dır ve $a = 1$, $b = 0$ işe yarar. Şimdi $\mathbb{E}[X^2] > 0$ olsun. Her gerçek $t$ için şu geçerlidir:
$$ 0 \le \mathbb{E}\big[(tX - Y)^2\big] = t^2 \, \mathbb{E}[X^2] - 2t \, \mathbb{E}[XY] + \mathbb{E}[Y^2] . $$
Baş katsayısı pozitif olan ve hiç negatif olmayan $t$ cinsinden ikinci dereceden bir polinomun en çok bir gerçek kökü vardır, dolayısıyla diskriminantı en çok 0'dır: $4 \mathbb{E}[XY]^2 - 4 \mathbb{E}[X^2] \mathbb{E}[Y^2] \le 0$. Eşitlik, çift katlı bir $t_0$ köküne denk gelir; orada $\mathbb{E}[(t_0 X - Y)^2] = 0$ olur, yani $t_0 X = Y$ olasılık 1 ile geçerlidir. Tersine, $aX = bY$ olasılık 1 ile geçerliyse $X = 0$ ($b = 0$ iken) ya da $t = a/b$ ile $Y = tX$ olur ve iki durumda da iki taraf eşittir.
:::

::: proposition prop:correlation-bounds (Korelasyon için sınırlar)
$X$ ve $Y$'nin ikinci momentleri sonlu ve varyansları pozitif olsun. O zaman $-1 \le \rho(X, Y) \le 1$. Üstelik $\rho(X, Y) = 1$ eşitliği ancak ve ancak bazı $a > 0$ ve $b$ için olasılık 1 ile $Y = aX + b$ ise geçerlidir; $\rho(X, Y) = -1$ eşitliği de ancak ve ancak bu bazı $a < 0$ için geçerliyse sağlanır.
:::

::: proof
@thm:cauchy-schwarz-expectation teoremini $X' = X - \mathbb{E}[X]$ ve $Y' = Y - \mathbb{E}[Y]$ değişkenlerine uygulayın. Bu, $\operatorname{Cov}(X, Y)^2 \le \operatorname{Var}(X) \operatorname{Var}(Y)$ verir, yani $\rho^2 \le 1$. $|\rho| = 1$ ise eşitlik vardır, dolayısıyla bir $t$ için olasılık 1 ile $Y' = t X'$ olur (burada teoremdeki $b \ne 0$'dır, çünkü $\operatorname{Var}(Y) > 0$). O zaman $Y = tX + (\mathbb{E}[Y] - t\,\mathbb{E}[X])$ olur ve $\operatorname{Cov}(X, Y) = t \operatorname{Var}(X)$, $t$'nin işaretini taşır. Tersine, $Y = aX + b$ ise $\operatorname{Cov}(X, Y) = a \operatorname{Var}(X)$ ve $\operatorname{Var}(Y) = a^2 \operatorname{Var}(X)$ olur, dolayısıyla $\rho = a / |a|$.
:::

Zar ve toplam için $\operatorname{Var}(S) = 2 \cdot \frac{35}{12}$ ve $\rho(X, S) = \frac{35/12}{\sqrt{35/12 \cdot 35/6}} = \frac{1}{\sqrt2} \approx 0.71$. @fig:jd-correlation-gallery içindeki resim, birkaç korelasyon için nokta bulutlarını gösteriyor. Korelasyon, bulutun bir doğruya ne kadar yakın olduğunu ölçer. Doğrunun eğimini ölçmez.

::: figure fig:jd-correlation-gallery {fig=p1-correlation-gallery width=1}
$-0.9$, $-0.5$, $0$, $0.5$ ve $0.9$ korelasyonlu iki değişkenli normal dağılımlardan (@sec:jd-bivariate-normal) simüle edilmiş 200 çift. $|\rho|$ 1'e ne kadar yakınsa bulut bir doğruya o kadar yakındır. İşaret, doğrunun yönünü verir.
:::

## Korelasyonsuz olmak bağımsız olmak değildir

Bağımsız değişkenler korelasyonsuzdur. Tersi yanlıştır. $X$, $-1$, $0$, $1$ değerlerini her biri $\frac13$ olasılıkla alsın ve $Y = X^2$ olsun. O zaman $\mathbb{E}[X] = 0$ ve $XY = X^3 = X$, dolayısıyla $\operatorname{Cov}(X, Y) = \mathbb{E}[X] - \mathbb{E}[X] \, \mathbb{E}[Y] = 0$. Ama $Y$, $X$'in bir fonksiyonudur: $\mathbb{P}(X = 0, Y = 0) = \frac13$, oysa $\mathbb{P}(X = 0) \, \mathbb{P}(Y = 0) = \frac19$. @fig:jd-zero-correlation-dependent içindeki resim bu örneği ve sürekli bir örneği gösteriyor.

::: figure fig:jd-zero-correlation-dependent {fig=p1-zero-correlation-dependent width=1}
Korelasyonsuz ama bağımlı. (a) $X$, $\{-1, 0, 1\}$ üzerinde düzgün ve $Y = X^2$: ortak olasılık kütle fonksiyonunun, her biri $\frac13$ olasılıklı üç noktası. (b) $X$, $[-1, 1]$ üzerinde düzgün ve $Y = X^2$, simüle edilmiş 200 çift. Noktalardan geçen en iyi doğru yatay $y = \mathbb{E}[Y] = \frac13$ doğrusudur (kesikli): $Y$, $X$'in bir fonksiyonu olduğu hâlde doğrusal bir eğilim yoktur.
:::

::: pitfall pit:jd-correlation-linear (Korelasyon doğrusal bağımlılığı ölçer)
0'a yakın bir korelasyon, $X$ ve $Y$'nin birbiriyle ilgisiz olduğu anlamına gelmez. Resimdeki parabolde olduğu gibi, onları hiçbir doğrunun tanımlamadığı anlamına gelir. 1'e yakın bir korelasyon, $X$'in $Y$'ye neden olduğu anlamına gelmez: ikisi de üçüncü bir değişkeni izleyebilir, tıpkı dondurma satışlarının ve güneş yanığı sayısının ikisinin de havayı izlemesi gibi.
:::

::: check chk:jd-covariance
1. $X$ ve $Y$ bağımsız olsun ve $\operatorname{Var}(X) = 4$, $\operatorname{Var}(Y) = 9$ olsun. $\operatorname{Var}(2X - Y)$ ve $\operatorname{Cov}(X + Y, X - Y)$ değerlerini bulun.
2. Varyansı pozitif bir $X$ değişkeni için $\rho(X, -3X + 5)$ değerini bulun.
3. Adil bir madenî para 10 kez atılıyor; $H$ tura sayısı, $T$ yazı sayısı olsun. $\operatorname{Cov}(H, T)$ ve $\rho(H, T)$ değerlerini bulun.
:::
