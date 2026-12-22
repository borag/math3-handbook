---
title: Bağımsızlık
source: content/D1-discrete-mathematics/15-probability/03-independence-finite.md
source_hash: "8c10eaae"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birinin gerçekleştiğini bilmek ötekinin olasılığını değiştirmiyorsa iki olay bağımsızdır. Bağımsızlık, uzun deneyleri hesaplanabilir kılan özelliktir: bağımsız olaylar için “hepsi birden” olayının olasılığı bir çarpımdır.

## Bağımsız olaylar

$\mathbb{P}(B) > 0$ ise $\mathbb{P}(A \mid B) = \mathbb{P}(A)$ koşulu, $B$'nin $A$ hakkında hiçbir şey söylemediğini belirtir. $\mathbb{P}(B)$ ile çarparak $A$ ve $B$ bakımından simetrik olan ve $\mathbb{P}(B)$ üzerinde hiçbir koşul gerektirmeyen bir biçim elde edin.

::: definition def:independent-events (Bağımsız olaylar)
$\mathbb{P}(A \cap B) = \mathbb{P}(A) \, \mathbb{P}(B)$ olduğunda $A$ ve $B$ olaylarına **bağımsız** (independent) denir. $A_1, \dots, A_k$ olayları, $m \ge 2$ olmak üzere $i_1 < \dots < i_m$ olan her indis seçimi için aşağıdaki eşitlik sağlandığında bağımsızdır:
$$ \mathbb{P}(A_{i_1} \cap \dots \cap A_{i_m}) = \mathbb{P}(A_{i_1}) \cdots \mathbb{P}(A_{i_m}) $$
Bu eşitlik $m = 2$ için sağlandığında olaylar ikişer ikişer bağımsızdır.
:::

::: lean def:independent-events
:::

Bağımsızlık sayıların bir özelliğidir ve birbiriyle bağlantılı görünen olaylar için de geçerli olabilir. İki zar için $A$ “kırmızı zar 6 gelir” olayı, $S$ de “toplam 7'dir” olayı olsun. O zaman $A \cap S = \{(6, 1)\}$ olur; dolayısıyla $\mathbb{P}(A \cap S) = 1/36 = \frac{1}{6} \cdot \frac{1}{6}$'dır ve $A$ ile $S$ bağımsızdır. 7 yerine 12 toplamı için bağımsız değildirler: $\mathbb{P}(A \cap \{\text{toplam } 12\}) = 1/36$'dır, ama çarpım $\frac{1}{6} \cdot \frac{1}{36}$'dır.

::: proposition prop:dp-independent-complement (Tümleyenler bağımsızlığı korur)
$A$ ve $B$ bağımsızsa $A$ ile $B^c$, $A^c$ ile $B$ ve $A^c$ ile $B^c$ de bağımsızdır.
:::

::: proof
$A$, $A \cap B$ ile $A \cap B^c$'nin ayrık birleşimidir; bu yüzden @prop:dp-rules gereğince $\mathbb{P}(A \cap B^c) = \mathbb{P}(A) - \mathbb{P}(A) \, \mathbb{P}(B) = \mathbb{P}(A) \, \mathbb{P}(B^c)$ olur. Bu, birinci iddiadır. İkinci iddia, $A$ ile $B$'nin yerleri değiştirilmiş birinci iddiadır. Üçüncüsü için birinci iddiayı $A^c$ ve $B$'ye uygulayın.
:::

::: lean prop:dp-independent-complement
:::

::: example ex:dp-pairwise (İkişer ikişer bağımsız ama bağımsız değil)
İki hilesiz para atın. $A$ “birinci para tura gelir”, $B$ “ikinci para tura gelir”, $C$ de “iki para aynı gelir” olayı olsun. Her olayın olasılığı $1/2$'dir ve bunlardan herhangi ikisinin kesişimi, olasılığı $1/4$ olan tek $HH$ sonucudur. Bu yüzden üç olay ikişer ikişer bağımsızdır. Ama $A \cap B \cap C = \{HH\}$ olayının olasılığı $1/8$ değil, $1/4$'tür. Olaylardan herhangi ikisi üçüncüyü belirler; bu yüzden üç olay birlikte bağımsız değildir.
:::

