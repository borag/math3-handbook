---
title: Maksimal çözümler
source: content/N4-ordinary-differential-equations/03-existence-uniqueness/03-exu-maximal.md
source_hash: "d3173ab5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yerel teorem, bir kutuya bağlı olan bir aralıkta çözüm verir. Daha büyük bir kutu ya da çözümün daha sonraki bir noktası çevresindeki bir kutu daha uzun bir aralık verir. Bu kısım bütün bu parçaları, mümkün olan en büyük aralıkta tek bir çözümde toplar. Bu kısım boyunca $\mathbf{f} \colon U \to \mathbb{R}^n$ sürekli ve $\mathbf{x}$'e göre yerel Lipschitz'tir.

## Yapıştırma

::: lemma lem:exu-gluing (Çözümler yapışır)
$\mathbf{x}$ ve $\mathbf{y}$, @eq:exu-system denkleminin sırasıyla $J_1$ ve $J_2$ aralıklarındaki çözümleri olsun ve bir $\tau \in J_1 \cap J_2$ için $\mathbf{x}(\tau) = \mathbf{y}(\tau)$ olsun. O zaman $J_1 \cup J_2$ üzerinde $J_1$ içinde $\mathbf{z} = \mathbf{x}$ ve $J_2$ içinde $\mathbf{z} = \mathbf{y}$ olan $\mathbf{z}$ dönüşümü iyi tanımlıdır ve bir çözümdür.
:::

::: proof
@lem:exu-uniqueness gereğince $J_1 \cap J_2$ üzerinde $\mathbf{x} = \mathbf{y}$ olur, dolayısıyla $\mathbf{z}$ iyi tanımlıdır. İki aralık kesiştiği için $J_1 \cup J_2$ bir aralıktır. $\mathbf{x}_0 = \mathbf{z}(\tau)$ olsun ve $t \in J_1 \cup J_2$ alalım. $t \in J_1$ ise $\tau$ ile $t$ arasındaki aralık $J_1$ içinde kalır. Orada $\mathbf{z} = \mathbf{x}$ olur ve $\mathbf{x}$ için integral denklemi şunu verir:
$$ \mathbf{z}(t) = \mathbf{x}_0 + \int_\tau^t \mathbf{f}(s, \mathbf{z}(s)) \, ds . $$
$t \in J_2$ ise aynısı $\mathbf{y}$ ile geçerlidir. Yani $\mathbf{z}$, $J_1 \cup J_2$ üzerinde integral denklemini sağlar. $\tau$ ile bir $t$ noktası arasındaki her aralıkta $\mathbf{z}$, $\mathbf{x}$'e ya da $\mathbf{y}$'ye eşittir, dolayısıyla orada süreklidir. Bu yüzden $J_1 \cup J_2$ üzerinde süreklidir. @lem:ode-integral-equation gereğince $\mathbf{z}$ bir çözümdür.
:::

@fig:exu-gluing içindeki resim, lemmayı Bölüm 1'in süregelen örneği olan $y' = y^2 - t$ için gösterir. Kesişen aralıklardaki iki çözüm $t = 0$'da aynı değeri alır ve birlikte aralıkların birleşiminde bir çözüm verir.

::: figure fig:exu-gluing {fig=n4-exu-gluing width=0.75}
$y(0) = 0.5$ olan $y' = y^2 - t$ denkleminin iki çözümü: biri $[-2, 0.5]$ üzerinde (mavi, düz), biri $[-0.5, 4]$ üzerinde (turuncu, kesikli). Eksenin altındaki çubuklar iki aralığı gösterir. Boyalı $[-0.5, 0.5]$ kesişiminde çözümler aynıdır ve birlikte $[-2, 4]$ üzerinde tek bir çözüm oluşturur.
:::

## Maksimal çözüm

::: definition def:exu-maximal (Maksimal çözüm)
$J$ üzerinde $\mathbf{x}$ ile aynı olan ve bir $\tilde J \supsetneq J$ aralığında tanımlı hiçbir çözüm yoksa, @eq:exu-system denkleminin $\mathbf{x} \colon J \to \mathbb{R}^n$ çözümüne **maksimal çözüm** (maximal solution) denir. Bu durumda çözümün tanımlı olduğu $J$ aralığına **maksimal aralık** (maximal interval) denir.
:::

::: lean def:exu-maximal
:::

Yani maksimal bir çözüm genişletilemez. Sonraki teorem, $U$'nun her noktasının tek bir maksimal çözümün grafiği üzerinde olduğunu ve bu noktadan geçen diğer her çözümün onun bir parçası olduğunu söyler.

::: theorem thm:exu-maximal (Maksimal çözüm)
$\mathbf{f}$, $U$ açık kümesi üzerinde sürekli ve $\mathbf{x}$'e göre yerel Lipschitz olsun ve $(t_0, \mathbf{x}_0) \in U$ olsun. O zaman:

1. $\mathbf{x}(t_0) = \mathbf{x}_0$ olan tek bir maksimal $\mathbf{x}$ çözümü vardır.
2. Maksimal aralığı açıktır: $J = (\omega_-, \omega_+)$ ve $-\infty \le \omega_- < t_0 < \omega_+ \le \infty$.
3. @eq:exu-system, @eq:exu-initial probleminin her çözümü, $\mathbf{x}$'in $J$'nin bir alt aralığına kısıtlamasıdır.
:::

