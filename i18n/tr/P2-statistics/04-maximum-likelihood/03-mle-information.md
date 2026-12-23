---
title: Skor ve bilgi
source: content/P2-statistics/04-maximum-likelihood/03-mle-information.md
source_hash: "893ba4af"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

En çok olabilirlik kestiricisi, log-olabilirliğin eğiminin 0 olduğu noktadır. Gözlem yapmadan önce bu eğim, $\theta$'nın rastgele bir fonksiyonudur. Bu kısım, eğimin gerçek değerdeki dağılımını inceler. Ortalaması 0'dır, varyansı ise, yani Fisher bilgisi, tek bir gözlemin $\theta$ hakkında ne kadar bilgi verdiğini ölçer.

Bu kısımda ve sonraki üç kısımda parametre, açık bir $\Theta$ aralığındaki tek bir gerçek sayıdır. Düzenlilik koşullarını varsayarız: $\{x : f(x; \theta) > 0\}$ kümesi $\theta$'ya bağlı değildir, her $x$ için $\theta \mapsto f(x; \theta)$ fonksiyonu iki kez sürekli türevlenebilirdir ve $\int f(x; \theta) \, dx$ ifadesini integral işaretinin altında iki kez türetebiliriz (@lem:tech-differentiate-under). Kütle fonksiyonları için integraller toplamdır. $(0, \theta)$ üzerindeki düzgün model birinci koşulu sağlamaz.

## Skor

::: definition def:mle-score (Skor)
Bir örneklemin **skor**u (score), log-olabilirliğin türevidir:
$$ S_n(\theta) = \ell_n'(\theta) = \sum_{i=1}^n \frac{\partial}{\partial\theta} \ln f(x_i; \theta) . $$
Tek bir gözlemin skoru için $S(\theta; x) = \frac{\partial}{\partial\theta} \ln f(x; \theta)$ yazarız.
:::

::: lean def:mle-score
:::

::: example ex:mle-poisson-score
Poisson sayımları için $\ln f(x; \lambda) = x \ln\lambda - \lambda - \ln x!$ olduğundan $S(\lambda; x) = \frac{x}{\lambda} - 1$ ve $T = \sum_i x_i$ ile $S_n(\lambda) = \frac{T}{\lambda} - n$ olur. @fig:mle-score içindeki resim, $\lambda = 3$ olan dağılımdan simülasyonla üretilmiş, büyüklüğü 20 olan beş örneklem için $S_{20}$ eğrilerini gösterir. Her eğri azalır ve kendi ortalaması $\frac{T}{20}$ noktasında 0'ı keser: 3.35, 2.6, 3.25, 2.8 ve 3.3 noktalarında. Gerçek değer $\lambda = 3$'te beş skor 0'ın çevresine dağılır.
:::

::: figure fig:mle-score {fig=p2-mle-score width=1}
Simülasyonla üretilmiş, ortalaması 3 ve büyüklüğü 20 olan beş Poisson örnekleminin $S(\lambda) = \frac{T}{\lambda} - 20$ skoru. Her eğri 0'ı kendi örneklem ortalamasında, yani en çok olabilirlik kestiricisinde keser. Gerçek değer $\lambda = 3$'te skorlar 0'ın çevresine dağılır.
:::

