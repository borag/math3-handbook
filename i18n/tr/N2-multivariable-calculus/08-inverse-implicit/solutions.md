---
title: Çözümler
source: content/N2-multivariable-calculus/08-inverse-implicit/solutions.md
source_hash: "71eb55b2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:inv-local
1. $D\mathbf{f}(x, y) = \begin{bmatrix} 1 & 1 \\ y & x \end{bmatrix}$, determinantı $x - y$. Bu determinant, $y = x$ doğrusunun noktalarında ve yalnızca bu noktalarda sıfırdır. $x + y$ ve $xy$, $x$ ile $y$ yer değiştirince değişmediği için $\mathbf{f}(x, y) = \mathbf{f}(y, x)$. $(c, c)$ noktası çevresindeki her disk, küçük $t > 0$ için $(c + t, c - t)$ ve $(c - t, c + t)$ noktalarını içerir ve $\mathbf{f}$ ikisini de aynı noktaya gönderir. Yani $\mathbf{f}$, $(c, c)$ yakınında birebir değildir.
2. @prop:inverse-derivative-rn gereğince $D\mathbf{g}(\mathbf{f}(\mathbf{a})) = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}^{-1} = -\frac12 \begin{bmatrix} 4 & -2 \\ -3 & 1 \end{bmatrix} = \begin{bmatrix} -2 & 1 \\ 1.5 & -0.5 \end{bmatrix}$.
:::

::: answer chk:inv-contraction
1. @prop:operator-norm-bound gereğince $\lVert A \rVert \le (0.09 + 0.16 + 0.09)^{1/2} = \sqrt{0.34} \approx 0.583 < 1$. $\lVert \mathbf{g}(\mathbf{x}) - \mathbf{g}(\mathbf{y}) \rVert = \lVert A(\mathbf{x} - \mathbf{y}) \rVert$ olduğundan $\mathbf{g}$, $\mathbb{R}^2$ üzerinde bir büzülme dönüşümüdür. Sabit nokta $(I - A)\mathbf{x} = \mathbf{b}$ denklemini çözer, yani $0.7x - 0.4y = 1$ ve $0.7y = 1$. Buradan $y = \tfrac{10}{7}$ ve $x = \tfrac{110}{49}$ bulunur.
2. Sınır $0.5^k \cdot 2/0.5 = 4 \cdot 2^{-k}$ olur. $2^k > 4000$ olduğunda, yani $k \ge 12$ için bu sınır $10^{-3}$'ün altındadır.
:::

::: answer chk:inv-inverse
1. $D\mathbf{f}(x, y) = \begin{bmatrix} 1 & 2y \\ 2x & 1 \end{bmatrix}$ orijinde birim matristir. @thm:inverse-function gereğince $(0, 0)$ yakınında bir yerel ters $\mathbf{g}$ vardır ve $D\mathbf{g}(0, 0) = I$. Dolayısıyla $\mathbf{g}(0.01, 0.02) \approx (0.01, 0.02)$. $x = 0.01 - y^2$ ve $y = 0.02 - x^2$ denklemlerinden bir düzeltme yapılırsa $(0.0096, 0.0199)$ bulunur.
2. $V$ kümesi açık olmalı ve $\mathbf{f}$, $V$'yi $W$ üzerine göndermelidir. $V$'yi açık yuvarın içinde tanımlarız. Bunun için $\mathbf{f}(\mathbf{x})$ değeri $W$'de olan her $\mathbf{x}$ çözümünün açık yuvarın içinde kalması gerekir. $\lVert \mathbf{x} - \mathbf{a} \rVert = r$ küresi üzerindeki bir çözüm kaybolurdu.
:::

::: answer chk:inv-implicit-two
1. $F(x, y) = y^5 + y - x$ için $F_y = 5y^4 + 1 > 0$. Her $x$ için $y \mapsto y^5 + y$ fonksiyonu kesin artandır ve limitleri $\pm\infty$'dur. Bu yüzden $x$ değerini tek bir noktada, $y = \varphi(x)$ noktasında alır. Eğrinin her noktası yakınında @thm:implicit-function-two-variables, grafiği eğri olan bir $C^1$ fonksiyonu verir ve bu fonksiyon $\varphi$ ile aynıdır. Yani $\varphi$, $\mathbb{R}$ üzerinde $C^1$ sınıfındandır ve $\varphi'(2) = -F_x/F_y = 1/(5 + 1) = \tfrac16$.
2. $F(x, y) = e^y + xy - 1$ için $(0, 0)$ noktasında $F_x = y = 0$ ve $F_y = e^y + x = 1$. Eğim $-0/1 = 0$.
:::

::: answer chk:inv-implicit
1. $F = xyz + \sin(x + y + z)$ için orijinde $F_z = xy + \cos(x + y + z) = 1 \ne 0$. Bu yüzden orijin yakınında $z$, $(x, y)$'nin bir $C^1$ fonksiyonudur. Ayrıca orada $F_x = yz + \cos(x + y + z) = 1$ ve $F_y = 1$. Yani $\partial z / \partial x = -1$ ve $\partial z / \partial y = -1$.
2. İki bilinmeyen serbesttir, üçü onların fonksiyonudur: $n - m = 5 - 3 = 2$.
:::

