---
title: "Çözümler"
source: content/A7-commutative-algebra/13-groebner-bases/solutions.md
source_hash: "7f638779"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:grob-opening
1. $(x + 1)(y^2 - 1) = xy^2 + y^2 - x - 1$ ve $x(xy - 1) = x^2y - x$'tir. Bunların ve $2x + 1$'in toplamı $x^2y + xy^2 + y^2$'dir.
2. $xy(x - y)$'yi çıkarın; geriye $2xy^2 + y^2$ kalır. $2y^2(x - y)$'yi çıkarın; geriye $2y^3 + y^2$ kalır. $2y(y^2 - 1)$'i, sonra $1 \cdot (y^2 - 1)$'i çıkarın; geriye $2y + 1$ kalır.
3. Hayır. İki üreteç de $(1, 1)$'de $0$'dır, dolayısıyla idealin her elemanı orada $0$'dır, ama $2x + 1$ orada $3$'tür.
:::

::: answer chk:grob-orders
1. Lex: $x^3, xyz, xz^2, y^4, y^2z$. Grlex: $y^4, x^3, xyz, xz^2, y^2z$. Grevlex: $y^4, x^3, xyz, y^2z, xz^2$.
2. Lex: $7x^3$. Grlex: $3x^2z^2$. Grevlex: $-5xy^3$.
3. $1$ en büyük tek terimli olduğundan 2. özellik geçersizdir. 1. özellik geçerlidir. Sıralama bir iyi sıralama değildir, çünkü $1 > x > x^2 > \cdots$'dir.
:::

::: answer chk:grob-division
1. Sonuç @eq:grob-division-run içindekiyle aynıdır. $x^3$ terimi $xy$'ye bölünmez, dolayısıyla ilk adım $x^2 - y$'yi kullanır. Sonraki adım $xy - 1$'i $3$ çarpanıyla kullanır ve $y$ ile $3$ kalana taşınır.
2. Önce $x - y$ ile: $x^2 \to xy \to y^2$, dolayısıyla kalan $y^2$'dir. Önce $x - z$ ile: $x^2 \to xz \to z^2$, dolayısıyla kalan $z^2$'dir.
3. $s = 0$ için bölen yoktur ve $r = f$'dir. $f_i$ sıfırdan farklı bir sabit ise $\mathrm{LM}(f_i) = 1$ her tek terimliyi böler, dolayısıyla $r = 0$ olur.
:::

::: answer chk:grob-bases
1. Hayır. İdeal $(x - z) - (x - y) = y - z$'yi içerir ve bunun $y$ baş tek terimlisi $x$'in bir katı değildir.
2. Evet. $I$'nın sıfırdan farklı elemanlarının sonlu bir kümesidir. Baş tek terimlileri $\operatorname{in}(I)$ içindedir ve $G$'ninkiler onu zaten üretir.
3. Evet. Bölme $x^3y^2$'yi $y^4$'e, sonra $y^2$'ye çevirir. Demek ki $x^3y^2 - y^2$'nin kalanı $0$'dır.
:::

::: answer chk:grob-buchberger
1. $L = x^2y^2$ ve $S(f, g) = \frac{y}{2} f - \frac{x}{3} g = -\frac{x}{3} - \frac{yz}{2}$'dir.
2. $(2, 4)$ için: $S = z(x^3 - z) - x^2(xz - y^2) = x^2y^2 - z^2$'dir. $y^3 - z^2$'yi elde etmek için $y^2(x^2 - y)$'yi çıkarın; $g_1, \dots, g_4$'ün hiçbir baş tek terimlisi $y^3$'ü ya da $z^2$'yi bölmez. $(3, 4)$ için: $S = z(xy - z) - y(xz - y^2) = y^3 - z^2 = g_5$'tir, dolayısıyla kalan $0$'dır.
3. $S = (x + 2y) - (x + y) = y$'dir ve indirgenmiş taban $\{x, y\}$'dir. Derecesi $1$ olan polinomlar için, $\mathrm{LM}(f) = \mathrm{LM}(g)$ olan bir S-polinomu bir satır işlemidir ve indirgenmiş taban indirgenmiş satır eşelon biçimidir.
:::

::: answer chk:grob-elimination
1. @sec:grob-opening kısmının sezdirdiği ve @exr:grob-reduced-example alıştırmasının ispatladığı gibi, lex'teki indirgenmiş taban $\{x - y, y^2 - 1\}$'dir. Demek ki $I_1 = (y^2 - 1)$ olur. Sıfırlar $(1, 1)$ ve $(-1, -1)$'dir; bunlar karakteristik $2$ iken eşittir.
2. Elle, $t = x - 1$ ve $y = (x - 1)^2$'dir. $t > x > y$ ile lex'te $(x - t - 1, y - t^2)$'nin indirgenmiş tabanı $\{t - x + 1,\ x^2 - 2x - y + 1\}$'dir. Demek ki yok etme ideali $x^2 - 2x - y + 1$ ile üretilir.
3. $\{x^2 - y\}$ lex'te bir Gröbner tabanıdır, dolayısıyla $I_1 = (0)$'dır ve sıfır kümesi eksenin tamamıdır. $y = x^2$ olduğundan izdüşüm $y \ge 0$ olan noktalardan oluşur.
:::