::: proposition prop:mle-score-mean-zero (Skorun ortalaması 0'dır)
Düzenlilik koşulları altında her $\theta \in \Theta$ için $E_\theta S(\theta; X) = 0$ olur.
:::

::: proof
$f > 0$ olan kümede $S(\theta; x) f(x; \theta) = \frac{\partial}{\partial\theta} f(x; \theta)$ olur. Buradan şu bulunur:
$$ E_\theta S(\theta; X) = \int \frac{\partial}{\partial\theta} f(x; \theta) \, dx = \frac{d}{d\theta} \int f(x; \theta) \, dx = \frac{d}{d\theta} 1 = 0 , $$
burada türev ile integralin yerini düzenlilik koşullarına dayanarak değiştirdik.
:::

::: lean prop:mle-score-mean-zero
:::

Poisson örneğinde $E_\lambda S(\lambda; X) = \frac{E X}{\lambda} - 1 = 0$ olur. Ortalama yalnızca gerçek değerde 0'dır. $P_3$ altında $\lambda = 2.5$ noktasındaki skorun, gözlem başına ortalaması $\frac{3}{2.5} - 1 = 0.2$'dir.

## Fisher bilgisi

::: definition def:mle-fisher-information (Fisher bilgisi)
Tek bir gözlemin **Fisher bilgisi** (Fisher information) şudur:
$$ I(\theta) = E_\theta \big[ S(\theta; X)^2 \big] = \operatorname{Var}_\theta S(\theta; X) . $$
$X_1, \dots, X_n$ örnekleminin bilgisi $I_n(\theta) = \operatorname{Var}_\theta S_n(\theta)$ ile tanımlanır.
:::

::: lean def:mle-fisher-information
:::

İki biçim @prop:mle-score-mean-zero sayesinde birbiriyle uyuşur. Büyük bir bilgi, skorun veriyle güçlü biçimde değiştiği anlamına gelir. O zaman $\ell_n$'nin $\theta$'daki eğimi duyarlı bir işarettir ve veri $\theta$'yı komşularından iyi ayırır. Sonraki teorem, çoğu zaman hesaplaması daha kolay olan ve bilgiyi $\ell$'nin eğriliğine bağlayan ikinci bir formül verir.

::: theorem thm:mle-information-identity (Bilgi özdeşliği)
Düzenlilik koşulları altında
$$ I(\theta) = -E_\theta \Big[ \frac{\partial^2}{\partial\theta^2} \ln f(X; \theta) \Big] . $$
:::

::: proof
$f(x; \theta)$'nın $\theta$'ya göre türevlerini $f'$ ve $f''$ ile yazalım. $f > 0$ olan yerde şu eşitlik vardır:
$$ \frac{\partial^2}{\partial\theta^2} \ln f = \frac{\partial}{\partial\theta} \frac{f'}{f} = \frac{f''}{f} - \Big(\frac{f'}{f}\Big)^2 = \frac{f''}{f} - S^2 . $$
$P_\theta$ altında ortalamayı alalım. Birinci terimin ortalaması, türev ile integralin ikinci kez yer değiştirmesiyle $\int f''(x; \theta) \, dx = \frac{d^2}{d\theta^2} \int f(x; \theta) \, dx = 0$ olur. Böylece $E_\theta \frac{\partial^2}{\partial\theta^2} \ln f = -E_\theta S^2 = -I(\theta)$ bulunur.
:::

::: lean thm:mle-information-identity
:::

::: example ex:mle-information-examples
Bir Bernoulli denemesi için $\ln f(x; p) = x \ln p + (1 - x) \ln(1 - p)$ ve ikinci türevi $-\frac{x}{p^2} - \frac{1-x}{(1-p)^2}$ olur. Bunun ortalaması $-\frac1p - \frac{1}{1-p}$ olduğundan $I(p) = \frac{1}{p(1-p)}$ bulunur. Poisson dağılımında ikinci türev $-\frac{x}{\lambda^2}$ olduğundan $I(\lambda) = \frac{1}{\lambda}$ olur. $\sigma$ bilindiğinde $\mathcal N(\mu, \sigma^2)$ için $\mu$'ye göre ikinci türev $-\frac{1}{\sigma^2}$ sabitidir, dolayısıyla $I(\mu) = \frac{1}{\sigma^2}$ olur. Her durumda bilgi, tek bir gözlemin varyansının tersidir. Bu, bu üç modele özgü bir rastlantıdır ve bir sonraki kısım onu açıklar.
:::

::: proposition prop:mle-information-additive (Bilgi toplanır)
b.a.d. bir örneklem için $I_n(\theta) = n \, I(\theta)$ olur.
:::

::: proof
$S_n(\theta) = \sum_i S(\theta; X_i)$ bağımsız terimlerin toplamıdır, dolayısıyla varyansı, @thm:variance-of-sum gereğince varyansların toplamıdır.
:::

::: lean prop:mle-information-additive
:::

## Bilgi ve eğrilik