::: answer chk:inv-level-sets
1. $\nabla F = (3x^2 - 3, \ -2y)$, $(\pm 1, 0)$ noktalarında sıfırdır. Orada $F(1, 0) = -2$ ve $F(-1, 0) = 2$. Kritik değerler $\pm 2$'dir. $c \ne \pm 2$ için değer regülerdir ve düzey kümesi her noktasında pürüzsüz bir eğridir.
2. $D\mathbf{F} = \begin{bmatrix} 2x & 2y & -2z \\ 0 & 0 & 1 \end{bmatrix}$, $x = y = 0$ olmadıkça rankı $2$'dir. $x = y = 0$ ve $\mathbf{F} = (0, \sqrt2)$ olan bir noktada $z = \sqrt2$ ve $-z^2 = 0$ olurdu, bu imkânsızdır. Yani $(0, \sqrt2)$ regüler bir değerdir. $(1, 1, \sqrt2)$ noktasında çekirdek $2v_1 + 2v_2 - 2\sqrt2 v_3 = 0$ ve $v_3 = 0$ ile verilir. Teğet uzay $(1, -1, 0)$ vektörünün gerdiği doğrudur. Düzey kümesi, $z = \sqrt2$ düzlemindeki $x^2 + y^2 = 2$ çemberidir.
:::

::: answer chk:inv-newton
1. $\mathbf{F}(1, 0) = (-3, -1)$ ve $D\mathbf{F}(1, 0) = \begin{bmatrix} 2 & 0 \\ 0 & 1 \end{bmatrix}$. Adım $2s_1 = 3$, $s_2 = 1$ denklemlerini çözer, böylece $\mathbf{x}_1 = (2.5, 1)$.
2. Bir adım. $A\mathbf{x} - \mathbf{b}$ dönüşümünün afin yaklaşımı dönüşümün kendisidir, bu yüzden ilk adım çözüm olan $A^{-1}\mathbf{b}$ noktasına iner.
:::

## Alıştırmalar

::: solution exr:inv-exp-map
1. $D\mathbf{f}(x, y) = \begin{bmatrix} e^x \cos y & -e^x \sin y \\ e^x \sin y & e^x \cos y \end{bmatrix}$ ve $\det D\mathbf{f} = e^{2x}(\cos^2 y + \sin^2 y) = e^{2x} > 0$. @thm:inverse-function gereğince $\mathbf{f}$ her noktada bir yerel difeomorfizmadır.
2. $\mathbf{f}(x, y + 2\pi) = \mathbf{f}(x, y)$.
3. $D\mathbf{f}(0, \pi/2) = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$, dolayısıyla $D\mathbf{g}(0, 1) = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$. Kontrol olarak, $(0, 1)$ yakınında ters $\mathbf{g}(u, v) = (\ln \sqrt{u^2 + v^2}, \theta)$ biçimindedir ($\theta$ kutupsal açı, $\pi/2$ yakınında) ve $(0, 1)$ noktasındaki kısmi türevleri uyuşur.
:::

::: solution exr:inv-implicit-apply
1. $F_x = 3x^2 - 3y = \tfrac{27}{4} - \tfrac92 = \tfrac94$ ve $F_y = 3y^2 - 3x = \tfrac94$. $F_y \ne 0$ olduğundan teorem uygulanır ve $\varphi'(\tfrac32) = -1$.
2. Orijinde $F_x = F_y = 0$, dolayısıyla teorem bir şey söylemez. Gerçekten de eğri, yani Descartes yaprağı, orijinde kendini keser. Orijin yakınında bir kolu $y = x^2/3$'e, bir kolu $x = y^2/3$'e yakındır. Bu yüzden küçük bir $x > 0$ üzerinde orijin yakınında üç noktası vardır ve $x$'in bir fonksiyonunun grafiği değildir.
3. $F = xe^y + y$ için $(0, 0)$ noktasında $F_y = xe^y + 1 = 1$ ve $F_x = e^y = 1$. Yani $\varphi'(0) = -1$.
:::

::: solution exr:inv-regular-values
1. $\nabla F = (2x, -2y)$ yalnızca orijinde sıfırdır, tek kritik nokta budur. Tek kritik değer $F(0, 0) = 0$'dır ve her $c \ne 0$ regüler bir değerdir.
2. $F = 1$, sola ve sağa açılan iki kollu bir hiperboldür. $F = -1$, yukarı ve aşağı açılan bir hiperboldür. $F = 0$, $y = \pm x$ doğru çiftidir. $\pm 1$ düzeyleri her noktada pürüzsüz eğrilerdir. $0$ düzeyi, iki doğrunun kesiştiği orijinde pürüzsüz değildir.
3. $\nabla F(\sqrt2, 1) = (2\sqrt2, -2)$, yani teğet uzay $\{\mathbf{v} : 2\sqrt2 v_1 - 2v_2 = 0\}$, $(1, \sqrt2)$ vektörünün gerdiği doğrudur. Teğet doğru $(\sqrt2, 1) + t(1, \sqrt2)$'dir.
:::

