---
title: Uzayın dönmeleri
source: content/G2-classical-geometry/03-space-isometries/02-isp-rotations.md
source_hash: "4045f573"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir topu merkezi sabit kalacak biçimde tutun, onu önce bir yön çevresinde, sonra ikinci bir yön çevresinde döndürün. Top sonunda tek bir üçüncü yön çevresinde dönmüş olur. $0$'dan geçen iki doğru çevresindeki iki dönmenin bileşkesi, $0$'dan geçen bir doğru çevresinde bir dönmedir ve bu kısımda bunu ispatlıyoruz. Aracımız, bir ortogonal matrisin özvektörüdür.

::: theorem thm:isp-euler (Euler dönme teoremi) {lean="none: the proof is long and is left to a later pass"}
$SO(3)$ içindeki her $A$ matrisi, bir $\mathbf{u}$ birim vektörü ve $0 \le \theta \le \pi$ olan bir $\theta$ açısı için, $0$'dan geçen bir doğru çevresinde bir $R_{\mathbf{u}, \theta}$ dönmesidir. $A \ne I$ ise $A$'nın sabit bıraktığı vektörler tam olarak $\mathbf{u}$'nun katlarıdır.
:::

::: proof
Önce sabit bir vektör bulalım. $A^{\mathsf{T}} A = I$ olduğundan
$$A - I = A (I - A^{\mathsf{T}}) = A (I - A)^{\mathsf{T}}.$$
$\det A = 1$ ile determinant alalım: $\det(A - I) = \det(I - A) = (-1)^3 \det(A - I)$. Demek ki $\det(A - I) = 0$ ve $A\mathbf{u} = \mathbf{u}$ olan bir $\mathbf{u}$ birim vektörü vardır.

$\mathbf{u}$'ya dik vektörlerin oluşturduğu $\mathbf{u}^\perp$ düzlemi kendi içine gider: $x \cdot \mathbf{u} = 0$ ise $Ax \cdot \mathbf{u} = Ax \cdot A\mathbf{u} = x \cdot \mathbf{u} = 0$. $\mathbf{u}^\perp$ için $\mathbf{v} \times \mathbf{w} = \mathbf{u}$ olan bir $\mathbf{v}, \mathbf{w}$ ortonormal tabanı seçin. $\mathbf{v}, \mathbf{w}, \mathbf{u}$ tabanında $A$'nın matrisi şudur:
$$\begin{pmatrix} B & 0 \\ 0 & 1 \end{pmatrix},$$
burada $B$, $\det B = \det A = 1$ olan $2 \times 2$ bir ortogonal matristir. @prop:ipl-o2 gereğince $B$ bir $R_\theta$ dönme matrisidir, dolayısıyla $A = R_{\mathbf{u}, \theta}$. $\theta$, $(\pi, 2\pi)$ aralığındaysa $\mathbf{u}$ yerine $-\mathbf{u}$, $\theta$ yerine $2\pi - \theta$ alın. Böylece $0 \le \theta \le \pi$ olur.

$A \ne I$ ise $\theta \ne 0$ olur, dolayısıyla $R_\theta - I$ tersinirdir ve $A$, $\mathbf{u}^\perp$ içindeki sıfırdan farklı hiçbir vektörü sabit bırakmaz. $x$ vektörü $\mathbf{u}^\perp$ içinde olmak üzere $a\mathbf{u} + x$ sabit vektörü için $Ax = x$ olur, yani $x = 0$.
:::

::: definition def:isp-axis (Eksen ve açı)
$SO(3)$ içinde $A \ne I$ için, @thm:isp-euler içindeki $\mathbb{R}\mathbf{u}$ doğrusuna $A$'nın **dönme ekseni** (axis of rotation) denir ve $\theta$ onun açısıdır.
:::

::: lean def:isp-axis
:::

@fig:isp-euler içindeki resim bu türden bir dönmeyi gösterir. İspatın ikinci bir sonucu daha vardır. Boyut tek sayı olduğunda aynı determinant hilesi $1$ özdeğerini bulur, bu yüzden $\mathbb{R}^3$'ün bir dönmesi her zaman bir doğruyu sabit bırakır. $\mathbb{R}^2$ ve $\mathbb{R}^4$'te ise yalnızca $0$'ı sabit bırakabilir.

