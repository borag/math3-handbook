---
title: Hemen hemen en küçükleyenler ve engeller
source: content/N20-geometric-measure-theory/11-minimizing-hypersurfaces/08-mnsr-almost.md
source_hash: "4083affc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir sabun baloncuğu, bütün yüzeyler arasında en küçük alana sahip değildir. Kendi hacmi için en küçük alana sahiptir. Bir diskin çevresine gerilen bir ip, diske girmeyen eğriler arasında en küçük uzunluğa sahiptir. Her iki durumda da izin verilmeyen rakipler vardır. Ama küçük bir yuvarda kısıtın bedeli azdır.

::: definition def:mnsr-almost (Hemen hemen en küçükleyen) {lean="none: Mathlib has no sets of finite perimeter"}
$\Lambda \ge 0$ ve $0 < r_0 \le \infty$ olsun. $U$ içinde yerel sonlu çevreli bir $E$ kümesine, aşağıdaki koşul sağlanıyorsa, $U$ içinde $\Lambda$ ve $r_0$ sabitleriyle **hemen hemen en küçükleyen** (almost minimizer) denir:
$$ P(E; B(x, r)) \le P(F; B(x, r)) + \Lambda |E \Delta F| $$ {#eq:mnsr-almost}
Bu koşul, $r < r_0$ olan her $B(x, r) \Subset U$ yuvarı ve $\overline{E \Delta F}$ kümesi $B(x, r)$'nin kompakt bir alt kümesi olan her ölçülebilir $F$ için istenir.
:::

Bir en küçükleyen için $\Lambda = 0$'dır. $\Lambda |E \Delta F|$ terimi en çok $\Lambda \omega_n r^n$'dir ve çevreler $r^{n-1}$ büyüklüğündedir. $E$'nin sabitleri $\Lambda$ ve $r_0$ ise $E_{x,\rho}$'nun sabitleri $\rho \Lambda$ ve $\frac{r_0}{\rho}$ olur. $\rho \to 0$ için büyütmeler en küçükleyenlere gitgide yaklaşır. $r_0$ sınırı tanımın bir parçasıdır, çünkü bir kısıtı çoğu kez yalnızca küçük yuvarlardaki değişiklikler için onarabiliriz.

::: proposition prop:mnsr-volume (Bir hacim kısıtı) {lean="none: Mathlib has no sets of finite perimeter"}
$A \subset \mathbb{R}^n$ sınırlı, açık ve bağlantılı olsun; $E \subset A$ için $0 < |E| < |A|$ ve $P(E; A) < \infty$ olsun. $|F| = |E|$ olan bütün ölçülebilir $F \subset A$ kümeleri için $P(E; A) \le P(F; A)$ olduğunu varsayalım. O hâlde $E$, bir $\Lambda$ ve bir $r_0 > 0$ için $A$ içinde hemen hemen en küçükleyendir.
:::

::: proof
*Onarım için iki yer.* $P(E; A) = 0$ ise @thm:fper-relative gereğince her $B \subset A$ yuvarı için $|E \cap B|$ ya $0$ ya da $|B|$ olur. $A$ bağlantılı olduğundan bu olanaksızdır. $|D1_E|$ ölçüsünün atomu yoktur, çünkü bir noktanın $\mathcal{H}^{n-1}$ ölçüsü $0$'dır. Bu yüzden desteği iki farklı nokta içerir. Bunların çevresinde, aralarındaki uzaklık $2 r_0 > 0$ olan $B_1, B_2 \subset A$ kapalı yuvarlarını ve desteği $B_i$'nin içinde bulunan, $\int_E \operatorname{div} T_i \, dy = 1$ koşulunu sağlayan $T_i \in C_c^\infty(A; \mathbb{R}^n)$ alanlarını seçeriz.

*Onarım.* Küçük $|t|$ için $\varphi_t(y) = y + t T_i(y)$ dönüşümü $B_i$'nin bir difeomorfizmasıdır ve hacimdeki değişim, yani
$$ g_i(t) = |\varphi_t(E \cap B_i)| - |E \cap B_i| = \int_{E \cap B_i} \big( \det(I + t \, DT_i) - 1 \big) \, dy $$ {#eq:mnsr-repair}
$g_i(0) = 0$ ve $g_i'(0) = 1$ olan bir polinomdur. Demek ki öyle bir $t_0 > 0$ vardır ki $i = 1, 2$ için, $|a| \le \frac{t_0}{2}$ olan her $a$ sayısı $|t| \le 2|a|$ olmak üzere $a = g_i(t)$ biçimindedir. Değişken değiştirme formülü ve @thm:fper-approximation öyle bir $C$ sabiti verir ki $|t| \le t_0$ için $P(\varphi_t(E); B_i) \le (1 + C|t|) \, P(E; B_i)$ olur.

*Karşılaştırma.* $r < r_0$ olmak üzere $B = B(x, r) \Subset A$ olsun ve $F$, @def:mnsr-almost içindeki gibi olsun. $B$ yuvarının çapı $2r_0$'dan küçüktür, bu yüzden $B_1$ ve $B_2$'nin ikisiyle birden kesişmez. $B_i$, onun kesişmediği bir yuvar olsun. $|E \Delta F| \le \frac{t_0}{2}$ ise $g_i(t) = |E| - |F|$ olan $t$'yi alın ve $F \cap B_i = E \cap B_i$ yerine $\varphi_t(E \cap B_i)$ koyun. Yeni kümenin hacmi $|E|$'dir. Böylece şunu buluruz:
$$ P(E; A) \le P(F; A) + C |t| \, P(E; A) , \qquad |t| \le 2 |E \Delta F| . $$
$|E \Delta F| > \frac{t_0}{2}$ ise $P(E; A) \le \frac{2}{t_0} P(E; A) \, |E \Delta F|$ olur. $E$ ile $F$, $B$'nin kompakt bir alt kümesinin dışında aynı olduğundan, her iki durumda da @eq:mnsr-almost eşitsizliği $\Lambda = \big( 2C + \frac{2}{t_0} \big) P(E; A)$ ile sağlanır.
:::

::: proposition prop:mnsr-obstacle (Bir engel) {lean="none: Mathlib has no sets of finite perimeter"}
$O$, $U$ içinde $\Lambda$ ve $r_0$ sabitleriyle hemen hemen en küçükleyen olsun. $E \supset O$ kümesi $U$ içinde yerel sonlu çevreli olsun ve @eq:mnsr-minimizer eşitsizliğinin $F \supset O$ olan bütün $F$ rakipleri için sağlandığını varsayalım. O hâlde $E$, $U$ içinde aynı sabitlerle hemen hemen en küçükleyendir.
:::

::: proof
$B$ ve $F$, @def:mnsr-almost içindeki gibi ve $P(F; B) < \infty$ olsun. $O \subset E$ olduğundan $(F \cup O) \Delta E \subset F \Delta E$ olur, dolayısıyla $F \cup O$ izin verilen bir rakiptir. Ayrıca $O \setminus (F \cap O) \subset E \setminus F$ olur, dolayısıyla $F \cap O$, $O$ için bir rakiptir. @prop:fper-union ile şunu buluruz:
$$ P(E; B) \le P(F \cup O; B) \le P(F; B) + P(O; B) - P(F \cap O; B) \le P(F; B) + \Lambda |E \setminus F| . $$
:::

::: example ex:mnsr-string (Bir diskin üzerinden geçen ip)
Yarıçapı $\rho$ olan bir disk, düzlemde $\Lambda = \frac2\rho$ ile hemen hemen en küçükleyendir (@exr:mnsr-ball-almost). Engel birim disk olsun ve onun üzerinden $(-2, 0)$ noktasından $(2, 0)$ noktasına bir ip gerin. İp, uzunluğu $\sqrt3$ olan iki doğru parçasından ve açısı $60°$ olan bir yaydan oluşur. Uzunluğu $2\sqrt3 + \frac\pi3 = 4.51130$'dur. $(\pm\frac12, \frac{\sqrt3}{2})$ noktalarında eğriliği $0$'dan $1$'e sıçrar. Demek ki sınır $C^1$ sınıfındandır ve normali Lipschitz'tir, ama $C^2$ sınıfından değildir. *Hemen hemen en küçükleyen, bir en küçükleyenden daha az pürüzsüzdür.*
:::

## İspatsız iki teorem

Hemen hemen en küçükleyenler için düzgünlük teoremini, Tamanini'ye [@tamanini1982] gönderme yapan Cicalese ve Leonardi'nin [@cicaleseleonardi2012] verdiği biçimde ifade ediyoruz. $0 < \gamma < 1$ olsun ve $E \subset \mathbb{R}^n$ şu koşulu sağlasın:
$$ P(E; B(x, r)) \le P(F; B(x, r)) + \Lambda' r^{n-1+2\gamma} $$ {#eq:mnsr-tamanini}
Burada koşul bütün $x \in \mathbb{R}^n$, $0 < r < r_0$ ve @def:mnsr-almost içindeki gibi bütün $F$ için istenir. *O hâlde $\partial^*E$, $C^{1,\gamma}$ sınıfından bir hiperyüzeydir ve $\partial E \setminus \partial^*E$ kümesinin boyutu en çok $n - 8$'dir.* $n < 8$ için tekil nokta yoktur. $\mathbb{R}^n$ içinde hemen hemen en küçükleyen bir küme, @eq:mnsr-tamanini eşitsizliğini $\gamma = \frac12$ ve $\Lambda' = \Lambda \omega_n$ ile sağlar. $8$ sayısı, Bölüm 12'nin en küçükleyenler için bulduğu sayıdır. İspatın planı bu bölümün planıdır, ama sınır durağan değildir, bu yüzden @thm:vrfd-allard teoreminin yerini fazlalığın bir azalması alır. Hacim kısıtı için ayrıca bkz. [@gonzalezmassaritamanini1983].

Bütün sonuçlarımız iç bölgedeki sonuçlardır. Önceden verilen sınırda ne olur? $\Gamma$, $\mathbb{R}^n$ içinde $n - 2$ boyutlu, sınırı olmayan, pürüzsüz, kompakt ve yönlendirilmiş bir altmanifold olsun; $T$ de Bölüm 8'deki gibi, $\partial T = \Gamma$ olan en küçük kütleli bir integral akım olsun. *Hardt ve Simon, $T$'nin $\Gamma$ üzerinde hiçbir tekil noktası olmadığını ispatladı* [@hardtsimon1979]. $\Gamma$ üzerindeki regüler noktalar iki türlüdür. *Tek yanlı* bir noktada $T$, noktanın yakınında, sınırı $\Gamma$ olan pürüzsüz bir hiperyüzeydir. *İki yanlı* bir noktada $\Gamma$, pürüzsüz bir hiperyüzeyin içinde bulunur; bu hiperyüzeyin $\Gamma$'nın iki yanındaki katlılıkları farklıdır. Bir düzlemde aynı yönlendirmeye sahip eş merkezli iki çember için $T$, iki diskin toplamıdır ve iç çember üzerindeki yoğunluk $\frac32$'dir. Daha yüksek koboyut için derlemeler ve sonuçlar [@delellisdephilippishirschmassaccesi2023] kaynağındadır.

::: check chk:mnsr-almost
1. $E$ hemen hemen en küçükleyen olsun. Tümleyeni de öyle midir?
2. @prop:mnsr-volume ispatı neden iki yuvara, $B_1$ ve $B_2$'ye, ihtiyaç duyar?
3. Düzlemde hemen hemen en küçükleyen bir kümenin sınırının köşesi olabilir mi?
:::
