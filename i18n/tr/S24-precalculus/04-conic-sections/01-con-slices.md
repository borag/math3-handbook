---
title: "Koniyi dilimlemek"
source: content/S24-precalculus/04-conic-sections/01-con-slices.md
source_hash: "30381be1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$V$ noktasında kesişen iki doğru alın ve birini ötekinin etrafında döndürün. Dönen doğru, $V$ noktasında birleşen iki yarısı olan bir yüzey çizer. Bu, uçlarından birleşmiş iki dondurma külahına benzer. Bu yüzeye çift koni diyoruz. Sabit doğru koninin eksenidir, $V$ onun tepe noktasıdır ve dönen doğrunun her konumu koninin bir ana doğrusudur. Bir ana doğru ile eksen arasındaki $\alpha$ açısı koninin yarı açısıdır. Bu kısımda eksen dik durur ve $0^\circ < \alpha < 90^\circ$ olur.

::: definition def:con-conic (Konik kesit)
Tepe noktasından geçmeyen bir düzlemin bir çift koniyi kestiği eğriye **konik kesit** ya da kısaca **konik** denir.
:::

Tepe noktasından geçen kesit birkaç dejenere eğri verir. Bunlarla kısmın sonunda karşılaşacağız. Diğerlerinin hepsi koniktir ve açılış sorusu hangi konikler olduğunu sorar.

## Düzlemin eğimi

Resmi, koniye yandan, eksene dik bir yönden bakacak biçimde çevirin. Koni bir X olur: $V$ noktasında kesişen iki ana doğru. Yandan görülen bir düzlem de bir doğru olur. @fig:con-opening bu biçimde çizilmişti. Düzlemin yatayla yaptığı açıyı $\theta$ ile gösterin, $0^\circ \le \theta < 90^\circ$. Tepe noktasından geçmeyen düşey bir düzlemin kesiti de hiperboldür. Resimdeki ana doğrular yatayla $90^\circ - \alpha$ açısı yapar.

Üç durum hemen göze çarpar. $\theta < 90^\circ - \alpha$ ise düzlem ana doğrulardan daha yatıktır ve her birini koninin üst yarısında keser: kesit kapalı bir eğridir. $\theta = 90^\circ - \alpha$ ise düzlem bir ana doğruya paraleldir ve onu hiç kesmez, bu yüzden kesit yalnız bir yönde sonsuza gider. $\theta > 90^\circ - \alpha$ ise düzlem ana doğrulardan daha diktir ve koninin iki yarısını da keser, bu yüzden kesit iki parçalıdır. Bu eğrilerin ne olduğunu görmek için denklemlerine ihtiyacımız var.

## Bir kesitin denklemi

Düzlem, eksenin $V$'nin $d > 0$ kadar yukarısındaki $D$ noktasından geçsin. Düzlemde $D$'yi orijin alın. $u$ ekseni düzlemin eğimi boyunca yukarı, $v$ ekseni ise onu enine, yatay ve $u$ eksenine dik olarak kesen doğru olsun. Düzlemin $(u, v)$ koordinatlı bir $P$ noktasının $V$'den yüksekliği o zaman şudur:
$$ z = d + u \sin\theta $$
Bu noktanın koninin ekseninden uzaklığı, dik kenarları yandan görünüşte $u \cos\theta$ ve enine $v$ olan bir dik üçgenin hipotenüsüdür. Bu uzaklığın karesi bu yüzden $u^2 \cos^2\theta + v^2$ olur.

$z$ yüksekliğindeki bir nokta, ancak ve ancak eksenden uzaklığı $k|z|$ ise koni üzerindedir. Burada $k = \tan\alpha$'dır. Yarı açının tanımı budur: bir ana doğru her birim yükselişte eksenden $\tan\alpha$ kadar uzaklaşır. Kare almak mutlak değeri kaldırır. Böylece $P$ noktası ancak ve ancak şu eşitlik sağlanırsa koni üzerindedir:
$$ u^2 \cos^2\theta + v^2 = k^2 (d + u \sin\theta)^2. $$

