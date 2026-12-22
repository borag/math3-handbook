---
title: Şekil operatörü
source: content/G3-curves-and-surfaces/05-gauss-map/02-gmap-shape-operator.md
source_hash: "3461d197"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gauss dönüşümünün diferansiyeli, her teğet düzlemi kendi içine gönderen bir doğrusal dönüşümdür. İşaret değiştirildiğinde bu dönüşüm bu bölümün ana nesnesi olur. İşareti, normaline doğru bükülen bir yüzey pozitif sayılar alacak biçimde seçilir.

## Şekil operatörü öz-eşleniktir

::: definition def:gmap-shape-operator (Şekil operatörü)
$S$, Gauss dönüşümü $\mathbf{N}$ olan yönlendirilmiş bir regüler yüzey olsun ve $\mathbf{p} \in S$ olsun. $S$ yüzeyinin $\mathbf{p}$ noktasındaki **şekil operatörü** (shape operator) şu doğrusal dönüşümdür:
$$ W_{\mathbf{p}} = -d\mathbf{N}_{\mathbf{p}} \colon T_{\mathbf{p}}S \to T_{\mathbf{p}}S . $$
Buna [Weingarten dönüşümü]{.idx} de denir. Bir haritada $W(\mathbf{x}_u) = -\mathbf{N}_u$ ve $W(\mathbf{x}_v) = -\mathbf{N}_v$ olur.
:::

::: lean def:gmap-shape-operator
:::

Yönlendirmeyi değiştirdiğimizde $\mathbf{N}$ ve $W_{\mathbf{p}}$ işaret değiştirir. Teğet düzlem, $\mathbb{R}^3$ uzayının iç çarpımını, yani Bölüm 4'teki birinci temel formu taşır. Bu iç çarpıma göre şekil operatörü [[self-adjoint-operator|öz-eşlenik]] bir operatördür (@def:cip-self-adjoint).

::: theorem thm:gmap-self-adjoint (Şekil operatörü öz-eşleniktir)
Her $\mathbf{w}_1, \mathbf{w}_2 \in T_{\mathbf{p}}S$ için
$$ \langle W_{\mathbf{p}}(\mathbf{w}_1), \mathbf{w}_2 \rangle = \langle \mathbf{w}_1, W_{\mathbf{p}}(\mathbf{w}_2) \rangle . $$
:::

::: proof
$\mathbf{x}(u_0, v_0) = \mathbf{p}$ olacak biçimde bir $\mathbf{x}$ haritası alın. İki taraf da $(\mathbf{w}_1, \mathbf{w}_2)$ üzerinde çift doğrusaldır ve $\mathbf{x}_u$, $\mathbf{x}_v$ ikilisi $T_{\mathbf{p}}S$ için bir tabandır. Bu yüzden $\langle W(\mathbf{x}_u), \mathbf{x}_v \rangle = \langle \mathbf{x}_u, W(\mathbf{x}_v) \rangle$ eşitliğini göstermek yeter, yani $\langle \mathbf{N}_u, \mathbf{x}_v \rangle = \langle \mathbf{x}_u, \mathbf{N}_v \rangle$. Normal, teğet düzleme ortogonaldir. Bu yüzden bütün tanım kümesinde $\langle \mathbf{N}, \mathbf{x}_u \rangle = 0$ ve $\langle \mathbf{N}, \mathbf{x}_v \rangle = 0$ olur. Birinci özdeşliğin $v$'ye, ikincinin $u$'ya göre türevi şunları verir:
$$ \langle \mathbf{N}_v, \mathbf{x}_u \rangle + \langle \mathbf{N}, \mathbf{x}_{uv} \rangle = 0 , \qquad \langle \mathbf{N}_u, \mathbf{x}_v \rangle + \langle \mathbf{N}, \mathbf{x}_{vu} \rangle = 0 . $$
Harita pürüzsüzdür, bu yüzden @thm:schwarz ile $\mathbf{x}_{uv} = \mathbf{x}_{vu}$ olur. İki özdeşliği birbirinden çıkarın.
:::

::: lean thm:gmap-self-adjoint
:::

## İkinci temel form

Bir iç çarpım uzayındaki öz-eşlenik bir $W$ dönüşümü, $\mathbf{w} \mapsto \langle W\mathbf{w}, \mathbf{w} \rangle$ ile verilen [[quadratic-form|kuadratik form]]u (@def:quadratic-form) verir ve bu form dönüşümü belirler.

