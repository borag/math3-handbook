---
title: "Zayıf karıştırıcı olup karıştırıcı olmamak"
source: content/N16-ergodic-theory/04-mixing/07-wmx-chacon.md
source_hash: "6ad86b8e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Markov kaydırmaları ve simit dönüşümleri için zayıf karıştırma ile karıştırma aynıdır. Onları ayırmak için aralıklardan bir dönüşüm kurarız: bir deste kâğıtla yapacağınız gibi, bir kuleyi sütunlara kesin ve sütunları üst üste koyun.

::: definition def:wmx-cutting-stacking (Kesme ve istifleme)
Yüksekliği $h$ olan bir kule, uzunlukları aynı olan ayrık $L_0, \dots, L_{h-1}$ aralıklarının bir listesidir; bunlar kulenin katlarıdır ve her biri $[a, b)$ biçimindedir. Kulenin dönüşümü, $i < h - 1$ için $L_i$'yi bir ötelemeyle $L_{i+1}$'in üzerine taşır. En üst kat $L_{h-1}$ üzerinde tanımlı değildir.

**Kesme ve istifleme**nin (cutting and stacking) bir adımı bütün katları $c$ eşit parçaya keser; böylece kule $c$ sütuna ayrılır. Adım, bazı sütunların üstüne, ara kat denen, aynı uzunlukta yeni aralıklar ekleyebilir. Sonra sütunları soldan sağa istifler; her birini bir öncekinin üstüne koyar. Yeni kulenin dönüşümü eskisini genişletir.
:::

