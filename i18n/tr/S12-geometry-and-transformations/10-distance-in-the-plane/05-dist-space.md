---
title: Kutunun içindeki uzaklıklar
source: content/S12-geometry-and-transformations/10-distance-in-the-plane/05-dist-space.md
source_hash: "b69c7a65"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çevremizdeki odalar, kutular ve kasalar düz değildir. Bu kısımda Pisagor bağıntısı iki adımda düzlemden uzaya geçiyor.

## Bir kutunun köşegeni

Bir [[cuboid|kutu]]nun, yani bir dikdörtgenler prizmasının 8 köşesi vardır. Aynı yüzde olmayan iki köşe, karşılıklı köşelerdir. Bir dikdörtgenler prizmasının **cisim köşegeni**, iki karşılıklı köşeyi birleştiren doğru parçasıdır. Kutunun içinden geçer. Bir kutunun dört cisim köşegeni vardır. Bölüm 9'daki @exr:pyth-box alıştırmasında bunlardan birinin uzunluğunu, tek bir kutu için zaten bulmuştunuz. Şimdi bunu her kutu için yapıyoruz. @fig:dist-box, ayrıtları $a$, $b$ ve $c$ olan bir kutuyu gösteriyor.

::: figure fig:dist-box {fig=s12-dist-box width=0.5}
Ayrıtları $a$, $b$ ve $c$ olan bir kutu. Tabanın $AE$ köşegeni ile düşey $EG$ ayrıtı $E$ noktasında bir dik açı oluşturur. $AG$ cisim köşegeni, $AEG$ üçgeninin hipotenüsüdür.
:::

::: theorem thm:dist-space-diagonal (Dikdörtgenler prizmasının cisim köşegeni)
Ayrıtları $a$, $b$ ve $c$ olan bir dikdörtgenler prizmasının cisim köşegeni şudur:
$$
d = \sqrt{a^2 + b^2 + c^2} .
$$
:::

::: proof
Kutunun tabanı $a \times b$ boyutlarında, yüksekliği $c$'dir. Adım 1: taban bir dikdörtgendir ve $AE$ onun köşegenidir. Köşegen tabanı, dik kenarları $a$ ve $b$ olan iki dik üçgene ayırır, bu yüzden @thm:pyth-theorem gereği $AE^2 = a^2 + b^2$ olur.

Adım 2: $EG$ ayrıtı düşeydir, bu yüzden tabanda $E$'den geçen her doğruya, dolayısıyla $AE$'ye de diktir. Yani $AEG$ üçgeninin $E$ noktasında bir dik açısı vardır ve dik kenarları $AE$ ile $EG = c$'dir. Yine @thm:pyth-theorem gereğince
$$
AG^2 = AE^2 + c^2 = a^2 + b^2 + c^2 .
$$
Böylece $AG = \sqrt{a^2 + b^2 + c^2}$ bulunur. Diğer üç cisim köşegeni de aynı adımlarla aynı uzunluğa sahiptir.
:::

::: example ex:dist-pencil (En uzun kalem)
Bir kalemlik 8 cm uzunluğunda, 4 cm genişliğinde ve 1 cm yüksekliğindedir. Kalemliğe sığması gerekiyorsa ince bir kalem en fazla ne kadar uzun olabilir?

Çözüm. Kutudaki en uzun doğru parçası bir cisim köşegenidir. Uzunluğu şudur:
$$
\sqrt{8^2 + 4^2 + 1^2} = \sqrt{64 + 16 + 1} = \sqrt{81} = 9 \text{ cm}.
$$
9 cm'ye kadar uzunluktaki ince bir kalem sığar. Alt yüzün köşegeni yalnızca $\sqrt{80} \approx 8.94$ cm'dir, bu yüzden kalemin eğik durması gerekir.
:::

::: example ex:dist-room (Bir odadaki ip)
Bir oda 5 m uzunluğunda, 4 m genişliğinde ve 2.5 m yüksekliğindedir. Bir ip, zeminin bir köşesinden tavanın karşılıklı köşesine düz gidiyor. İp ne kadar uzundur?

Çözüm. İp bir cisim köşegenidir, bu yüzden uzunluğu şudur:
$$
\sqrt{5^2 + 4^2 + 2.5^2} = \sqrt{25 + 16 + 6.25} = \sqrt{47.25} \approx 6.87 \text{ m}.
$$
:::

Ayrıtı $s$ olan bir küpün cisim köşegeni $\sqrt{s^2 + s^2 + s^2} = \sqrt{3s^2} = s\sqrt{3}$'tür. Örneğin ayrıtı 10 cm olan bir küpün cisim köşegeni $10\sqrt{3} \approx 17.3$ cm'dir.

::: pitfall pit:dist-face-diagonal (Yüz köşegeni cisim köşegeni değildir)
Bir öğrenci, 8 cm × 4 cm × 1 cm boyutlarındaki bir kutunun köşegenini $\sqrt{8^2 + 4^2} \approx 8.94$ cm diye buluyor. Bu, bir yüzün köşegenidir ve yalnızca iki ayrıtı kullanır. Cisim köşegeni üç ayrıtın hepsini kullanır ve daha uzundur.
:::

## Üç koordinatlı noktalar

Uzayda bir noktanın yerini vermek için, $O$ orijininden geçen ve her biri diğer ikisine dik olan üç eksen kullanırız. Bir noktanın üç koordinatı vardır, $(x, y, z)$: ilk ikisi zemindeki yeri, üçüncüsü yüksekliği verir. @fig:dist-space, $P(2, 3, 6)$ noktasını, eksenler boyunca ayrıtları 2, 3 ve 6 olan bir kutunun köşesi olarak gösteriyor.

::: figure fig:dist-space {fig=s12-dist-space width=0.4}
Bir kutunun üç ayrıtı boyunca uzanan $x$, $y$ ve $z$ eksenleri. $P$ köşesinin koordinatları $(2, 3, 6)$'dır ve $OP$ cisim köşegeninin uzunluğu 7'dir.
:::

$OP$ doğru parçası bu kutunun bir cisim köşegenidir, bu yüzden @thm:dist-space-diagonal şunu verir:
$$
OP = \sqrt{2^2 + 3^2 + 6^2} = \sqrt{4 + 9 + 36} = \sqrt{49} = 7 .
$$
Aynı biçimde $P(x, y, z)$ noktasının orijine uzaklığı $\sqrt{x^2 + y^2 + z^2}$'dir. Bu, bir kare fazlasıyla @prop:dist-origin sonucudur. Uzaydaki iki nokta arasındaki uzaklıkta da üç kare vardır: karşılık gelen koordinatları çıkarın, farkların karesini alın, toplayın ve karekökünü alın.

::: check chk:dist-space
1. Ayrıtları 2 cm, 6 cm ve 9 cm olan bir kutunun cisim köşegenini bulun.
2. Ayrıtı 4 cm olan bir küpün cisim köşegenini bulun. Tam değeri verin.
3. Orijinden $(2, -10, 11)$ noktasına olan uzaklığı bulun.
:::
