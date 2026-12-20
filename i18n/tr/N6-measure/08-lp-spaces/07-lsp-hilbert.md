---
title: $L^2$ ve izdüşüm teoremi
source: content/N6-measure/08-lp-spaces/07-lsp-hilbert.md
source_hash: "e176d0a0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$L^2[0, 1]$ içinde $f(x) = x$ fonksiyonuna en yakın $c$ sabiti hangisidir? $\lVert x - c \rVert_2^2 = \int_0^1 (x - c)^2 \, dx = \frac13 - c + c^2$ olur ve bu, $f$'nin ortalaması olan $c = \frac12$ için en küçüktür. $x - \frac12$ hatası için $\int_0^1 (x - \frac12) \cdot 1 \, dx = 0$ olur: hata, düzlemdeki bir dikme ayağında olduğu gibi sabitlere ortogonaldir. Bu kısım geometriyi açıklar.

## $L^2$'nin iç çarpımı

$f, g \in L^2(\mu)$ için $|f g| \le \frac12 (f^2 + g^2)$ sınırı, $f g$'nin integrallenebilir olduğunu gösterir. Şunu tanımlayın:
$$ \langle f, g \rangle = \int f g \, d\mu . $$
Bu, $L^2(\mu)$ üzerinde bir iç çarpımdır (@def:inner-product): simetriktir ve doğrusaldır, $\langle f, f \rangle = \lVert f \rVert_2^2$ ise yalnızca $L^2$'nin sıfırı için $0$ olur. Bunun Cauchy-Schwarz eşitsizliği $|\langle f, g \rangle| \le \lVert f \rVert_2 \lVert g \rVert_2$, $p = 2$ için Hölder eşitsizliğidir.

$\lVert x - y \rVert = \langle x - y, x - y \rangle^{1/2}$ uzaklığına göre tam olan bir iç çarpım uzayına (@def:inner-product-space) **Hilbert uzayı** (Hilbert space) denir. @thm:lsp-riesz-fischer gereğince $L^2(\mu)$ bir Hilbert uzayıdır. $\mathbb{N}$ üzerindeki sayma ölçüsünden gelen $\ell^2$ de, standart iç çarpımla $\mathbb{R}^n$ de öyledir.

