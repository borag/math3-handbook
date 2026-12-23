---
title: "Paralelkenar yasası"
source: content/N7-functional-analysis/02-hilbert-spaces/02-hilb-parallelogram.md
source_hash: "b1353b11"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Öklid normlu düzlemde $x = (2, 0)$ ve $y = (1, \frac32)$ alın. Bunlar, @fig:hilb-parallelogram içindeki paralelkenarı gerer; köşegenleri $x + y = (3, \frac32)$ ve $x - y = (1, -\frac32)$'dir. Köşegenlerin karelerinin toplamı $\frac{45}{4} + \frac{13}{4} = \frac{29}{2}$ olur. Dört kenarın karelerinin toplamı da $2 \cdot 4 + 2 \cdot \frac{13}{4} = \frac{29}{2}$'dir. Bu eşitlik düzlemin her paralelkenarı için geçerlidir ve hangi normların bir iç çarpımdan geldiğini belirler.

::: figure fig:hilb-parallelogram {fig=n7-hilb-parallelogram width=0.6}
Kenarları $x = (2, 0)$ ve $y = (1, \frac32)$ olan paralelkenar ve $x + y$ ile $x - y$ köşegenleri (kesikli). İki köşegenin karelerinin toplamı olan $\frac{29}{2}$, dört kenarın karelerinin toplamına eşittir.
:::

::: definition def:hilb-parallelogram-law (Paralelkenar yasası)
$X$, $\mathbb{K}$ üzerinde bir normlu uzay olsun. Aşağıdaki eşitlik geçerliyse $X$'in normu **paralelkenar yasası**nı (parallelogram law) sağlar:
$$ \lVert x + y \rVert^2 + \lVert x - y \rVert^2 = 2 \lVert x \rVert^2 + 2 \lVert y \rVert^2 \qquad \text{şu elemanların her biri için: } x, y \in X . $$
:::

::: lean def:hilb-parallelogram-law
:::

Norm bir iç çarpımdan geliyorsa $\lVert x \pm y \rVert^2 = \lVert x \rVert^2 \pm 2 \operatorname{Re} \langle x, y \rangle + \lVert y \rVert^2$ olur. İki işaret için toplayın; $\operatorname{Re} \langle x, y \rangle$ içeren terimler sadeleşir. Demek ki her iç çarpım uzayının normu, gerçek ya da karmaşık skalerlerle, bu yasayı sağlar. Köşeleri $0$, $x$ ve $y$ olan üçgende yasa, $0$'dan çıkan kenarortayın uzunluğunu verir:
$$ \Big\lVert \frac{x + y}{2} \Big\rVert^2 = \frac12 \lVert x \rVert^2 + \frac12 \lVert y \rVert^2 - \frac14 \lVert x - y \rVert^2 . $$
N6'daki izdüşüm teoreminin ispatı yasayı bu biçimde kullanır.

## Normdan iç çarpıma

Gerçek bir iç çarpım uzayında, yukarıdaki açılım gereğince $\langle x, y \rangle = \frac14 \big( \lVert x + y \rVert^2 - \lVert x - y \rVert^2 \big)$ olur. Karmaşık bir iç çarpım uzayında A2'nin kutuplama özdeşliği (@prop:cip-polarization) şunu verir:
$$ \langle x, y \rangle = \frac14 \sum_{k=0}^{3} i^k \lVert i^k x + y \rVert^2 . $$
Demek ki norm, iç çarpımı belirler. Sıradaki örnek, bununla bir normdan bir iç çarpımı geri elde eder.

::: example ex:hilb-polarization-plane (Normundan bir iç çarpım)
$\mathbb{R}^2$ üzerinde $\lVert (a, b) \rVert = (a^2 + a b + b^2)^{1/2}$ olsun. Gerçek kutuplama şunu verir:
$$ \langle e_1, e_2 \rangle = \frac14 \big( \lVert (1, 1) \rVert^2 - \lVert (1, -1) \rVert^2 \big) = \frac14 (3 - 1) = \frac12 , $$
ayrıca $\langle e_1, e_1 \rangle = \langle e_2, e_2 \rangle = 1$ olur. Demek ki norm, pozitif tanımlı $G = \begin{pmatrix} 1 & 1/2 \\ 1/2 & 1 \end{pmatrix}$ ile $\langle u, v \rangle = u^{\mathsf T} G v$ iç çarpımından gelir. Birim küre $a^2 + a b + b^2 = 1$ elipsidir. Yarı eksenleri $(1, 1)$ ve $(1, -1)$ boyunca uzanır ve uzunlukları $\sqrt{2/3} \approx 0.816$ ve $\sqrt2 \approx 1.414$'tür.
:::

Yasa her seferinde yalnızca iki vektör içerir. Jordan ve von Neumann bunun yeterli de olduğunu ispatladı [@jordanvonneumann1935].

::: theorem thm:hilb-jordan-von-neumann (Jordan ve von Neumann)
$X$, $\mathbb{K}$ üzerinde bir normlu uzay olsun. $X$ üzerinde her $x$ için $\langle x, x \rangle = \lVert x \rVert^2$ olan bir iç çarpım ancak ve ancak norm paralelkenar yasasını sağlıyorsa vardır. Bu durumda iç çarpım yukarıdaki kutuplama formülleriyle verilir.
:::

