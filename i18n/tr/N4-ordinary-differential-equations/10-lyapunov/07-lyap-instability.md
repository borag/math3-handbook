---
title: Kararsızlık ve Lyapunov fonksiyonu arayışı
source: content/N4-ordinary-differential-equations/10-lyapunov/07-lyap-instability.md
source_hash: "9e76f750"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir Lyapunov fonksiyonu kararlılığı ispatlar. Kararsızlığı ispatlamak için, $\mathbf{p}$ yakınındaki çözümler boyunca artan bir fonksiyona ihtiyacımız vardır. Bu artış, çözümlerin $\mathbf{p}$'ye istediğimiz kadar yakın noktalardan girebildiği bir bölgede olmalıdır. Chetaev teoremi bunu tam olarak ifade eder. Kısmın sonunda, bu bölümdeki yöntemlerin çekim havzasında verdiği bölgeleri doğrudan bir hesapla karşılaştırır.

## Chetaev teoremi

::: theorem thm:lyap-chetaev (Chetaev kararsızlık teoremi)
$\mathbf{p}$ bir denge noktası olsun, $B_r$, $\overline{B}_r \subseteq W$ olacak şekilde $\mathbf{p}$ merkezli bir yuvar olsun ve $V \colon B_r \to \mathbb{R}$ fonksiyonu $C^1$ sınıfından olsun. $G \subseteq B_r$ açık bir küme olsun ve şunlar sağlansın:

1. $\mathbf{p}$ merkezli her yuvar $G$ ile kesişir,
2. $G$ üzerinde $V > 0$ ve $\dot V > 0$,
3. $G$'nin $B_r$ içindeki her sınır noktasında $V = 0$.

O zaman $\mathbf{p}$ kararsızdır.
:::

::: proof
Plan: $G$ içinde başlayan bir çözüm $G$'yi sınırından terk edemez ve $G$'nin kompakt bir kısmında da kalamaz, çünkü orada $V$ sınırsız büyür.

$0 < \varepsilon < r$ olacak şekilde bir $\varepsilon$ seçin. $\mathbf{p}$ merkezli her $B_\delta$ yuvarının, çözümü $\overline{B}_\varepsilon$'u terk eden bir nokta içerdiğini göstereceğiz. 1. koşuldan $\boldsymbol{\xi} \in G \cap B_\delta$ seçin ve $a = V(\boldsymbol{\xi}) > 0$ olsun. $\mathbf{x}(t) = \varphi_t(\boldsymbol{\xi})$ çözümünün, kendi aralığındaki her $t \ge 0$ için $\overline{B}_\varepsilon$ içinde kaldığını varsayın. O zaman @thm:exu-blowup gereğince çözüm her $t \ge 0$ için vardır.

Çözüm $G$ içinde kalır. Kalmasaydı, $\mathbf{x}(t_1) \notin G$ olan ilk an $t_1$ olsun. $[0, t_1)$ üzerinde çözüm $G$ içindedir ve orada $\dot V > 0$ olduğundan $V(\mathbf{x}(t)) \ge a$ olur. Süreklilikten $V(\mathbf{x}(t_1)) \ge a$ çıkar. Ama $\mathbf{x}(t_1)$, $G$'nin $B_r$ içindeki bir sınır noktasıdır, dolayısıyla 3. koşuldan $V(\mathbf{x}(t_1)) = 0$ olur. Bu bir çelişkidir.

Demek ki her $t \ge 0$ için $V(\mathbf{x}(t)) \ge a$ ve $\mathbf{x}(t)$, $K = \{ \mathbf{x} \in \overline{G} \cap \overline{B}_\varepsilon : V(\mathbf{x}) \ge a \}$ kümesindedir. Bu küme kompakttır. 3. koşul gereğince $G$'nin hiçbir sınır noktasını içermez, bu yüzden $K \subseteq G$ ve $K$ üzerinde $\dot V > 0$ olur. $m > 0$, $\dot V$'nin $K$ üzerindeki minimumu olsun. @eq:lyap-chain gereğince $V(\mathbf{x}(t)) \ge a + mt$ olur ve bu ifade sonsuza ıraksar. Ama $V$, kompakt $K$ kümesi üzerinde sınırlıdır. Bu çelişki, çözümün $\overline{B}_\varepsilon$'u terk ettiğini gösterir, yani $\mathbf{p}$ kararlı değildir.
:::

