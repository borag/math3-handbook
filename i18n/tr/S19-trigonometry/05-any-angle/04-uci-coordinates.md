---
title: "Noktalar, eğimler ve çeyrek dönüşler"
source: content/S19-trigonometry/05-any-angle/04-uci-coordinates.md
source_hash: "b08998dd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birim çemberin yarıçapı 1'dir ama dönme dolabın koltuğu yarıçapı 10 olan bir çember üzerinde hareket eder. Bir deniz fenerinden görülen bir gemi, belli bir uzaklıkta ve belli bir yöndedir. Bu kısımda düzlemin her noktasını $O$'ya olan uzaklığı ve bir açı ile tarif ediyoruz. Aynı fikri bir doğrunun eğimi için de kullanıyoruz.

## Bir uzaklık ve bir açıyla verilen nokta

::: proposition prop:uci-point (Bir uzaklık ve bir açıdan koordinatlar)
$Q$, $\theta$ açısının bitiş kenarı üzerinde, $O$'ya $r > 0$ uzaklığında bir nokta olsun. Bu durumda şu eşitlik geçerlidir:
$$ Q = (r\cos\theta, r\sin\theta). $$
Tersine, $Q = (x, y) \ne O$ ise ve $\theta$, bitiş kenarı $OQ$ ışını olan bir açı ise $r = \sqrt{x^2 + y^2}$ olur ve şu eşitlikler geçerlidir:
$$ \cos\theta = \frac{x}{r}, \qquad \sin\theta = \frac{y}{r}, \qquad \tan\theta = \frac{y}{x} \quad \text{koşul: } x \ne 0. $$
:::

::: proof
$Q = (x, y)$ olsun ve $P = \left(\frac{x}{r}, \frac{y}{r}\right)$ diyelim. $P$ noktası $OQ$ ışını üzerindedir, çünkü koordinatları $Q$'nun koordinatlarının pozitif $\frac1r$ sayısıyla çarpımıdır. Uzaklık formülüne (@eq:pyt-distance) göre $O$'ya uzaklığı $\frac1r\sqrt{x^2 + y^2} = \frac{r}{r} = 1$ olur. Yani $P$, $OQ$ ışınının birim çemberle kesiştiği noktadır, yani $P = P(\theta)$ olur. Bu, $\cos\theta = \frac{x}{r}$ ve $\sin\theta = \frac{y}{r}$ verir, dolayısıyla $x = r\cos\theta$ ve $y = r\sin\theta$ olur. Tanjant için $\frac{y/r}{x/r} = \frac{y}{x}$ yazılır.
:::

İspatta $P$ ve $Q$ noktalarının $x$ ekseniyle yaptığı üçgenler, $r$ oranıyla benzerdir. Bu, Bölüm 1'deki benzerliğin yeni bir yerde kullanılmasıdır. @fig:uci-point içindeki resim bunu $Q = (-3, 4)$ için gösteriyor.

::: figure fig:uci-point {fig=s19-uci-point width=0.55}
$Q(-3, 4)$ noktası $O$'ya $r = 5$ uzaklığındadır. $OQ$ ışını birim çemberle $P\left(-\frac35, \frac45\right)$ noktasında kesişir, dolayısıyla $\cos\theta = -\frac35$ ve $\sin\theta = \frac45$ olur.
:::

::: example ex:uci-point (İki yön)
(a) Bir tekne, $O$ limanından 8 km uzaktadır ve doğudan saat yönünün tersine ölçülen $135^\circ$ yönündedir. Doğuyu pozitif $x$ ekseni alırsak tekne $(8\cos 135^\circ, 8\sin 135^\circ) = \left(-4\sqrt2, 4\sqrt2\right) \approx (-5.66, 5.66)$ noktasındadır, yani limanın yaklaşık 5.66 km batısında ve 5.66 km kuzeyindedir.

(b) $Q = (-3, 4)$ için $r = 5$, $\cos\theta = -\frac35$, $\sin\theta = \frac45$ ve $\tan\theta = -\frac43$ bulunur. Açı ikinci bölgededir. $\tan\theta' = \frac43$ olan dar açı yaklaşık $53.13^\circ$'dir, dolayısıyla $\theta \approx 180^\circ - 53.13^\circ = 126.87^\circ$ olur.
:::

Şimdi bölümün sorusunu cevaplayabiliriz. @fig:uci-opening içindeki koltuk, merkezden 10 uzaklıktadır ve $\theta$'nın bitiş kenarı üzerindedir. Bu yüzden merkezin $10\sin\theta$ kadar yukarısındadır ve her $\theta$ açısı için yerden $12 + 10\sin\theta$ yüksektedir. $150^\circ$'lik dönüşten sonra yükseklik $12 + 10 \cdot \frac12 = 17$ m, $270^\circ$'lik dönüşten sonra ise $12 - 10 = 2$ m olur. Bu en alçak noktadır.

## Bir doğrunun eğimi

Yatay olmayan bir doğru $x$ eksenini keser. Orada $x$ ekseninin pozitif yönüyle bir açı yapar.

