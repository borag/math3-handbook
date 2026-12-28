---
title: Modül
source: content/S23-vectors-and-complex-numbers/07-complex-plane/02-modulus.md
source_hash: "e313be77"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$z = a + bi$ noktasının 0'a uzaklığı, Pisagor bağıntısına (@prop:coord-length) göre $\sqrt{a^2 + b^2}$'dir. Bu uzaklık, bir karmaşık sayının büyüklüğüdür.

::: definition def:plane-modulus (Modül)
$z = a + bi$ karmaşık sayısı için şu gerçek sayıya **modül** denir:
$$ |z| = \sqrt{a^2 + b^2}. $$
Bu sayı, $0$ noktasından $z$ noktasına olan uzaklıktır ve $(a, b)$ vektörünün [[length>|uzunluğudur]].
:::

::: lean def:plane-modulus
:::

Örneğin $|3 + 4i| = \sqrt{9 + 16} = 5$ (@fig:plane-modulus (a)), $|-5 + 12i| = 13$, $|-2i| = 2$ ve $|1 + i| = \sqrt{2}$. Bir $a = a + 0i$ gerçek sayısı için modül $\sqrt{a^2}$'dir, yani $a$'nın mutlak değeridir. Demek ki $z$ gerçek olduğunda $|z|$ sembolü eskisiyle aynı anlama gelir.

::: pitfall pit:plane-modulus-i (Kökün altında $i$ yoktur)
$|3 + 4i|$ ifadesi $\sqrt{3^2 + (4i)^2} = \sqrt{9 - 16}$ değildir. Formül, gerçek sayı olan 4'ü, yani sanal kısmı kullanır (@pit:cx-imaginary-part). Bir modül hiçbir zaman negatif değildir ve yalnızca $z = 0$ için 0'dır.
:::

Karmaşık sayılarda sıralama yoktur (@pit:cx-no-order), ama modülleri gerçek sayıdır ve onlarda sıralama vardır. Bu yüzden $|1 + 2i| < |3 + 4i|$ yazmak anlamlıdır: $1 + 2i$ noktası 0'a daha yakındır. Birçok sayının modülü aynıdır. $|z| = 5$ olan bütün noktalar, merkezi 0 ve yarıçapı 5 olan çember üzerindedir.

## Modülün kuralları

::: proposition prop:plane-modulus-rules (Modülün kuralları)
Bütün $z$ ve $w$ karmaşık sayıları için:

(a) $|z|^2 = z\overline{z}$;

(b) $|\overline{z}| = |z|$ ve $|-z| = |z|$;

(c) $|zw| = |z|\,|w|$;

(d) $w \ne 0$ ise $\left|\frac{z}{w}\right| = \frac{|z|}{|w|}$;

(e) $|\operatorname{Re} z| \le |z|$ ve $|\operatorname{Im} z| \le |z|$.
:::

::: proof
$z = a + bi$ olsun. (a) @prop:cx-conj-rules önermesinin (b) maddesi gereğince $z\overline{z} = a^2 + b^2 = |z|^2$. (b) $\overline{z} = a - bi$ ve $-z = -a - bi$ olur. $\pm a$ ve $\pm b$ sayılarının kareleri $a^2$ ve $b^2$'dir.

(c) (a) maddesi ve @prop:cx-conj-rules önermesinin (c) maddesi gereğince $|zw|^2 = zw\,\overline{zw} = z\overline{z}\,w\overline{w} = |z|^2 |w|^2$. $|zw|$ ve $|z|\,|w|$ negatif olmadığı için eşittirler.

(d) (c) maddesi gereğince $|w| \left|\frac{z}{w}\right| = \left|w \cdot \frac{z}{w}\right| = |z|$. $|w| > 0$ ile bölün.

(e) $a^2 \le a^2 + b^2$ ve $b^2 \le a^2 + b^2$. Karekök alın.
:::

::: lean prop:plane-modulus-rules
:::

\(c) kuralı iş kazandırır. Üssü açmadan $|(1 + 2i)^4| = |1 + 2i|^4 = (\sqrt{5})^4 = 25$. Kontrol edin: $(1 + 2i)^2 = -3 + 4i$ ve $(-3 + 4i)^2 = -7 - 24i$, ayrıca $\sqrt{49 + 576} = 25$. (d) kuralına göre $\left|\frac{3 + 4i}{5 - 12i}\right| = \frac{5}{13}$.

::: example ex:plane-sqrt
$8 - 6i$ sayısının kareköklerini bulun.

$(x + yi)^2 = 8 - 6i$ olsun. Kısımlar $x^2 - y^2 = 8$ ve $2xy = -6$ verir. (c) kuralı üçüncü bir denklem verir: $|x + yi|^2 = |8 - 6i| = 10$, yani $x^2 + y^2 = 10$. Toplayın ve çıkarın: $x^2 = 9$ ve $y^2 = 1$. $xy = -3 < 0$ olduğundan $x$ ve $y$ zıt işaretlidir. Karekökler $3 - i$ ve $-3 + i$'dir. Kontrol edin: $(3 - i)^2 = 9 - 6i - 1 = 8 - 6i$.
:::

@sec:quadratics kısmında söz verilen daha hızlı yol budur: modül $x^2 + y^2$ değerini hemen verir ve dördüncü dereceden bir denklem gerekmez.

## Uzaklık

