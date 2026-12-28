---
title: "Nokta ne kadar hızlı hareket eder?"
source: content/S24-precalculus/06-parametric-curves/05-pmc-speed.md
source_hash: "3718228e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Parametrik bir eğri zamanı bilir, bu yüzden noktanın ne kadar hızlı ve hangi yönde hareket ettiğini sorabiliriz. S9'da ortalama hız, yolun zamana bölünmesiydi. Düzlemdeki bir nokta için yönü de koruruz ve konumun değişimini zamana böleriz.

## Ortalama hız vektörü

$t$ anından $t + h$ anına kadar nokta $P(t)$ konumundan $P(t + h)$ konumuna gider. Ortalama hız vektörü şudur:
$$ \frac{P(t + h) - P(t)}{h} = \left(\frac{x(t + h) - x(t)}{h},\ \frac{y(t + h) - y(t)}{h}\right). $$
Bu vektör, $P(t)$ noktasından $P(t + h)$ noktasına giden kiriş boyunca uzanır ve uzunluğu kirişin uzunluğunun zamana bölünmesine eşittir.

::: definition def:pmc-velocity (Hız vektörü ve sürat)
$h$, 0'a yaklaştıkça ortalama hız vektörünün iki koordinatının $u$ ve $v$ sayılarına yaklaştığını varsayalım. O zaman $(u, v)$ vektörü noktanın $t$ anındaki hız vektörüdür, uzunluğu $\sqrt{u^2 + v^2}$ ise noktanın süratidir.
:::

“Yaklaşır” sözü burada @sec:new-from-old kısmındaki gibi kullanılıyor; orada $\frac{\sin x}{x}$ ifadesi 1'e yaklaşıyordu. N1 bu sözleri kesin hâle getirir. Şimdilik hesap yaparız: $h$'yi küçültün, sadeleştirin ve hangi sayıların kaldığını görün.

## Çember üzerinde hareket

@fig:pmc-secant, $x = \cos t$, $y = \sin t$ noktasının üç zaman adımı için ortalama hız vektörlerini gösteriyor. $h$ küçüldükçe kiriş, çembere değen doğruya doğru döner ve ok yerine oturur.

::: figure fig:pmc-secant {fig=s24-pmc-secant width=0.6}
Birim çember üzerinde $t = 0.6$ anında, $h = 1.2$, $0.6$ ve $0.3$ için ortalama hız vektörleri: her ok, $P(t)$ noktasından $P(t + h)$ noktasına giden kirişin $h$'ye bölünmesidir. $h$ küçüldükçe oklar, çembere değen (kalın) $(-\sin t, \cos t)$ hız vektörüne doğru döner.
:::

::: proposition prop:pmc-circle (Çember üzerinde hız vektörü)
$r > 0$ ve $\omega > 0$ olmak üzere $x = r\cos\omega t$, $y = r\sin\omega t$ noktasının $t$ anındaki hız vektörü
$$ (-r\omega\sin\omega t,\ r\omega\cos\omega t) $$
vektörüdür. Bu vektör yarıçapa diktir ve sürat $r\omega$'dır.
:::

::: proof
Önce $r = \omega = 1$ olsun. Toplam formülüne göre
$$ \frac{\cos(t + h) - \cos t}{h} = -\sin t \cdot \frac{\sin h}{h} - \cos t \cdot \frac{1 - \cos h}{h}. $$
$h$, 0'a yaklaştıkça @thm:nfo-sinc gereğince $\frac{\sin h}{h}$ ifadesi 1'e yaklaşır. Ayrıca $1 - \cos h = 2\sin^2\frac{h}{2}$ olduğundan
$$ \frac{1 - \cos h}{h} = \sin\frac{h}{2} \cdot \frac{\sin(h/2)}{h/2}, $$
ve bu ifade $0 \cdot 1 = 0$'a yaklaşır. Böylece birinci koordinat $-\sin t$'ye yaklaşır. Aynı biçimde
$$ \frac{\sin(t + h) - \sin t}{h} = \cos t \cdot \frac{\sin h}{h} - \sin t \cdot \frac{1 - \cos h}{h} $$
ifadesi $\cos t$'ye yaklaşır.

Genel durumda $s = \omega t$ ve $k = \omega h$ alın. O zaman
$$ \frac{r\cos(\omega(t + h)) - r\cos\omega t}{h} = r\omega \cdot \frac{\cos(s + k) - \cos s}{k}, $$
ve $k$, $h$ ile birlikte 0'a yaklaştığından bu ifade $-r\omega\sin s$'ye yaklaşır. İkinci koordinat da aynıdır. Hız vektörünün $(r\cos s, r\sin s)$ yarıçapıyla iç çarpımı $-r^2\omega\cos s\sin s + r^2\omega\sin s\cos s = 0$'dır ve hız vektörünün uzunluğu $r\omega\sqrt{\sin^2 s + \cos^2 s} = r\omega$'dır.
:::

