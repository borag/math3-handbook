---
title: "İçeride gradyan"
source: content/N11-elliptic-equations/11-quasilinear-equations/05-eql-interior-gradient.md
source_hash: "7d10d24b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir çözüm ve ötelemesi

$u$'nun grafiğini bir $\tau$ vektörüyle kaydırın ve onu, iki bölgeye de ait olan noktaların üzerinde eski grafikle karşılaştırın. Bu fikir, denklemin türevinin yerini alır (@fig:eql-translate).

::: figure fig:eql-translate {fig=n11-eql-translate width=0.95}
Bir çözüm ve ötelemesi. (a) $U$ diski, kaydırılmış $U - \tau$ diski ve ortak $V$ parçaları. $\partial V$'nin her noktası ya $\partial U$ üzerindedir ya da onun için $z + \tau \in \partial U$'dur. (b) Ortak parça üzerinde $u(z)$ ve $u(z + \tau)$'nun profilleri. Fark, $V$'nin sınırında en büyüktür.
:::

::: proposition prop:eql-gradient-maximum (En büyük eğim sınırdadır)
$u \in C^2(U) \cap C(\bar U)$, $U$'da $Qu = 0$ ile verilsin ve şu koşul sağlansın:
$$ |u(x) - u(x_0)| \le K \, |x - x_0| \qquad \text{şunların hepsi için: } x \in \bar U , \ x_0 \in \partial U . $$
O zaman her $x, y \in \bar U$ için $|u(x) - u(y)| \le K |x - y|$'dir. Özel olarak $U$'da $|\nabla u| \le K$'dir.
:::

::: proof
$x, y \in U$ ve $\tau = y - x \ne 0$ olsun. $V = \{ z \in U : z + \tau \in U \}$ kümesi açıktır ve $x \in V$'dir. $u_\tau(z) = u(z + \tau)$ fonksiyonu $V$'de $Q u_\tau = 0$'ı çözer; $u + K |\tau|$ da öyle. İkisi de $\bar V$ üzerinde süreklidir. $z \in \partial V$ olsun. O zaman $z$ ve $z + \tau$, $\bar U$'dadır. İkisi birden $U$'da değildir, çünkü öyle olsaydı $z$ açık $V$ kümesinde olurdu. Demek ki biri $\partial U$ üzerindedir ve varsayım gereğince
$$ u_\tau(z) = u(z + \tau) \le u(z) + K |\tau| \qquad \text{şunun için: } z \in \partial V . $$
@thm:eql-comparison gereğince eşitsizlik $V$'de geçerlidir. $z = x$ için bu, $u(y) \le u(x) + K |x - y|$'dir. $x$ ile $y$'nin yerlerini değiştirir ve $U$'da iddiayı elde ederiz. Süreklilikle $\bar U$'da da geçerlidir.
:::

İspat yalnızca $Q$'nun katsayılarında $x$ bulunmadığını, dolayısıyla çözümlerin ötelemelerinin çözüm olduğunu ve sabitlerin eklenebildiğini kullanır. $U$'nun dışbükeyliği burada hiçbir rol oynamaz.

::: corollary cor:eql-gradient-bound (Gradyan sınırı)
$U$, $R$ yarıçapıyla düzgün dışbükey olsun, $g \in C^2(\bar U)$ olsun ve $K$, @eq:eql-slope-constant sayısı olsun. $u \in C^2(U) \cap C(\bar U)$, $U$'da $Qu = 0$'ı ve $\partial U$ üzerinde $u = g$'yi çözüyorsa $U$'da $|\nabla u| \le K$'dir.
:::

::: proof
@lem:eql-bounded-slope, @prop:eql-boundary-gradient ve @prop:eql-gradient-maximum sonuçlarını birleştirin.
:::

Demek ki planın 2. ve 3. adımları tamamdır. $K$ sayısı yalnızca $U$'ya ve $g$'ye bağlıdır ve denklem işin içine girmez. Minimal yüzey denklemi için ve $\Delta u = 0$ için aynıdır.

::: example ex:eql-films-bound (Disk üzerinde eğimler)
$U$ birim disk ve $g = x_1^2$ olsun. @ex:eql-disc-slope gereğince, bu sınır değerleriyle her $Qu = 0$ denkleminin her çözümü için $|\nabla u| \le 2$'dir. $Q = -\Delta$ için çözüm, $|\nabla u| = |x|$ olan $u = \frac12 (1 + x_1^2 - x_2^2)$'dir. En büyük eğim $1$'dir, dolayısıyla düzlemlerle elde edilen sınır güvenlidir ama keskin değildir. Zar için bir formül bilmiyoruz. Ama @eq:eql-minimal-surface-open içindeki matrisin özdeğerlerinin bu zar üzerinde $\frac15$ ile $1$ arasında olduğunu biliyoruz.
:::

## Daha azını gören sınırlar

$K$ sınırı bütün $\partial U$'yu ve pürüzsüz verileri gerektirir. Minimal yüzey denklemi için daha fazlası doğrudur: bir noktadaki eğimin yalnızca $u$'yu kullanan bir sınırı vardır. $u > 0$, $B_R \subset \mathbb{R}^n$ yuvarında denklemi çözüyorsa, yalnızca $n$'ye bağlı sabitlerle,
$$ |\nabla u(0)| \le C_1 \, e^{C_2 u(0)^2 / R^2} $$ {#eq:eql-interior-bound}
olur. İki değişkende bu türden bir sınır Finn'e uzanır [@finn1954]. Bombieri, De Giorgi ve Miranda bütün $n$'ler için bir iç sınır ispatladı [@bombieridegiorgimiranda1969] ve Korevaar yalnızca maksimum ilkesini gerektiren bir ispat buldu [@korevaar1986]. @exr:eql-interior-bound bu ispatın adımlarını izletir. Böyle bir sınırla Dirichlet problemi yalnızca sürekli olan sınır değerleri için çözülebilir. $u > 0$ harmonik fonksiyonları için sınır, üstel fonksiyon olmadan, $|\nabla u(0)| \le \frac nR \, u(0)$'dır.

::: check chk:eql-interior-gradient
1. @prop:eql-gradient-maximum önermesinin ispatında $V$ neden boş değildir?
2. İspat $- \sum a_{ij}(x, \nabla u) \, \partial_{ij} u = 0$ için nerede işlemezdi?
3. $U$ birim yuvar ve $g = \frac12 |x|^2 + x_1$ olsun. @eq:eql-slope-constant ile $K$'yi bulun. $Q = -\Delta$ için gerçek çözüm nedir ve eğimi nedir?
4. @prop:eql-gradient-maximum, $Qu + u = 0$ denklemi için doğru mudur?
:::
