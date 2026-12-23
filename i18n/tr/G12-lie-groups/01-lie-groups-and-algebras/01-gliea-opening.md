---
title: "İki küçük dönme"
source: content/G12-lie-groups/01-lie-groups-and-algebras/01-gliea-opening.md
source_hash: "2dd93133"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A9, $I$'nın yakınındaki iki küçük matrisin komütatörünü ikinci mertebeye kadar açtı (@prop:lalg-group-commutator). Burada yeni olan, dört dönme için, bütün açılarda geçerli olan kesin bir formüldür.

Bir masanın üzerine bir kutu koyun. Onu $x$ ekseni çevresinde bir $t$ açısıyla, sonra $y$ ekseni çevresinde $t$ ile, sonra $x$ çevresinde $t$ ile geriye ve $y$ çevresinde $t$ ile geriye döndürün. Eksenler odada sabittir. Kutu ilk konumuna geri gelir mi?

$X = \hat{e}_1$, $Y = \hat{e}_2$ ve $Z = \hat{e}_3$, $\mathfrak{so}(3)$'ün üç eksene karşılık gelen matrisleri olsun. @prop:lgp-so3-cross gereğince $[X, Y] = Z$'dir. $x$ ve $y$ çevresinde $t$ ile yapılan dönmeler $R_x(t) = e^{tX}$ ve $R_y(t) = e^{tY}$'dir (@prop:lgp-rodrigues). İlk dönme sağda durur, dolayısıyla dört dönme birlikte şudur:
$$ P(t) = R_y(-t) \, R_x(-t) \, R_y(t) \, R_x(t) . $$ {#eq:gliea-four-turns}

::: proposition prop:gliea-four-turns (Dört dönmenin açısı) {lean="none: the statement uses the angle of a rotation of space, which this library has not defined yet"}
$0 \le t \le \pi$ için $P(t)$, bir eksen çevresinde
$$ \theta(t) = 4 \arcsin\big( \sin^2 \tfrac{t}{2} \big) $$ {#eq:gliea-angle}
açısıyla yapılan bir dönmedir ve $S(t)$, $0 \le t \le 1$ için sınırlı olmak üzere $P(t) = I - t^2 [X, Y] + t^3 S(t)$'dir.
:::

::: proof
$c = \cos \frac t2$, $s = \sin \frac t2$, $p = c + s\mathbf{i}$ ve $q = c + s\mathbf{j}$ koyun. @thm:lgp-su2-so3 gereğince $R_x(t) = \rho(p)$ ve $R_y(t) = \rho(q)$'dur, dolayısıyla $P(t) = \rho(\bar q \bar p q p)$'dir. Şimdi
$$ pq = c^2 + cs\,\mathbf{i} + cs\,\mathbf{j} + s^2 \mathbf{k} , \qquad qp = c^2 + cs\,\mathbf{i} + cs\,\mathbf{j} - s^2 \mathbf{k} . $$
$\bar q \bar p q p = \overline{pq} \, qp$'nin gerçek kısmı, $pq$ ile $qp$'nin $\mathbb{R}^4$'teki standart iç çarpımıdır. $(c^2 + s^2)^2 = 1$ olduğundan bu, $c^4 + 2c^2s^2 - s^4 = 1 - 2s^4$'tür. Öte yandan @thm:lgp-su2-so3, $\theta$ açılı bir dönmeye $\cos \frac\theta2 = 1 - 2\sin^2\frac\theta4$ gerçek kısmını verir. Demek ki $0$ ile $2\pi$ arasındaki bir $\theta$ için $\sin\frac\theta4 = s^2$'dir.

İkinci iddia için @prop:lalg-group-commutator önermesinde $X$ ve $Y$'nin yerine $-Y$ ve $-X$ koyun. İkinci dereceden terim $[-Y, -X] = [Y, X] = -[X, Y]$'dir.
:::

$\sin^2\frac t2 = \frac{t^2}{4} - \frac{t^4}{48} + \cdots$ olduğundan açı $\theta(t) = t^2 - \frac{t^4}{12} + \cdots$'dır. @fig:gliea-commutator içindeki resim onu $t^2$ ile karşılaştırır.

::: figure fig:gliea-commutator {fig=g12-gliea-commutator width=0.85}
Dört dönmenin $\theta(t)$ açısının, her bir dönmenin $t$ açısına göre grafiği (düz çizgi) ve $t^2$ parabolü (kesikli çizgi); ikisi de derece cinsindendir. Küçük $t$ için iki eğri uyuşur. $t = 90^\circ$'de açı $120^\circ$'dir, parabol ise $141.4^\circ$ verir.
:::

::: example ex:gliea-four-turns (Küçük dönmeler ve çeyrek dönmeler)
$t = 0.1$ için @eq:gliea-angle, $\theta = 0.00999$ verir; bu $0.5725^\circ$'dir. Şu çarpımın
$$ R_y(-0.1) \, R_x(-0.1) \, R_y(0.1) \, R_x(0.1) $$
dönme vektörü (eksen çarpı açı) $(0.0005, -0.0005, -0.00997)$'dir. Bu, $-[X, Y]/100$'ün $(0, 0, -0.01)$ vektörüne yakındır. Demek ki kutu yaklaşık yarım derece döner ve düşey eksen çevresinde geriye doğru döner.

$t = 90^\circ$ için $\sin^2 45^\circ = \frac12$ ve $\theta = 4 \cdot 30^\circ = 120^\circ$'dir. Çarpım $e_1 \mapsto -e_2$, $e_2 \mapsto e_3$, $e_3 \mapsto -e_1$ gönderimini yapar. Bu, düşey eksenden uzak olan $(1, -1, -1)$ köşegeni çevresinde bir tam turun üçte biridir.
:::

::: pitfall pit:gliea-moving-axes
Eksenler kutuya sabitlenmişse ve onunla birlikte dönüyorsa her yeni dönme sağda durur. O zaman çarpım $R_x(t) R_y(t) R_x(-t) R_y(-t) = I + t^2[X, Y] + \cdots$'dır ve kutu düşey eksen çevresinde ileriye doğru döner. Bir parantezdeki işaret hatası çoğu zaman sıranın böyle değişmesinden gelir.
:::

Örneğin iki parçası iki farklı soru sorar. [[lie-algebra-of-group|Lie cebirinin]] parantezi vardır ve parantez küçük dönmelerin etkisini verir. Büyük dönmelerin etkisinin ne kadarını bilir? Bölüm 2 cevabın birinci parçasını verir: $e$'nin yakınında parantez bütün çarpımı belirler. Bölüm 4 ikinci parçayı verir: geriye kalan, grubun bir uzay olarak biçimidir. Bu bölüm ikisini de hazırlar. İncelediğimiz grupları toplar ve bir gruptan Lie cebirine nasıl geçileceğini ve oradan grup hakkındaki olgulara nasıl geri dönüleceğini gösterir.

::: check chk:gliea-opening
1. $t = 180^\circ$ için $P(t)$'yi formül kullanmadan bulun ve @eq:gliea-angle ile karşılaştırın.
2. $t = 60^\circ$ için kutu hangi açıyla döner?
3. Kutunun en çok bir derece dönmesi isteniyorsa $t$ en çok ne kadar büyük olabilir?
:::
