---
title: "Çemberler, spiraller ve kalpler"
source: content/S24-precalculus/07-polar-curves/03-plr-curves.md
source_hash: "44efbba4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$y = f(x)$ grafiği her $x$ için bir yükseklik verir. $r = f(\theta)$ kutupsal denklemi her doğrultu için bir uzaklık verir ve $x$ ile $y$ kullanarak anlatması zor olan eğriler çizer.

## Kutupsal eğriler

::: definition def:plr-curve (Kutupsal eğri)
$f$, gerçek sayılardan oluşan bir $D$ kümesinde tanımlı bir fonksiyon olsun. $\theta$ sayısı $D$ içinde olmak üzere $\big(f(\theta), \theta\big)$ adlı noktaların kümesine $r = f(\theta)$ **kutupsal eğri**si denir.
:::

Yani bir noktanın adlarından biri denklemi sağlıyorsa nokta eğrinin üzerindedir, @sec:plr-negative-radius kısmındaki gibi. @prop:plr-convert uyarınca $\big(f(\theta), \theta\big)$ adlı nokta şudur:
$$ x = f(\theta)\cos\theta, \qquad y = f(\theta)\sin\theta. $$
Böylece bir kutupsal eğri, @def:pmc-curve anlamında parametresi $\theta$ açısı olan bir parametrik eğridir ve bir yönü vardır: $\theta$ değerinin arttığı yön.

Bir kutupsal eğriyi çizmek için $\theta$ ve $r$ değerlerinden bir tablo yapın ve her noktayı kendi ışını üzerinde işaretleyin. $r$ değeri negatif olan satırlar karşı ışın üzerine gider.

::: example ex:plr-limacon (İç halkalı bir eğri)
$r = 1 + 2\cos\theta$ eğrisini $0 \le \theta \le 2\pi$ için çizin. Tablo şöyledir:
$$ \begin{array}{c|cccccccccc} \theta & 0 & \frac{\pi}{3} & \frac{\pi}{2} & \frac{2\pi}{3} & \frac{5\pi}{6} & \pi & \frac{7\pi}{6} & \frac{4\pi}{3} & \frac{3\pi}{2} & \frac{5\pi}{3} \\ \hline r & 3 & 2 & 1 & 0 & -0.73 & -1 & -0.73 & 0 & 1 & 2 \end{array} $$
$\frac{2\pi}{3} < \theta < \frac{4\pi}{3}$ için yarıçap negatiftir, bu yüzden bu noktalar sağa bakan karşı ışınların üzerindedir. $\theta = \pi$ için $(-1, \pi)$ adı, Kartezyen $(1, 0)$ noktasını verir. Yani $\theta$ doğrultuların sol yarısını tararken nokta, büyük halkanın içinde sağda küçük bir halka çizer. @fig:plr-limacon, Fransızca “salyangoz” sözcüğünden gelen limaçon adlı bu eğriyi gösteriyor.
:::

::: figure fig:plr-limacon {fig=s24-plr-limacon width=0.45}
$r = 1 + 2\cos\theta$ limaçonu. Dış halka $r \ge 0$ değerlerinden gelir. İç halka (daha koyu) $r < 0$ olan $\frac{2\pi}{3} < \theta < \frac{4\pi}{3}$ değerlerinden gelir: tablodaki $(-1, \pi)$ noktası kutbun sağında, $(1, 0)$ yerindedir.
:::

::: pitfall pit:plr-skip-negative (Negatif satırları atlamayın)
Sık yapılan bir hata, $(-1, \pi)$ satırını $\pi$ açılı ışın üzerinde 1 uzaklığa işaretlemek ya da hiç işaretlememektir. İki durumda da @fig:plr-limacon içindeki iç halka ya kaybolur ya da yanlış tarafa çizilir. Negatif bir $r$, noktayı her zaman kutuptan geçirip karşı ışına gönderir.
:::

## Çemberler ve doğrular

En basit kutupsal eğriler sabit içerenlerdir. $r = a$ eğrisi $O$ merkezli, yarıçapı $|a|$ olan çemberdir. $\theta = \alpha$ eğrisi ise $O$ noktasından geçen ve $\alpha$ açısını yapan doğrudur, @sec:plr-negative-radius kısmındaki gibi. @prop:plr-circle-pole uyarınca $r = 2a\cos\theta$ ve $r = 2b\sin\theta$ kutuptan geçen çemberlerdir. Kutuptan geçmeyen bir doğrunun da denklemi vardır.

::: proposition prop:plr-line (Kutupsal biçimde bir doğru)
$\ell$, $O$ noktasından geçmeyen bir doğru olsun. $N$, $O$ noktasından $\ell$ doğrusuna inilen dikmenin ayağı olsun ve kutupsal koordinatları $(d, \alpha)$, $d > 0$ olsun. O zaman $\ell$ doğrusu şu eğridir:
$$ r\cos(\theta - \alpha) = d. $$
:::