::: answer chk:grob-hilbert
1. Standart tek terimliler $1$ ve $y$'dir, dolayısıyla boyut $2$'dir.
2. Derecesi $e$ olan $m = \mathrm{LM}(f)$ ile $\operatorname{in}((f)) = (m)$'dir. $d$ derecesinde $d + 1$ tek terimli vardır ve $d \ge e$ ise bunların $d - e + 1$ tanesi $m$'nin katıdır. Demek ki $d < e$ için $H_{P/(f)}(d) = d + 1$, $d \ge e$ için $H_{P/(f)}(d) = e$ olur.
3. $S(f, g) = w(xz - y^2) - z(xw - yz) = yz^2 - y^2w = -y(yw - z^2)$'dir. Lex'te $y^2w > yz^2$'dir. Demek ki bu, $f$, $g$ ve $yw - z^2$ ile bir standart gösterimdir.
:::

::: answer chk:grob-decide
1. Evet. $k[t, x, y]$ içinde $(x^2, y^3, 1 - t(x + y))$'nin indirgenmiş tabanı $\{1\}$'dir. Elle, $(x + y)^4$'ün her $x^iy^{4 - i}$ teriminde $i \ge 2$ ya da $4 - i \ge 3$'tür, dolayısıyla $(x + y)^4 \in (x^2, y^3)$ olur.
2. $x^2 + 1 > 0$ olduğundan $\mathbb{R}^2$ içinde yoktur. Ama taban $\{1\}$ değildir, çünkü $\mathbb{C}^2$ içinde ortak sıfırlar, yani $x = \pm i$, $y = \pm 1$ vardır. Lex'teki indirgenmiş taban $\{x^2 + 1, y^2 - 1\}$'dir.
3. $U = (tx, (1 - t)y)$ olsun. $tx$ ve $ty - y$'nin S-polinomu $y \cdot tx - x(ty - y) = xy$'dir. $t > x > y$ ile lex'te indirgenmiş taban $\{tx, ty - y, xy\}$'dir, dolayısıyla $(x) \cap (y) = (xy)$ olur.
:::

## Alıştırmalar

::: solution exr:grob-order-quadrics
Lex ve grlex: $x^2, xy, xz, y^2, yz, z^2$. Dereceler eşittir, dolayısıyla grlex lex'i kullanır ve iki liste eşittir. Grevlex: $x^2, xy, y^2, xz, yz, z^2$. Burada önce $z$'nin kuvveti karşılaştırılır ve küçük olan kazanır. Demek ki $xz$ ve $y^2$ yer değiştirir.
:::

::: solution exr:grob-two-remainders
Önce $xy - 1$ kullanıldığında geriye kalan polinom şunlardan geçer:
$$ x^2y + xy^2 + y^2 \ \to\ xy^2 + y^2 + x \ \to\ y^2 + x + y \ \to\ x + y + 1 . $$
Katlar $x(xy - 1)$, $y(xy - 1)$ ve $y^2 - 1$'dir; sonra hiçbir şey bölünemez. Önce $y^2 - 1$ kullanıldığında $x^2y$ yine yalnızca $xy$'nin bir katıdır ve
$$ x^2y + xy^2 + y^2 \ \to\ xy^2 + y^2 + x \ \to\ y^2 + 2x \ \to\ 2x + 1 , $$
elde edilir; katlar $x(xy - 1)$, $x(y^2 - 1)$ ve $y^2 - 1$'dir.

$x^2y^2$ için, önce $xy - 1$ kullanılırsa $x^2y^2 \to xy \to 1$ elde ederiz. Önce $y^2 - 1$ kullanılırsa $x^2y^2 \to x^2$ elde ederiz ve kalan $x^2$'dir. İki kalanın da $x^2y^2$'den farkı idealin bir elemanıdır. Demek ki $x^2 - 1 \in (xy - 1, y^2 - 1)$ olur.
:::

::: solution exr:grob-leading
$x > y > z$ ile lex'te ve grlex'te baş terimler $-x^2$ ve $-x^3$'tür ve bunlar $(x^2)$'yi üretir. $\operatorname{in}(I)$'yı üretmezler. Çünkü $x(y - x^2) - (z - x^3) = xy - z$, $I$'nın içindedir ve iki sıralamada da baş tek terimlisi, $(x^2)$ içinde olmayan $xy$'dir.

