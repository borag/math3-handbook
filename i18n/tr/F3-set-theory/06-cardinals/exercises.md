---
title: Alıştırmalar
source: content/F3-set-theory/06-cardinals/exercises.md
source_hash: "0cca03e8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:crd-compute {level=1}
Her kardinali hesaplayın.

1. $5 + 7$, $5 \cdot 7$, $2^5$ ve $5^2$
2. $\aleph_0 + 5$, $\aleph_0 \cdot 5$, $5^{\aleph_0}$ ve $\aleph_0^5$
3. $\aleph_1 + \aleph_3$, $\aleph_1 \cdot \aleph_3$ ve $\aleph_\omega + \aleph_2$
4. $0^0$, $0^{\aleph_0}$ ve $1^{\aleph_1}$
:::

::: exercise exr:crd-familiar-sizes {level=1}
Her kümenin kardinalini bulun: $\mathbb{Z}$; $\mathbb{Q} \times \mathbb{Q}$; $\omega$'nın sonlu alt kümelerinin kümesi; $\mathbb{R} \setminus \mathbb{Q}$; $[0, 1]$ aralığı; doğal sayı dizilerinin kümesi ${}^{\omega}\omega$; $\mathcal{P}(\mathbb{Q})$.
:::

::: exercise exr:crd-which-cardinals {level=1}
Bu ordinallerden hangileri kardinal sayıdır? Kardinal sayı olmayan her biri için kardinalini verin.

$0$, $1$, $100$, $\omega$, $\omega + 1$, $\omega \cdot \omega$, $\omega^\omega$, $\varepsilon_0$, $\omega_1$, $\omega_1 + \omega$, $\omega_1 \cdot 2$, $\omega_2$, $\omega_\omega$.
:::

::: exercise exr:crd-ordinal-or-cardinal {level=1}
Her ikili için Bölüm 5'teki ordinali ve bu bölümdeki kardinal sayıyı hesaplayın.

1. $\omega + \omega$ ve $\aleph_0 + \aleph_0$
2. $1 + \omega$, $\omega + 1$ ve $1 + \aleph_0$, $\aleph_0 + 1$
3. $\omega \cdot 2$, $2 \cdot \omega$ ve $\aleph_0 \cdot 2$, $2 \cdot \aleph_0$
4. $2^\omega$ ve $2^{\aleph_0}$
:::

::: exercise exr:crd-double {level=2}
$\kappa$ sonsuz bir kardinal sayı olsun. @prop:crd-max yerine $\kappa \cdot \kappa = \kappa$ eşitliğini kullanarak $\kappa + \kappa = \kappa$ olduğunu ispatlayın. Sonra büyüklüğü $\kappa$ olan her kümenin, büyüklüğü $\kappa$ olan iki ayrık kümenin birleşimi olduğunu gösterin.
:::

::: exercise exr:crd-aleph-zero-n {level=2}
Her $n \ge 1$ doğal sayısı için $\aleph_0^n = \aleph_0$ olduğunu, $n$ üzerinde tümevarımla, Cantor'un eşleme fonksiyonunu kullanarak ve @thm:crd-hessenberg kullanmadan ispatlayın. $\omega \times \omega \times \omega$ kümesinden $\omega$ kümesine açık bir bire bir örten fonksiyon verin.
:::

::: exercise exr:crd-plane {level=2}
$|\mathbb{R} \times \mathbb{R}| = |\mathbb{R}|$ olduğunu iki yolla ispatlayın.

1. @prop:crd-continuum ve @prop:crd-power-laws içindeki yasaları kullanarak.
2. $\mathcal{P}(\omega) \times \mathcal{P}(\omega)$ kümesinden $\mathcal{P}(\omega)$ kümesine açık bir bire bir örten fonksiyonla.
:::

::: exercise exr:crd-power-laws {level=2}
1. @prop:crd-power-laws içindeki madde 3'ün bire bir örten fonksiyonunu açıkça yazın ve bire bir örten olduğunu ispatlayın.
2. Madde 4'ün $\kappa = \lambda = \kappa' = 0$ ve $\lambda' = 1$ için bozulduğunu gösterin.
3. Sonlu kardinal sayılarla $(\kappa^\lambda)^\mu$ ile $\kappa^{(\lambda^\mu)}$ değerlerinin farklı olabileceğini gösterin.
:::

::: exercise exr:crd-pairings {level=2 compute=true}
`examples/F3/pairing` paketini kullanın ya da elle hesaplayın.

1. $(7, 3)$ ve $(3, 7)$ ikililerinin Cantor sıralamasındaki ve kanonik sıralamadaki yerlerini bulun.
2. Her sıralamada $100$. ve $1000$. yerdeki ikilileri bulun.
3. $x, y \le 4$ olan hangi $(x, y)$ ikilileri iki sıralamada da aynı yerdedir?
:::