En basit durumda $G = \{ \mathbf{x} \in B_r : V(\mathbf{x}) > 0 \}$ alınır. O zaman 3. koşul süreklilikten sağlanır. Dolayısıyla $V(\mathbf{p}) = 0$ ise, $V$ fonksiyonu $\mathbf{p}$'ye istediğimiz kadar yakın noktalarda pozitif değerler alıyorsa ve $B_r$ üzerinde $\mathbf{p}$ dışında $\dot V > 0$ ise $\mathbf{p}$ kararsızdır. Bu, Lyapunov'un kendi kararsızlık teoremidir. Doğrusallaştırmanın bütün özdeğerlerinin pozitif gerçek kısma sahip olduğu kaynak durumunu kapsar (@exr:lyap-source).

::: example ex:lyap-cubic-unstable (Dışarı iten kübik terimler)
$x_1' = -x_2 + x_1^3$, $x_2' = x_1 + x_2^3$ sistemini alın. $V = x_1^2 + x_2^2$ ile şu eşitlik elde edilir:
$$ \dot V = 2 x_1 (-x_2 + x_1^3) + 2 x_2 (x_1 + x_2^3) = 2 (x_1^4 + x_2^4) , $$
Bu ifade $\mathbf{0}$ dışında pozitiftir. Demek ki $\mathbf{0}$ kararsızdır. Aynı doğrusallaştırmaya, yani bir merkeze, sahip olan ve orijini asimptotik kararlı olan @ex:lyap-cubic-pair ile karşılaştırın. Burada $V$, $\mathbf{0}$ dışındaki her çözüm boyunca artar ve @exr:lyap-cubic-blowup çözümlerin sonlu zamanda sonsuza bile ulaştığını gösterir.
:::

::: example ex:lyap-inverted-pendulum (Ters sarkaç)
Sarkacın $u$ açısını dik konumdan ölçün ve $v = u'$ olsun. $\sin(u + \pi) = -\sin u$ olduğundan sarkaç denklemi $u' = v$, $v' = \sin u$ olur. Enerji burada işe yaramaz, çünkü dik konum enerjinin bir ekstremumu değil, bir eyer noktasıdır. Onun yerine $V = uv$ alın. O zaman şu eşitlik geçerlidir:
$$ \dot V = v \cdot v + u \sin u = v^2 + u \sin u , $$
$0 < |u| < \pi$ için $u \sin u > 0$ olduğundan bu ifade $0 < \lVert (u, v) \rVert < \pi$ için pozitiftir. $r = 1.2$ ve $G = \{ (u, v) \in B_r : uv > 0 \}$ olsun. $\mathbf{0}$ merkezli her yuvar $G$ ile kesişir, $G$ üzerinde $V > 0$ ve $\dot V > 0$ olur ve $G$'nin $B_r$ içindeki sınırı eksenler üzerindedir, orada $V = 0$ olur. @thm:lyap-chetaev gereğince dik konum kararsızdır. @fig:lyap-chetaev bölgeyi gösteriyor. Burada $V$, $\mathbf{0}$ yakınında ikinci ve dördüncü kadranlarda negatif değerler alır, bu yüzden Lyapunov'un en basit durumu uygulanamaz. $G$ bölgesi, Chetaev'in eklediği şeydir.
:::

::: figure fig:lyap-chetaev {fig=n4-lyap-chetaev width=1.0}
$V = uv$ ile ters sarkaç $u' = v$, $v' = \sin u$. $G$ bölgesi (gölgeli), $V > 0$ olan birinci ve üçüncü kadranların yarıçapı $1.2$ olan kesikli çemberin içinde kalan noktalarından oluşur. Orada $\dot V = v^2 + u \sin u > 0$ olur. Orijin yakınında $G$ içinde başlayan yörüngeler çemberi terk eder, diğer iki kadrandan başlayan yörüngeler ise $G$'ye girer ya da yanından geçer.
:::