Bilgi özdeşliği, $I_n(\theta)$'nın ortalama eğrilik olan $-E_\theta \ell_n''(\theta)$'ya eşit olduğunu söyler. Gözlenen veri için, maksimumdaki $-\ell_n''(\hat\theta)$ eğriliği tepenin ne kadar sivri olduğunu ölçer. @fig:mle-information içindeki resim, 40 denemelik iki Bernoulli örneklemini karşılaştırır. 4 başarıyla $\hat p = 0.1$ ve eğrilik $\frac{40}{0.1 \cdot 0.9} \approx 444$ olur. 20 başarıyla $\hat p = 0.5$ ve eğrilik $\frac{40}{0.25} = 160$ olur. Birinci tepe daha sivridir. $[0, 1]$ aralığının kenarına yakın yerlerde bir deneme daha çok bilgi verir, çünkü bir denemenin varyansı olan $p(1-p)$ orada küçüktür.

::: figure fig:mle-information {fig=p2-mle-information width=1}
$n = 40$ olan iki Bernoulli log-olabilirliği. Her biri maksimumu 0 olacak biçimde kaydırılmıştır. 4 başarıyla $\hat p = 0.1$ noktasındaki tepenin eğriliği 444, 20 başarıyla $0.5$ noktasındaki tepenin eğriliği 160'tır. Kesikli eğriler bu eğriliklere sahip parabollerdir.
:::

Parametreyi değiştirmek bilgiyi değiştirir. $h$ türevlenebilir olmak üzere $\theta = h(\psi)$ ise zincir kuralı, $\psi$ parametresinde $S(h(\psi); x) \, h'(\psi)$ skorunu verir, dolayısıyla şu eşitlik elde edilir:
$$ I^{(\psi)}(\psi) = I(h(\psi)) \, h'(\psi)^2 . $$
Bernoulli modelinde $\eta = \ln\frac{p}{1-p}$ doğal parametresi için $p = \frac{e^\eta}{1 + e^\eta}$ ve $\frac{dp}{d\eta} = p(1-p)$ olur, bu da $I^{(\eta)} = \frac{p^2(1-p)^2}{p(1-p)} = p(1-p)$ verir.

## Birden çok parametre

$\mathbb R^k$'nın açık bir kümesindeki $\theta = (\theta_1, \dots, \theta_k)$ parametresi için skor, ortalaması 0 olan bir vektör olan $\nabla_\theta \ln f(x; \theta)$ gradyanıdır. Fisher bilgisi, skorun kovaryans matrisi olan şu $k \times k$ matristir:
$$ I(\theta)_{jl} = E_\theta \Big[ \frac{\partial \ln f}{\partial\theta_j} \, \frac{\partial \ln f}{\partial\theta_l} \Big] = -E_\theta \Big[ \frac{\partial^2 \ln f}{\partial\theta_j \, \partial\theta_l} \Big] , $$
İspatlar, her kısmi türeve uygulanan @prop:mle-score-mean-zero ve @thm:mle-information-identity ispatlarıdır. $(\mu, \sigma^2)$ koordinatlarında $\mathcal N(\mu, \sigma^2)$ için $\ln f = -\frac12 \ln \sigma^2 - \frac{(x - \mu)^2}{2\sigma^2} + c$ ifadesinin ikinci türevleri şunu verir:
$$ I(\mu, \sigma^2) = \begin{pmatrix} 1/\sigma^2 & 0 \\ 0 & 1/(2\sigma^4) \end{pmatrix} . $$
Köşegen dışındaki sıfır, birinci mertebede, verinin bize $\mu$ ve $\sigma^2$ hakkında ayrı ayrı bilgi verdiğini söyler.

::: check chk:mle-information
1. $\lambda$ hızlı üstel dağılımdan tek bir gözlemin skorunu ve bilgisini bulun.
2. Poisson dağılımı için $I(\lambda)$ değerini doğrudan $E S^2$ ile hesaplayın ve @ex:mle-information-examples ile karşılaştırın.
3. $p = 0.1$ iken 40 Bernoulli denemesinde $p$ hakkındaki bilgi kaçtır?
:::
