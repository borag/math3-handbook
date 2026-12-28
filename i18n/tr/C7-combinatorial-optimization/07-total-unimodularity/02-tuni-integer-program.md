---
title: Tam sayılı programlar ve zarfları
source: content/C7-combinatorial-optimization/07-total-unimodularity/02-tuni-integer-program.md
source_hash: "8387e805"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@ex:tuni-plane içindeki 25 tam sayı noktasını kareli kâğıda çizin ve çevrelerine bir lastik geçirin. Neye benzer? @fig:tuni-hull cevabı gösterir. Lastiğin köşeleri $(0, 0)$, $(6, 0)$, $(3, 3)$ ve $(0, 5)$'tir. Bu çokgeni baştan bilseydik simpleks yöntemi en iyi tam sayı noktasını bulurdu, çünkü bütün köşeler tam sayılıdır.

::: figure fig:tuni-hull {fig=c7-tuni-hull width=0.62}
Atölyenin çokgeninin kesikli bir sınırı ve tam sayılı olmayan bir köşesi vardır. Düz sınırlı koyu çokgen, 25 tam sayı noktasının dışbükey örtüsüdür. $5x + 8y$ değeri açık renkli çokgen için karede, koyu çokgen için $(0, 5)$ noktasında en büyüktür.
:::

## Tanım