::: pitfall pit:lyap-chetaev-boundary (Sınır koşulu)
@thm:lyap-chetaev içindeki 3. koşul gereklidir. Asimptotik kararlı $x_1' = -x_1$, $x_2' = -x_2$ sistemi için $V = 1 - x_1^2 - x_2^2$ ve $G = \{ \mathbf{x} \in B_1 : x_1 > 0 \}$ alın. O zaman $G$ üzerinde $V > 0$ ve $\dot V = 2(x_1^2 + x_2^2) > 0$ olur ve $\mathbf{0}$ merkezli her yuvar $G$ ile kesişir. Üçüncü koşul sağlanmaz, çünkü $(0, x_2)$ sınır noktalarında $V = 1 - x_2^2 > 0$ olur ve orijin yine de kararlıdır.
:::

## Lyapunov fonksiyonu arama

Bir Lyapunov fonksiyonunu bulan genel bir yöntem yoktur. Uygulamada üç kaynaktan adaylar deneriz. Birincisi, yakındaki bir sistemin enerjisi ya da ilk integralidir. İkincisi, doğrusallaştırmanın Lyapunov denkleminden gelen kuadratik formdur (@cor:lyap-linearization). Üçüncüsü, @ex:lyap-find-quadratic içindeki gibi, $\dot V$'nin bir işarete sahip olması için serbest katsayılı terimlerin toplamı olarak seçilen bir fonksiyondur. Her aday çekim havzasında bir bölge verir ve bu bölgeler birbirinden çok farklı olabilir.

Sönümlü sarkaç $x_1' = x_2$, $x_2' = -\sin x_1 - \frac12 x_2$ için üç cevabımız var.

1. @ex:lyap-pendulum-quadratic içindeki kuadratik form, havzada bir $V \le c_1$ elipsi verir. `LargestLevel` fonksiyonu $c_1 \approx 9.28$ bulur ve elipsin alanı $\pi c_1 / \sqrt{\det P} \approx 14.14$ olur.
2. LaSalle ilkesiyle birlikte enerji (@ex:lyap-damped-pendulum), $E < 2$ olan $|x_1| < \pi$, $|x_2| < 2 \cos(x_1/2)$ bölgesini verir. Alanı $\int_{-\pi}^{\pi} 4 \cos(x_1/2) \, dx_1 = 16$ olur.
3. $[-2\pi, 2\pi] \times [-4, 4]$ kutusundaki $201 \times 129$ noktalık bir ızgara üzerinde, $T = 200$ ile @alg:lyap-basin, kutunun $\%47$'sini $\mathbf{0}$'a çekilen bölge olarak işaretler. Bu, yaklaşık $47.3$ alan eder.

İlk iki cevap ispattır, üçüncüsü ise havzanın kenarı yakınında yanılabilen bir hesaptır. Havza, ispatlanan iki bölgeden de çok daha büyüktür: yerleşmeden önce tepeden bir ya da daha fazla kez geçen noktaların uzun bantlarını içerir. Bir Lyapunov fonksiyonu yalnızca kendi düzey kümelerinden biriyle sınırlanan bir bölgeyi görür ve gerçek havzanın böyle bir biçimi olması gerekmez.

::: check chk:lyap-instability
1. $x' = x^3$ için $0$'ın kararsız olduğunu göstermek üzere $V = x^2$ kullanın.
2. $x_1' = x_1$, $x_2' = -x_2$ eyeri için $V = x_1^2 - x_2^2$ olduğunda $\dot V$'yi hesaplayın ve @thm:lyap-chetaev için bir $G$ bölgesi bulun.
3. @ex:lyap-inverted-pendulum neden $G$'yi, merkezi çıkarılmış bütün $B_r$ yuvarı olarak almaz?
:::
