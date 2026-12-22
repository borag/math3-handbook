---
title: Cisim değişimi
source: content/A2-advanced-linear-algebra/01-vector-spaces/07-fld-change-of-field.md
source_hash: "e4dc4b4e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{C}$ üzerindeki bir uzay aynı zamanda $\mathbb{R}$ üzerinde de bir uzaydır: gerçek olmayan karmaşık skalerleri kullanmayı bırakırız. Bu kısım, cisim küçüldüğünde tabanlara ve boyuta ne olduğuna bakar. Cevap bir çarpım formülüdür, kule yasasıdır ve sonlu cisimler için hızlı bir sonucu vardır.

## Skalerlerin kısıtlanması

::: definition def:fld-restriction-of-scalars (Skalerlerin kısıtlanması)
$F$, $K$'nin bir alt cismi olsun ve $V$, $K$ üzerinde bir uzay olsun. Aynı $V$ kümesi, aynı toplamayla ve $cv$ katlarının yalnızca $c$ değeri $F$'de olduğunda alınmasıyla, $F$ üzerinde bir uzaydır. $K$-uzayından bu $F$-uzayına geçmeye **skalerlerin kısıtlanması** (restriction of scalars) denir.
:::

::: lean def:fld-restriction-of-scalars
:::

$F$ içindeki skalerler için uzay kuralları, $K$ içindeki skalerler için olan kuralların içindedir, bu yüzden ispat gerekmez. $K$ üzerindeki bir alt uzay, $F$ üzerinde de bir alt uzaydır ve $K$-doğrusal bir dönüşüm $F$-doğrusaldır. Karşıtı geçerli değildir: daha çok $F$-alt uzayı ve daha çok $F$-doğrusal dönüşüm vardır.

::: example ex:fld-c-over-r (Karmaşık sayılar bir gerçek düzlem olarak)
$\mathbb{C}$'nin skalerlerini $\mathbb{C}$'den $\mathbb{R}$'ye kısıtlayın. $1$ ve $i$ sayıları $\mathbb{R}$ üzerinde bir taban oluşturur: her $z$, $a$, $b$ gerçek olmak üzere tek bir biçimde $a \cdot 1 + b \cdot i$ olarak yazılır. Yani $\mathbb{R}$ üzerinde $\mathbb{C}$, $\mathbb{R}^2$ düzlemidir ve $z = 3 + 2i$ sayısının koordinatları, @fig:fld-c-over-r içindeki (a) resminde olduğu gibi, $(3, 2)$'dir.

$w = 1 + i$ ile çarpma $\mathbb{C}$-doğrusaldır, dolayısıyla $\mathbb{R}$-doğrusaldır. $1$'i $1 + i$'ye, $i$'yi $i - 1$'e gönderir, bu yüzden $1$, $i$ tabanında matrisi
$$ M = \begin{bmatrix} 1 & -1 \\ 1 & 1 \end{bmatrix} = \sqrt{2} \begin{bmatrix} \cos 45^\circ & -\sin 45^\circ \\ \sin 45^\circ & \cos 45^\circ \end{bmatrix} , $$
yani $45^\circ$'lik bir dönmenin $\sqrt{2}$ katıdır. Genel olarak $a + bi$ ile çarpmanın matrisi $\begin{bmatrix} a & -b \\ b & a \end{bmatrix}$'dir. Karmaşık eşlenik alma $z \mapsto \bar z$, matrisi $\begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}$ olan $\mathbb{R}$-doğrusal bir dönüşümdür, ama $\overline{iz} = -i\bar z$ olduğu için $\mathbb{C}$-doğrusal değildir. Düzlemin $\mathbb{R}$-doğrusal dönüşümlerinden $\mathbb{C}$-doğrusal olanlar tam olarak çarpmalardır ve matrisleri yukarıdaki biçimdedir.
:::

::: figure fig:fld-c-over-r {fig=a2-fld-c-over-r width=0.95}
$\mathbb{R}$ üzerinde bir uzay olarak karmaşık sayılar. (a) $1$, $i$ tabanı ve koordinatları $(3, 2)$ olan $z = 3 \cdot 1 + 2 \cdot i$. (b) $1 + i$ ile çarpma $\mathbb{R}$-doğrusaldır. Köşeleri $0$, $1$, $1 + i$, $i$ olan kesikli birim kareyi, köşeleri $0$, $1 + i$, $2i$, $-1 + i$ olan kareye gönderir: $45^\circ$ dönme ve $\sqrt{2}$ katına uzatma.
:::

