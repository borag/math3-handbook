---
title: "Sonsal dağılımın özetleri"
source: content/P2-statistics/07-bayesian-inference/04-conj-summaries.md
source_hash: "3f479088"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonsal dağılım bütün bir dağılımdır, bir rapor ise birkaç sayıya ihtiyaç duyar. Olağan nokta özetleri **sonsal ortalama** (posterior mean) $E(\theta \mid x) = \int \theta \, \pi(\theta \mid x) \, d\theta$, sonsal ortanca ve sonsal moddur. Sonsal mod, $\pi(\theta \mid x)$ değerini en büyük yapan değerdir. Düz bir önsel dağılımla mod, en çok olabilirlik kestirimidir. Tek tepeli simetrik bir dağılımda üçü birbirine eşittir. Çarpık bir sonsal dağılımda üçü farklıdır ve @sec:conj-decision, bir kayıp fonksiyonunun bunlar arasında nasıl seçim yaptığını açıklar.

::: example ex:conj-point-summaries (Bir sonsal dağılımın üç özeti)
Minh'in $\operatorname{Beta}(16, 8)$ sonsal dağılımı için ortalama $0.667$, ortanca $0.671$ ve mod $0.682$'dir. Çarpık bir sonsal dağılım bunları birbirinden daha çok ayırır. Kenji 12 denemede 2 başarı görüyor ve düzgün önsel dağılım $\operatorname{Beta}(3, 11)$ verir. Ortalaması $\frac{3}{14} = 0.214$, ortancası $0.200$ ve modu $\frac{2}{12} = 0.167$'dir.
:::

## İnanılır aralıklar

::: definition def:conj-credible (İnanılır küme)
$0 < \alpha < 1$ olsun. Bir $C(x) \subseteq \Theta$ kümesi $P(\theta \in C(x) \mid x) = \int_{C(x)} \pi(\theta \mid x) \, d\theta \ge 1 - \alpha$ koşulunu sağlıyorsa bu kümeye $1 - \alpha$ **inanılır aralık** (credible interval) ya da inanılır küme denir. Sonsal kantil fonksiyonu $Q(\cdot \mid x)$ olan gerçek değerli bir parametre için eşit kuyruklu aralık $[Q(\frac\alpha2 \mid x), Q(1 - \frac\alpha2 \mid x)]$ aralığıdır.
:::

::: lean def:conj-credible
:::

Eşit kuyruklu aralık, her kuyruğa $\frac\alpha2$ olasılığı koyar. Beta ve gama sonsal dağılımları için kantiller, Bölüm 2'deki `dist` paketinde olduğu gibi, eksik beta ve gama fonksiyonlarından gelir.

::: example ex:conj-equal-tailed (Eşit kuyruklu aralıklar)
$\operatorname{Beta}(16, 8)$ için $\%95$'lik eşit kuyruklu aralık $[0.471, 0.836]$'dır. Minh şunu söyleyebilir: veri ve önsel dağılım verildiğinde oran bu aralıkta 0.95 olasılıkla yer alır. @ex:conj-horse-kicks örneğindeki at tekmesi verileri için $\operatorname{Gamma}(124, 202)$ sonsal dağılımı, kolordu-yıl başına ölüm sayısı için $\%95$'lik aralığı $[0.511, 0.727]$ olarak verir.
:::

Sonsal dağılım çarpık olduğunda eşit kuyruklu aralık en kısa aralık değildir. Verilen bir olasılığa sahip en kısa küme, yoğunluğun en büyük olduğu noktaları içerir.

::: definition def:conj-hpd (En yüksek sonsal yoğunluk kümesi)
$c$, $P(\theta \in C \mid x) \ge 1 - \alpha$ koşulunu sağlayan en büyük sayı olmak üzere, $C = \{\theta : \pi(\theta \mid x) \ge c\}$ kümesine $1 - \alpha$ **en yüksek sonsal yoğunluk aralığı** (highest posterior density interval) ya da HPD kümesi denir.
:::

::: lean def:conj-hpd
:::