::: proof
$\mathbf{u} = (\cos\alpha, \sin\alpha)$ olsun, böylece $N = d\,\mathbf{u}$ olur. $P$ noktası, ancak ve ancak $P = N$ ise ya da $\overrightarrow{NP}$ vektörü $\overrightarrow{ON}$ vektörüne dik ise $\ell$ üzerindedir. @cor:dot-perpendicular uyarınca bu, $(P - N) \cdot \mathbf{u} = 0$ demektir, yani $P \cdot \mathbf{u} = N \cdot \mathbf{u} = d$. $P = (x, y)$ için bu, $x\cos\alpha + y\sin\alpha = d$ olur. $P$ noktasının herhangi bir $(r, \theta)$ adıyla toplam formülü uyarınca şu eşitlik vardır:
$$ x\cos\alpha + y\sin\alpha = r(\cos\theta\cos\alpha + \sin\theta\sin\alpha) = r\cos(\theta - \alpha), $$
yani $P$ noktası, ancak ve ancak adları $r\cos(\theta - \alpha) = d$ denklemini sağlıyorsa $\ell$ üzerindedir.
:::

$\alpha = 0$ için doğru $x = d$ doğrusudur ve denklemi $r\cos\theta = d$, yani $r = \frac{d}{\cos\theta}$ olur. $\theta$, $\frac{\pi}{2}$ değerine yaklaştıkça nokta doğru boyunca uzaklaşır ve $r$ sınırsız büyür. @fig:plr-circles-lines çemberleri ve bir doğruyu gösteriyor.

::: figure fig:plr-circles-lines {fig=s24-plr-circles-lines width=0.8}
(a) Kutup merkezli $r = 2$ çemberi ve kutuptan geçen $r = 2\cos\theta$ ile $r = 2\sin\theta$ çemberleri. (b) $r\cos\left(\theta - \frac{\pi}{3}\right) = 2$ doğrusu. $O$ noktasından inilen dikmenin ayağı $N$ noktasının kutupsal koordinatları $\left(2, \frac{\pi}{3}\right)$ olur ve doğrunun her $P$ noktası için $r\cos\left(\theta - \frac{\pi}{3}\right) = ON = 2$ olur.
:::

## Bir eğriyi döndürmek

Bir denklemde $\theta$ yerine $\theta - \beta$ yazmak eğriyi döndürür.

::: proposition prop:plr-turn (Bir kutupsal eğriyi döndürmek)
$r = f(\theta - \beta)$ eğrisi, $r = f(\theta)$ eğrisinin kutup etrafında $\beta$ açısı kadar döndürülmüş hâlidir.
:::

::: proof
$O$ etrafında $\beta$ kadar dönme, $O$ noktasına olan uzaklıkları korur ve doğrultulara $\beta$ ekler. Bu yüzden $(s, \varphi)$ adlı noktayı $(s, \varphi + \beta)$ adlı noktaya götürür. Bu, @def:plr-negative uyarınca $s < 0$ için de geçerlidir. $r = f(\theta)$ eğrisi $\big(f(\varphi), \varphi\big)$ adlı noktalardan oluşur. Bunların görüntüleri $\big(f(\varphi), \varphi + \beta\big)$ adlı noktalardır. $\theta = \varphi + \beta$ yazın: bunlar $\big(f(\theta - \beta), \theta\big)$ adlı noktalardır ve $r = f(\theta - \beta)$ eğrisini oluşturur.
:::

Örneğin $\sin\theta = \cos\left(\theta - \frac{\pi}{2}\right)$ olduğundan $r = 2\sin\theta$ çemberi, $r = 2\cos\theta$ çemberinin çeyrek dönüş kadar döndürülmüş hâlidir, @fig:plr-circles-lines içindeki gibi.

## Arşimet spirali

::: definition def:plr-spiral (Arşimet spirali)
$a > 0$ olsun. $\theta \ge 0$ için $r = a\theta$ kutupsal eğrisine **Arşimet spirali** denir.
:::

$\theta$ arttıkça nokta kutup etrafında düzgün bir hızla döner ve ondan düzgün bir hızla uzaklaşır. Arşimet eğriyi bu hareketle tanımladı. @fig:plr-spiral içindeki resimde görüldüğü gibi spiralin turları eşit aralıklıdır.

::: proposition prop:plr-spiral-gaps (Eşit aralıklar)
Kutuptan çıkan her ışın üzerinde, $r = a\theta$ Arşimet spiralinin noktaları birbirini $2\pi a$ uzaklıkla izler.
:::

::: proof
$0 \le \alpha < 2\pi$ olmak üzere $\alpha$ açılı ışını ve üzerinde $P \neq O$ noktasını alın. $P$ noktasının yarıçapı pozitif olan adları $(OP, \alpha + 2\pi k)$ biçimindedir. $\theta > 0$ için $(a\theta, \theta)$ adlı noktanın yarıçapı $a\theta$ pozitiftir. Bu yüzden nokta ışın üzerinde ancak bir $k \ge 0$ tam sayısı için $\theta = \alpha + 2\pi k$ ise bulunur. Dolayısıyla spiralin ışın üzerindeki noktaları $O$ noktasından
$$ a\alpha, \quad a\alpha + 2\pi a, \quad a\alpha + 4\pi a, \quad \dots $$
uzaklıklarındadır ve iki komşu nokta arasındaki uzaklık $2\pi a$'dır.
:::

