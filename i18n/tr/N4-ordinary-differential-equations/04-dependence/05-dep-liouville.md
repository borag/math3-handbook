---
title: Liouville formülü
source: content/N4-ordinary-differential-equations/04-dependence/05-dep-liouville.md
source_hash: "e4d2e14c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir akışın $D\varphi_t(\boldsymbol{\xi})$ türevi bir matristir ve determinantı, zaman-$t$ dönüşümünün $\boldsymbol{\xi}$ yakınında hacimleri nasıl değiştirdiğini söyler. Bu sayıyı bulmak için matrisin tamamına ihtiyacımız yoktur. Determinant birinci mertebeden bir doğrusal denklemi sağlar ve katsayı, alanın diverjansıdır. @ex:dep-variational-pendulum içindeki sarkaçta $\det X(1.5) = 1$ idi ve bu kısmın formülü bunu açıklar.

## Bir doğrusal sistemin çözümünün determinantı

Doğrusal sistemler hakkında, Bölüm 5'te yeniden kullanılacak bir olguyla başlarız. $A(t)$, bir $J$ aralığında sürekli bir $n \times n$ matris fonksiyonu olsun. Bir kare matrisin $\operatorname{tr} B$ izinin köşegen elemanlarının toplamı olduğunu hatırlayın.

