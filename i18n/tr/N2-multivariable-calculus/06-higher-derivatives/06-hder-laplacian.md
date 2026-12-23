---
title: Laplace operatörü ve harmonik fonksiyonlar
source: content/N2-multivariable-calculus/06-higher-derivatives/06-hder-laplacian.md
source_hash: "10cad31b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İkinci mertebeden kısmi türevlerin bir bileşimi fizikte her yerde karşımıza çıkar: eksenlerin yönlerindeki ikinci türevlerin toplamı.

::: definition def:laplacian (Laplace operatörü)
$U \subseteq \mathbb{R}^n$ açık olsun ve $f \colon U \to \mathbb{R}$ fonksiyonu $C^2$ sınıfından olsun. $f$ fonksiyonunun **Laplace operatörü** (Laplacian) şu fonksiyondur:
$$ \Delta f = \frac{\partial^2 f}{\partial x_1^2} + \dots + \frac{\partial^2 f}{\partial x_n^2} = \operatorname{tr} H_f . $$
:::

::: lean def:laplacian
:::

::: definition def:harmonic (Harmonik fonksiyonlar)
$U \subseteq \mathbb{R}^n$ açık kümesinde $C^2$ sınıfından bir $u$ fonksiyonuna, $U$ üzerinde $\Delta u = 0$ ise $U$ üzerinde **harmonik** (harmonic) denir.
:::

::: lean def:harmonic
:::

$\Delta u = 0$ denklemi Laplace denklemidir. Dengeye ulaşmış bir cisimdeki sıcaklığı, yük bulunmayan bir bölgedeki elektrik alanının potansiyelini ve kütle çekiminin, onu oluşturan kütlelerin dışındaki potansiyelini betimler.

::: example ex:hder-harmonic-examples (Harmonik fonksiyonlar)
1. Her afin fonksiyon $a + \mathbf{b} \cdot \mathbf{x}$ harmoniktir, çünkü bütün ikinci türevleri 0'dır.
2. $x^2 - y^2$ ve $xy$ fonksiyonları $\mathbb{R}^2$ üzerinde harmoniktir: birincisi için $2 + (-2) = 0$. $x^2 + y^2$ fonksiyonu harmonik değildir, çünkü Laplace operatörü 4'tür.
3. $e^x \cos y$ fonksiyonu $\mathbb{R}^2$ üzerinde harmoniktir, çünkü $u_{xx} = e^x \cos y$ ve $u_{yy} = -e^x \cos y$.
4. $\mathbb{R}^3 \setminus \{\mathbf{0}\}$ kümesinde $r = \lVert \mathbf{x} \rVert$ olmak üzere $u = 1/r$ olsun. $\partial_i r = x_i / r$ eşitliğinden $\partial_i u = -x_i / r^3$ ve $\partial_i \partial_i u = -1/r^3 + 3x_i^2 / r^5$ buluruz. $i = 1, 2, 3$ üzerinden toplam $-3/r^3 + 3r^2/r^5 = 0$ olur. Bu, bir nokta yükün ya da bir nokta kütlenin potansiyelidir.
:::