::: solution exr:inv-contraction-practice
1. $D\mathbf{g}(x, y) = \tfrac14 \begin{bmatrix} 0 & -\sin y \\ \cos x & 0 \end{bmatrix}$. $\mathbf{h} = (h_1, h_2)$ için $\lVert D\mathbf{g}\,\mathbf{h} \rVert^2 = \tfrac{1}{16}(h_2^2 \sin^2 y + h_1^2 \cos^2 x) \le \tfrac{1}{16} \lVert \mathbf{h} \rVert^2$. Yani $\lVert D\mathbf{g} \rVert \le \tfrac14$ ve dışbükey küme $\mathbb{R}^2$ üzerinde ortalama değer eşitsizliği ile $\mathbf{g}$, $L = \tfrac14$ ile bir büzülme dönüşümüdür.
2. $\mathbf{x}_1 = \mathbf{g}(0, 0) = (\tfrac12, \tfrac12)$ ve $\mathbf{x}_2 = \big(\tfrac14(1 + \cos 0.5), \ \tfrac14 \sin 0.5 + \tfrac12\big) \approx (0.46940, 0.61986)$. Sabit nokta yaklaşık $(0.45493, 0.60985)$'tir.
3. $\lVert \mathbf{x}_1 - \mathbf{x}_0 \rVert = \sqrt2/2$, dolayısıyla sınır $4^{-k} (\sqrt2/2)/(3/4) \approx 0.9428 \cdot 4^{-k}$ olur. $4^k > 942809$ olduğunda, yani $k \ge 10$ için bu sınır $10^{-6}$'nın altındadır.
:::

::: solution exr:inv-newton-one-step
1. $\mathbf{F}(2, 0) = (0, -1)$ ve $D\mathbf{F}(2, 0) = \begin{bmatrix} 4 & 0 \\ 0 & 2 \end{bmatrix}$, dolayısıyla $\mathbf{s} = (0, 0.5)$ ve $\mathbf{x}_1 = (2, 0.5)$. Bu, @ex:inv-newton-circle örneğinde $(2, 1)$ noktasından elde edilen noktanın aynısıdır.
2. $D\mathbf{F}(1, 1) = \begin{bmatrix} 2 & 2 \\ 1 & 1 \end{bmatrix}$ tekildir, bu yüzden @alg:newton-rn algoritmasındaki doğrusal sistemin çözüm sayısı tam olarak bir değildir. $y = x$ doğrusu üzerinde iki bileşenin gradyanları $(2x, 2y)$ ve $(y, x)$ paraleldir. Bu yüzden bu doğrunun her noktasında, o noktadan geçen $x^2 + y^2 = r^2$ çemberi ve $xy = c$ hiperbolü birbirine teğettir ve iki afin yaklaşımın sıfır doğruları paraleldir. Ya hiçbir yerde ya da her yerde kesişirler. Yarıçapı $2$ olan çember ile $xy = 1$ hiperbolü $y = x$ doğrusunu farklı noktalarda, $(\sqrt2, \sqrt2)$ ve $(1, 1)$ noktalarında keser ve dört ortak noktaları doğrunun dışında, ona göre simetrik çiftler hâlindedir.
:::

::: solution exr:inv-second-derivative
1. @eq:inv-implicit-derivative gereğince $\varphi'(x) = -F_x(x, \varphi(x))/F_y(x, \varphi(x))$. $F$, $C^2$ sınıfından ve $\varphi$, $C^1$ sınıfından olduğu için sağ taraf zincir kuralıyla $C^1$ sınıfındandır, yani $\varphi$, $C^2$ sınıfındandır. $x \mapsto F_x(x, \varphi(x))$ ve $x \mapsto F_y(x, \varphi(x))$ fonksiyonlarının türevleri sırasıyla $F_{xx} + F_{xy}\varphi'$ ve $F_{xy} + F_{yy}\varphi'$ olur. Bölüm kuralı şunu verir:
$$ \varphi'' = -\frac{(F_{xx} + F_{xy}\varphi') F_y - F_x (F_{xy} + F_{yy}\varphi')}{F_y^2} . $$
$\varphi' = -F_x/F_y$ koyun: pay $(F_{xx}F_y^2 - 2F_{xy}F_xF_y + F_{yy}F_x^2)/F_y$ olur ve formül çıkar.
2. $(0.6, 0.8)$ noktasında: $F_x = 1.2$, $F_y = 1.6$, $F_{xx} = F_{yy} = 2$, $F_{xy} = 0$. Formül $-(2 \cdot 2.56 + 2 \cdot 1.44)/4.096 = -8/4.096 = -1.953125$ verir. $\varphi(x) = \sqrt{1 - x^2}$ için $\varphi''(x) = -(1 - x^2)^{-3/2}$ ve $\varphi''(0.6) = -1/0.512 = -1.953125$.
:::

::: solution exr:inv-not-c1
1. $x \ne 0$ için $f$, çarpım ve zincir kurallarıyla türevlenebilirdir. $0$'da $\big(f(h) - f(0)\big)/h = 1 + 2h\sin(1/h)$ ve $|2h \sin(1/h)| \le 2|h| \to 0$. Yani $f'(0) = 1$.
2. $x \ne 0$ için $f'(x) = 1 + 4x\sin(1/x) - 2\cos(1/x)$. $x = 1/(2\pi k)$ noktasında $\sin(1/x) = 0$ ve $\cos(1/x) = 1$, dolayısıyla $f'(x) = -1$. $x = 1/((2k + 1)\pi)$ noktasında $\cos(1/x) = -1$, dolayısıyla $f'(x) = 3$.
3. $f$'nin $(-\delta, \delta)$ üzerinde birebir olduğunu varsayın. $f$ süreklidir, bu yüzden orada kesin monotondur (@prop:int-injective-monotone). Artan ise aralığın her noktasında $f' \ge 0$ olmalıdır, ama $1/(2\pi k) < \delta$ olan her $k$ için $f'(1/(2\pi k)) = -1$. Azalan ise $f'(0) \le 0$ olmalıdır, ama $f'(0) = 1$. Yani $f$ birebir değildir. Sağlanmayan varsayım $C^1$ sınıfından olmaktır: $f'$, $0$'a istenildiği kadar yakın noktalarda $-1$ değerini alır, bu yüzden $0$'da sürekli değildir.
:::

