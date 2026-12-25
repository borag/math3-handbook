---
title: Uzayda düzlem alanları
source: content/G4-manifolds/11-frobenius/01-frb-plane-fields.md
source_hash: "eb6c4d30"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{R}^3$ uzayının her $(x, y, z)$ noktasında, $dz(v) = 0$ koşulunu sağlayan $v$ vektörlerinin düzlemini, yani yatay düzlemi alın. Bu düzlemler birbirine uyar: noktadan geçen $z = c$ yüzeyinin teğet düzlemleri bunlardır. Şimdi $(dz - y \, dx)(v) = 0$ koşulunu sağlayan $v$ vektörlerinin düzlemini alın. Bu düzlem $\partial/\partial y$ ve $\partial/\partial x + y \, \partial/\partial z$ vektörlerini içerir. $x$ ekseni boyunca yataydır. $y$ eksenine paralel bir doğru boyunca ise döner ve $x$ yönündeki eğimi $y$'dir. @fig:frb-contact içindeki resim iki doğruyu da gösteriyor. Bu kısımda hangi düzlem alanlarının yüzeyler halinde birbirine uyduğunu soruyoruz.

::: figure fig:frb-contact {fig=g4-frb-contact width=1.0}
$\ker(dz - y \, dx)$ düzlemleri. (a) $y = 0$ olan $x$ ekseni boyunca bütün düzlemler yataydır. (b) $y$ eksenine paralel $x = 0$, $z = 0$ doğrusu boyunca, $(0, y, 0)$ noktasındaki düzlem $\partial/\partial y$ vektörünü içerir ve $x$ yönündeki eğimi $y$'dir. $y$ büyüdükçe doğru etrafında döner ve hiçbir zaman düşey olmaz.
:::

## Distribüsyonlar

::: definition def:frb-distribution (Distribüsyon)
$M$, $n$ boyutlu bir pürüzsüz manifold olsun ve $1 \le k \le n$ olsun. Her $p \in M$ noktasında $k$ boyutlu bir $\mathcal{D}_p \subseteq T_pM$ doğrusal alt uzayının, aşağıdaki anlamda pürüzsüz olan bir seçimine $M$ üzerinde $k$ rankında bir **teğet distribüsyon** (distribution on a manifold) denir. $M$'nin her noktasının bir $U$ komşuluğu ve $U$ üzerinde, her $q \in U$ için $\mathcal{D}_q$'nun bir tabanı olan $X_1, \dots, X_k$ pürüzsüz vektör alanları vardır. Bu alanlar $\mathcal{D}$'nin bir yerel çatısıdır. Bir $U$ açık kümesi üzerinde tanımlı bir $X$ vektör alanı, her $q \in U$ için $X_q \in \mathcal{D}_q$ ise $\mathcal{D}$ içinde yer alır.
:::

::: lean def:frb-distribution
:::

$\mathcal{D}_p$ uzaylarının birleşimi, @sec:vbd-constructions kısmındaki gibi, $TM$'nin $k$ rankında bir altdemetidir ve $TM$'nin her altdemeti bu yolla ortaya çıkar. Rankı $1$ olan bir distribüsyon bir doğru alanıdır, rankı $2$ olan bir distribüsyon ise bir düzlem alanıdır. Bu sözcüğün analizdeki dağılımlarla bir ilgisi yoktur.