$z > y > x$ ile lex'te baş terimler $y$ ve $z$'dir ve $\operatorname{in}(I)$'yı üretirler. Aksi hâlde sıfırdan farklı bir $f \in I$'nın, $y$ ve $z$ içermeyen bir baş tek terimlisi olurdu. Bu, $x$'in bir kuvvetidir, dolayısıyla daha küçük bütün tek terimliler $x$'in kuvvetleridir ve $f \in k[x]$ olur. $y = x^2$ ve $z = x^3$ yerine koyun. $I$'nın her elemanı $0$ olur, ama $f$ değişmez. Demek ki $f = 0$ olur; bu bir çelişkidir.
:::

::: solution exr:grob-well-ordered
1. Bir $m$ tek terimlisi için $1 > m$ ise $m^i$ ile çarpma her $i \ge 0$ için $m^i > m^{i + 1}$ verir. Demek ki $1 > m > m^2 > \cdots$ olur ve $m$'nin kuvvetlerinin kümesinin en küçük elemanı yoktur. Bu, bir yönü ispatlar. Öbür yön @prop:grob-well-ordered önermesidir. İkinci bir ispat şöyledir. $m_1 > m_2 > \cdots$'nin sonsuz bir dizi olduğunu varsayın. $(m_1, \dots, m_i)$ idealleri artan bir zincir oluşturur, dolayısıyla bir $i$ için $m_{i + 1}$ tek terimlisi $(m_1, \dots, m_i)$ içindedir. Demek ki $j \le i$ olan bir $m_j$'nin katıdır ve $m_{i + 1} \ge m_j$ olur; bu bir çelişkidir. En küçük elemanı olmayan, boş olmayan bir küme böyle bir dizi içerirdi.
2. $a + b\sqrt{2} = c + d\sqrt{2}$ ise $(b - d)\sqrt{2}$ bir tam sayıdır, dolayısıyla $b = d$ ve $a = c$ olur. Demek ki, gerçek sayıların sırası tam olduğundan, bu sıralama tamdır. $x^uy^v$ ile çarpma iki sayıya da $u + v\sqrt{2}$ ekler; bu, 1. özelliği verir. $a + b\sqrt{2} \ge 0$ olduğundan 2. özellik geçerlidir. $1 < \sqrt{2} < 2$ olduğundan $x < y < x^2$ olur.
:::

::: solution exr:grob-unique-remainder
1. Kalanı $r$ olan $f \in P$ için $f = (f - r) + r \in I + W$'dir. $I \cap W$'nin bir elemanı, @prop:grob-macaulay önermesinin 1. maddesi gereğince $0$'dır. Demek ki $P = I \oplus W$ olur, kalan $W$'deki bileşendir ve bir izdüşüm doğrusaldır. $r$ ve $r'$, $f$ ve $g$'nin kalanları olsun. O zaman $fg - rr' = f(g - r') + r'(f - r)$, $I$'nın içindedir. @cor:grob-membership gereğince $fg$ ve $rr'$'nün kalanı aynıdır.
2. $f \in I$ sıfırdan farklı olsun. $g \in G$ olmak üzere hiçbir $\mathrm{LM}(g)$, $\mathrm{LM}(f)$'yi bölmüyorsa bölmenin ilk adımı, $G$'nin her sırası için, $\mathrm{LT}(f)$'yi kalana taşır. Sonraki bütün terimler daha küçüktür, dolayısıyla orada kalır ve kalan $0$ değildir. Bu, varsayımla çelişir. Demek ki $\mathrm{LM}(f)$ bir $\mathrm{LM}(g)$'nin katıdır ve $G$'nin baş tek terimlileri $\operatorname{in}(I)$'yı üretir.
:::

::: solution exr:grob-s-pair
En küçük ortak kat $xy^2$'dir ve $S = y(xy - 1) - x(y^2 - 1) = x - y$'dir. $x$ de $y$ de $xy$'ye ya da $y^2$'ye bölünmez, dolayısıyla kalan $x - y \ne 0$'dır. @thm:grob-criterion gereğince küme bir Gröbner tabanı değildir. Doğrudan, $x - y$ idealin içindedir ve $x$ baş tek terimlisi $(xy, y^2)$ içinde değildir.

$xy - a$ ve $y^2 - b$ için $S = -ay + bx$ elde ederiz ve bu kendi kalanıdır. Ancak ve ancak $a = b = 0$ ise $0$'dır. Demek ki yalnızca $\{xy, y^2\}$ bir Gröbner tabanıdır.
:::

