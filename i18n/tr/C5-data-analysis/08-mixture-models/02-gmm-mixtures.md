---
title: "Sonlu karışımlar"
source: content/C5-data-analysis/08-mixture-models/02-gmm-mixtures.md
source_hash: "cf7aba61"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Karışımlar ve örtük değişkenler

::: definition def:gmm-mixture (Sonlu karışım)
$f_1, \dots, f_k$, $\mathbb{R}^p$ üzerinde yoğunluklar olsun ve $\pi_1, \dots, \pi_k \ge 0$ sayıları $\pi_1 + \dots + \pi_k = 1$ eşitliğini sağlasın. Yoğunluğu
$$ f(x) = \sum_{j=1}^{k} \pi_j f_j(x) $$ {#eq:gmm-mixture}
olan dağılıma, bileşenleri $f_j$ ve ağırlıkları $\pi_j$ olan bir **sonlu karışım** (finite mixture) denir. Her $f_j$'nin parametrik bir aile içinde değiştiği böyle yoğunluklardan oluşan bir aileye **karışım modeli** (mixture model) denir.
:::

::: lean def:gmm-mixture
:::

Bir karışım, iki aşamalı bir deneyin dağılımıdır. Önce, $P(z = j) = \pi_j$ olmak üzere bir $z \in \{1, \dots, k\}$ etiketi çekin. Sonra $f_z$'den $x$'i çekin. $(x, z)$ ikilisinin ortak yoğunluğu $\pi_z f_z(x)$'tir ve $z$ üzerinden toplamak, $x$'in [[marginal-distribution|marjinal yoğunluğu]] olarak @eq:gmm-mixture yoğunluğunu verir. Etiket bir **örtük değişken**dir (latent variable): modelin bir parçasıdır ve gözlenmez.

::: definition def:gmm-gaussian-mixture (Gauss karışımı)
$\mathbb{R}^p$ üzerinde $k$ bileşenli bir **Gauss karışımı** (Gaussian mixture), yoğunluğu
$$ f(x; \theta) = \sum_{j=1}^{k} \pi_j \, f(x; \mu_j, \Sigma_j) , \qquad f(x; \mu, \Sigma) = \frac{\exp\big( -\tfrac12 (x - \mu)^{\mathsf T} \Sigma^{-1} (x - \mu) \big)}{(2\pi)^{p/2} \det(\Sigma)^{1/2}} , $$ {#eq:gmm-density}
olan karışımdır; parametresi $\theta = (\pi_1, \dots, \pi_k, \mu_1, \dots, \mu_k, \Sigma_1, \dots, \Sigma_k)$'dir, burada her $\mu_j \in \mathbb{R}^p$'dir ve her $\Sigma_j$ simetrik ve [[positive-definite|pozitif tanımlı]]dır. Bu yoğunlukların ailesine **Gauss karışım modeli** (Gaussian mixture model) denir.
:::

::: lean def:gmm-gaussian-mixture
:::

@eq:gmm-density içindeki üs, @def:dmx-mahalanobis tanımındaki gibi, $x$'in $\mu_j$'den $\Sigma_j$ için [[mahalanobis-distance|Mahalanobis uzaklığı]]nın karesinin $-\frac12$ katıdır. Her bileşenin düzey kümeleri elipsoitlerdir. Modelin
$$ d = (k - 1) + kp + k \, \frac{p(p+1)}{2} $$ {#eq:gmm-params}
serbest parametresi vardır: $k - 1$ ağırlık, $k$ beklenen değer ve $k$ simetrik matris. $p = 2$ ve $k = 2$ için $d = 11$'dir.

$x_1, \dots, x_n$ örneklemi verildiğinde log-olabilirlik şudur:
$$ \ell(\theta) = \sum_{i=1}^{n} \log \sum_{j=1}^{k} \pi_j \, f(x_i; \mu_j, \Sigma_j) . $$ {#eq:gmm-loglik}
Bir toplamın logaritması parçalara ayrılmaz; kritik nokta denklemleri bütün parametreleri birbirine bağlar ve kapalı biçimde bir çözümleri yoktur.

## Etiket değişimi

Bileşenlerin sırası keyfîdir. $\{1, \dots, k\}$ kümesinin bir $\sigma$ permütasyonu için, ağırlıkları $\pi_{\sigma(j)}$, beklenen değerleri $\mu_{\sigma(j)}$ ve kovaryansları $\Sigma_{\sigma(j)}$ olan parametreyi $\theta^\sigma$ ile gösterin.

::: proposition prop:gmm-label-switching (Etiket değişimi)
Her $\sigma$ permütasyonu için bütün $x$'lerde $f(x; \theta^\sigma) = f(x; \theta)$'dır, dolayısıyla $\ell(\theta^\sigma) = \ell(\theta)$ olur. $(\mu_j, \Sigma_j)$ ikilileri birbirinden farklıysa $k!$ tane $\theta^\sigma$ parametresi de birbirinden farklıdır. Demek ki $\ell$'nin bileşenleri birbirinden farklı olan her maksimum noktası, en az $k!$ maksimum noktasından biridir.
:::

::: proof
@eq:gmm-density içindeki toplam, terimlerinin sırasına bağlı değildir, dolayısıyla yoğunluk aynıdır. Log-olabilirlik, yoğunluğun örneklem noktalarındaki değerlerinin bir fonksiyonudur, dolayısıyla o da aynıdır. $\sigma \ne \tau$ ise $\sigma(j) \ne \tau(j)$ olan bir $j$ vardır ve o zaman $\theta^\sigma$'nın $j$. bileşeni $\theta^\tau$'nunkinden farklıdır, çünkü ikililer birbirinden farklıdır.
:::

::: lean prop:gmm-label-switching
:::

Buna **etiket değişimi** (label switching) denir. Tek bir uyuma zararı yoktur. Uyumları karşılaştırdığımızda ya da onların ortalamasını aldığımızda ise önem kazanır: bir çalıştırmanın 1. bileşeni, başka bir çalıştırmanın 2. bileşeni olabilir.

Ağırlığı 0 olan bir bileşen ya da iki eşit bileşen de eşit yoğunluklar verir. Yakowitz ve Spragins'in bir teoremi başka durum olmadığını söyler [@yakowitz1968]. Ağırlıkları pozitif, bileşenleri birbirinden farklı ve yoğunlukları aynı olan iki Gauss karışımının bileşenleri ve ağırlıkları, sıra farkıyla, aynıdır [@mclachlan2000]. Demek ki model, bileşenlerinin sırası farkıyla [[identifiable-model|tanımlanabilir]]dir.

## Olabilirlik sınırsızdır

::: theorem thm:gmm-unbounded (Bir Gauss karışımının olabilirliği sınırsızdır)
$k \ge 2$ ve $x_1, \dots, x_n \in \mathbb{R}^p$ olsun.

1. @eq:gmm-loglik ile verilen log-olabilirliğin, @def:gmm-gaussian-mixture tanımındaki parametreler üzerinde bir üst sınırı yoktur.
2. $\varepsilon > 0$ olsun. Her $\Sigma_j$'nin her [[eigenvalue|özdeğeri]]nin en az $\varepsilon$ olduğu parametreler üzerinde $\ell(\theta) \le -\frac{np}{2} \log(2\pi\varepsilon)$ olur.
:::

::: proof
Madde 1 için herhangi bir $\mu_1$ ve herhangi bir pozitif tanımlı $\Sigma_1$ sabitleyin, $\pi_1 = \pi_2 = \frac12$ ve $j > 2$ için $\pi_j = 0$ alın ve $s > 0$ olmak üzere $\mu_2 = x_1$ ve $\Sigma_2 = s^2 I$ koyun. @eq:gmm-loglik içindeki iç toplamın her terimi en az 0'dır. $i \ge 2$ için birinci terimi tutun: $f(x_i; \theta) \ge \frac12 f(x_i; \mu_1, \Sigma_1)$. $i = 1$ için, üssün 0 olduğu ikinci terimi tutun:
$$ f(x_1; \theta) \ge \tfrac12 \, (2\pi s^2)^{-p/2} . $$
Demek ki $c$, $s$'ye bağlı olmamak üzere $\ell(\theta) \ge c - p \log s$ olur. $s \to 0$ iken sağ taraf $+\infty$'a ıraksar.

Madde 2 için $\Sigma$'nın bütün özdeğerleri en az $\varepsilon$ olsun. Determinant özdeğerlerin çarpımı olduğundan $\det \Sigma \ge \varepsilon^p$'dir; $\Sigma^{-1}$ pozitif tanımlı olduğundan da @eq:gmm-density içindeki üs en çok 0'dır. Dolayısıyla $f(x; \mu, \Sigma) \le (2\pi\varepsilon)^{-p/2}$ olur. Karışımın yoğunluğu, böyle değerlerin $\pi_j$ ağırlıklarıyla bir ortalamasıdır, dolayısıyla aynı sınırı sağlar. Logaritma alın ve $n$ nokta üzerinden toplayın.
:::

::: lean thm:gmm-unbounded
:::

@fig:gmm-unbounded, madde 1'i bekleme süreleri üzerinde gösterir. İlk bekleme süresi 80 dakikadır ve bekleme süreleri tam dakikalarla kaydedildiğinden 13 bekleme süresi tam 80'dir. Bu 13 sürenin her biri $-\log s$ kazanır; dolayısıyla $s$'nin onda birine her inişinde eğri $13 \log 10 \approx 29.93$ yükselir.

::: figure fig:gmm-unbounded {fig=c5-gmm-unbounded width=0.85}
$\frac12 \mathcal{N}(72.31, 13.87^2) + \frac12 \mathcal{N}(80, s^2)$ karışımı için bekleme sürelerinin log-olabilirliği, logaritmik ölçekteki $s$'ye karşı. $s = 0.26$ yakınında en küçük değeri olan $-1362.98$'i alır, sonra $s \to 0$ iken sınırsız büyür. Kesikli çizgi, @sec:gmm-opening kısmındaki uyumun $-1157.54$ log-olabilirliğidir; eğri bunu $s = 3.3 \cdot 10^{-8}$'de geçer.
:::

Tek bir nokta üzerindeki sivri tepe, tam dakikalara yuvarlanmış veri için kötü bir modeldir. Madde 2'deki gibi özdeğerleri alttan sınırlayabilir, küçük varyansları cezalandıran bir önsel ekleyebilir ya da EM'yi sivri tepelerden uzakta başlatabiliriz. Bu bölüm birincisini ve üçüncüsünü yapar. Her uyum özdeğerlere $\varepsilon = 10^{-6}$ varyans alt eşiğini koyar. Metnin tuttuğu uyumlarda bu eşik etkin değildir. @exr:gmm-waits-bic, eşiğin etkin olduğu bir uyumu gösterir ve @sec:gmm-convergence kısmı böyle uyumları atar.

## Sorumluluklar

::: definition def:gmm-responsibility (Sorumluluk)
@eq:gmm-mixture karışımı ve $f(x) > 0$ olan bir $x$ noktası için, $j$ bileşeninin $x$ için taşıdığı **sorumluluk** (responsibility) şudur:
$$ \gamma_j(x) = P(z = j \mid x) = \frac{\pi_j f_j(x)}{\sum_{l=1}^{k} \pi_l f_l(x)} . $$ {#eq:gmm-responsibility}
Bir örneklem için $\gamma_{ij} = \gamma_j(x_i)$ yazarız; $j$ bileşeninin yumuşak sayımı için de $N_j = \sum_{i=1}^n \gamma_{ij}$ yazarız.
:::

::: lean def:gmm-responsibility
:::

Bir noktanın sorumlulukları en az 0'dır ve toplamları 1'dir, dolayısıyla yumuşak bir etikettirler. Sorumluluğu en büyük olan etiket bir sert kümedir. 299 bekleme süresinin 19'unda iki sorumluluk da 0.1 ile 0.9 arasındadır.

::: check chk:gmm-mixtures
1. $p = 2$ boyutta $k = 3$ bileşenli bir Gauss karışımının kaç serbest parametresi vardır?
2. @thm:gmm-unbounded ispatında, iç toplamın biri dışındaki bütün terimlerini neden atabiliriz?
3. Bir bileşenin ağırlığı 0.5'tir ve $p = 2$ boyutta kovaryansı $\varepsilon I$'dır. $\pi_j f(x; \mu_j, \Sigma_j)$ parçasının alabileceği en büyük değer nedir?
:::