Bu bölümün örnekleri vektör alanlarından ve $1$-formlardan gelir. Hiç sıfırı olmayan bir $X$ vektör alanı, rankı $1$ olan bir distribüsyonu gerer. $\theta$, $M$ üzerinde hiç sıfırı olmayan bir $1$-form olsun. O zaman $\ker\theta$, rankı $n - 1$ olan bir distribüsyondur. Bunu görmek için $p$ noktasındaki bir haritada $\theta = a_1 dx^1 + \dots + a_n dx^n$ yazın. Bir $a_i(p)$ sıfırdan farklıdır, örneğin $a_n(p) \ne 0$, ve o zaman $p$ yakınında $a_n \ne 0$ olur. Şu alanlar
$$ X_i = \frac{\partial}{\partial x^i} - \frac{a_i}{a_n} \frac{\partial}{\partial x^n} , \qquad 1 \le i \le n - 1 , $$ {#eq:frb-kernel-frame}
bağımsızdır, çünkü ilk $n - 1$ bileşenleri $\partial/\partial x^i$ vektörünün bileşenleridir, ve $\theta(X_i) = 0$ olur. Dolayısıyla bunlar $\ker\theta$'nın bir yerel çatısıdır. Aynı akıl yürütme, $m$ bağımsız $1$-formun ortak çekirdeğinin rankı $n - m$ olan bir distribüsyon olduğunu gösterir. Her noktanın yakınında, bu formların katsayı matrisinin bir $m \times m$ minörü tersinirdir ve Cramer kuralı yukarıdaki gibi bir çatı verir.

::: example ex:frb-four-fields (Dört düzlem alanı)
1. $\mathbb{R}^3$ üzerinde $\ker dz$'nin global çatısı $\partial/\partial x$, $\partial/\partial y$'dir.
2. $\mathbb{R}^3$ üzerinde $\ker(dz - y \, dx)$'nin, @eq:frb-kernel-frame ile verilen global çatısı şudur:
$$ X = \frac{\partial}{\partial x} + y \frac{\partial}{\partial z} , \qquad Y = \frac{\partial}{\partial y} . $$ {#eq:frb-contact-frame}
3. $\mathbb{R}^3 \setminus \{0\}$ üzerinde $\mathcal{D}_p = p^\perp$ düzlemi, $x \, dx + y \, dy + z \, dz$ formunun çekirdeğidir ve $p$'den geçen, $0$ merkezli kürenin teğet düzlemidir. Her noktanın yakınında @prop:vff-rotation-brackets önermesindeki $L_x$, $L_y$, $L_z$ dönme alanlarından ikisi bağımsızdır ve bir yerel çatıdır.
4. $S^3$ üzerinde $\mathcal{H}_q$, @eq:vbd-s3-frame içindeki $X_2(q)$ ve $X_3(q)$ vektörlerinin gerdiği uzay olsun. Bu, $T_qS^3$ içinde Hopf alanı $X_1$'e, yani $q$'dan geçen Hopf dönüşümü çemberine ortogonal olan düzlemdir.
:::

## Doğrular ve düzlemler

Bir doğru alanı her zaman eğriler halinde birbirine uyar. $\mathcal{D}$'nin rankı $1$ olsun ve $p$ yakınında $X$ bir yerel çatı olsun. Akış kutusu teoremi (@thm:vff-flow-box) gereğince $p$ noktasında, $X = \partial/\partial x^1$ olan bir harita vardır. $x^2, \dots, x^n$ sabit olan doğrular o zaman teğet doğruları $\mathcal{D}$ olan eğrilerdir.

Bir düzlem alanı yüzeyler halinde birbirine uymayabilir. $0$'dan geçen bir $S$ yüzeyinin teğet düzlemlerinin $\ker(dz - y \, dx)$ düzlemleri olduğunu varsayın. Bu düzlemler $\partial/\partial z$ vektörünü içermez, bu yüzden $(x, y, z) \mapsto (x, y)$ izdüşümü $S$'nin her teğet düzleminde birebirdir. Ters fonksiyon teoremi gereğince $S$, $0$ yakınında $z = u(x, y)$ pürüzsüz fonksiyonunun grafiğidir. Teğet düzlemleri $dz - u_x dx - u_y dy$ formunun çekirdekleridir, bu yüzden $u_x = y$ ve $u_y = 0$ olur. O zaman $u_{xy} = 1$ ve $u_{yx} = 0$ bulunur. Bu, ikinci türevlerin simetrisiyle çelişir. Dolayısıyla bir noktanın yakınında bile bu düzlemlere teğet bir yüzey yoktur.

Düzlemlere teğet eğriler de aynı engeli gösterir. $0$'dan $x$ ekseni boyunca $(a, 0, 0)$ noktasına, oradan $\partial/\partial y$ boyunca $(a, b, 0)$ noktasına gidin. İki eğri de düzlemlere teğettir, çünkü birincisinde $dz = y \, dx = 0$, ikincisinde $dz = 0$ olur. Şimdi önce $(0, b, 0)$ noktasına, sonra $X$ boyunca gidin. Bu eğri üzerinde $y = b$ ve $dz = b \, dx$ olur, bu yüzden eğri $(a, b, ab)$ noktasında biter. $0$'dan geçen ve düzlemlere teğet olan bir yüzey her iki eğriyi de içermek zorunda olurdu. İki uç aynı $(a, b)$ noktasının üzerinde durur ve yükseklikleri dikdörtgenin alanı olan $ab$ kadar farklıdır.

::: check chk:frb-plane-fields
1. $\mathbb{R}^3$ üzerinde $\ker(dz - x \, dy)$'nin bir global çatısını verin.
2. $\partial/\partial z$ vektörünün hiçbir noktada $\ker(dz - y \, dx)$ içinde yer almadığını gösterin. Hangi düşey vektörler bu uzayda yer alır?
3. @eq:vbd-s3-frame içindeki $X_2(q)$ ve $X_3(q)$ vektörlerinin $X_1(q)$'ya ve $q$'ya ortogonal olduğunu gösterin.
:::