Düzlemde Laplace operatörünün kutupsal koordinatlarda bir biçimi vardır. @exr:chain-polar-laplacian alıştırmasında bu biçim zincir kuralıyla türetilir: $v(r, \theta) = u(r\cos\theta, r\sin\theta)$ ise
$$ \Delta u = v_{rr} + \frac{1}{r} v_r + \frac{1}{r^2} v_{\theta\theta} . $$ {#eq:hder-polar-laplacian}
$m \ge 1$ bir tam sayı olmak üzere $v = r^m \cos m\theta$ için sağ taraf $\big( m(m - 1) + m - m^2 \big) r^{m-2} \cos m\theta = 0$ olur. Demek ki $r^m \cos m\theta$ ve aynı biçimde $r^m \sin m\theta$ harmoniktir. $m = 2$ için bunlar $x^2 - y^2$ ve $2xy$ olur.

## Komşuların ortalaması

$\Delta u = 0$ koşulu $u$'nun değerleri hakkında ne söyler? Düzlemde bir $\mathbf{a}$ noktası ve küçük bir $h > 0$ adımı alın. @fig:hder-laplacian-stencil içindeki resimde olduğu gibi, bir ızgarada $u(\mathbf{a})$ değerini dört komşusu $\mathbf{a} \pm h\mathbf{e}_1$ ve $\mathbf{a} \pm h\mathbf{e}_2$ noktalarındaki değerlerin ortalamasıyla karşılaştırın.

::: figure fig:hder-laplacian-stencil {fig=n2-laplacian-stencil width=0.5}
$h$ adımlı bir ızgarada beş noktalı şablon. Merkezdeki değerin ağırlığı $-4$, dört komşunun her birinin ağırlığı $1$'dir. Ağırlıklı toplam $h^2$'ye bölününce merkezdeki Laplace operatörünün yaklaşık değeri elde edilir. Harmonik bir fonksiyon için merkezdeki değer, dört komşunun ortalamasına yakındır.
:::

::: proposition prop:hder-five-point (Beş nokta formülü) {lean="none: the proof needs Taylor's formula of order three along each axis, and it is long"}
$u$ fonksiyonu, merkezi $\mathbf{a}$ ve yarı kenarı $h$ olan kareyi içeren $U \subseteq \mathbb{R}^2$ açık kümesinde $C^4$ sınıfından olsun. $M$, bu kare üzerinde $|u_{xxxx}|$ ve $|u_{yyyy}|$ için bir sınır olsun. O zaman
$$ \Big| \frac{u(\mathbf{a} + h\mathbf{e}_1) + u(\mathbf{a} - h\mathbf{e}_1) + u(\mathbf{a} + h\mathbf{e}_2) + u(\mathbf{a} - h\mathbf{e}_2) - 4u(\mathbf{a})}{h^2} - \Delta u(\mathbf{a}) \Big| \le \frac{M h^2}{6} . $$
:::

::: proof
$g(t) = u(\mathbf{a} + t\mathbf{e}_1)$ olsun. $n = 3$ ile @thm:taylor-lagrange gereğince öyle $\xi_1 \in (0, h)$ ve $\xi_2 \in (-h, 0)$ vardır ki
$$ g(\pm h) = g(0) \pm g'(0) h + \tfrac12 g''(0) h^2 \pm \tfrac16 g'''(0) h^3 + \tfrac1{24} g''''(\xi_{1,2}) h^4 . $$
$g(h) + g(-h)$ toplamında derecesi tek sayı olan terimler birbirini götürür, dolayısıyla
$$ g(h) + g(-h) - 2g(0) = h^2 g''(0) + \tfrac{1}{24} \big( g''''(\xi_1) + g''''(\xi_2) \big) h^4 . $$
Burada $g''(0) = u_{xx}(\mathbf{a})$ ve $|g''''| \le M$ olduğundan, $h^2$'ye bölünce hata en çok $M h^2 / 12$ olur. Aynısı $\mathbf{e}_2$ yönünde $u_{yy}$ ile de geçerlidir. İki üst sınırı toplayın.
:::

Demek ki harmonik bir fonksiyon için merkezdeki değer, dört komşunun ortalamasından en çok $M h^4 / 24$ kadar farklıdır. Harmonik fonksiyonlar, her noktada ve her küçük ölçekte komşularının ortalamasına yakın olan fonksiyonlardır. Denge durumları olarak kullanılmalarının nedeni budur: çevresindeki ortalamadan farklı olan bir sıcaklık akardı.

::: example ex:hder-stencil-numbers (Formül sayılarla)
Harmonik olan $u = e^x \cos y$ fonksiyonunu ve $\mathbf{a} = \mathbf{0}$ noktasını alın. $h = 0.1$ için @prop:hder-five-point içindeki oran $0.0016667$, $h = 0.05$ için $0.00041667$ olur. $h$'yi yarıya indirmek hatayı 4'e böler, tıpkı $M h^2 / 6$ sınırının öngördüğü gibi. Gerçekten de $e^h + e^{-h} - 2 = h^2 + h^4/12 + \dots$ ve $2\cos h - 2 = -h^2 + h^4/12 - \dots$ olduğundan oran, $h^4$ mertebesindeki terimler farkıyla $h^2/6$'dır.
:::

## İçeride maksimum yok

Komşularının ortalaması olan bir fonksiyon, hepsinden büyük olamaz. Aşağıdaki biçimde bu akıl yürütme kesindir.

::: proposition prop:hder-no-interior-max (İçeride maksimum yoktur)
$U \subseteq \mathbb{R}^n$ açık olsun ve $u$, $U$ üzerinde $C^2$ sınıfından olsun ve $U$ üzerinde $\Delta u > 0$ olsun. O zaman $u$ fonksiyonunun $U$ içinde yerel maksimumu yoktur.
:::

::: proof
$u$ fonksiyonunun $\mathbf{a} \in U$ noktasında bir yerel maksimumu olsun. Her $i$ için tek değişkenli $g(t) = u(\mathbf{a} + t\mathbf{e}_i)$ fonksiyonunun $t = 0$ noktasında yerel maksimumu vardır, dolayısıyla $g'(0) = 0$ olur (@thm:fermat-extremum). $g''(0) > 0$ olsaydı, @thm:second-derivative-test gereğince $g$ fonksiyonunun $0$ noktasında kesin bir yerel minimumu olurdu. O zaman küçük her $t \ne 0$ için $g(t) > g(0)$ olurdu ve bu, maksimum olmasıyla çelişirdi. Demek ki her $i$ için $g''(0) = \partial_i \partial_i u(\mathbf{a}) \le 0$ olur ve toplam $\Delta u(\mathbf{a}) \le 0$ verir. Bu, varsayımla çelişir.
:::

::: lean prop:hder-no-interior-max
:::

Harmonik bir fonksiyon için $\Delta u = 0$ olur, $\Delta u > 0$ değil. Bu yüzden önerme ona doğrudan uygulanmaz. Ama $u + \varepsilon \lVert \mathbf{x} \rVert^2$ fonksiyonunun Laplace operatörü $2n\varepsilon > 0$ olur ve @exr:hder-maximum-principle alıştırmasında bu hileyle, sınırlı bir açık küme üzerindeki harmonik bir fonksiyonun maksimumunu sınırda aldığı ispatlanır. @fig:hder-harmonic içindeki resim bir örnek gösterir.

::: figure fig:hder-harmonic {fig=n2-harmonic width=0.6}
Yarıçapı $1.5$ olan disk üzerinde, harmonik $u = e^x \cos y$ fonksiyonunun grafiği. Grafiğin sınır eğrisi renkli çizilmiştir. Kapalı disk üzerindeki en büyük değer $e^{1.5} \approx 4.48$'dir ve $(1.5, 0)$ sınır noktasındadır. En küçük değer de sınırdadır. İçerideki hiçbir nokta, bütün komşularından daha yüksek ya da daha alçak değildir.
:::

::: check chk:hder-laplacian
1. $x^3 - 3xy^2$, $x^3 + y^3$ ve $e^y \sin x$ fonksiyonlarından hangileri $\mathbb{R}^2$ üzerinde harmoniktir?
2. @eq:hder-polar-laplacian denklemini kullanarak $\mathbb{R}^2 \setminus \{\mathbf{0}\}$ üzerinde yalnızca $r$'ye bağlı bütün harmonik fonksiyonları bulun.
:::