::: proposition prop:con-cut (Bir kesitin denklemi)
Kesen düzlemin $(u, v)$ koordinatlarında koniğin denklemi şudur:
$$ v^2 = A u^2 + B u + C, \qquad A = k^2 \sin^2\theta - \cos^2\theta, \quad B = 2k^2 d \sin\theta, \quad C = k^2 d^2. $$
$A$ sayısı $\theta < 90^\circ - \alpha$ iken negatif, $\theta = 90^\circ - \alpha$ iken sıfır, $\theta > 90^\circ - \alpha$ iken pozitiftir.
:::

::: proof
$(d + u \sin\theta)^2 = d^2 + 2du\sin\theta + u^2 \sin^2\theta$ açılımını yapın ve $u^2\cos^2\theta$ terimini sağa taşıyın: denklem bulunur. $A$'nın işareti için, $\theta$ ve $90^\circ - \alpha$ değerlerinin ikisinin de $0^\circ$ ile $90^\circ$ arasında olduğunu, bu aralıkta tanjantın arttığını not edin. $\theta < 90^\circ$ ise $\cos\theta > 0$ olur ve şu eşitlik geçerlidir:
$$ A = \cos^2\theta \left(k^2 \tan^2\theta - 1\right). $$
$k \tan\theta > 0$ olduğundan $A$, $k\tan\theta - 1$ ifadesinin, yani $\tan\theta - \tan(90^\circ - \alpha)$ ifadesinin işaretini taşır. Çünkü $\tan(90^\circ - \alpha) = \frac{1}{\tan\alpha} = \frac{1}{k}$'dır. $\theta = 90^\circ$ ise $A = k^2 > 0$ olur ve $90^\circ > 90^\circ - \alpha$'dır.
:::

$\theta = 0$ için düzlem yataydır, $A = -1$, $B = 0$ olur ve denklem $u^2 + v^2 = k^2 d^2$ olur. Bu, olması gerektiği gibi, $D$ merkezli ve $kd$ yarıçaplı bir çemberdir. Diğer eğimler için $u$ cinsinden tam kareye tamamlarız. @fig:con-curves, @fig:con-opening içindeki dört kesiti kendi düzlemlerinde çizilmiş olarak gösteriyor.

::: figure fig:con-curves {fig=s24-con-curves width=0.95}
@fig:con-opening içindeki dört kesit, kesen düzlemin koordinatlarında, $30^\circ$ yarı açısı ve $d = 1$ için. (a) $\theta = 0^\circ$: $u^2 + v^2 = \frac{1}{3}$ çemberi. (b) $\theta = 40^\circ$: eğim boyunca daha uzun, kapalı bir eğri. (c) $\theta = 60^\circ$: $A$ katsayısı 0'dır ve eğri bir paraboldür. (d) $\theta = 80^\circ$: koninin her yarısından birer tane olmak üzere iki kol.
:::

::: example ex:con-three-cuts (Bir koninin üç kesiti)
$\alpha = 30^\circ$ olsun, yani $k^2 = \frac{1}{3}$, ve $d = 1$ olsun.

$\theta = 60^\circ$ için $A = \frac{1}{3}\cdot\frac{3}{4} - \frac{1}{4} = 0$ ve $B = \frac{2}{3}\cdot\frac{\sqrt{3}}{2} = \frac{1}{\sqrt{3}}$ buluruz. Denklem $v^2 = \frac{u}{\sqrt{3}} + \frac{1}{3}$, yani $u = \sqrt{3}\,v^2 - \frac{1}{\sqrt{3}}$ olur. Bu, pozitif $u$ yönüne açılan ve tepe noktası $u = -\frac{1}{\sqrt{3}} \approx -0.58$ olan bir paraboldür. S15'teki $y = ax^2$ denkleminin eksenleri değiştirilmiş ve ötelenmiş hâlidir.

$\theta = 40^\circ$ için $A \approx -0.449$ buluruz, bu negatif bir sayıdır. Tam kareye tamamlayınca $v^2 + 0.449\,(u - 0.477)^2 \approx 0.436$ olur. İki karenin her biri en çok 0.436'dır, bu yüzden eğri kapalı ve sınırlıdır: $u$ yaklaşık $-0.51$ ile $1.46$ arasında, $v$ yaklaşık $-0.66$ ile $0.66$ arasında değişir.