::: solution exr:grob-reduced-example
Önceki alıştırma gereğince $x - y \in I$'dır. Ayrıca $xy - 1 = y(x - y) + (y^2 - 1)$'dir, dolayısıyla $I = (x - y, y^2 - 1)$ olur. Bu ikisinin S-polinomu şudur:
$$ y^2(x - y) - x(y^2 - 1) = x - y^3 = (x - y) - y(y^2 - 1) , $$
lex'te $x > y^3$ olduğundan bu bir standart gösterimdir. Demek ki bunlar bir Gröbner tabanı oluşturur. İki baş katsayı da $1$'dir. $x - y$'nin hiçbir terimi $y^2$'nin, $y^2 - 1$'in hiçbir terimi $x$'in katı değildir. Demek ki taban indirgenmiştir.

Standart tek terimliler $1$ ve $y$'dir, dolayısıyla boyut $2$'dir. $x$ yerine $y$, $y^2$ yerine $1$ koyun. O zaman $x^2y + xy^2 + y^2 \to 2y^3 + y^2 \to 2y + 1$ olur ve $x + y + 1$ ile $2x + 1$ de $2y + 1$ verir. Açılıştaki iki kalan farklıdır, ama $I$ modülünde aynı elemandır.
:::

::: solution exr:grob-node
Baş katsayıları $1$ olmak üzere üreteçler $g_1 = t^2 - x - 1$ ve $t^3 - t - y$'dir. $t^3 - t - y - t^3 + tx + t = tx - y$ olduğundan, $tx - y$'yi elde etmek için ikincisinden $t g_1$'i çıkarın. Demek ki $g_2 = tx - y$ olmak üzere $I = (g_1, g_2)$'dir. O zaman
$$ S(g_1, g_2) = x(t^2 - x - 1) - t(tx - y) = ty - x^2 - x , $$
olur; bu yenidir, ona $g_3$ diyelim. Sonra
$$ S(g_2, g_3) = y(tx - y) - x(ty - x^2 - x) = x^3 + x^2 - y^2 , $$
olur; bu yenidir, ona $g_4$ diyelim. Öteki çiftlerin standart gösterimleri vardır:

- $S(g_1, g_3) = y g_1 - t g_3 = tx^2 + tx - xy - y = (x + 1) g_2$;
- $S(g_1, g_4) = x^3 g_1 - t^2 g_4 = (y^2 - x^2) g_1 - (x + 1) g_4$; baş tek terimli $t^2x^2$'dir;
- $S(g_2, g_4) = x^2 g_2 - t g_4 = -tx^2 + ty^2 - x^2y = -x g_2 + y g_3$;
- $S(g_3, g_4) = x^3 g_3 - ty g_4 = (y^2 - x^2) g_3 - (x^2 + x) g_4$.

Demek ki indirgenmiş taban $\{t^2 - x - 1,\ tx - y,\ ty - x^2 - x,\ x^3 + x^2 - y^2\}$'dir. @thm:grob-elimination gereğince $I \cap k[x, y] = (x^3 + x^2 - y^2)$ olur. Düğüm $(0, 0)$'dır; orada $t^2 = 1$ ve $t^3 = t$'dir. Demek ki onu $t = 1$ ve $t = -1$ verir ve $2 \ne 0$ ise bunlar farklıdır.
:::

::: solution exr:grob-quotient
$P$ bir tamlık bölgesi olduğundan $g \in (f)$, $g/f \in P$'yi belirler. $h \in (I : f)$ ise $hf \in I \cap (f)$ ve $h = (hf)/f$'dir. Tersine, $g \in I \cap (f)$ ise $(g/f) f = g \in I$'dır, dolayısıyla $g/f \in (I : f)$ olur. $g = \sum_i a_i h_i$ ise $g/f = \sum_i a_i (h_i/f)$'dir; bu, üreteçlerle ilgili ifadeyi ispatlar.

$I = (x^2, xy)$ için $I \subseteq (x)$'tir, dolayısıyla $I \cap (x) = I$ ve $(I : x) = (x, y)$ olur. Bir tek terimli ancak ve ancak hem $y$'nin hem de $x^2$'nin ya da $xy$'nin bir katı, yani $xy$'nin bir katı ise $I \cap (y)$ içindedir. Demek ki $I \cap (y) = (xy)$ ve $(I : y) = (x)$ olur.
:::

::: solution exr:grob-division
$\Delta_i$, $\mathrm{LM}(f_i)$'nin böldüğü ve $j < i$ olan hiçbir $\mathrm{LM}(f_j)$'nin bölmediği tek terimlilerin kümesi, $\Delta_0$ ise hiçbir $\mathrm{LM}(f_i)$'nin bölmediği tek terimlilerin kümesi olsun. $\Delta_0, \dots, \Delta_s$ kümeleri ayrıktır ve bütün tek terimlileri içerir. Koşullar, $r$'nin tek terimlilerinin $\Delta_0$ içinde olduğunu ve $q_i$'nin her $m$ tek terimlisi için $m\,\mathrm{LM}(f_i) \in \Delta_i$ olduğunu söyler.