::: figure fig:isp-euler {fig=g2-isp-euler width=0.55}
Uzayın $\mathbb{R}\mathbf{u}$ ekseni çevresinde bir dönmesi. $\mathbf{u}$'ya dik düzlem kendi içinde $\theta$ açısı kadar döner ve bir $x$ noktası eksen çevresindeki bir çember üzerinde $Ax$ noktasına gider.
:::

## Matristen eksen ve açı

::: proposition prop:isp-trace-angle (İzden açı)
$A = R_{\mathbf{u}, \theta}$, $SO(3)$ içinde olsun. O zaman şu eşitlik geçerlidir:
$$\operatorname{tr} A = 1 + 2 \cos\theta,$$
ve $A \ne I$ iken eksen, $A - I$ matrisinin sıfır uzayıdır. Ayrıca şu da geçerlidir:
$$(a_{32} - a_{23},\; a_{13} - a_{31},\; a_{21} - a_{12}) = 2 \sin\theta \; \mathbf{u}.$$
:::

::: proof
İz, taban değişiminde değişmez (@prop:similar-trace) ve $\mathbf{v}, \mathbf{w}, \mathbf{u}$ tabanında köşegen $\cos\theta$, $\cos\theta$, $1$'dir. @thm:isp-euler gereğince $A - I$ matrisinin sıfır uzayı, sabit vektörlerin doğrusudur. Son formül için $K$, $x \mapsto \mathbf{u} \times x$ dönüşümünün matrisi olsun. $\mathbf{v}, \mathbf{w}, \mathbf{u}$ tabanında $\mathbf{u} \times \mathbf{v} = \mathbf{w}$ ve $\mathbf{u} \times \mathbf{w} = -\mathbf{v}$ olduğundan orada $A - A^{\mathsf{T}} = 2 \sin\theta \, K$ olur. Her iki taraf da doğrusal dönüşümlerin matrisleridir ve $\mathbf{v} \times \mathbf{w} = \mathbf{u}$ olan her ortonormal tabanda vektörel çarpım aynıdır. Dolayısıyla standart tabanda da $A - A^{\mathsf{T}} = 2\sin\theta\, K$ olur. Standart tabanda $K$ şudur:
$$K = \begin{pmatrix} 0 & -u_3 & u_2 \\ u_3 & 0 & -u_1 \\ -u_2 & u_1 & 0 \end{pmatrix},$$
ve köşegenin altındaki elemanlar formülü verir.
:::

::: lean prop:isp-trace-angle
:::

$0 < \theta < \pi$ iken son formül $\mathbf{u}$'yu işaretiyle birlikte verir. $\theta = \pi$ iken $0$ verir, ama o zaman $A = 2\mathbf{u}\mathbf{u}^{\mathsf{T}} - I$ olur ve $A + I$ matrisinin sıfırdan farklı her sütunu $\mathbf{u}$'nun bir katıdır.

::: example ex:isp-cyclic
Şu permütasyon matrisi
$$C = \begin{pmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix}$$
vektörleri $\mathbf{e}_1 \mapsto \mathbf{e}_2 \mapsto \mathbf{e}_3 \mapsto \mathbf{e}_1$ biçiminde götürür. İzi $0$'dır, dolayısıyla $\cos\theta = -1/2$ ve $\theta = 2\pi/3$. Önermedeki vektör $(1, 1, 1)$'dir, yani eksen $(1, 1, 1)$ noktasından geçen doğrudur ve o noktadan bakıldığında dönme saat yönünün tersine $2\pi/3$ kadardır.
:::

Verilen bir eksen ve açıyla dönmenin kapalı bir formülü vardır.

::: theorem thm:isp-rodrigues (Rodrigues formülü)
$\mathbf{u}$ bir birim vektör olsun. $\mathbf{u}$ çevresinde $\theta$ kadar dönme şudur:
$$R_{\mathbf{u}, \theta}\, x = \cos\theta \; x + \sin\theta \; (\mathbf{u} \times x) + (1 - \cos\theta)(\mathbf{u} \cdot x)\, \mathbf{u}.$$
Matris olarak $R_{\mathbf{u}, \theta} = I + \sin\theta \, K + (1 - \cos\theta) K^2$ olur; burada $K$, @prop:isp-trace-angle içindeki gibidir.
:::

