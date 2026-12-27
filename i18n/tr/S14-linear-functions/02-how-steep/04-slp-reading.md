---
title: Eğimleri okumak ve kullanmak
source: content/S14-linear-functions/02-how-steep/04-slp-reading.md
source_hash: "5eeecacf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bisikletli, tepelerin arasından geçen düz bir yolda gidiyor. Yol haritasında yolun her bölümünde bir levha eğimi gösteriyor: ilk tırmanışta $\tfrac{1}{10}$, düz bir bölümde 0, hafif bir inişte $-\tfrac{1}{20}$. Bisikletlinin bir resme ihtiyacı yok. Sayılardan hangi bölümlerin yukarı, hangilerinin aşağı gittiğini ve hangilerinin en zor olduğunu bilir. Bu kısımda bir eğimi aynı biçimde okumayı, onunla doğrular çizmeyi ve değişim oranlarını anlatmayı öğreneceğiz.

## Dört çeşit doğru

@fig:slp-four-kinds dört çeşit doğruyu gösteriyor. Bir doğru sağa doğru yukarı gidebilir, sağa doğru aşağı gidebilir, yatay olabilir ya da düşey olabilir.

::: figure fig:slp-four-kinds {fig=s14-slp-four-kinds width=0.95}
Dört doğru. Soldan sağa: eğimi 2 olan doğru sağa doğru yukarı gider; eğimi $-\tfrac{1}{2}$ olan doğru sağa doğru aşağı gider; eğimi 0 olan doğru yataydır; düşey bir doğrunun eğimi tanımsızdır.
:::

::: proposition prop:slp-sign (Eğimin işareti)
$L$, eğimi $m$ olan bir doğru olsun. $m > 0$ ise $L$ soldan sağa doğru yukarı gider. $m < 0$ ise $L$ soldan sağa doğru aşağı gider. $m = 0$ ise $L$ yataydır.
:::

::: proof
$L$ doğrusunun, $Q$ noktası $P$ noktasının sağında olacak biçimde iki noktasını, $P$ ve $Q$'yu alın. O zaman $P$'den $Q$'ya yatay değişim pozitiftir. Eğimin tanımına göre düşey değişim, eğim çarpı yatay değişimdir. Pozitif bir sayı ile pozitif bir yatay değişimin çarpımı pozitiftir, bu yüzden $m > 0$ için düşey değişim pozitiftir ve $Q$, $P$'den daha yüksektedir. $m < 0$ için düşey değişim negatiftir ve $Q$, $P$'den daha alçaktadır. $m = 0$ için düşey değişim 0'dır ve $Q$, $P$ ile aynı yüksekliktedir. @thm:slp-same gereği bu, $L$ doğrusunun her nokta çifti için geçerlidir.
:::

Bu, Bölüm 1'de yalnızca resimlerde gördüğümüz kuralı ispatlar: $y = mx + b$ grafiği, $m > 0$ olduğunda yukarı, $m < 0$ olduğunda aşağı gider.

Düşey doğru özel bir durumdur. Bütün noktalarının ilk koordinatı aynıdır, örneğin $x = 3$. Bu bir doğrusal fonksiyonun grafiği değildir, çünkü 3 girdisinin birçok çıktısı vardır. Üzerindeki her yatay değişim 0'dır, bu yüzden eğimi tanımsızdır. $y = 3$ yatay doğrusu ise $m = 0$ ve $b = 3$ olan doğrusal fonksiyonun grafiğidir ve eğimi 0'dır.

## Daha dik ve daha az dik

@fig:slp-steeper orijinden geçen, eğimleri farklı doğruları gösteriyor.

::: figure fig:slp-steeper {fig=s14-slp-steeper width=0.6}
$y = \tfrac{1}{3}x$, $y = x$ ve $y = 3x$ doğruları kesiksiz çizgiyle, $y = -x$ doğrusu kesikli çizgiyle gösterilmiştir. Eğim ne kadar büyükse tırmanış o kadar diktir. $y = x$ ve $y = -x$ doğruları, zıt yönlerde olmak üzere, aynı derecede diktir.
:::

::: proposition prop:slp-steeper (Eğimi büyük olan doğru daha hızlı yükselir)
$0 < m_1 < m_2$ olsun. Orijinin sağında $y = m_2 x$ doğrusu, $y = m_1 x$ doğrusunun yukarısındadır.
:::

::: proof
$x > 0$ olan herhangi bir girdiyi alın. Çıktılar $m_1 x$ ve $m_2 x$'tir. Aralarındaki fark $m_2 x - m_1 x = (m_2 - m_1) \times x$ olur. İki çarpan da pozitiftir, bu yüzden fark pozitiftir ve $m_2 x > m_1 x$ olur. Yani orijinin sağındaki her noktada ikinci doğru daha yüksektir.
:::

Negatif eğimlerde mutlak değerleri karşılaştırırız, yani sayıların işaretlerine bakmayız. Eğimi $-3$ olan doğru, yatayda her birim için 3 birim alçalır, eğimi $-1$ olan doğru ise 1 birim alçalır. Dolayısıyla $-3$ daha küçük sayı olsa da eğimi $-3$ olan doğru daha diktir. S10'daki [[absolute-value-as-distance|mutlak değer]] dikliği ölçer: $|-3| = 3$, $|-1| = 1$'den büyüktür. İşaret yönü, mutlak değer ise dikliği söyler.