*Varlık.* Algoritma, $\mathrm{LM}(f_i)$'nin $\mathrm{LM}(p)$'yi böldüğü ilk $i$'yi kullanır. Demek ki $q_i$'ye giren her $t$ terimi için $\mathrm{LM}(p) = \mathrm{LM}(t f_i) \in \Delta_i$'dir.

*Biriciklik.* Koşullar farklar için ve sabitlerle çarpımlar için geçerlidir, çünkü yalnızca hangi tek terimlilerin bulunduğunu kısıtlarlar. Demek ki $\sum_i q_i f_i + r = 0$'ın $q_1 = \dots = q_s = r = 0$ olmasını gerektirdiğini göstermek yeter. Sıfırdan farklı bir $q_i f_i$'nin baş tek terimlisi $\mathrm{LM}(q_i)\,\mathrm{LM}(f_i) \in \Delta_i$'dir, sıfırdan farklı bir $r$'ninki ise $\Delta_0$ içindedir. Demek ki bu baş tek terimlilerin hepsi birbirinden farklıdır. Toplananlardan bazıları $0$ değilse bu tek terimlilerin en büyüğünü hiçbir şey götüremez; bu bir çelişkidir.

*Doğrusallık.* $f$ ve $g$'nin bölümleri $q_i, q_i'$, kalanları $r, r'$ ve $a \in k$ olsun. O zaman $q_i + a q_i'$ ve $r + a r'$, $f + ag$ için koşulları sağlar. Biriciklik gereğince bunlar onun bölümleri ve kalanıdır.
:::

::: solution exr:grob-criterion
1. $S(g_i, g_j)$'nin bir standart gösteriminde bütün $\mathrm{LM}(a_l g_l) \le \mathrm{LM}(S(g_i, g_j)) < L_{ij}$'dir. $S(g_i, g_j) = 0$ ise bütün $a_l$'ler $0$'dır. Demek ki çift iyidir. @thm:grob-criterion teoreminde (3)'ün (1)'i gerektirdiğinin ispatında standart gösterim bir kez, $v_j a_{jl} g_l$ üzerindeki sınır için kullanılır. Burada $e$, $J$'deki son indistir ve @lem:grob-cancellation lemmasının 2. maddesi gereğince $v_j L_{je} = x^\delta$'dır. $(j, e)$ çifti iyi ise $\mathrm{LM}(v_j a_{jl} g_l) < v_j L_{je} = x^\delta$ olur. İspatın ihtiyaç duyduğu yalnızca budur.
2. $\mathrm{LM}(g_i)$ ve $\mathrm{LM}(g_l)$, $L_{ij}$'yi böldüğünden $L_{il}$ de böler; aynı biçimde $L_{lj}$, $L_{ij}$'yi böler. @eq:grob-s-polynomial gereğince $g_l$'li terimler aşağıda birbirini götürür:
$$ \frac{L_{ij}}{L_{il}}\, S(g_i, g_l) + \frac{L_{ij}}{L_{lj}}\, S(g_l, g_j) = S(g_i, g_j) . $$
İyi çiftler için olan iki ifadeyi yerine koyun. O zaman her çarpım $(L_{ij}/L_{il}) L_{il} = L_{ij}$'den ya da $(L_{ij}/L_{lj}) L_{lj} = L_{ij}$'den küçüktür. Demek ki $(i, j)$ iyidir. $S(g_j, g_i) = -S(g_i, g_j)$ olduğundan bir çift ile onun tersi birlikte iyidir.

Baş tek terimliler $x^2, x^3, xy, xz, y^3$'tür. Beş çifti, $(1, 2)$, $(1, 3)$, $(1, 4)$, $(3, 4)$ ve $(3, 5)$'i kontrol edin. Ötekiler şu sırayla çıkar. $x^2$, $x^3y$ ve $x^3z$'yi böldüğünden $(2, 3)$ ve $(2, 4)$ çiftleri, $(1, 2)$ ile birlikte $(1, 3)$ ve $(1, 4)$'ten çıkar. $xy$, $x^2y^3$ ve $xy^3z$'yi böldüğünden $(1, 5)$ çifti $(1, 3)$ ve $(3, 5)$'ten, $(4, 5)$ ise $(3, 4)$ ve $(3, 5)$'ten çıkar. $x^2$, $x^3y^3$'ü böldüğünden $(2, 5)$ çifti $(1, 2)$ ve $(1, 5)$'ten çıkar.

Sıra önemlidir. Bir çift yalnızca, iyi olduğu zaten bilinen çiftler sayesinde atlanabilir. Lex'te $x,\ x - y,\ x - z$ için her çift öteki ikisinden çıkardı. Ama $S(x, x - y) = y$, $x$'e bölünmez, dolayısıyla küme bir Gröbner tabanı değildir.
:::