::: solution exr:inv-polar-inverse
1. $D\mathbf{P}(r, \theta) = \begin{bmatrix} \cos\theta & -r\sin\theta \\ \sin\theta & r\cos\theta \end{bmatrix}$, determinantı $r$. $(x, y) \mapsto (r, \theta)$ yerel tersinin Jacobi matrisi bunun tersidir:
$$ \begin{bmatrix} \partial r/\partial x & \partial r/\partial y \\ \partial \theta/\partial x & \partial \theta/\partial y \end{bmatrix} = \begin{bmatrix} \cos\theta & \sin\theta \\ -\sin\theta/r & \cos\theta/r \end{bmatrix} = \begin{bmatrix} x/r & y/r \\ -y/r^2 & x/r^2 \end{bmatrix} . $$
2. $\partial \sqrt{x^2 + y^2}/\partial x = x/\sqrt{x^2 + y^2} = x/r$.
3. $\partial x/\partial \theta = -r\sin\theta = -y$, dolayısıyla $1/(\partial x/\partial \theta) = -1/y$, oysa $\partial \theta/\partial x = -y/r^2$. Bunlar yalnızca $y^2 = r^2$, yani $x = 0$ olduğunda uyuşur. İki kısmi türev farklı değişkenleri sabit tutar: $\partial \theta/\partial x$, $y$'yi; $\partial x/\partial \theta$ ise $r$'yi sabit tutar. Tersin kuralı tek tek elemanlar için değil, bütün Jacobi matrisleri için geçerlidir.
:::

::: solution exr:inv-space-curve
1. $D\mathbf{F}(1, 1, 1) = \begin{bmatrix} 2 & 2 & 2 \\ 2 & -2 & 1 \end{bmatrix}$. Satırlar orantılı değildir, bu yüzden rankı $2$'dir.
2. Çekirdek, satırların vektörel çarpımı $(2, 2, 2) \times (2, -2, 1) = (6, 2, -8)$ ya da $(3, 1, -4)$ vektörü tarafından gerilir. Teğet doğru $(1, 1, 1) + t(3, 1, -4)$'tür.
3. $(y, z)$, $(x, z)$, $(x, y)$ sütunlarının $2 \times 2$ minörleri $6$, $-2$ ve $-8$'dir, hepsi sıfırdan farklıdır. Bu yüzden $x$, $y$, $z$'nin her biri parametre olabilir. $(3, 1, -4)$ teğet yönü boyunca $dy/dx = \tfrac13$ ve $dz/dx = -\tfrac43$. $A = \begin{bmatrix} 2 \\ 2 \end{bmatrix}$ ve $B = \begin{bmatrix} 2 & 2 \\ -2 & 1 \end{bmatrix}$ ile $-B^{-1}A$ formülü aynı sonucu verir.
:::

::: solution exr:inv-one-variable
$f'$ süreklidir ve hiç sıfır olmaz, bu yüzden ara değer teoremiyle tek işaretlidir. Diyelim ki $f' > 0$. Ortalama değer teoremiyle $f$ kesin artandır, dolayısıyla birebirdir. Görüntüsü $J$ bir aralıktır (@cor:int-image-interval). $f(x + 1) > f(x)$ olduğundan en büyük elemanı yoktur, en küçük elemanı da yoktur, bu yüzden $J$ açıktır. $g \colon J \to \mathbb{R}$ tersi süreklidir (@thm:continuous-inverse) ve $g'(y) = 1/f'(g(y))$ ile türevlenebilirdir (@thm:inverse-derivative); bu türev süreklidir. Yani $f$, $\mathbb{R}$'yi $J$ üzerine götüren bir difeomorfizmadır.

Düzlemde bu argümanın dayanacağı bir şey yoktur. $f'$ türevinin işareti, $f$'nin doğru boyunca hangi yönde hareket ettiğini söyler ve ortalama değer teoremi bunu global bir ifadeye çevirir. $\det D\mathbf{f}$ determinantının işareti ise yalnızca $\mathbf{f}$'nin her noktanın yakınında yönlendirmeyi koruduğunu söyler. Üstel dönüşüm için her yerde $\det D\mathbf{f} > 0$ olur ve bu dönüşüm her düşey doğruyu orijin etrafında sonsuz kez sarar.
:::

::: solution exr:inv-cusp
1. $D\mathbf{f}(x, y) = \begin{bmatrix} 1 & 0 \\ y & 3y^2 + x \end{bmatrix}$, dolayısıyla $\det D\mathbf{f} = 3y^2 + x$. Bu, sola açılan $x = -3y^2$ parabolü üzerinde sıfırdır.
2. $\mathbf{f}(-t^2, y) = (-t^2, \ y(y - t)(y + t))$, dolayısıyla $(-t^2, 0)$ ve $(-t^2, \pm t)$ üç noktasının görüntüsü $(-t^2, 0)$'dır. $t \to 0$ iken bu noktalar orijine yakınsar, yani orijin çevresindeki her disk, görüntüsü aynı olan üç nokta içerir.
3. $\mathbf{f}(x, y) = \mathbf{f}(x', y')$ ise $x = x'$ ve $y^3 + xy = y'^3 + xy'$. $x > 0$ için $y \mapsto y^3 + xy$ fonksiyonunun türevi $3y^2 + x > 0$'dır, bu yüzden kesin artandır ve $y = y'$.
:::