::: proof
$J$, problemin bütün çözümlerinin aralıklarının birleşimi olsun. @thm:exu-picard-lindelof gereğince en az bir çözüm vardır, dolayısıyla $J$, $t_0$'ı içeren ve birden fazla noktası olan bir aralıktır. $t \in J$ için $\mathbf{x}(t) = \mathbf{y}(t)$ olsun; burada $\mathbf{y}$, problemin $t$'de tanımlı herhangi bir çözümüdür. Böyle iki çözüm $t_0$'da aynıdır, dolayısıyla @lem:exu-uniqueness gereğince $t$'de de aynıdır ve $\mathbf{x}$ iyi tanımlıdır.

Her $t \in J$ için problemin $t$'de tanımlı bir $\mathbf{y}$ çözümünü alın. Aralığı $t_0$ ile $t$'yi içerir ve aralarındaki aralıkta $\mathbf{x} = \mathbf{y}$ olur. Böylece $\mathbf{x}$, $t_0$ ile $J$'nin bir noktası arasındaki her aralıkta, dolayısıyla $J$ üzerinde süreklidir ve $t$'de @eq:exu-integral integral denklemini sağlar. @lem:ode-integral-equation gereğince $\mathbf{x}$, $J$ üzerinde bir çözümdür. Problemin her çözümünün aralığı $J$ içindedir ve orada $\mathbf{x}$ ile aynıdır. Bu, madde 3'tür.

$\mathbf{x}$ çözümü maksimaldir: $\mathbf{x}$ ile aynı olan ve daha büyük bir aralıkta tanımlı bir çözüm, problemin bir çözümü olurdu ve aralığı $J$ içinde kalırdı. Problemin ikinci bir maksimal çözümü madde 3 gereğince $\mathbf{x}$'in bir kısıtlamasıdır ve maksimal olduğu için $\mathbf{x}$'tir. Bu, madde 1'i ispatlar.

Madde 2 için $J$'nin sağ ucu olan $\omega_+$ noktasını içerdiğini varsayalım. O zaman $(\omega_+, \mathbf{x}(\omega_+)) \in U$ olur ve @thm:exu-picard-lindelof, $\mathbf{y}(\omega_+) = \mathbf{x}(\omega_+)$ olan bir $\mathbf{y}$ çözümünü $[\omega_+ - h, \omega_+ + h]$ üzerinde verir. @lem:exu-gluing gereğince $\mathbf{x}$ ve $\mathbf{y}$, problemin $J \cup [\omega_+, \omega_+ + h]$ üzerinde bir çözümüne yapışır ve bu aralık $J$'den büyüktür. Bu, $J$'nin tanımıyla çelişir. Sol uç da aynıdır.
:::

$\omega_-$ ve $\omega_+$ uçları başlangıç noktasına bağlıdır. Bunu göstermemiz gerektiğinde maksimal aralık için $J(t_0, \mathbf{x}_0)$ yazarız. Teorem, $U$'nun tamamı üzerinde bir fonksiyon verir: her noktadan tek bir maksimal çözüm geçer. İki maksimal çözümün grafikleri ya eşittir ya da ayrıktır, çünkü ortak bir nokta onları aynı başlangıç değer probleminin çözümleri yapar. Yani maksimal çözümlerin grafikleri, Bölüm 1'deki yön alanlarındaki çözümler gibi, kesişmeden $U$'yu doldurur.

::: example ex:exu-quadratic-maximal ($y' = y^2$ denkleminin maksimal çözümleri)
$U = \mathbb{R}^2$ üzerinde $y' = y^2$ ve $y(0) = c$ için değişkenlerine ayırma, $c \ne 0$ olduğunda $y = c/(1 - ct)$ verir. $c > 0$ için bu, $(-\infty, 1/c)$ üzerinde bir çözümdür ve $t \to 1/c$ iken sonsuza ıraksar, dolayısıyla $1/c$'nin ötesine sürdürülemez. Maksimal aralığı $(-\infty, 1/c)$'dir. $c < 0$ için maksimal aralık $(1/c, \infty)$'dir ve $c = 0$ için $y = 0$ çözümü $\mathbb{R}$ üzerinde yaşar. $c > 0$ için $c/(1 - ct)$ formülü $(1/c, \infty)$ üzerinde de bir fonksiyon tanımlar. Bu fonksiyon, örneğin $(2/c, -c)$ noktasından geçen farklı bir maksimal çözümdür.
:::

Örnek, bir çözümün formülünün yanıltabileceği iki yolu gösterir. Formül, aralığı ancak çözümün nerede durduğunu bulduktan sonra verir ve @pit:foe-general-solution içindeki uyarıda olduğu gibi iki maksimal çözümü tek bir ifadede birleştirebilir.

::: check chk:exu-maximal
1. $y' = -y^2$, $y(0) = 1$ probleminin maksimal çözümünü ve maksimal aralığını bulun.
2. $\mathbf{x}$, $(\omega_-, \omega_+)$ üzerinde maksimal bir çözüm olsun ve $t_1 \in (\omega_-, \omega_+)$ olsun. $\mathbf{x}$ neden $(t_1, \mathbf{x}(t_1))$ noktasından geçen maksimal çözüm de olur?
3. Bir maksimal aralık neden $(\omega_-, \omega_+]$ biçiminde olamaz?
:::
