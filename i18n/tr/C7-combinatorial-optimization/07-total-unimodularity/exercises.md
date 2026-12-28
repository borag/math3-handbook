---
title: Alıştırmalar
source: content/C7-combinatorial-optimization/07-total-unimodularity/exercises.md
source_hash: "e4937e4e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:tuni-three-by-four {level=1}
Şu matrisin tümüyle unimodüler olduğunu gösterin:
$$ \begin{pmatrix} 1 & 1 & 0 & 1 \\ -1 & 0 & 1 & 0 \\ 0 & -1 & -1 & 0 \end{pmatrix} $$
Determinantları değil @thm:tuni-ghouila-houri teoremini kullanın.
:::

::: exercise exr:tuni-cycle-det {level=1}
Dört köşeli bir döngünün, her köşe için bir satırı ve her ayrıt için bir sütunu olan matrisini yazın ve determinantını hesaplayın. Dört satır için, işaretli toplam 0 olacak biçimde işaretler bulun. Beş köşe için neden böyle bir seçim yoktur?
:::

::: exercise exr:tuni-hull-triangle {level=1}
$P$, $x, y \ge 0$, $2x + 3y \le 7$ üçgeni olsun. Tam sayı noktalarını çizin ve $P_I$'nın köşelerini ve eşitsizliklerini bulun. Bu eşitsizliklerin hangileri $P$'nin Chvátal-Gomory kesmeleridir?
:::

::: exercise exr:tuni-half-half {level=1}
@ex:tuni-plane içindeki atölyede iki satıra da $\frac12$ ağırlığını verin. Hangi kesmeyi elde edersiniz? Onun $(\frac94, \frac{15}{4})$ köşesini attığını gösterin. Doğrusal programın yeni değeri nedir?
:::

::: exercise exr:tuni-add-identity {level=2}
$A$ tümüyle unimodüler olsun. $(A, I)$'nın tümüyle unimodüler olduğunu iki renkle ispatlayın. Sonra bütün elemanları 1 olan bir satır eklediğinizde özelliği yitiren tümüyle unimodüler bir matris bulun.
:::

::: exercise exr:tuni-two-ones {level=2}
$A$, elemanları 0 ve 1 olan ve her sütununda tam olarak iki tane bir bulunan bir matris olsun. $A$'nın ancak ve ancak satırlar, her sütunun iki sınıfta da bir 1'i olacak biçimde iki sınıfa ayrılabiliyorsa tümüyle unimodüler olduğunu gösterin.
:::

::: exercise exr:tuni-mixed-intervals {level=2}
Bir 0/1 matrisinin her *satırındaki* birler yan yana dursun. Matrisin tümüyle unimodüler olduğunu gösterin. Şimdi bu türden bir matrisi, her *sütunundaki* birlerin yan yana durduğu bir matrisin üstüne koyun. Üç satırlı ve üç sütunlu, tümüyle unimodüler olmayan bir örnek bulun.
:::

::: exercise exr:tuni-dilworth-matching {level=2}
Dilworth teoremini Kőnig teoreminden ispatlayın. $n$ elemanlı bir sıralı küme için, her $v$ elemanına karşılık iki $v'$ ve $v''$ köşesi ve $v < w$ için $v'w''$ ayrıtları olan iki parçalı bir çizge alın. $k$, bir eşlemenin en büyük büyüklüğü olsun. $n - k$ zincir ve en az $n - k$ elemanlı bir antizincir bulun.
:::

::: exercise exr:tuni-clique-rounds {level=2}
$Q$, bir çizgenin ikişer ikişer komşu olan $q \ge 2$ köşesinden oluşan bir küme olsun ve $P$, $x \ge 0$ ve bütün ayrıtlar için $x_u + x_v \le 1$ ile verilsin. $2^t \ge q - 1$ ise $P^{(t)}$ üzerinde $x(Q) \le 1$'in geçerli olduğunu gösterin.
:::

::: exercise exr:tuni-coloring-system {level=2}
Bir çizgenin köşeleri için, komşu köşeler farklı renkler alacak biçimde en küçük renk sayısını bulan bir 0/1 programı yazın. $k$ yeterince büyük olmak üzere $k \ge 2$ olası renk kullanabilirsiniz. İlmeksiz her çizge için doğrusal gevşetmesinin değerinin en çok 2 olduğunu gösterin.
:::

::: exercise exr:tuni-two-parts {level=2}
$X, Y \subseteq \mathbb{Z}^n$ sonlu kümeler olsun ve iki örtüde birden bulunan bir nokta olsun. $\max \{cx : x \in X \cap Y\}$'yi, iki $x \in X$ ve $y \in Y$ kopyası ve $x = y$ zor koşulu olan bir problem olarak yazın. En iyi Lagrange sınırının $\max \{cx : x \in \operatorname{conv} X \cap \operatorname{conv} Y\}$ olduğunu gösterin.
:::