::: solution exr:grob-reduced
1. $g$'yi çıkarmak baş tek terimlilerin ürettiği ideali değiştirmez, dolayısıyla geriye bir Gröbner tabanı kalır. Sonunda hiçbir baş tek terimli bir başkasını bölmez. Şimdi $r$, $g$'nin ötekilere bölünmesinden kalan olsun. Başka hiçbir baş tek terimli bölmediğinden ilk adım $\mathrm{LT}(g)$'yi kalana taşır. Demek ki $\mathrm{LT}(r) = \mathrm{LT}(g)$ olur. Ayrıca $r \in I$'dır, dolayısıyla yeni küme yine, baş tek terimlileri aynı olan bir Gröbner tabanıdır. $r$'nin hiçbir terimi başka bir elemanın baş tek terimlisine bölünmez. Baş tek terimliler değişmediğinden bu, sonraki adımlarda da doğru kalır. Bir turdan sonra ve baş katsayılara bölündükten sonra taban indirgenmiştir. @thm:grob-reduced gereğince indirgenmiş taban budur.
2. Eşittirler. Önce, $xy - z = x(y - x^2) - (z - x^3)$ birinci idealin içindedir, $x^2 - y$ de öyledir. Tersine, $x^3 - z = x(x^2 - y) + (xy - z)$ ikincisinin içindedir. İndirgenmiş tabanlar da karşılaştırılabilirdi; ikisi de @eq:grob-cubic-lex tabanıdır.
3. $G$, $I$'nın indirgenmiş Gröbner tabanı olsun. $K[x_1, \dots, x_n]$ üzerinde $IK$'yi üretir. S-polinomları ve bölmeler $P$ içinde ve $K[x_1, \dots, x_n]$ içinde aynı hesaplardır, dolayısıyla bütün kalanlar $0$'dır. @thm:grob-criterion gereğince $G$, $IK$'nin bir Gröbner tabanıdır ve @def:grob-reduced cisimden söz etmez. Demek ki indirgenmiş olanı odur. $f \in IK \cap P$ olsun. $G$'ye bölünmesinden kalan $0$'dır ve bölme $P$ içinde gerçekleşir. Demek ki $f \in I$ olur. $I \subseteq IK$ olduğundan öbür kapsama geçerlidir.
:::

::: solution exr:grob-elimination
1. $\mathrm{LM}(g)$'de yalnızca $x_{l + 1}, \dots, x_n$ varsa yok etme özelliği gereğince daha küçük bütün tek terimlilerde de öyledir. Bu, @thm:grob-elimination teoreminin ispatının lex'i kullandığı biricik yerdir. Geri kalanı, verilen sıralama $x_{l + 1}, \dots, x_n$'nin tek terimlilerine kısıtlanmak üzere, kelimesi kelimesine geçerlidir.
2. Farklı iki tek terimli en geç grevlex ile karşılaştırılır, dolayısıyla sıralama tamdır. Geçişkendir, çünkü bir derece ile bir tek terimliden oluşan ikilileri sözlük sırasıyla karşılaştırır. Bir tek terimliyle çarpma iki dereceye de aynı sayıyı ekler ve grevlex karşılaştırmasını korur; bu, 1. özelliği verir. $x_1, \dots, x_l$'ye göre derece en az $0$'dır ve $1$ grevlex'te en küçüktür; bu, 2. özelliği verir. $x_1, \dots, x_l$'den birini içeren bir tek terimlinin bunlara göre derecesi pozitiftir. Demek ki onları içermeyen bir tek terimliden büyüktür.
3. $h_1 = x^2 - y$, $h_2 = xy - z$ ve $h_3 = y^2 - xz$ olsun. @exr:grob-reduced alıştırmasının 2. maddesi gereğince $I = (h_1, h_2)$'dir. Grevlex'te baş tek terimliler $x^2$, $xy$, $y^2$'dir. Şunlar geçerlidir:
$$ \begin{gathered} S(h_1, h_2) = xz - y^2 = -h_3 , \qquad S(h_2, h_3) = x^2z - yz = z h_1 , \\ S(h_1, h_3) = x^3z - y^3 = xz h_1 - y h_3 . \end{gathered} $$
Demek ki $h_3 \in I$'dır ve üçü de standart gösterimdir. Sonuncusunda çarpımların baş tek terimlileri $x^3z$ ve $y^3$'tür ve $x^3z$'nin derecesi $4$'tür. Taban indirgenmiştir. Elemanlarının hiçbiri $k[y, z]$ içinde değildir. Ama $I_1 = (y^3 - z^2)$, $0$ değildir. Demek ki @thm:grob-elimination grevlex için geçersizdir.
:::

