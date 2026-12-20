---
title: "Odağı kutupta olan konikler"
source: content/S24-precalculus/07-polar-curves/05-plr-conics.md
source_hash: "f48abb65"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 5'te bir konik, bir $F$ odağı, bir $\ell$ doğrultmanı ve $e > 0$ dış merkezliği için $PF = e \cdot d(P, \ell)$ koşulunu sağlayan $P$ noktalarının kümesiydi (@def:fdx-conic). Kutup $F$'ye konursa $PF$ uzaklığı bir kutupsal koordinat olur. @sec:fdx-eccentricity, $r = \frac{ep}{1 - e\cos\theta}$ denklemini buldu. Şimdi $r$ negatif de olabildiği için bu denklemin hangi noktaları verdiğini tam olarak söyleyebiliriz.

## Üç eğri için tek denklem

::: theorem thm:plr-conic (Bir konik için kutupsal denklem)
Odak kutup $O$ olsun, doğrultman $x = -p$ doğrusu olsun ($p > 0$) ve $e > 0$ olsun. Bu odak, doğrultman ve dış merkezliğe sahip konik şu kutupsal eğridir:
$$ r = \frac{ep}{1 - e\cos\theta}, $$
burada $e\cos\theta \neq 1$ olan $\theta$ açıları alınır. $e \le 1$ ise bu açıların hepsi için $r$ yarıçapı pozitiftir. $e > 1$ ise $r > 0$ olan noktalar hiperbolün odak tarafındaki kolunu, $r < 0$ olan noktalar öbür kolunu oluşturur.
:::

::: proof
$P = (x, y)$ olsun ve $(s, \varphi)$, $P$'nin herhangi bir adı olsun. O zaman $PF = |s|$ ve $x = s\cos\varphi$ olur, $P$'nin doğrultmana uzaklığı da $|x + p|$'dir. Bu ad, denklemi ancak ve ancak $s(1 - e\cos\varphi) = ep$ ise, yani şu eşitlik doğruysa sağlar:
$$ s = e(s\cos\varphi + p) = e(x + p). $$
Bu doğruysa $PF = |s| = e|x + p|$ olur, dolayısıyla $P$ konik üzerindedir. Tersine, $P$ konik üzerinde olsun, yani $|s| = e|x + p|$. Odak konik üzerinde değildir, bu yüzden $s \neq 0$ ve o zaman $x + p \neq 0$ olur. $P$'nin $(s, \varphi)$ ve $(-s, \varphi + \pi)$ adları aynı $x$'i verir ve bunlardan birinin yarıçapı $x + p$ ile aynı işaretlidir. Bu ad $s = e(x + p)$ eşitliğini sağlar, dolayısıyla denklemi sağlar.

İspat ayrıca $r$'nin işaretinin $x + p$'nin işareti olduğunu gösterir. Yani $r > 0$ olan bir nokta, doğrultmanın odağın bulunduğu $x > -p$ tarafındadır. $r < 0$ olan bir nokta ise öbür taraftadır. $e \le 1$ olsun ve koniğin bir noktasında $x + p < 0$ olduğunu varsayalım. O zaman $x < -p < 0$ olur ve şu çıkar:
$$ PF = e|x + p| \le |x + p| = -x - p < -x \le PF, $$
bu imkânsızdır. Yani $e \le 1$ için her noktada $r > 0$ olur. $e > 1$ için her iki işaret de görülür: $\theta = \pi$ ve $\theta = 0$ noktalarında. @thm:fdx-eccentricity gereğince konik bir hiperboldür ve iki kolu doğrultmanın iki yanında yer alır.
:::

@fig:plr-conic-derive, ispattaki iki uzaklığı bir elips noktası için gösteriyor.

::: figure fig:plr-conic-derive {fig=s24-plr-conic-derive width=0.6}
$r = \frac{3/2}{1 - \frac{1}{2}\cos\theta}$ elipsi; $F$ odağı kutupta, doğrultman $x = -3$. $\theta = \frac{\pi}{3}$ açısındaki $P$ noktası için $PF = r = 2$ olur. Doğrultmana uzaklığı $r\cos\theta + p = 1 + 3 = 4$'tür, yani iki kat büyüktür.
:::

