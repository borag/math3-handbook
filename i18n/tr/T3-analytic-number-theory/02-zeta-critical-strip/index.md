---
title: "Kritik şeritte Riemann zeta fonksiyonu"
source: content/T3-analytic-number-theory/02-zeta-critical-strip/index.md
source_hash: "535eaac7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$t = 1000$ olmak üzere bir $s = \sigma + it$ noktası alın. $\sigma = 2$ doğrusunda $\zeta(s)$'nin büyüklüğü $0.96$'dır, $\sigma = -1$ doğrusunda ise yaklaşık $1927$'dir. Birinci sayıyı bir seri, ikincisini fonksiyonel denklem verir. $0 \le \sigma \le 1$ için iki araç da cevabı vermez. Orada $\zeta(s)$ ne kadar büyüktür ve nerede $0$ olur (@fig:anzf-opening)?

::: figure fig:anzf-opening {fig=t3-anzf-opening width=0.95}
$0 \le t \le 40$ için $-1 \le \sigma \le 2$ şeridi üzerinde $\log|\zeta(\sigma + it)|$ yüksekliği; $t$ yatay eksendedir. Koyu kısımlar alçaktır. Kesik çizgiler $\sigma = 0$ ve $\sigma = 1$ doğrularıdır. $\sigma = \frac12$ doğrusu (noktalı) üzerindeki koyu noktalar altı sıfırdır, soldaki açık renkli leke ise $1$'deki kutuptur. Koyu köşe $-2$'deki sıfırın yakınındadır.
:::

Bölüm 7, $x$'e kadar olan asalların bir sayımını bu şeritteki sıfırlar üzerinden bir toplam olarak yazar. Böyle bir toplam için üç şey gerekir: $\zeta(s)$ için bir sınır, bütün sıfırları içeren bir formül ve bir hesaplama yolu. Bu bölüm bunları sağlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- pürüzsüz fonksiyonlar için Poisson formülünü ispatlamak ve yavaş bir toplamı hızlı bir toplama çevirmek için kullanmak;
- $\zeta(s)$'yi her $s \neq 1$ noktasında, hatası için ispatlanmış bir sınırla, sonlu bir toplam olarak hesaplamak;
- karmaşık $z$'lerde $\log \Gamma(z)$ için Stirling formülünü kullanmak ve fonksiyonel denklemdeki çarpanın büyüklüğünü bulmak;
- bir şeritteki holomorf bir fonksiyonu, iki kenardaki büyüklüğünden yola çıkarak sınırlamak;
- $\zeta'(s)/\zeta(s)$'yi sıfırlar üzerinden bir toplam olarak yazmak ve içindeki sabiti bulmak;
- $\sigma > \frac12$ için $|\zeta(\sigma + it)|^2$'nin ortalamasını bulmak;
- $\zeta$'nın şeritte $|t| \le 14$ olan bir sıfırı bulunmadığını ispatlamak ve ilk sıfırları işaret değişimleriyle bulmak.

## Ön koşullar

N5, Bölüm 12'deki gama ve zeta fonksiyonlarını, [[euler-product|Euler çarpımı]] ve fonksiyonel denklemle birlikte bilmeniz gerekir. Ayrıca [[order-of-entire-function|sonlu mertebeli]] [[entire-function|tam fonksiyonlar]] için Hadamard teoremini (N5, Bölüm 11), Cauchy kestirimlerini, maksimum ilkesini ve [[holomorphic-function|holomorf]] parametreli integralleri bilmeniz gerekir. N3'ten düzgün yakınsaklık (Bölüm 7) ve trigonometrik polinomların yoğunluğu (Bölüm 14) gerekir. N1'den $n!$ için Stirling formülü, bu kitabın Bölüm 1'inden ise kısmi toplama gerekir.

Bu bölümde $s = \sigma + it$'dir ve $\log$ doğal logaritmadır. $(-\infty, 0]$ içinde olmayan karmaşık bir $z$ için $\log z$, $|\arg z| < \pi$ olmak üzere esas değerdir. $e(x) = e^{2\pi i x}$ koyarız; $\{x\} = x - \lfloor x \rfloor$ kesir kısmıdır. $\gamma$ harfi Euler sabitidir ve $\zeta$'nın bir sıfırı $\rho = \beta_\rho + i\gamma_\rho$'dur. Bernoulli sayıları @prop:laur-bernoulli içindekilerdir, dolayısıyla $B_1 = -\frac12$, $B_2 = \frac16$ ve $B_4 = -\frac1{30}$'dur. Bir $O$'daki sabit bir parametreye bağlıysa parametre indis olarak yazılır veya metinde belirtilir.
