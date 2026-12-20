---
title: "Bağlantı: rastgele değişkenler ve dağılımları"
source: content/N6-measure/04-measurable-functions/08-mfn-link-p1.md
source_hash: "1bdd19c1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

P1, olasılığı rastgele değişkenler, onların dağılımları ve dağılım fonksiyonları üzerine kurdu. Bu kısım, bu üç fikri bu bölümün diliyle okur. Sonraki bölümler bu kısma dayanmaz.

## Ölçü diliyle rastgele değişkenler {#sec:mfn-probability link=P1}

### Rastgele değişkenler ölçülebilir fonksiyonlardır

Bir $(\Omega, \mathcal{F}, \mathbb{P})$ olasılık uzayında bir [[random-variable|rastgele değişken]] (@def:random-variable), @def:mfn-measurable anlamında ölçülebilir bir $X : \Omega \to \mathbb{R}$ dönüşümüdür. Burada $\Omega$ üzerinde $\mathcal{F}$, $\mathbb{R}$ üzerinde Borel kümeleri alınır. P1, yarı doğruların yeterli olduğunu ispatladı: @prop:rv-halflines. Bu, $\{f > t\}$ kümelerinin yerine $\{X \le x\}$ kümelerinin konduğu @prop:mfn-test-sets sonucudur.

Bu bölümün teoremleri P1'e çalışma kurallarını verir. $X$ ve $Y$ rastgele değişken ise, @thm:mfn-operations ve @prop:mfn-composition gereğince $X + Y$, $XY$, $\max(X, Y)$ ve her Borel fonksiyonu $g$ için $g(X)$ de rastgele değişkendir. $X_1, X_2, \dots$ rastgele değişken ise $\sup_n X_n$ ve $\limsup_n X_n$, $\overline{\mathbb{R}}$ içinde değer alan rastgele değişkenlerdir (@thm:mfn-limits). Dizinin yakınsadığı küme bir olaydır (@exr:mfn-convergence-set). Bu yüzden [[almost-sure-convergence|hemen hemen kesin yakınsama]] (@def:almost-sure-convergence) tanımındaki olasılığın bir anlamı vardır.

### Dağılım, görüntü ölçüsüdür

$X$'in [[distribution|dağılımı]] $\mu_X(B) = \mathbb{P}(X \in B)$ ile tanımlanır (@def:distribution). $\{X \in B\} = X^{-1}(B)$ olduğundan şu eşitlik geçerlidir:
$$ \mu_X = X_*\mathbb{P} , $$
yani $\mathbb{P}$'nin $X$ altındaki görüntüsüdür. @prop:mfn-image-measure gereğince bu, $\mathbb{R}$'nin Borel kümeleri üzerinde bir olasılıktır. Aynı önerme gereğince, bir Borel fonksiyonu $g$ için $g(X)$'in dağılımı şudur:
$$ \mu_{g(X)} = (g \circ X)_*\mathbb{P} = g_*\mu_X . $$
Demek ki $g(X)$'in dağılımı yalnızca $g$'ye ve $X$'in dağılımına bağlıdır, $\Omega$ uzayına bağlı değildir. Örneğin $U$, $[0, 1]$ üzerinde düzgün olsun, yani $[0, 1]$ üzerinde $\mu_U = m$ olsun. $U^2$'nin dağılımı, $m$'nin $x \mapsto x^2$ altındaki görüntüsüdür. Bu, @fig:mfn-image içindeki $\nu$ ölçüsüdür ve $(0, 1]$ üzerinde $\frac{1}{2\sqrt{y}}$ [[density|yoğunluğuna]] sahiptir (@def:density).

$X$'in [[distribution-function|dağılım fonksiyonu]] $F_X(x) = \mu_X((-\infty, x])$ ile tanımlanır (@def:distribution-function). Yani Bölüm 3 anlamında $\mu_X$ ölçüsünün dağılım fonksiyonudur. @sec:mfn-image içindeki $\lambda_X$ dağılım fonksiyonu, $|X|$'in kuyruğudur:
$$ \lambda_X(t) = \mathbb{P}(|X| > t) = 1 - F_{|X|}(t) . $$
P1'in ters dönüşüm teoremi (@thm:inverse-transform), @sec:mfn-image içindeki $G_*m = \mu_F$ ifadesidir: kantil fonksiyonu $G$, $(0, 1)$ üzerindeki düzgün dağılımı, dağılım fonksiyonu $F$ olan dağılıma taşır.

### Hemen hemen kesin yakınsama neredeyse düzgündür

Bir olasılık uzayı sonlu ölçüye sahiptir, bu yüzden Egorov teoremi ona uygulanır. $X_n \to X$ hemen hemen kesin ise her $\varepsilon > 0$ için $\mathbb{P}(A) > 1 - \varepsilon$ olan ve üzerinde $X_n \to X$ düzgün olan bir $A$ olayı vardır. O zaman her $\delta > 0$ için, $A$ üzerinde her $n \ge N$ için $|X_n - X| < \delta$ olacak bir $N$ vardır. Bu yüzden $n \ge N$ için $\mathbb{P}(|X_n - X| \ge \delta) \le \varepsilon$ olur. Bu, hemen hemen kesin yakınsamanın olasılıkta yakınsamayı gerektirdiğini bir kez daha ispatlar (@prop:as-implies-probability). @ex:lln-typewriter içindeki daktilo dizisi hiçbir noktada yakınsamaz, bu yüzden Egorov teoremi onun hakkında bir şey söylemez.

::: check chk:mfn-link-p1
1. $U$, $[0, 1]$ üzerinde düzgün olsun ve $X = 2U$ olsun. $X$'in dağılımını bir görüntü ölçüsü olarak yazın ve $\mu_X([0, 1])$ değerini bulun.
2. $X$, $1$ ve $-1$ değerlerini her biri $\frac12$ olasılıkla alsın. $X^2$'nin dağılımını bulun.
:::
