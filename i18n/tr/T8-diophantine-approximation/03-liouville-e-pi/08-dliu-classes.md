---
title: Mahler'in sınıfları
source: content/T8-diophantine-approximation/03-liouville-e-pi/08-dliu-classes.md
source_hash: "d60a54cf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kesirler, derecesi $1$ olan tam sayı katsayılı polinomların kökleridir. Mahler gerçek sayıları, her dereceden tam sayı katsayılı polinomların değerlerine göre sınıflandırdı. $\lvert P(\xi)\rvert$ küçükse ve $0$ değilse, $P$'nin katsayıları ne kadar büyük olmak zorundadır?

Tam sayı katsayılı bir $P$ polinomunun $H(P)$ yüksekliği, katsayılarının mutlak değerlerinin en büyüğüdür. Bir $\xi$ gerçek sayısı ve $n \geq 1$ için $w_n(\xi) \in [0, \infty]$, aşağıdaki koşulu sağlayan $w \geq 0$ sayılarının en küçük üst sınırı olsun:
$$ 0 < \lvert P(\xi)\rvert < H(P)^{-w} $$ {#eq:dliu-mahler}
eşitsizliği, derecesi en çok $n$ olan sonsuz sayıda tam sayı katsayılı $P$ polinomu için geçerlidir. Böyle bir $w$ yoksa bu değer $0$ olsun. $w(\xi) = \limsup_{n \to \infty}w_n(\xi)/n$ olsun.

::: definition def:dliu-mahler-classes (Mahler'in sınıfları)
Bir $\xi$ gerçek sayısına

- $w(\xi) = 0$ ise A-sayısı;
- $0 < w(\xi) < \infty$ ise S-sayısı;
- $w(\xi) = \infty$ ve her $n$ için $w_n(\xi) < \infty$ ise T-sayısı;
- en az bir $n$ için $w_n(\xi) = \infty$ ise U-sayısı denir.
:::

Bir gerçek sayı bu sınıfların yalnız birindedir, çünkü $w_n(\xi) = \infty$ olması bütün $n' \geq n$ için $w_{n'}(\xi) = \infty$ olmasını gerektirir. A-sayıları, gerçek cebirsel sayılardır [@ooto2019]. Liouville sayıları son sınıfa aittir.

::: proposition prop:dliu-u-numbers (Birinci derece) {lean="none: Mathlib has no classes of Mahler"}
$\xi$ irrasyonel olsun. O zaman $w_1(\xi) = \mu(\xi) - 1$ olur. Özel olarak her Liouville sayısı bir U-sayısıdır.
:::

::: proof
$q \geq 1$ ve $\lvert P(\xi)\rvert < 1$ olmak üzere $P = qx - p$ olsun. O zaman $\lvert P(\xi)\rvert = q\lvert\xi - p/q\rvert$ ve $q \leq H(P) \leq (\lvert\xi\rvert + 1)q$ olur. Demek ki sabit bir çarpan farkıyla $H(P)$, $q$'dur. Bu sabit bir üssü değiştirmez, çünkü $H(P)$ her iki problemde de sınırsızdır.

$\nu < \mu(\xi)$ ve $\nu > 1$ ise, en sade biçimdeki sonsuz sayıda $p/q$ kesri $q\lvert\xi - p/q\rvert < q^{-(\nu-1)}$ eşitsizliğini sağlar. Demek ki $w_1(\xi) \geq \mu(\xi) - 1$ olur.

Tersine $w > 0$ olsun ve derecesi en çok $1$ olan sonsuz sayıda $P$, @eq:dliu-mahler eşitsizliğini sağlasın. Sabitler bu eşitsizliği sağlamaz, çünkü mutlak değerleri en az $1$'dir. $P$ yerine $-P$ koyarak $q \geq 1$ alabiliriz. $k \geq 1$ ve $P_0$'ın katsayıları aralarında asal olmak üzere $P = kP_0$ yazalım. O zaman $P_0$ da @eq:dliu-mahler eşitsizliğini sağlar. Yalnızca sonlu sayıda $P_0$ ortaya çıksaydı, bunlardan biri sonsuz sayıda $k$ ile ortaya çıkardı. Ama bütün bu $k$ değerleri için $\lvert P_0(\xi)\rvert < k^{-1-w}H(P_0)^{-w}$ olması yanlıştır, çünkü $P_0(\xi) \neq 0$'dır. Demek ki en sade biçimde sonsuz sayıda kesir vardır ve $\mu(\xi) \geq w + 1$ olur.

Bir Liouville sayısı için @prop:dliu-measure-exponent gereğince $\mu(\xi) = \infty$ olur, dolayısıyla $w_1(\xi) = \infty$ olur.
:::

Tipik olan sınıf hangisidir? @thm:dliu-residual-null gereğince hemen hemen hiçbir sayı Liouville sayısı değildir. Çok daha fazlası doğrudur.

::: theorem thm:dliu-almost-s (Hemen her sayı bir S-sayısıdır, ispatsız) {lean="none: not in Mathlib"}
Lebesgue ölçüsü anlamında hemen her gerçek sayı bir S-sayısıdır.
:::

::: theorem thm:dliu-e-s (Popken, ispatsız) {lean="none: not in Mathlib"}
$e$ sayısı bir S-sayısıdır.
:::

Her ikisi de kaynaklarıyla birlikte [@ooto2019] makalesinin girişindedir. Birincisi Mahler'in teorisine aittir [@mahler1932], ikincisi ise Popken'in çalışmasından gelir [@popken1929]. Sınıf kararlıdır: tam sayı katsayılı ve $P \neq 0$ olan bir $P(x, y) = 0$ polinom denkleminin kökleri olan iki aşkın gerçek sayı aynı sınıftadır [@ooto2019]. $L$ bir U-sayısı ve $e$ bir S-sayısı olduğundan, $e$ ile Liouville sabiti arasında böyle bir denklem yoktur. İlk T-sayılarını, Mahler'in tanımından otuz yıldan fazla bir süre sonra Schmidt buldu.

::: remark rem:dliu-transcendence-measure (Aşkınlık ölçüleri)
$\xi$ aşkın olsun. Derecesi en çok $n$ ve yüksekliği en çok $H$ olan bütün tam sayı katsayılı $P \neq 0$ polinomları için geçerli olan, bir $\Phi > 0$ fonksiyonuyla verilen $\lvert P(\xi)\rvert \geq \Phi(n, H)$ alt sınırına $\xi$'nin bir **aşkınlık ölçüsü** (measure of transcendence) denir. $n = 1$ için bu, bir irrasyonellik ölçüsü içerir. @eq:dliu-eta eşitsizliği $\xi = e$ için böyle bir fonksiyon verir: sonlu sayıdaki $P$'nin her birini $x$'in bir kuvvetine bölün, onun için asal sayıyı @eq:dliu-eta öncesindeki gibi seçin ve sınırların en küçüğünü alın. Mahler ayrıca $\pi$'nin yaklaşımı için açık sınırlar verdi [@mahler1953].
:::

::: check chk:dliu-classes
1. $\xi$, derecesi $2$ olan gerçek bir cebirsel sayı olsun. Onu hangi sınıf içerir ve $w_1(\xi)$ kaçtır?
2. $\pi$, derecesi $1$ olan bir polinom nedeniyle bir U-sayısı mıdır? @cor:dliu-pi-measure sonucunu kullanın.
3. $L + e$ cebirsel olabilir mi?
:::
