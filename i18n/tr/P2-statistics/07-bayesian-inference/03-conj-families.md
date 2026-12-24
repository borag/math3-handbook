---
title: "Eşlenik aileler"
source: content/P2-statistics/07-bayesian-inference/03-conj-families.md
source_hash: "f41f0333"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Beta önseli binom verileri için işe yaradı, çünkü $p^k(1-p)^{n-k}$ olabilirlik fonksiyonu beta yoğunluğuyla aynı biçime sahiptir. Bu kısım bu özelliği adlandırır ve başka modellerde de bulur.

::: definition def:conj-conjugate (Eşlenik aile)
$\mathcal{P}$, $f(x \mid \theta)$ modeli için $\Theta$ üzerinde bir önsel dağılım ailesi olsun. $\mathcal{P}$ içindeki her önsel için ve $m(x) > 0$ olan bütün $x$ verileri için sonsal dağılım yine $\mathcal{P}$ içindeyse bu aile model için eşleniktir. Böyle bir ailenin üyesine **eşlenik önsel** (conjugate prior) denir.
:::

::: lean def:conj-conjugate
:::

$\Theta$ üzerindeki bütün dağılımların ailesi her model için eşleniktir. Bu yüzden tanım yalnızca az parametreli küçük aileler için işe yarar. O zaman güncelleme, eski parametrelerden ve verilerden yeni parametrelere giden bir dönüşümdür. @thm:conj-beta-binomial, beta dağılımlarının binom verileri için eşlenik olduğunu söyler ve dönüşüm $(a, b) \mapsto (a + k, b + n - k)$ biçimindedir.

## Hızlar için gama önselleri

::: proposition prop:conj-gamma-poisson (Poisson ve üstel veriler için gama önselleri)
$\lambda \sim \operatorname{Gamma}(a, b)$ olsun; burada $a$ şekil, $b$ hız parametresidir. $x_1, \dots, x_n$, $\lambda$ verildiğinde bağımsız olsun ve toplamları $s = \sum_i x_i$ olsun.

1. $X_i \sim \operatorname{Poisson}(\lambda)$ ise sonsal dağılım $\operatorname{Gamma}(a + s, b + n)$ olur.
2. $X_i \sim \operatorname{Exp}(\lambda)$ ise sonsal dağılım $\operatorname{Gamma}(a + n, b + s)$ olur.
:::

::: proof
1. $\pi(\lambda \mid x) \propto \lambda^{a-1}e^{-b\lambda} \prod_i e^{-\lambda} \lambda^{x_i} \propto \lambda^{a+s-1}e^{-(b+n)\lambda}$; bu, bir sabit çarpan farkıyla şekli $a + s$ ve hızı $b + n$ olan gama yoğunluğudur.
2. $\pi(\lambda \mid x) \propto \lambda^{a-1}e^{-b\lambda} \prod_i \lambda e^{-\lambda x_i} = \lambda^{a+n-1}e^{-(b+s)\lambda}$.
:::

::: lean prop:conj-gamma-poisson
:::

Poisson verilerinde şekil olayları, hız ise gözlem süresinin birimlerini sayar. Sonsal ortalama $\frac{a+s}{b+n} = w_n \bar x + (1 - w_n)\frac ab$ olur; burada $w_n = \frac{n}{b+n}$. Bu da önsel ortalamanın ve en çok olabilirlik kestiriminin ağırlıklı ortalamasıdır.

::: example ex:conj-horse-kicks (At tekmeleri)
Bortkiewicz, Prusya ordusunda 200 kolordu-yılda at tekmesiyle ölümleri saydı: 109 kolordu-yılda ölüm yoktu, 65'inde bir, 22'sinde iki, 3'ünde üç ve 1'inde dört ölüm vardı [@bortkiewicz1898]. Bu, $n = 200$ kolordu-yılda $s = 122$ ölüm demektir. Ortalaması kolordu-yılda 1 ölüm ve ağırlığı 2 kolordu-yıl olan $\operatorname{Gamma}(2, 2)$ önselini alın. Sonsal dağılım $\operatorname{Gamma}(124, 202)$ olur; ortalaması $0.614$, standart sapması $\frac{\sqrt{124}}{202} = 0.055$'tir. En çok olabilirlik kestirimi $0.61$'dir ve önsel onu 0.01'den az kaydırmıştır (@fig:conj-gamma-poisson).
:::

