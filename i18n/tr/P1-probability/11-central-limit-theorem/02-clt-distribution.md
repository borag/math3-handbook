---
title: Dağılımda yakınsama
source: content/P1-probability/11-central-limit-theorem/02-clt-distribution.md
source_hash: "d527be63"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Merkezî limit teoremi, dağılımda yakınsama (@def:convergence-in-distribution) hakkında bir ifadedir. Tanımı hatırlayın: $F_X$'in sürekli olduğu her $x$ noktasında $F_{X_n}(x) \to F_X(x)$ ise $X_n \xrightarrow{d} X$ yazarız. Değişkenlerin aynı olasılık uzayında yaşaması gerekmez, çünkü işin içine yalnızca dağılım fonksiyonları girer. Bu kısım, bölümün geri kalanında kullanılacak ve bu yakınsama türüne ilişkin olan gerçekleri bir araya getirir.

## Neden yalnızca süreklilik noktaları

$X_n = \frac1n$ sabitleri 0'a yakınsar, ama her $n$ için $F_{X_n}(0) = 0$ iken limitte $F(0) = 1$'dir. Bir dağılım fonksiyonları dizisi, limitin sıçrama noktaları dışındaki her noktada yakınsayabilir ve tanım buna izin vermelidir. Merkezî limit teoreminde limit olan $\Phi$ süreklidir, bu yüzden koşul her $x$ için sağlanır. Ama $Z_n$'nin dağılımlarının kendi sıçramaları olabilir; yazı tura toplamlarında olduğu gibi. Sıradaki örnekte kesikli bir dizinin sürekli bir limiti vardır.

::: example ex:clt-geometric-exponential (Geometrik bekleme süreleri üstel olur)
$\lambda > 0$ olsun. $n > \lambda$ için $G_n$, başarı olasılığı $p_n = \frac{\lambda}{n}$ olan geometrik dağılıma (@def:geometric) sahip olsun; yani $k = 0, 1, 2, \ldots$ için $\mathbb{P}(G_n > k) = (1 - p_n)^k$ olur. Uzunluğu $\frac1n$ olan her zaman adımında bir deneme yapıldığını düşünün. Gerçek zamandaki bekleme süresi $T_n = \frac{G_n}{n}$'dir. $x \ge 0$ için
$$ \mathbb{P}(T_n > x) = \mathbb{P}(G_n > nx) = \Big(1 - \frac{\lambda}{n}\Big)^{\lfloor nx \rfloor} . $$
Üs, $0 \le \theta < 1$ olmak üzere $nx - \theta$'dır. $(1 - \frac{\lambda}{n})^{-\theta}$ çarpanı 1'e gider ve @prop:elem-exp-limit gereğince $(1 - \frac{\lambda}{n})^{nx} \to e^{-\lambda x}$ olur. Böylece her $x$ için $\mathbb{P}(T_n \le x) \to 1 - e^{-\lambda x}$ olur ve $T_n$, hızı $\lambda$ olan bir üstel değişkene dağılımda yakınsar (@prop:exponential-geometric-limit). Her $T_n$ kesiklidir, ama limitin bir yoğunluğu vardır.
:::

::: example ex:clt-maximum (Pek çok bekleme süresinin en büyüğü)
$X_1, X_2, \ldots$ bağımsız ve aynı dağılımlı, hızı 1 olan üstel değişkenler olsun ve $M_n = \max(X_1, \ldots, X_n)$ alalım. Her $X_i$ en çok $x$ ise maksimum da en çok $x$'tir, bu yüzden $x \ge 0$ için $\mathbb{P}(M_n \le x) = (1 - e^{-x})^n$ olur. Maksimum $\ln n$ gibi büyür. Onu kaydırın: her gerçek $x$ ve her $n > e^{-x}$ için
$$ \mathbb{P}(M_n - \ln n \le x) = \Big(1 - \frac{e^{-x}}{n}\Big)^n \to \exp(-e^{-x}) . $$
$G(x) = \exp(-e^{-x})$ limiti süreklidir ve 0'dan 1'e artar, yani bir dağılım fonksiyonudur. Bu dağılıma **Gumbel dağılımı** (Gumbel law) denir. Burada doğru merkezleme $\ln n$'dir ve ölçeklemeye gerek yoktur. $X_i$'lerin toplamı ise $n$ ile merkezlemeyi ve $\sqrt n$ ile ölçeklemeyi ister. Her problemin kendi normalleştirmesi vardır ve limit dağılım ona bağlıdır.
:::

