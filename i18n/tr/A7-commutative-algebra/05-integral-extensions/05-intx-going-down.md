---
title: "Aşağı inme"
source: content/A7-commutative-algebra/05-integral-extensions/05-intx-going-down.md
source_hash: "de1d7d81"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yukarı çıkma bir $\mathfrak{q}$ asalından başladı ve $B/\mathfrak{q}$ bölüm halkası aracılığıyla daha büyük asallara gitti. Aşağı inme daha küçük asallara gider ve hiçbir bölüm halkası yardım etmez. Ayrıca daha çok varsayım ister: @exr:intx-going-down-fails, taban halkası tam kapalı olmadığı için aşağı inmenin geçersiz olduğu, tamlık bölgelerinin bir tam genişlemesini verir. Aşağıdaki ispat tam kapalı bir taban üzerinde işler. Bir elemanın kesirler cismi üzerindeki eşleniklerini, A5'in minimal polinomları aracılığıyla kullanır.

## Bir ideal üzerinde tam olma

Birinci adım @thm:intx-integral-criteria teoremini keskinleştirir. $\mathfrak{p}B$'nin bir elemanı tamdır ve denklemi, bütün alt katsayıları $\mathfrak{p}$ içinde olacak biçimde seçilebilir.

::: lemma lem:intx-ideal-integral (Genişletilmiş bir idealin elemanları)
$A \subseteq B$ bir tam genişleme, $I$, $A$'nın bir ideali ve $y \in IB$ olsun. O zaman bir $n \ge 1$ ve bazı $a_1, \dots, a_n \in I$ için
$$ y^n + a_1 y^{n-1} + \dots + a_n = 0 $$ {#eq:intx-ideal-equation}
olur.
:::

::: proof
$c_l \in I$ ve $b_l \in B$ olmak üzere $y = c_1 b_1 + \dots + c_m b_m$ yazın. @prop:intx-tower önermesinin 2. maddesi gereğince $M = A[b_1, \dots, b_m]$ sonlu bir $A$-modülüdür ve $yM \subseteq IM$ olur. @lem:intx-determinant-trick, $y$ ile çarpma için, $(y^n + a_1 y^{n-1} + \dots + a_n) M = 0$ olan $a_1, \dots, a_n \in I$ verir. $1 \in M$ olduğundan bu @eq:intx-ideal-equation eşitliğidir.
:::

::: lean lem:intx-ideal-integral
:::

::: lemma lem:intx-minpoly-ideal (Bir asal üzerinde minimal polinomlar)
$A$, kesirler cismi $K$ olan tam kapalı bir bölge, $\mathfrak{p}$, $A$'nın bir asalı ve $L$, $K$'yi içeren bir cisim olsun. $y \in L$, @eq:intx-ideal-equation eşitliğini bütün $a_i \in \mathfrak{p}$ ile sağlıyorsa $K$ üzerindeki minimal polinomu şudur:
$$ m_y = x^r + u_1 x^{r-1} + \dots + u_r \quad \text{öyle ki } u_1, \dots, u_r \in \mathfrak{p} . $$
:::

::: proof
@lem:intx-minpoly gereğince $m_y$, $A[x]$'in içindedir. $y_1, \dots, y_r$, onun $L$ üzerindeki bir parçalanma cismindeki kökleri, yani $y$'nin $K$ üzerindeki eşlenikleri olsun. $m_y$, @eq:intx-ideal-equation içindeki polinomu böldüğünden her $y_j$, @eq:intx-ideal-equation eşitliğini sağlar. @prop:intx-tower önermesinin 2. maddesi gereğince $C = A[y_1, \dots, y_r]$ sonlu bir $A$-modülüdür. Her $y_j^n = -(a_1 y_j^{n-1} + \dots + a_n)$, $\mathfrak{p}C$'nin içindedir, dolayısıyla $y_j$, $\mathfrak{p}C$'nin radikalinin içindedir. Her $u_i$, işaret farkıyla, $y_j$'lerin tam sayı katsayılı ve sabit terimi olmayan bir polinomudur. Demek ki $u_i$ de radikalin içindedir ve bir $t$ için $c = u_i^t \in \mathfrak{p}C$ olur. $A \subseteq C$ için @lem:intx-ideal-integral gereğince $e_j \in \mathfrak{p}$ olmak üzere $c^N = -(e_1 c^{N-1} + \dots + e_N)$ olur. $c \in A$ olduğundan sağ taraf $\mathfrak{p}$'nin içindedir. Demek ki $c^N \in \mathfrak{p}$ olur ve $\mathfrak{p}$ asal olduğundan $u_i \in \mathfrak{p}$ olur.
:::

::: lean lem:intx-minpoly-ideal
:::

## Teorem

::: theorem thm:intx-going-down (Aşağı inme)
$A \subseteq B$, $A$'sı tam kapalı olan, tamlık bölgelerinin bir tam genişlemesi olsun. $\mathfrak{p}' \subseteq \mathfrak{p}$, $A$'nın asalları ve $\mathfrak{q}$, $B$'nin $\mathfrak{p}$'nin üstündeki bir asalı olsun. O zaman $B$'nin, $\mathfrak{p}'$'nün üstünde bir $\mathfrak{q}' \subseteq \mathfrak{q}$ asalı vardır.
:::

::: proof
$K$ ve $L$, $A$ ve $B$'nin kesirler cisimleri olsun; dolayısıyla $K \subseteq L$ olur.
$$ U = \{ as : a \in A \setminus \mathfrak{p}', \ s \in B \setminus \mathfrak{q} \} $$
kümesi, $B$'nin $0$'ı içermeyen çarpımsal bir kümesidir.

Önce $\mathfrak{p}'B \cap U$'nun boş olduğunu gösteriyoruz. $a \notin \mathfrak{p}'$ ve $s \notin \mathfrak{q}$ olmak üzere $y = as \in \mathfrak{p}'B$ olduğunu varsayalım. @lem:intx-ideal-integral ve @lem:intx-minpoly-ideal gereğince bütün $u_i \in \mathfrak{p}'$ olmak üzere $m_y = x^r + u_1 x^{r-1} + \dots + u_r$ olur. Şimdi, $a \in K$ sıfırdan farklı olmak üzere $s = y/a$, dolayısıyla
$$ m_s(x) = a^{-r} m_y(ax) = x^r + v_1 x^{r-1} + \dots + v_r , \qquad v_i = u_i/a^i . $$
Bu monik polinom, $m_y$ indirgenemez olduğundan $K$ üzerinde indirgenemezdir, dolayısıyla $s$'nin minimal polinomudur. $s \in B$ elemanı $A$ üzerinde tamdır, dolayısıyla @lem:intx-minpoly gereğince $v_i \in A$ olur. O zaman $a^i v_i = u_i \in \mathfrak{p}'$ ve $a \notin \mathfrak{p}'$, $v_i \in \mathfrak{p}'$ verir. Demek ki $s^r = -(v_1 s^{r-1} + \dots + v_r)$, $\mathfrak{p}'B \subseteq \mathfrak{p}B \subseteq \mathfrak{q}$ içindedir ve $s \in \mathfrak{q}$ olur; bu bir çelişkidir.

Demek ki $U^{-1}(\mathfrak{p}'B)$, $U^{-1}B$'nin bir has idealidir ve bir $\mathfrak{n}$ maksimal idealinin içindedir. @thm:lclz-prime-correspondence gereğince $\mathfrak{n}$'nin $B$ içindeki $\mathfrak{q}'$ ters görüntüsü, $\mathfrak{p}'B$'yi içeren ve $U$ ile kesişmeyen bir asaldır. $\mathfrak{q}'$, $B \setminus \mathfrak{q}$ ile kesişmediğinden $\mathfrak{q}' \subseteq \mathfrak{q}$ elde ederiz. $A \setminus \mathfrak{p}'$ ile kesişmediğinden $\mathfrak{q}' \cap A \subseteq \mathfrak{p}'$ elde ederiz. Ayrıca $\mathfrak{p}' \subseteq \mathfrak{p}'B \cap A \subseteq \mathfrak{q}' \cap A$ olur. Demek ki $\mathfrak{q}' \cap A = \mathfrak{p}'$ olur.
:::

::: lean thm:intx-going-down
:::

Yukarı çıkmada olduğu gibi teorem bütün bir zinciri yükseltir, bu kez en üstten aşağıya doğru (@fig:intx-going-down). $\mathbb{Z}[x] \subseteq \mathbb{Z}[i][x]$ içinde $\mathbb{Z}[x]$ tabanı bir tek türlü çarpanlama bölgesidir, dolayısıyla @prop:intx-ufd-normal gereğince tam kapalıdır. $(x, 5)$'in üstündeki $(x, 2 + i)$'den başlayın ve $(5) \subset (x, 5)$ boyunca aşağı inin. $\mathbb{Z}[i][x]/(2 \pm i) \cong \mathbb{F}_5[x]$ olduğundan $(2 + i)$ de $(2 - i)$ de $(5)$'in üstünde bulunur. $2 - i$, $\mathbb{Z}[i]$ içinde $2 + i$'nin bir katı olmadığından yalnızca $(2 + i)$, $(x, 2 + i)$'nin içindedir. Demek ki teorem $\mathfrak{p}'$'nün üstündeki asallar arasından seçmek zorundadır ve ispat bunu $U$ kümesiyle yapar.

::: figure fig:intx-going-down {fig=a7-intx-going-down width=0.8}
$\mathbb{Z}[x] \subseteq \mathbb{Z}[i][x]$ içinde aşağı inme. $(0) \subset (5) \subset (x, 5)$ zinciri, en üstteki $(x, 2 + i)$ asalından aşağıya doğru yükseltilir. $(2 - i)$ asalı da $(5)$'in üstünde bulunur, ama $(x, 2 + i)$'nin içinde değildir, dolayısıyla üstü çizilmiştir.
:::

## Aşağı inme ne zaman geçersizdir

Tam kapalı bir taban olmadan, $B$'nin bir asalı $\mathfrak{p}$'nin üstünde durabilir ve altında $\mathfrak{p}'$'nün üstünde olan hiçbir asal bulunmayabilir. Standart örnek düzlemin iki doğrusunu yapıştırır. $B = k[x, y]$ olsun ve $A$, $f(0, y) = f(1, y)$ olan $f \in B$'lerin halkası olsun. O zaman $x$, $x^2 - x \in A$ olmak üzere $T^2 - T - (x^2 - x)$'in bir köküdür, dolayısıyla $B = A[x]$, $A$ üzerinde tamdır. Spektrumu, $x = 0$ doğrusu $x = 1$ doğrusuna yapıştırılmış düzlemdir (@fig:intx-counterexample). Orijin ve $(1, 0)$ noktası, $\operatorname{Spec} A$'nın bir tek noktası olur. $x + y = 1$ doğrusu $(1, 0)$'dan geçer ama orijinden geçmez. Yapıştırılmış noktanın üstünde yalnızca $(1, 0)$'da bir kolu vardır. Demek ki $(x - 1, y)$'den bu doğrunun asalına aşağı inme işler, $(x, y)$'den ise geçersizdir. @exr:intx-going-down-fails bunu ispatlar.

::: figure fig:intx-counterexample {fig=a7-intx-counterexample width=0.7}
$A$, $x = 0$ doğrusunu $x = 1$ doğrusuna yapıştırdığında, $A \subseteq k[x, y]$ için aşağı inme geçersizdir. $\mathfrak{q} = (x, y)$ orijini ve $(1, 0)$ noktası $A$'nın aynı asalının üstünde bulunur. $x + y = 1$ doğrusu $A$'nın daha küçük bir asalını verir. $k[x, y]$'nin bunun üstündeki biricik asalı $(x + y - 1)$'dir; onun doğrusu $(1, 0)$'dan geçer ve orijinden geçmez.
:::

$A$ taban halkası tam kapalı değildir: $x = (x^3 - x^2)/(x^2 - x)$ kesirler cisminin içindedir ve tamdır, ama $x \notin A$ olur.

$B$ halkası da bir tamlık bölgesi olmalıdır. $A = k[x]$ ve $B = k[x, y]/(xy, y^2 - y) \cong k[x] \times k$ olsun. $(x, y - 1)$ asalı $(x)$'in üstünde bulunur ve başka hiçbir asalı içermez, dolayısıyla $(0)$'ın üstündeki hiçbir asal onun altında değildir.

@fig:intx-map bu kısmın ve ondan önceki üç kısmın sonuçlarını toplar. Sonlu cebirler tamdır ve tam genişlemelerde üstte bulunma, yukarı çıkma ve karşılaştırılamazlık vardır. Aşağı inme daha fazlasını ister.

::: figure fig:intx-map {fig=a7-intx-map width=0.9}
Bölümün buraya kadarki sonuçları. Sonlu bir cebir tamdır ve sonlu üreteçli olan tam bir cebir sonludur. Tam genişlemelerde üstte bulunma, yukarı çıkma ve karşılaştırılamazlık vardır, dolayısıyla boyutu korurlar. Aşağı inme ayrıca tam kapalı bir taban ve üstte bir tamlık bölgesi ister.
:::

::: check chk:intx-going-down
1. $\mathbb{Z}[i][x]$'in $(5)$'in üstündeki asallarından $(x - 2, 2 - i)$'nin içinde olanları bulun.
2. İspatta $U$ neden $0$'ı içermez?
3. $\mathbb{Z} \subseteq \mathbb{Z}[\sqrt{-3}]$, @thm:intx-going-down kapsamında mıdır? Onun için aşağı inmeyi doğrudan kontrol edin.
:::
