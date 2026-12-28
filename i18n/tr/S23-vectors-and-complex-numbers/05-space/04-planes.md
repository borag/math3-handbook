---
title: Düzlemler
source: content/S23-vectors-and-complex-numbers/05-space/04-planes.md
source_hash: "ecfb354b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir inşaatçı, masa yüzeyinin yatay olup olmadığını çekül ile kontrol eder. Çekülün ipi yüzeye dik olduğunda yüzey yataydır. Bu, Bölüm 4, Kısım 2'deki fikrin bir boyut yukarısıdır. Orada bir nokta ve bir normal vektör, düzlemde bir doğruyu belirliyordu. Burada bir nokta ve bir normal vektör, uzayda bir düzlemi belirler.

## Düzlemin denklemi

Geometriden bir bilgiyi alıyoruz. $A$ bir nokta, $\mathbf{n}$ de sıfırdan farklı bir vektör olsun. $\overrightarrow{AP}$ vektörü $\mathbf{n}$'ye dik olan $P$ noktaları, $A$ ile birlikte bir [[plane>]] oluşturur: $A$'dan geçen ve $\mathbf{n}$'ye dik olan düzlem. $\mathbf{n}$'ye düzlemin bir [[normal-vector>|normal vektörü]] denir. $A$'dan geçen ve $\mathbf{n}$ boyunca uzanan bir çekül, düzlemin $A$'dan geçen her doğrusuna diktir.