::: solution exr:grob-finite
1. @prop:grob-macaulay gereğince $P/I$'nın boyutu standart tek terimlilerin sayısıdır. Bu, $P/\operatorname{in}(I)$'nın da boyutudur. A4, @prop:noeth-standard-basis gereğince ancak ve ancak her $i$ için bir $x_i^N$ kuvveti $\operatorname{in}(I)$ içinde ise sonludur. Bu, $g \in G$ olmak üzere bir $\mathrm{LM}(g)$'nin $x_i^N$'yi böldüğü, dolayısıyla $\mathrm{LM}(g)$'nin $x_i$'nin bir kuvveti olduğu anlamına gelir. Tersine, $x_i$'nin baş tek terimli olan bir kuvveti $\operatorname{in}(I)$ içindedir.
2. $a^{(1)}, \dots, a^{(m)} \in \overline{k}^n$, $I$'nın farklı sıfırları olsun. $i \ne j$ için $a^{(i)}_c \ne a^{(j)}_c$ olan bir $c$ koordinatı seçin ve $p_i$, $j \ne i$ üzerinden $(x_c - a^{(j)}_c)/(a^{(i)}_c - a^{(j)}_c)$ çarpanlarının çarpımı olsun. O zaman $p_i(a^{(i)}) = 1$ ve $j \ne i$ için $p_i(a^{(j)}) = 0$ olur. $c_i \in \overline{k}$ olmak üzere $\sum_i c_i p_i$'nin, $I$'nın $\overline{k}$ üzerinde ürettiği idealin içinde olduğunu varsayın. $a^{(i)}$'deki değeri $0$'dır, dolayısıyla $c_i = 0$ olur. Demek ki $p_i$'lerin sınıfları bağımsızdır ve $m$, $\overline{k}$ üzerindeki bölüm halkasının boyutundan büyük değildir. @exr:grob-reduced alıştırmasının 3. maddesi gereğince indirgenmiş Gröbner tabanı değişmez, dolayısıyla bu boyut $\dim_k P/I$'dır.
3. $x = 0$ ise $y^2 = x^3 = 0$'dır; bu, $(0, 0)$'ı verir. $x \ne 0$ ise $xy^2 = x$, $y^2 = 1$ verir ve o zaman $x^3 = 1$ olur. $6 \ne 0$ olduğundan böyle üç $x$ ve böyle iki $y$ vardır. Bu, altı sıfır daha verir, dolayısıyla $7 < 8$ tane vardır. Demek ki 2. maddedeki sınıra ulaşılmayabilir. $n = 1$ için $(x_1^2)$ ideali de, tek sıfırı ve $2$ boyutuyla, bunu gösterir.
:::

::: solution exr:grob-buchberger-thesis
Bir kılavuz. Kısım 5 en küçük ortak katları inceler, Kısım 6 basitleştirilmiş algoritmayı verir.

