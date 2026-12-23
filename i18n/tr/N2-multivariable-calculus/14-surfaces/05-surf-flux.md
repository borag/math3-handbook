---
title: Yönlendirme ve akı
source: content/N2-multivariable-calculus/14-surfaces/05-surf-flux.md
source_hash: "e4aff902"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir akışkan $\mathbf{F}$ hız alanıyla uzayda aksın ve akışın içinde alanı $\Delta S$ olan küçük, düz bir ağ tutalım. Kısa bir $\Delta t$ süresinde ağdan ne kadar akışkan geçer? $\mathbf{F}$ sabitse, geçen akışkan, tabanı ağ ve ayrıtı $\mathbf{F} \, \Delta t$ olan eğik bir prizmayı doldurur. $\mathbf{n}$, ağın bir birim normali olsun. Prizmanın yüksekliği, ayrıtın $\mathbf{n}$ yönündeki bileşeni olan $|\mathbf{F} \cdot \mathbf{n}| \, \Delta t$'dir. Bu yüzden hacmi $|\mathbf{F} \cdot \mathbf{n}| \, \Delta t \, \Delta S$ olur.

$\mathbf{F} \cdot \mathbf{n}$ işareti bize yönü söyler. Akışkan $\mathbf{n}$'nin gösterdiği tarafa doğru geçiyorsa işaret pozitiftir, öbür yöne geçiyorsa negatiftir. Bu yüzden ağdan akış hızı, işaretiyle sayılan $(\mathbf{F} \cdot \mathbf{n}) \, \Delta S$'dir. Eğri bir yüzeyden akış hızı da $\mathbf{F} \cdot \mathbf{n}$'nin integralidir. Bu sayı $\mathbf{n}$ seçimine bağlıdır, bu yüzden önce yüzeyin bir tarafını seçmeliyiz.

## Yönlendirme

::: definition def:orientation-surface (Bir yüzeyin yönlendirmesi)
$S$ bir yüzey olsun. $S$'nin her pürüzsüz $\mathbf{p}$ noktasına, $S$'nin $\mathbf{p}$ noktasındaki teğet düzlemine ortogonal bir $\mathbf{n}(\mathbf{p})$ birim vektörü karşılık getiren sürekli bir $\mathbf{n}$ dönüşümüne, $S$'nin bir **yönlendirme**si (orientation) denir. Yönlendirmesi verilmiş bir yüzey bir [yönlendirilmiş yüzey]{.idx}dir, yönlendirmesi olan bir yüzey de [yönlendirilebilir]{.idx}dir.
:::

::: lean def:orientation-surface
:::

Her pürüzsüz noktada teğet düzleme ortogonal iki birim vektör vardır ve bir yönlendirme bunlardan birini sürekli bir biçimde seçer. $\mathbf{n}$ bir yönlendirmeyse $-\mathbf{n}$ de bir yönlendirmedir.

Bir $\mathbf{r}$ regüler yüzey yaması, $(u, v)$ noktası $D$ içinde olan $\mathbf{r}(u, v)$ noktalarının bir yönlendirmesini verir:
$$ \mathbf{n} = \frac{\mathbf{r}_u \times \mathbf{r}_v}{\lVert \mathbf{r}_u \times \mathbf{r}_v \rVert} . $$
Buna yamanın yönlendirmesi deriz. @ex:surf-sphere-normal örneğindeki küre için bu, dış birim normal olan $\mathbf{r}/a$'dır ve bu formül kürenin tamamında süreklidir, bu yüzden küre yönlendirilebilirdir. Aynısı simit için de geçerlidir. Bir grafik için $(x, y, f(x, y))$ yamasının yönlendirmesi, @eq:surf-graph-normal gereğince yukarı doğrudur. Küre, simit ya da bir küpün sınırı gibi kapalı bir yüzeyde, başka türlü söylemediğimiz sürece [dış normal]{.idx}i kullanırız.

## Möbius şeridi