İlk kule olarak, yüksekliği $h_0 = 1$ olan $L_0 = [0, \frac23)$'ü alın. Her adımda üç sütuna kesin ve ortadaki sütunun üstüne bir ara kat koyun: $[\frac23, 1)$'in, uzunluğu uygun olan ve henüz kullanılmayan en soldaki aralığını (@fig:wmx-chacon-towers). Demek ki
$$ h_{n+1} = 3 h_n + 1 , \qquad h_n = \tfrac12 (3^{n+1} - 1) = 1, 4, 13, 40, 121, \dots , $$ {#eq:wmx-heights}
ve $n$ kulesinin katlarının uzunluğu $w_n = \frac23 \cdot 3^{-n}$'dir. $h_n w_n = 1 - 3^{-n-1}$ olduğundan $n$ kulesi $[0, 1 - 3^{-n-1})$ aralığını doldurur. Bütün kulelerin dönüşümlerinin ortak genişlemesi $T$'ye **Chacon dönüşümü** (Chacon's map) denir.

::: figure fig:wmx-chacon-towers {fig=n16-wmx-chacon-towers width=0.95}
Chacon dönüşümünün ilk üç kulesi. Gri katlar ara katlardır.
:::

$n$ kulesinin $i$ katı üç parçaya kesilir ve bunlar $n + 1$ kulesinin $i$, $h_n + i$ ve $2h_n + 1 + i$ katlarıdır. Demek ki $T^{h_n}$ her katın soldaki üçte birini ortadaki üçte birinin üzerine, $T^{h_n + 1}$ ortadaki üçte birini sağdaki üçte birinin üzerine taşır (@fig:wmx-chacon-return).

::: figure fig:wmx-chacon-return {fig=n16-wmx-chacon-return width=0.9}
$n = 1$ için, $n$ kulesinin bir $L$ katı $n + 1$ kulesinin içinde. Soldaki üçte bir $h_n = 4$ adımdan, ortadaki üçte bir $h_n + 1 = 5$ adımdan sonra $L$'ye geri gelir.
:::

::: lemma lem:wmx-full-level (Hemen hemen dolu katlar)
$m(A) > 0$ ve $0 < \varepsilon < 1$ olsun. Her büyük $n$ için $n$ kulesinin $m(A \cap L) > (1 - \varepsilon) \, m(L)$ olan bir $L$ katı vardır.
:::

::: proof
$\mathcal{F}_n$, atomları $n$ kulesinin katları ve geriye kalan $R_n = [1 - 3^{-n-1}, 1)$ olan sonlu σ-cebir olsun. $\mathcal{F}_n$'nin her atomu $\mathcal{F}_{n+1}$'in atomlarının bir birleşimidir. Atomların uzunlukları $0$'a yakınsar, dolayısıyla bu σ-cebirler birlikte Borel kümelerini üretir. @lem:indep-approximation gereğince $m(A \mathbin{\triangle} D_n) \to 0$ olan $D_n \in \mathcal{F}_n$ kümeleri vardır. $n$ kulesinin hiçbir katının bu özelliği taşımadığını varsayalım. O zaman $m(A \cap D_n) \le (1 - \varepsilon) m(D_n) + m(R_n)$ ve $m(A) \le m(A \setminus D_n) + (1 - \varepsilon) m(D_n) + m(R_n)$ olur. Bu, sonsuz çoklukta $n$ için olursa limitte $m(A) \le (1 - \varepsilon) m(A)$ elde edilir ve bu yanlıştır.
:::

::: theorem thm:wmx-chacon (Chacon)
Chacon dönüşümü $T$, $[0, 1)$'in $(0, 1)$ üzerine, $m$'yi koruyan birebir bir dönüşümüdür. Sistem ergodiktir ve zayıf karıştırıcıdır, ama karıştırıcı değildir.
:::

::: proof
*Dönüşüm.* $n + 1$ kulesinin en üst katı, $n$ kulesinin en üst katının sağdaki üçte biridir. Demek ki en üst katlar $[\frac23 - w_n, \frac23)$ aralıklarıdır ve hiçbir nokta hepsinde birden değildir. Kuleler $[0, 1)$'i doldurur, dolayısıyla $T$ her noktada tanımlıdır. Aynı biçimde en alt katlar $[0, w_n)$'dir, dolayısıyla $0$ dışındaki her nokta görüntüdedir. İki farklı nokta, bir kulenin en üst katının altındaki iki farklı yerindedir, dolayısıyla $T$ birebirdir. Sayılabilir çoklukta aralığın her biri üzerinde bir ötelemedir, dolayısıyla ölçülebilirdir ve $m(T^{-1}E) = m(E)$'dir.

*Ergodik.* $T^{-1}A = A$, $m(A) > 0$ ve $\varepsilon > 0$ olsun ve lemmadan bir $n$ kulesinin bir $L$ katını alın. $T$'nin bir kuvveti $L$'yi başka herhangi bir $L'$ katının üzerine bir ötelemeyle taşır ve $A \cap L$'yi $A \cap L'$ üzerine taşır. Demek ki bütün katlar için $m(A \cap L') > (1 - \varepsilon) m(L')$ ve $m(A) > (1 - \varepsilon)(1 - 3^{-n-1})$ olur. $n \to \infty$ ve $\varepsilon \to 0$ ile $m(A) = 1$ elde ederiz.

*Zayıf karıştırıcı.* $f \circ T = \lambda f$ olsun. @prop:wmx-eigenvalue-group gereğince $\lvert f \rvert = 1$ olduğunu varsayabiliriz. $\varepsilon > 0$ olsun. Çember, yarıçapı $\varepsilon$ olan sonlu sayıda diskle örtülür, dolayısıyla $A = \{ \lvert f - c \rvert < \varepsilon \}$'un ölçüsü pozitif olacak biçimde bir $c$ sayısı vardır. Yüksekliği $h = h_n$ olan bir $n$ kulesi ve onun $m(L \setminus A) < \frac13 m(L)$ olan bir $L$ katını alın. $L^1, L^2, L^3$, $L$'nin üçte birleri olsun. $L^1 \setminus A$ ile $T^{-h}(L^2 \setminus A)$ kümelerinin ölçüleri birlikte $\frac13 m(L) = m(L^1)$'den küçüktür. Demek ki $x \in A$ ve $T^h x \in A$ olan $x \in L^1$ noktalarının ölçüsü pozitif bir kümesi vardır. Bunların hemen hemen hepsi için $f(T^h x) = \lambda^h f(x)$'tir, dolayısıyla $\lvert \lambda^h - 1 \rvert = \lvert f(T^h x) - f(x) \rvert < 2 \varepsilon$ olur. $L^2$, $L^3$ ve $T^{h+1}$ ile aynı akıl yürütme $\lvert \lambda^{h+1} - 1 \rvert < 2 \varepsilon$ verir. Demek ki $\lvert \lambda - 1 \rvert = \lvert \lambda^{h+1} - \lambda^h \rvert < 4 \varepsilon$'dur. Bu her $\varepsilon > 0$ için geçerlidir, dolayısıyla $\lambda = 1$'dir. $T$ ergodik olduğundan $f$ sabittir. @thm:wmx-eigenfunctions gereğince $T$ zayıf karıştırıcıdır.

*Karıştırıcı değil.* $A$, $1$ kulesinin, $m(A) = \frac29$ olan bir katı olsun. $n \ge 1$ için $A$, $n$ kulesinin katlarının bir birleşimidir ve bunların her birinin soldaki üçte biri $h_n$ adımdan sonra aynı kata geri gelir. Demek ki her $n \ge 1$ için $m(A \cap T^{-h_n}A) \ge \frac13 m(A) = \frac{2}{27}$ olur. Ama $m(A)^2 = \frac{4}{81} < \frac{2}{27}$'dir.
:::

Farkı $1$ olan iki dönüş zamanı özdeğerleri dışlar ve pozitif bir oranla tek bir dönüş zamanı karıştırmayı dışlar.

::: example ex:wmx-chacon (Tepeler)
$B = [0, \frac23)$ birinci kule olsun. Onun $n$ kulesindeki noktaları, ara kat olmayan katlardır. Alttan başlayarak okuyun; $B$'deki bir kat için $0$, bir ara kat için $1$ yazın. Kelimeler $B_0 = 0$, $B_1 = 0010$ ve $B_{n+1} = B_n B_n 1 B_n$'dir.

$T^{h_n}$, $n$ kulesinin bir $L$ katına ne yapar? $L$'nin bir noktası $n$ kulesinin tepesinden bir kez geçer. Orada bir ara kata rastlamazsa $L$'ye döner. Rastlarsa $L$'nin altındaki yere gelir; bu, $n$ kulesinin bir katı ya da ara kattır. $p_n$, $L$'nin ara kata rastlamayan kısmının oranı olsun. Soldaki üçte birin ara katı yoktur, ortadaki üçte birin bir ara katı vardır ve sağdaki üçte bir $n + 1$ kulesinin tepesinden geçer. Demek ki her $n$ için $p_n = \frac13 + \frac13 p_{n+1}$ ve $p_n = \frac13 + \frac19 + \frac1{27} + \cdots = \frac12$ olur.

$B_n$ kelimesinde $3^n$ sıfır ve $\frac12 (3^n - 1)$ bir vardır. Kelime $0$ ile başlar ve biter ve hiçbir iki $1$ komşu değildir. Demek ki $00$ çifti onda $3^n - 1 - \frac12(3^n - 1) = \frac12 (3^n - 1)$ kez görünür. Şunu elde ederiz:
$$ m(B \cap T^{-h_n}B) = \tfrac12 w_n \Big( 3^n + \tfrac12 (3^n - 1) \Big) = \tfrac12 - \frac{1}{2 \cdot 3^{n+1}} . $$ {#eq:wmx-peaks}
$h_n = 1, 4, 13, 40$ için bu $0.3333$, $0.4444$, $0.4815$, $0.4938$'dir. Limit $\frac12$'dir, $m(B)^2 = \frac49$ değildir.
:::

::: check chk:wmx-chacon
1. $B_2$ kelimesini yazın ve sıfırlarını ve birlerini sayın.
2. İnşayı değiştirin: hiç ara kat koymayın. Hangi $\lambda$ sayıları yeni dönüşümün özdeğerleridir?
3. Zayıf karıştırmanın ispatı ara katı nerede kullanır?
:::