$w$ noktasından $z$ noktasına giden ok, $z - w$ sayısının vektörüdür (Kısım 1). Uzunluğu, iki nokta arasındaki uzaklıktır. Demek ki $z = a + bi$ ve $w = c + di$ için iki nokta arasındaki uzaklık şudur:
$$ \text{uzaklık: } z \text{ ile } w = |z - w| = \sqrt{(a - c)^2 + (b - d)^2}. $$ {#eq:plane-distance}
Bu, Bölüm 2'deki uzaklık formülüdür (@eq:coord-distance). $|w - z| = |-(z - w)| = |z - w|$ olduğundan sıranın önemi yoktur.

::: figure fig:plane-modulus {fig=s23-plane-modulus width=0.85}
(a) $z = 3 + 4i$ sayısının modülü, dik kenarları 3 ve 4 olan bir dik üçgenin hipotenüsüdür. (b) $z = 1 + 4i$ ile $w = 5 + i$ arasındaki uzaklık $|z - w| = |-4 + 3i| = 5$'tir.
:::

## Üçgen eşitsizliği

$0$, $z$ ve $z + w$ noktaları, kenar uzunlukları $|z|$, $|w|$ ve $|z + w|$ olan bir üçgenin köşeleridir (@fig:plane-triangle). Bir üçgenin bir kenarı, diğer iki kenarın toplamından uzun değildir. Bölüm 1 bunu vektörler için söylemişti. Karmaşık sayılarla bunu hesapla ispatlayabiliriz.

::: theorem thm:plane-triangle (Üçgen eşitsizliği)
Bütün $z$ ve $w$ karmaşık sayıları için şu eşitsizlik geçerlidir:
$$ |z + w| \le |z| + |w|. $$ {#eq:plane-triangle}
Eşitlik ancak ve ancak $z = 0$ ise ya da bir $t \ge 0$ gerçek sayısı için $w = tz$ ise sağlanır.
:::

::: proof
@prop:plane-modulus-rules önermesinin (a) maddesi ve @prop:cx-conj-rules önermesinin (c) maddesi gereğince şu eşitlik geçerlidir:
$$ |z + w|^2 = (z + w)(\overline{z} + \overline{w}) = |z|^2 + |w|^2 + \overline{z}w + z\overline{w}. $$
$z\overline{w}$ sayısı $\overline{z}w$'nin eşleniğidir, bu yüzden son iki terim toplandığında $2\operatorname{Re}(\overline{z}w)$ olur. (e), (c) ve (b) kurallarına göre $\operatorname{Re}(\overline{z}w) \le |\overline{z}w| = |z|\,|w|$ olur. Böylece şu eşitsizliği buluruz:
$$ |z + w|^2 \le |z|^2 + |w|^2 + 2|z|\,|w| = (|z| + |w|)^2, $$
ve karekök almak @eq:plane-triangle eşitsizliğini verir. Eşitlik ancak ve ancak $\operatorname{Re}(\overline{z}w) = |\overline{z}w|$ ise, yani $\overline{z}w$ sayısı $s \ge 0$ olan bir gerçek sayı ise sağlanır. $z \ne 0$ ise $\overline{z}w = s$ eşitliğini $z$ ile çarpın: $|z|^2 w = sz$ olur, yani $t = \frac{s}{|z|^2} \ge 0$ için $w = tz$. Tersine, $t \ge 0$ iken $w = tz$ ise $\overline{z}w = t|z|^2 \ge 0$ olur.
:::

::: lean thm:plane-triangle
:::

::: figure fig:plane-triangle {fig=s23-plane-triangle width=0.8}
(a) $z = 3 + i$ ve $w = 1 + 2i$ için $|z + w| = 5$ kenarı, $|z| + |w| = \sqrt{10} + \sqrt{5} \approx 5.40$ toplamından kısadır. (b) $w = 2z$ için üçgen düzdür ve $|z + w| = |z| + |w|$ olur.
:::

::: example ex:plane-triangle
$|z| = 2$ olsun. $|z + 3 - 4i|$ en çok ve en az ne kadar olabilir?

@thm:plane-triangle gereğince $|z + (3 - 4i)| \le |z| + |3 - 4i| = 2 + 5 = 7$. Ayrıca $3 - 4i = (z + 3 - 4i) + (-z)$ olduğundan $5 \le |z + 3 - 4i| + 2$, yani $|z + 3 - 4i| \ge 3$ olur. İki sınıra da ulaşılır: $z = \frac{2}{5}(3 - 4i)$ için 7, $z = -\frac{2}{5}(3 - 4i)$ için 3 bulunur.
:::

::: remark rem:plane-dot (Çarpımın içindeki iç çarpım)
$z = a + bi$ ve $w = c + di$ olsun. O zaman şu eşitlik geçerlidir:
$$ \overline{z}w = (a - bi)(c + di) = (ac + bd) + (ad - bc)i. $$
Gerçek kısım $ac + bd$, $(a, b)$ ve $(c, d)$ vektörlerinin [[dot-product>|iç çarpımıdır]] (Bölüm 3). Demek ki $z \ne 0$ ve $w \ne 0$ sayılarının okları ancak ve ancak $\overline{z}w$ saf sanal ise diktir. Sanal kısım $ad - bc$, @eq:coord-parallel eşitliğindeki sayıdır, yani oklar ancak ve ancak $\overline{z}w$ gerçek ise paraleldir.
:::

::: check chk:plane-modulus
1. $|6 - 8i|$, $|-7|$, $|5i|$ ve $|2 + 3i|$ değerlerini hesaplayın.
2. $|(3 - 4i)^3|$ ve $\left|\frac{1 + i}{1 - i}\right|$ değerlerini açmadan hesaplayın.
3. $2 - i$ ile $-1 + 3i$ arasındaki uzaklığı bulun.
4. $2 + i$ ve $-1 + 2i$ sayılarının okları dik midir?
:::
