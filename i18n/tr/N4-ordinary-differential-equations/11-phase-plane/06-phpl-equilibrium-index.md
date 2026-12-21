---
title: Bir denge noktasının indisi
source: content/N4-ordinary-differential-equations/11-phase-plane/06-phpl-equilibrium-index.md
source_hash: "a99f58b7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yalıtılmış bir denge noktasının etrafındaki küçük bir çemberin, yarıçapa bağlı olmayan bir indisi vardır. Bu sayı denge noktasına aittir. Doğrusal türdeki denge noktaları için bu sayı $+1$ ya da $-1$'dir ve büyük bir eğrinin indisi, içindeki denge noktalarının indislerinin toplamıdır. Kapalı bir yörüngenin indisinin $1$ olması ile birlikte bu, kapalı yörüngeleri dışlayan bir test verir.

::: definition def:phpl-index-equilibrium (Bir denge noktasının indisi)
$\mathbf{p}$, $\mathbf{f}$ için bir denge noktası olsun. $r_0 > 0$ öyle olsun ki $\mathbf{p}$ merkezli, yarıçapı $r_0$ olan kapalı daire $W$ içinde kalsın ve başka bir denge noktası içermesin. $\mathbf{p}$ **denge noktasının indisi** (index of an equilibrium) $I_{\mathbf{f}}(\mathbf{p}) = I_{\mathbf{f}}(\gamma_r)$ ile tanımlanır. Burada $\gamma_r(s) = \mathbf{p} + r(\cos 2\pi s, \sin 2\pi s)$ ve $0 < r \le r_0$'dır.
:::

::: lean def:phpl-index-equilibrium
:::

