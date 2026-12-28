---
title: "Geniş açının sinüsü ve kosinüsü"
source: content/S19-trigonometry/04-sine-cosine-laws/01-law-obtuse.md
source_hash: "8f4ba616"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1'de bir açının sinüsü, bir dik üçgenin iki kenarının oranıydı. Bir dik üçgenin geniş açısı yoktur, bu yüzden bu tanım $90^\circ$'de durur. Oysa bir üçgenin geniş açısı olabilir ve bu bölümdeki kuralların onun sinüsüne ve kosinüsüne ihtiyacı vardır. Bu kısımda oranları koordinatlarla tanımlarız. Aynı tanım $180^\circ$'ye kadar işe yarar.

## İkinci kenar üzerinde bir nokta

$\theta$ açısını, köşesi $O$ orijininde ve bir kenarı pozitif $x$ ekseni üzerinde olacak biçimde yerleştirin. Öbür kenarı saat yönünün tersine, $x$ ekseninin yukarısında kalacak şekilde döndürün. $P = (x, y)$, bu ikinci kenar üzerinde, $O$'ya uzaklığı $r = OP > 0$ olan bir nokta olsun.

::: definition def:law-obtuse (Sinüs, kosinüs ve tanjant, $180^\circ$'ye kadar)
$0^\circ < \theta < 180^\circ$ olsun ve $P = (x, y)$, yukarıdaki gibi $\theta$ açısının ikinci kenarı üzerinde, $r = OP$ olan bir nokta olsun. O zaman sinüs, kosinüs ve tanjant şöyle tanımlanır:
$$ \sin \theta = \frac{y}{r}, \qquad \cos \theta = \frac{x}{r}, \qquad \tan \theta = \frac{y}{x} \quad \text{koşul: } x \ne 0 . $$
:::

Değerler $P$'nin seçimine bağlı değildir. Aynı kenarın başka bir noktası $k > 0$ olmak üzere $P' = (kx, ky)$'dir ve uzaklığı $kr$'dir. $k$ çarpanı her oranda sadeleşir.

Dar açı için bu tanım, Bölüm 1'deki oranları verir. $Q = (x, 0)$ olsun. $OQP$ üçgeninin dik açısı $Q$'dadır ve $O$'daki açısı $\theta$'dır. $\theta$'nın karşısındaki kenar $y$, $\theta$'ya komşu kenar $x$, hipotenüs $r$'dir. Böylece $\frac{y}{r}$, $\frac{x}{r}$ ve $\frac{y}{x}$, @def:rtt-trig içindeki sinüs, kosinüs ve tanjanttır.

$\theta = 90^\circ$ için ikinci kenar pozitif $y$ eksenidir ve $P = (0, 1)$ alabiliriz. Böylece $\sin 90^\circ = 1$ ve $\cos 90^\circ = 0$ olur. $90^\circ$'nin tanjantı tanımlı değildir.

Geniş açıda $P$, $y$ ekseninin solundadır, yani $x < 0$ olur (@fig:law-obtuse). Nokta hâlâ $x$ ekseninin yukarısındadır, yani $y > 0$ olur.

::: figure fig:law-obtuse {fig=s19-law-obtuse width=0.6}
Geniş bir $\theta$ açısı ve ikinci kenarı üzerinde $x < 0$ olan bir $P(x, y)$ noktası. $P'(-x, y)$ noktası, yani $P$'nin $y$ eksenine göre yansıması, $180^\circ - \theta$ dar açısının ikinci kenarı üzerindedir.
:::

Böylece $0^\circ$ ile $180^\circ$ arasındaki her açı için:

1. $\sin \theta > 0$;
2. dar açı için $\cos \theta > 0$, $\cos 90^\circ = 0$ ve geniş açı için $\cos \theta < 0$;
3. uzaklık formülüne (@cor:pyt-distance) göre $x^2 + y^2 = r^2$ olduğundan $\sin^2 \theta + \cos^2 \theta = 1$.

## Bütünler açılar

@fig:law-obtuse içindeki yansıma, geniş bir açının değerlerini dar bir açının değerlerinden verir.

::: proposition prop:law-supplement (Bütünler açılar)
$0^\circ < \theta < 180^\circ$ için şu eşitlikler geçerlidir:
$$ \sin(180^\circ - \theta) = \sin \theta, \qquad \cos(180^\circ - \theta) = -\cos \theta , $$
ve $\theta \ne 90^\circ$ iken $\tan(180^\circ - \theta) = -\tan \theta$.
:::

::: proof
$P = (x, y)$, $\theta$ açısının ikinci kenarı üzerinde bir nokta olsun ve $P' = (-x, y)$ onun $y$ eksenine göre yansıması olsun. Yansıma uzunlukları korur, bu yüzden $OP' = OP = r$ olur. Açıları da korur ve $x$ ekseninin iki yarısını birbiriyle değiştirir. Bu yüzden $OP'$ ile pozitif $x$ ekseni arasındaki açı, $OP$ ile negatif $x$ ekseni arasındaki açıya eşittir. $\theta$ ve bu açı birlikte $x$ ekseni üzerindeki doğru açıyı oluşturur, bu yüzden bu açı $180^\circ - \theta$'dır. Demek ki $P'$, $180^\circ - \theta$ açısının ikinci kenarı üzerindedir ve şu eşitlikler bulunur:
$$ \sin(180^\circ - \theta) = \frac{y}{r} = \sin \theta, \qquad \cos(180^\circ - \theta) = \frac{-x}{r} = -\cos \theta . $$
Tanjant, bu ikisinin bölümüdür.
:::

::: example ex:law-exact (Geniş açıların tam değerleri)
@prop:law-supplement ve Bölüm 2'deki değerlerle:

| $\theta$ | $120^\circ$ | $135^\circ$ | $150^\circ$ |
| --- | --- | --- | --- |
| $\sin \theta$ | $\frac{\sqrt3}{2}$ | $\frac{\sqrt2}{2}$ | $\frac12$ |
| $\cos \theta$ | $-\frac12$ | $-\frac{\sqrt2}{2}$ | $-\frac{\sqrt3}{2}$ |
| $\tan \theta$ | $-\sqrt3$ | $-1$ | $-\frac{\sqrt3}{3}$ |

Örneğin $\sin 120^\circ = \sin 60^\circ$ ve $\cos 120^\circ = -\cos 60^\circ$. Derece kipindeki bir hesap makinesi aynı değerleri verir: $\cos 120^\circ = -0.5$.
:::

## Bir sinüs, iki açı

@prop:law-supplement önermesine göre $30^\circ$ ve $150^\circ$ açılarının sinüsü aynıdır: $\frac12$. Genel olarak $0 < s < 1$ olan her $s$ değeri, $0^\circ$ ile $180^\circ$ arasındaki iki açının sinüsüdür: bir dar $\theta$ açısı ve geniş $180^\circ - \theta$ açısı. Hesap makinesi yalnızca dar açıyı verir.

::: pitfall pit:law-one-sine (Sinüs açıyı belirlemez)
Bir üçgende $\sin B = 0.8$ ise $B \approx 53.13^\circ$ ya da $B \approx 126.87^\circ$ olur. Üçgenin öbür elemanlarını kontrol edene kadar ikisi de mümkündür. Kısım 4, ikinci açının ne zaman ikinci bir üçgen verdiğini gösterir.
:::

Kosinüste böyle bir sorun yoktur.

::: proposition prop:law-cosine-fixes (Üçgenin bir açısını kosinüsü belirler)
$0^\circ < \alpha < \beta < 180^\circ$ ise $\cos \alpha > \cos \beta$ olur. Bu yüzden $0^\circ$ ile $180^\circ$ arasındaki iki farklı açının kosinüsleri farklıdır.
:::

::: proof
İki açı da dar ise $90^\circ - \alpha > 90^\circ - \beta$ olur, bu yüzden @prop:rtt-complement ve @prop:rtt-increasing ile $\cos \alpha = \sin(90^\circ - \alpha) > \sin(90^\circ - \beta) = \cos \beta$ bulunur. $\alpha$ dar ve $\beta \ge 90^\circ$ ise $\cos \alpha > 0 \ge \cos \beta$ olur. $\alpha \ge 90^\circ$ ise $\alpha' = 180^\circ - \beta$ ve $\beta' = 180^\circ - \alpha$ alın. O zaman $0^\circ < \alpha' < \beta' \le 90^\circ$ olur ve ilk iki durum $\cos \alpha' > \cos \beta'$ sonucunu verir. @prop:law-supplement önermesine göre bu, $-\cos \beta > -\cos \alpha$ demektir, yani $\cos \alpha > \cos \beta$.
:::

Demek ki bir üçgenin bir açısının kosinüsünü bilirsek açıyı biliriz. Negatif bir kosinüs, geniş bir açı demektir.

::: check chk:law-obtuse
1. $\sin 135^\circ$ ve $\cos 150^\circ$ değerlerini tam olarak bulun.
2. $\sin 25^\circ \approx 0.4226$ ve $\cos 25^\circ \approx 0.9063$ verildiğine göre $\sin 155^\circ$ ve $\cos 155^\circ$ değerlerini yazın.
3. $0^\circ$ ile $180^\circ$ arasında $\sin \theta = \frac{\sqrt2}{2}$ olan bütün açıları ve $\cos \theta = -\frac12$ olan bütün açıları bulun.
:::
