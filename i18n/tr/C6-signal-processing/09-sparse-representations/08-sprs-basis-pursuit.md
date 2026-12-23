---
title: "Taban takibi"
source: content/C6-signal-processing/09-sparse-representations/08-sprs-basis-pursuit.md
source_hash: "cfb1fb7d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\lVert x \rVert_0$ sayısı $x$'e göre dışbükey değildir. 1-normu dışbükeydir ve o da seyrek vektörleri yeğler. @fig:sprs-balls nedenini gösterir: bir normun yuvarını, tek bir denklemin çözümlerinin doğrusuna değene kadar büyütüyoruz. 1-normunun yuvarının köşeleri eksenlerin üzerindedir ve yuvar genellikle bir köşeyle değer.

::: figure fig:sprs-balls {fig=c6-sprs-balls width=0.95}
1-normunun, Öklid normunun ve maksimum normunun $x_1 + 2x_2 = 2$ doğrusuna değen en küçük yuvarları. Doğruya $(0, 1)$, $(0.4, 0.8)$ ve $(\frac23, \frac23)$ noktalarında değerler. Yalnızca birinci noktanın bir elemanı $0$'dır.
:::

::: definition def:sprs-basis-pursuit (Taban takibi)
$A$ bir sözlük ve $y \in \mathbb{K}^m$ olsun. **Taban takibi** (basis pursuit) şu problemdir:
$$ \text{minimize edin: } \lVert x \rVert_1 \quad \text{kısıtlar:} \quad Ax = y . $$ {#eq:sprs-basis-pursuit}
:::

::: lean def:sprs-basis-pursuit
:::

Her $y$ için bir çözümü vardır: bir $z$ gösterimi vardır ve arayış, $Ax = y$ ve $\lVert x \rVert_1 \le \lVert z \rVert_1$ olan $x$'lerin kompakt kümesiyle sınırlanabilir. $\mathbb{K} = \mathbb{R}$ için bu bir doğrusal programdır. $u, v \ge 0$ ile $x = u - v$ yazın ve şunu çözün:
$$ \text{minimize edin: } \sum_j (u_j + v_j) \quad \text{kısıtlar:} \quad Au - Av = y , \ \ u, v \ge 0 . $$ {#eq:sprs-lp}
Bir çözümde $u_j$ ve $v_j$'nin ikisi birden pozitif değildir, çünkü öyle olsaydı küçük olanı ikisinden de çıkarabilirdik. Demek ki $\sum_j (u_j + v_j) = \lVert x \rVert_1$'dir (@exr:sprs-lp). Simpleks yöntemi bir uç noktada biter ve orada pozitif elemanlara karşılık gelen sütunlar bağımsızdır (@prop:lpsx-bfs-extreme). Demek ki yöntem, sıfırdan farklı en çok $m$ elemanı olan bir $x$ çözümü döndürür.

## Bir sertifika

Verilen bir $x$'in taban takibini çözdüğünü nasıl ispatlarız? Bir tek $\nu \in \mathbb{R}^m$ vektörü yeter. Gerçek $x$ için $\operatorname{sign}(x_S)$, indisleri $S$'de olan elemanların işaretlerinin vektörü olsun.

::: proposition prop:sprs-dual-certificate (Dual sertifika) {lean="none: the dual certificate needs the optimality conditions of basis pursuit as a linear program with the subgradient of the 1-norm, which Mathlib does not have"}
$\mathbb{K} = \mathbb{R}$, $y = Ax$ ve $S = \operatorname{supp} x$ olsun. $A_S$'nin sütunlarının bağımsız olduğunu ve şu koşulları sağlayan bir $\nu \in \mathbb{R}^m$ vektörünün bulunduğunu varsayalım:
$$ A_S^{\mathsf T} \nu = \operatorname{sign}(x_S) \quad \text{ve} \quad |\langle a_j, \nu \rangle| < 1 \ \text{ şu indisler için: } j \notin S . $$ {#eq:sprs-certificate}
O zaman $x$, $y$ için taban takibinin biricik çözümüdür.
:::

Böyle bir vektöre $x$ için bir **dual sertifika** (dual certificate) denir. İspatın planı kısadır. $Az = y$ olan her $z$ için $\langle \nu, y \rangle = \sum_j z_j \langle a_j, \nu \rangle \le \lVert z \rVert_1$'dir ve $z = x$ için iki taraf eşittir. @exr:sprs-certificate ayrıntıları ve biricikliği ister. $<$ yerine $\le$ konursa $x$ yine bir çözümdür, ama belki de biricik çözüm değildir.

::: example ex:sprs-certificate (Aynı desteği olan iki vektör)
$A$'nın sütunları $a_1 = (1, 0)$, $a_2 = (0, 1)$ ve $a_3 = \frac15 (3, 4)$ olsun.

Önce $x = (1, 0, 1)$ olsun. $\langle a_1, \nu \rangle = 1$ ve $\langle a_3, \nu \rangle = 1$ gerekir. Demek ki $\nu_1 = 1$ ve $\frac35 + \frac45 \nu_2 = 1$'dir; bu, $\nu = (1, \frac12)$ verir. O zaman $\langle a_2, \nu \rangle = \frac12 < 1$ olur. Demek ki $\nu$ bir dual sertifikadır ve $x$, $y = Ax = (\frac85, \frac45)$ için taban takibinin biricik çözümüdür.

Şimdi $x = (-1, 0, 1)$ olsun. $\nu_1 = -1$ ve $-\frac35 + \frac45 \nu_2 = 1$ gerekir, dolayısıyla $\nu = (-1, 2)$'dir ve $\langle a_2, \nu \rangle = 2$ fazla büyüktür. Gerçekten $y = Ax = (-\frac25, \frac45)$'in 1-normu $\frac65$ olan $(-\frac25, \frac45, 0)$ gösterimi vardır ve $\lVert x \rVert_1 = 2$'dir. Taban takibi bu $x$'i bulmaz.
:::

Demek ki yalnızca destek değil, işaretler de önemlidir.

## Eşevrelilikten geri kazanma

::: theorem thm:sprs-basis-pursuit (Taban takibiyle tam geri kazanma) {lean="none: the exact recovery by basis pursuit with the coherence needs the null space property from the bound on null vectors, which the Lean files state only in part"}
$A$, $\mathbb{R}$ ya da $\mathbb{C}$ üzerinde, eşevreliliği $\mu > 0$ olan bir sözlük ve $k = \lVert x \rVert_0 < \frac12 \big( 1 + \frac1\mu \big)$ olsun. O zaman $x$, $y = Ax$ için taban takibinin biricik çözümüdür. Aynı zamanda $y$'nin biricik en seyrek gösterimidir.
:::

::: proof
$z \ne x$ olmak üzere $Az = Ax$ ve $h = z - x$ olsun. O zaman $Ah = 0$ ve $h \ne 0$'dır. $S = \operatorname{supp} x$ olsun. $j \in S$ için $|x_j + h_j| \ge |x_j| - |h_j|$, $j \notin S$ için ise $|x_j + h_j| = |h_j|$'dir. Buradan şu çıkar:
$$ \lVert z \rVert_1 \ge \lVert x \rVert_1 - \sum_{j \in S} |h_j| + \sum_{j \notin S} |h_j| = \lVert x \rVert_1 + \lVert h \rVert_1 - 2 \sum_{j \in S} |h_j| . $$ {#eq:sprs-bp-step}
@lem:sprs-null-vector gereğince $\sum_{j \in S} |h_j| \le \frac{k\mu}{1 + \mu} \lVert h \rVert_1$'dir. $k$ üzerindeki koşul $k\mu < \frac12 (1 + \mu)$ olduğunu söyler. Demek ki toplam $\frac12 \lVert h \rVert_1$'den küçüktür ve $\lVert z \rVert_1 > \lVert x \rVert_1$ olur. Son iddia @thm:sprs-uniqueness teoremidir.
:::

İspat yalnızca, sıfır uzayındaki sıfırdan farklı her $h$'nin 1-normunun yarısından azının $S$ üzerinde olmasını gerektirir. Bölüm 10 bunu bir tanım yapar ve rastgele matrisler için kontrol eder.

Demek ki tek bir koşul altında açgözlü yöntem, taban takibi ve bütün kümeleri deneyen arayış aynı cevabı verir. @fig:sprs-recovery, $\mathbb{R}^{64}$'teki $128$ darbe ve kosinüsle bir deney gösterir. Her $k$ için, sıfırdan farklı $k$ elemanı olan $50$ rastgele vektör ürettik; elemanların işaretleri rastgele, büyüklükleri $1$ ile $2$ arasındadır. İki yönteme de $y = Ax$'i verdik.

::: figure fig:sprs-recovery {fig=c6-sprs-recovery width=0.72}
$64$ darbe ve $64$ kosinüs için, her yöntemin $50$ rastgele vektörden bulduklarının oranı, sıfırdan farklı elemanların $k$ sayısına karşı. Kesikli çizgi, iki teoremin sınırı olan $k = 3$'ü işaretler.
:::

İki yöntem de $k \le 9$ için, yani teoremlerin sınırının üç katına kadar, bütün vektörleri bulur. $k = 20$'de açgözlü yöntem $50$ vektörün $23$'ünü bulur, taban takibi ise yine hepsini bulur. $k = 25$'te sayılar $0$ ve $26$'dır. Bu sıralama bir yasa değildir. Büyüklükleri $1, \frac45, (\frac45)^2, \dots$ olan elemanlar ve $k = 25$ için açgözlü yöntem $50$ vektörün hepsini, taban takibi $31$'ini bulur (@exr:sprs-compute).

$y$'de gürültü varsa $Ax = y$ kısıtı fazla katıdır. Onun yerine bir ceza konursa problem [[lasso]] (@def:prox-lasso) olur. @sec:cpsr-stable, kısıtı $\lVert Az - y \rVert \le \varepsilon$ olan biçimin hatasını sınırlar ve iki biçimin nasıl ilişkili olduğunu gösterir.

::: check chk:sprs-basis-pursuit
1. $A$'nın sütunları bir ortonormal tabansa taban takibi ne döndürür?
2. $\nu$, $x$ için @eq:sprs-certificate koşullarını sağlasın. Başka hangi vektörler için bir sertifikadır?
3. $\mathbb{K} = \mathbb{R}$ olsun ve $x$, $y = Ax$ için taban takibinin biricik çözümü olsun. $S = \operatorname{supp} x$ ile $A_S$'nin sütunlarının bağımsız olduğunu gösterin.
:::