::: definition def:gmap-second-form (İkinci temel form)
$S$ yüzeyinin $\mathbf{p}$ noktasındaki **ikinci temel form**u (second fundamental form), $T_{\mathbf{p}}S$ üzerindeki şu kuadratik formdur:
$$ II_{\mathbf{p}}(\mathbf{w}) = \langle W_{\mathbf{p}}(\mathbf{w}), \mathbf{w} \rangle = -\langle d\mathbf{N}_{\mathbf{p}}(\mathbf{w}), \mathbf{w} \rangle . $$
:::

::: lean def:gmap-second-form
:::

$W_{\mathbf{p}}$ gibi $II_{\mathbf{p}}$ formu da yönlendirmeyle birlikte işaret değiştirir. Birinci temel form $I_{\mathbf{p}}$ teğet vektörleri ölçer, $II_{\mathbf{p}}$ ise normalin bu vektörler boyunca nasıl döndüğünü ölçer. Bir haritada ikinci formun, birincisi gibi, üç katsayısı vardır.

::: lemma lem:gmap-second-form-coefficients (İkinci formun katsayıları)
Harita normali $\mathbf{N}$ olan bir $\mathbf{x}$ haritasında şu katsayıları tanımlayalım:
$$ e = \langle \mathbf{N}, \mathbf{x}_{uu} \rangle , \qquad f = \langle \mathbf{N}, \mathbf{x}_{uv} \rangle , \qquad g = \langle \mathbf{N}, \mathbf{x}_{vv} \rangle . $$ {#eq:gmap-efg}
O zaman $e = -\langle \mathbf{N}_u, \mathbf{x}_u \rangle$, $f = -\langle \mathbf{N}_u, \mathbf{x}_v \rangle = -\langle \mathbf{N}_v, \mathbf{x}_u \rangle$, $g = -\langle \mathbf{N}_v, \mathbf{x}_v \rangle$ olur ve
$$ II_{\mathbf{p}}(a\,\mathbf{x}_u + b\,\mathbf{x}_v) = e\,a^2 + 2f\,ab + g\,b^2 = \begin{pmatrix} a & b \end{pmatrix} B \begin{pmatrix} a \\ b \end{pmatrix} , \qquad B = \begin{pmatrix} e & f \\ f & g \end{pmatrix} . $$ {#eq:gmap-matrix}
:::

::: proof
$\langle \mathbf{N}, \mathbf{x}_u \rangle = 0$ özdeşliğinin $u$'ya göre türevi $\langle \mathbf{N}_u, \mathbf{x}_u \rangle + \langle \mathbf{N}, \mathbf{x}_{uu} \rangle = 0$ olur ve bu $e$'yi verir. $f$ için formüller @thm:gmap-self-adjoint ispatındaki özdeşliklerdir. $\langle \mathbf{N}, \mathbf{x}_v \rangle = 0$ özdeşliğinin $v$'ye göre türevi $g$'yi verir. Son olarak,
$$ II(a\,\mathbf{x}_u + b\,\mathbf{x}_v) = -\langle a\,\mathbf{N}_u + b\,\mathbf{N}_v, \ a\,\mathbf{x}_u + b\,\mathbf{x}_v \rangle = e\,a^2 + 2f\,ab + g\,b^2 . $$
:::

::: lean lem:gmap-second-form-coefficients
:::

Gauss ikinci formu $D$, $D'$, $D''$ harfleriyle yazdı ve birçok kitap $L$, $M$, $N$ yazar. Biz do Carmo'yu izleyerek $e$, $f$, $g$ harflerini kullanıyoruz [@docarmo2016]. @eq:ffm-matrix ile verilen $M$ matrisi ve $B$ matrisi ikisi de simetriktir, ama yalnızca $M$ pozitif tanımlıdır.

## Yükseklik olarak ikinci form

İkinci temel formun doğrudan bir anlamı vardır: yüzeyin teğet düzleminin ne kadar üstüne çıktığını ölçer.

::: proposition prop:gmap-height (İkinci form, yüksekliğin Hesse matrisidir)
$\mathbf{p} = \mathbf{0}$, $T_{\mathbf{p}}S$ düzlemi $xy$ düzlemi ve $\mathbf{N}(\mathbf{p}) = (0, 0, 1)$ olacak biçimde koordinatlar seçin. $\mathbf{p}$ yakınında yüzey, $h(0, 0) = 0$ ve $\nabla h(0, 0) = \mathbf{0}$ olan bir $z = h(x, y)$ grafiğidir ve $\mathbf{w} = (a, b, 0) \in T_{\mathbf{p}}S$ için
$$ II_{\mathbf{p}}(\mathbf{w}) = \begin{pmatrix} a & b \end{pmatrix} \operatorname{Hess} h(0, 0) \begin{pmatrix} a \\ b \end{pmatrix} , \qquad h(a, b) = \tfrac{1}{2}\, II_{\mathbf{p}}(\mathbf{w}) + o(a^2 + b^2) . $$ {#eq:gmap-height}
:::

::: proof
@prop:rsf-local-graph ile $\mathbf{p}$'nin bir komşuluğu teğet düzlem üzerinde bir grafiktir. Yani $h(0, 0) = 0$ olan bir $z = h(x, y)$ grafiğidir. $z = 0$ düzlemi $\mathbf{0}$ noktasında teğettir, bu yüzden $\nabla h(0, 0) = \mathbf{0}$ olur. $\mathbf{x}(x, y) = (x, y, h(x, y))$ haritası için $\mathbf{x}_x \times \mathbf{x}_y = (-h_x, -h_y, 1)$ olur ve bu orijinde $(0, 0, 1)$'dir. Böylece harita normali, $\mathbf{p}$ noktasında verilen yönlendirmeyle uyuşur. $\mathbf{x}_{xx} = (0, 0, h_{xx})$, $\mathbf{x}_{xy} = (0, 0, h_{xy})$ ve $\mathbf{x}_{yy} = (0, 0, h_{yy})$ olduğundan @eq:gmap-efg, orijinde $e = h_{xx}$, $f = h_{xy}$, $g = h_{yy}$ verir. Demek ki $B$, $h$ fonksiyonunun $(0, 0)$ noktasındaki [[hessian-matrix|Hesse matrisi]]dir (@def:hessian) ve orada $\mathbf{x}_x$, $\mathbf{x}_y$ vektörleri $(1, 0, 0)$, $(0, 1, 0)$'dır. İkinci ifade, ikinci mertebeden Taylor formülüdür (@thm:taylor-second-order-rn), çünkü $h$ ve gradyanı orijinde sıfırdır.
:::

Yani ikinci mertebeye kadar yüzey, teğet düzlemi üzerinde $\frac{1}{2} II_{\mathbf{p}}$ fonksiyonunun grafiğidir. $II_{\mathbf{p}}(\mathbf{w}) > 0$ ise yüzey $\mathbf{w}$ yönünde $\mathbf{N}$'ye doğru yükselir, $II_{\mathbf{p}}(\mathbf{w}) < 0$ ise $\mathbf{N}$'den uzaklaşarak alçalır.

::: example ex:gmap-forms (Düzlem, küre, silindir ve eyer)
1. Bir düzlemde $\mathbf{N}$ sabittir, bu yüzden $W = 0$ ve $II = 0$ olur.
2. Dışa doğru normalli $r$ yarıçaplı kürede $d\mathbf{N} = \frac{1}{r}\,\mathrm{id}$ olur, bu yüzden $W = -\frac{1}{r}\,\mathrm{id}$ ve $II(\mathbf{w}) = -\lVert \mathbf{w} \rVert^2/r$ olur. İçe doğru normalle $II(\mathbf{w}) = \lVert \mathbf{w} \rVert^2/r$ olur. @eq:rsf-spherical haritasında harita normali $\mathbf{x}_\theta \times \mathbf{x}_\varphi = \cos\varphi\,\mathbf{x}$, yani dışa doğru normaldir ve birim kürede $e = -\cos^2\varphi$, $f = 0$, $g = -1$ olur.
3. $\mathbf{x}(u, v) = (r\cos u, r\sin u, v)$ silindirinde $\mathbf{x}_u \times \mathbf{x}_v = (r\cos u, r\sin u, 0)$ olur, bu yüzden $\mathbf{N} = (\cos u, \sin u, 0)$ dışa doğrudur. $\mathbf{x}_{uu} = (-r\cos u, -r\sin u, 0)$ ve $\mathbf{x}_{uv} = \mathbf{x}_{vv} = \mathbf{0}$ olduğundan $e = -r$ ve $f = g = 0$ bulunur. $\mathbf{x}_u/r$ birim vektörü için $II = -1/r$ olur, ana doğruların doğrultusu olan $\mathbf{x}_v$ için ise $II = 0$ olur.
4. Orijindeki $z = xy$ eyeri, $h = xy$ ile @prop:gmap-height içindeki konumdadır. Hesse matrisinin elemanları $0, 1, 1, 0$'dır, bu yüzden $II_{\mathbf{0}}(a, b, 0) = 2ab$ olur. Bu form $a = b$ köşegeninde pozitif, $a = -b$ köşegeninde negatiftir.
:::

::: check chk:gmap-shape-operator
1. $z = 3x^2 - xy + y^2$ grafiği için orijinde $e$, $f$, $g$ değerlerini bulun.
2. $r$ yarıçaplı kürenin $r\,\mathbf{x}(\theta, \varphi)$ haritasındaki $B$ matrisinin, birinci temel formunun $M$ matrisinin $-1/r$ katı olduğunu gösterin.
:::