$\theta = 80^\circ$ için $A \approx 0.293$ buluruz ve tam kareye tamamlayınca $0.293\,(u + 1.120)^2 - v^2 \approx 0.034$ olur. Şimdi $(u + 1.120)^2$ en az yaklaşık $0.117$ olmalıdır, bu yüzden $u$ en az $-0.78$ ya da en çok $-1.46$ olur: aralarında boşluk olan iki kol.
:::

@ex:con-three-cuts örneğindeki üç denklem bütün bölüm için örnektir. Pozitif bir sayıya eşit iki karenin toplamı, $p(u - u_0)^2 + v^2 = r$, kapalı bir eğri verir. İki karenin farkı, $p(u - u_0)^2 - v^2 = r$, iki kol verir. Doğrusal bir ifadeye eşit tek bir kare ise bir parabol verir. Sonraki üç kısım ilk iki eğriyi, elipsi ve hiperbolü adlandırır ve onlara koniden söz etmeyen tanımlar verir.

::: pitfall pit:con-circle-only (Her kapalı kesit bir çember değildir)
Eğik bir düzlemin bir koniden kestiği eğri, her yatay kesit çember olsa da çember değildir. @ex:con-three-cuts örneğinde $\theta = 40^\circ$ için kesit yaklaşık $1.97$ uzunluğunda ve $1.32$ genişliğindedir. Kesitin ortasındaki merkezi $u_0 \approx 0.477$ noktasındadır ve düzlemin koni eksenini kestiği $D$ noktası değildir.
:::

## Tepe noktasından geçen kesitler

Düzlem $V$'den geçerse $d = 0$ olur ve denklem $v^2 = A u^2$ olur.

::: proposition prop:con-degenerate (Tepe noktasından geçen kesitler)
Tepe noktasından geçen bir düzlem çift koniyi $\theta < 90^\circ - \alpha$ ise tek bir noktada, $\theta = 90^\circ - \alpha$ ise bir doğruda, $\theta > 90^\circ - \alpha$ ise $V$'de kesişen iki doğruda keser.
:::

::: proof
$A < 0$ ise $v^2 = Au^2$ eşitliği $v^2 \le 0$ ve $Au^2 \ge 0$ olmasını gerektirir, bu yüzden $u = v = 0$ olur. $A = 0$ ise $v = 0$ olur, yani $u$ ekseni. $A > 0$ ise $v = \pm\sqrt{A}\,u$ olur: düzlemin orijininden, yani $V$'den geçen iki doğru.
:::

@fig:con-degenerate üç durumu gösteriyor. Bunlar, düzlem tepe noktasına kayarken dört koniğin limitleridir. Çember ve elips bir noktaya büzülür, parabol bir doğruya kapanır, hiperbol bir çift doğruya düzleşir. Bu limitlere dejenere konikler diyoruz. @sec:con-general kısmında yeniden karşımıza çıkarlar: orada konik gibi görünen bir denklemin bunlardan biri olduğu anlaşılır.

::: figure fig:con-degenerate {fig=s24-con-degenerate width=0.85}
Tepe noktasından geçen düzlemler. (a) Yatık bir düzlem koniyle yalnızca $V$'de kesişir. (b) Bir ana doğru boyunca uzanan düzlem koniye o doğru boyunca dokunur. (c) Daha dik bir düzlem iki yarıyı da $V$'den geçen iki doğruda keser.
:::

::: check chk:con-slices
1. Bir çift koninin yarı açısı $45^\circ$'dir. Hangi $\theta$ eğimleri için kesit elips, parabol, hiperbol olur?
2. $\alpha = 45^\circ$, $d = 2$ ve $\theta = 30^\circ$ olsun. Kesitin denklemini bulun ve eğrinin türüne karar verin.
3. Bir koninin yatay kesiti neden çemberdir? Denklemden ve resimden cevap verin.
4. Tepe noktasından geçen bir düzlem için $\theta = 70^\circ$ ve $\alpha = 30^\circ$'dir. Kesit nedir?
:::