::: definition def:tuni-integer-program (Tam sayılı doğrusal program) {lean="none: Mathlib has no linear programs over the integers"}
$A$ rasyonel bir $m \times n$ matris, $b$ rasyonel bir sütun ve $c$ rasyonel bir satır olsun. Şu probleme **tam sayılı doğrusal program** (integer linear program) denir:
$$ \max cx \quad \text{kısıtlar:} \quad Ax \le b, \quad x \in \mathbb{Z}^n . $$ {#eq:tuni-ip}
Bilinmeyenler yalnızca 0 ve 1 değerlerini alabiliyorsa bu bir *0/1 programı*dır. $x \in \mathbb{Z}^n$ koşulu olmayan [[linear-program]], onun *doğrusal gevşetme*sidir. @eq:tuni-ip programının değerini $\operatorname{opt}$, gevşetmenin değerini $\operatorname{lp}$ ile gösteririz (bu değerler varsa).
:::

Bir minimuma, denklemlere ve sınırlara da izin verilir, çünkü onları böyle satırlar olarak yeniden yazabiliriz. Bir 0/1 programı, fazladan $0 \le x_j \le 1$ satırları olan bir tam sayılı programdır.

Doğrusal gevşetme, @def:gopt-relaxation anlamında bir gevşetmedir, dolayısıyla $\operatorname{opt} \le \operatorname{lp}$'dir. Atölye için bu, $40 \le 41.25$'tir. $c$'nin elemanları tam sayıysa $\operatorname{opt}$ bir tam sayıdır, dolayısıyla $\operatorname{opt} \le \lfloor \operatorname{lp} \rfloor$ olur. Burada bu 41 verir.

İki değer birbirinden çok uzak olabilir: @exr:tuni-ratio, $\operatorname{lp} / \operatorname{opt}$ oranı istediğiniz kadar büyük olan bir program ister. Ve $\frac14 \le x \le \frac34$'te olduğu gibi, tam sayılı programın hiç çözümü yokken gevşetmenin çözümleri olabilir.

## Tam sayı zarfı

::: definition def:tuni-integer-hull (Tam sayı zarfı) {lean="none: Mathlib has convex hulls, but no integer hull of a polyhedron"}
$P \subseteq \mathbb{R}^n$ bir [[polyhedron-convex|çokyüzlü]] olsun. $P$'nin **tam sayı zarfı** (integer hull), tam sayı noktalarının dışbükey örtüsüdür:
$$ P_I = \operatorname{conv} (P \cap \mathbb{Z}^n) . $$
:::

::: proposition prop:tuni-integer-hull (Sınırlı bir çokyüzlünün tam sayı zarfı) {lean="none: a short consequence of the proposition on hulls of finite sets"}
$P \subseteq \mathbb{R}^n$ sınırlı bir çokyüzlü olsun. O zaman $P_I$ bir politoptur ve bütün köşeleri $P$'nin tam sayı noktalarıdır. $P$ bir tam sayı noktası içeriyorsa her $c$ satırı için şu geçerlidir:
$$ \max \{cx : x \in P \cap \mathbb{Z}^n\} = \max \{cx : x \in P_I\} . $$
:::

::: proof
Sınırlı bir küme yalnızca sonlu sayıda tam sayı noktası içerir. Demek ki $P_I$ sonlu bir kümenin örtüsüdür ve bu bir politoptur. Bir kümenin örtüsünün bir köşesi, bu kümenin bir noktasıdır. Denklem @prop:pldy-linear-over-hull önermesidir.
:::

@sec:pldy-integral kısmında gördüğümüz gibi, sınırlı bir $P$ çokyüzlüsü ancak ve ancak $P = P_I$ ise tam sayılıdır. Her durumda, sınırlı bir çokyüzlü üzerindeki tam sayılı bir program bir doğrusal program*dır*; yalnızca çokyüzlü başkadır. Güçlük yer değiştirmiştir: $P_I$'nın eşitsizliklerine ihtiyacımız vardır. Atölye için bir tane yeni eşitsizlik yeter. $(0, 5)$ ve $(3, 3)$'ten geçen doğru $2x + 3y = 15$'tir ve şu geçerlidir:
$$ P_I = \{(x, y) : x, y \ge 0, \ x + y \le 6, \ 2x + 3y \le 15\} . $$
Başka problemler için çok büyük sayıda eşitsizlik vardır. Çoğu durumda hepsini kimse bilmez.

Sınır olmazsa ne olur? *Rasyonel* bir çokyüzlünün, yani $A$ ve $b$'si rasyonel olan bir çokyüzlünün tam sayı zarfı her zaman bir çokyüzlüdür. Bunu ispatsız veriyoruz [@meyer1974; @schrijver1986, Bölüm 16]. İrrasyonel veriler için bu bozulabilir.

::: example ex:tuni-irrational (Çokyüzlü olmayan bir zarf)
$P = \{(x, y) : x \ge 1, \ 0 \le y \le \sqrt2\, x\}$ olsun. $(x, y) = (1, 1)$, $(5, 7)$, $(29, 41)$ ikilileri $y^2 = 2x^2 - 1$'i sağlar. $(x, y)$ bu denklemi sağlıyorsa $(3x + 2y, 4x + 3y)$ de sağlar. Demek ki böyle sonsuz sayıda ikili vardır. Bunlar $P$'dedir ve onlar için $\sqrt2\, x - y = 1/(\sqrt2\, x + y)$'dir; bu da 0'a gider. Hiçbir tam sayı noktası doğrunun üzerinde değildir. $P_I$'nın bir çokyüzlü olduğunu varsayın ve $y - \sqrt2\, x$ fonksiyonunu düşünün. Her tam sayı noktasında negatiftir, dolayısıyla $P_I$ üzerinde negatiftir. Ama tam sayı noktalarında 0'a istediğimiz kadar yaklaşır. Demek ki $P_I$ üzerinde üstten sınırlıdır ve orada maksimumu yoktur. @cor:pldy-optimal-face gereğince bu, bir çokyüzlü için olamaz.
:::

Bu bölümün tamamında bu güçlükten kaçınırız: çokyüzlüler sınırlıdır ya da verileri rasyoneldir.

## Sıfırlar ve birlerle bile zor

Tam sayılı bir programın bir çözümü olup olmadığına karar vermek ne kadar zordur? Şu formülü alın:
$$ (u \lor v \lor \lnot w) \land (\lnot u \lor w) . $$
Her değişkene, “doğru” için 1 ve “yanlış” için 0 değerini alan bir bilinmeyen verin. Birinci tümce ancak ve ancak $x_u + x_v + (1 - x_w) \ge 1$ ise, ikincisi ancak ve ancak $(1 - x_u) + x_w \ge 1$ ise doğrudur. Demek ki bir tümce bir eşitsizliktir.

::: proposition prop:tuni-binary-np-complete (0/1 programları NP-tamdır) {lean="none: Mathlib has no NP-completeness"}
Girdi, elemanları $0, 1, -1$ olan bir $A$ matrisi ve tam sayılı bir $b$ sütunudur. “$Ax \le b$ olan bir $x \in \{0, 1\}^n$ vektörü var mıdır?” sorusu NP-tamdır.
:::

::: proof
*NP'de.* Sertifika $x$ vektörüdür. 0 ya da 1 olan $n$ elemanı vardır. Test, $Ax$'i en çok $mn$ toplamayla hesaplar ve $b$ ile karşılaştırır. Demek ki süre, girdinin büyüklüğüne göre polinomdur (@def:npc-class-np).

*NP-zor.* NP-tam olan CNF-SAT'ı (@thm:ckl-cook-levin) indirgeriz. Bir formülün değişkenleri $u_1, \dots, u_n$, tümceleri $C_1, \dots, C_m$ olsun. Bir tümcede bir literalin fazladan her kopyasını silin ve bir değişkeni ve onun değillemesini birlikte içeren her tümceyi silin. Böyle bir tümce her zaman doğrudur. Kalan her $C_i$ tümcesi için $S_i$, değillemesiz geçen değişkenlerin, $N_i$ ise değillemeyle geçenlerin kümesi olsun. İki küme ayrıktır. Şu eşitsizliği alın:
$$ \sum_{j \in S_i} x_j + \sum_{j \in N_i} (1 - x_j) \ge 1, \quad \text{yani} \quad -\sum_{j \in S_i} x_j + \sum_{j \in N_i} x_j \le \lvert N_i \rvert - 1 . $$
Matrisin bütün elemanları 0, 1 ya da $-1$'dir ve sağ taraflar $-1$'den $n - 1$'e kadar tam sayılardır. $x \in \{0, 1\}^n$ için birinci biçimin sol tarafı, $C_i$'nin doğru literallerini sayar. Demek ki $x$ bütün eşitsizlikleri ancak ve ancak atama formülü sağlıyorsa sağlar. Boş bir tümce $0 \le -1$ verir ve bu doğrudur, çünkü onu hiçbir atama sağlamaz. Hiç tümce kalmamışsa her $x$ bir çözümdür. Kuruluş polinom zaman alır.
:::

Demek ki genel tam sayılı programlar için polinom zamanlı bir algoritma beklemeyiz. Nedeni bilinmeyenlerin sayısıdır. $n$ sabitse Lenstra'nın bir algoritması problemi polinom zamanda çözer [@lenstra1983]. Bunu ispatsız veriyoruz.

Gevşetme kolaydır, ama yukarıdaki formül için her zaman $x = (\frac12, \frac12, \frac12)$ çözümü vardır, çünkü her tümcede en az iki literal vardır. Bize formül hakkında hiçbir şey söylemez.

::: check chk:tuni-integer-program
1. $P = \{x \in \mathbb{R} : \frac12 \le x \le \frac{7}{2}\}$ olsun. $P_I$ nedir? $cx$'in $P$ ve $P_I$ üzerindeki değerleri hangi $c$ için eşittir?
2. $(\lnot u \lor \lnot v \lor \lnot w)$ tümcesi hangi eşitsizliği verir?
3. $\operatorname{opt} \le \lfloor \operatorname{lp} \rfloor$, $c = (\frac12, 1)$ satırı için neden yanlıştır?
4. Bütün elemanları $\frac12$ olan nokta hangi tümceler için eşitsizliği ihlal eder?
:::