::: lemma lem:dep-det (Bir çözümün determinantı)
$X \colon J \to \mathbb{R}^{n \times n}$, $X' = A(t) X$ denklemini çözsün. O zaman şu eşitlikler sağlanır:
$$ \frac{d}{dt} \det X(t) = \operatorname{tr} A(t) \, \det X(t) , \qquad \text{yani} \qquad \det X(t) = \det X(t_0) \exp \int_{t_0}^t \operatorname{tr} A(s) \, ds . $$ {#eq:dep-det}
:::

::: proof
Önce sabit bir $B$ matrisi için $h \to 0$ iken $\det(I + hB) = 1 + h \operatorname{tr} B + O(h^2)$ olduğunu gösteririz. Determinant, her satırdan ve her sütundan birer eleman alınarak oluşturulan $n$ elemanlı çarpımların toplamıdır. Köşegen elemanların çarpımı $\prod_i (1 + h b_{ii}) = 1 + h \sum_i b_{ii} + O(h^2)$ olur. Diğer her çarpım köşegen dışından en az iki eleman içerir ve bunların her birinde $h$ çarpanı vardır, bu yüzden çarpım $O(h^2)$'dir.

Şimdi $t$'yi sabitleyin. $X$ türevlenebilir olduğundan $X(t + h) = X(t) + hA(t)X(t) + E(h)$ yazılır ve $E(h)/h \to 0$ olur, dolayısıyla $X(t + h) = \big(I + hA(t)\big) X(t) + E(h)$ olur. Determinant elemanların bir polinomudur, bu yüzden türevlenebilirdir ve şu eşitlik sağlanır:
$$ \det X(t + h) = \det\big( (I + hA(t)) X(t) \big) + o(h) = \big( 1 + h \operatorname{tr} A(t) \big) \det X(t) + o(h) . $$
$\det X(t)$'yi çıkarın, $h$'ye bölün ve $h \to 0$ alın. Bu, birinci formüldür. İkinci formül, $u = \det X$ için $u' = \operatorname{tr} A(t)\, u$ doğrusal denkleminin çözümüdür.
:::

Özel olarak $\det X(t)$ ya hiçbir zaman $0$ değildir ya da her zaman $0$'dır. Bir anda tersinir olan bir çözüm matrisi her anda tersinirdir. Sabit bir $A$ matrisi ve $X(t) = e^{tA}$ için lemma şunu verir:
$$ \det e^{tA} = e^{t \operatorname{tr} A} . $$ {#eq:dep-det-exp}
Köşegen bir matris için bu, $e^{a_1 t} \cdots e^{a_n t} = e^{(a_1 + \dots + a_n)t}$ kuralıdır. Genel bir matris için ise $e^{tA}$ matrisinin özdeğerlerinin çarpımının, $A$'nın özdeğerlerinin toplamının $t$ katının üsteli olduğunu söyler. Bu, Bölüm 2'deki Jordan biçiminden de çıkar.

## Bir akış için formül

$C^1$ sınıfından bir $\mathbf{f} = (f_1, \dots, f_n)$ alanı için Jacobi matrisinin izi [[divergence]]tır:
$$ \operatorname{div} \mathbf{f} = \operatorname{tr} D\mathbf{f} = \frac{\partial f_1}{\partial x_1} + \dots + \frac{\partial f_n}{\partial x_n} . $$
N2 bunu düzlemde tanımladı (@def:divergence-plane) ve formül $\mathbb{R}^n$ içinde de aynıdır.

::: theorem thm:dep-liouville (Liouville formülü)
$\mathbf{f}$, açık $W \subseteq \mathbb{R}^n$ kümesinde $C^1$ sınıfından olsun ve $\Omega$ üzerindeki akışı $\varphi$ olsun. O zaman $(t, \boldsymbol{\xi}) \in \Omega$ için şu eşitlik sağlanır:
$$ \det D\varphi_t(\boldsymbol{\xi}) = \exp \int_0^t \operatorname{div} \mathbf{f}\big( \varphi_s(\boldsymbol{\xi}) \big) \, ds . $$ {#eq:dep-liouville}
:::

::: proof
@thm:dep-differentiable gereğince $D\varphi_t(\boldsymbol{\xi}) = X(t)$ olur. Burada $X$, $A(s) = D\mathbf{f}(\varphi_s(\boldsymbol{\xi}))$ ile varyasyonel denklemi ve $X(0) = I$ koşulunu sağlar. Burada $\operatorname{tr} A(s) = \operatorname{div} \mathbf{f}(\varphi_s(\boldsymbol{\xi}))$ ve $\det X(0) = 1$ olur. @lem:dep-det lemmasını uygulayın.
:::

@eq:dep-liouville ve @eq:dep-det ifadelerine **Liouville formülü** (Liouville's formula) deriz. Zamana bağlı bir $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ sistemi için aynı ispat $\det D_{\boldsymbol{\xi}} \mathbf{x}(t; \boldsymbol{\xi}) = \exp \int_{t_0}^t \operatorname{div}_{\mathbf{x}} \mathbf{f}(s, \mathbf{x}(s; \boldsymbol{\xi})) \, ds$ sonucunu verir. Diverjans, $\mathbf{x}$ değişkenine göre alınır.

@eq:dep-liouville ifadesinin sağ tarafı pozitiftir. Yani her zaman-$t$ dönüşümünün türevinin determinantı pozitiftir: bir akış uzayı ters çevirmez. Bu, $\varphi_t$ dönüşümünün $\varphi_0$ özdeşliğine, $0 \le s \le t$ için $\varphi_s$ dönüşümleriyle bağlanmış olması ile uyumludur. Bu dönüşümler boyunca determinant $0$'dan geçemez.

## Hacim

Bir dönüşümün Jacobi determinantı onun hacim değişimini ölçer (@thm:change-of-variables). Liouville formülüyle bu, akış hakkında bir önermeye dönüşür.

::: proposition prop:dep-volume (Hareket eden bir bölgenin hacmi)
$\mathbf{f}$, $W$ üzerinde $C^1$ sınıfından olsun, $t$ bir zaman olsun ve $D \subseteq W_t$ kompakt ve Jordan ölçülebilir olsun. O zaman şu eşitlik sağlanır:
$$ \operatorname{vol} \varphi_t(D) = \int_D \exp \Big( \int_0^t \operatorname{div} \mathbf{f}\big( \varphi_s(\boldsymbol{\xi}) \big) \, ds \Big) \, d\boldsymbol{\xi} . $$
Özel olarak:

1. $W$ üzerinde $\operatorname{div} \mathbf{f} = 0$ ise $\operatorname{vol} \varphi_t(D) = \operatorname{vol} D$ olur.
2. $\operatorname{div} \mathbf{f} = c$ sabitse $\operatorname{vol} \varphi_t(D) = e^{ct} \operatorname{vol} D$ olur.
3. $W$ üzerinde $\operatorname{div} \mathbf{f} \le -c < 0$ ise $t \ge 0$ için $\operatorname{vol} \varphi_t(D) \le e^{-ct} \operatorname{vol} D$ olur.
:::

::: proof
Zaman-$t$ dönüşümü, $W_t$ açık kümesinin $W_{-t}$ üzerine bir difeomorfizmasıdır (@sec:dep-differentiable). @thm:change-of-variables teoremi $1$ fonksiyonuyla $\operatorname{vol} \varphi_t(D) = \int_D |\det D\varphi_t|$ verir. Pozitif olan @eq:dep-liouville ifadesini yerine koyun. Üç durum, integrand için verilen sınırlardan çıkar.
:::

Hacim, $\frac{d}{dt} \operatorname{vol} \varphi_t(D) = \int_{\varphi_t(D)} \operatorname{div} \mathbf{f}$ hızıyla değişir. Bu, diverjansın hareket eden bölge üzerindeki integralidir. Bu, @exr:dep-volume-rate alıştırmasıdır ve N2'deki diverjans anlamıyla, yani bir alanın birim alan başına alan üretme hızı olmasıyla uyumludur.

## Hacmi koruyan alanlar

$x' = v$, $v' = -\sin x$ sarkacının diverjansı $\partial v/\partial x + \partial(-\sin x)/\partial v = 0$'dır. Dolayısıyla akışı alanı korur ve bu, @ex:dep-variational-pendulum içindeki $\det X(1.5) = 1$ sonucunu açıklar. Aynısı, $C^2$ sınıfından bir $H$ fonksiyonuyla yazılan şu biçimdeki her sistem için de geçerlidir:
$$ x' = \frac{\partial H}{\partial v}(x, v) , \qquad v' = -\frac{\partial H}{\partial x}(x, v) $$ {#eq:dep-hamilton-form}
Bunun nedeni, bu sistemin diverjansının $\partial^2 H / \partial x \partial v - \partial^2 H / \partial v \partial x = 0$ olmasıdır. Sarkaç, $H = \tfrac12 v^2 - \cos x$ ile bu biçimdedir. Her $x'' = g(x)$ denklemi de, $H = \tfrac12 v^2 - G(x)$ ve $G' = g$ ile bu biçimdedir. @eq:dep-hamilton-form biçimindeki bir sistem bir Hamilton sistemidir ve Bölüm 10 bunları inceler. $H$ fonksiyonu bir ilk integraldir (@def:exu-first-integral), bu yüzden yörüngeler onun düzey eğrileri üzerinde yer alır ve akış alanı da korur.

Sürtünme ikinci özelliği ortadan kaldırır. $x' = v$, $v' = -\sin x - cv$ sönümlü sarkacının diverjansı $-c$'dir ve @prop:dep-volume gereğince akışı alanları $e^{-ct}$ ile çarpar. @fig:dep-liouville içindeki resim, iki akışın da hareket ettirdiği başlangıç durumlarından oluşan bir daireyi gösterir. Sürtünme yokken daire $H$'nin düzey eğrileri boyunca uzar ama alanı aynı kalır. $c = 0.4$ için daire küçülür ve alanı her $1.5$ zaman birimlik adımda $e^{-0.6} \approx 0.55$ çarpanıyla azalır.

::: figure fig:dep-liouville {fig=n4-dep-liouville width=0.85}
$(0, 1.5)$ merkezli $0.4$ yarıçaplı bir daire ve onun $1.5$, $3$ ve $4.5$ zamanlarında akış altındaki görüntüleri. Gri eğriler $H = \tfrac12 v^2 - \cos x$ düzey eğrileridir. Sürtünmesiz sarkaçta görüntüler gerilir ve her birinin alanı, dairenin alanı olan $0.503$'tür. $c = 0.4$ sürtünmeli sarkaçta alanlar $0.276$, $0.151$ ve $0.083$'tür, yani $0.503 e^{-0.4t}$.
:::

Hacmi koruyan bir akışın, çevresindeki bir yuvarın bütün noktalarını çeken bir denge noktası olamaz. Çünkü o zaman bir yuvar daha küçük hacimli daha küçük bir yuvarın içine taşınırdı. Diverjansı negatif olan bir akış, her sınırlı bölgenin hacmini $t \to \infty$ iken $0$'a götürür. @sec:dep-sensitive kısmındaki Lorenz denklemlerinin diverjansı $-41/3$'tür, yine de çözümleri bir araya gelmez: bir bölge bazı yönlerde incelirken başka bir yönde gerilir.

::: example ex:dep-liouville-linear (Düzlemde bir doğrusal sistem)
$A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$ olmak üzere $\mathbf{x}' = A\mathbf{x}$ için diverjans $a + d = \operatorname{tr} A$'dır. $x' = x$, $y' = -y$ gibi bir eyer alanı korur. $\operatorname{tr} A < 0$ olan bir odak ise alanları $e^{t \operatorname{tr} A}$ ile küçültür.
:::

::: check chk:dep-liouville
1. $A = \begin{bmatrix} 1 & 2 \\ 3 & -4 \end{bmatrix}$ için $e^{tA}$'yı hesaplamadan $\det e^{tA}$ değerini bulun.
2. $x' = y$, $y' = x - x^3 - y$ sisteminin akışı alanı korur mu? Birim karenin $t = 2$ anındaki görüntüsünün alanını bulun.
3. $\det D\varphi_t(\boldsymbol{\xi})$ neden hiçbir zaman negatif değildir?
:::