::: solution exr:inv-perturbation
1. Her $\mathbf{h}$ için $\mathbf{h} = A^{-1}N\mathbf{h} - A^{-1}(N - A)\mathbf{h}$, dolayısıyla $\lVert \mathbf{h} \rVert \le \lVert A^{-1} \rVert \, \lVert N\mathbf{h} \rVert + \theta \lVert \mathbf{h} \rVert$ ve
$$ \lVert \mathbf{h} \rVert \le \frac{\lVert A^{-1} \rVert}{1 - \theta} \, \lVert N\mathbf{h} \rVert . $$
$N\mathbf{h} = \mathbf{0}$ ise $\mathbf{h} = \mathbf{0}$, yani $N$ tersinirdir (@thm:invertible-matrix). $\mathbf{h} = N^{-1}\mathbf{k}$ ile eşitsizlik, $\lVert N^{-1} \rVert$ için sınırı verir.
2. $N^{-1} - A^{-1} = N^{-1}(A - N)A^{-1}$; bunu çarparak görebilirsiniz. @prop:rn-operator-norm-rules ve madde 1 gereğince $\lVert N^{-1} - A^{-1} \rVert \le \lVert N^{-1} \rVert \, \lVert A - N \rVert \, \lVert A^{-1} \rVert \le \lVert A^{-1} \rVert^2 \lVert N - A \rVert/(1 - \theta)$. $N \to A$ ise sağ taraf $0$'a yakınsar; $N$, $A$'ya yakınken $\theta = \tfrac12$ alınır. Yani $N^{-1} \to A^{-1}$.
:::

::: solution exr:inv-newton-compute
1. $(2, 2, 0)$ noktasından başlayan yinelemeler $(1, 2, 1)$ noktasına yakınsar. $(2, 1, 1)$ noktasından başlayanlar yaklaşık $(1.94823, 0.80282, 1.24895)$ noktasına yakınsar. Bu başka bir çözümdür: koordinatlarının toplamı $4$, karelerinin toplamı $6$ ve $1.24895^3 \approx 1.94823$.
2. Hatalar şöyledir:

| $k$ | $(2, 2, 0)$ noktasından | $(2, 1, 1)$ noktasından |
| --- | --- | --- |
| 0 | $1.414$ | $3.218 \cdot 10^{-1}$ |
| 1 | $1.871$ | $1.683 \cdot 10^{-1}$ |
| 2 | $7.071 \cdot 10^{-1}$ | $1.706 \cdot 10^{-2}$ |
| 3 | $1.700 \cdot 10^{-1}$ | $1.969 \cdot 10^{-4}$ |
| 4 | $1.539 \cdot 10^{-2}$ | $2.577 \cdot 10^{-8}$ |
| 5 | $1.496 \cdot 10^{-4}$ | |
| 6 | $1.446 \cdot 10^{-8}$ | |

$(2, 2, 0)$ noktasından başlayınca ilk adım hatayı artırır: başlangıç noktası @thm:newton-rn için fazla uzaktadır. Bundan sonra hatanın üssü her adımda yaklaşık iki katına çıkar ve $\log_{10} e_k$ grafiği @fig:inv-newton-rn-steps içindeki resimdeki grafik gibi aşağı doğru kıvrılır.

3. $(1.5, 1.5, 1.5)$ noktasında Jacobi matrisinin satırları $(3, 3, 3)$, $(1, 1, 1)$ ve $(1, 0, -6.75)$'tir. İlk iki satır orantılıdır, bu yüzden matris tekildir ve Go fonksiyonu sıfır pivot hatası döndürür.
:::