$r\omega$ sürati, onu bir yayın uzunluğundan bulan @prop:rad-speed ile uyuşur. Şimdi yönü de biliyoruz: çembere değen doğru boyunca, yarıçapa dik. Sapandan fırlatılan bir taş bu doğru boyunca uçar.

## Atılan bir top

Bir top yerden, yatayla $\alpha$ açısı yapacak biçimde ve $v$ süratiyle atılıyor. Başlangıçtaki hız vektörü $(v\cos\alpha, v\sin\alpha)$'dır. Hava direncini yok sayarsak yatay hareket hızını korur ve yer çekimi, $t$ süresinde yüksekliği $\frac{1}{2}gt^2$ kadar aşağı çeker. Burada $g \approx 9.8$ m/s²'dir. Buna göre
$$ x = vt\cos\alpha, \qquad y = vt\sin\alpha - \tfrac{1}{2}gt^2. $$
Bunlar Galileo'nun bulduğu denklemlerdir. @fig:pmc-projectile bunları dört açı için çiziyor.

::: proposition prop:pmc-projectile (Atılan topun yolu)
$0 < \alpha < 90^\circ$ olsun. Top şu parabol üzerinde hareket eder:
$$ y = x\tan\alpha - \frac{g}{2v^2\cos^2\alpha}\,x^2, $$
ve $t$ anındaki hız vektörü $(v\cos\alpha,\ v\sin\alpha - gt)$ olur. Top, $R = \frac{v^2\sin 2\alpha}{g}$ uzaklığına düşer; bu uzaklık en çok $\alpha = 45^\circ$ için olur. Top $H = \frac{v^2\sin^2\alpha}{2g}$ yüksekliğine çıkar.
:::

::: proof
$t$'yi yok edin: birinci denklemden $t = \frac{x}{v\cos\alpha}$ olur ve bunu ikinci denklemde yerine koymak parabolü verir. Hız vektörü için, ortalama hız vektörünün birinci koordinatı her $h$ için $v\cos\alpha$'dır. İkinci koordinat şudur:
$$ \frac{v(t + h)\sin\alpha - \frac{1}{2}g(t + h)^2 - vt\sin\alpha + \frac{1}{2}gt^2}{h} = v\sin\alpha - gt - \tfrac{1}{2}gh, $$
bu da $v\sin\alpha - gt$'ye yaklaşır. Top, $t > 0$ için $y = t\left(v\sin\alpha - \frac{1}{2}gt\right) = 0$ olduğunda, yani $t = \frac{2v\sin\alpha}{g}$ anında düşer. O zaman iki kat açı formülüne göre $x = \frac{2v^2\sin\alpha\cos\alpha}{g} = \frac{v^2\sin 2\alpha}{g}$ olur. Bu, $\sin 2\alpha = 1$ olduğunda, yani $\alpha = 45^\circ$ için en büyüktür. Top, hız vektörünün düşey bileşeni 0 olduğunda, $t = \frac{v\sin\alpha}{g}$ anında, yani düşme anının yarısında en yüksektedir ve orada $y = \frac{v^2\sin^2\alpha}{g} - \frac{v^2\sin^2\alpha}{2g} = \frac{v^2\sin^2\alpha}{2g}$ olur.
:::

::: figure fig:pmc-projectile {fig=s24-pmc-projectile width=0.85}
Saniyede 20 metre hızla $30^\circ$, $45^\circ$, $60^\circ$ ve $75^\circ$ açılarıyla atılan bir top. $45^\circ$ açısı en uzağa, 40.8 metreye gider. $30^\circ$ ve $60^\circ$ açıları aynı noktaya, 35.3 metre uzağa düşer, çünkü $\sin 60^\circ = \sin 120^\circ$.
:::

## Yuvarlanan tekerlek

Şimdi bölüm girişindeki son soruya gelelim. Yarıçapı $r$ olan bir tekerlek $t$ süresinde $t$ açısı kadar dönsün. Böylece merkezi $(rt, r)$ sağa doğru $r$ süratiyle hareket eder. Tekerleğin dış kenarındaki bir nokta @thm:pmc-cycloid teoremindeki sikloit üzerinde hareket eder.