::: example ex:plr-half (Bölüm 5'teki elips)
@ex:fdx-half örneğinde odak $(0, 0)$, doğrultman $x = -3$ ve $e = \frac{1}{2}$ idi. Yani $ep = \frac{3}{2}$ olur ve elips şu denklemle verilir:
$$ r = \frac{3/2}{1 - \frac{1}{2}\cos\theta} = \frac{3}{2 - \cos\theta}. $$
$\theta = 0$ için $r = 3$, $\theta = \pi$ için $r = 1$'dir: tepe noktaları $(3, 0)$ ve $(-1, 0)$'dır, dolayısıyla orada bulunduğu gibi $2a = 4$ olur. $\theta = \frac{\pi}{2}$ için $r = \frac{3}{2}$ olur: odaktan geçen ve eksene dik olan kirişin uzunluğu $2ep = 3$'tür.
:::

Bu denklem üç koniği de içerir. @fig:plr-conics hepsini aynı doğrultman için çiziyor. Paydadaki $1 - e\cos\theta$ en az $1 - e$ kadardır. $e < 1$ için hiçbir zaman 0 olmaz, bu yüzden $r$, $\frac{ep}{1 + e}$ ile $\frac{ep}{1 - e}$ arasında kalır ve eğri kapalıdır. $e = 1$ için payda yalnızca $\theta = 0$ açısında 0 olur ve parabol sağa doğru uzar gider. $e > 1$ için payda, $\cos\theta = \frac{1}{e}$ olan iki açıda 0 olur. Bu açıların yakınında $|r|$ sınırsız büyür ve @exr:plr-asymptotes bu iki açının asimptotların doğrultularını verdiğini gösterir.

::: figure fig:plr-conics {fig=s24-plr-conics width=0.95}
$F$ odağı kutupta ve doğrultmanı $x = -1$ olan $r = \frac{ep}{1 - e\cos\theta}$ konikleri. (a) $e = \frac{1}{2}$ olan elips ve $e = 1$ olan parabol. (b) $e = 2$ olan hiperbol. $F$'nin çevresindeki kol $r > 0$'dan, daha koyu kol ise $-\frac{\pi}{3} < \theta < \frac{\pi}{3}$ için $r < 0$'dan gelir. Kesikli çizgiler asimptotlardır.
:::

::: pitfall pit:plr-directrix-side (Doğrultman nerede?)
Birçok kitap doğrultmanı sağa, $x = p$ doğrusuna koyar ve denklem $r = \frac{ep}{1 + e\cos\theta}$ olur. $y = \pm p$ doğrultmanı, $\cos\theta$ yerine $\sin\theta$ verir. Bir formülü kullanmadan önce onu bir açıda kontrol edin. Bizim biçimimizde $\theta = \pi$, odakla doğrultman arasındaki tepe noktasını verir.
:::

## Yörüngeler

Kepler'in birinci yasasına göre bir gezegen, Güneş bir odakta olacak biçimde bir elips üzerinde hareket eder. Güneş'i kutba koyun ve yörüngeyi yarı asal ekseni $a$ ve dış merkezliği $e$ ile yazın.

::: proposition prop:plr-orbit (Bir yörüngenin kutupsal denklemi)
Yarı asal ekseni $a$, dış merkezliği $e < 1$ olan, bir odağı kutupta ve doğrultmanı solda bulunan elips şu denklemle verilir:
$$ r = \frac{a(1 - e^2)}{1 - e\cos\theta}. $$
Odağa uzaklık $\theta = \pi$ açısında en küçüktür ve $a(1 - e)$ olur. $\theta = 0$ açısında en büyüktür ve $a(1 + e)$ olur.
:::

::: proof
@thm:plr-conic gereğince elips $r = \frac{ep}{1 - e\cos\theta}$ denklemiyle verilir. $r$, $\cos\theta$ en küçükken, yani $\theta = \pi$ için en küçük; $\theta = 0$ için en büyüktür. Bu iki nokta, eksen üzerinde odağın iki yanındaki tepe noktalarıdır. Bu yüzden eksenin uzunluğu şudur:
$$ 2a = \frac{ep}{1 + e} + \frac{ep}{1 - e} = \frac{2ep}{1 - e^2}. $$
Buradan $ep = a(1 - e^2)$ bulunur ve iki uzaklık $\frac{a(1 - e^2)}{1 + e} = a(1 - e)$ ile $\frac{a(1 - e^2)}{1 - e} = a(1 + e)$ olur.
:::

::: example ex:plr-halley (Halley kuyruklu yıldızı Güneş'e ne zaman yakındır?)
Halley kuyruklu yıldızı için $a = 17.8$ au ve $e = 0.967$ olduğundan $a(1 - e^2) \approx 17.8 \times 0.0649 \approx 1.155$ olur ve yörüngesi şu denklemle verilir:
$$ r = \frac{1.155}{1 - 0.967\cos\theta}. $$
Kuyruklu yıldız, $r < 1$ olduğunda, yani $1 - 0.967\cos\theta > 1.155$ ya da $\cos\theta < -0.160$ olduğunda, Güneş'e 1 au uzaklıktaki Dünya'dan daha yakındır. Bu, $99.2^\circ < \theta < 260.8^\circ$ için doğrudur. Yani kuyruklu yıldız, Güneş çevresinde yaklaşık $162^\circ$ dönerken Dünya'nın yörüngesinin içindedir. Bu, dönüşünün neredeyse yarısıdır. Yine de 75 yıllık dönemin üç aydan azını orada geçirir.
:::

Son not Kepler'in ikinci yasasından gelir: Güneş'ten gezegene çizilen doğru parçası eşit zamanlarda eşit alanlar tarar. Kısa bir sürede gezegen küçük bir $\Delta\theta$ açısı kadar döner ve doğru parçası, alanı yaklaşık $\frac{1}{2}r^2\Delta\theta$ olan ince bir daire dilimi tarar. Alanlar eşitse, $r$ büyük olduğunda açı küçüktür. Yani bir gezegen, @fig:plr-kepler içinde olduğu gibi, Güneş'e en yakınken Güneş çevresinde en hızlı döner. $e = 0.0167$ olan Dünya, ocak başında temmuz başındakinden $\left(\frac{1 + e}{1 - e}\right)^2 \approx 1.07$ kat daha hızlı döner.

::: figure fig:plr-kepler {fig=s24-plr-kepler width=0.45}
$e = \frac{1}{2}$ olan bir yörünge için Kepler'in ikinci yasası; Güneş $S$ kutupta. Gölgeli iki daire diliminin alanı eşittir, bu yüzden gezegen bunları aynı sürede geçer. Güneş'e yakın yerde dilim kısa ve geniştir, uzakta uzun ve dardır.
:::

::: check chk:plr-conics
1. $r = \frac{6}{2 - \cos\theta}$ denklemini @thm:plr-conic teoremindeki biçimde yazın. $e$ ve $p$ değerlerini bulun ve koniği adlandırın.
2. $r = \frac{4}{1 - 3\cos\theta}$ hiperbolünün tepe noktalarını Kartezyen koordinatlarda bulun. Hangisinde $r$ negatiftir?
3. Mars için $a = 227.9$ milyon km ve $e = 0.093$'tür. Yörüngesini @prop:plr-orbit önermesindeki biçimde yazın.
:::
