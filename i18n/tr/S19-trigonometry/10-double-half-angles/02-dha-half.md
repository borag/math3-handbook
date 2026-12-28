---
title: Kareler ve yarım açılar
source: content/S19-trigonometry/10-double-half-angles/02-dha-half.md
source_hash: "0fb16a11"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\cos 2a = 2\cos^2 a - 1$ formülü, $\cos a$ değerinden $\cos 2a$ değerini verir. Tersinden okunursa $\cos 2a$ değerinden $\cos^2 a$ değerini verir. Bu, bir kareyi birinci kuvvete çevirir ve bir açının yarısının kosinüsünü verir.

## Kuvvet indirgeme

::: proposition prop:dha-power (Sinüsün ve kosinüsün kareleri)
Her $a$ açısı için şu eşitlikler geçerlidir:
$$ \cos^2 a = \frac{1 + \cos 2a}{2} , \qquad \sin^2 a = \frac{1 - \cos 2a}{2} . $$ {#eq:dha-power}
:::

::: proof
$\cos 2a = 2\cos^2 a - 1$ eşitliğini $\cos^2 a$ için çözün ve $\cos 2a = 1 - 2\sin^2 a$ eşitliğini $\sin^2 a$ için çözün.
:::

Bir sinüsün ya da kosinüsün karesini, iki katı açının kosinüsüyle değiştirmeye **kuvvet indirgeme** denir. Bu, $\cos^2 x$ ve $\sin^2 x$ grafiklerini çizmeyi kolaylaştırır. @eq:dha-power uyarınca $\cos^2 x$, $\cos 2x$ dalgasının yarı yüksekliğe indirilmiş ve $\frac12$ kadar yukarı ötelenmiş hâlidir. Yani 0 ile 1 arasında, periyodu $\pi$ olan bir dalgadır. @fig:dha-squares içindeki resim bunu gösterir.

::: figure fig:dha-squares {fig=s19-dha-squares width=1}
$y = \cos^2 x$ ve $y = \sin^2 x$ grafikleri. İkisi de kesikli $y = \frac12$ doğrusu çevresinde periyodu $\pi$ olan dalgalardır. Toplamları her $x$ için 1'dir.
:::

::: example ex:dha-fourth (Dördüncü kuvvetlerin toplamı)
$\sin^4 x + \cos^4 x$ ifadesinin en büyük ve en küçük değerini bulun.

Toplamın karesi $\left(\sin^2 x + \cos^2 x\right)^2 = \sin^4 x + \cos^4 x + 2\sin^2 x \cos^2 x$ verir. Sol taraf 1'dir ve $2\sin^2 x \cos^2 x = \frac12 \sin^2 2x$ eşitliği geçerlidir. $a = 2x$ için @eq:dha-power uyarınca şunu buluruz:
$$ \sin^4 x + \cos^4 x = 1 - \frac12 \sin^2 2x = 1 - \frac{1 - \cos 4x}{4} = \frac{3 + \cos 4x}{4} . $$
$\cos 4x$ değeri $-1$ ile 1 arasında değişir. Bu yüzden ifade $\frac12$ ile 1 arasında değişir. $x = 0$ için 1, $x = \frac{\pi}{4}$ için $\frac12$ olur.
:::

## Yarım açılar

Şimdi @eq:dha-power içinde $a = \frac{x}{2}$ alın. O zaman $\cos^2 \frac{x}{2} = \frac{1 + \cos x}{2}$ olur. $\cos\frac{x}{2}$ değerini bulmak için karekök alırız ve işaretini seçmemiz gerekir.

::: theorem thm:dha-half (Yarım açı formülleri)
Her $x$ açısı için şu eşitlikler geçerlidir:
$$ \cos\frac{x}{2} = \pm\sqrt{\frac{1 + \cos x}{2}} , \qquad \sin\frac{x}{2} = \pm\sqrt{\frac{1 - \cos x}{2}} . $$ {#eq:dha-half}
İşaret, $\cos\frac{x}{2}$ ya da $\sin\frac{x}{2}$ değerinin işaretidir. $\frac{x}{2}$ açısının çemberin hangi bölgesinde olduğuna bağlıdır.
:::

::: proof
$a = \frac{x}{2}$ için @eq:dha-power uyarınca iki tarafın kareleri eşittir. Kareleri eşit iki sayı ya eşittir ya da ters işaretlidir.
:::

Bunlar **yarım açı formülleri**dir. Kosinüsünü bildiğimiz her açının yarısı için tam değerler verirler.

::: example ex:dha-15 ($15^\circ$ açısının kosinüsü yeniden)
$15^\circ$ açısı $30^\circ$ açısının yarısıdır ve dar açıdır, bu yüzden kosinüsü pozitiftir:
$$ \cos 15^\circ = \sqrt{\frac{1 + \frac{\sqrt3}{2}}{2}} = \sqrt{\frac{2 + \sqrt3}{4}} = \frac{\sqrt{2 + \sqrt3}}{2} . $$
Bölüm 2 (@prop:spa-fifteen) ve Bölüm 9 (@ex:afm-cos-15) $\cos 15^\circ = \frac{\sqrt6 + \sqrt2}{4}$ bulmuştu. İki sayı eşittir: $\frac{\sqrt6 + \sqrt2}{4}$ sayısının karesi $\frac{6 + 2\sqrt{12} + 2}{16} = \frac{2 + \sqrt3}{4}$ eder ve iki sayı da pozitiftir.
:::

::: example ex:dha-sign (İşareti seçmek)
$\pi < x < \frac{3\pi}{2}$ olmak üzere $\cos x = -\frac{7}{25}$ olsun. $\sin\frac{x}{2}$ ve $\cos\frac{x}{2}$ değerlerini bulun.

Sınırları 2'ye bölün: $\frac{\pi}{2} < \frac{x}{2} < \frac{3\pi}{4}$. Yani $\frac{x}{2}$ ikinci bölgede olur ve orada sinüs pozitif, kosinüs negatiftir:
$$ \sin\frac{x}{2} = \sqrt{\frac{1 + \frac{7}{25}}{2}} = \sqrt{\frac{16}{25}} = \frac45 , \qquad \cos\frac{x}{2} = -\sqrt{\frac{1 - \frac{7}{25}}{2}} = -\sqrt{\frac{9}{25}} = -\frac35 . $$
Kontrol edin: $2\cos^2\frac{x}{2} - 1 = \frac{18}{25} - 1 = -\frac{7}{25}$.
:::

::: pitfall pit:dha-half-sign (Yarım açının işareti)
$\cos x$ değeri, $\cos\frac{x}{2}$ değerinin işaretini belirlemez. $x = 60^\circ$ için de $x = 300^\circ$ için de $\cos x = \frac12$ olur. Ama $\cos 30^\circ = \frac{\sqrt3}{2}$, $\cos 150^\circ = -\frac{\sqrt3}{2}$ olur. Yalnızca kosinüsünü değil, $x$ açısının nerede olduğunu da bilmeniz gerekir.
:::

## Yarım açının tanjantı

Bir açının yarısının tanjantı için, karekök içermeyen ve işaret seçmeyi gerektirmeyen bir formül vardır.

::: proposition prop:dha-tan-half (Yarım açının tanjantı)
$\cos\frac{x}{2} \ne 0$ ise şu eşitlik geçerlidir:
$$ \tan\frac{x}{2} = \frac{\sin x}{1 + \cos x} . $$ {#eq:dha-tan-half}
Ayrıca $\sin x \ne 0$ ise $\tan\frac{x}{2} = \frac{1 - \cos x}{\sin x}$ olur.
:::

::: proof
$b = \frac{x}{2}$ yazın. @eq:dha-double uyarınca $\sin x = 2\sin b \cos b$, $1 + \cos x = 2\cos^2 b$ ve $1 - \cos x = 2\sin^2 b$ olur. Bu yüzden şunları buluruz:
$$ \frac{\sin x}{1 + \cos x} = \frac{2\sin b \cos b}{2\cos^2 b} = \frac{\sin b}{\cos b} = \tan b , \qquad \frac{1 - \cos x}{\sin x} = \frac{2\sin^2 b}{2\sin b \cos b} = \tan b . $$
İlk kesirde $\cos b \ne 0$ olur. İkinci kesirde ise $\sin x \ne 0$ olduğu için ayrıca $\sin b \ne 0$ olur.
:::

@fig:dha-half içindeki resim, ilk formülü $0 < x < \pi$ için birim çemberde gösterir. $P$, $x$ açısının noktası olsun ve $A = (-1, 0)$ alın. $OA = OP = 1$ olduğundan $AOP$ üçgeni ikizkenardır. $O$ köşesindeki $x$ açısı bu üçgenin bir dış açısıdır, bu yüzden $A$ ve $P$ köşelerindeki iki eşit açının toplamıdır. Böylece $AP$ doğru parçası, $x$ ekseniyle $\frac{x}{2}$ açısı yapar. Eğimi, $\sin x$ yüksekliğinin $1 + \cos x$ yatay uzunluğuna oranıdır. Bu, Bölüm 2'deki @lem:spa-half lemmasının çizimidir. Şimdi birim çembere yerleştirildiği için $90^\circ$ açısından büyük açılar için de işe yarar.

::: figure fig:dha-half {fig=s19-dha-half width=0.7}
$x$ açısının $P$ noktası ve $A = (-1, 0)$ noktası. $AP$ doğru parçası $x$ ekseniyle $\frac{x}{2}$ açısı yapar. $AHP$ dik üçgeninde dik kenarlar $AH = 1 + \cos x$ ve $PH = \sin x$ uzunluklarındadır.
:::

::: example ex:dha-tan-15 (İki tanjant)
$x = 30^\circ$ ve ikinci formülle $\tan 15^\circ = \frac{1 - \frac{\sqrt3}{2}}{\frac12} = 2 - \sqrt3 \approx 0.268$ bulunur. $x = 45^\circ$ ile $\tan 22.5^\circ = \frac{1 - \frac{\sqrt2}{2}}{\frac{\sqrt2}{2}} = \sqrt2 - 1 \approx 0.414$ bulunur. İkisi de Bölüm 2 (@eq:spa-tan-22) ile uyumludur ve burada hiçbir üçgen çizmek gerekmedi.
:::

::: check chk:dha-half
1. $\sin^2 3x$ ve $\cos^2\frac{x}{2}$ ifadelerini kosinüslerin birinci kuvvetleriyle yazın.
2. $\sin 22.5^\circ$ ve $\cos 22.5^\circ$ değerlerini tam olarak bulun.
3. $\frac{3\pi}{2} < x < 2\pi$ olmak üzere $\cos x = \frac{1}{9}$ olsun. $\sin\frac{x}{2}$ ve $\cos\frac{x}{2}$ değerlerini bulun.
:::