::: figure fig:plr-spiral {fig=s24-plr-spiral width=0.45}
$0 \le \theta \le 6\pi$ için $r = \frac{\theta}{2\pi}$ Arşimet spirali. $\frac{\pi}{4}$ açılı ışın üzerinde noktaları $\frac{1}{8}$, $1\frac{1}{8}$ ve $2\frac{1}{8}$ uzaklıklarındadır, yani birer birim arayla.
:::

::: example ex:plr-record (Bir plağın oluğu)
Şimdi bölümün başındaki soruyu cevaplayabiliriz. Kutup merkezde olacak şekilde yukarıdan bakınca, oluk, ayna görüntüsü farkıyla bir Arşimet spirali parçasıdır. Plak dakikada $33\frac{1}{3}$ kez döner, bu yüzden 20 dakikada yaklaşık $666.7$ tur yapar. Bu sürede oluk 146 mm'den 60 mm'ye iner, bu yüzden @prop:plr-spiral-gaps uyarınca turları arasındaki aralık şudur:
$$ 2\pi a = \frac{146 - 60}{666.7} \approx 0.129 \text{ mm}. $$
Yani $a \approx 0.0205$ mm/radyandır. Her tur bir çembere yakındır ve turların yarıçapları 60 mm ile 146 mm arasında düzgün biçimde değişir, ortalaması 103 mm'dir. Böylece oluğun uzunluğu yaklaşık $666.7 \cdot 2\pi \cdot 103 \approx 431\,000$ mm, yani yaklaşık 431 metredir. N1 bu tür uzunlukları kesin olarak hesaplar.
:::

## Kardiyoid

::: definition def:plr-cardioid (Kardiyoid)
$a > 0$ olsun. $r = a(1 + \cos\theta)$ kutupsal eğrisine **kardiyoid** denir.
:::

Yarıçap hiçbir zaman negatif olmaz: $\theta = 0$ için $2a$ değerinden $\theta = \frac{\pi}{2}$ için $a$ değerine, $\theta = \pi$ için 0 değerine düşer ve sonra yeniden artar. $\cos(-\theta) = \cos\theta$ olduğundan, $(r, \theta)$ adlı nokta eğri üzerindeyse, onun $x$ eksenine göre ayna görüntüsü olan $(r, -\theta)$ adlı nokta da eğri üzerindedir. Yani eğri $x$ eksenine göre simetriktir. Kutupta sivri bir noktası vardır ve Yunanca *kardia* (kalp) sözcüğünün anlattığı gibi bir kalp biçimindedir, @fig:plr-cardioid içinde görüldüğü gibi.

Bu eğriyi @exr:pmc-cardioid alıştırmasında görmüştünüz. Yarıçapı 1 olan bir tekerlek, yarıçapı 1 olan sabit bir tekerleğin çevresinde yuvarlanır ve jantındaki bir $P$ noktası $Q = (1, 0)$ noktasından başlar. Orada, $t$ dönüşünden sonra $P$ noktasının $Q$ noktasına $2(1 - \cos t)$ uzaklıkta ve $t$ doğrultusunda olduğunu göstermiştiniz. Yani kutup $Q$ noktasına taşınırsa $P$ noktasının yolu $r = 2(1 - \cos\theta)$ kutupsal eğrisidir. $1 - \cos\theta = 1 + \cos(\theta - \pi)$ olduğundan @prop:plr-turn önermesi, bunun $r = 2(1 + \cos\theta)$ kardiyoidinin yarım dönüş kadar döndürülmüş hâli olduğunu gösterir.

::: figure fig:plr-cardioid {fig=s24-plr-cardioid width=0.85}
(a) $\theta = 0, \frac{\pi}{4}, \frac{\pi}{2}, \dots$ için tablo noktalarıyla $r = 1 + \cos\theta$ kardiyoidi. (b) Sabit tekerleğin çevresinde yuvarlanan yarıçapı 1 olan tekerlek, $Q = (1, 0)$ kutbu etrafında $r = 2(1 - \cos\theta)$ kardiyoidini çizer. $P$ noktası $Q$ noktasına $2(1 - \cos t)$ uzaklıkta ve $t$ doğrultusundadır.
:::

::: check chk:plr-curves
1. $r = 4\cos\theta$ denklemini Kartezyen biçimde yazın ve çemberin merkezini ve yarıçapını bulun.
2. $\theta \ge 0$ için $r = 3\theta$ spiralinde turlar arasındaki aralığı ve spiralin pozitif $y$ eksenini ilk kestiği noktayı bulun.
3. $r = 2(1 + \cos\theta)$ eğrisinin $\theta = \frac{\pi}{3}$ ve $\theta = \frac{2\pi}{3}$ için noktalarının Kartezyen koordinatlarını bulun.
4. $r\cos\left(\theta - \frac{\pi}{4}\right) = 2$ doğrusunun kutba en yakın noktası hangisidir? Doğruyu Kartezyen biçimde yazın.
:::
