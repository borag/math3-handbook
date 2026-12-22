---
title: Bir normal vektör
source: content/S23-vectors-and-complex-numbers/04-lines/02-normal-vector.md
source_hash: "d2a81935"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir marangoz, bir rafın yatay olup olmadığını çekül ile kontrol eder. Raf, düz aşağı sarkan çekül ipine dik olduğunda yataydır. Yani marangoz rafın yönünü, raf boyunca uzanan bir vektörle değil, rafa dik bir vektörle belirler. Aynı biçimde düzlemdeki bir doğru, bir noktası ve ona dik bir vektörle belirlenir. Bu, $3x + 4y = 12$ gibi tanıdık denklemlere vektörlerle bir anlam verir.

## Normal vektörle doğrunun denklemi

Sıfırdan farklı bir $\mathbf{n}$ vektörü, doğrunun bir doğrultu vektörü $\mathbf{d}$'ye dikse, yani $\mathbf{n} \cdot \mathbf{d} = 0$ ise doğruya diktir. Böyle bir vektör, doğrunun bir [[normal-vector>|normal vektörü]]dür; kısaca [normal]{.idx} de denir. Bölüm 3'e göre iki vektörün [[dot-product>|iç çarpımı]] ancak ve ancak vektörler dik ise $0$ olur. Her doğrunun normal vektörleri vardır: $\mathbf{d} = (d_1, d_2)$ ise $\mathbf{n} = (-d_2, d_1)$ vektörü $\mathbf{0}$ değildir ve
$$ \mathbf{n} \cdot \mathbf{d} = -d_2 d_1 + d_1 d_2 = 0. $$
$(-d_2, d_1)$ vektörü, $\mathbf{d}$'nin saat yönünün tersine çeyrek dönüşle döndürülmüş hâlidir.

