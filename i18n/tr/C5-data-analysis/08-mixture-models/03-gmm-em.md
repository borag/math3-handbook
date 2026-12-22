---
title: "EM algoritması"
source: content/C5-data-analysis/08-mixture-models/03-gmm-em.md
source_hash: "53f1c0a7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

EM algoritması örtük değişkeni olan her model için çalışır, bu yüzden onu genel olarak ifade ederiz. Gözlenen verinin tamamını $x$ ile, örtük değişkenlerin tamamını $z$ ile gösterin; $z$'nin değerleri sonlu bir $\mathcal{Z}$ kümesindedir. Model bir $f(x, z; \theta)$ ortak yoğunluğu verir ve bütün $z$'ler ve bütün $\theta$'lar için $f(x, z; \theta) > 0$ olduğunu varsayarız. Bir karışımda bu, bütün $\pi_j$ ağırlıkları pozitif olduğunda sağlanır ve onları böyle alırız. Verinin yoğunluğu
$$ f(x; \theta) = \sum_{z \in \mathcal{Z}} f(x, z; \theta) , $$
log-olabilirlik ise $\ell(\theta) = \log f(x; \theta)$'dır. Veri verildiğinde $z$'nin [[conditional-density|koşullu dağılımı]] $f(z \mid x; \theta) = f(x, z; \theta) / f(x; \theta)$'dır.

## Tam veri olabilirliği

::: definition def:gmm-complete-likelihood (Tam veri olabilirliği)
$z$ gözlenseydi kullanabileceğimiz olabilirlik olan $f(x, z; \theta)$'ya **tam veri olabilirliği** (complete-data likelihood), onun $\ell_c(\theta; z) = \log f(x, z; \theta)$ logaritmasına da tam veri log-olabilirliği denir.
:::

::: lean def:gmm-complete-likelihood
:::