::: proof
Bir iç çarpım normunun yasayı sağladığını yukarıda gösterdik. $\mathbb{K} = \mathbb{R}$ için karşıt yön @exr:nsp-parallelogram alıştırmasındadır: alıştırmanın çözümü, $s(x, y) = \frac14 \big( \lVert x + y \rVert^2 - \lVert x - y \rVert^2 \big)$ ifadesinin $s(x, x) = \lVert x \rVert^2$ olan simetrik bir çift doğrusal form olduğunu gösterir.

$\mathbb{K} = \mathbb{C}$ olsun. Yalnızca gerçek skalerlerle $X$, normu yasayı sağlayan gerçek bir normlu uzaydır, dolayısıyla gerçek durum $s$ formunu verir. $\lVert i z \rVert = \lVert z \rVert$ olduğundan $s$'nin formülü $s(i x, i y) = s(x, y)$ verir. O zaman $s(x, i y) = s(i (-i x), i y) = s(-i x, y) = -s(i x, y)$ ve $s(i x, x) = -s(x, i x) = -s(i x, x)$, dolayısıyla $s(i x, x) = 0$ olur. Şunu tanımlayın:
$$ \langle x, y \rangle = s(x, y) + i \, s(i x, y) . $$
$s$ öyle olduğundan bu ifade $y$'ye göre toplamsaldır ve gerçek skalerlerle doğrusaldır. Ayrıca $\langle x, i y \rangle = -s(i x, y) + i \, s(x, y) = i \langle x, y \rangle$ olur, dolayısıyla ifade $y$'ye göre karmaşık doğrusaldır. Sonra $\langle y, x \rangle = s(x, y) + i \, s(x, i y) = s(x, y) - i \, s(i x, y) = \overline{\langle x, y \rangle}$ olur, dolayısıyla ifade $x$'e göre eşlenik doğrusaldır. Son olarak $\langle x, x \rangle = s(x, x) = \lVert x \rVert^2$ olur ve bu, $x \ne 0$ için pozitiftir.
:::

::: lean thm:hilb-jordan-von-neumann
:::

Teoremin bir resmi vardır. Gerçek bir düzlemde bir iç çarpım normunun birim küresi bir elipstir. Demek ki gerçek bir normlu uzay, ancak ve ancak $0$'dan geçen her düzlemin birim küresi bir elips ise bir iç çarpım uzayıdır.

## Yasayı sağlamayan normlar

Bir normun hiçbir iç çarpımdan gelmediğini göstermek için yasayı bozan tek bir $x, y$ çifti yeter. @fig:hilb-law-fails içindeki resim, $\ell^1$ için böyle bir çifti @ex:hilb-polarization-plane örneğindeki elipsin yanında gösteriyor.

::: figure fig:hilb-law-fails {fig=n7-hilb-law-fails width=0.9}
Solda: $\lVert \cdot \rVert_1$ normunun düzlemdeki birim küresi, köşesi üzerinde duran bir kare. $e_1$ ve $e_2$ kenarlarının normu $1$, $e_1 \pm e_2$ köşegenlerinin normu $2$'dir, dolayısıyla yasa $8 = 4$ hâlini alır ve bozulur. Sağda: @ex:hilb-polarization-plane örneğindeki normun birim küresi $a^2 + a b + b^2 = 1$, eksenleri $(1, 1)$ ve $(1, -1)$ boyunca uzanan bir elips.
:::

::: example ex:hilb-law-fails (Hilbert uzayı olmayan Banach uzayları)
1. $1 \le p < \infty$ olmak üzere $\ell^p$ içinde $e_1$ ve $e_2$ alın. O zaman $\lVert e_1 \pm e_2 \rVert_p = 2^{1/p}$ olur, dolayısıyla yasanın sol tarafı $2 \cdot 2^{2/p}$, sağ tarafı $4$'tür. Bunlar yalnızca $p = 2$ için eşittir.
2. $\ell^\infty$ ve $c_0$ içinde $\lVert e_1 \pm e_2 \rVert_\infty = 1$ olur ve iki taraf $2$ ve $4$'tür.
3. Sup normlu $C[0, 1]$ içinde $f = 1$ ve $g(x) = x$ alın. O zaman $\lVert f + g \rVert_\infty = 2$, $\lVert f - g \rVert_\infty = 1$ ve $\lVert f \rVert_\infty = \lVert g \rVert_\infty = 1$ olur. İki taraf $5$ ve $4$'tür.
:::

Demek ki bu tam uzaylar Hilbert uzayı değildir.

::: check chk:hilb-parallelogram
1. Öklid düzleminde $x = (1, 2)$ ve $y = (3, -1)$ için paralelkenar yasasını kontrol edin.
2. Gerçek bir iç çarpım uzayında $\lVert x + y \rVert = 5$ ve $\lVert x - y \rVert = 3$ olsun. $\langle x, y \rangle$ değerini bulun.
3. $\mathbb{R}^2$ üzerindeki $\lVert (a, b) \rVert = \max(|a|, |b|)$ normunun birim küresi bir elips midir? @thm:hilb-jordan-von-neumann bu norm hakkında ne söyler?
:::