::: exercise exr:crd-hartogs-bound {level=3}
$A$ bir küme olsun. Seçim aksiyomunu kullanmadan, $h(A)$ kümesinden $\mathcal{P}(\mathcal{P}(A \times A))$ kümesine bir bire bir fonksiyon verin. İpucu: $\alpha$'yı, tipi $\alpha$ olan $R \subseteq A \times A$ iyi sıralamalarının kümesine gönderin.
:::

::: exercise exr:crd-omega-one-square {level=3}
1. $\omega_1 \times \omega_1$ üzerindeki kanonik sıralamanın tipinin $\omega_1$ olduğunu doğrudan gösterin: her ikilinin sayılabilir sayıda öncülü vardır.
2. Bölüm 5'teki $\omega_1 \cdot \omega_1$ ordinal çarpımının $\omega_1$'den büyük olduğunu ve kardinalinin $\aleph_1$ olduğunu gösterin.
:::

::: exercise exr:crd-monotone {level=3}
$\mathbb{R}$'den $\mathbb{R}$'ye azalmayan fonksiyonların kümesinin büyüklüğünün $\mathfrak{c}$ olduğunu ispatlayın. Böyle bir fonksiyonun en çok sayılabilir sayıda süreksizlik noktası olduğunu ve fonksiyonun, $\mathbb{Q}$ üzerindeki değerleri ile bu noktalardaki değerleri tarafından belirlendiğini kullanın.
:::

::: exercise exr:crd-countable-subsets {level=3}
1. $\mathbb{R}$'nin tam olarak $\mathfrak{c}$ tane sayılabilir alt kümesi olduğunu ispatlayın.
2. $\omega_1$'in tam olarak $2^{\aleph_0}$ tane sayılabilir alt kümesi olduğunu ispatlayın.
:::

::: exercise exr:crd-aleph-omega-power {level=3}
$\aleph_\omega^{\aleph_0} > \aleph_\omega$ olduğunu köşegen yöntemiyle ispatlayın. $(g_\xi)_{\xi < \omega_\omega}$ ailesinin $\omega$'dan $\omega_\omega$'ya giden fonksiyonları sıraladığını varsayın. $\omega$'dan $\omega_\omega$'ya giden öyle bir $h$ fonksiyonu kurun ki her $\xi < \omega_n$ için $h(n)$, $g_\xi(n)$'den farklı olsun.
:::

::: exercise exr:crd-aleph-fixed-point {level=3}
$\kappa_0 = \omega$, $\kappa_{n + 1} = \omega_{\kappa_n}$ ve $\kappa = \sup_n \kappa_n$ olsun.

1. $\aleph_\kappa = \kappa$ olduğunu ispatlayın.
2. $\kappa$'nın, $\aleph_\kappa = \kappa$ koşulunu sağlayan en küçük kardinal sayı olduğunu ispatlayın.
3. Büyüklüğü $\kappa$ olan bir kümenin, daha küçük büyüklükte sayılabilir sayıda kümenin birleşimi olduğunu gösterin.
:::

::: exercise exr:crd-hessenberg-paper {level=4 source=hessenberg1906}
Hessenberg'in *Grundbegriffe der Mengenlehre* [@hessenberg1906] adlı eserinin, bir alefin kendisiyle çarpımını ele alan kısmını okuyun. Hessenberg, $\aleph_\alpha \cdot \aleph_\alpha = \aleph_\alpha$ eşitliğini nasıl ispatlıyor? İkililer üzerinde hangi sıralamayı kullanıyor ve bu sıralama, @def:crd-canonical-order içindeki kanonik sıralamayla ve @thm:crd-hessenberg ispatıyla nasıl karşılaştırılır?
:::

::: exercise exr:crd-hartogs-paper {level=4 source=hartogs1915}
Hartogs'un 1915 tarihli makalesini [@hartogs1915] okuyun. Hartogs'un ne von Neumann ordinalleri ne de değiştirme aksiyomu vardı. Verilen bir kümenin içine bire bir gönderilemeyen iyi sıralı bir kümeyi nasıl kuruyor? Sonra onun ikinci sonucunu ispatlayın: herhangi iki küme $\preceq$ ile karşılaştırılabiliyorsa her kümenin bir iyi sıralaması vardır. @thm:crd-hartogs kullanın.
:::

::: exercise exr:crd-cantor-1878 {level=4 source=cantor1878}
Cantor'un 1878 tarihli makalesini [@cantor1878] okuyun. Makale, bir karenin ve bir doğru parçasının aynı güce sahip olduğunu nasıl gösteriyor? İki gerçek sayının basamaklarını iç içe geçiren bir ispatın, iki açılımı olan gerçek sayılarla başa çıkması gerekir. Makale bu sorunu nasıl çözüyor? Sonucunu @prop:crd-continuum ve @exr:crd-plane ile karşılaştırın.
:::