::: exercise exr:tuni-ratio {level=2}
Her $r$ sayısı için $\operatorname{opt} = 1$ ve $\operatorname{lp} \ge r$ olan bir 0/1 programı bulun. Bu, matrisi tümüyle unimodüler ve verileri tam sayı olan bir program için olabilir mi?
:::

::: exercise exr:tuni-inverse {level=3}
$A$, $\det A \ne 0$ olan tümüyle unimodüler bir kare matris olsun. $A^{-1}$'in tümüyle unimodüler olduğunu gösterin. ($(A, I)$ matrisine bakın.)
:::

::: exercise exr:tuni-odd-cycles {level=3}
$x \ge 0$, bir çizgenin bütün $uv$ ayrıtları için $x_u + x_v \le 1$'i sağlasın. $uv$ ayrıtına $1 - x_u - x_v$ uzunluğunu verin. Tek döngü eşitsizliklerinden en az birinin ancak ve ancak ayrıt sayısı tek olan bir döngünün uzunluğu 1'in altındaysa ihlal edildiğini gösterin. Sonra iki kat köşesi olan bir çizgede en kısa yollarla, ihlal edilen bir eşitsizlik bulun ya da hiç olmadığını ispatlayın.
:::

::: exercise exr:tuni-long-triangle {level=3}
$k \ge 1$ için $P_k$, köşeleri $(0, 0)$, $(0, 1)$ ve $(k, \frac12)$ olan üçgen olsun. Tam sayı zarfını bulun. $P_k$'nin birinci kapanışının $(k - 1, \frac12)$ noktasını içerdiğini gösterin. $P_k$ en az kaç tur gerektirir?
:::

::: exercise exr:tuni-cube-rounds {level=4 source=eisenbrandschulz2003}
$P$, $\mathbb{R}^n$'nin $0 \le x \le 1$ küpünde rasyonel bir çokyüzlü olsun. Tam sayı zarfına eşit olan bir $P^{(t)}$ kapanışı bulunduğunu gösterin.

1. $w$ tam sayılı bir satır ve $\delta$, $P$ üzerinde $wx \le \delta$ geçerli olacak biçimde bir tam sayı olsun; $F = \{x \in P : wx = \delta\}$ olsun. $F' = P' \cap F$ olduğunu gösterin. ($F$ üzerinde $ux \le \gamma$ geçerliyse, büyük bir $\lambda$ tam sayısı için $P$ üzerinde $(u + \lambda w)x \le \gamma + \lambda \delta$ geçerlidir.)
2. $P$'nin tam sayı noktası olmasın. $P^{(n)} = \emptyset$ olduğunu $n$ üzerinden tümevarımla gösterin. $P$'nin $x_n = 0$ ve $x_n = 1$ olan kısımlarını kullanın.
3. $u$ tam sayılı bir satır, $\gamma$ bir tam sayı olsun ve $P_I$ üzerinde $ux \le \gamma$ geçerli olsun. Şunu gösterin: bir $\delta > \gamma$ tam sayısı için $P^{(s)}$ üzerinde $ux \le \delta$ geçerliyse $P^{(s + n + 1)}$ üzerinde $ux \le \delta - 1$ geçerlidir.
4. İspatı bitirin. $P_I$'nın eşitsizliklerinden $t$ için hangi sınırı elde edersiniz?
:::

::: exercise exr:tuni-random-tests {level=2 compute=true}
Elemanları $0, 1, -1$ olan, her biri aynı olasılıkla seçilen 1000 rastgele $4 \times 4$ matris yapın. Her birini determinantlarla ve iki renkle test edin. Kaçı tümüyle unimodülerdir? İki test her zaman aynı sonucu verir mi? Daha büyük matrisler için ne olur?
:::

::: exercise exr:tuni-lean-incidence {level=3 lean=true}
Mathlib'de `Matrix.IsTotallyUnimodular` tanımı vardır. Bir yönlü çizgenin, başlangıçta $-1$ ve bitişte $1$ olan geliş matrisinin tümüyle unimodüler olduğunu Lean ile ispatlayın.
:::

## Konuşalım

- *Anlatın.* Bir arkadaşınız için vardiyaların tablosunu çizin ve bazı saatleri seçin. Arkadaşınız onları iki renkle, hiçbir vardiya 1'den büyük bir fark görmeyecek biçimde boyasın. Sonra aynısını bir üçgenle deneyin.
- Bir rakip tek tek saatler satar, bir sırt çantası da kullanmadığımız saatleri satar. Bu bölümün fiyatları, karar vermesi gereken bir insana ne söyler?
- En iyi çözümü kimse bilmediği hâlde onun için bir sınır ne zaman yararlıdır?
- Proje: Tanıdığınız bir dükkân, bir kütüphane ya da bir ekip için bir vardiya planı yapın. Hangi istekler matrisi tümüyle unimodüler tutar, hangi istek bunu bozar?