Aynısı $\mathbb{C}^n$ için de işler. $e_1, \dots, e_n$, $\mathbb{C}$ üzerinde bir taban ise $e_1, ie_1, \dots, e_n, ie_n$, $\mathbb{R}$ üzerinde bir tabandır ve $\mathbb{R}$ üzerinde $\mathbb{C}^n$, $\mathbb{R}^{2n}$'nin bir kopyasıdır. Karmaşık bir $n \times n$ matris, yukarıdaki biçimde $2 \times 2$ bloklardan oluşan gerçek bir $2n \times 2n$ matrise dönüşür. Bölüm 8, gerçek ve karmaşık iç çarpımları karşılaştırırken bunu kullanır.

## Kule yasası

::: definition def:fld-extension-degree (Cisim genişlemesinin derecesi)
$F$, $K$'nin bir alt cismi olsun. $[K : F] = \dim_F K$ sayısına, yani $K$'nin $F$ üzerinde bir uzay olarak boyutuna, **genişlemenin derecesi** (degree of the extension) denir. Derecesi sonlu olan genişlemeye sonlu genişleme denir.
:::

::: lean def:fld-extension-degree
:::

Böylece $[\mathbb{C} : \mathbb{R}] = 2$, $[\mathbb{Q}(\sqrt{2}) : \mathbb{Q}] = 2$ ve @prop:fld-r-over-q gereğince $[\mathbb{R} : \mathbb{Q}]$ sonsuzdur. “Kule” sözcüğünün nedeni sıradaki teoremdir.