Uzun bir kâğıt şerit alın, bir ucuna yarım tur verin ve iki ucu birbirine yapıştırın. Ortaya bir **Möbius şeridi** (Möbius band) çıkar. Onu, uzunluğu 1 olan bir doğru parçasıyla parametrize ederiz. Doğru parçasının merkezi $xy$-düzleminde yarıçapı 2 olan çemberin üzerinde döner ve merkez bir tur atarken doğru parçası yarım tur döner:
$$ \mathbf{r}(u, v) = \Big( \big( 2 + v \cos\tfrac{u}{2} \big) \cos u, \ \big( 2 + v \cos\tfrac{u}{2} \big) \sin u, \ v \sin\tfrac{u}{2} \Big) , \quad (u, v) \in [0, 2\pi] \times \big[ -\tfrac{1}{2}, \tfrac{1}{2} \big] . $$ {#eq:surf-mobius}
$u = 0$ için doğru parçası yataydır ve $(1.5, 0, 0)$ noktasından $(2.5, 0, 0)$ noktasına uzanır. $u$, 0'dan $2\pi$'ye giderken $u/2$ açısı 0'dan $\pi$'ye gider, bu yüzden doğru parçası baş aşağı döner. Şeridin iki ucu bir bükümle yapıştırılır: $\mathbf{r}(2\pi, v) = \mathbf{r}(0, -v)$.

Formül $\mathbf{r}$'yi bütün gerçek $u$ değerleri için tanımlar ve $\mathbf{r}(u + 2\pi, v) = \mathbf{r}(u, -v)$ ile kendini tekrarlar. Bu yüzden aynı dönüşüm $[u_0 - \pi, u_0 + \pi] \times [-\tfrac12, \tfrac12]$ üzerinde de şeridi örter, yalnızca dikiş öbür tarafta kalır. Şeridin kenarında olmayan her noktası pürüzsüz bir noktadır.

::: proposition prop:mobius-not-orientable (Möbius şeridinin yönlendirmesi yoktur)
@eq:surf-mobius ile verilen Möbius şeridi yönlendirilebilir değildir.
:::

::: proof
Merkez çember $\mathbf{c}(u) = \mathbf{r}(u, 0) = (2\cos u, 2\sin u, 0)$ üzerinde $\mathbf{r}_u = (-2\sin u, 2\cos u, 0)$ ve $\mathbf{r}_v = (\cos\tfrac{u}{2} \cos u, \ \cos\tfrac{u}{2} \sin u, \ \sin\tfrac{u}{2})$ olur. Bunların vektörel çarpımı şudur:
$$ \mathbf{N}(u, 0) = 2 \Big( \cos u \sin\tfrac{u}{2}, \ \sin u \sin\tfrac{u}{2}, \ -\cos\tfrac{u}{2} \Big) , $$
yani uzunluğu 2 olan bir vektör. Bu yüzden $\mathbf{N}(0, 0) = (0, 0, -2)$ iken $\mathbf{N}(2\pi, 0) = (0, 0, 2)$ olur ve her ikisi de aynı $\mathbf{c}(0) = \mathbf{c}(2\pi) = (2, 0, 0)$ noktasındadır.

$\mathbf{n}$, şeridin bir yönlendirmesi olsun. $\mathbf{c}(u)$ noktasında $\mathbf{n}(\mathbf{c}(u))$ vektörü teğet düzleme ortogonal bir birim vektördür, yani $\pm \mathbf{N}(u, 0)/2$'dir. Şöyle tanımlayalım:
$$ \lambda(u) = \mathbf{n}\big( \mathbf{c}(u) \big) \cdot \frac{\mathbf{N}(u, 0)}{2} , \quad 0 \le u \le 2\pi . $$
O zaman her $u$ için $\lambda(u)$, $1$ ya da $-1$'dir. $\mathbf{n}$, $\mathbf{c}$ ve $\mathbf{N}$ sürekli olduğundan $\lambda$ da süreklidir. Ara değer teoremi gereğince, bir aralıkta yalnızca $\pm 1$ değerlerini alan sürekli bir fonksiyon sabittir. Ama $\mathbf{n}(\mathbf{c}(2\pi)) = \mathbf{n}(\mathbf{c}(0))$ ve $\mathbf{N}(2\pi, 0) = -\mathbf{N}(0, 0)$ olduğundan $\lambda(2\pi) = -\lambda(0)$ çıkar. Bu bir çelişkidir.
:::

::: lean prop:mobius-not-orientable
:::

@fig:surf-mobius ispatı gösterir: bir normal vektörü sürekli tutarak merkez çemberin çevresinde bir kez dolaştırırsanız, vektör öbür tarafı göstererek geri gelir. Şeridin yalnızca bir yüzü vardır. Merkez çember boyunca yürüyen bir karınca başlangıç noktasına baş aşağı döner: kâğıdın üzerinde aynı yerde durur ama başlangıçta altında kalan yüzdedir.

::: figure fig:surf-mobius {fig=n2-mobius width=0.75}
@eq:surf-mobius ile verilen Möbius şeridi. Oklar, merkez çemberin sekiz noktasında, $u = 0, \pi/4, \dots, 7\pi/4$ için ve sonda $u = 2\pi$ için $\mathbf{N}(u, 0)/2$ normalini gösterir. Normal sürekli döner ve sonda, başlangıçta aşağıyı gösterirken şimdi yukarıyı gösterir. $u = 0$ noktasındaki koyu ok ile $u = 2\pi$ noktasındaki açık renkli ok aynı noktadadır. Okların şeridin arkasında kalan kısımları, soluk renkte şeridin içinden görünür.
:::

## Akı

::: definition def:flux-integral (Akı integrali)
$\mathbf{r}$, parametre tanım kümesi $D$ olan bir regüler yüzey yaması olsun, $S = \mathbf{r}(D)$ olsun ve $\mathbf{F}$, $S$'yi içeren bir açık küme üzerinde sürekli bir vektör alanı olsun. $\mathbf{F}$'nin $S$'den geçen **akı integrali** (flux integral) şudur:
$$ \iint_S \mathbf{F} \cdot d\mathbf{S} = \iint_D \mathbf{F}\big( \mathbf{r}(u, v) \big) \cdot \big( \mathbf{r}_u \times \mathbf{r}_v \big) \, dA . $$ {#eq:surf-flux}
Görüntüleri yalnızca kenarları boyunca kesişen sonlu sayıda yamadan oluşan yönlendirilmiş bir yüzey alın ve her yamaya yüzeyin yönlendirmesini verin. O zaman akı integrali, yamalar üzerindeki integrallerin toplamıdır.
:::

::: lean def:flux-integral
:::

$d\mathbf{S} = (\mathbf{r}_u \times \mathbf{r}_v) \, du \, dv$ simgesi [vektörel alan elemanı]{.idx}dır. $\mathbf{n}$ yamanın yönlendirmesi olmak üzere, $D$ içinde $\mathbf{r}_u \times \mathbf{r}_v = \mathbf{n} \, \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert$ olduğundan $d\mathbf{S} = \mathbf{n} \, dS$ olur ve şunu elde ederiz:
$$ \iint_S \mathbf{F} \cdot d\mathbf{S} = \iint_S \mathbf{F} \cdot \mathbf{n} \, dS . $$ {#eq:surf-flux-normal}
Akı, bu kısmın başındaki akışkan resminde olduğu gibi, $\mathbf{F}$'nin normal bileşeninin yüzey integralidir. @fig:surf-flux-through-surface bir yüzeyi kesen bir alanı ve onun birkaç noktadaki normal bileşenini gösterir.

::: figure fig:surf-flux-through-surface {fig=n2-flux-through-surface width=0.7}
Gri çizilen sabit $\mathbf{F} = (0.4, 0.2, 1)$ alanı, $[-1.5, 1.5]^2$ karesi üzerinde $f(x, y) = 0.3 \sin(x) \cos(y)$ fonksiyonunun grafiğini keser. Renkli oklar, yukarı doğru yönlendirmenin $\mathbf{n}$ birim normalleridir. Yüzeyden akı, $\mathbf{F} \cdot \mathbf{n}$'nin integralidir. Alan her yerde yukarı doğru geçtiği için burada $\mathbf{F} \cdot \mathbf{n}$ her noktada pozitiftir.
:::

$\mathbf{n}$ yerine $-\mathbf{n}$ kullanırsak akının işareti değişir. Yönlendirilebilir bir yüzeyde akının bir anlamı olması için önce yönlendirme sabitlenmelidir. Möbius şeridinde akının hiçbir anlamı yoktur.

## Örnekler

::: example ex:surf-radial-flux (Bir küreden radyal bir alanın akısı)
$\mathbf{F}(\mathbf{x}) = \mathbf{x}$ olsun ve $S$, dış normalli, yarıçapı $a$ olan küre olsun. @eq:surf-sphere-normal gereğince $\mathbf{N} = a \sin\varphi \, \mathbf{r}$ olduğundan şunu buluruz:
$$ \mathbf{F}(\mathbf{r}) \cdot \mathbf{N} = a \sin\varphi \, \lVert \mathbf{r} \rVert^2 = a^3 \sin\varphi , \qquad \iint_S \mathbf{F} \cdot d\mathbf{S} = \int_0^{2\pi} \int_0^\pi a^3 \sin\varphi \, d\varphi \, d\theta = 4\pi a^3 . $$
@eq:surf-flux-normal ile daha hızlıdır: küre üzerinde $\mathbf{F} \cdot \mathbf{n} = \mathbf{x} \cdot \mathbf{x}/a = a$ olur, bu yüzden akı, $a$ ile $4\pi a^2$ alanının çarpımıdır.
:::

::: example ex:surf-inverse-square (Uzaklığın karesiyle ters orantılı bir alan)
Orijindeki bir noktasal yükün elektrik alanı, $\mathbf{E}(\mathbf{x}) = \mathbf{x} / \lVert \mathbf{x} \rVert^3$ alanının bir katıdır. Uzunluğu olan $1/\lVert \mathbf{x} \rVert^2$, uzaklığın karesiyle azalır. Yarıçapı $a$ olan, dış normalli küre üzerinde $\mathbf{E} \cdot \mathbf{n} = (\mathbf{x}/a^3) \cdot (\mathbf{x}/a) = 1/a^2$ olduğundan şunu buluruz:
$$ \iint_S \mathbf{E} \cdot d\mathbf{S} = \frac{1}{a^2} \cdot 4\pi a^2 = 4\pi . $$
Akı her yarıçap için aynıdır. Alan, uzaklıkla, kürenin alanının büyüdüğü hızla aynı hızda zayıflar. Bölüm 15'te Gauss teoremi bunu açıklar ve akının, orijini saran her kapalı yüzeyden $4\pi$ olduğunu gösterir.
:::

$D$ üzerindeki $z = f(x, y)$ grafiği için, yukarı doğru yönlendirmeyle, @eq:surf-graph-normal, $\mathbf{F} = (P, Q, R)$ alanının akısını şöyle verir:
$$ \iint_S \mathbf{F} \cdot d\mathbf{S} = \iint_D \big( -P f_x - Q f_y + R \big) \, dA , $$ {#eq:surf-graph-flux}
burada $P$, $Q$ ve $R$, $(x, y, f(x, y))$ noktasında hesaplanır. Dik aşağı yağan yağmurun alanı $\mathbf{F} = (0, 0, -c)$'dir ve formül, $D$ üzerindeki her $z = f(x, y)$ çatısı için $-c \operatorname{area}(D)$ verir. Bir çatının tuttuğu yağmur, biçimine değil yalnızca gölgesine bağlıdır.

::: example ex:surf-cube-flux (Bir küpten çıkan akı)
$S$, dış normalli $[0, 1]^3$ küpünün sınırı olsun ve $\mathbf{F}(x, y, z) = (x, y, z)$ olsun. Her yüzde dış normal, $\pm \mathbf{e}_i$ sabit vektörüdür ve @eq:surf-flux-normal eşitliğini yüz yüz uygularız. $x = 1$ yüzünde $\mathbf{n} = \mathbf{e}_1$ ve $\mathbf{F} \cdot \mathbf{n} = x = 1$ olur, bu yüzden bu yüz kendi alanı olan 1'i verir. $x = 0$ yüzünde $\mathbf{n} = -\mathbf{e}_1$ ve $\mathbf{F} \cdot \mathbf{n} = -x = 0$ olur. Öbür dört yüz de aynı biçimde davranır ve küpten çıkan akı $1 + 1 + 1 = 3$ olur. Bu, küpün hacminin 3 katıdır. Bölüm 15'te nedenini görürüz: 3 sayısı, bu alanın diverjansı olan $\partial x/\partial x + \partial y/\partial y + \partial z/\partial z$ ifadesidir.
:::

::: check chk:surf-flux
1. $\mathbf{F} = (0, 0, z)$ alanının yarıçapı $a$ olan küreden çıkan akısını hesaplayın. @ex:surf-sphere-z2 örneğinden yararlanın.
2. $\mathbf{F} = (y, -x, 0)$ alanının yarıçapı $a$ olan küreden çıkan akısını hesaplayın. Sonucu alanın yönüyle açıklayın.
:::