::: solution exr:inv-from-implicit
$\mathbf{b} = \mathbf{f}(\mathbf{a})$ olsun. $\mathbf{F}(\mathbf{y}, \mathbf{x}) = \mathbf{f}(\mathbf{x}) - \mathbf{y}$ dönüşümü, $\mathbb{R}^{2n}$ içindeki $\mathbb{R}^n \times U$ açık kümesi üzerinde $C^1$ sınıfındandır, $\mathbf{F}(\mathbf{b}, \mathbf{a}) = \mathbf{0}$ sağlar ve Jacobi matrisi $\begin{bmatrix} -I & D\mathbf{f}(\mathbf{x}) \end{bmatrix}$'tir. $(\mathbf{b}, \mathbf{a})$ noktasında $\mathbf{x}$ bloğu $D\mathbf{f}(\mathbf{a})$'dır ve tersinirdir. @thm:implicit-function gereğince $\mathbf{b} \in V'$ olan açık bir $V' \subseteq \mathbb{R}^n$ kümesi, $(\mathbf{b}, \mathbf{a}) \in W'$ olan açık bir $W'$ kümesi ve şu eşitliği sağlayan $C^1$ sınıfından bir $\boldsymbol{\varphi} \colon V' \to \mathbb{R}^n$ dönüşümü vardır:
$$ \{ (\mathbf{y}, \mathbf{x}) \in W' : \mathbf{f}(\mathbf{x}) = \mathbf{y} \} = \{ (\mathbf{y}, \boldsymbol{\varphi}(\mathbf{y})) : \mathbf{y} \in V' \} . $$
$V = \{\mathbf{x} \in U : (\mathbf{f}(\mathbf{x}), \mathbf{x}) \in W'\}$ ve $W = V'$ olsun. $V$ kümesi, $W'$ kümesinin $U$ üzerindeki sürekli $\mathbf{x} \mapsto (\mathbf{f}(\mathbf{x}), \mathbf{x})$ dönüşümü altındaki ters görüntüsü olarak açıktır ve $\mathbf{a}$'yı içerir.

$V$'deki her $\mathbf{x}$ için $(\mathbf{f}(\mathbf{x}), \mathbf{x})$ noktası soldaki kümededir, dolayısıyla $\mathbf{f}(\mathbf{x}) \in V'$ ve $\mathbf{x} = \boldsymbol{\varphi}(\mathbf{f}(\mathbf{x}))$. Yani $\mathbf{f}$, $V$ üzerinde birebirdir ve $\mathbf{f}(V) \subseteq W$. $W$'deki her $\mathbf{y}$ için $(\mathbf{y}, \boldsymbol{\varphi}(\mathbf{y}))$ noktası $W'$ içindedir ve $\mathbf{f}(\boldsymbol{\varphi}(\mathbf{y})) = \mathbf{y}$. Dolayısıyla $\boldsymbol{\varphi}(\mathbf{y})$ noktası $V$'dedir ve $\mathbf{y} = \mathbf{f}(\boldsymbol{\varphi}(\mathbf{y}))$ noktası $\mathbf{f}(V)$ içindedir. Yani $\mathbf{f}$, $V$'yi $W$ üzerine birebir gönderir ve tersi $\boldsymbol{\varphi}$, $C^1$ sınıfındandır. @eq:inv-implicit-jacobian formülü, $\mathbf{x} = \boldsymbol{\varphi}(\mathbf{y})$ ile $D\boldsymbol{\varphi}(\mathbf{y}) = -D\mathbf{f}(\mathbf{x})^{-1}(-I) = D\mathbf{f}(\mathbf{x})^{-1}$ verir; bu, @eq:inv-ift-derivative ile aynıdır. Böylece iki teorem denktir: her biri diğerinden çıkar.
:::

::: solution exr:inv-system-near
1. Değişkenler $(x, y, z, u)$ sırasında alındığında orijindeki Jacobi matrisi $\begin{bmatrix} 1 & 1 & 1 & 0 \\ 1 & -1 & 1 & 1 \end{bmatrix}$ olur. $(x, y)$ bloğu $\det B = -2$ olan $B = \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$, $(z, u)$ bloğu ise $A = \begin{bmatrix} 1 & 0 \\ 1 & 1 \end{bmatrix}$ olur. $B^{-1} = \tfrac12 \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$ ile
$$ -B^{-1}A = -\frac12 \begin{bmatrix} 2 & 1 \\ 0 & -1 \end{bmatrix} = \begin{bmatrix} -1 & -\tfrac12 \\ 0 & \tfrac12 \end{bmatrix} . $$
Yani $\partial x/\partial z = -1$, $\partial x/\partial u = -\tfrac12$, $\partial y/\partial z = 0$ ve $\partial y/\partial u = \tfrac12$.
2. Tahmin $x \approx -0.1 - 0.1 = -0.2$ ve $y \approx 0.1$ olur. Sistem $x$ ve $y$ bakımından doğrusaldır: denklemlerin toplamı ve farkı $x = -\tfrac12(2z + u + u^2 + z^3) = -0.2205$ ve $y = \tfrac12(u - u^2 + z^3) = 0.0805$ verir.
3. Sütunlar $x$ için $(1, 1)$, $y$ için $(1, -1)$, $z$ için $(1, 1)$ ve $u$ için $(0, 1)$'dir. Eşit olan $x$ ve $z$ sütunları dışında her sütun çifti tersinir bir matris oluşturur. Yani teorem $(x, z)$ dışındaki bütün çiftlere uygulanır. Orijin yakınında $x = \psi_1(y, u)$ ve $z = \psi_2(y, u)$ fonksiyonlarının $C^1$ sınıfından olduğunu ve $\psi_1(0, 0) = \psi_2(0, 0) = 0$ ile sistemi çözdüğünü varsayın. İki denklemin de $y$'ye göre türevini $z = 0$ olan orijinde alın:
$$ \partial_y \psi_1 + 1 + \partial_y \psi_2 = 0, \qquad \partial_y \psi_1 - 1 + \partial_y \psi_2 = 0 . $$
Bu iki denklemi birbirinden çıkarınca $2 = 0$ elde edilir, bu bir çelişkidir. Yani böyle fonksiyonlar yoktur.
:::

::: solution exr:inv-global-lipschitz
1. $\mathbf{y}$'yi sabitleyin. $\mathbf{f}(\mathbf{x}) = \mathbf{y}$ denklemi $\mathbf{x} = \mathbf{y} - \mathbf{g}(\mathbf{x})$ demektir. $\mathbf{x} \mapsto \mathbf{y} - \mathbf{g}(\mathbf{x})$ dönüşümü, kapalı küme $\mathbb{R}^n$ üzerinde $L$ sabitiyle bir büzülme dönüşümüdür, bu yüzden @thm:contraction-rn gereğince tek bir sabit noktası vardır. Yani $\mathbf{f}$ birebir örtendir. Bütün $\mathbf{x}, \mathbf{x}'$ için
$$ \lVert \mathbf{x} - \mathbf{x}' \rVert \le \lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{x}') \rVert + \lVert \mathbf{g}(\mathbf{x}) - \mathbf{g}(\mathbf{x}') \rVert \le \lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{x}') \rVert + L \lVert \mathbf{x} - \mathbf{x}' \rVert , $$
dolayısıyla $\lVert \mathbf{x} - \mathbf{x}' \rVert \le \lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{x}') \rVert/(1 - L)$. $\mathbf{x} = \mathbf{f}^{-1}(\mathbf{y})$ ve $\mathbf{x}' = \mathbf{f}^{-1}(\mathbf{y}')$ ile bu, istenen eşitsizliktir.
2. Her $\mathbf{h}$ için $D\mathbf{g}(\mathbf{x})\mathbf{h}$, $t \to 0^+$ iken $\big(\mathbf{g}(\mathbf{x} + t\mathbf{h}) - \mathbf{g}(\mathbf{x})\big)/t$ oranlarının limitidir ve bu oranların normu en çok $L\lVert \mathbf{h} \rVert$'dir. Yani $\lVert D\mathbf{g}(\mathbf{x}) \rVert \le L$. $D\mathbf{f}(\mathbf{x})\mathbf{h} = \mathbf{h} + D\mathbf{g}(\mathbf{x})\mathbf{h} = \mathbf{0}$ ise $\lVert \mathbf{h} \rVert \le L\lVert \mathbf{h} \rVert$, dolayısıyla $\mathbf{h} = \mathbf{0}$ ve $D\mathbf{f}(\mathbf{x})$ tersinirdir. @thm:inverse-function gereğince her $\mathbf{x}$ noktasının, $\mathbf{f}$'nin açık bir $W$ kümesi üzerine gönderdiği ve tersi $C^1$ sınıfından olan açık bir $V$ komşuluğu vardır. $\mathbf{f}$, $\mathbb{R}^n$ üzerinde birebir olduğundan bu yerel ters, $\mathbf{f}^{-1}$'in $W$'ye kısıtlamasıdır. Yani $\mathbf{f}^{-1}$'in her noktanın yakınında sürekli kısmi türevleri vardır ve $\mathbf{f}$, $\mathbb{R}^n$'yi $\mathbb{R}^n$ üzerine götüren bir difeomorfizmadır.
:::