## Düzgün yakınsama

Fonksiyonların noktasal yakınsaması çoğu zaman zayıftır. Limiti sürekli olan dağılım fonksiyonları için bu yakınsama kendiliğinden düzgündür. Bunu Pólya 1920'de, merkezî limit teoremine adını veren makalede ispatladı [@polya1920].

::: proposition prop:clt-polya (Pólya teoremi)
$F_1, F_2, \ldots$ ve $F$ dağılım fonksiyonları olsun. $F$'nin sürekli olduğunu ve her gerçek $x$ için $F_n(x) \to F(x)$ olduğunu varsayın. O zaman
$$ \sup_{x \in \mathbb{R}} |F_n(x) - F(x)| \to 0 . $$
:::

::: proof
$k \ge 1$ bir tam sayı olsun. $F$ sürekli olduğundan ve 0'dan 1'e arttığından, ara değer teoremi (@thm:intermediate-value) $F(x_j) = \frac{j}{k}$ olacak biçimde $x_1 \le x_2 \le \cdots \le x_{k-1}$ noktalarını verir. $x_0 = -\infty$ ve $x_k = +\infty$ alın ve $F_n(-\infty) = F(-\infty) = 0$, $F_n(+\infty) = F(+\infty) = 1$ kabul edin.

Her gerçek $x$ bir $[x_j, x_{j+1}]$ aralığındadır. $F_n$ ve $F$ artan olduğundan
$$ F_n(x) - F(x) \le F_n(x_{j+1}) - F(x_j) = F_n(x_{j+1}) - F(x_{j+1}) + \frac1k , $$
$$ F_n(x) - F(x) \ge F_n(x_j) - F(x_{j+1}) = F_n(x_j) - F(x_j) - \frac1k . $$
$m_n = \max_{0 \le j \le k} |F_n(x_j) - F(x_j)|$ olsun. Bu iki satır, her $x$ için $|F_n(x) - F(x)| \le m_n + \frac1k$ sonucunu verir. $m_n$ maksimumu sonlu bir nokta kümesi üzerindedir ve her terim 0'a gider, bu yüzden $m_n \to 0$ olur. Böylece yeterince büyük her $n$ için $\sup_x |F_n(x) - F(x)| \le \frac2k$ olur. $k$ keyfî olduğundan supremum 0'a gider.
:::

::: lean prop:clt-polya
:::

Merkezî limit teoremi için bu, $|\mathbb{P}(Z_n \le x) - \Phi(x)|$ farkının bütün $x$ değerleri için aynı anda küçüldüğü anlamına gelir. Dolayısıyla $a$ ve $b$, $n$ ile değişse bile $\mathbb{P}(a < Z_n \le b) \to \Phi(b) - \Phi(a)$ olur. Normal yaklaşım @eq:clt-approx bunu kullanır. @sec:clt-berry-esseen kısmı supremum için bir hız verir.

@fig:clt-cdf yazı tura toplamları için supremumu gösteriyor. Basamaklı eğri, sıçramalarının olduğu yerlerde $\Phi$'den uzaktır. En büyük sıçrama 0'dadır; orada çift $n$ için $\mathbb{P}(S_n = 0) \approx \sqrt{\frac{2}{\pi n}}$ olur. Böylece uzaklık en az yaklaşık $\frac{0.4}{\sqrt n}$'dir ve $\frac{1}{\sqrt n}$'den daha hızlı azalamaz.

::: figure fig:clt-cdf {fig=p1-clt-cdf width=1}
$S_n$, olasılıkları $\frac12$ olan $n$ bağımsız $\pm 1$ işaretinin toplamı olmak üzere $Z_n = \frac{S_n}{\sqrt n}$ değişkeninin $n = 4, 16, 64$ için dağılım fonksiyonu; kesikli çizgi $\Phi$'dir. $\Phi$'ye en büyük uzaklıklar $0.1875$, $0.098$ ve $0.050$'dir. Her biri 0'daki sıçramadadır ve o sıçramanın yarısıdır, yani $\frac12 \mathbb{P}(S_n = 0)$'dır.
:::

## Afin değişimler

