---
title: Yüzey alanı
source: content/N2-multivariable-calculus/14-surfaces/03-surf-area.md
source_hash: "c21484a2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbf{r}$, $D$ üzerinde regüler bir yüzey yaması olsun ve $D$'yi kenarları $\Delta u$ ve $\Delta v$ olan küçük dikdörtgenlere bölün. Bir $(u_0, v_0)$ köşesinin yakınında dönüşüm kendi doğrusal yaklaşımına yakındır:
$$ \mathbf{r}(u_0 + s, \ v_0 + t) \approx \mathbf{r}(u_0, v_0) + s \, \mathbf{r}_u(u_0, v_0) + t \, \mathbf{r}_v(u_0, v_0) . $$
Bu afin dönüşüm, $[u_0, u_0 + \Delta u] \times [v_0, v_0 + \Delta v]$ dikdörtgenini $\Delta u \, \mathbf{r}_u$ ve $\Delta v \, \mathbf{r}_v$ vektörlerinin kurduğu paralelkenara gönderir. @prop:cross-orthogonal gereğince bu paralelkenarın alanı şudur:
$$ \lVert \Delta u \, \mathbf{r}_u \times \Delta v \, \mathbf{r}_v \rVert = \lVert \mathbf{N}(u_0, v_0) \rVert \, \Delta u \, \Delta v . $$
Yani @fig:surf-area-element içindeki resimde görüldüğü gibi, küçük dikdörtgenin görüntüsünün alanı $\lVert \mathbf{N} \rVert \, \Delta u \, \Delta v$ sayısına yakındır. Bu sayıların toplamı, $\lVert \mathbf{N} \rVert$ fonksiyonunun $D$ üzerindeki integralinin bir Riemann toplamıdır. Biz de alanın tanımı olarak bu integrali alırız.