1. $f$ ve $g$'yi baş katsayılarına bölün; böylece $u = \mathrm{LM}(f)$ ve $v = \mathrm{LM}(g)$ olmak üzere $f = u - f'$ ve $g = v - g'$ olur. Hiçbir değişken hem $u$'da hem $v$'de bulunmaz, dolayısıyla $L = uv$'dir ve şu elde edilir:
$$ S(f, g) = vf - ug = (g + g')f - (f + f')g = g' f - f' g . $$
$f' = 0$ ya da $g' = 0$ ise geriye en çok bir çarpım kalır ve gösterim standarttır. Aksi hâlde baş tek terimliler $\mathrm{LM}(g')u$ ve $\mathrm{LM}(f')v$'dir. Eşit olsalardı $u$, $\mathrm{LM}(f')v$'yi ve, $u$ ile $v$'nin ortak değişkeni olmadığından, $\mathrm{LM}(f')$'yü bölerdi. Ama $\mathrm{LM}(f') < u$'dur. Demek ki farklıdırlar, büyük olanı $\mathrm{LM}(S(f, g))$'dir ve gösterim standarttır.
2. $g_1 = x^2 + x - 2y$, $g_2 = xz - z$ ve $g_3 = z^2 + y - 2z$ olsun. Bir ok, o ana kadar bulunan elemanlara bölme anlamına gelir. Üç çift yeni elemanlar verir:
$$ S(g_1, g_2) = 2xz - 2yz \to -2(yz - z) , \qquad g_4 = yz - z , $$
$$ S(g_2, g_3) = -xy + 2xz - z^2 \to -(xy - y) , \qquad g_5 = xy - y , $$
$$ S(g_3, g_4) = y^2 - 2yz + z^2 \to y^2 - y , \qquad g_6 = y^2 - y . $$
Burada bir kalan, baş katsayısına bölündükten sonra listeye katılır. Baş tek terimliler $x^2, xz, z^2, yz, xy, y^2$'dir. Kural altı çifti, baş tek terimlilerin ortak değişkeni olmayan $(1, 3)$, $(1, 4)$, $(1, 6)$, $(2, 6)$, $(3, 5)$ ve $(3, 6)$'yı atlar. Öteki altı çift $0$ verir:
$$ S(g_1, g_5) = 2xy - 2y^2 \to 2y - 2y = 0 , \qquad S(g_2, g_4) = xz - yz \to z - z = 0 , $$
$$ S(g_4, g_5) = -xz + yz \to -z + z = 0 , \qquad S(g_5, g_6) = xy - y^2 \to y - y = 0 , $$
$$ S(g_2, g_5) = -yz + yz = 0 , \qquad S(g_4, g_6) = -yz + yz = 0 . $$
Bu, on beş çiftin hepsini hesaba katar. Hiçbir $g_i$'nin hiçbir terimi bir başkasının baş tek terimlisine bölünmez, dolayısıyla altı polinom indirgenmiş tabanı oluşturur. $1, x, y, z$ standart tek terimlileri $\mathbb{Q}[x, y, z]/I$'nın bir tabanını verir. Bu, tezin bulduğu tabandır.
:::

::: solution exr:grob-mayr-meyer
1. *Lex.* $x_{n - 1}$ yerine, kendisinden önceki üreteçte, $x_n^d$ koyun ve böyle sürdürün. Bu, $1 \le i < n$ için $x_i - x_n^{d^{n - i}} \in I$ verir ve bu polinomlar $I$'yı üretir. $x_1, \dots, x_{n - 1}$ baş tek terimlilerinin ikişer ikişer ortak değişkeni yoktur. @exr:grob-buchberger-thesis alıştırmasının 1. maddesi gereğince bir Gröbner tabanı oluştururlar ve bu taban indirgenmiştir. En büyük derece $d^{n - 1}$'dir. *Grevlex.* $d \ge 2$ olduğundan verilen üreteçlerin baş tek terimlileri $x_2^d, \dots, x_n^d$'dir. Bunların da ikişer ikişer ortak değişkeni yoktur. Demek ki $\{x_{i + 1}^d - x_i : 1 \le i < n\}$, derecesi $d$ olan indirgenmiş tabandır.
2. Bir kılavuz. [@swanson2003]'e göre Mayr-Meyer ideallerinin değişken sayısı $n$ ile, üreteçlerinin derecesi $d$ ile doğrusal olarak büyür. İdealin belirli bir elemanı, derecesi $n$'ye göre çift üstel olan katsayılara ihtiyaç duyar. Hermann'ın sınırı değişken sayısına göre çift üsteldir, dolayısıyla ikisi aynı biçimdedir. 1. maddede her yeni değişken dereceyi $d$ ile çarpar. Onların üreteçlerinin bir düzeyinin önceki düzey üzerine nasıl kurulduğuna bakın.
:::

::: solution exr:grob-compute
@alg:grob-buchberger algoritmasındaki `Buchberger` ve `Reduced` fonksiyonları $x > y > z$ için $x^2 - y$, $xy - z$, $xz - y^2$, $y^3 - z^2$ verir. $z > y > x$ için $z - x^3$ ve $y - x^2$'yi, yani üreteçlerin kendilerini verirler. Bunların $z$ ve $y$ baş tek terimlilerinin ortak değişkeni yoktur, dolayısıyla biricik S-polinomunun kalanı $0$'dır. $z > y > x$ sırası $z$ ve $y$'yi $x$ parametresi cinsinden çözer. $x > y > z$ sırası $x$ içermeyen bağıntıları ister ve bunlar üreteçlerde görünmez. `examples/A7/groebner` içindeki testlerde iki çalıştırma da vardır.
:::

::: solution exr:grob-lean
Kütüphanedeki teorem baş katsayıların tersinir olmasını ister ve bu bir cisimde geçerlidir. Bölümleri, sonlu destekli bir fonksiyon olarak verir ve `Finsupp.linearCombination` çarpımların toplamıdır.

```lean
import Mathlib

open scoped MonomialOrder

example (F σ : Type*) [Field F] (m : MonomialOrder σ) (s : ℕ)
    (b : Fin s → MvPolynomial σ F) (hb : ∀ i, b i ≠ 0) (f : MvPolynomial σ F) :
    ∃ (q : Fin s → MvPolynomial σ F) (r : MvPolynomial σ F),
      f = ∑ i, q i * b i + r ∧
      (∀ i, m.degree (b i * q i) ≼[m] m.degree f) ∧
      ∀ c ∈ r.support, ∀ i, ¬ m.degree (b i) ≤ c := by
  have hu : ∀ i, IsUnit (m.leadingCoeff (b i)) := fun i =>
    (m.leadingCoeff_ne_zero_iff.mpr (hb i)).isUnit
  obtain ⟨q, r, hf, hq, hr⟩ := m.div hu f
  refine ⟨q, r, ?_, hq, hr⟩
  rw [hf, Finsupp.linearCombination_apply, Finsupp.sum_fintype _ _ (by simp)]
  simp [smul_eq_mul]
```
:::