::: solution exr:inv-open-map
$O \subseteq U$ açık, $\mathbf{a} \in O$ ve $\mathbf{c} = \mathbf{F}(\mathbf{a})$ olsun. $\mathbf{c}$ çevresinde $\mathbf{F}(O)$ içinde kalan bir yuvar bulacağız. $m = n$ ise $D\mathbf{F}(\mathbf{a})$ matrisi tersinirdir ve @thm:inverse-function, $\mathbf{F}$'ye $O$ üzerinde uygulanınca $\mathbf{c}$'yi içeren ve $\mathbf{F}(O)$ içinde kalan açık bir $W$ kümesi verir.

$m < n$ olsun. Koordinatları, $D\mathbf{F}(\mathbf{a})$'nın son $m$ sütunu tersinir bir matris oluşturacak şekilde yeniden numaralayın ve $\mathbf{a} = (\mathbf{b}, \mathbf{a}_2)$ yazın. @thm:implicit-function teoreminin ispatındaki gibi, $O$ üzerinde $\mathbf{G}(\mathbf{u}, \mathbf{w}) = (\mathbf{u}, \mathbf{F}(\mathbf{u}, \mathbf{w}))$ dönüşümünün $\mathbf{a}$'daki Jacobi matrisi tersinirdir. Bu yüzden $\mathbf{a} \in W_0$ olan açık bir $W_0 \subseteq O$ kümesini, $(\mathbf{b}, \mathbf{c})$'yi içeren açık bir $W'$ kümesi üzerine gönderir. $B((\mathbf{b}, \mathbf{c}), \varepsilon) \subseteq W'$ olacak şekilde bir $\varepsilon > 0$ seçin. $\lVert \mathbf{z} - \mathbf{c} \rVert < \varepsilon$ olan her $\mathbf{z} \in \mathbb{R}^m$ için $(\mathbf{b}, \mathbf{z})$ noktası bu yuvardadır, dolayısıyla $W_0$ içindeki bir $\mathbf{x}$ için $(\mathbf{b}, \mathbf{z}) = \mathbf{G}(\mathbf{x})$ ve bu durumda $\mathbf{z} = \mathbf{F}(\mathbf{x})$. Yani $B(\mathbf{c}, \varepsilon)$ yuvarı $\mathbf{F}(O)$ içinde kalır. $\mathbf{a}$, $O$'nun herhangi bir noktası olduğundan $\mathbf{F}(O)$ açıktır.
:::

