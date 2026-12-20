---
title: Riesz temsili
source: content/A2-advanced-linear-algebra/08-complex-inner-products/03-cip-riesz.md
source_hash: "6eb7b80b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Karmaşık bir $V$ iç çarpım uzayının bir $u$ vektörünü sabitleyin. $v \mapsto \langle u, v \rangle$ dönüşümü doğrusaldır, çünkü iç çarpım ikinci yuvada doğrusaldır. Dolayısıyla bu dönüşüm $V$ üzerinde bir doğrusal fonksiyoneldir, yani Bölüm 3'teki $V^*$ dual uzayının bir elemanıdır (@def:dual-space). Bu kısım, sonlu boyutlu bir uzay üzerindeki her doğrusal fonksiyonelin tek bir $u$ için bu biçimde olduğunu ispatlar. Böylece bir fonksiyonel bir vektör olur ve sonraki kısım bunu eşlenik operatörü tanımlamak için kullanır.

## Teorem

::: theorem thm:cip-riesz (Riesz temsili)
$V$ sonlu boyutlu karmaşık bir iç çarpım uzayı ve $\varphi$, $V$ üzerinde bir doğrusal fonksiyonel olsun. $V$ içinde şu koşulu sağlayan tek bir $u$ vektörü vardır:
$$ \varphi(v) = \langle u, v \rangle \quad \text{şu vektörlerin her biri için: } v \text{, uzay: } V . $$
$e_1, \dots, e_n$, $V$'nin bir ortonormal tabanı ise $u = \overline{\varphi(e_1)}\,e_1 + \dots + \overline{\varphi(e_n)}\,e_n$ olur.
:::

::: proof
Varlık. $u = \sum_k \overline{\varphi(e_k)}\,e_k$ alın. @eq:cip-coordinates ile $v = \sum_k \langle e_k, v \rangle e_k$ yazın. $\varphi$ doğrusal olduğundan $\varphi(v) = \sum_k \langle e_k, v \rangle\,\varphi(e_k)$ olur. Birinci yuva @eq:cip-first-slot gereğince eşlenik doğrusaldır, bu yüzden şu bulunur:
$$ \langle u, v \rangle = \sum_{k=1}^{n} \overline{\overline{\varphi(e_k)}}\,\langle e_k, v \rangle = \sum_{k=1}^{n} \varphi(e_k)\,\langle e_k, v \rangle = \varphi(v) . $$
Teklik. Her $v$ için $\langle u, v \rangle = \langle u', v \rangle$ olsun. O zaman her $v$ için $\langle u - u', v \rangle = 0$ olur. $v = u - u'$ alınca $\lVert u - u' \rVert^2 = 0$ bulunur, yani $u = u'$.
:::

::: lean thm:cip-riesz
:::

$u$ vektörüne $\varphi$'nin **Riesz vektörü** (Riesz vector) deriz. $u$ için verilen formüldeki eşlenikler birinci yuvadan gelir. Örneğin $\mathbb{C}^2$ üzerindeki $\varphi(z) = z_1 + iz_2$ fonksiyonelinin Riesz vektörü $u = (1, -i)$'dir, çünkü $\langle u, z \rangle = \overline{1}\,z_1 + \overline{(-i)}\,z_2 = z_1 + iz_2$.

Teklik kısmı sık kullandığımız bir araçtır: her vektörle iç çarpımları aynı olan iki vektör eşittir.

## Resim

@fig:cip-riesz içindeki resim gerçek bir örnek gösterir. $\mathbb{R}^2$ üzerinde $\varphi(x, y) = 2x + y$ fonksiyonelinin Riesz vektörü $u = (2, 1)$'dir. $\varphi$'nin sabit olduğu kümeler doğrulardır ve Riesz vektörü hepsine diktir. Cauchy-Schwarz eşitsizliği gereğince bu vektörün uzunluğu $|\varphi|$'nin birim vektörler üzerindeki en büyük değeridir.