::: definition def:uci-inclination (Eğim açısı)
Bir doğrunun **eğim açısı**, $0^\circ \le \alpha < 180^\circ$ olacak şekilde, $x$ ekseninin pozitif yönünün doğruya paralel olması için saat yönünün tersine döndürülmesi gereken $\alpha$ açısıdır. Yatay bir doğrunun eğim açısı $0^\circ$'dir.
:::

::: proposition prop:uci-slope (Eğim ve eğim açısı)
Eğim açısı $\alpha$ olan düşey olmayan bir doğrunun eğimi $m = \tan\alpha$'dır. Düşey bir doğru için $\alpha = 90^\circ$'dir ve eğim tanımsızdır.
:::

::: proof
$O$'dan geçen paralel doğrunun eğimi ve eğim açısı aynıdır. $\alpha$ açısının bitiş kenarı $P(\alpha) = (\cos\alpha, \sin\alpha)$ noktasını içerir ve doğru ayrıca $O(0, 0)$ noktasını içerir. Bu iki noktadan geçen doğrunun eğimi, $\cos\alpha \ne 0$ olmak koşuluyla, $\frac{\sin\alpha - 0}{\cos\alpha - 0} = \tan\alpha$ olur. $0^\circ \le \alpha < 180^\circ$ için kosinüs yalnızca $\alpha = 90^\circ$'de 0'dır ve bu durumda doğru, düşey olan $y$ eksenidir.
:::

@fig:uci-incline içindeki resim iki doğruyu gösteriyor. $y = \frac{x}{2} + 1$ doğrusunun eğimi $\frac12$'dir, dolayısıyla $\tan\alpha = \frac12$ ve $\alpha \approx 26.57^\circ$ olur. $y = -x + 3$ doğrusunun eğimi $-1$'dir. $[0^\circ, 180^\circ)$ aralığında tanjantı $-1$ olan açı $135^\circ$'dir. Alçalan bir doğrunun eğim açısı geniş açıdır.

::: figure fig:uci-incline {fig=s19-uci-incline width=0.75}
$y = \frac{x}{2} + 1$ doğrusunun eğim açısı $\alpha \approx 26.57^\circ$, $y = -x + 3$ doğrusunun eğim açısı ise $135^\circ$'dir.
:::

::: example ex:uci-road (Bir yol levhası)
Bir yol levhası, yolun $\%8$ eğimle yükseldiğini söyler: yatayda her 100 m için 8 m yükselir. Eğimi $0.08$'dir, dolayısıyla eğim açısı $\tan\alpha = 0.08$ olan dar açıdır. Bu açı yaklaşık $4.57^\circ$'dir. $45^\circ$'lik bir yol $\%100$ eğimle yükselirdi.
:::

## Bir çeyrek dönüş

::: proposition prop:uci-quarter (Bir çeyrek dönüş daha)
Her $\theta$ açısı için $\cos(\theta + 90^\circ) = -\sin\theta$ ve $\sin(\theta + 90^\circ) = \cos\theta$ olur.
:::

::: proof
$O$ etrafında saat yönünün tersine çeyrek dönüş, $\theta$'nın bitiş kenarını $\theta + 90^\circ$'nin bitiş kenarına götürür. Dolayısıyla $P(\theta) = (\cos\theta, \sin\theta)$ noktasını $P(\theta + 90^\circ)$ noktasına götürür. @prop:mov-quarter-turn önermesine göre bu dönüş $(x, y)$ noktasını $(-y, x)$ noktasına götürür, dolayısıyla $P(\theta + 90^\circ) = (-\sin\theta, \cos\theta)$ olur.
:::

Bu önerme, S14, Bölüm 5'teki bir sonucun ikinci bir ispatını verir: dik doğruların eğimlerinin çarpımı $-1$'dir. Bir doğrunun eğim açısı $0^\circ < \alpha < 90^\circ$ olacak biçimde $\alpha$ ise, ona dik doğrunun açısı $\alpha + 90^\circ$'dir. Eğimi $\frac{\sin(\alpha + 90^\circ)}{\cos(\alpha + 90^\circ)} = \frac{\cos\alpha}{-\sin\alpha} = -\frac{1}{\tan\alpha}$ olur.

::: pitfall pit:uci-arctan-quadrant (Hesap makinesi tek bir açı verir)
$Q = (-3, -4)$ için $\tan\theta = \frac{-4}{-3} = \frac43$ olur ve hesap makinesinin ters tanjant tuşu yaklaşık $53.13^\circ$ verir. Ama $Q$ üçüncü bölgededir, dolayısıyla $\theta \approx 180^\circ + 53.13^\circ = 233.13^\circ$ olur. Tanjant değeri iki bölgeyi birbirinden ayıramaz, çünkü $\tan(180^\circ + \theta) = \tan\theta$. Önce $x$ ve $y$'nin işaretlerine bakın.
:::

::: check chk:uci-coordinates
1. Bir nokta, $240^\circ$'nin bitiş kenarı üzerinde ve $O$'ya 6 uzaklıktadır. Koordinatlarını bulun.
2. $Q = (5, -12)$ için $r$, $\sin\theta$, $\cos\theta$ ve $\tan\theta$ değerlerini bulun.
3. $y = -\sqrt3\,x + 2$ doğrusunun eğim açısını bulun.
:::
