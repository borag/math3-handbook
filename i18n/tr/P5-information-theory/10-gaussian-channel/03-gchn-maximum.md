---
title: Entropisi en büyük olan normal dağılımdır
source: content/P5-information-theory/10-gaussian-channel/03-gchn-maximum.md
source_hash: "4d53445a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

8 harf üzerindeki bir dağılımın entropisi en çok $\log 8$'dir ve düzgün dağılım buna ulaşır. Bütün doğru üzerinde en büyük entropi yoktur: uzun bir aralık üzerindeki düzgün dağılımın $h$ değeri büyüktür. Bir şey değişkeni küçük tutuyorsa soru anlamlıdır. En doğal sınır, bir sinyal için olan sınırdır: $X^2$'nin ortalaması için bir sınır.

@fig:gchn-densities varyansı 1 olan üç yoğunluk gösteriyor. Entropileri 1.792, 1.943 ve 2.047'dir. Üçünün en büyüğü normal olanınkidir ve bu kısım, bu varyansa sahip hiçbir yoğunluğun entropisinin daha büyük olmadığını gösterir.

::: figure fig:gchn-densities {fig=p5-gchn-densities width=1.0 panels=3}
Ortalaması 0, varyansı 1 olan üç yoğunluk. Sol: düzgün, $h = \log \sqrt{12} = 1.792$. Orta: 0'ın iki yanında üstel yoğunluk, $h = \log(e \sqrt 2) = 1.943$. Sağ: normal, $h = 2.047$.
:::

## İki yoğunluk

Bölüm 2'de entropiler için bütün sınırları iki dağılımın karşılaştırılması verdi (@thm:mutu-nonnegative). Aynısı yoğunluklar için de işler. $f = 0$ olan her yerde $f \log g$'yi 0 olarak okuruz.

