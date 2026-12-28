---
title: Ağırlıklı kesişim
source: content/C7-combinatorial-optimization/08-matroids/08-mati-weighted.md
source_hash: "f139040f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Uçları, firmaları ve ağırlıkları şunlar olan dört köy ve beş bisiklet yolu alın:

| Ayrıt | a | b | c | d | e |
| --- | --- | --- | --- | --- | --- |
| Uçlar | 12 | 13 | 23 | 24 | 34 |
| Renk | 3 | 1 | 2 | 2 | 1 |
| Ağırlık $w$ | 1 | 6 | 2 | 1 | 2 |

Üç farklı renkli en ağır bir kapsayan ağaç arıyoruz. $\{a, b, d\}$ kümesi, ağırlığı 8 olan böyle bir ağaçtır. Daha ağırı var mıdır? En ağır ağacın ağırlığı 10, üç renkli en ağır kümenin ağırlığı 9'dur. Demek ki iki kural tek tek 8'i ispatlamaz. Ama her ağırlığı iki parçaya bölün:

| Ayrıt | a | b | c | d | e |
| --- | --- | --- | --- | --- | --- |
| $w_1$ | 1 | 1 | 1 | 0 | 0 |
| $w_2$ | 0 | 5 | 1 | 1 | 2 |

$a, b, c$ bir üçgen oluşturduğundan $w_1$ için hiçbir ağaç 2'den ağır değildir. $w_2$ için üç renkli hiçbir küme $0 + 5 + 1 = 6$'dan ağır değildir. Demek ki üç renkli bir ağacın ağırlığı en çok $2 + 6 = 8$'dir. Bu kısımda böyle bir bölmenin her zaman var olduğunu gösteriyoruz.

## Ortak bağımsız kümelerin politopu