@thm:phpl-index-homotopy teoreminin 1. maddesi gereğince, $H(s, \lambda) = \gamma_{r + \lambda(r' - r)}(s)$ alınırsa indis $r$'ye bağlı değildir. Aynı tanım, $\mathbf{f}(\mathbf{p}) \ne \mathbf{0}$ olan bir $\mathbf{p}$ noktasında, @cor:phpl-index-disc gereğince $0$ verir.

::: proposition prop:phpl-index-types (Basit bir denge noktasının indisi)
$\mathbf{p}$ bir denge noktası olsun ve $A = D\mathbf{f}(\mathbf{p})$ için $\det A \ne 0$ olsun. O zaman $\mathbf{p}$ yalıtılmıştır ve $I_{\mathbf{f}}(\mathbf{p}) = \operatorname{sign} \det A$'dır. Yani bir eyerin indisi $-1$'dir; doğrusal sistemin düğümü, odağı ya da merkezi ise $+1$ indisine sahiptir.
:::

::: proof
$m = \min \{ \lVert A\mathbf{u} \rVert : \lVert \mathbf{u} \rVert = 1 \}$ olsun; bu sayı pozitiftir. $\mathbf{f}(\mathbf{p} + \mathbf{u}) = A\mathbf{u} + o(\lVert \mathbf{u} \rVert)$ olduğundan, $0 < \lVert \mathbf{u} \rVert \le r$ için $\lVert \mathbf{f}(\mathbf{p} + \mathbf{u}) - A\mathbf{u} \rVert < m \lVert \mathbf{u} \rVert \le \lVert A\mathbf{u} \rVert$ olacak şekilde bir $r > 0$ vardır. O zaman orada $\mathbf{f}(\mathbf{p} + \mathbf{u}) \ne \mathbf{0}$ olur, yani $\mathbf{p}$ yalıtılmıştır. @lem:phpl-dog, $\mathbf{f}(\gamma_r(s))$ ve $A(\gamma_r(s) - \mathbf{p})$ eğrilerine uygulandığında, $\mathbf{p}$'nin indisinin, $A\mathbf{u}$ doğrusal alanı için $\mathbf{u}(\varphi) = (\cos\varphi, \sin\varphi)$ birim çemberinin indisi olduğunu verir.

Bu alan için @eq:phpl-index-integral geçerlidir. $F + iG = A\mathbf{u}$ ile $F G' - G F' = \det(A\mathbf{u}, A\mathbf{u}') = \det A \cdot \det(\mathbf{u}, \mathbf{u}') = \det A$ olur, çünkü $\mathbf{u}' = (-\sin\varphi, \cos\varphi)$'dir. Böylece şu eşitlik elde edilir:
$$ I = \frac{\det A}{2\pi} \int_0^{2\pi} \frac{d\varphi}{\lVert A\mathbf{u}(\varphi) \rVert^2} . $$
Burada $\lVert A\mathbf{u} \rVert^2 = \mathbf{u}^T M \mathbf{u}$ ve $M = A^T A$'dır; bu, $\det M = (\det A)^2$ olan pozitif tanımlı bir matristir. Spektral teoreme göre $M = R \operatorname{diag}(\mu_1, \mu_2) R^T$ yazılır, burada $R$ bir dönmedir. Dönme $\varphi$'yi bir sabitle kaydırır ve bu, bir periyot üzerindeki integrali değiştirmez. Bu yüzden integral şöyle hesaplanır:
$$ \int_0^{2\pi} \frac{d\varphi}{\mu_1 \cos^2\varphi + \mu_2 \sin^2\varphi} = 4 \int_0^{\infty} \frac{dt}{\mu_1 + \mu_2 t^2} = \frac{2\pi}{\sqrt{\mu_1 \mu_2}} = \frac{2\pi}{|\det A|} , $$
Burada periyodun her çeyreğinde $t = \tan\varphi$ alınmıştır. Dolayısıyla $I = \det A / |\det A|$'dır. Determinant eyer için negatif, @thm:lsys-classification içindeki diğer türler için pozitiftir.
:::

@fig:phpl-index-types dört durumu gösteriyor. Eyer için, nokta çember üzerinde saat yönünün tersine bir kez dönerken alan saat yönünde bir kez döner. $\det A = 0$ olan bir denge noktasının indisi herhangi bir sayı olabilir: @fig:phpl-index-curve içindeki hesaba göre $z^n$ alanının $0$'da indisi $n$, $\bar z^n$ alanının indisi $-n$'dir.

::: figure fig:phpl-index-types {fig=n4-phpl-index-types panels=4 cols=4 width=1.0}
Dört doğrusal denge noktasının çevresindeki bir çember üzerinde alan; gri renkte birkaç yörünge de görülüyor. (a) $(x, -y)$ eyerinin indisi $-1$'dir. (b) $(-x, -2y)$ düğümü, (c) $(-x/4 - y, \, x - y/4)$ odağı ve (d) $(-y, x)$ merkezi $+1$ indisine sahiptir.
:::

## İndislerin toplamı

::: theorem thm:phpl-index-sum (Bir eğrinin indisi, içindeki indislerin toplamıdır)
$\mathbf{f}$ $C^2$ sınıfından olsun. $\gamma$, saat yönünün tersine dolanılan, parçalı $C^1$ basit kapalı bir eğri olsun ve $\gamma$ ile içi $W$ içinde kalsın. $\mathbf{f}$'nin $\gamma$ üzerinde sıfırı olmasın ve $\gamma$'nın içinde $\mathbf{p}_1, \dots, \mathbf{p}_k$ sıfırları bulunsun. O zaman şu eşitlik geçerlidir:
$$ I_{\mathbf{f}}(\gamma) = \sum_{j=1}^k I_{\mathbf{f}}(\mathbf{p}_j) . $$
:::

::: proof
$\mathbf{f} \ne \mathbf{0}$ olan $W_0$ kümesi üzerinde $\omega = (f \, dg - g \, df)/(f^2 + g^2)$ olsun; bu, @eq:phpl-index-integral içindeki formdur. Bu, @eq:green-angle-field içindeki $\mathbf{A}(\mathbf{f})$ alanının $\mathbf{f}$ ile bileşkesinin $d\mathbf{f}$ ile eşlenmesidir. $\mathbb{R}^2 \setminus \{ \mathbf{0} \}$ kümesinin her noktasının yakınında açı alanı, $C^\infty$ sınıfından bir $\Theta$ açı fonksiyonunun gradyanıdır. Bu yüzden $W_0$'ın her noktasının yakınında $\omega$ formu, $C^2$ sınıfından bir fonksiyon olan $\Theta \circ \mathbf{f}$'nin diferansiyelidir ve ikinci türevlerin simetrisinden dolayı skaler rotasyoneli $0$'dır.

$r_j$ yarıçaplarını öyle küçük seçin ki $\mathbf{p}_j$ merkezli, yarıçapı $r_j$ olan kapalı $D_j$ daireleri $\gamma$'nın içinde kalsın ve ayrık olsun. $\gamma$ ile $\partial D_j$ çemberleri arasındaki $D$ bölgesi $W_0$ içindedir; onu içeren bir açık küme de $W_0$ içindedir, çünkü $\mathbf{f}$'nin sıfırları kapalı bir küme oluşturur. @thm:green-general gereğince şu eşitlik geçerlidir:
$$ \oint_\gamma \omega - \sum_{j=1}^k \oint_{\partial D_j} \omega = \iint_D 0 \, dA = 0 , $$
Burada bütün eğriler saat yönünün tersine dolanılır. $2\pi$'ye bölün ve @eq:phpl-index-integral denklemini kullanın.
:::

Sonuç, yalnızca Green teoremi yüzünden $\mathbf{f}$'nin $C^2$ sınıfından olmasını ister. Sonuç, yalıtılmış sıfırları olan sürekli alanlar için de geçerlidir; ispatı yalnızca @thm:phpl-index-homotopy teoremini kullanır ama elimizdekinden daha fazla düzlem topolojisi gerektirir.

::: example ex:phpl-index-sum (Bir çemberin içinde üç denge noktası)
Sönümlü Duffing sistemi @eq:phpl-duffing, indisi $-1$ olan $(0, 0)$ eyerine ve indisi $+1$ olan $(\pm 1, 0)$ odaklarına sahiptir. @thm:phpl-index-sum teoremine göre, orijin merkezli yarıçapı $2$ olan çemberin indisi $1 + 1 - 1 = 1$'dir ve `Index` fonksiyonu $256$ nokta ile bunun için $1$ döndürür. Öte yandan büyük $(x, y)$ için $\mathbf{f}$, $(y, -x^3)$ gibi davranır ve büyük bir çember üzerinde bu alan bir kez döner; bu da sonuçla uyumludur. @fig:phpl-index-sum alanı büyük çember üzerinde ve üç küçük çember üzerinde gösteriyor.
:::

::: figure fig:phpl-index-sum {fig=n4-phpl-index-sum width=0.9}
Sönümlü Duffing sisteminin @eq:phpl-duffing alanı, yarıçapı $2$ olan çember üzerinde (vurgu renkli oklar) ve denge noktaları etrafındaki yarıçapı $0.3$ olan çemberler üzerinde (koyu oklar). Küçük çemberlerin indisleri soldan sağa $+1$, $-1$ ve $+1$'dir ve toplamları olan $1$, büyük çemberin indisidir.
:::

## Kapalı yörüngeler

Kapalı bir yörünge boyunca alan, bir çözümün hız vektörüdür; bu yüzden yörüngeye teğettir. İndisi, basit kapalı bir eğrinin teğetinin dönme sayısıdır. Hopf 1935'te bu sayının her zaman $\pm 1$ olduğunu ispatladı.

::: lemma lem:phpl-hopf (Dönen teğet)
$\gamma \colon [0, 1] \to \mathbb{R}^2$, $C^1$ sınıfından basit bir kapalı eğri olsun; $\gamma'(s) \ne \mathbf{0}$ ve $\gamma'(0) = \gamma'(1)$ olsun. O zaman $\gamma'$ eğrisinin $\mathbf{0}$ etrafındaki dolanım sayısı, $\gamma$ saat yönünün tersine dolanılıyorsa $+1$, saat yönünde dolanılıyorsa $-1$'dir.
:::

Lemmayı burada ispatlamıyoruz. Hopf'un kiriş dönüşümüyle ispatı @exr:phpl-hopf alıştırmasıdır ve eğriler ile yüzeyler üzerine olan G3 cildi bunu ikinci bölümünde dönen teğetler teoremi olarak ispatlar.

::: theorem thm:phpl-orbit-encloses (Kapalı bir yörünge denge noktalarını çevreler)
$\Gamma$, @eq:phpl-system sisteminin saat yönünün tersine dolanılan, içi $W$ içinde kalan kapalı bir yörüngesi olsun. O zaman $I_{\mathbf{f}}(\Gamma) = 1$'dir. $\mathbf{f}$ $C^2$ sınıfındansa $\Gamma$'nın içinde bir denge noktası vardır ve içinde sonlu sayıda denge noktası varsa indislerinin toplamı $1$'dir.
:::

::: proof
$\mathbf{x}$, $\Gamma$ üzerinde en küçük periyodu $T$ olan bir çözüm olsun ve $\gamma(s) = \mathbf{x}(Ts)$ alın. O zaman $\gamma$, $C^1$ sınıfından basit bir kapalı eğridir ve $\gamma' = T \mathbf{f}(\gamma) \ne \mathbf{0}$, $\gamma'(0) = \gamma'(1)$ olur. Yani $\mathbf{f} \circ \gamma$, $\gamma'$'nın pozitif bir katıdır ve @lem:phpl-hopf lemmasına göre dolanım sayısı, $\gamma$'nın yönünün işaretiyle $\pm 1$'dir. $\mathbf{x}$ saat yönünün tersine dolanıyorsa bu, $I_{\mathbf{f}}(\Gamma) = 1$ demektir. Saat yönünde dolanıyorsa dolanım sayısı $-1$'dir ve $\Gamma$'yı saat yönünün tersine dolanmak işareti değiştirir; yani yine $I_{\mathbf{f}}(\Gamma) = 1$ olur.

$\mathbf{f}$ $C^2$ sınıfından olsun. $\Gamma$'nın içinde denge noktası olmasaydı, $k = 0$ ile @thm:phpl-index-sum teoremi $I_{\mathbf{f}}(\Gamma) = 0$ verirdi. Son iddia @thm:phpl-index-sum teoremidir.
:::

Demek ki kapalı bir yörünge, içiyle birlikte, denge noktası olmayan bir bölgede bulunamaz ve tek bir eyerden başka bir şeyi çevreleyemez. Halkanın deliği bir denge noktası içerdiği sürece, denge noktası olmayan bir halkada yine de bulunabilir. İki örnek bunun nasıl kullanıldığını gösteriyor.

::: example ex:phpl-lv-index (Çevrimler birlikte var olma noktasını çevreler)
@thm:phpl-lotka-volterra teoreminde çevrimler $\mathbf{p} = (c/d, a/b)$ noktasını çevreler. $\mathbf{p}$ noktasındaki Jacobi matrisi $\begin{pmatrix} 0 & -bc/d \\ ad/b & 0 \end{pmatrix}$'dir; determinantı $ac > 0$ olduğundan $I_{\mathbf{f}}(\mathbf{p}) = 1$ olur. Bu, @thm:phpl-orbit-encloses ile uyumludur.
:::

::: example ex:phpl-competition-no-cycle (Rekabet eden türler salınım yapmaz)
@eq:phpl-competition ile verilen rekabet eden türler için kapalı bir yörünge eksenlerle kesişemez, çünkü eksenler değişmezdir ve yörüngelerden oluşur. Bu yüzden yörünge açık $Q$ kadranında yer alır. $Q$'nun tümleyeni bağlantılıdır, sınırsızdır ve yörüngeyle ayrıktır; bu yüzden dışta yer alır ve yörüngenin içi $Q$ içindedir. $Q$ içindeki tek denge noktası, indisi $-1$ olan $(1, 1)$ eyeridir. @thm:phpl-orbit-encloses teoremine göre kapalı bir yörünge yoktur.
:::

::: check chk:phpl-equilibrium-index
1. $x' = 2x + y$, $y' = x - 3y$ sisteminin $(0, 0)$ denge noktasının indisi kaçtır?
2. $C^2$ sınıfından bir alanın tam iki denge noktası var ve ikisi de eyer. Bu alanın kapalı bir yörüngesi olabilir mi?
3. Kapalı bir yörünge, $\det D\mathbf{f} \ne 0$ olan üç denge noktasını çevreliyor. Bunlardan en çok kaçı eyer olabilir?
:::