Bir HPD kümesinin içindeki her noktanın sonsal yoğunluğu, dışındaki her noktanın sonsal yoğunluğundan yüksektir. Sürekli bir sonsal dağılım için HPD kümesi, olasılığı $1 - \alpha$ olan kümeler arasında en küçük uzunluğa sahiptir (@exr:conj-compute-hpd). Yoğunluğun tek tepesi varsa HPD kümesi, $\pi(l \mid x) = \pi(u \mid x)$ olan bir $[l, u]$ aralığıdır. Bulmak için olasılığı $1 - \alpha$ olan aralıklar arasında en kısa olanı arayın.

::: algorithm alg:conj-hpd (Tek tepeli bir sonsal dağılımın HPD aralığı)
Girdi: sonsal kantil fonksiyonu $Q$ ve $1 - \alpha$ düzeyi.

1. $u \in [0, \alpha]$ için $w(u) = Q(u + 1 - \alpha) - Q(u)$ olsun. Bu, $u$ kantilinden başlayan ve olasılığı $1 - \alpha$ olan aralığın uzunluğudur.
2. $w$ fonksiyonunu $[0, \alpha]$ üzerinde altın oran araması ile en küçük yapın: iki iç nokta tutun, bu noktalarda $w$ değerlerini karşılaştırın ve arama aralığının büyük değerin ötesindeki parçasını atın. Arama aralığı bir toleranstan kısa olunca durun.
3. Son $u^*$ için $[Q(u^*), Q(u^* + 1 - \alpha)]$ aralığını döndürün.
:::

Tek tepeli bir yoğunluk için $w$, $[0, \alpha]$ üzerinde tek bir minimuma sahiptir. Minimumda $w'(u) = \frac{1}{\pi(Q(u + 1 - \alpha))} - \frac{1}{\pi(Q(u))} = 0$ olur, yani iki uçta yoğunluklar eşittir. Aşağıdaki Go kodu algoritmayı izler.

```go file=examples/P2/bayes/bayes.go region=hpd
// HPD returns the shortest interval [q(u), q(u+level)] with the posterior
// probability level, for a posterior with one peak and the quantile
// function q (alg:conj-hpd). It minimizes the length over u in
// [0, 1-level] by golden section search.
func HPD(q func(float64) float64, level float64) (lo, hi float64) {
    width := func(u float64) float64 { return q(u+level) - q(u) }
    g := (math.Sqrt(5) - 1) / 2
    a, b := 0.0, 1-level
    for b-a > 1e-12 {
        u1, u2 := b-g*(b-a), a+g*(b-a)
        if width(u1) < width(u2) {
            b = u2
        } else {
            a = u1
        }
    }
    u := (a + b) / 2
    return q(u), q(u + level)
}
```

::: example ex:conj-hpd (Çarpık bir sonsal dağılım)
Kenji'nin $\operatorname{Beta}(3, 11)$ sonsal dağılımı için $\%95$'lik eşit kuyruklu aralık $[0.050, 0.454]$'tür ve uzunluğu $0.404$'tür. HPD aralığı $[0.032, 0.421]$'dir ve uzunluğu $0.389$'dur. Aralık sola, tepeye doğru kayar ve uzun sağ kuyruğun bir kısmını atar (@fig:conj-credible). Minh'in $\operatorname{Beta}(16, 8)$ dağılımı için HPD aralığı $[0.481, 0.845]$'tir ve iki aralık 0.01 kadar farklıdır.
:::

::: figure fig:conj-credible {fig=p2-conj-credible width=0.8}
$\operatorname{Beta}(3, 11)$ sonsal dağılımı için iki $\%95$'lik aralık. $[0.050, 0.454]$ eşit kuyruklu aralığı her kuyrukta $\%2.5$ bırakır. $[0.032, 0.421]$ HPD aralığı daha kısadır ve iki ucunun yoğunluğu aynıdır (yatay doğru).
:::

## Parametrenin bir fonksiyonu için aralıklar