::: proposition prop:space-plane-equation (Düzlemin denklemi)
$A$ bir nokta ve $\mathbf{n} = (n_1, n_2, n_3)$ sıfırdan farklı bir vektör olsun. Bir $P$ noktası, ancak ve ancak şu eşitlik sağlanıyorsa $A$'dan geçen ve normal vektörü $\mathbf{n}$ olan düzlemin üzerindedir:
$$ \mathbf{n} \cdot (\mathbf{p} - \mathbf{a}) = 0. $$ {#eq:space-plane}
$\mathbf{p} = (x, y, z)$ ve $c = \mathbf{n} \cdot \mathbf{a}$ ile bu, $n_1 x + n_2 y + n_3 z = c$ denklemidir. Tersine, sıfırdan farklı her $\mathbf{n}$ ve her $c$ sayısı için $n_1 x + n_2 y + n_3 z = c$ olan noktalar, normal vektörü $\mathbf{n}$ olan bir düzlem oluşturur.
:::

::: proof
İlk kısım geometriden aldığımız bilgidir: @prop:space-angle gereğince $\overrightarrow{AP} = \mathbf{p} - \mathbf{a}$ vektörü ancak ve ancak iç çarpım $0$ ise $\mathbf{n}$'ye diktir. $P = A$ için de iç çarpım $0$'dır. Bileşenlerle $\mathbf{n} \cdot \mathbf{p} = n_1 x + n_2 y + n_3 z$ olur, bu yüzden @eq:space-plane eşitliği $n_1 x + n_2 y + n_3 z = \mathbf{n} \cdot \mathbf{a} = c$ biçiminde okunur.

Karşıtı için $\mathbf{n} \cdot \mathbf{a} = c$ olan bir $A$ noktası bulun. $\mathbf{n}$'nin bir bileşeni $0$ değildir, örneğin $n_1$. O zaman $A = (c / n_1, 0, 0)$ işe yarar, diğer durumlar da aynıdır. Bu durumda $\mathbf{n} \cdot \mathbf{p} = c$ denklemi $\mathbf{n} \cdot \mathbf{p} = \mathbf{n} \cdot \mathbf{a}$ olur, bu da @eq:space-plane eşitliğidir. İlk kısma göre bu denklemin noktaları, $A$'dan geçen ve normali $\mathbf{n}$ olan düzlemi oluşturur.
:::

::: lean prop:space-plane-equation
:::

@fig:space-plane-normal, bir düzlemin bir parçasını normal vektörüyle birlikte gösteriyor. Düzlemde olduğu gibi, normal vektörü denklemden okursunuz: $2x - y + 3z = 6$ düzleminin normali $(2, -1, 3)$'tür.

::: figure fig:space-plane-normal {fig=s23-space-plane-normal width=0.55}
$A$'dan geçen ve normal vektörü $\mathbf{n}$ olan bir düzlem. Düzlemin her $P$ noktası için $\overrightarrow{AP}$ vektörü $\mathbf{n}$'ye diktir.
:::

::: example ex:space-plane-intercepts
$2x + 3y + 6z = 12$ düzlemi $x$ eksenini $y = z = 0$ olan yerde, yani $(6, 0, 0)$ noktasında keser. Aynı biçimde $y$ eksenini $(0, 4, 0)$ noktasında, $z$ eksenini $(0, 0, 2)$ noktasında keser. Bu üç nokta, düzlemin hızlı bir çizimini verir (@fig:space-plane-intercepts). Bir normal vektör $(2, 3, 6)$'dır ve uzunluğu $\sqrt{4 + 9 + 36} = 7$'dir.
:::

::: figure fig:space-plane-intercepts {fig=s23-space-plane-intercepts width=0.55}
$2x + 3y + 6z = 12$ düzlemi üç ekseni $(6, 0, 0)$, $(0, 4, 0)$ ve $(0, 0, 2)$ noktalarında keser. Renkli üçgen, düzlemin üç koordinat düzleminin önünde kalan parçasıdır. Eksenlerin kesik çizgiyle çizilen parçaları onun arkasında kalır.
:::

::: pitfall pit:space-equation-is-plane (Uzayda birinci dereceden bir denklem bir düzlem gösterir)
Düzlemde $x = 2$ bir doğrudur. Uzayda $x = 2$ bir düzlemdir: $(2, y, z)$ biçimindeki bütün noktalar, $yz$ düzlemine paralel bir duvar. Aynı biçimde $y = 3x$, uzayda bir doğru değil düşey bir düzlemdir, çünkü $z$ her değeri alabilir. Bir denklemi çizmeden önce düzlemde mi yoksa uzayda mı çalıştığınızı sorun.
:::

Bir doğru üzerinde olmayan $A$, $B$ ve $C$ noktalarından geçen düzlemin normal vektörü hem $\overrightarrow{AB}$ hem de $\overrightarrow{AC}$ vektörüne dik olmalıdır. Yani iki denklemi sağlar ve bunları elle çözebilirsiniz (@exr:space-plane-normal). A1 Doğrusal Cebir kitabında vektörel çarpım böyle bir normali tek adımda verir.

## Bir doğrunun düzlemi kestiği yer

Doğrunun @eq:space-line parametrik denklemlerini düzlemin denkleminde yerine koyun. Bu, Bölüm 4'teki @ex:line-meet-normal örneğinde olduğu gibi $t$ için bir denklem verir.

::: example ex:space-line-meets-plane
$\mathbf{r} = (1, 1, 0) + t(1, 1, 2)$ doğrusu $x - y + 2z = 4$ düzlemini nerede keser? $x = 1 + t$, $y = 1 + t$ ve $z = 2t$ değerlerini denklemde yerine koyun:
$$ (1 + t) - (1 + t) + 4t = 4, \qquad t = 1. $$
Kesim noktası $(2, 2, 2)$'dir (@fig:space-line-plane).
:::

::: figure fig:space-line-plane {fig=s23-space-line-plane width=0.55}
$\mathbf{r} = (1, 1, 0) + t(1, 1, 2)$ doğrusu, $x - y + 2z = 4$ düzleminden $t = 1$ olan $(2, 2, 2)$ noktasında geçer. Doğrunun kesik çizgiyle çizilen parçası düzlemin arkasında kalır.
:::

$t$ için denklem her zaman $(\mathbf{n} \cdot \mathbf{d})\,t = c - \mathbf{n} \cdot \mathbf{a}$ biçimindedir. $\mathbf{n} \cdot \mathbf{d} \ne 0$ ise tek bir çözüm vardır ve doğru düzlemden geçer. $\mathbf{n} \cdot \mathbf{d} = 0$ ise doğrultu düzlem boyuncadır. O zaman $A$ düzlemdeyse doğru düzlemin içindedir, değilse düzlemle ortak noktası yoktur.

## Bir noktanın düzleme uzaklığı

Bölüm 4'teki, bir noktanın bir doğruya uzaklığını veren formülün uzayda bir eşi vardır. İspat aynıdır, yalnızca üç bileşenle yapılır.

::: theorem thm:space-distance-plane (Bir noktanın düzleme uzaklığı)
$\Pi$, $\mathbf{n} \ne \mathbf{0}$ olmak üzere $n_1 x + n_2 y + n_3 z = c$ düzlemi ve $P = (x_0, y_0, z_0)$ olsun. $P$'nin $\Pi$'ye uzaklığı, yani $P$'den $\Pi$'nin bir noktasına olan en küçük uzaklık şudur:
$$ \frac{|n_1 x_0 + n_2 y_0 + n_3 z_0 - c|}{\sqrt{n_1^2 + n_2^2 + n_3^2}} = \frac{|\mathbf{n} \cdot \mathbf{p} - c|}{\lVert \mathbf{n} \rVert}. $$ {#eq:space-distance-plane}
:::

::: proof
$k = (\mathbf{n} \cdot \mathbf{p} - c) / (\mathbf{n} \cdot \mathbf{n})$ alın ve $F$, $\mathbf{f} = \mathbf{p} - k\mathbf{n}$ olan nokta olsun. O zaman $\mathbf{n} \cdot \mathbf{f} = \mathbf{n} \cdot \mathbf{p} - k\,\mathbf{n} \cdot \mathbf{n} = c$ olur, yani $F$ noktası $\Pi$ üzerindedir. $\Pi$'nin her $Q$ noktası için $\mathbf{n} \cdot \mathbf{q} = c$ olduğundan şu eşitlik geçerlidir:
$$ \overrightarrow{FP} \cdot \overrightarrow{FQ} = k\mathbf{n} \cdot (\mathbf{q} - \mathbf{f}) = k(c - c) = 0. $$
$PFQ$ üçgeninin $F$'deki açısı diktir ve $PQ^2 = PF^2 + FQ^2 \ge PF^2$ olur. Böylece uzaklık $PF = |k| \, \lVert \mathbf{n} \rVert = |\mathbf{n} \cdot \mathbf{p} - c| / \lVert \mathbf{n} \rVert$ değerine eşittir.
:::

::: lean thm:space-distance-plane
:::

Yukarıdaki kutu, teoremi Lean ispat yardımcısının ifade ettiği biçimde gösterir.

İspattaki $F$ noktası, $P$'den düzleme inen dikmenin ayağıdır. $P$'den normal boyunca yürüyerek ona ulaşırsınız.

::: example ex:space-distance-plane
$P = (3, 3, 3)$ noktasının $-x + 2y + 2z = 0$ düzlemine uzaklığını bulun. Burada $\mathbf{n} = (-1, 2, 2)$ vektörünün uzunluğu 3'tür ve $\mathbf{n} \cdot \mathbf{p} = -3 + 6 + 6 = 9$ olur. Böylece uzaklık $9 / 3 = 3$'tür. İspatta $k = 9 / 9 = 1$ ve dikme ayağı $F = (3, 3, 3) - (-1, 2, 2) = (4, 1, 1)$ olur. Kontrol edin: $-4 + 2 + 2 = 0$, yani $F$ düzlemin üzerindedir (@fig:space-plane-distance).
:::

::: figure fig:space-plane-distance {fig=s23-space-plane-distance width=0.55}
$P = (3, 3, 3)$ noktasının $-x + 2y + 2z = 0$ düzlemine uzaklığı, $\mathbf{n} = (-1, 2, 2)$ normali boyunca ölçülür. Dikme ayağı $F = (4, 1, 1)$'dir ve $PF = 3$'tür.
:::

::: check chk:planes
1. $(1, 2, 3)$ noktasından geçen ve normali $(2, 0, -1)$ olan düzlemin denklemini yazın.
2. $x + 2y + 4z = 8$ düzlemi üç ekseni nerede keser?
3. Orijinin $2x - y + 2z = 9$ düzlemine uzaklığını bulun.
4. $\mathbf{r} = (1, 0, 0) + t(1, 1, 1)$ doğrusu $x - 2y + z = 5$ düzlemini keser mi?
:::