::: proof
$x = (\mathbf{u} \cdot x)\mathbf{u} + x_\perp$ yazın, burada $x_\perp$, $\mathbf{u}^\perp$ içindedir. Dönme birinci parçayı sabit bırakır. $\mathbf{u}^\perp$ düzleminde $\mathbf{u} \times x_\perp$ vektörü, $x_\perp$ vektörünün pozitif yönde $\pi/2$ döndürülmüş hâlidir, çünkü $\mathbf{u} \times \mathbf{v} = \mathbf{w}$ ve $\mathbf{u} \times \mathbf{w} = -\mathbf{v}$. Dolayısıyla dönme $x_\perp$ vektörünü $\cos\theta \, x_\perp + \sin\theta \, (\mathbf{u} \times x_\perp)$ vektörüne götürür. Şimdi $x_\perp = x - (\mathbf{u} \cdot x)\mathbf{u}$ ve $\mathbf{u} \times x_\perp = \mathbf{u} \times x$ eşitliklerini kullanın. Matris biçimi için $K^2 x = \mathbf{u} \times (\mathbf{u} \times x) = (\mathbf{u} \cdot x)\mathbf{u} - x$.
:::

::: lean thm:isp-rodrigues
:::

## Yansımalardan dönmeler

::: proposition prop:isp-two-reflections (Düzlemlere göre iki yansıma) {lean="none: the proof is long and is left to a later pass"}
$\Pi_1$ ve $\Pi_2$ iki düzlem olsun. Bunlar bir $\ell$ doğrusunda $\varphi$ açısıyla kesişiyorsa $\sigma_{\Pi_2} \sigma_{\Pi_1}$, $\ell$ çevresinde $2\varphi$ kadar dönmedir. Paralellerse, $\Pi_1$'den $\Pi_2$'ye giden vektörün iki katı kadar ötelemedir.
:::

::: proof
Kesişen düzlemler için $\ell$ üzerindeki bir noktayı $0$'a koyun ve $\mathbf{u}$, $\ell$ boyunca olacak biçimde $\mathbf{v}, \mathbf{w}, \mathbf{u}$ tabanını alın. İki yansıma da $\mathbf{u}$'yu sabit bırakır ve her biri $\mathbf{u}^\perp$ düzlemini kendi içine götürür. $\mathbf{u}^\perp$ üzerinde bunlar, düzlemlerin $\mathbf{u}^\perp$ ile kesiştiği doğrulara göre yansımalardır ve bu doğrular $\varphi$ açısıyla kesişir. @prop:ipl-two-reflections gereğince çarpımları $\mathbf{u}^\perp$ düzleminin $2\varphi$ kadar dönmesidir. Paralel düzlemler için ikisine de dik bir $\mathbf{n}$ alın. İki yansıma yalnızca $\mathbf{n}$ boyunca koordinatı değiştirir ve o doğru üzerinde aralarındaki uzaklık $d$ olan iki noktaya göre yansımalardır. Çarpımları $2d$ kadar kaydırmadır.
:::

Demek ki her dönme, ekseninden geçen ve aralarındaki açı kendi açısının yarısı olan herhangi iki düzleme göre iki yansımanın çarpımıdır. Bu, girişteki olguyu açıklar. $A$ ve $A'$, $0$'dan geçen eksenler çevresinde dönmeler olsun ve $\Pi$, iki ekseni de içeren bir düzlem olsun. $A' = \sigma_\Pi \sigma_{\Pi_1}$ ve $A = \sigma_{\Pi_2} \sigma_\Pi$ yazın; $\Pi_1$, $A'$ dönmesinin ekseninden, $\Pi_2$ ise $A$ dönmesinin ekseninden geçsin. O zaman $AA' = \sigma_{\Pi_2} \sigma_\Pi \sigma_\Pi \sigma_{\Pi_1} = \sigma_{\Pi_2} \sigma_{\Pi_1}$. $\Pi_1$ ve $\Pi_2$ düzlemleri $0$'dan geçer, dolayısıyla $AA'$, ortak doğruları çevresinde bir dönmedir.