## Bağımsız denemeler

Aynı koşullarda tekrarlanan ve bir tekrarın ötekini etkilemediği bir deney bir çarpım uzayı verir. Bu uzayın sonuçları, tek tek tekrarların sonuçlarından oluşan dizilerdir ve bir dizinin ağırlığı, bileşenlerinin ağırlıklarının çarpımıdır.

::: definition def:dp-product-space (Sonlu uzayların çarpımı)
$(\Omega_1, p_1), \dots, (\Omega_n, p_n)$ sonlu olasılık uzayları olsun. Bunların çarpımı, ağırlıkları aşağıdaki gibi olan $\Omega = \Omega_1 \times \dots \times \Omega_n$ uzayıdır:
$$ p(\omega_1, \dots, \omega_n) = p_1(\omega_1) \, p_2(\omega_2) \cdots p_n(\omega_n) . $$
:::

::: lean def:dp-product-space
:::

Çarpımın ağırlıklarının toplamı 1'dir, çünkü çarpımların toplamı $\sum_{\omega_i} p_i(\omega_i) = 1$ toplamlarının çarpımıdır. Ağırlıkları $p(1) = q$ ve $p(0) = 1 - q$ olan $\{0, 1\}$ uzayının $n$ kopyasının çarpımı, her birinin başarı olasılığı $q$ olan $n$ bağımsız denemenin modelidir. Kısım 6 bu modeldeki başarıları sayar.

::: proposition prop:dp-product-independent (Farklı koordinatlar bağımsızdır)
Çarpım uzayında $A_i$ yalnızca $i$ numaralı koordinata bağlı bir olay olsun: bir $E_i \subseteq \Omega_i$ alt kümesi için $A_i = \{\omega : \omega_i \in E_i\}$. O zaman $A_1, \dots, A_n$ olayları bağımsızdır ve $\mathbb{P}(A_i) = \mathbb{P}_i(E_i)$'dir.
:::

::: proof
$i_1 < \dots < i_m$ indislerini alın ve öteki her $i$ indisi için $E_i = \Omega_i$ koyun. $A_{i_1} \cap \dots \cap A_{i_m}$ kesişimi $E_1 \times \dots \times E_n$ kutusudur. Bir kutu üzerinde çarpım ağırlıklarının toplamı, toplamların çarpımıdır:
$$ \sum_{\omega_1 \in E_1} \cdots \sum_{\omega_n \in E_n} p_1(\omega_1) \cdots p_n(\omega_n) = \prod_{i=1}^{n} \mathbb{P}_i(E_i) . $$
$E_i = \Omega_i$ olan çarpanlar 1'e eşittir. Bu, $m = 1$ için $\mathbb{P}(A_i) = \mathbb{P}_i(E_i)$ eşitliğini, genel durumda ise @def:independent-events tanımındaki çarpım formülünü verir.
:::

::: lean prop:dp-product-independent
:::

@fig:sample-space-dice içindeki resmin iki zarı, $\{1, \dots, 6\}$ üzerindeki iki düzgün uzayın çarpımıdır. Bu yüzden kırmızı zarla ilgili her olay, mavi zarla ilgili her olaydan bağımsızdır.

::: example ex:dp-series (Parçalardan oluşan bir zincir)
Bir makine, 4 parçasının hepsi çalıştığında çalışır. Her parça, ötekilerden bağımsız olarak $0.95$ olasılıkla çalışır. O zaman makine $0.95^4 \approx 0.815$ olasılıkla çalışır. Her parçaya paralel bağlanan yedek bir kopya eklenirse, parça ancak iki kopya birden bozulduğunda çalışmaz; bunun olasılığı $0.05^2 = 0.0025$'tir. Yedekli makine $0.9975^4 \approx 0.990$ olasılıkla çalışır.
:::

::: check chk:dp-independence
1. 52 kartlık bir desteden bir kart çekiliyor. “Kupa” ve “as” olayları bağımsız mıdır?
2. $\mathbb{P}(A) = 0$ olan bir $A$ olayının her olaydan bağımsız olduğunu gösterin.
3. Olasılıkları pozitif olan ayrık iki $A$ ve $B$ olayı bağımsız olabilir mi?
:::