::: proposition prop:line-normal-equation (Bir doğrunun normal denklemi)
$\ell$, $A$ noktasından geçen ve normal vektörü $\mathbf{n} = (n_1, n_2)$ olan doğru olsun. Bir $P$ noktası, ancak ve ancak şu eşitlik sağlanıyorsa $\ell$ üzerindedir:
$$ \mathbf{n} \cdot (\mathbf{p} - \mathbf{a}) = 0. $$ {#eq:line-normal}
Bileşenlerle, $\mathbf{p} = (x, y)$ ve $c = \mathbf{n} \cdot \mathbf{a}$ için bu, $n_1 x + n_2 y = c$ denklemidir. Tersine, sıfırdan farklı her $\mathbf{n}$ vektörü ve her $c$ sayısı için $n_1 x + n_2 y = c$ koşulunu sağlayan $(x, y)$ noktaları, normal vektörü $\mathbf{n}$ olan bir doğru oluşturur.
:::

::: proof
Önce $\mathbf{n} \cdot \mathbf{w} = 0$ koşulunu sağlayan $\mathbf{w}$ vektörleri hakkında bir bilgiyi gösterelim: bunların her biri $\mathbf{m} = (-n_2, n_1)$ vektörünün bir katıdır. $n_1 \ne 0$ ise $k = w_2 / n_1$ alın. $n_1 w_1 + n_2 w_2 = 0$ eşitliğinden $w_1 = -n_2 w_2 / n_1 = -k n_2$ buluruz, yani $\mathbf{w} = k\mathbf{m}$. $n_1 = 0$ ise $n_2 \ne 0$ olur, dolayısıyla $w_2 = 0$ ve $k = -w_1 / n_2$ için $\mathbf{w} = k\mathbf{m}$ olur.

$\mathbf{d}$, $\ell$'nin bir doğrultu vektörü olsun. $\mathbf{n} \cdot \mathbf{d} = 0$ olduğundan bu bilgi, $k \ne 0$ için $\mathbf{d} = k\mathbf{m}$ verir. Demek ki $\mathbf{m}$ de $\ell$'nin bir doğrultu vektörüdür. $P$, $\ell$ üzerindeyse bir $t$ için $\mathbf{p} - \mathbf{a} = t\mathbf{m}$ olur ve $\mathbf{n} \cdot (\mathbf{p} - \mathbf{a}) = t\,\mathbf{n} \cdot \mathbf{m} = 0$ bulunur. $\mathbf{n} \cdot (\mathbf{p} - \mathbf{a}) = 0$ ise bu bilgi, bir $t$ için $\mathbf{p} - \mathbf{a} = t\mathbf{m}$ verir, yani $P$ doğru üzerindedir. Bileşenlerle $\mathbf{n} \cdot \mathbf{p} = n_1 x + n_2 y$ olduğundan @eq:line-normal eşitliği $n_1 x + n_2 y = \mathbf{n} \cdot \mathbf{a} = c$ olur.

Karşıtı için $n_1 a_1 + n_2 a_2 = c$ koşulunu sağlayan bir $A$ noktası bulun. $n_1 \ne 0$ ise $A = (c / n_1, 0)$, $n_1 = 0$ ise $A = (0, c / n_2)$ alın. O zaman $n_1 x + n_2 y = c$ denklemi $\mathbf{n} \cdot \mathbf{p} = \mathbf{n} \cdot \mathbf{a}$ demektir, bu da @eq:line-normal eşitliğidir. İlk kısma göre bu noktalar, $A$'dan geçen ve $\mathbf{m}$ boyunca uzanan doğruyu oluşturur ve $\mathbf{n}$ bu doğrunun bir normal vektörüdür.
:::

::: lean prop:line-normal-equation
:::

@fig:line-normal içindeki resim @eq:line-normal eşitliğinin anlamını gösteriyor. Doğrunun bir $P$ noktası, doğru boyunca uzanan ve $\mathbf{n}$'ye dik olan bir $\overrightarrow{AP}$ okunu verir. Doğrunun dışındaki bir $Q$ noktası ise $\mathbf{n}$'ye dik olmayan bir $\overrightarrow{AQ}$ okunu verir.

::: figure fig:line-normal {fig=s23-line-normal width=0.55}
$A$'dan geçen ve normal vektörü $\mathbf{n}$ olan bir doğru. Doğru üzerindeki $P$ noktası için $\overrightarrow{AP}$, $\mathbf{n}$'ye diktir. Doğrunun dışındaki $Q$ noktası için $\overrightarrow{AQ}$ dik değildir.
:::

Yani bir doğru denkleminde $x$ ve $y$'nin önündeki sayılar, bir normal vektörün bileşenleridir. Normal vektörü hemen okuyabilirsiniz, doğrultu vektörünü ise bir adım sonra bulursunuz.

::: example ex:line-normal-equation
$3x + 4y = 12$ denklemi, normal vektörü $\mathbf{n} = (3, 4)$ olan bir doğruyu gösterir. Bir doğrultu vektörü $\mathbf{d} = (-4, 3)$'tür, çünkü $\mathbf{n} \cdot \mathbf{d} = -12 + 12 = 0$. Bir nokta için $y = 0$ koyun: o zaman $x = 4$ olur. Böylece doğrunun vektör denklemi $\mathbf{r} = (4, 0) + t(-4, 3)$ olur. @fig:line-normal-equation içindeki resim doğruyu $\mathbf{n}$ ve $\mathbf{d}$ ile birlikte gösteriyor.

Ters yönde, geminin $\mathbf{r} = (1, 1) + t(2, 1)$ doğrusunu alın. Bir normal vektör $(-1, 2)$'dir, ya da onun katı olan $\mathbf{n} = (1, -2)$. O zaman $c = \mathbf{n} \cdot \mathbf{a} = 1 - 2 = -1$ olur ve doğru $x - 2y = -1$ denklemiyle verilir, tıpkı @ex:line-ship örneğindeki gibi.
:::

::: figure fig:line-normal-equation {fig=s23-line-normal-equation width=0.5}
$3x + 4y = 12$ doğrusu eksenleri $(4, 0)$ ve $(0, 3)$ noktalarında keser. Doğrunun $(2, 1.5)$ noktasında, ikisi de kısaltılmış olarak, $\mathbf{n} = (3, 4)$ normal vektörünü ve $\mathbf{d} = (-4, 3)$ doğrultu vektörünü çiziyoruz.
:::

::: pitfall pit:line-normal-not-direction (Denklemdeki sayılar bir normal vektör verir)
$3x + 4y = 12$ doğrusu için $(3, 4)$ vektörü doğruya diktir, doğru boyunca değildir. Doğru, $(-4, 3)$ boyunca, sola doğru her 4 birim için 3 birim yukarı çıkar. $(3, 4)$'ü bir doğrultu olarak alırsanız doğru olan doğruya dik bir doğru elde edersiniz. Eğimle kontrol edin: $3x + 4y = 12$ doğrusunun eğimi $-\tfrac{3}{4}$'tür ve $(-4, 3)$ vektörünün eğimi de budur.
:::

## Paralel doğrular ve dik doğrular

İki doğru, doğrultu vektörleri paralel olduğunda paralel, doğrultu vektörleri dik olduğunda diktir. Normal vektörlerle de aynı testler çalışır, çünkü bir normal vektör, bir doğrultu vektörünün çeyrek dönüşle döndürülmüş hâlidir. Örneğin $(6, 8) = 2(3, 4)$ olduğundan $3x + 4y = 12$ ve $6x + 8y = 5$ doğruları paraleldir. $(3, 4) \cdot (4, -3) = 0$ olduğundan $3x + 4y = 12$ ve $4x - 3y = 1$ doğruları diktir.

## İki doğru arasındaki açı

Kesişen iki doğru, kesişme noktasında dört açı oluşturur: eşit iki $\theta$ açısı ve eşit iki $180^\circ - \theta$ açısı. İki doğru arasındaki açı, $90^\circ$'yi geçmeyen açıdır. Bölüm 3'teki iki vektör arasındaki [[angle>]] $90^\circ$'den büyük olabilir, bu yüzden dikkatli olmalıyız.

::: proposition prop:line-angle (İki doğru arasındaki açı)
İki doğrunun doğrultu vektörleri $\mathbf{d}$ ve $\mathbf{e}$ olsun. [İki doğru arasındaki açı]{.idx sub="iki doğru arasındaki"}, $0^\circ \le \theta \le 90^\circ$ olan ve şu eşitliği sağlayan $\theta$ açısıdır:
$$ \cos\theta = \frac{|\mathbf{d} \cdot \mathbf{e}|}{\lVert \mathbf{d} \rVert \, \lVert \mathbf{e} \rVert}. $$ {#eq:line-angle}
Özel olarak, doğrular ancak ve ancak $\mathbf{d} \cdot \mathbf{e} = 0$ ise diktir.
:::

::: proof
$\varphi$, $\mathbf{d}$ ve $\mathbf{e}$ vektörleri arasındaki açı olsun. Bölüm 3'e göre $\cos\varphi = \mathbf{d} \cdot \mathbf{e} / (\lVert \mathbf{d} \rVert \, \lVert \mathbf{e} \rVert)$ olur. $\mathbf{d}$ ve $\mathbf{e}$ oklarının kesişme noktasından başlayan hâlleri iki doğru boyunca uzanır, bu yüzden $\varphi$, doğrular arasındaki açılardan biridir. $\mathbf{d} \cdot \mathbf{e} \ge 0$ ise $\varphi \le 90^\circ$ olur, dolayısıyla $\theta = \varphi$ ve $\cos\theta = |\mathbf{d} \cdot \mathbf{e}| / (\lVert \mathbf{d} \rVert \, \lVert \mathbf{e} \rVert)$ olur. $\mathbf{d} \cdot \mathbf{e} < 0$ ise $\theta = 180^\circ - \varphi$ ve $\cos\theta = -\cos\varphi$ olur, bu da yine @eq:line-angle eşitliğidir. Doğrular $\theta = 90^\circ$ olduğunda, yani $\cos\theta = 0$ olduğunda, yani $\mathbf{d} \cdot \mathbf{e} = 0$ olduğunda diktir.
:::

::: lean prop:line-angle
:::

@fig:line-angle içindeki resim iki durumu gösteriyor. $\mathbf{d} = (3, 1)$ ve $\mathbf{e} = (-2, 3)$ için $\mathbf{d} \cdot \mathbf{e} = -6 + 3 = -3$ bulunur, yani vektörler arasındaki açı $90^\circ$'den büyüktür. @eq:line-angle formülü $\cos\theta = 3 / (\sqrt{10}\,\sqrt{13}) = 3 / \sqrt{130}$ verir, dolayısıyla $\theta \approx 74.7^\circ$ olur. Bu, aynı zamanda $\mathbf{d}$ ile ikinci doğrunun başka bir doğrultu vektörü olan $-\mathbf{e}$ arasındaki açıdır.

::: figure fig:line-angle {fig=s23-line-angle width=0.7}
İki doğru arasındaki açı. (a) $\mathbf{d}$ ve $\mathbf{e}$ doğrultu vektörleri yaklaşık $105.3^\circ$'lik bir açı yapar. (b) $\mathbf{e}$ yerine $-\mathbf{e}$ alınırsa açı yaklaşık $74.7^\circ$ olur ve doğrular arasındaki açı budur.
:::

::: pitfall pit:line-angle-acute (Doğrular arasındaki açı en çok bir dik açıdır)
İki vektör arasındaki açı formülü, mutlak değer olmadan, $90^\circ$'den büyük bir açı verebilir. Bu, seçtiğiniz iki doğrultu vektörü arasındaki açıdır, doğrular arasındaki açı değildir. $\varphi > 90^\circ$ bulursanız doğrular arasındaki açı $180^\circ - \varphi$'dir.
:::

::: check chk:normal-vector
1. $5x - 2y = 7$ doğrusunun bir normal vektörünü ve bir doğrultu vektörünü verin.
2. $\mathbf{r} = (2, -1) + t(1, 3)$ doğrusunu $n_1 x + n_2 y = c$ denklemi olarak yazın.
3. $\mathbf{r} = (0, 0) + t(2, 3)$ ve $3x - 2y = 4$ doğruları paralel mi, dik mi, yoksa hiçbiri mi?
4. $y = x$ ve $y = 0$ doğruları arasındaki açıyı @eq:line-angle eşitliğiyle bulun.
:::
