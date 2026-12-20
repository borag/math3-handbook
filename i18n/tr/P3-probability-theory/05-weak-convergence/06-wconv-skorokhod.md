---
title: Skorokhod temsili
source: content/P3-probability-theory/05-weak-convergence/06-wconv-skorokhod.md
source_hash: "63cd4371"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Zayıf yakınsaklık dağılımlar üzerine bir önermedir. Hemen hemen kesin yakınsaklık ise tek bir uzaydaki değişkenler üzerine bir önermedir ve kullanması çok daha kolaydır: fonksiyonların limitleri, Fatou lemması ve baskın yakınsaklık teoremi hep uygulanabilir. Skorokhod temsili, değişkenleri iyi seçerek birinciden ikinciye her zaman geçebileceğimizi söyler. Doğru üzerinde bu seçim, @prop:pspace-quantile-sample önermesindeki kantil dönüşümüdür.

## Kantil bağlaşımı

::: example ex:wconv-quantile-coupling (Bütün dağılımlar için tek bir düzgün değişken)
$U$, $(0, 1)$ üzerinde düzgün, $F_n$, $p = 0.3$ için standartlaştırılmış binom sayısının dağılım fonksiyonu ve $\Phi$ normal dağılım fonksiyonu olsun. $X_n = F_n^{-1}(U)$ ve $X = \Phi^{-1}(U)$ alın. @prop:pspace-quantile-sample gereğince $X_n$'nin dağılımı sayının dağılımıdır ve $X$ standart normaldir. İki değişken artık tek bir uzay üzerindedir ve birbirlerinden ne kadar uzak olduklarını ölçebiliriz. Ortalama fark $\mathbb{E}|X_n - X| = \int_0^1 |F_n^{-1}(u) - \Phi^{-1}(u)| \, du$, aynı zamanda $F_n$ ile $\Phi$'nin grafikleri arasındaki alandır. Go programı bu alanı hesaplar:

| $n$ | $10$ | $100$ | $1000$ |
| --- | --- | --- | --- |
| $\mathbb{E}\lvert X_n - X \rvert$ | $0.1809$ | $0.0565$ | $0.0179$ |

Fark $0.57 / \sqrt{n}$ gibi azalır. @fig:wconv-skorokhod içindeki resmin gösterdiği gibi, $u$'nun çoğu değeri için $F_n^{-1}$ basamak fonksiyonu $\Phi^{-1}$'e yaklaşır.
:::

::: figure fig:wconv-skorokhod {fig=p3-wconv-skorokhod width=1.0 panels=3}
$[0.005, 0.995]$ içindeki $u$ için, $p = 0.3$ için standartlaştırılmış binom sayısının $F_n^{-1}(u)$ kantil fonksiyonları (basamaklar), normal kantil fonksiyonu $\Phi^{-1}(u)$'ya (kesikli) karşı. (a) $n = 5$. (b) $n = 20$. (c) $n = 100$. Panel başlıkları, bir $u$ ızgarası üzerinden ortalama farkı verir.
:::

Ortalama fark için yazılan iki integral eşittir, çünkü ikisi de $F_n$'nin grafiği ile $\Phi$'nin grafiği arasındaki bölgenin alanını ölçer: biri yatay dilimlerle, öbürü düşey dilimlerle. Ayrıntıları @exr:wconv-wasserstein alıştırması istiyor.

## Doğru üzerinde temsil

::: proposition prop:wconv-skorokhod-real (Doğru üzerinde Skorokhod temsili)
$\mu_n \Rightarrow \mu$, dağılım fonksiyonları $F_n$ ve $F$ olan $\mathbb{R}$ üzerindeki dağılımlar olsun. Lebesgue ölçüsüyle birlikte $(0, 1)$ uzayında $X_n(u) = F_n^{-1}(u)$ ve $X(u) = F^{-1}(u)$ olsun. O zaman $X_n$'nin dağılımı $\mu_n$, $X$'in dağılımı $\mu$'dür ve $F^{-1}$'in sürekli olduğu her $u$ noktasında $X_n(u) \to X(u)$ olur. Özel olarak $X_n \to X$ hemen hemen kesin olarak sağlanır.
:::