::: definition def:surface-area (Yüzey alanı)
$\mathbf{r}$, parametre tanım kümesi $D$ olan regüler bir yüzey yaması olsun ve $S = \mathbf{r}(D)$ olsun. $S$'nin **yüzey alanı** (surface area) şudur:
$$ \operatorname{area}(S) = \iint_D \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert \, dA . $$ {#eq:surf-area}
[Alan elemanı]{.idx} için $dS = \lVert \mathbf{r}_u \times \mathbf{r}_v \rVert \, du \, dv$ yazarız. Görüntüleri yalnızca kenarları boyunca kesişen sonlu sayıda yamadan oluşan bir yüzeyin alanı, yamaların alanlarının toplamıdır.
:::

::: lean def:surface-area
:::

İntegrand kapalı ve sınırlı $D$ bölgesinde süreklidir, bu yüzden integral Bölüm 10'a göre vardır. @sec:surf-reparametrization kısmında alanın, $S$ için kullandığımız regüler yamaya bağlı olmadığını ispatlarız. Düz bir $\mathbf{r}(u, v) = (u, v, 0)$ yaması için $\mathbf{N} = (0, 0, 1)$ bulunur ve olması gerektiği gibi $D$'nin alanı elde edilir.

## Küreler ve grafikler

::: proposition prop:sphere-area (Kürenin alanı)
Yarıçapı $a$ olan kürenin alanı $4\pi a^2$'dir.
:::

::: proof
@ex:surf-sphere-normal gereğince @ex:surf-sphere örneğindeki yama için $\lVert \mathbf{N} \rVert = a^2 \sin\varphi$ olur ve bu değer $0 \le \varphi \le \pi$ için negatif değildir. Fubini teoremine göre
$$ \operatorname{area} = \int_0^{2\pi} \int_0^\pi a^2 \sin\varphi \, d\varphi \, d\theta = 2\pi a^2 \big[ -\cos\varphi \big]_0^\pi = 4\pi a^2 . $$
:::

::: lean prop:sphere-area
:::

Aynı hesabı $0 \le \varphi \le \varphi_0$ üzerinde yaparsak bir kutup kapağının alanını buluruz: $2\pi a^2 (1 - \cos\varphi_0)$. Kapak $a \cos\varphi_0$ yüksekliğine kadar iner, bu yüzden alanı $2\pi a$ ile kapağın $a - a\cos\varphi_0$ yüksekliğinin çarpımıdır. Arşimet bunu biliyordu: iki paralel düzlem arasında kalan bir küre kuşağının alanı, $2\pi a$ ile düzlemlerin arasındaki uzaklığın çarpımıdır. Bunu @exr:surf-hat-box alıştırmasında ispatlayacaksınız.

::: proposition prop:graph-surface-area (Bir grafiğin alanı)
$f$, $D$ bölgesini içeren bir açık kümede $C^1$ sınıfından olsun. $f$'nin $D$ üzerindeki grafiğinin alanı şudur:
$$ \iint_D \sqrt{1 + f_x^2 + f_y^2} \, dA . $$
:::

::: proof
@eq:surf-graph-normal gereğince grafik için $\mathbf{N} = (-f_x, -f_y, 1)$ olur ve bu vektörün uzunluğu $\sqrt{f_x^2 + f_y^2 + 1}$'dir.
:::

::: lean prop:graph-surface-area
:::

$\sqrt{1 + f_x^2 + f_y^2}$ çarpanı en az 1'dir ve teğet düzlemin yatay olduğu yerde 1'dir. $\mathbf{N} \cdot \mathbf{e}_3 = 1$ olduğundan bu çarpan $1 / \cos\alpha$'ya eşittir. Burada $\alpha$, $\mathbf{N}$ normali ile $z$ ekseni arasındaki açıdır. Eğik bir düzlemin küçük bir parçasının alanı, $xy$-düzlemindeki gölgesinin alanı ile bu çarpanın çarpımıdır.

::: example ex:surf-paraboloid-area (Bir paraboloit)
$z = x^2 + y^2$ paraboloidinin birim disk üzerindeki kısmında $f_x = 2x$ ve $f_y = 2y$ olur, bu yüzden alanı $\iint \sqrt{1 + 4x^2 + 4y^2} \, dA$'dır. Kutupsal koordinatlarda (@thm:polar-integral),
$$ \int_0^{2\pi} \int_0^1 \sqrt{1 + 4r^2} \, r \, dr \, d\theta = 2\pi \Big[ \tfrac{1}{12} (1 + 4r^2)^{3/2} \Big]_0^1 = \frac{\pi}{6} \big( 5\sqrt{5} - 1 \big) \approx 5.3304 . $$
Altındaki diskin alanı $\pi \approx 3.1416$'dır.
:::

::: example ex:surf-torus-area (Simit)
@ex:surf-torus-normal gereğince simit için $\lVert \mathbf{N} \rVert = a(R + a \cos v)$ olur. Alanı şudur:
$$ \int_0^{2\pi} \int_0^{2\pi} a (R + a \cos v) \, du \, dv = 2\pi \cdot a \cdot 2\pi R = 4\pi^2 a R , $$
çünkü $\int_0^{2\pi} \cos v \, dv = 0$'dır. Bu, küçük çemberin $2\pi a$ uzunluğu ile merkezinin çizdiği çemberin $2\pi R$ uzunluğunun çarpımıdır. Nedenini @exr:surf-pappus alıştırması açıklar.
:::

Dönel bir yüzey için @eq:surf-revolution-normal şu alanı verir:
$$ 2\pi \int_c^d g(t) \sqrt{g'(t)^2 + h'(t)^2} \, dt . $$ {#eq:surf-revolution-area}
$\sqrt{g'^2 + h'^2} \, dt$ çarpanı profil eğrisinin yay uzunluğu elemanıdır. $2\pi g(t)$ ise eksenden $g(t)$ uzaklıktaki bir noktanın çizdiği çemberin uzunluğudur.

## Kuadratürle alan

Çoğu alan integralinin kapalı bir biçimi yoktur. Örneklerdeki `Area` fonksiyonu, @eq:surf-area integralini $[a, b] \times [c, d]$ dikdörtgeninde $m \times n$ hücreli orta nokta kuralıyla yaklaşık olarak hesaplar. $\mathbf{r}_u$ ve $\mathbf{r}_v$ vektörlerini küçük bir $h$ adımıyla merkezî farklarla hesaplar, bu yüzden yalnızca $\mathbf{r}$ dönüşümüne ihtiyaç duyar:

```go file=examples/N2/surfacearea/surfacearea.go region=area
du, dv := (b-a)/float64(m), (d-c)/float64(n)
sum := 0.0
for i := 0; i < m; i++ {
    u := a + (float64(i)+0.5)*du
    for j := 0; j < n; j++ {
        v := c + (float64(j)+0.5)*dv
        ru := sub(r(u+h, v), r(u-h, v)) // 2h times r_u
        rv := sub(r(u, v+h), r(u, v-h)) // 2h times r_v
        sum += norm(cross(ru, rv)) / (4 * h * h)
    }
}
return sum * du * dv
```

Fonksiyonun testi onu birim küreye, $R = 2$ ve $a = 1$ için alanı $8\pi^2$ olan simide ve alanının logaritma içeren kapalı bir biçimi olan $x^2/4 + y^2/4 + z^2 = 1$ elipsoidine uygular. Her kenardaki $m = n$ hücre sayısını ve hataları yazdırır:

```text
     m       sphere        torus    ellipsoid
    10     5.18e-02    -5.00e-09     2.09e-01
    20     1.29e-02    -4.31e-09     5.18e-02
    40     3.23e-03    -4.62e-09     1.29e-02
    80     8.07e-04    -4.67e-09     3.23e-03
```

Küre ve elipsoit için, tek değişkenli orta nokta kuralında olduğu gibi, $m$ iki katına çıkınca hata yaklaşık dörtte birine iner. Simit için hata her $m$ değerinde çok küçüktür. İntegrandı $a(R + a\cos v)$ iki parametrede de periyodiktir ve orta nokta kuralı $\cos v$ fonksiyonunun tam bir periyot boyunca integralini hatasız hesaplar. Geriye kalan, merkezî farkların hatasıdır.

## Schwarz feneri

Bölüm 3'te bir eğrinin uzunluğunu, içine çizilen çokgenlerin uzunluklarının en küçük üst sınırı olarak tanımladık (@def:arc-length). Aynı fikir yüzeyler için bozulur. Yüzleri gitgide küçülen, içe çizilmiş çokyüzlülerin alanları yüzeyin alanına yaklaşmayabilir, hatta sınırsız büyüyebilir.

$z$ ekseni çevresinde yarıçapı 1 ve yüksekliği 1 olan silindiri alın. $m \ge 2$ ve $n \ge 1$ olan iki tam sayı sabitleyin. Silindirin $k = 0, \dots, n$ için $k/n$ yüksekliklerindeki $n + 1$ çemberi üzerinde eşit aralıklı $m$ nokta işaretleyin ve bir atlayarak her ikinci çemberdeki noktaları $\pi/m$ açısı kadar döndürün. İşaretli her nokta, bir sonraki çemberdeki en yakın iki işaretli nokta ile bir üçgen kurar. Aynı nokta, bir önceki çemberdeki en yakın iki nokta ile de bir üçgen kurar. Bu $2mn$ üçgen, silindirin içine çizilmiş bir çokyüzlü oluşturur: **Schwarz feneri** (Schwarz lantern) $L(m, n)$. @fig:surf-schwarz-lantern bunlardan üçünü gösterir.

::: figure fig:surf-schwarz-lantern {fig=n2-schwarz-lantern width=0.95}
Yarıçapı 1 ve yüksekliği 1 olan silindirin içine çizilmiş üç Schwarz feneri. Her birinde her çember üzerinde $m = 8$ nokta vardır. (a) $L(8, 1)$ fenerinin alanı $6.14$'tür. (b) $L(8, 4)$ fenerinin alanı $6.40$'tır. (c) $L(8, 16)$ fenerinin alanı $9.65$'tir. Silindirin alanı $2\pi \approx 6.28$'dir. Çemberler birbirine yaklaştıkça üçgenler akordeon gibi katlanır ve alanları büyür.
:::

::: proposition prop:schwarz-lantern (Schwarz fenerinin alanı)
$L(m, n)$ Schwarz fenerinin alanı şudur:
$$ A(m, n) = 2m \sin\frac{\pi}{m} \sqrt{1 + n^2 \Big( 1 - \cos\frac{\pi}{m} \Big)^2} . $$
:::

::: proof
Bütün üçgenler eştir, bu yüzden birini hesaplarız. Alt çember üzerinde $(1, 0, 0)$ noktasından $(\cos(2\pi/m), \sin(2\pi/m), 0)$ noktasına giden tabanı alın. Uzunluğu $2\sin(\pi/m)$'dir ve orta noktası $\mathbf{q}$, $\pi/m$ açısının yönünde eksenden $\cos(\pi/m)$ uzaklıkta bulunur. Üçüncü köşe $\mathbf{c}$, bir sonraki çember üzerinde $\pi/m$ açısındadır, eksenden uzaklığı 1 ve yüksekliği $1/n$'dir. $\mathbf{c} - \mathbf{q}$ vektörünün $\pi/m$ açısının yönündeki yatay kısmı $1 - \cos(\pi/m)$, düşey kısmı $1/n$'dir, bu yüzden tabana ortogonaldir. Üçgenin yüksekliği bu nedenle şudur:
$$ \lVert \mathbf{c} - \mathbf{q} \rVert = \sqrt{\frac{1}{n^2} + \Big( 1 - \cos\frac{\pi}{m} \Big)^2} . $$
$2mn$ üçgenin alanı, $2mn \cdot \tfrac{1}{2} \cdot 2\sin(\pi/m)$ ile bu yüksekliğin çarpımıdır, bu da formüldür.
:::

::: lean prop:schwarz-lantern
:::

$2m \sin(\pi/m)$ çarpanı, $m \to \infty$ iken $2\pi$'ye yakınsar. Kökün altındaki çarpan ise $n$'nin $m$ ile ne kadar hızlı büyüdüğüne bağlıdır. Kosinüsün Taylor serisine göre $1 - \cos(\pi/m)$, $\pi^2 / (2m^2)$'ye yakındır. Böylece $m$ ve $n$ ikisi de sonsuza ıraksarsa ve bütün üçgenler küçülürse:

1. $n = m$ için $n (1 - \cos(\pi/m))$ terimi $\pi^2/(2m)$'ye yakındır ve bu 0'a yakınsar, dolayısıyla $A(m, m) \to 2\pi$;
2. $n = m^2$ için terim $\pi^2/2$'ye yakınsar ve $A(m, m^2) \to 2\pi \sqrt{1 + \pi^4/4} \approx 31.6$;
3. $n = m^3$ için terim $\pi^2 m / 2$'ye yakındır ve $A(m, m^3) \to \infty$.

Örneklerdeki `Lantern` fonksiyonu formülü hesaplar ve testi bu üç durumu yazdırır:

```text
     m        n = m      n = m^2      n = m^3
    10       6.8809      30.8737     302.5505
   100       6.2898      31.6288    3099.8691
  1000       6.2833      31.6364   31006.2008
```

Demek ki içe çizilmiş çokyüzlülerin alanlarının en küçük üst sınırı, bir silindir parçası için bile $\infty$'dur. Yanlış giden şey yüzlerin yönüdür. $L(m, m^3)$ fenerinin bir yüzü neredeyse yataydır: normali, köşelerindeki silindir normaliyle büyük bir açı yapar. Bir eğriye yaklaşan çokgenlerin kenarlarının yönleri, ortalama değer teoremi gereğince teğet yönlerine yaklaşır. Ama içe çizilmiş bir çokyüzlünün yüzleri teğet düzlemlere yaklaşmak zorunda değildir. @def:surface-area, $\mathbf{r}_u \times \mathbf{r}_v$ aracılığıyla teğet düzlemleri kullanır ve bu yüzden sorundan kaçınır.

::: check chk:surf-area
1. $x + y + z = 1$ düzleminin $x, y, z \ge 0$ olan kısmının alanını @prop:graph-surface-area ile hesaplayın.
2. $A(4, 1)$ değerini hesaplayın ve $2\pi$ ile karşılaştırın. $L(4, 1)$ silindirden büyük mü, küçük mü?
:::