::: theorem thm:fld-tower (Kule yasası)
$F$, $K$'nin bir alt cismi olsun ve $V$, $K$ üzerinde bir uzay olsun. $(a_i)_{i \in I}$, $K$'nin $F$ üzerinde bir tabanı ve $(v_j)_{j \in J}$, $V$'nin $K$ üzerinde bir tabanı ise $(a_iv_j)_{(i, j) \in I \times J}$ çarpımları $V$'nin $F$ üzerinde bir tabanını oluşturur. Sonlu boyutta,
$$ \dim_F V = [K : F] \cdot \dim_K V . $$ {#eq:fld-tower}
:::

::: proof
Çarpımlar uzayı gerer. Her $v$, $c_j$ katsayıları $K$ içinde olmak üzere $\sum_j c_jv_j$ biçimindedir ve her $c_j$, $d_{ij}$ katsayıları $F$ içinde olmak üzere $\sum_i d_{ij}a_i$ biçimindedir, dolayısıyla $v = \sum_{i, j} d_{ij}(a_iv_j)$ olur. Bu, katsayıları $F$ içinde olan sonlu destekli bir bileşimdir.

Çarpımlar bağımsızdır. $d_{ij}$ katsayıları $F$ içinde ve sonlu destekli olmak üzere $\sum_{i, j} d_{ij}a_iv_j = 0$ olsun. Terimleri $j$'ye göre gruplayın: $\sum_j \left(\sum_i d_{ij}a_i\right) v_j = 0$. İç toplamlar $K$'nin elemanlarıdır ve $v_j$'ler $K$ üzerinde bağımsızdır, bu yüzden her $j$ için $\sum_i d_{ij}a_i = 0$ olur. $a_i$'ler $F$ üzerinde bağımsızdır, bu yüzden her $d_{ij} = 0$ olur. $|I \times J| = |I| \cdot |J|$ sayımı @eq:fld-tower eşitliğini verir.
:::

::: lean thm:fld-tower
:::

$V$ yerine $K$'yi içeren bir $L$ cismi alın. O zaman kule yasası $[L : F] = [L : K] \cdot [K : F]$ olarak okunur.

::: example ex:fld-tower-sqrt2-sqrt3 (Dördüncü dereceden bir kule)
$K = \mathbb{Q}(\sqrt{2})$ olsun ve $L$, $u$, $v$ elemanları $K$ içinde olmak üzere $u + v\sqrt{3}$ biçimindeki sayıların kümesi olsun. @ex:fld-q-sqrt2 örneğindeki gibi, $\sqrt{3}$ sayısı $K$ içinde değilse $L$ bir cisimdir. Gerçekten, rasyonel $a$, $b$ ile $(a + b\sqrt{2})^2 = 3$ eşitliği $a^2 + 2b^2 = 3$ ve $2ab = 0$ verir. $b = 0$ ise $a^2 = 3$ olur. $a = 0$ ise $2b^2 = 3$ olur ve $(2b)^2 = 6$ elde edilir. $\sqrt{3}$ ve $\sqrt{6}$ irrasyonel olduğundan ikisi de olanaksızdır. Böylece $1$, $\sqrt{3}$ tabanıyla $[L : K] = 2$ olur ve kule yasası $[L : \mathbb{Q}] = 2 \cdot 2 = 4$ verir. Taban, @fig:fld-tower içindeki resimde gösterilen $1$, $\sqrt{2}$, $\sqrt{3}$, $\sqrt{6}$ çarpımlarıdır.
:::

::: figure fig:fld-tower {fig=a2-fld-tower width=0.95}
Bir cisim kulesi. (a) Her basamakta derecesi 2 olan ve bütün kule için derecesi $2 \cdot 2 = 4$ olan $\mathbb{Q} \subset \mathbb{Q}(\sqrt{2}) \subset \mathbb{Q}(\sqrt{2}, \sqrt{3})$. (b) $\mathbb{Q}(\sqrt{2}, \sqrt{3})$'ün $\mathbb{Q}$ üzerindeki tabanı: alt basamağın $1$ ya da $\sqrt{2}$ taban vektörlerinden biriyle üst basamağın $1$ ya da $\sqrt{3}$ taban vektörlerinden birinin her çarpımı.
:::

Kule yasası neyin olanaksız olduğunu da gösterir. Cetvel ve pergelle yapılan bir inşa, sayıları karekökler yoluyla kurar. Bu yüzden inşa ettiği her sayı, 2. dereceden basamaklardan oluşan bir kulede, yani $\mathbb{Q}$ üzerindeki derecesi 2'nin bir kuvveti olan bir cisimde yer alır. $\sqrt[3]{2}$ sayısı $\mathbb{Q}$ üzerinde 3. dereceden bir cisimde yer alır ve 3, 2'nin bir kuvvetini bölmez. Bu, hiçbir cetvel ve pergel inşasıyla küpün iki katına çıkarılamayacağının klasik ispatıdır. Ayrıntılar cisim teorisine aittir ve A5 Galois Teorisi'nde yer alır.

## Sonlu bir cismin büyüklüğü

::: proposition prop:fld-finite-field-size (Sonlu bir cismin büyüklüğü)
Sonlu bir $F$ cisminin $p^n$ elemanı vardır. Burada $p = \operatorname{char} F$ bir asal sayıdır ve $n = [F : \mathbb{F}_p]$'dir.
:::

::: proof
Karakteristik 0 olsaydı $m = 1, 2, 3, \dots$ için $m \cdot 1$ katlarının hepsi farklı olurdu ve $F$ sonsuz olurdu. Dolayısıyla @prop:fld-char-prime gereğince karakteristik bir $p$ asalıdır ve $F$'nin asal cismi $\mathbb{F}_p$'nin bir kopyasıdır (@def:fld-prime-field). $F$'nin skalerlerini $\mathbb{F}_p$'nin bu kopyasına kısıtlayın. O zaman $F$, $\mathbb{F}_p$ üzerinde bir uzaydır. Sonlu olduğu için sonlu bir $a_1, \dots, a_n$ tabanı vardır ve elemanları, $c_i$ değerleri $\mathbb{F}_p$'de olmak üzere $c_1a_1 + \dots + c_na_n$ bileşimleridir; her biri bir kez elde edilir. Böyle $p^n$ bileşim vardır.
:::

::: lean prop:fld-finite-field-size
:::

Yani hiçbir cismin 6 ya da 10 elemanı yoktur. 4 elemanlı bir cisim vardır ama bu $\mathbb{Z}/4\mathbb{Z}$ değildir. @exr:fld-four-elements alıştırmasında bu cisim, $a^2 = a + 1$ olmak üzere $\{0, 1, a, a + 1\}$ kümesi olarak kurulur. Gerçekte her $p$ asalı ve her $n \ge 1$ için $p^n$ elemanlı bir cisim vardır ve izomorfizma farkıyla tektir. İspat için polinomlar gerekir; ispat A4 Halkalar'da ve [@lidl1997, Bölüm 2] içinde verilir. Böyle bir $\mathbb{F}_q$ cismi üzerinde @prop:fld-count-subspaces içindeki sayım, ispatı yalnızca $q$ eleman sayısını kullandığı için, aynen geçerlidir.

::: check chk:fld-change-of-field
1. $\mathbb{C}^2$'nin $\mathbb{R}$ üzerinde bir tabanını ve $(1 + i, 2)$ vektörünün bu tabandaki koordinatlarını bulun.
2. $z \mapsto (2 - 3i)z$ dönüşümünün $\mathbb{R}^2$ dönüşümü olarak matrisi nedir?
3. 8 elemanlı bir cisim 4 elemanlı bir alt cisim içerebilir mi? Kule yasasını kullanın.
:::