::: proof
Dağılımlar @prop:pspace-quantile-sample önermesindeki gibidir. @prop:rv-quantile-switch önermesindeki değiştirme kuralını kullanırız: $F^{-1}(u) \le x$ ancak ve ancak $u \le F(x)$ ise; aynısı $F_n$ için de geçerlidir. $F^{-1}$, $u$ noktasında sürekli ve $\varepsilon > 0$ olsun. $F$'nin süreklilik noktaları yoğundur.

Alt sınır. $F$'nin $F^{-1}(u) - \varepsilon < x < F^{-1}(u)$ olan bir $x$ süreklilik noktasını seçin. $F^{-1}(u) > x$ olduğundan değiştirme kuralı $F(x) < u$ verir. $F_n(x) \to F(x)$ olduğundan yeterince büyük her $n$ için $F_n(x) < u$ olur ve bu durumda $F_n^{-1}(u) > x$'tir. Dolayısıyla $\liminf_n F_n^{-1}(u) \ge F^{-1}(u) - \varepsilon$.

Üst sınır. $u < v < 1$ olsun ve $F$'nin $F^{-1}(v) < y < F^{-1}(v) + \varepsilon$ olan bir $y$ süreklilik noktasını seçin. Değiştirme kuralı $F(y) \ge v > u$ verir. Dolayısıyla yeterince büyük her $n$ için $F_n(y) > u$ olur ve bu durumda $F_n^{-1}(u) \le y$'dir. Dolayısıyla $\limsup_n F_n^{-1}(u) \le F^{-1}(v) + \varepsilon$. $v \downarrow u$ alın; $F^{-1}$'in $u$'daki sürekliliği gereğince $\limsup_n F_n^{-1}(u) \le F^{-1}(u) + \varepsilon$ olur.

$F^{-1}$ fonksiyonu azalmayandır, dolayısıyla en çok sayılabilir sayıda süreksizlik noktası vardır. Sayılabilir bir kümenin uzunluğu $0$'dır, dolayısıyla $X_n \to X$ hemen hemen kesin olarak sağlanır.
:::