$\langle x \pm y, x \pm y \rangle$ ifadesini açmak paralelkenar kuralını verir:
$$ \lVert x + y \rVert^2 + \lVert x - y \rVert^2 = 2 \lVert x \rVert^2 + 2 \lVert y \rVert^2 . $$ {#eq:lsp-parallelogram}
$p \ne 2$ için, sonlu pozitif ölçülü iki ayrık küme bulunur bulunmaz $\lVert \cdot \rVert_p$ normu bu kuralı sağlamaz. $L^1(\mathbb{R})$ içinde $f = \mathbf{1}_{[0, 1]}$ ve $g = \mathbf{1}_{[1, 2]}$ için sol taraf $2^2 + 2^2 = 8$, sağ taraf $2 + 2 = 4$ olur. Yani $L^1$ normu hiçbir iç çarpımdan gelmez.

## En yakın nokta

Bir $C$ kümesi, kendi içindeki herhangi iki noktanın arasındaki doğru parçasını içeriyorsa dışbükeydir. @fig:lsp-projection içindeki resim, düzlemde bir $x$ noktasını ve bu noktanın kapalı dışbükey bir kümedeki en yakın noktasını gösterir.

::: figure fig:lsp-projection {fig=n6-lsp-projection width=0.6}
Düzlemde kapalı dışbükey bir $C$ kümesi, dışında bir $x$ noktası ve $C$'nin $x$'e en yakın noktası $y_0$. Her $y \in C$ için, $y_0$ noktasında $x - y_0$ ile $y - y_0$ arasındaki açı en az bir dik açıdır. Kesikli yay, $x$ merkezli ve $y_0$'dan geçen çemberdir ve $C$ bunun dışında kalır.
:::

::: theorem thm:lsp-projection (İzdüşüm teoremi)
$H$ bir Hilbert uzayı, $C \subseteq H$ boş olmayan kapalı dışbükey bir küme ve $x \in H$ olsun.

1. $\lVert x - y_0 \rVert = \inf_{y \in C} \lVert x - y \rVert$ koşulunu sağlayan tek bir $y_0 \in C$ vardır.
2. Bu nokta, $C$'nin, her $y \in C$ için $\langle x - y_0, y - y_0 \rangle \le 0$ koşulunu sağlayan tek noktasıdır.
3. $C$ kapalı bir $M$ alt uzayıysa, $y_0$, $M$'nin $x - y_0 \in M^{\perp}$ koşulunu sağlayan tek noktasıdır; burada $M^\perp = \{ z \in H : \langle z, u \rangle = 0 \text{ şu elemanların her biri için: } u \in M \}$.
:::

::: proof
1. $d$ infimum olsun ve $\lVert x - y_n \rVert^2 < d^2 + \frac1n$ olacak şekilde $y_n \in C$ seçin. @eq:lsp-parallelogram eşitliğini $x - y_n$ ve $x - y_m$ için uygulayın. $\frac12 (y_n + y_m)$ orta noktası $C$ içindedir, bu yüzden $\lVert x - \frac12 (y_n + y_m) \rVert \ge d$ olur ve
$$ \lVert y_n - y_m \rVert^2 = 2 \lVert x - y_n \rVert^2 + 2 \lVert x - y_m \rVert^2 - 4 \big\lVert x - \tfrac12 (y_n + y_m) \big\rVert^2 < \tfrac2n + \tfrac2m . $$
Demek ki $(y_n)$ bir Cauchy dizisidir. $H$ tam olduğu için dizi yakınsar, $C$ kapalı olduğu için limiti bir $y_0 \in C$ olur ve $\lVert x - y_0 \rVert = d$ bulunur. $y_0'$ başka bir en yakın nokta ise, aynı özdeşliği $y_n$ ve $y_m$ yerine $y_0$ ve $y_0'$ ile uygulamak $\lVert y_0 - y_0' \rVert^2 \le 0$ verir.
2. $y \in C$ ve $0 < t \le 1$ olsun. $y_0 + t (y - y_0)$ noktası $C$ içindedir, bu yüzden $x$'e uzaklığı en az $d$'dir:
$$ \lVert x - y_0 \rVert^2 - 2t \langle x - y_0, y - y_0 \rangle + t^2 \lVert y - y_0 \rVert^2 \ge \lVert x - y_0 \rVert^2 . $$
$t$'ye bölün ve $t \to 0$ alın. Tersine, bir $z \in C$ her $y \in C$ için $\langle x - z, y - z \rangle \le 0$ koşulunu sağlıyorsa $\lVert x - y \rVert^2 = \lVert x - z \rVert^2 - 2 \langle x - z, y - z \rangle + \lVert y - z \rVert^2 \ge \lVert x - z \rVert^2$ olur, yani $z$ en yakın noktadır.
3. $C = M$ için, $u \in M$ olmak üzere $y = y_0 \pm u$ noktaları $M$ içindedir ve madde 2 $\langle x - y_0, u \rangle = 0$ verir.
:::

Madde 3'te $y_0$, $x$'in $M$ üzerindeki ortogonal izdüşümüdür ve $x = y_0 + (x - y_0)$ yazımı $x$'i $M$'den bir vektör ile $M^\perp$'den bir vektörün toplamı olarak gösterir. İlk örnekte $M$ sabitlerin doğrusudur ve $y_0 = \frac12$'dir.

## $L^2$ üzerinde doğrusal fonksiyoneller

Bir $g \in L^2$ sabitleyin. O zaman $\Lambda f = \langle f, g \rangle$, $f$'de doğrusaldır ve $|\Lambda f| \le \lVert g \rVert_2 \lVert f \rVert_2$ olur. Örneğin $L^2[0, 1]$ üzerinde $\Lambda f = \int_0^{1/2} f$ fonksiyoneli $g = \mathbf{1}_{[0, 1/2]}$ ile elde edilir. Sınırlı her doğrusal fonksiyonel bu biçimde ortaya çıkar.

::: proposition prop:lsp-l2-functional ($L^2$ üzerinde Riesz temsili)
$H$ bir Hilbert uzayı olsun ve $\Lambda : H \to \mathbb{R}$, her $x$ için $|\Lambda x| \le A \lVert x \rVert$ olan doğrusal bir dönüşüm olsun. O zaman her $x \in H$ için $\Lambda x = \langle x, g \rangle$ koşulunu sağlayan tek bir $g \in H$ vardır. $H = L^2(\mu)$ için bu, $\Lambda f = \int f g \, d\mu$ demektir.
:::

::: proof
$\Lambda = 0$ ise $g = 0$ alın. Aksi hâlde $M = \{\Lambda = 0\}$ çekirdeği, $\Lambda$ sürekli olduğu için kapalı bir alt uzaydır ve $M \ne H$ olur. $x_1 \notin M$ alın ve $y_0$ onun $M$ üzerindeki izdüşümü olsun (@thm:lsp-projection). O zaman $z = x_1 - y_0$, $M$'ye ortogonaldir ve $z \notin M$ olduğundan $\Lambda z \ne 0$ olur. Her $x$ için $x - \frac{\Lambda x}{\Lambda z} z$ vektörü $M$ içindedir, bu yüzden $z$'ye ortogonaldir:
$$ \langle x, z \rangle = \frac{\Lambda x}{\Lambda z} \lVert z \rVert^2 , \qquad \text{yani} \qquad \Lambda x = \Big\langle x, \frac{\Lambda z}{\lVert z \rVert^2} z \Big\rangle . $$
$g$ ve $g'$ ikisi de uygunsa her $x$ için $\langle x, g - g' \rangle = 0$ olur. $x = g - g'$ alın.
:::

Buna **$L^2$ üzerinde bir fonksiyonelin Riesz temsili** (Riesz representation of a functional on $L^2$) denir. Bölüm 9, ölçülerin yoğunluklarını kurmak için bunu kullanır.

::: check chk:lsp-hilbert
1. $L^2[0, 1]$ içinde $x^2$'ye en yakın sabiti ve uzaklığı bulun.
2. @eq:lsp-parallelogram eşitliğinin, $\mathbb{R}^2$'nin $\lVert \cdot \rVert_\infty$ normuyla $x = (1, 0)$ ve $y = (0, 1)$ için sağlanmadığını kontrol edin.
3. $L^2[0, 1]$ üzerinde $\Lambda f = \int_0^1 x f(x) \, dx$ fonksiyonelini hangi $g$ temsil eder? Bu $\Lambda$ için en iyi $A$ değerini bulun.
:::