::: figure fig:cip-riesz {fig=a2-cip-riesz width=0.8}
$\mathbb{R}^2$ üzerinde $\varphi(x, y) = 2x + y$ fonksiyoneli. İnce doğrular, $\varphi$'nin her doğrunun üstünde yazılı değeri aldığı kümelerdir. Riesz vektörü $u = (2, 1)$ (renkli) doğrulara diktir. $v = (1, 1.5)$ vektörü için $\varphi(v) = 3.5$'tir ve $\varphi(v)$, $v$'nin $u$ doğrusu üzerindeki izdüşümünün uzunluğunun $\lVert u \rVert$ katıdır.
:::

Resim, taban gerektirmeyen bir $u$ formülü verir. $\varphi \neq 0$ olsun. Rank-sıfırlık teoremi gereğince çekirdeğinin boyutu $n - 1$'dir, bu yüzden çekirdeğin ortogonal tümleyeni bir doğrudur. $w \neq 0$ bu doğru üzerinde bir vektör olsun. O zaman şu eşitlik geçerlidir:
$$ u = \frac{\overline{\varphi(w)}}{\lVert w \rVert^2}\,w . $$ {#eq:cip-riesz-kernel}
$\varphi(v) = \langle u, v \rangle$ eşitliğinin iki tarafı da $\ker\varphi$ üzerinde 0'dır ve $v = w$ için eşittir. Her vektör, $\ker\varphi$'nin bir vektörü ile $w$'nin bir katının toplamıdır, bu yüzden iki taraf her yerde eşittir.

::: check chk:cip-riesz-c3
$\mathbb{C}^3$ üzerindeki $\varphi(z) = 2z_1 - iz_3$ fonksiyonelinin Riesz vektörünü bulun.
:::

## Fonksiyonellerden vektörlere dönüşüm

$\varphi$'nin Riesz vektörünü $u_\varphi$ ile gösterin. O zaman $u_{\varphi + \psi} = u_\varphi + u_\psi$ olur, ama $u_{c\varphi} = \overline{c}\,u_\varphi$ olur. $\varphi \mapsto u_\varphi$ dönüşümü, $V^*$'dan $V$'ye eşlenik doğrusal, birebir ve örten bir dönüşümdür. $\mathbb{R}$ üzerinde bu bir izomorfizmadır. A1'de bir satır vektörünün yan yatırılmış bir sütun gibi ele alınabilmesinin nedeni budur.

## Örnekler

::: example ex:cip-riesz-poly (0'da değerlendirme)
$V$, karmaşık katsayılı $p(x) = a + bx$ polinomlarının uzayı olsun ve $\langle p, q \rangle = \int_0^1 \overline{p(x)}\,q(x)\,dx$ olsun. $\varphi(p) = p(0)$ fonksiyoneli doğrusaldır. Riesz vektörü $u$, $\langle u, 1 \rangle = \varphi(1) = 1$ ve $\langle u, x \rangle = \varphi(x) = 0$ koşullarını sağlamalıdır. Gerçek bir $u = a + bx$ deneyin. İki koşul $a + \tfrac{b}{2} = 1$ ve $\tfrac{a}{2} + \tfrac{b}{3} = 0$ olur; çözüm $a = 4$, $b = -6$'dır. Böylece $V$'nin her $p$ elemanı için şu eşitlik geçerlidir:
$$ p(0) = \int_0^1 (4 - 6x)\,p(x)\,dx $$
$p = 1 + x$ için integral $4 - 1 - 2 = 1 = p(0)$ olur.
:::

N2'de aynı fikir gradyanı verir. $f : \mathbb{R}^n \to \mathbb{R}$ fonksiyonunun bir noktadaki türevi $h \mapsto Df(p)h$ doğrusal fonksiyoneldir ve $\nabla f(p)$ gradyanı, bu fonksiyonelin standart iç çarpıma göre Riesz vektörüdür. Bu yüzden gradyan, @fig:cip-riesz içindeki gibi $f$'nin seviye kümelerine diktir.

Sonsuz boyutta teorem, tam bir uzay, yani bir Hilbert uzayı üzerindeki sürekli fonksiyoneller için geçerlidir.