Soru çoğu zaman $\theta$'nın bir fonksiyonu hakkındadır; örneğin $\frac{p}{1-p}$ bahis oranı ya da @ex:conj-bus örneğindeki $\frac1\lambda$ ortalama aralık gibi. $g(\theta)$'nın sonsal dağılımı, $\theta$'nın sonsal dağılımından çıkar ve yeni bir veriye ya da yeni bir önsel dağılıma gerek yoktur. Artan bir $g$ için $g(\theta)$'nın $u$ kantili, $\theta$'nın $u$ kantilinin $g$ altındaki değeridir. Bu yüzden $g(\theta)$ için eşit kuyruklu aralık, $\theta$ için eşit kuyruklu aralığın görüntüsüdür. Azalan bir $g$ için iki uç yer değiştirir.

HPD aralığı bu özelliğe sahip değildir. $g(\theta)$'nın yoğunluğu, iki uçtaki yükseklikleri değiştiren $|\frac{d}{dy} g^{-1}(y)|$ çarpanını taşır. Bu yüzden $\theta$ için HPD aralığının görüntüsü genel olarak $g(\theta)$ için HPD aralığı değildir.

::: example ex:conj-odds (Çimlenmenin bahis oranı)
Minh'in $\operatorname{Beta}(16, 8)$ sonsal dağılımı için $p$'nin $\%95$'lik eşit kuyruklu aralığı $[0.471, 0.836]$'dır. $p \mapsto \frac{p}{1-p}$ dönüşümü artandır, bu yüzden bahis oranı için eşit kuyruklu aralık $[\frac{0.471}{0.529}, \frac{0.836}{0.164}] = [0.890, 5.11]$'dir. $p$ için HPD aralığı $[0.481, 0.845]$'tir ve görüntüsü $[0.927, 5.44]$'tür. Bahis oranlarının kendi HPD aralığı, kantillerinden @alg:conj-hpd ile hesaplandığında $[0.671, 4.46]$ çıkar. Bahis oranlarının sağ kuyruğu uzundur ve en kısa aralık sola kayar.
:::

En çok olabilirlik kestirimine dayanan bir güven aralığı, delta yöntemiyle her $g$ için yeni bir standart hata gerektirir. Bayesçi cevap ise yalnızca sonsal dağılımın kantillerini gerektirir.

## İnanılır aralıklar ve güven aralıkları

Bir güven aralığı ile bir inanılır aralık farklı soruları yanıtlar. Bölüm 5'teki güven düzeyi, $\theta$ sabitken tekrarlanan örneklemler üzerinden bir olasılıktır (@def:cint-coverage). İnanılır düzey ise veri sabitken $\theta$ üzerinden bir olasılıktır. 20 denemede 14 çimlenme için düzgün önsel dağılım $\%95$'lik inanılır aralığı $[0.478, 0.854]$ olarak verir ve Clopper-Pearson aralığı (@def:cint-clopper-pearson) $[0.457, 0.881]$'dir. İkisi yakındır ama eşit değildir.

Bir inanılır aralığın kendine ait bir kapsaması olabilir. $n = 20$ için düzgün önsel dağılımdan gelen eşit kuyruklu aralığın [[coverage-probability|kapsama olasılığı]] $p = 0.3$'te $0.975$ ve $p = 0.05$'te $0.925$'tir. Önsel dağılım üzerinden ortalaması alındığında kapsaması tam olarak $0.95$'tir, çünkü kule kuralından $P(\theta \in C(X)) = E\big(P(\theta \in C(X) \mid X)\big) = 0.95$ olur. Sabit tek bir $\theta$ için böyle bir güvence yoktur. @sec:conj-normal-gamma, iki aralığın çakıştığı bir durum bulur.

::: pitfall pit:conj-credible-confidence (Bir güven aralığını inanılır aralık gibi okumak)
“Gerçek ortalama $[0.70, 2.46]$ aralığında 0.95 olasılıkla yer alır” cümlesi bir sonsal dağılım hakkında bir ifadedir. Aralığı bir inanılır aralık yapan bir önsel dağılım verilmedikçe, bir güven aralığı bunu desteklemez. Bir inanılır aralık da her $\theta$ için uzun dönemli kapsama hakkında bir iddiayı desteklemez.
:::

::: check chk:conj-summaries
1. Tek tepeli simetrik bir sonsal dağılımın HPD aralığı neden eşit kuyruklu aralığa eşittir?
2. Bir sonsal dağılımın birbirinden ayrı iki tepesi var. HPD kümesi bir aralık mıdır?
:::