::: lemma lem:gchn-divergence (İki yoğunluğun ıraksaması) {lean="none: Mathlib has the divergence of two measures as InformationTheory.klDiv"}
$f$ ve $g$, $g(x) = 0$ olan her yerde $f(x) = 0$ olacak biçimde parçalı sürekli yoğunluklar olsun. $f \, |\log f|$ ve $f \, |\log g|$ fonksiyonlarının integralleri yakınsak olsun. O zaman
$$ D(f \,\Vert\, g) = \int f(x) \log \frac{f(x)}{g(x)} \, dx \ge 0 . $$ {#eq:gchn-divergence}
Eşitlik ancak ve ancak iki fonksiyonun da sürekli olduğu her $x$ için $f(x) = g(x)$ ise geçerlidir.
:::

::: proof
$w = g - f - f \ln g + f \ln f$ olsun. $f = 0$ olan yerde bu $g$'dir. $f > 0$ olan yerde $t = \frac{g(x)}{f(x)}$ alırız ve o zaman $w = f \cdot (t - 1 - \ln t) \ge 0$ olur. Demek ki her yerde $w \ge 0$'dır. $f$ ve $g$ yoğunluklarının integrali 1'dir. Buradan $w$'nin integrali $1 - 1 + D(f \,\Vert\, g) \ln 2$'dir ve bu en az 0'dır.

İkisinin de sürekli olduğu bütün yerlerde $f = g$ ise $D(f \,\Vert\, g) = 0$'dır. Tersine, $w$'nin integrali 0 olsun. İkisinin de sürekli olduğu bir $x$ noktası alın. $g(x) = 0$ ise $f(x) = 0$'dır. $g(x) > 0$ ise $w$, $x$'te süreklidir; $f(x) = 0$ durumunda da böyledir, çünkü $t \to 0$ için $t \ln t \to 0$'dır. İntegrali 0 olan, negatif olmayan bir fonksiyon sürekli olduğu her noktada 0'dır. Demek ki $w(x) = 0$'dır. O zaman $f(x) > 0$'dır, çünkü aksi durumda $w(x) = g(x) > 0$ olurdu. $t - 1 - \ln t = 0$ eşitliği de yalnızca $t = 1$ için geçerlidir.
:::

Sınırlı bir aralıkta yalnızca sonlu sayıda nokta dışarıda kalır. Demek ki eşitlik durumunda $f$ ve $g$ aynı dağılımın yoğunluklarıdır.

İki normal dağılım için integral çabuk bulunur. $s, t > 0$ olsun. $\mathcal{N}(\mu, s)$ altında $\log f$'nin ortalaması $-\frac12 \log(2 \pi e s)$, $x^2$'nin ortalaması $\mu^2 + s$'dir. Demek ki
$$ D\big( \mathcal{N}(\mu, s) \,\Vert\, \mathcal{N}(0, t) \big) = \frac12 \log \frac ts + \frac{\log e}2 \Big( \frac{\mu^2 + s}t - 1 \Big) . $$ {#eq:gchn-normal-divergence}
@sec:gchn-converse kısmındaki karşıt bu formüle dayanır.

## Teorem

::: theorem thm:gchn-gaussian-maximum (Entropisi en büyük olan normal dağılımdır) {lean="none: a new tie, not in Mathlib"}
$\sigma > 0$ olsun ve $X$'in parçalı sürekli bir yoğunluğu, bir $h(X)$ entropisi olsun ve $\mathbb{E} X^2 \le \sigma^2$ olsun. O zaman
$$ h(X) \le \frac12 \log (2 \pi e \sigma^2) , $$ {#eq:gchn-maximum}
ve eşitlik ancak ve ancak $X$'in dağılımı $\mathcal{N}(0, \sigma^2)$ ise geçerlidir.
:::

::: proof
$f$, $X$'in yoğunluğu, $g$ de $\mathcal{N}(0, \sigma^2)$'nin yoğunluğu olsun. $-\log g(x) = \frac12 \log(2 \pi \sigma^2) + \frac{x^2}{2 \sigma^2} \log e$ fonksiyonu 2. dereceden bir polinomdur. Demek ki $f$ altındaki ortalaması yalnızca ikinci momenti gerektirir:
$$ - \int f(x) \log g(x) \, dx = \frac12 \log(2 \pi \sigma^2) + \frac{\mathbb{E} X^2}{2 \sigma^2} \log e \le \frac12 \log(2 \pi e \sigma^2) . $$
@lem:gchn-divergence gereğince sol taraf $h(X) + D(f \,\Vert\, g) \ge h(X)$'tir. Eşitlik $D(f \,\Vert\, g) = 0$ olmasını zorunlu kılar, demek ki $X$'in dağılımı $\mathcal{N}(0, \sigma^2)$'dir. Karşıtı @eq:gchn-normal-entropy eşitliğidir.
:::

$\sigma = 0$ için söylenecek bir şey yoktur, çünkü o zaman 1 olasılıkla $X = 0$'dır ve $X$'in yoğunluğu yoktur. Uysal bir yoğunluk için $h(X)$ her zaman vardır. Yalnızca varyans biliniyorsa teoremi $X - \mathbb{E} X$'e uygularız. @prop:gchn-scaling gereğince bunun entropisi aynıdır, demek ki $h(X) \le \frac12 \log(2 \pi e \operatorname{Var} X)$ olur.

@fig:gchn-maximum düzgün yoğunluk için ispatı gösteriyor. $-\log g$ eğrisi bir paraboldür. İkinci momentleri aynı olan iki yoğunluk altında bu eğrinin ortalaması aynıdır.

::: figure fig:gchn-maximum {fig=p5-gchn-maximum width=1.0 panels=2}
Sol: $[-\sqrt 3, \sqrt 3]$ üzerindeki düzgün $f$ yoğunluğu ve normal $g$ yoğunluğu. İkisinin de ikinci momenti 1'dir. Sağ: $-\log f$ ve $-\log g$ parabolü. $f$ altında $-\log f$'nin ortalaması 1.792, parabolün ortalaması 2.047'dir. $g$ altında parabolün ortalaması yine 2.047'dir ve bu, normal dağılımın $h$ değeridir.
:::

Yöntem teoremden daha geneldir. $\log g$'nin, ortalamaları verilen fonksiyonların bir birleşimi olduğu bir $g$ yoğunluğu arayın. O zaman $-\int f \log g$ bütün $f$ adayları için aynı sayıdır ve $g$ kazanır. Yalnızca bir aralık verilmişse $\log g$ sabittir ve $g$ düzgündür. $X \ge 0$ ise ve $m$ ortalaması verilmişse $\log g$ birinci dereceden bir polinomdur ve $g$, ortalaması $m$ olan üstel yoğunluktur. Demek ki en büyük entropi $\log(em)$'dir. @exr:gchn-interval ve @exr:gchn-exponential sizden bu ispatları ister.

::: example ex:gchn-waiting (Bekleme süreleri)
Bir otobüs şirketi yalnızca ortalama bekleme süresinin 5 dakika olduğunu söylüyor. $[0, \infty)$ üzerindeki bu ortalamaya sahip bütün dağılımlar arasında entropisi en büyük olan üstel dağılımdır: $\log(5e) = 3.765$. $[0, 10]$ üzerindeki düzgün dağılımın entropisi $\log 10 = 3.322$'dir. Şirket ayrıca kimsenin 10 dakikadan uzun beklemediğini de söylerse entropisi en büyük olan düzgün dağılımdır ve en büyük değer 3.322'dir.
:::

::: pitfall pit:gchn-maximum (Teoremin söylemediği)
Teorem, ikinci momenti sınırlı olan yoğunlukları karşılaştırır. Entropisi büyük olan her değişkenin normal göründüğünü söylemez. $[0, 100]$ üzerindeki düzgün dağılımın entropisi 6.644'tür, $\mathcal{N}(0, 1)$'inkinden fazladır, ama ikinci momenti 3333'tür.
:::

::: check chk:gchn-maximum
1. Bir gerilimin ortalaması 0, varyansı $\frac14$'tür. Olası en büyük $h(X)$ nedir?
2. $D(\mathcal{N}(1, 1) \,\Vert\, \mathcal{N}(0, 1))$'i hesaplayın.
3. İspat neden $X$'in ikinci momentini gerektirir, ama ortalamasını gerektirmez?
4. $\mathbb{E} |X| = 1$ olan bütün yoğunluklar arasında en büyük bir $h(X)$ var mıdır? Hangi yoğunluğu denerdiniz?
:::