Eğimin 1 olması, yatayda her birim için 1 birim yükselmek demektir. Birimleri eşit bir ızgarada böyle bir doğru iki eksenle eşit açılar yapar. 0 ile 1 arasındaki eğimler bu doğrudan daha az diktir, 1'den büyük eğimler ise daha diktir. İki eksendeki birimler farklı olduğunda resim değişir ama sayılar değişmez. Bu, resme değil eğime güvenmek için bir neden daha.

## Bir noktadan ve bir eğimden doğru çizmek

Bir doğrunun bir noktasını ve eğimini bildiğimizde, formül kullanmadan doğruyu çizebiliriz. Eğim, noktadan ikinci bir noktaya nasıl gideceğimizi söyler.

::: example ex:slp-draw (Bir noktadan ve bir eğimden doğru çizmek)
@fig:slp-draw içindeki gibi, $(-3, 4)$ noktasından geçen ve eğimi $-\tfrac{2}{3}$ olan doğruyu çizin.

Adım 1. Eğimi tam sayılarla bir düşey değişim bölü yatay değişim olarak yazın: $-\tfrac{2}{3} = \tfrac{-2}{3}$. Yani 3 birimlik yatay değişime $-2$ birimlik düşey değişim karşılık gelir.

Adım 2. $(-3, 4)$ noktasından başlayın. 3 birim sağa, 2 birim aşağı gidin. $(0, 2)$ noktasına varırsınız.

Adım 3. Aynı hareketi $(0, 2)$ noktasından yineleyin: $(3, 0)$ noktasına, sonra $(6, -2)$ noktasına varırsınız.

Adım 4. Noktalardan geçen doğruyu çizin. Kontrol etmek için $(-3, 4)$ noktasından $(6, -2)$ noktasına eğimi bulun: $\frac{(-2) - 4}{6 - (-3)} = \frac{-6}{9} = -\tfrac{2}{3}$.
:::

::: figure fig:slp-draw {fig=s14-slp-draw width=0.6}
$(-3, 4)$ noktasından geçen ve eğimi $-\tfrac{2}{3}$ olan doğru. Her seferinde 3 birim sağa, 2 birim aşağı gidilir ve doğrunun sonraki noktasına varılır.
:::

$-\tfrac{2}{3} = \tfrac{2}{-3}$ de yazabilir, 3 birim sola ve 2 birim yukarı gidebilirdik. $(-3, 4)$ noktasından böyle gidince $(-6, 6)$ noktasına varılır. Bu, aynı doğrunun başka bir noktasıdır.

## Değişim oranı olarak eğim

Eksenlerde birimli nicelikler varsa eğim, birimi olan bir [[rate|değişim oranıdır]]. Düşey değişimin birimi çıktının birimidir, yatay değişimin birimi girdinin birimidir. Böylece eğimin birimi “her girdi birimi için çıktı birimi”dir.

::: example ex:slp-rates (Birimli eğimler)
1. Bir bisikletli sabit hızla gidiyor. 2 saat sonra 30 km, 5 saat sonra 75 km yol almış. Yolun zamana göre grafiğinde eğim $\frac{75 - 30}{5 - 2} = \frac{45}{3} = 15$'tir. Birimi, her saat için km'dir. Eğim onun hızıdır: 15 km/sa.
2. Bölüm 1'deki mumun $t$ saat sonra cm cinsinden boyu $y = 20 - 2t$'dir. Eğim, her saat için $-2$ cm'dir. Eksi işareti boyun azaldığını söyler.
3. Bölüm 1'deki bisiklet kiralamanın ücreti $c = 4h + 6$'dır. Eğim, saatte 4 liradır. Bu, bir saat daha kiralamanın ücretidir.
:::

Yani yolun zamana göre grafiği ne kadar dikse hareket o kadar hızlıdır. Böyle bir grafiğin yatay bir bölümü, cismin hareket etmediği anlamına gelir. Bir yol grafiği düşey olamaz, çünkü bir cisim aynı anda iki uzaklıkta bulunamaz.

::: pitfall pit:slp-zero-none (Sıfır eğim ve tanımsız eğim)
Leo, $x = 2$ düşey doğrusunun eğiminin 0 olduğunu söylüyor, çünkü “yatayda ilerlemiyor”. İki özel durumu karıştırdı. Yatay bir doğruda düşey değişim 0'dır ve eğim $\tfrac{0}{\text{yatay değişim}} = 0$ olur. Düşey bir doğruda yatay değişim 0'dır ve $\tfrac{\text{düşey değişim}}{0}$ bir sayı değildir. Eğimi 0 olan yatay bir yolda yürümek kolaydır. Düşey bir duvarda yürünemez ve onun eğimi tanımsızdır.
:::

::: check chk:slp-reading
1. Çizim yapmadan, her doğrunun yukarı mı gittiğini, aşağı mı gittiğini, yatay mı yoksa düşey mi olduğunu söyleyin: $y = 7 - 3x$, $y = \tfrac{1}{4}x - 2$, $y = -5$, $x = -5$.
2. $y = 2x$, $y = -4x$, $y = \tfrac{1}{2}x$ ve $y = -x$ doğrularını en az dikten en dike doğru sıralayın.
3. $(1, -2)$ noktasından geçen ve eğimi $\tfrac{3}{2}$ olan doğruyu çizin. Üzerinde iki nokta daha verin.
4. Bir depoda 500 litre su var. Su sabit bir hızla akıp gidiyor ve 10 dakika sonra depoda 380 litre su kalıyor. Suyun zamana göre grafiğinin eğimini birimiyle bulun.
:::