## Sınıflandırma

::: theorem thm:isp-classification (Uzayın izometrilerinin sınıflandırılması) {lean="none: the proof is long and is left to a later pass"}
Uzayın yön koruyan her izometrisi birim dönüşüm, öteleme, bir doğru çevresinde dönme ya da vida hareketidir. Yön değiştiren her izometri, bir düzleme göre yansıma, kayan yansıma ya da dönel yansımadır.
:::

::: proof
$f(x) = Ax + b$ olsun. Önce $A$ yön koruyan olsun. $A = I$ ise $f$ birim dönüşüm ya da ötelemedir. Aksi hâlde @thm:isp-euler gereğince $\theta \ne 0$ olmak üzere $A = R_{\mathbf{u}, \theta}$. $b = t\mathbf{u} + b_\perp$ yazın, burada $b_\perp$, $\mathbf{u}^\perp$ içindedir. $\mathbf{u}^\perp$ üzerinde $I - A$ tersinirdir, dolayısıyla $\mathbf{u}^\perp$ içinde $c - Ac = b_\perp$ olan bir $c$ vardır. O zaman
$$f(x) = A(x - c) + c + t\mathbf{u}.$$
$x \mapsto A(x - c) + c$ dönüşümü, $c$'den geçen ve yönü $\mathbf{u}$ olan doğru çevresinde dönmedir. $t = 0$ ise bu $f$'dir. $t \ne 0$ ise $f$, bu dönmenin ardından eksen boyunca $t\mathbf{u}$ kadar ötelemedir, yani bir vida hareketidir.

Şimdi $A$ yön değiştiren olsun. O zaman $-A$, $SO(3)$ içindedir, dolayısıyla @thm:isp-euler gereğince $-A = R_{\mathbf{u}, \alpha}$ ve $A = R_{\mathbf{u}, \alpha + \pi} M$ olur; burada $M$, $\mathbf{u}^\perp$ düzlemine göre $I - 2\mathbf{u}\mathbf{u}^{\mathsf{T}}$ yansıma matrisidir. $\theta = \alpha + \pi$ olsun. $\theta \equiv 0$ ise $A = M$ olur ve $\mathbf{u}^\perp$ düzlemini sabit bırakır. $b = t\mathbf{u} + b_\perp$ yazın. $x \mapsto Mx + t\mathbf{u}$ dönüşümü, $\mathbf{u} \cdot x = t/2$ düzlemine göre yansımadır; dolayısıyla $b_\perp = 0$ ise $f$ bir yansıma, değilse kayan yansımadır. $\theta \not\equiv 0$ ise $A$'nın özdeğerleri $-1$ ve $e^{\pm i\theta}$'dır, dolayısıyla $I - A$ tersinirdir ve $f$'nin $c - Ac = b$ olan tek bir sabit noktası $c$ vardır. O zaman $f(x) = A(x - c) + c$, $c$'den geçen ve yönü $\mathbf{u}$ olan doğru çevresinde $\theta$ kadar dönmenin ardından, $c$'den geçen ve ona dik olan düzleme göre yansımadır.
:::

Teorem, her türün kaç yansımaya ihtiyaç duyduğunu verir. @prop:isp-two-reflections gereğince iki yansımanın çarpımı bir dönme ya da ötelemedir. Vida hareketi hiçbir noktayı sabit bırakmaz ve öteleme değildir, bu yüzden dört yansıma gerekir. Kayan yansıma ve dönel yansıma birer yansıma değildir, bu yüzden üç yansıma gerekir.

::: check chk:isp-rotations
1. Satırları $(0, -1, 0)$, $(1, 0, 0)$, $(0, 0, 1)$ olan matrisin eksenini ve açısını bulun.
2. $SO(3)$ içindeki bir matrisin izi $-1$'dir. Açısı kaçtır ve karesi nedir?
3. $(x, y, z) \mapsto (-y, x, z + 1)$ dönüşümü bir dönme midir, yoksa vida hareketi midir?
:::
