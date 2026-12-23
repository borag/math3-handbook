---
title: "Sonsuz yakın noktalar"
source: content/G7-algebraic-varieties/09-blowing-up/05-blw-noether.md
source_hash: "e3399e58"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir noktanın üzerindeki noktalar

::: definition def:blw-near (Sonsuz yakın noktalar) {lean="none: Mathlib has no blow-ups of surfaces at points with their exceptional curves, so infinitely near points have no statement there"}
$p$, bir $S$ yüzeyinin pürüzsüz bir noktası olsun. $p$ için bir **sonsuz yakın nokta** (infinitely near point), bir $q_0 = p, q_1, \dots, q_n$ zincirinin sonundaki, $n \ge 1$ olan bir $q_n$ noktasıdır. Burada $S_0 = S$'dir, $S_{i + 1}$ yüzeyi $S_i$'nin $q_i$'deki patlatmasıdır ve $q_{i + 1}$, bu patlatmanın istisnai eğrisinin bir noktasıdır.
:::

$F$, katlı çarpanlara izin verilen, sıfırdan farklı bir form olsun. $F$'nin denklemini zincir boyunca taşırız. Orijini $q_i$ olan koordinatlarda, @eq:blw-strict eşitliğindeki gibi, $x$'in ya da $y$'nin kuvvetine böleriz. Sonsuz yakın bir $q$ noktasındaki $m_q(F)$ *katlılığı*, son öz dönüşüğün oradaki katlılığıdır. $m_q(F) \ge 1$ ise $q$'nun $F$ *üzerinde olduğunu* söyleriz. @prop:blw-strict gereğince $m_{q_1}(F) \le m_p(F)$'dir, dolayısıyla katlılıklar bir zincir boyunca artmaz.

## Noether formülü

@prop:bzt-multiplicities gereğince $i_p(F, G)$ en az $m_p(F)m_p(G)$'dir. Sonsuz yakın noktalar kesin farkı verir.

::: theorem thm:blw-noether (Noether formülü) {lean="none: Mathlib has no infinitely near points and no Bezout's theorem, so Noether's formula has no statement there"}
$F$ ve $G$, $k[x, y, z]$'de sıfırdan farklı formlar olsun ve $p \in \mathbb{P}^2$, bunların ortak bir bileşeninin geçmediği bir nokta olsun. O zaman
$$ i_p(F, G) = \sum_q m_q(F)\,m_q(G) , $$ {#eq:blw-noether}
olur; burada $q$, $p$'yi ve ona sonsuz yakın noktaları dolaşır. Yalnızca sonlu sayıda terim $0$ değildir.
:::

::: proof
$p$ bir afin düzlemin orijini olsun, $f, g$ denklemler ve $m, m'$ bunların $p$'deki katlılıkları olsun. $m = 0$ ise $p$ ve ona sonsuz yakın noktalar $F$ üzerinde değildir ve iki taraf da $0$'dır. Aynısı $m' = 0$ için geçerlidir. $m, m' \ge 1$ olsun. $x = 0$'ın $f$'nin bir teğet doğrusu olmadığını varsayabilir ve katlı çarpanlara izin veren @lem:blw-ring lemmasını kullanabiliriz. $f$ ve $g$'nin $p$'den geçen ortak bir çarpanı olmadığından, $g$'nin sınıfı $\mathcal{O} = R/(f)$'de bir sıfır bölen değildir. $\mathcal{O}_1$'de @eq:blw-strict gereğince $g = x^{m'}g_1$'dir. $x$ ile çarpma $\mathcal{O}_1$ üzerinde birebirdir, dolayısıyla
$$ i_p(f, g) = \dim \mathcal{O}_1/g\mathcal{O}_1 = \dim \mathcal{O}_1/x^{m'}\mathcal{O}_1 + \dim \mathcal{O}_1/g_1\mathcal{O}_1 . $$
Birinci terim, lemmanın 3. maddesi gereğince $m'm$'dir. İkincisi, $p$'nin üzerindeki $q$ noktaları üzerinden $\dim \mathcal{O}_q/g_1\mathcal{O}_q = i_q(f_1, g_1)$ sayılarının toplamıdır. O hâlde
$$ i_p(f, g) = mm' + \sum_{q \in E}i_q(f_1, g_1) . $$ {#eq:blw-noether-step}
$mm' \ge 1$ olduğundan bütün $i_q(f_1, g_1)$ sayıları $i_p(f, g)$'den küçüktür. Demek ki $f_1$ ve $g_1$'in $q$'dan geçen ortak çarpanı yoktur, bu sayıların yalnızca sonlu sayıda olanı $0$ değildir ve teorem $i_p(f, g)$ üzerinde tümevarımla çıkar.
:::

Özel olarak $i_p(F, G) = m_p(F)m_p(G)$ ancak ve ancak $E$'nin hiçbir noktası iki öz dönüşüğün ikisinde birden bulunmuyorsa geçerlidir. @prop:blw-strict gereğince bu, $F$ ve $G$'nin $p$'de ortak teğet doğrusunun olmadığı anlamına gelir. $p$'de pürüzsüz olan iki eğrinin, $p$ de içinde olmak üzere, bir zincirde ancak ve ancak $i_p(F, G) = n$ ise $n$ ortak noktası vardır.

::: example ex:blw-two-cusps (İki sivri nokta)
$\operatorname{char} k \ne 2$ olsun. $y^2 = x^3$ ve $y^2 = 2x^3$ sivri noktalı eğrilerinin orijindeki kesişim sayısı $6$'dır, çünkü $(y^2 - x^3, y^2 - 2x^3) = (y^2, x^3)$'tür. Katlılıklar bu sayının nereden geldiğini gösterir (@fig:blw-noether). Orijinde $2 \cdot 2$ vardır. $y = xy_1$ haritasında öz dönüşükler $x = y_1^2$ ve $2x = y_1^2$ parabolleridir. Bunlar $E$'ye ve birbirlerine tek bir $q_1$ noktasında değer ve orada ikisinin de katlılığı $1$'dir. $q_1$'i $x = x_1y_1$ ile patlatır ve $y_1 = x_1$ ve $y_1 = 2x_1$ doğrularını elde ederiz. Bunlar bir $q_2$ ortak noktasında daha kesişir ve oradaki yönleri farklıdır. Demek ki $6 = 2 \cdot 2 + 1 \cdot 1 + 1 \cdot 1$'dir.
:::

::: figure fig:blw-noether {fig=g7-blw-noether width=0.95}
@ex:blw-two-cusps örneğindeki iki sivri noktalı eğri, bir patlatmadan sonraki ve iki patlatmadan sonraki öz dönüşükleri. Sayılar $p$, $q_1$ ve $q_2$ ortak noktalarındaki katlılıkların çarpımlarıdır. Kalın doğrular istisnai eğrilerdir: ikinci resimde bir tane, sonuncuda iki eksenin ikisi de.
:::

::: check chk:blw-noether
1. $y^2 = x^3$ sivri noktalı eğrisi ile $y = 0$ doğrusunun ortak sonsuz yakın noktalarını bulun ve @eq:blw-noether eşitliğini kontrol edin.
2. $y = x^2$ ve $y = x^2 + x^5$ eğrileri orijinde kesişir. Bu kısmın anlamında kaç ortak noktaları vardır?
3. $F$ ve $G$'nin $p$'de, aynı $m$ teğet doğruyla, adi $m$ katlı noktaları olsun ve $i_p(F, G)$ sonlu olsun. $i_p(F, G) \ge m^2 + m$ olduğunu gösterin.
:::