::: example ex:conj-bus (Otobüs beklerken)
Canan, durağında otobüsler arasındaki 10 aralığı ölçer. Aralıkların toplamı $s = 85$ dakikadır. Onları bağımsız $\operatorname{Exp}(\lambda)$ olarak modeller; burada $\lambda$, dakika başına otobüs geliş hızıdır. Önseli $\operatorname{Gamma}(2, 20)$'dir; ortalaması $0.1$, yani 10 dakikada bir otobüstür ve ağırlığı 20 dakikada 2 aralıktır. @prop:conj-gamma-poisson önermesinin 2. maddesi sonsal dağılımı $\operatorname{Gamma}(12, 105)$ olarak verir. Ortalaması dakikada $\frac{12}{105} = 0.114$ otobüs, standart sapması $\frac{\sqrt{12}}{105} = 0.033$'tür. En çok olabilirlik kestirimi $\frac{10}{85} = 0.118$'dir. $\lambda$ için $\%95$'lik eşit kuyruklu aralık $[0.059, 0.187]$'dir. Bu yüzden ortalama aralık $\frac1\lambda$, 0.95 olasılıkla $[5.3, 16.9]$ dakika içindedir.
:::

Burada iki parametrenin rolleri yer değiştirir. Üstel verilerde şekil gözlemleri sayar, hız ise bekleme sürelerini toplar. Her iki durumda da önsel, daha önceki veriler gibi davranır: $b$ zaman biriminde $a$ olay.

::: figure fig:conj-gamma-poisson {fig=p2-conj-gamma-poisson width=0.8}
Kolordu-yıl başına at tekmesiyle ölüm hızı $\lambda$. $\operatorname{Gamma}(2, 2)$ önseli (kesikli çizgi, görünür olması için 10 katına büyütülmüştür) $[0, 3]$ üzerine yayılmıştır. $\operatorname{Gamma}(124, 202)$ sonsal dağılımı (sürekli çizgi) 0.614'te dar bir tepedir ve en çok olabilirlik kestirimi 0.61'in (dikey çizgi) yanındadır.
:::

## Varyansı bilinen normal veriler

::: theorem thm:conj-normal-normal (Normal önsel, normal veri)
$\mu \sim \operatorname{N}(\mu_0, \tau_0^2)$ olsun ve $X_1, \dots, X_n$, $\mu$ verildiğinde bağımsız $\operatorname{N}(\mu, \sigma^2)$ olsun; $\sigma^2$ bilinsin. Veriler verildiğinde $\mu \sim \operatorname{N}(\mu_n, \tau_n^2)$ olur; burada
$$ \frac{1}{\tau_n^2} = \frac{1}{\tau_0^2} + \frac{n}{\sigma^2} , \qquad \mu_n = \tau_n^2 \Big( \frac{\mu_0}{\tau_0^2} + \frac{n \bar x}{\sigma^2} \Big) . $$
:::

::: proof
$\sum_i (x_i - \mu)^2 = \sum_i (x_i - \bar x)^2 + n(\bar x - \mu)^2$ olduğundan olabilirlik fonksiyonu $\exp\big(-\frac{n(\mu - \bar x)^2}{2\sigma^2}\big)$ ile orantılıdır. Böylece
$$ \pi(\mu \mid x) \propto \exp\Big( -\frac{(\mu - \mu_0)^2}{2\tau_0^2} - \frac{n(\mu - \bar x)^2}{2\sigma^2} \Big) . $$
Üs, $\mu$'de baş katsayısı $\frac{1}{\tau_0^2} + \frac{n}{\sigma^2} = \frac{1}{\tau_n^2}$ ve doğrusal katsayısı $-2\big(\frac{\mu_0}{\tau_0^2} + \frac{n\bar x}{\sigma^2}\big) = -\frac{2\mu_n}{\tau_n^2}$ olan bir ikinci dereceden ifadenin $-\frac12$ katıdır. Tam kareye tamamlamak $-\frac{(\mu - \mu_n)^2}{2\tau_n^2}$ artı bir sabit verir. Bu, $\operatorname{N}(\mu_n, \tau_n^2)$ yoğunluğunun üssüdür.
:::

::: lean thm:conj-normal-normal
:::

Bir varyansın çarpmaya göre tersine kesinlik denir. Teorem kesinliklerin toplandığını söyler: sonsal kesinlik, önsel kesinlik ile $\bar x$'in $\frac{n}{\sigma^2}$ kesinliğinin toplamıdır. Sonsal ortalama, $\mu_0$ ile $\bar x$'in kesinlikleriyle ağırlıklandırılmış ortalamasıdır.