Çoğu zaman bir dizinin limitini biliriz ve yeniden ölçeklenmiş bir dizinin limitini isteriz. Örneğin $Z_n$ için teorem, büyük $n$ değerlerinde $\overline{X}_n$'in dağılımını verir ve @sec:clt-general kısmı $n$ ile değişen bir çarpanla yeniden ölçekleme kullanır. Kural beklediğimiz gibidir; ispatta dağılım fonksiyonlarına ilişkin bir gerçek kullanılır.

Bir $F$ dağılım fonksiyonunun en çok sayılabilir çoklukta sıçraması vardır. Gerçekten de sıçramalar $[0, 1]$'in ayrık parçalarıdır, bu yüzden her $k$ için büyüklüğü $\frac1k$'den fazla olan sıçramaların sayısı en çok $k$'dir. Böylece $F$'nin süreklilik noktaları yoğundur: her aralık en az bir tane içerir.

::: proposition prop:clt-affine (Afin değişimler dağılımda yakınsamayı korur)
$Z_n \xrightarrow{d} Z$ olsun. $a_n > 0$ ve $a > 0$ olmak üzere $a_n \to a$ ve $b_n \to b$ gerçek sayılar olsun. O zaman $a_n Z_n + b_n \xrightarrow{d} aZ + b$.
:::

::: proof
$F_n$ ve $F$, $Z_n$ ile $Z$'nin dağılım fonksiyonları olsun. O zaman $y_n = \frac{y - b_n}{a_n}$ için $\mathbb{P}(a_n Z_n + b_n \le y) = F_n(y_n)$ ve $x = \frac{y - b}{a}$ için $\mathbb{P}(aZ + b \le y) = F(x)$ olur. $y$, ikinci fonksiyonun bir süreklilik noktası olsun; yani $F$, $x$'te sürekli olsun. $\varepsilon > 0$ alın.

$F$, $x$'te sürekli olduğundan ve $F$'nin süreklilik noktaları yoğun olduğundan, $F(x'') - F(x') < \varepsilon$ olacak biçimde $F$'nin $x' < x < x''$ süreklilik noktaları vardır. $y_n \to x$ olduğundan, yeterince büyük her $n$ için $x' < y_n < x''$ olur. $F_n$ artan olduğundan
$$ F_n(x') \le F_n(y_n) \le F_n(x'') . $$
Sol taraf $F(x') > F(x) - \varepsilon$ değerine, sağ taraf $F(x'') < F(x) + \varepsilon$ değerine gider. Böylece yeterince büyük her $n$ için $|F_n(y_n) - F(x)| < 2\varepsilon$ olur.
:::

::: lean prop:clt-affine
:::

$a_n = \frac{\sigma}{\sqrt n}$ için çarpan 0'a gider ve önerme uygulanmaz. Bu doğrudur: $\overline{X}_n = \mu + \frac{\sigma}{\sqrt n} Z_n$, $\mu$ sabitine yakınsar; bu, zayıf yasadır (@thm:weak-law). Merkezî limit teoremi aynı hataya büyütmesi $\sqrt n$ olan bir büyüteçle bakar.

::: pitfall pit:clt-no-density (Dağılım fonksiyonlarının yakınsaması, yoğunlukların yakınsaması değildir)
Dağılımda yakınsama, yoğunluklar ya da tek nokta olasılıkları hakkında hiçbir şey söylemez. Yazı tura toplamının yoğunluğu yoktur ve $\mathbb{P}(Z_n = 0) \approx \sqrt{\frac{2}{\pi n}}$ iken normal limit için $\mathbb{P}(Z = 0) = 0$'dır. Tek değerlerin olasılıkları hakkında bir önerme için, @thm:de-moivre-laplace teoreminin yerel biçimi gibi bir yerel limit teoremi gerekir. Her $Z_n$'nin bir yoğunluğu olsa bile yoğunluklar $\varphi$'ye yakınsamayabilir.
:::

::: check chk:clt-distribution
1. $X_n$, $\{\frac1n, \frac2n, \ldots, \frac nn\}$ kümesinde düzgün olsun. $[0, 1]$ üzerinde düzgün olan $U$ için $X_n \xrightarrow{d} U$ olduğunu gösterin.
2. 1\. maddedeki yakınsama $x$'e göre düzgün müdür? @prop:clt-polya ile ve doğrudan bir sınırla cevaplayın.
3. $Z$ standart normal olmak üzere $Z_n \xrightarrow{d} Z$ ise $3 - 2Z_n$'nin dağılımdaki limiti nedir?
:::