$M_1$ ve $M_2$, $E$ üzerinde matroidler olsun. Bir ortak bağımsız kümenin geliş vektörü, matroid politoplarının iki sistemini birlikte çözer:
$$ x_e \ge 0 \ \ (e \in E), \qquad x(S) \le r_1(S), \quad x(S) \le r_2(S) \ \ (S \subseteq E) . $$ {#eq:mati-two-systems}
Genel politoplarda, tam sayılı iki politopun kesişiminin tam sayı noktası olmayan yeni köşeleri olabilir. Matroidler için bu olmaz.

::: theorem thm:mati-intersection-polytope (Edmonds: iki matroid politopunun kesişimi) {lean="none: Mathlib has no polytopes of matroids; checked by the Go tests"}
@eq:mati-two-systems sistemi tümüyle dual tam sayılıdır. Çözümleri, $M_1$ ve $M_2$'nin ortak bağımsız kümelerinin geliş vektörlerinin dışbükey örtüsünü oluşturur.
:::

Düşünce, bir dual çözümün yerine yalnızca iki küme zinciri kullanan bir dual çözüm koymaktır. O zaman matris tümüyle unimodülerdir. @fig:mati-chain böyle bir adımı gösterir.

::: figure fig:mati-chain {fig=c7-mati-chain width=0.95}
Tablonun çizgesi ve onun $r_1$ rankı için, $a, b, c, d, e$'nin yeni ağırlıkları 2, 2, 5, 3, 3 olmak üzere iki dual çözüm. (a) $S = \{a, b, c\}$ ve $T = \{c, d, e\}$ kümeleri kesişir ve hiçbiri öbürünü içermez. Çarpanları 2 ve 3'tür ve değer $2 \cdot 2 + 3 \cdot 2 = 10$'dur. (b) Çarpanları 2, 1, 2 olan $S \cap T \subset T \subset S \cup T$ zinciri her ayrıta aynı toplamı verir ve değer $2 \cdot 1 + 1 \cdot 2 + 2 \cdot 3 = 10$'dur.
:::

::: proof
$w$ her eleman için bir tam sayı ağırlık olsun. @eq:mati-two-systems üzerinde $\max wx$ programı olurludur ve sınırlıdır. Dualinin her $S$ kümesi için bir $y^1_S \ge 0$ sayısı ve bir $y^2_S \ge 0$ sayısı vardır. Dual $\sum_S y^1_S r_1(S) + \sum_S y^2_S r_2(S)$'yi en küçük yapar ve her $e$ için, $e \in S$ olan bütün $y^1_S$ ve $y^2_S$'lerin toplamı en az $w(e)$ olmalıdır.

*İki zincir.* $(y^1, y^2)$ bir optimal dual çözüm olsun. $w_1(e) = \sum_{S \ni e} y^1_S$ olsun. $y^1_S$ sayıları, $w_1$ ağırlıklarıyla $M_1$ matroidi için bir dual çözümdür. @thm:mati-polytope teoreminin ispatının gerçek sayı olan ağırlıklar için de işleyen 1. adımı, bu ağırlıklar için bir optimal $z$ dual çözümü verir. Bu çözüm yalnızca bir zincirin kümelerini kullanır ve $w_1 \ge 0$ olduğundan her $e$ için $\sum_{S \ni e} z_S = w_1(e)$'dir. Demek ki $y^1$'in yerine $z$ koyabiliriz: bütün koşullar hâlâ sağlanır ve değer büyümez. $y^2$ ile de aynısını yapın. $M_1$ için yalnızca bir $\mathcal{C}_1$ zincirinin, $M_2$ için yalnızca bir $\mathcal{C}_2$ zincirinin kümelerini kullanan bir optimal dual çözüm elde ederiz.

*Tam sayılar.* @eq:mati-two-systems eşitsizliklerinden yalnızca $\mathcal{C}_1$ ve $\mathcal{C}_2$'deki kümelerinkini, $x \ge 0$ ile birlikte tutun. Küçük programın dualinin optimal değeri aynıdır. Küçük programın matrisinin satırları, iki zincirin geliş vektörleridir. Bu bir ağ matrisidir (@ex:tuni-star-path), dolayısıyla tümüyle unimodülerdir (@thm:tuni-network). @cor:tuni-both-integer gereğince küçük dualin tam sayılı bir optimal çözümü vardır. Öbür kümeler için sıfırlarla bu, bütün dualin tam sayılı bir optimal çözümüdür. Demek ki sistem tümüyle dual tam sayılıdır.

*Politop.* Sağ taraflar tam sayıdır, dolayısıyla bütün köşeler tam sayı noktalarıdır (@thm:pldy-tdi). Çözümler $[0, 1]^E$'dedir ve bunların arasındaki tam sayı noktaları, $F$'si iki matroidde de bağımsız olan $\chi^F$ vektörleridir. Şimdi @cor:pldy-right-system sonucunu uygulayın.
:::

$w = (1, \dots, 1)$ için tam sayılı bir dual çözüm bir kez daha @thm:mati-intersection teoremini verir: $S$ olarak, $y^1_T > 0$ olan bütün $T$ kümelerinin birleşimini alın. İspat, iki zincirin birbiriyle uyuştuğunu kullandı. Üç zincir uyuşmaz.

::: example ex:mati-three-polytopes (Üç matroidin yeni bir köşesi vardır)
$E = \{a, b, c\}$ olsun ve üç bölüntü matroidi alın. Birincisi $a, b$'den en çok birine, ikincisi $b, c$'den en çok birine, üçüncüsü $a, c$'den en çok birine izin verir. Her ortak bağımsız kümenin en çok bir elemanı vardır. Ama $x = (\tfrac12, \tfrac12, \tfrac12)$ üç politopun bütün eşitsizliklerini sağlar ve $x(E) = \tfrac32$'dir. Demek ki üç politopun kesişimi, ortak bağımsız kümelerin örtüsü değildir.
:::

## Ağırlık bölme

Dual çözüm, ağırlıkların başlangıçta gördüğümüz bölünmesini içerir.

::: theorem thm:mati-weight-splitting (Frank: ağırlık bölme) {lean="none: not in Mathlib; checked by the Go tests"}
$M_1$ ve $M_2$, $E$ üzerinde ortak bir tabanı olan matroidler ve $w$ her eleman için gerçek sayı olan bir ağırlık olsun. $w_1 + w_2 = w$ olan bir $w_1$, $w_2$ ağırlık ikilisine bir **ağırlık bölme** (weight splitting) denir. Bir ortak $B$ tabanı, ancak ve ancak bir ağırlık bölme onu iki matroidde de en ağır bir taban yapıyorsa en ağır bir ortak tabandır: $M_1$'de $w_1$ için, $M_2$'de $w_2$ için. $w$'nin değerleri tam sayıysa $w_1$ ve $w_2$ de değerleri tam sayı olacak biçimde seçilebilir.
:::

::: proof
Bölme var olsun ve $B'$ bir ortak taban olsun. O zaman $w(B') = w_1(B') + w_2(B') \le w_1(B) + w_2(B) = w(B)$'dir.