Bir Gauss karışımından alınan $x_1, \dots, x_n$ örneklemi için $z = (z_1, \dots, z_n)$ etiketleri tutar, dolayısıyla $\mathcal{Z}$'nin $k^n$ elemanı vardır. $(x_i, z_i)$ ikilileri bağımsızdır, dolayısıyla
$$ \ell_c(\theta; z) = \sum_{i=1}^{n} \sum_{j=1}^{k} [z_i = j] \big( \log \pi_j + \log f(x_i; \mu_j, \Sigma_j) \big) , $$ {#eq:gmm-complete}
olur; burada $[z_i = j]$, $z_i = j$ olduğunda 1, değilse 0'dır. Bu, ağırlıklar için bir probleme ve her bileşen için birer probleme ayrılır; bu, @sec:gmm-opening kısmının birinci kolay problemidir. $x$ verildiğinde $z$'nin koşullu dağılımı, çarpanları @def:gmm-responsibility tanımındaki $P(z_i = j \mid x_i) = \gamma_{ij}$ olan, noktalar üzerinden bir çarpımdır.

## Beklenti ve maksimizasyon

$z$'yi görmeyiz, bu yüzden $\ell_c$ yerine onun, veri verildiğinde, o andaki bir $\theta'$ tahminiyle hesaplanan [[conditional-expectation|koşullu beklenen değerini]] koyarız.

::: definition def:gmm-em (EM algoritması)
İki $\theta$ ve $\theta'$ parametresi için şunu koyun:
$$ Q(\theta \mid \theta') = \sum_{z \in \mathcal{Z}} f(z \mid x; \theta') \, \log f(x, z; \theta) . $$ {#eq:gmm-q}
$\theta_0$'dan başlayan ve $t = 0, 1, 2, \dots$ için şu iki adımı yineleyen algoritmaya **EM algoritması** (EM algorithm) denir. E adımı $Q(\cdot \mid \theta_t)$ fonksiyonunu hesaplar. M adımı $\theta_{t+1}$'i, $Q(\theta \mid \theta_t)$'nin $\theta$ üzerinden bir maksimum noktası olarak alır. Genelleştirilmiş bir EM algoritması yalnızca $Q(\theta_{t+1} \mid \theta_t) \ge Q(\theta_t \mid \theta_t)$ olmasını ister.
:::

::: lean def:gmm-em
:::

Bir Gauss karışımı için $[z_i = j]$'nin koşullu beklenen değeri $\gamma_{ij}$'dir, dolayısıyla @eq:gmm-complete şunu verir:
$$ Q(\theta \mid \theta') = \sum_{i=1}^{n} \sum_{j=1}^{k} \gamma_{ij}(\theta') \big( \log \pi_j + \log f(x_i; \mu_j, \Sigma_j) \big) . $$ {#eq:gmm-q-mixture}
Demek ki E adımı $nk$ tane $\gamma_{ij}(\theta_t)$ sorumluluğunu hesaplar, M adımı da her bileşeni, $i$ noktası $\gamma_{ij}$ kez sayılarak, uydurur.

## Her adım olabilirliği yükseltir

::: theorem thm:gmm-em-ascent (EM olabilirliği azaltmaz)
$\theta_{t+1}$, $Q(\theta_{t+1} \mid \theta_t) \ge Q(\theta_t \mid \theta_t)$ eşitsizliğini sağlasın. O zaman
$$ \ell(\theta_{t+1}) - \ell(\theta_t) \ge Q(\theta_{t+1} \mid \theta_t) - Q(\theta_t \mid \theta_t) \ge 0 . $$
Birinci eşitsizlikteki eşitlik $f(\cdot \mid x; \theta_{t+1}) = f(\cdot \mid x; \theta_t)$ olmasını gerektirir.
:::

::: proof
Herhangi bir $\theta$ ve $z$ için $\log f(x, z; \theta) = \ell(\theta) + \log f(z \mid x; \theta)$'dır. $f(z \mid x; \theta_t)$ ile çarpın ve $z$ üzerinden toplayın. Ağırlıkların toplamı 1'dir, dolayısıyla
$$ Q(\theta \mid \theta_t) = \ell(\theta) + H(\theta \mid \theta_t) , \qquad H(\theta \mid \theta_t) = \sum_{z \in \mathcal{Z}} f(z \mid x; \theta_t) \log f(z \mid x; \theta) . $$
Bu özdeşliğin $\theta = \theta_t$'deki hâlini $\theta = \theta_{t+1}$'deki hâlinden çıkarın:
$$ \ell(\theta_{t+1}) - \ell(\theta_t) = \big( Q(\theta_{t+1} \mid \theta_t) - Q(\theta_t \mid \theta_t) \big) + \big( H(\theta_t \mid \theta_t) - H(\theta_{t+1} \mid \theta_t) \big) . $$
Son parantez $\sum_z f(z \mid x; \theta_t) \log \frac{f(z \mid x; \theta_t)}{f(z \mid x; \theta_{t+1})}$'dir; bu, @def:mle-kl tanımındaki $D\big( f(\cdot \mid x; \theta_t) \,\|\, f(\cdot \mid x; \theta_{t+1}) \big)$ [[kullback-leibler-divergence|Kullback-Leibler ıraksaması]]dır. Gibbs eşitsizliği (@thm:mle-gibbs) bunun en az 0 olduğunu ve eşitliğin yalnızca iki koşullu dağılım eşit olduğunda sağlandığını söyler.
:::

::: lean thm:gmm-em-ascent
:::

Demek ki $\ell(\theta_t)$ hiçbir zaman azalmaz ve $\ell$ üstten sınırlı olduğunda, @thm:gmm-unbounded teoremindeki alt eşik altında olduğu gibi, yakınsar.

## Kanıt alt sınırı

$q$, $\mathcal{Z}$ üzerinde, bütün $z$'ler için $q(z) > 0$ olan herhangi bir kütle fonksiyonu olsun.

::: definition def:gmm-elbo (Kanıt alt sınırı)
$q$ ve $\theta$'nın **kanıt alt sınırı** (evidence lower bound) ya da **ELBO** değeri şudur:
$$ F(q, \theta) = \sum_{z \in \mathcal{Z}} q(z) \log \frac{f(x, z; \theta)}{q(z)} . $$ {#eq:gmm-elbo}
:::

::: lean def:gmm-elbo
:::

Bayesçi istatistikte $f(x; \theta)$, modelin kanıtıdır.

::: proposition prop:gmm-elbo (ELBO bir alt sınırdır)
Her $q$ ve $\theta$ için $F(q, \theta) \le \ell(\theta)$'dır; eşitlik ancak ve ancak $q = f(\cdot \mid x; \theta)$ ise sağlanır.
:::

::: proof
Her $z$ için $f(x, z; \theta) = f(x; \theta) f(z \mid x; \theta)$'dır, dolayısıyla
$$ \log \frac{f(x, z; \theta)}{q(z)} = \ell(\theta) - \log \frac{q(z)}{f(z \mid x; \theta)} . $$
$q(z)$ ile çarpın ve $z$ üzerinden toplayın. $q(z)$'lerin toplamı 1'dir, dolayısıyla $\ell(\theta) - F(q, \theta) = D\big( q \,\|\, f(\cdot \mid x; \theta) \big)$ olur; bu, @def:mle-kl tanımındaki ıraksamadır. Gibbs eşitsizliği (@thm:mle-gibbs) bunun en az 0 olduğunu söyler; bütün $z$'ler için $q(z) > 0$ olduğundan eşitlik ancak ve ancak $q = f(\cdot \mid x; \theta)$ ise sağlanır.
:::

::: lean prop:gmm-elbo
:::

@exr:gmm-elbo-kl, eşitsizliğin Jensen eşitsizliğiyle ikinci bir ispatını verir.

::: proposition prop:gmm-coordinate-ascent (EM, ELBO üzerinde koordinat çıkışıdır)
1. Sabit $\theta$ için $F(q, \theta)$'nın $q$ üzerinden en büyük değeri $\ell(\theta)$'dır ve bu değer $q = f(\cdot \mid x; \theta)$'da alınır.
2. $q_t = f(\cdot \mid x; \theta_t)$ için, $c_t$ $\theta$'ya bağlı olmamak üzere $F(q_t, \theta) = Q(\theta \mid \theta_t) + c_t$'dir.
3. Demek ki E adımı $\theta = \theta_t$ iken $F$'yi $q$ üzerinden, M adımı $q = q_t$ iken $F$'yi $\theta$ üzerinden maksimize eder ve $\ell(\theta_{t+1}) \ge F(q_t, \theta_{t+1}) \ge F(q_t, \theta_t) = \ell(\theta_t)$ olur.
:::

::: proof
Madde 1, @prop:gmm-elbo önermesidir. Madde 2 için @eq:gmm-elbo içindeki logaritmayı ayırın:
$$ F(q_t, \theta) = \sum_z q_t(z) \log f(x, z; \theta) - \sum_z q_t(z) \log q_t(z) , $$
ve birinci toplam @eq:gmm-q gereğince $Q(\theta \mid \theta_t)$'dir. Madde 3'te birinci eşitsizlik @prop:gmm-elbo önermesidir. İkincisi, $\theta_{t+1}$ $Q(\cdot \mid \theta_t)$'yi ve dolayısıyla madde 2 gereğince $F(q_t, \cdot)$'yi maksimize ettiği için geçerlidir. Eşitlik ise madde 1'dir.
:::

::: lean prop:gmm-coordinate-ascent
:::

Bu, $q$ ve $\theta$ olmak üzere iki blokla, $F$ üzerinde [[coordinate-descent|koordinat çıkışı]]dır (@fig:gmm-elbo) ve Neal ile Hinton'ın bakış açısıdır [@neal1998]. Madde 3, @thm:gmm-em-ascent teoreminin ikinci bir ispatıdır.

::: figure fig:gmm-elbo {fig=c5-gmm-elbo width=0.85}
299 bekleme süresi üzerinde $k = 2$ ile EM; $\frac12$ ağırlıklarından, 84 ve 50 ortalamalarından ve ikisi de 192.30 olan varyanslardan başlatılmıştır. Kesiksiz eğri, öteki parametreler sabitken, ikinci ortalama $\mu_2$'nin fonksiyonu olarak $\ell$'dir. Kesikli eğri, $q_0$ başlangıçtaki sorumluluklar olmak üzere, aynı doğru boyunca $F(q_0, \theta)$'dır. $\ell$'nin altındadır ve ona, $\ell = -1268.08$ olan $\mu_2 = 50$'de değer. Tepesi, $\ell = -1232.45$ olan $\mu_2 = 58.81$'dedir.
:::

::: check chk:gmm-em
1. $n = 299$ ve $k = 2$ olan bir karışım için $\mathcal{Z}$'nin kaç elemanı vardır ve E adımı kaç sorumluluk hesaplar?
2. P2'nin hangi eşitsizliği @thm:gmm-em-ascent teoremini ispatlar?
3. $q$, $\theta_t$ için $x$ verildiğinde $z$'nin koşullu dağılımıysa $F(q, \theta_t)$ nedir?
:::