::: theorem thm:pmc-wheel (Yuvarlanan bir tekerleğin bir noktasının hız vektörü)
$x = r(t - \sin t)$, $y = r(1 - \cos t)$ noktasının hız vektörü
$$ \big(r(1 - \cos t),\ r\sin t\big) $$
ve sürati $2r\left|\sin\frac{t}{2}\right|$'dir. Hız vektörü, noktadan temas noktası $T = (rt, 0)$'ya giden doğruya diktir ve sürat, noktanın $T$'ye uzaklığına eşittir.
:::

::: proof
Ortalama hız vektörü şudur:
$$ \left(r - r\cdot\frac{\sin(t + h) - \sin t}{h},\ -r\cdot\frac{\cos(t + h) - \cos t}{h}\right). $$
@prop:pmc-circle ispatına göre iki bölüm sırasıyla $\cos t$ ve $-\sin t$'ye yaklaşır. Böylece hız vektörü $(r - r\cos t, r\sin t)$ olur. Uzunluğunun karesi şudur:
$$ r^2\left(1 - 2\cos t + \cos^2 t + \sin^2 t\right) = 2r^2(1 - \cos t) = 4r^2\sin^2\frac{t}{2}. $$
$T$ noktasından noktaya giden vektör $(-r\sin t, r - r\cos t)$'dir. Bu vektörün hız vektörüyle iç çarpımı $-r^2\sin t(1 - \cos t) + r^2\sin t(1 - \cos t) = 0$'dır ve uzunluğunun karesi $r^2\sin^2 t + r^2(1 - \cos t)^2 = 2r^2(1 - \cos t)$'dir; bu, hız vektörünün uzunluğunun karesiyle aynıdır.
:::

Noktanın hız vektörü, merkezin $(r, 0)$ hız vektörü ile merkez etrafında dönmenin $(-r\cos t, r\sin t)$ hız vektörünün toplamıdır. En üstte, $t = \pi$ anında, ikisi eşittir ve toplanır: sürat $2r$'dir, yani bisikletin süratinin iki katıdır. En altta, $t = 0$ anında, birbirini yok ederler: yola değen nokta o anda durmaktadır. Teorem daha fazlasını söyler. Her anda tekerlek, sanki orada çivilenmiş gibi, temas noktası etrafında döner. Her nokta, $T$'ye giden doğruya dik olarak hareket eder ve sürati $T$'ye uzaklığıyla orantılıdır. @fig:pmc-wheel-velocity bunu gösteriyor.

::: figure fig:pmc-wheel-velocity {fig=s24-pmc-wheel-velocity width=0.75}
Yuvarlanan bir tekerleğin yedi noktasının hız vektörleri (yarı ölçekte çizilmiştir) ve merkezin hız vektörü. Her ok, temas noktası $T$'den noktaya giden kesikli doğruya diktir ve uzunluğu $T$'ye uzaklıkla orantılıdır. Üst nokta merkezin iki katı süratle hareket eder ve $T$ durmaktadır.
:::

Böylece girişteki soruların cevapları şunlardır. Reflektör 2.2 metre genişliğinde ve 0.7 metre yüksekliğinde kemerler çizer. Sürati sürekli değişir: reflektör yola değdiğinde 0'dır, en üstte ise bisikletin süratinin iki katıdır. Hareket hâlindeki bir bisikletin fotoğrafında tekerleğin üstündeki jant telleri bulanıktır, yola yakın olanlar ise nettir.

::: pitfall pit:pmc-average (Ortalama hız vektörü hareketi gizleyebilir)
Bir çemberin tam bir turunda nokta başladığı yere geri döner, bu yüzden ortalama hız vektörü sıfır vektörüdür, oysa nokta bütün süre boyunca hareket etmiştir. Uzun bir zamandaki ortalama hız vektörü, tek bir andaki hareket hakkında çok az şey söyler. Bu yüzden $h$'nin 0'a yaklaşmasına izin veririz.
:::

::: check chk:pmc-speed
1. $x = 2t$, $y = t^2$ noktasının $t = 1$ anından $t = 3$ anına kadar ortalama hız vektörünü bulun.
2. $x = 2t$, $y = t^2$ noktasının $t$ anındaki hız vektörünü ve $t = 1$ anındaki süratini bulun.
3. Bir top saniyede 30 metre hızla ve $30^\circ$ açıyla atılıyor. $g = 9.8$ ile top ne kadar uzağa düşer?
4. Bir bisiklet saniyede 5 metre hızla gidiyor. Reflektör tekerleğin merkeziyle aynı yükseklikteyken sürati ne olur?
:::