::: example ex:conj-rice (Pirinç torbaları)
Bir makine pirinç torbalarını doldurur ve bir torbanın ağırlığı, standart sapması $\sigma = 4$ g olarak bilinen normal bir dağılıma sahiptir. Ayşe'nin $\mu$ ortalaması için önseli $\operatorname{N}(1000, 3^2)$ g'dir. Dokuz torbanın ortalama ağırlığı $\bar x = 1004.2$ g'dir. Kesinlikler $\frac19 = 0.111$ ve $\frac{9}{16} = 0.5625$'tir; toplamları $0.674$'tür. Böylece $\tau_n^2 = 1.485$, $\tau_n = 1.22$ g ve $\mu_n = 0.165 \cdot 1000 + 0.835 \cdot 1004.2 = 1003.51$ g olur (@fig:conj-normal-normal).
:::

::: figure fig:conj-normal-normal {fig=p2-conj-normal-normal width=0.8}
Ayşe'nin pirinç torbaları. $\operatorname{N}(1000, 9)$ önseli (kesikli çizgi), dokuz torbadan $\mu$ için olabilirlik fonksiyonu, yani $\operatorname{N}(1004.2, \frac{16}{9})$ yoğunluğu (noktalı çizgi) ve $\operatorname{N}(1003.51, 1.485)$ sonsal dağılımı (sürekli çizgi). Kesinlikler toplandığı için sonsal dağılım ikisinden de daha dardır.
:::

## Birkaç kategori

Olasılıkları $p = (p_1, \dots, p_m)$ olan $m$ kategorideki veriler için $(n_1, \dots, n_m)$ sayıları multinom dağılıma sahiptir ve olabilirlik fonksiyonu $\prod_j p_j^{n_j}$'dir. $\{p_j \ge 0, \sum_j p_j = 1\}$ simpleksi üzerindeki $\operatorname{Dir}(a_1, \dots, a_m)$ Dirichlet dağılımının yoğunluğu $\prod_j p_j^{a_j - 1}$ ile orantılıdır. @thm:conj-beta-binomial için yapılan hesabın aynısı, $\operatorname{Dir}(a_1 + n_1, \dots, a_m + n_m)$ sonsal dağılımını verir. $m = 2$ için bu, beta-binom çiftidir.

## Üstel aileler

Yukarıdaki çiftlerin hepsi tek bir teoremin örnekleridir. Modeli doğal biçimiyle bir üstel aile olarak yazın (@def:pest-exponential-family): $f(x \mid \eta) = h(x) \exp(\eta \cdot T(x) - A(\eta))$.

::: theorem thm:conj-expfam-conjugate (Bir üstel ailenin eşlenik önselleri)
$\nu \in \mathbb{R}^k$ ve $n_0 > 0$ için $c(\nu, n_0) = \int \exp(\eta \cdot \nu - n_0 A(\eta)) \, d\eta < \infty$ olsun ve şu yoğunluğu alın:
$$ \pi(\eta \mid \nu, n_0) = \frac{\exp(\eta \cdot \nu - n_0 A(\eta))}{c(\nu, n_0)} . $$
Modelden bağımsız $x_1, \dots, x_n$ verildiğinde sonsal dağılım $\pi(\eta \mid \nu + \sum_i T(x_i), \, n_0 + n)$ olur. Dolayısıyla bu aile eşleniktir.
:::

::: lean thm:conj-expfam-conjugate
:::

İspat @exr:conj-expfam alıştırmasıdır. Önsel, yeterli istatistiğin toplamı $\nu$ olan $n_0$ önceki gözlem gibi davranır. Veriler sonsal dağılıma yalnızca @prop:pest-expfam-sufficient önermesindeki yeterli istatistik olan $\sum_i T(x_i)$ üzerinden girer. $p$ parametreli bir Bernoulli modeli için teoremdeki önsel bir beta dağılımı olur (@exr:conj-expfam).

::: pitfall pit:conj-parameter-change (Yoğunluk parametreye bağlıdır)
Parametreyi değiştirdiğimizde bir önsel yoğunluk değişir. Teorem, $\eta = \ln \frac{p}{1-p}$ üzerine bir yoğunluk koyar ve $p$ için karşılık gelen yoğunlukta fazladan bir $\big|\frac{d\eta}{dp}\big| = \frac{1}{p(1-p)}$ çarpanı bulunur. Bir parametrede düz olan bir önsel, başka bir parametrede düz değildir (@exr:conj-flat-logit).
:::

::: check chk:conj-families
1. Bir Poisson sürecinde saat başına $\lambda$ hızıyla 5 saatte 15 çağrı geliyor. $\operatorname{Gamma}(3, 1)$ önselinden sonsal dağılımı ve ortalamasını verin.
2. @thm:conj-normal-normal teoreminde $\tau_0 \to \infty$ iken sonsal dağılım nedir?
:::