::: solution exr:inv-kantorovich
1. $\mathbf{d} = \mathbf{y} - \mathbf{x}$ ve $\mathbf{R} = \mathbf{F}(\mathbf{y}) - \mathbf{F}(\mathbf{x}) - D\mathbf{F}(\mathbf{x})\mathbf{d}$ olsun. $\mathbf{R} = \mathbf{0}$ ise ispatlanacak bir şey yoktur. Değilse $\mathbf{w} = \mathbf{R}/\lVert \mathbf{R} \rVert$ olsun. $\mathbf{x}$'ten $\mathbf{y}$'ye giden doğru parçası dışbükey $\bar B$ kümesinin içindedir. Zincir kuralıyla $\psi'(t) = \mathbf{w} \cdot \big(D\mathbf{F}(\mathbf{x} + t\mathbf{d}) - D\mathbf{F}(\mathbf{x})\big)\mathbf{d}$, bu süreklidir ve Cauchy-Schwarz eşitsizliğiyle $|\psi'(t)| \le \gamma t \lVert \mathbf{d} \rVert^2$. Böylece
$$ \lVert \mathbf{R} \rVert = \psi(1) - \psi(0) = \int_0^1 \psi'(t) \, dt \le \int_0^1 \gamma t \lVert \mathbf{d} \rVert^2 \, dt = \frac{\gamma}{2} \lVert \mathbf{d} \rVert^2 . $$
2. $\lVert D\mathbf{F}(\mathbf{x}_0)^{-1} \rVert \, \lVert D\mathbf{F}(\mathbf{x}) - D\mathbf{F}(\mathbf{x}_0) \rVert \le \beta\gamma t = Kt < 1$. @exr:inv-perturbation, $A = D\mathbf{F}(\mathbf{x}_0)$ ve $\theta = Kt$ ile istenen sonucu verir.
3. $p$'nin kökleri $(1 \pm \sqrt{1 - 2h})/K$'dır, dolayısıyla $0 < t^* \le 1/K$ ve $t < 1/K$ için $p'(t) = Kt - 1 < 0$. $t_k < t^*$ olsun. $p$, $[t_k, t^*]$ üzerinde azalan olduğundan $p(t_k) > p(t^*) = 0$ ve $p'(t_k) < 0$, dolayısıyla $t_{k+1} = t_k - p(t_k)/p'(t_k) > t_k$. $\ell(t) = p(t_k) + p'(t_k)(t - t_k)$ teğet doğrusu $p(t) - \ell(t) = \tfrac{K}{2}(t - t_k)^2$ eşitliğini sağlar, bu yüzden $\ell(t^*) < p(t^*) = 0$. $\ell$ azalandır ve $\ell(t_{k+1}) = 0$ olduğundan $t_{k+1} < t^*$ bulunur. Yani $(t_k)$ artandır ve $t^*$ ile sınırlıdır, bir $s \le t^*$ limiti vardır. $p(t_k) = (t_{k+1} - t_k)(1 - Kt_k)$ ve $t_{k+1} - t_k \to 0$ olduğundan $p(s) = 0$ çıkar, yani $s = t^*$, küçük köktür. Şu özdeşliğe de dikkat edin: $p(t_{k+1}) = p(t_{k+1}) - p(t_k) - p'(t_k)(t_{k+1} - t_k) = \tfrac{K}{2}(t_{k+1} - t_k)^2$.
4. $t_1 = \eta$ ve $\lVert \mathbf{x}_1 - \mathbf{x}_0 \rVert = \lVert D\mathbf{F}(\mathbf{x}_0)^{-1}\mathbf{F}(\mathbf{x}_0) \rVert \le \eta$, dolayısıyla iddialar $k = 0$ için geçerlidir ve $\mathbf{x}_1$, $\bar B$ içindedir. İddiaların $k \ge 1$ için $\mathbf{x}_k$'ya kadar geçerli olduğunu varsayın. $\lVert \mathbf{x}_k - \mathbf{x}_0 \rVert \le t_k < t^* \le 1/K$ olduğundan 2. madde $D\mathbf{F}(\mathbf{x}_k)$'yı tersinir yapar ve $\lVert D\mathbf{F}(\mathbf{x}_k)^{-1} \rVert \le \beta/(1 - Kt_k)$, yani $\mathbf{x}_{k+1}$ tanımlıdır. $\mathbf{x}_{k-1}$'den başlayan Newton adımı $\mathbf{F}(\mathbf{x}_{k-1}) + D\mathbf{F}(\mathbf{x}_{k-1})(\mathbf{x}_k - \mathbf{x}_{k-1}) = \mathbf{0}$ verir, dolayısıyla 1. maddeyle
$$ \lVert \mathbf{F}(\mathbf{x}_k) \rVert = \lVert \mathbf{F}(\mathbf{x}_k) - \mathbf{F}(\mathbf{x}_{k-1}) - D\mathbf{F}(\mathbf{x}_{k-1})(\mathbf{x}_k - \mathbf{x}_{k-1}) \rVert \le \frac{\gamma}{2}(t_k - t_{k-1})^2 . $$
O zaman 3. maddedeki özdeşlikle
$$ \lVert \mathbf{x}_{k+1} - \mathbf{x}_k \rVert \le \frac{\beta}{1 - Kt_k} \cdot \frac{\gamma}{2} (t_k - t_{k-1})^2 = \frac{p(t_k)}{1 - Kt_k} = t_{k+1} - t_k , $$
ve $\lVert \mathbf{x}_{k+1} - \mathbf{x}_0 \rVert \le \lVert \mathbf{x}_{k+1} - \mathbf{x}_k \rVert + \lVert \mathbf{x}_k - \mathbf{x}_0 \rVert \le t_{k+1}$.
5. $j > k$ için $\lVert \mathbf{x}_j - \mathbf{x}_k \rVert \le t_j - t_k \le t^* - t_k \to 0$, yani $(\mathbf{x}_k)$ bir Cauchy dizisidir. Bu dizi, kapalı yuvar $\bar B$ içindeki bir $\mathbf{p}$ noktasına yakınsar (@prop:top-cauchy-complete) ve $\lVert \mathbf{p} - \mathbf{x}_k \rVert \le t^* - t_k$. 4. maddeyle $\lVert \mathbf{F}(\mathbf{x}_k) \rVert \le \tfrac{\gamma}{2}(t_k - t_{k-1})^2 \to 0$ ve $\mathbf{F}$ sürekli olduğundan $\mathbf{F}(\mathbf{p}) = \mathbf{0}$.
:::