Genel bir uzayda kantil fonksiyonu yoktur, ama sonuç yine de geçerlidir. Bu sonuca **Skorokhod temsil teoremi** (Skorokhod's representation theorem) denir.

::: theorem thm:wconv-skorokhod (Skorokhod temsil teoremi)
$S$ bir Polonya uzayı ve $\mu_n \Rightarrow \mu$, $S$ üzerinde dağılımlar olsun. Bir olasılık uzayı ve bu uzay üzerinde $S$'nin öyle $X_n$ ve $X$ rastgele elemanları vardır ki $X_n$'nin dağılımı $\mu_n$, $X$'in dağılımı $\mu$'dür ve $X_n \to X$ hemen hemen kesin olarak sağlanır.
:::

Genel durumu burada ispatlamıyoruz. İspat $S$'yi $\mu$'nün süreklilik kümeleri olan küçük kümelere ayırır ve doğru üzerinde kantil dönüşümünün yaptığı gibi, kümeleri bütün $n$'ler için aynı anda seçmek üzere tek bir düzgün değişken kullanır. Billingsley bu ispatı kitabının ikinci baskısının Kısım 6'sında verir [@billingsley1999]. Doğru üzerinde ihtiyacımız olan tek şey @prop:wconv-skorokhod-real önermesidir.

## Kullanımlar

Temsil, dağılımlar üzerine ispatları yollar üzerine ispatlara çevirir. Üç örnek veriyoruz.

Doğru üzerinde sürekli dönüşüm teoremi. $X_n \Rightarrow X$ olsun ve $h$, $\mathbb{P}(X \in D_h) = 0$ olan Borel ölçülebilir bir fonksiyon olsun. @prop:wconv-skorokhod-real önermesindeki, dağılımları $X_n$ ve $X$'inkiler olan ve $Y_n \to Y$ hemen hemen kesin olarak sağlanan $Y_n$ ve $Y$ değişkenlerini alın. Sıfır ölçülü bir kümenin dışında $Y \notin D_h$'dir, dolayısıyla $h$, $Y$'de süreklidir ve $h(Y_n) \to h(Y)$ olur. Hemen hemen kesin yakınsaklık dağılımda yakınsaklığı gerektirir (@thm:pexp-modes, 1. ve 3. maddeler). $h(Y_n)$'nin dağılımı $h(X_n)$'ninkidir, dolayısıyla $h(X_n) \Rightarrow h(X)$. Bu, $S = \mathbb{R}$ için yine @thm:wconv-mapping teoremidir.

Dağılımlar için bir Fatou eşitsizliği. $X_n \Rightarrow X$ olsun. Aynı $Y_n \to Y$ ve Fatou lemması (@thm:mct-fatou) ile şu elde edilir:
$$ \mathbb{E}|X| = \mathbb{E}|Y| \le \liminf_n \mathbb{E}|Y_n| = \liminf_n \mathbb{E}|X_n| . $$ {#eq:wconv-fatou}

Ortalamaların yakınsaması. Düzgün integrallenebilirlik (@eq:pexp-ui) yalnızca $X_n$'lerin dağılımlarına bağlı bir koşuldur, dolayısıyla $Y_n$'ler de bu özelliğe sahiptir.

::: proposition prop:wconv-ui-means (Düzgün integrallenebilirlik altında ortalamalar yakınsar)
$X_n \Rightarrow X$, belki farklı uzaylar üzerinde tanımlı rastgele değişkenler olsun ve $(X_n)$ ailesi düzgün integrallenebilir olsun. O zaman $X$ integrallenebilirdir ve $\mathbb{E}[X_n] \to \mathbb{E}[X]$.
:::

::: proof
@prop:wconv-skorokhod-real önermesindeki gibi hemen hemen kesin olarak $Y_n \to Y$ olan değişkenleri alın. $(Y_n)$ ailesi düzgün integrallenebilirdir ve hemen hemen kesin yakınsaklık olasılıkta yakınsaklığı gerektirir. Vitali teoremi (@thm:pexp-vitali) gereğince $Y$ integrallenebilirdir ve $\mathbb{E}[Y_n] \to \mathbb{E}[Y]$. Ortalamalar yalnızca dağılımlara bağlıdır, dolayısıyla $\mathbb{E}[X_n] \to \mathbb{E}[X]$.
:::

::: example ex:wconv-mean-abs (Standartlaştırılmış bir sayının ortalama mutlak değeri)
$p = 0.3$ için standartlaştırılmış binom sayısında her $n$ için $\mathbb{E}[X_n^2] = 1$'dir. $L^2$'de sınırlı bir aile @prop:pexp-bounded-lp-ui gereğince düzgün integrallenebilirdir, $(|X_n|)$ ailesi de öyledir. @thm:wconv-mapping gereğince $|X_n| \Rightarrow |Z|$. @prop:wconv-ui-means gereğince $\mathbb{E}|X_n| \to \mathbb{E}|Z| = \sqrt{2/\pi} = 0.7979$. Go programı $n = 10$, $100$ ve $1000$ için $0.7733$, $0.7954$ ve $0.7976$ verir.

Düzgün integrallenebilirlik olmadan ortalamalar yanlış gidebilir. $X_n$, $1/n$ olasılıkla $n$, aksi hâlde $0$ olsun. O zaman $X_n \Rightarrow 0$, ama her $n$ için $\mathbb{E}[X_n] = 1$'dir. @eq:wconv-fatou eşitsizliği burada kesindir: $0 < 1$.
:::

::: check chk:wconv-skorokhod
1. $\mu_n = \delta_{1/n}$ ve $\mu = \delta_0$ olsun. @prop:wconv-skorokhod-real önermesindeki $X_n$ ve $X$ değişkenleri nelerdir?
2. $\mu_n$, $\{1/n, 2/n, \ldots, 1\}$ üzerindeki düzgün dağılım ve $\mu$, $[0, 1]$ üzerindeki düzgün dağılım olsun. $F_n^{-1}(u)$'yu hesaplayın ve $|F_n^{-1}(u) - u|$ için bir sınır bulun.
3. $X_n \Rightarrow X$ ve $\sup_n \mathbb{E}|X_n| < \infty$ ise $\mathbb{E}[X_n] \to \mathbb{E}[X]$ olur mu?
:::