Tersine, $B$ en ağır bir ortak taban olsun. $K = \sum_e \lvert w(e) \rvert$ olsun ve bütün ağırlıklara, bir tam sayıya yukarı yuvarlanmış $t = 2K + 1$ sayısını ekleyin. $w'$ yeni ağırlıklar ve $r$ bir tabanın büyüklüğü olsun. Bir ortak tabanın ağırlığı şimdi en az $rt - K$, daha küçük bir ortak bağımsız kümeninki ise en çok $(r - 1)t + K$'dir ve bu daha azdır. Demek ki $B$, $w'$ için en ağır bir ortak bağımsız kümedir. @thm:mati-intersection-polytope gereğince $\chi^B$, @eq:mati-two-systems üzerinde $\max w'x$ programının bir optimal çözümüdür. $(y^1, y^2)$ bir optimal dual çözüm olsun; $w$'nin değerleri tam sayıysa onunkiler de tam sayı olsun. Şöyle tanımlayın:
$$ w_1(e) = \sum_{S \ni e} y^1_S , \qquad w_2 = w' - w_1 . $$

*Birinci matroid.* $M_1$'in her $B'$ tabanı için $w_1(B') = \sum_S y^1_S \lvert B' \cap S \rvert \le \sum_S y^1_S \, r_1(S)$'dir. $B$ için eşitlik vardır, çünkü $y^1_S > 0$ olan her $S$ için $\lvert B \cap S \rvert = r_1(S)$'dir (@prop:pldy-slackness).

*İkinci matroid.* $u(e) = \sum_{S \ni e} y^2_S$ olsun. Aynı biçimde $M_2$'nin her $B'$ tabanı için $u(B') \le u(B)$'dir. Dual koşullar her $e$ için $w_2(e) \le u(e)$ olduğunu söyler ve @prop:pldy-slackness gereğince $e \in B$ için eşitlik vardır. Demek ki $w_2(B') \le u(B') \le u(B) = w_2(B)$'dir.

Sonunda her $w_1(e)$'den $t$ çıkarın. $M_1$'in her tabanı $rt$ yitirir, dolayısıyla $B$ yine en ağır bir tabandır ve şimdi $w_1 + w_2 = w$'dir.
:::

Teorem zor bir soruyu iki kolay soruya dönüştürür. $B$'nin $w_1$ için $M_1$'in en ağır bir tabanı olduğunu kontrol etmeye açgözlü algoritma yeter.

## Bir algoritma

Kısım 8.6'nın algoritması ağırlıklarla da çalışır. Değiştirme çizgesinin elemanlarına uzunluklar verin: $x \notin I$ için $-w(x)$ ve $y \in I$ için $w(y)$. O zaman bir başlangıçtan bir bitişe giden bir yolun uzunluğu $w(I) - w(I')$ olur. En küçük uzunlukta bir yol, bunların arasından da en az yaylı birini alın. $I$, $\lvert I \rvert$ elemanlı en ağır bir ortak bağımsız kümeyse $I'$, $\lvert I \rvert + 1$ elemanlı en ağır bir ortak bağımsız kümedir. Lawler 1975'te bu problem için algoritmalar verdi [@lawler1975], Frank da 1981'de ağırlıkları bölen bir algoritma verdi [@frank1981]. Yol gösterilen bir ispat @exr:mati-weighted-algorithm alıştırmasıdır.

Tablonun çizgesi için program, ağırlıkları 0, 6, 8, 8 olan $\emptyset$, $\{b\}$, $\{b, c\}$ ve $\{a, b, d\}$'yi bulur. Son adıma bakın: $c$ çıkar, $a$ ve $d$ girer. Farklı büyüklüklerin en ağır kümeleri iç içe değildir. Demek ki yalnızca eleman ekleyen hiçbir açgözlü kural bunların hepsini bulamaz.

::: check chk:mati-weighted
1. Tabloyla, $\{a, b, d\}$'nin çizgede $w_1$ için ve bölüntü matroidinde $w_2$ için en ağır bir taban olduğunu kontrol edin.
2. Tablonun $w_1$ ağırlıklarını hangi $S$ kümeleri için ve hangi $y^1_S$ ile elde edersiniz?
3. Tablonun üç renkli ağaç problemi için @eq:mati-two-systems sisteminin, geliş vektörü olmayan bir $x$ çözümünü bulun. $wx$ değeri 8'den büyük olabilir mi?
4. $M_1 = M_2$ olsun. Hangi ağırlık bölme her zaman işler?
:::
