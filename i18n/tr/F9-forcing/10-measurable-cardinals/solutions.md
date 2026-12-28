---
title: Çözümler
source: content/F9-forcing/10-measurable-cardinals/solutions.md
source_hash: "ec5adf6f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:msbl-opening
1. $B \subseteq T$ için $m'(B) = m(f^{-1}(B))$ olsun. Ters görüntüler ayrık birleşimleri korur, bu yüzden özellik 3 doğrudur. Özellik 2, $f$ üzerindeki varsayımdır ve $m'(T) = m(S) = 1$.
2. İlk adımda başarısız olur: $A_n \in U$, $5 > n$ demektir, bu yüzden $n \ge 5$ için $A_n \notin U$. Hatta bu $U$ bütün kesişimler altında kapalıdır. İki fonksiyon, ancak ve ancak $5$'teki değerleri aynı ise $U$'daki bir küme üzerinde eşittir. $f_n(5) = \max(5 - n, 0)$ olduğundan, $n \ge 5$ olan $f_n$ fonksiyonları böyle bir küme üzerinde eşittir.
3. Aksi hâlde her $S \setminus g^{-1}(\{n\})$ kümesi $U$'dadır. Bunların kesişimi boştur ve o da $U$'da olurdu.
:::

::: answer chk:msbl-measurable
1. Evet. $0$'ı içeren kümelerin her kesişimi $0$'ı içerir. Demek ki “temel olmayan” sözü olmasaydı her sayılamaz kardinal ölçülebilir olurdu.
2. En az bir $B_n$ büyüktür, çünkü ölçüsü $0$ olan sayılabilir sayıda kümenin birleşiminin ölçüsü $0$'dır. Kümeler ikişer ikişer ayrıksa, yalnız biri büyüktür. Değilse, birçoğu büyük olabilir.
3. Her $\xi < \kappa$ için $\kappa \setminus \{\xi\}$ kümesi $U$'dadır. Bunlar $\kappa < \kappa^+$ tane kümedir ve kesişimleri boştur.
4. Başarısız olmaz. $2^\omega \ge \omega_1$ eşitsizliği vardır ve $\omega$ tane $A_\alpha$ kümesinin kesişimi büyüktür, çünkü $U$, $\aleph_1$-tamdır. Demek ki $\omega_1$ üzerinde temel olmayan $\aleph_1$-tam ultrafiltre yoktur. Bu, @thm:club-ulam için ikinci bir ispattır.
:::

::: answer chk:msbl-normal
1. $f$ altındaki ters görüntüler kesişimleri korur, bu yüzden $D$, $\kappa$-tamdır. Her $f^{-1}(\{\gamma\})$ kümesinin en çok bir elemanı vardır, bu yüzden $D$ temel değildir. Ardıl ordinallerin kümesi $D$'dedir. $g(\alpha + 1) = \alpha$ ve diğer $\xi$'ler için $g(\xi) = 0$ olsun. O zaman $D$'deki bir küme üzerinde $g(\xi) < \xi$ olur. Ama $g$ her $\gamma$ değerini yalnızca bir ardılda alır, bu yüzden $D$'deki hiçbir küme üzerinde sabit değildir.
2. Büyük bir küme üzerinde birim fonksiyon. $g <_U \mathrm{id}$ ise $g$ büyük bir küme üzerinde sabittir, bu yüzden $g \notin \mathcal{F}$. Demek ki birim fonksiyon $\mathcal{F}$'de bir en küçük fonksiyondur. $h$ böyle başka bir fonksiyonsa, ne $h <_U \mathrm{id}$ ne de $\mathrm{id} <_U h$ doğrudur, dolayısıyla $h =_U \mathrm{id}$.
3. Başlangıçta: $\omega_1$ ölçülebilir değildir, bu yüzden üzerinde normal ultrafiltre yoktur. Yine de her $\alpha$ için tek renkli, sayılamaz bir $H_\alpha$ kümesi seçebiliriz. Ama sayılamaz kümelerin köşegen kesişimi $\{0\}$ olabilir.
4. Renklerin sayısı $\kappa$'dan azsa, sonsuz sayıda renk olabilir. $\kappa$ renkle teorem yanlıştır. Yalnızca $\kappa$ tane ikili vardır, bu yüzden her ikiliye farklı bir renk verebiliriz. O zaman üç noktalı hiçbir küme homojen olmaz.
:::

::: answer chk:msbl-ultrapower
1. $[c_\emptyset]$ elemanı. Bunun $=_U$ için sınıfı, $\{s : f(s) = \emptyset\} \in U$ olan bütün $f$'lerden oluşur. Büyük bir kümenin dışında böyle bir $f$ herhangi değerler alabilir.
2. “$z = \{x, y\}$” formülü her $s$'de $f(s), a(s), b(s)$ için doğrudur. @thm:msbl-los gereğince $M$'de $[f], [a], [b]$ için doğrudur. $M$ geçişken olduğundan, formül $\mathbf{V}$'de de doğrudur.
3. $\neg \varphi$ adımında. Bir filtre için $A \notin U$, $S \setminus A \in U$ olmasını gerektirmez.
4. $([f_n])_{n \in \omega}$ dizisi $\mathbf{V}$'de vardır. Cümle yalnızca, hiçbir *ultrakuvvet elemanının* böyle bir dizinin tanımını sağlamadığını söyler. Demek ki $\operatorname{Ult}(\mathbf{V}, U)$'nun hiçbir elemanı bu diziyi temsil etmez.
:::

::: answer chk:msbl-embedding
1. $\alpha < \kappa$ için $\alpha = j(\alpha)$ olur ve $j(\alpha) \in j(X)$ ancak ve ancak $\alpha \in X$ ise doğrudur. $X \subseteq \beta < \kappa$ ise $j(X) \subseteq j(\beta) = \beta$. Demek ki $j(X) = X$.
2. $\kappa = [\mathrm{id}]$ olduğundan, $\xi \mapsto \xi + 1$ fonksiyonu $\kappa + 1$'i, $\xi \mapsto 2^{|\xi|}$ fonksiyonu da $(2^\kappa)^M$'yi temsil eder. Bu, @thm:msbl-los teoreminin bu ordinallerin tanımlarına uygulanmasıdır.
3. Hayır. $j(\alpha) = \alpha$ değerlerinin supremumu $\kappa$'dır ve $\kappa < j(\kappa)$.
4. Hayır. Sayıların ve $\omega$'nın $\Delta_0$ tanımları vardır, bu yüzden $j(n) = n$ ve $j(\omega) = \omega$. Demek ki $\kappa > \omega$ olur ve @thm:msbl-embedding madde 2 gereğince $\kappa$ ölçülebilirdir. O zaman erişilemezdir, $\omega_1$ ise erişilemez değildir.
:::

::: answer chk:msbl-scott
1. Sonunda. Yine $M = \mathbf{V}$ elde ederiz ve $\kappa$ ile $j(\kappa)$'nın her ikisi de ölçülebilirdir. Ama iki farklı ölçülebilir kardinal bir çelişki değildir. Herhangi bir $\kappa$ için bunun yerine $U \notin M$ olgusunu kullanabiliriz.
2. Evet, örneğin $N = \mathbf{L}$. Ölçülebilir kardinaller tutarlıysa, bunun tersi yöndeki durum da olabilir. $\kappa$, $N = \mathbf{L}[U]$'da ölçülebilir olsun (@exr:msbl-l-of-u) ve $\mathbf{V} = N[G]$ olsun; burada $G$, $\kappa$'yı sayılabilir yapar. O zaman $U \cap N$'yi ve $G$'yi kodlayan bir $A$ kümesi için, $\mathbf{V} = \mathbf{L}[A]$ olur. $\mathbf{V}$'deki ölçülebilir bir $\mu$, $\kappa$'nın üstündedir, bu yüzden $A \in V_\mu$. Bu, @ex:msbl-l-of-real ile çelişir.
3. Tam da $U$'su temel olanlar. @thm:msbl-ultrapower-wf gereğince $U$ ultrafiltresi sayılabilir tam olmalıdır. Temel olmayan bir ultrafiltre, @prop:msbl-least gereğince ölçülebilir bir kardinal verirdi.
:::

::: answer chk:msbl-reals-of-l
1. Sayılabilir bir $X$'in çöküşü, sayılabilir bir $\beta$ ile $L_\beta$'dır. İspatın son adımı her $x \in P$'yi $\pi(y)$ olarak yazar ve bunun için çöküş $L_\kappa$'nın tamamı olmalıdır. Demek ki $|X| = \kappa$ olması gerekir.
2. Hayır. $B$'nin çöküşü $L_\kappa$'dır, bu yüzden $B$, $\kappa$ tane ordinal içerir. İspatta $\kappa$ renk olurdu, @thm:msbl-rowbottom ise daha azını gerektirir.
3. Evet. @thm:msbl-silver gereğince $\mathbf{L}$'de erişilemezdir. $\mathbf{V}$'nin $\aleph_0, \aleph_1, \aleph_2, \dots$ dizisi onda kofinaldir ve bu dizi $\mathbf{L}$'nin bir elemanı değildir.
:::

::: answer chk:msbl-hierarchy
1. Bu kısmi sıralı kümenin $\kappa$ elemanı vardır. Demek ki $\kappa$, $\kappa$ tane $A^0_r \cup A^1_r$ kümesinin birleşimidir ve bunların hepsinin ölçüsü $0$ olabilir. Aslında $\kappa$, $M[G]$'de sayılabilirdir.
2. Önce @cor:msbl-ch içindeki teori 1 için kullanılan kısmi sıralı kümeyle CH'yi zorlayın. Yeni modelde $\kappa$ ölçülebilirdir ve $n \ge 1$ için $\aleph_n^{\aleph_0} = \aleph_n$ olur. Sonra $\aleph_n < \kappa$ elemanı olan $\operatorname{Fn}(\omega_n \times \omega, 2)$ ile zorlayın. @thm:cnch-continuum gereğince $2^{\aleph_0} = \aleph_n$ elde ederiz ve $\kappa$ hâlâ ölçülebilirdir.
3. $V_{\kappa + 2} \subseteq M$ olmak üzere $j : \mathbf{V} \to M$ alalım ve $U$, $\kappa$ üzerinde temel olmayan $\kappa$-tam bir ultrafiltre olsun. O zaman $U \in V_{\kappa + 2}$ olur, bu yüzden $U \in M$ ve $\kappa$, $M$'de ölçülebilirdir. Demek ki “$j(\kappa)$'nın altında ölçülebilir bir kardinal vardır” önermesi $M$'de doğrudur. Elemanterlik gereğince $\kappa$'nın altında da bir tane vardır.
4. $\lambda = \kappa$ için, @prop:msbl-closure gereğince her iki koşulu da sağlar. $\lambda = \kappa^+$ için sağlamaz. $\alpha < \kappa^+$ için $j(\alpha)$'ların dizisinin $M$'de olduğunu varsayalım. Bu dizi $j(\kappa^+)$'da kofinaldir, çünkü $\kappa$'dan $\kappa^+$'ya bir fonksiyon sınırlıdır. Demek ki $j(\kappa^+)$'nın $M$'deki kofinalitesi en çok $\kappa^+ < j(\kappa^+)$'dır. Ama $j(\kappa^+)$, $M$'de düzenlidir.
:::

::: answer chk:msbl-computing
1. $a = 1$ için kırmızıda $2, 4, 6, 8$, mavide $3, 5, 7$ vardır, bu yüzden $H_1 = \{2, 4, 6, 8\}$. Buradan sonra bütün ikililer mavidir. Liste $1$ (kırmızı), $2$, $4$, $6$ (mavi), $8$ (serbest) biçimindedir ve sonuç $\{2, 4, 6, 8\}$ kümesidir. Bu küme olabildiğince büyüktür: mavi bir kümede yalnızca çift sayılar ya da yalnızca tek sayılar vardır. Kırmızı bir kümede en çok bir çift ve bir tek sayı vardır.
2. Büyüklükler $100, 33, 11, 4, 1, 0$'dır. Demek ki $t(100) = 5$ ve $h(100) = 1 + \lceil 4 / 3 \rceil = 3$.
3. $t(6) = 3$ ve $h(6) = 2$ verir, yani yalnızca iki nokta. Sınır, gerçek durumdan daha zayıftır.
:::

## Alıştırmalar

::: solution exr:msbl-principal
Bütün $A_i$ kümeleri $a$'yı içeriyorsa, kümelerin sayısı ne olursa olsun $\bigcap_i A_i$ de $a$'yı içerir. Tersine $\mu > 2^{|S|}$ olsun. O zaman $U$'daki *bütün* kümelerin $A$ kesişimi $U$'dadır, bu yüzden bir $a$ elemanı vardır. $S \setminus \{a\}$ kümesi $A$'yı kapsamaz, bu yüzden $U$'da değildir. Dolayısıyla $\{a\} \in U$ olur ve $U$ temeldir.
:::

::: solution exr:msbl-small-unions
Bir $N$ kümesinin ölçüsü, ancak ve ancak $S \setminus N \in U$ ise $0$'dır. De Morgan yasası gereğince $S \setminus \bigcup_i N_i = \bigcap_i (S \setminus N_i)$. Demek ki $N_i$ kümelerinin birleşimleri hakkındaki önerme, bunların tümleyenlerinin kesişimleri hakkındaki önermedir.

$S$, $\mu$'den az sayıda parçaya bölünmüş olsun. Hepsinin ölçüsü $0$ olsaydı, $S$'nin ölçüsü $0$ olurdu. Demek ki bir parça büyüktür. İki büyük parçanın kesişimi $\emptyset \in U$ olurdu.
:::

::: solution exr:msbl-omega
$\omega$ üzerinde temel olmayan bir ultrafiltre vardır (@thm:club-ultrafilter-exists) ve her ultrafiltre, $\omega$'dan az sayıda kümenin kesişimleri altında kapalıdır. Demek ki yalnızca “sayılamaz” koşulu sağlanmaz. İspatın her iki kısmı da $\omega$ için doğrudur: sonlu kümelerin sonlu bir birleşimi sonludur ve $n < \omega$ için $2^n < \omega$.

Böyle bir ultrafiltre yoktur. $n > 0$ için $f(n) = n - 1$ ve $f(0) = 0$ olsun. O zaman büyük bir küme üzerinde $f(n) < n$ olur. Ama $f$ her değeri en çok iki kez alır ve sonlu kümelerin ölçüsü $0$'dır.
:::

::: solution exr:msbl-not-moved
$f$ fonksiyonu $\kappa$'yı en çok $\omega_5 < \kappa$ parçaya böler. Demek ki büyük bir küme üzerinde sabit bir $\beta$ değeri vardır ve $[f] = [c_\beta] = j(\beta) = \beta$. @prop:msbl-identity gereğince $j(\omega) = \omega$ ve $j(\omega_5) = \omega_5$. Elemanterlik gereğince $j(\{3, \omega\}) = \{j(3), j(\omega)\} = \{3, \omega\}$. Yine elemanterlik gereğince $j(\kappa + \alpha) = j(\kappa) + j(\alpha)$ ve $j(\alpha) = \alpha$.
:::

::: solution exr:msbl-small-sets
Her $\{a\}$ kümesinin ölçüsü $0$'dır, çünkü $U$ temel değildir. $A$ kümesi bu türden $|A| < \kappa$ tane kümenin birleşimidir. Demek ki @exr:msbl-small-unions gereğince ölçüsü $0$'dır.

Örnek için $\kappa$ üzerinde temel olmayan $\kappa$-tam bir $D$ ultrafiltresi alın ve $U = \{A \subseteq \kappa^+ : A \cap \kappa \in D\}$ olsun. Bu, $D$'nin $\kappa$'nın $\kappa^+$ içine kapsama dönüşümü altındaki görüntüsüdür. Demek ki $\kappa$-tamdır ve temel değildir; $\kappa$'nın kendisi de onda büyük bir kümedir.
:::

::: solution exr:msbl-club
$\sup \emptyset = 0$ olmak üzere $f(\xi) = \sup(C \cap \xi)$ olsun. $\xi \notin C$ ve $\xi > 0$ olsun. O zaman $f(\xi) < \xi$ olur, çünkü $C$ kapalıdır. $C \notin U$ olduğunu varsayalım. O zaman $C$'den ayrık olan büyük bir $A$ kümesi üzerinde $f(\xi) < \xi$ olur. Demek ki $f$'nin büyük bir $B \subseteq A$ üzerinde sabit bir $\gamma$ değeri vardır. $\delta$, $C$'nin $\gamma$'nın üstündeki bir elemanı olsun. $\xi > \delta$ için $f(\xi) \ge \delta > \gamma$ olur, bu yüzden $B \subseteq \delta + 1$. Bu kümenin $\kappa$'dan az elemanı vardır, bu bir çelişkidir.

Gömme ile: elemanterlik gereğince $j(C)$, $j(\kappa)$'da kapalıdır. $j(C) \cap \kappa = C$ olur ve bu, $\kappa$'da sınırsızdır. Demek ki $\kappa \in j(C)$. $U$ normal olduğundan $\kappa = [\mathrm{id}]$ olur ve @prop:msbl-identity madde 3, $C \in U$ olduğunu verir.
:::

::: solution exr:msbl-regular-cardinals
Bir $\alpha > 0$ ordinali, ancak ve ancak $\operatorname{cf} \alpha = \alpha$ ve $\alpha > 1$ ise sonsuz bir düzenli kardinaldir. İddianın yanlış olduğunu varsayalım. O zaman büyük bir küme üzerinde $\operatorname{cf} \alpha < \alpha$ olur. Demek ki öyle bir $\gamma < \kappa$ ve büyük bir $A$ vardır ki bütün $\alpha \in A$ için $\operatorname{cf} \alpha = \gamma$ olur.

$\alpha \in A$ için öyle bir $c_\alpha : \gamma \to \alpha$ seçin ki $\alpha$, bütün $c_\alpha(\delta)$'ların üstündeki en küçük ordinal olsun. Her $\delta < \gamma$ için $\alpha \mapsto c_\alpha(\delta)$ dönüşümü $A$ üzerinde birim fonksiyonun altındadır. Demek ki büyük bir $A_\delta \subseteq A$ kümesi üzerinde sabit bir $e(\delta)$ değeri vardır. $\gamma < \kappa$ tane $A_\delta$ kümesinin kesişimi büyüktür. Ama bu kesişimdeki her $\alpha$, bütün $e(\delta)$'ların üstündeki en küçük ordinaldir. Demek ki kesişimin en çok bir elemanı vardır, bu bir çelişkidir.
:::

::: solution exr:msbl-gch
$U$, $\kappa$ üzerinde, $U$'daki bir küme üzerinde $2^\alpha = \alpha^+$ olacak şekilde normal bir ultrafiltre olsun. Eşitlik her sonsuz $\alpha < \kappa$ kardinali için doğruysa, her normal ultrafiltre bu özelliği taşır, çünkü @prop:msbl-many-inaccessibles gereğince $\kappa$'nın altındaki sonsuz kardinaller ultrafiltrede bir küme oluşturur. $\kappa = [\mathrm{id}]$ olduğundan, @thm:msbl-los gereğince $2^\kappa = \kappa^+$ cümlesi $M$'de doğrudur. Demek ki $M$'de $\mathcal{P}(\kappa)$'dan $(\kappa^+)^M$'ye birebir örten bir fonksiyon vardır. @prop:msbl-closure gereğince $M$, $\kappa$'nın bütün alt kümelerini içerir. $\mathbf{V}$'nin $\kappa^+$ kardinali $M$'de de bir kardinaldir, bu yüzden $(\kappa^+)^M \le \kappa^+$. Dolayısıyla $\mathbf{V}$'de $2^\kappa \le \kappa^+$ olur.
:::

::: solution exr:msbl-v-kappa
@lem:msbl-critical madde 3 gereğince her $x \in V_\kappa$ için $x = j(x) \in M$ olur. Rank mutlaktır, bu yüzden $V_\kappa = (V_\kappa)^M \in M$. $X \subseteq V_\kappa$ olsun. $x \in V_\kappa$ için $x \in X$, ancak ve ancak $x = j(x) \in j(X)$ ise doğrudur. Demek ki $X = j(X) \cap V_\kappa$ olur ve bu küme $M$'dedir. Dolayısıyla $V_{\kappa + 1} \subseteq M$.

$U$ ultrafiltresi $\kappa$'nın alt kümelerinden oluşan bir kümedir, bu yüzden $U \in V_{\kappa + 2}$. @prop:msbl-closure madde 3 gereğince $U \notin M$.
:::

::: solution exr:msbl-principal-ult
$f =_U g$ ancak ve ancak $f(a) = g(a)$ ise, $f \in_U g$ de ancak ve ancak $f(a) \in g(a)$ ise doğrudur. Demek ki $[f] \mapsto f(a)$ iyi tanımlı ve birebirdir, bağıntıları da her iki yönde korur. Her $x$ kümesi, $c_x$'in $a$'daki değeridir. Demek ki dönüşüm, geçişken $\mathbf{V}$ sınıfına örten bir izomorfizmadır. @thm:msbl-ultrapower-wf içindeki biriciklik gereğince bu dönüşüm çöküştür. Demek ki $M = \mathbf{V}$ ve $j(x) = c_x(a) = x$.
:::

::: solution exr:msbl-limits
$U$ normal olsun. @prop:msbl-many-inaccessibles önermesinin ispatı gereğince $\mathbf{V}$'nin her erişilemez kardinali $M$'de erişilemezdir. Bunlardan $\kappa$'nın altında $\kappa$ tane vardır. Demek ki “$\kappa$, erişilemez kardinallerin erişilemez bir limitidir” önermesi $M$'de doğrudur. $\kappa = [\mathrm{id}]$ olduğundan, bu özelliği taşıyan $\alpha < \kappa$'ların $A$ kümesi $U$'dadır. Demek ki $\kappa$ elemanı vardır.

Her $\alpha \in A$ aynı özelliği $M$'de taşır ve $A$, $\kappa$'da sınırsızdır. Demek ki $\kappa$, $M$'de bu yeni türden kardinallerin erişilemez bir limitidir. Önceki gibi, $\alpha < \kappa$'lardan oluşan büyük bir küme bu özelliği taşır.
:::

::: solution exr:msbl-tree-property
$T$'nin, her birinde $\kappa$'dan az düğüm bulunan $\kappa$ düzeyi olduğundan $|T| = \kappa$. Demek ki $T$ kümesi üzerinde temel olmayan $\kappa$-tam bir $U$ ultrafiltresi vardır. $\alpha < \kappa$ olsun. $\alpha$'ya kadar olan düzeylerin düğümleri $\kappa$'dan az elemanlı bir küme oluşturur, çünkü $\kappa$ düzenlidir. Demek ki $\alpha$ düzeyinin üstündeki düğümlerin kümesi büyüktür. Bunların her biri, $\alpha$ düzeyinin tek bir düğümünün üstündedir. Bu, büyük bir kümeyi $\kappa$'dan az sayıda parçaya böler. Demek ki $\alpha$ düzeyinde, $B_\alpha = \{y \in T : x_\alpha < y\}$ büyük olacak şekilde tek bir $x_\alpha$ vardır.

$\alpha < \beta$ olsun. $B_\alpha \cap B_\beta$ kümesi büyüktür, bu yüzden bir $y$ elemanı vardır. $y$'nin altındaki düğümler tam sıralıdır, $x_\alpha$ ve $x_\beta$ da bunlardan ikisidir. Demek ki $x_\alpha < x_\beta$. Dolayısıyla $x_\alpha$ düğümleri, her düzeyle kesişen bir dal oluşturur.
:::

::: solution exr:msbl-iterate
1. Önerme “$U$, $\kappa$ üzerinde temel olmayan $\kappa$-tam bir ultrafiltredir” biçimindedir ve ona $j$'yi uygularız. Demek ki $M$'deki @prop:msbl-identity, $\operatorname{crit}(k) = j(\kappa)$ olduğunu söyler.
2. $\mathbf{V}$'de $j(x)$ kümesi bir $\chi(U, x)$ formülünün değeridir: “$U$ ile alınan ultrakuvvetin $[c_x]$ elemanı”. Elemanterlik gereğince $j(j(x))$, $\chi$'nin $M$'de $j(U)$ ve $j(x)$ için değeridir ve bu $k(j(x))$'tir.

   $M$ sınıfı bir $\mu(U, \cdot)$ formülüyle tanımlanır. $M$'de aynı formül $j(U)$ ile $N$'yi tanımlar. $a \in M$ olsun ve $\varphi$ bir formül olsun. O zaman “$\varphi^M(a)$”, $U$ ve $a$ hakkında bir önermedir. Elemanterlik gereğince bu, ancak ve ancak $\varphi^N(j(a))$ doğru ise doğrudur. Demek ki $j \restriction M$, $N$'ye bir elemanter gömmedir. İki dönüşüm farklıdır: $\kappa < j(\kappa) = \operatorname{crit}(k)$ olduğundan $k(\kappa) = \kappa$, ama $j(\kappa) > \kappa$.
3. $X \subseteq \kappa \times \kappa$ için $X_\alpha = \{\beta : (\alpha, \beta) \in X\}$ olsun. $X \notin U^2$ ise büyük bir küme üzerinde $X_\alpha \notin U$ olur. Bu $\alpha$'lar için $X$'in tümleyeninin $\alpha$'daki parçası büyüktür, bu yüzden tümleyen $U^2$'dedir. $U^2$'deki $\kappa$'dan az sayıda küme için, $\alpha$'lardan oluşan büyük bir küme hepsi için iyidir. Bu $\alpha$'lar için $\alpha$'daki parçaların kesişimi büyüktür. Demek ki $U^2$, $\kappa$-tam bir ultrafiltredir. Tek ikilili bir küme onda değildir.

   $\kappa \times \kappa$ üzerindeki bir $f$ fonksiyonu için $F(\alpha)$, $\kappa$ üzerindeki $\beta \mapsto f(\alpha, \beta)$ fonksiyonu olsun. O zaman $[F]$, $M$'de tanım kümesi $j(\kappa)$ olan bir fonksiyondur, bu yüzden $N$'nin bir $e(f)$ elemanını temsil eder. $U$ için @thm:msbl-los gereğince şu doğrudur:
   $$ \{\beta < j(\kappa) : [F](\beta) \in [G](\beta)\} \in j(U) \iff \{\alpha : \{\beta : f(\alpha, \beta) \in g(\alpha, \beta)\} \in U\} \in U . $$
   Demek ki $e(f) \in e(g)$, ancak ve ancak $f \in_{U^2} g$ ise doğrudur ve aynısı eşitlik için de geçerlidir. $M$'de tanım kümesi $j(\kappa)$ olan her fonksiyon, değerleri $\kappa$ tanım kümeli fonksiyonlar olan en az bir $F$ için $[F]$'dir. Demek ki $e$, $U^2$ ile alınan ultrakuvvetten $N$'ye bir izomorfizma verir. Değeri $x$ olan sabit fonksiyon için $[F]$ fonksiyonu, değeri $j(x)$ olan sabit fonksiyondur. Demek ki $k(j(x))$'i temsil eder.
:::

::: solution exr:msbl-l-of-u
1. $A = U$ ile @thm:cstr-l-of-a madde 1 gereğince $U \cap \mathbf{L}[U] \in \mathbf{L}[U]$ olur ve $\mathbf{L}[U]$, ZFC'nin bir iç modelidir. Tanımı orada kontrol ederiz. $\kappa$, $\mathbf{V}$'de sayılamaz bir kardinaldir, bu yüzden $\mathbf{L}[U]$'da da öyledir. $\mathbf{L}[U]$'daki $X \subseteq \kappa$ için $X$ ile $\kappa \setminus X$'ten yalnız biri $U$'dadır ve her ikisi de $\mathbf{L}[U]$'dadır. Tek elemanlı hiçbir küme $W$'de değildir. $W$'deki $\kappa$'dan az sayıda kümeden oluşan bir aile $\mathbf{L}[U]$'nun bir elemanıysa, kesişimi $\mathbf{L}[U]$'da ve $U$'dadır. Demek ki $W$'dedir. $f \in \mathbf{L}[U]$, $W$'deki bir küme üzerinde birim fonksiyonun altındaysa, $\{\alpha : f(\alpha) = \gamma\} \in U$ olan bir $\gamma$ vardır. Bu küme $\mathbf{L}[U]$'dadır, bu yüzden $W$'dedir.
2. $W \in \mathbf{L}[U]$ olduğundan, @thm:cstr-l-of-a içindeki ikinci iddia gereğince $\mathbf{L}[W] \subseteq \mathbf{L}[U]$. Tersine $U \cap \mathbf{L}[W] = W \cap \mathbf{L}[W]$ olur, çünkü $\mathbf{L}[W] \subseteq \mathbf{L}[U]$. Bu küme $\mathbf{L}[W]$'dedir. Demek ki aynı iddia $N = \mathbf{L}[W]$ için $\mathbf{L}[U] \subseteq \mathbf{L}[W]$ verir. $\mathbf{L}[W]$'nin aşamaları, $W$'yi içeren $\mathbf{L}[U]$ iç modelinde aynıdır. Demek ki orada $\mathbf{V} = \mathbf{L}[W]$ doğrudur.
:::

::: solution exr:msbl-real-valued
1. $A$ bir atom değildir, bu yüzden $0 < m(B) < m(A)$ olan bir $B \subseteq A$ vardır. $B$ ile $A \setminus B$'den birinin ölçüsü pozitif ve en çok $m(A) / 2$'dir. Bunu, ölçü $\varepsilon$'dan küçük olana kadar tekrarlarız.
2. $a = m(A)$ olsun. $B_0, \dots, B_{n - 1}$, $A$'nın toplam ölçüsü $b_n \le a / 2$ olan ayrık alt kümeleri olsun. $s_n$, $m(B) \le a / 2 - b_n$ olan bütün $B \subseteq A \setminus (B_0 \cup \dots \cup B_{n - 1})$ için $m(B)$'nin supremumu olsun. Böyle bir $B_n$'yi $m(B_n) \ge s_n / 2$ olacak şekilde seçin. $B$, bütün $B_n$'lerin birleşimi olsun. O zaman $m(B) \le a / 2$. $m(B) < a / 2$ olduğunu varsayalım. Madde 1 gereğince $0 < m(C) < a / 2 - m(B)$ olan bir $C \subseteq A \setminus B$ vardır. $C$ kümesi her adımda seçilebilirdi, bu yüzden bütün $n$'ler için $m(B_n) \ge m(C) / 2$. O zaman $m(B_n)$'lerin toplamı sonsuzdur, bu bir çelişkidir.
3. Madde 2 gereğince sıfırlardan ve birlerden oluşan bütün sonlu $w$ dizileri için öyle $S_w$ kümeleri vardır ki $S_w$, $S_{w0}$ ile $S_{w1}$'in ayrık birleşimidir ve $w$'nin uzunluğu $n$ ise $m(S_w) = 2^{-n}$ olur. Her $s \in S$ sonsuz bir basamak dizisi belirler. $\varphi(s)$, ikilik basamakları bunlar olan sayı olsun. Ters görüntüler ayrık birleşimleri korur, bu yüzden $\nu$ özellik 3'ü taşır. Bir $x$ noktası $[i / 2^n, (i + 1) / 2^n]$ aralıklarının en çok ikisindedir. Demek ki $\varphi^{-1}(\{x\})$, $w$'nin uzunluğu $n$ olmak üzere en çok iki $S_w$ kümesinin birleşiminin içindedir ve her $n$ için $\nu(\{x\}) \le 2 \cdot 2^{-n}$ olur. Demek ki $\nu(\{x\}) = 0$.

   $2^n$ aralığın her birinin $\nu$ ölçüsü en az $2^{-n}$'dir. Yalnızca uç noktaları ortaktır, bu yüzden ölçülerin toplamı $1$'dir ve her biri $2^{-n}$'dir. Demek ki $\nu$ ile Lebesgue ölçüsü bu aralıklarda, dolayısıyla bütün Borel kümelerinde eşittir. Lebesgue ölçüsü $0$ olan bir küme, ölçüsü $0$ olan bir Borel kümesinin içindedir. Demek ki $\nu$, bütün Lebesgue ölçülebilir kümelerde Lebesgue ölçüsüne eşittir.
4. $m$, $\omega_1$ üzerinde böyle bir fonksiyon olsun. Sayılabilir kümelerin ölçüsü $0$'dır. Her $\xi < \omega_1$ için, $n \in \omega$ olmak üzere $A_{n, \xi}$ kümeleri ayrıktır ve birleşimleri $\{\beta : \beta > \xi\}$'nin ölçüsü $1$'dir. Demek ki $m(A_{n(\xi), \xi}) > 0$ olan bir $n(\xi)$ vardır. Tek bir $n$ sayısı, sayılamaz sayıda $\xi$ için $n(\xi)$'dir. Bu $\xi$'ler için $A_{n, \xi}$ kümeleri ikişer ikişer ayrıktır, çünkü her $f_\beta$ birebirdir. En az bir $i$ için bunların sonsuz tanesinin ölçüsü $1 / i$'nin üstündedir. Bu, $m(\omega_1) = 1$ ile çelişir.

   Madde 3'teki gibi bir $\nu$ ölçüsü varsa CH yanlıştır. CH altında $[0, 1]$'den $\omega_1$'e birebir örten bir fonksiyon vardır ve bu fonksiyon $\nu$'yü $\omega_1$'e taşırdı.
:::

::: solution exr:msbl-kunen
1. @thm:msbl-embedding gereğince $\kappa_0$ ölçülebilir bir kardinaldir. Elemanterlik gereğince her $\kappa_n$ bir kardinaldir ve $\kappa_0 < \kappa_1$ olduğundan $\kappa_n < \kappa_{n + 1}$ olur. Demek ki $\lambda$ bir kardinaldir. $s = (\kappa_n)_{n \in \omega}$ dizisi, $j$'li bir formül için yerine koyma aksiyomu gereğince bir kümedir. Elemanterlik gereğince $j(s)$, tanım kümesi $\omega$ ve değerleri $j(s)(n) = j(\kappa_n) = \kappa_{n + 1}$ olan bir dizidir. Supremumu $j(\lambda)$'dır ve aynı zamanda $\lambda$'dır. Demek ki $j(\lambda) = \lambda$ ve $j(\lambda^+) = j(\lambda)^+ = \lambda^+$.
2. $S$ kümesi durağandır: bir club'ın ilk $\omega$ elemanının supremumu hem club'da hem $S$'dedir. Her $\beta < \lambda^+$ için seçim aksiyomu birebir bir $f_\beta$ fonksiyonu verir. $A_{\eta, \xi} = \{\beta \in S : \beta > \xi, \ f_\beta(\xi) = \eta\}$ olsun. Sabit tutulan bir $\xi$ için $\lambda$ tane $A_{\eta, \xi}$ kümesi, durağan olan $S \setminus (\xi + 1)$'i örter. Bunların hiçbiri durağan olmasaydı, $\lambda$ tane club $S \setminus (\xi + 1)$'in durağan olmadığını gösterirdi. Demek ki $A_{\eta(\xi), \xi}$ durağan olacak şekilde bir $\eta(\xi)$ vardır. $\lambda^+$ düzenli olduğundan, tek bir $\eta$, $\lambda^+$ tane $\xi$ için $\eta(\xi)$'dir. Bu türden farklı $\xi$'ler için $A_{\eta, \xi}$ kümeleri ayrıktır, çünkü $f_\beta$ birebirdir. Bunlardan $\kappa_0$ tanesini alın ve $S$'nin geri kalanını bunlardan birine ekleyin.
3. $S$ kümesi $\lambda^+$'dan tanımlanır ve $j(\lambda^+) = \lambda^+$. Demek ki $j(S) = S$. Şimdi $j$'yi “$(S_\alpha)_{\alpha < \kappa_0}$, $\lambda^+$'nın ikişer ikişer ayrık durağan alt kümelerinden oluşan ve birleşimi $S$ olan bir dizidir” önermesine uygulayın. Yeni dizinin $j(\alpha)$'daki değeri $j(S_\alpha)$'dır ve $\alpha < \kappa_0$ için $j(\alpha) = \alpha$.
4. $C$, her $\beta < \alpha$ için $j(\beta) < \alpha$ olan bütün $\alpha < \lambda^+$ limit ordinallerinin kümesi olsun. $j$'nin $\lambda^+$'ya kısıtlaması $\lambda^+$'dan $\lambda^+$'ya bir fonksiyondur ve yerine koyma aksiyomu gereğince bir kümedir. Demek ki $\lambda^+$'dan $\lambda^+$'ya her fonksiyon için olduğu gibi, $C$ bir club'dır. $\beta \in C \cap S$ olsun. Supremumu $\beta$ olan bir $(\beta_n)_{n \in \omega}$ dizisi vardır. Elemanterlik gereğince $j(\beta)$, $j(\beta_n)$'lerin supremumudur. Bunlar $\beta$'dan küçüktür, bu yüzden $j(\beta) \le \beta$. Dolayısıyla $j(\beta) = \beta$.
5. $T_{\kappa_0}$ durağandır, bu yüzden bir $\beta \in C \cap T_{\kappa_0}$ vardır. Bu $\beta$, $S$'dedir, dolayısıyla en az bir $\alpha < \kappa_0$ için $\beta \in S_\alpha$. O zaman $\beta = j(\beta) \in j(S_\alpha) = T_\alpha$. Ama $T_\alpha$ ile $T_{\kappa_0}$ ayrıktır, bu bir çelişkidir.

   Seçim aksiyomu birebir $f_\beta$ fonksiyonlarını ve $S_\alpha$ kümelerini verdi; $\lambda^+$'yı düzenli yapan da odur. Bir $M$ sınıfına gömme için $T_{\kappa_0}$ kümesi yalnızca $M$'de durağandır. $C$ club'ının $M$'de olması gerekmez ve o zaman son adım başarısız olur.
:::

::: solution exr:msbl-sixty
Algoritma iki kez 4 nokta, yedi kez 5 nokta ve on bir kez 6 nokta bulur. Demek ki bulduğu en büyük kümenin 6 noktası vardır. Sınır `Bound(2, 2, 60)`'tır ve değeri $h(60) = 1 + \lceil 5 / 2 \rceil = 4$'tür. `Largest` ile yapılan tam arama, boyamaların 18'i için 8 nokta, diğer ikisi için 9 nokta bulur. Demek ki algoritma kendi sınırından daha iyidir, ama en iyi kümeden hâlâ uzaktır. `TestSixty` testi bu sayıları kontrol eder.
:::

::: solution exr:msbl-lean
```lean
import Mathlib.Order.Filter.CardinalInter
import Mathlib.Order.Filter.Ultrafilter.Basic

open Cardinal Set

universe u

theorem least_complete {α : Type u} (U : Ultrafilter α)
    [CountableInterFilter (U : Filter α)] (hU : ∀ a, {a} ∉ U)
    (least : ∀ (β : Type u) (D : Ultrafilter β),
      CountableInterFilter (D : Filter β) → (∀ b, {b} ∉ D) → #α ≤ #β) :
    CardinalInterFilter (U : Filter α) #α := by
  classical
  refine ⟨fun S hS hmem ↦ ?_⟩
  by_contra hnot
  have hN : (⋂₀ S)ᶜ ∈ U := Ultrafilter.compl_mem_iff_notMem.2 hnot
  obtain ⟨s₀, h₀⟩ : S.Nonempty := by
    rw [nonempty_iff_ne_empty]
    rintro rfl
    exact hnot (by simp)
  let f : α → S := fun x ↦
    if h : ∃ s ∈ S, x ∉ s then ⟨h.choose, h.choose_spec.1⟩ else ⟨s₀, h₀⟩
  have key : ∀ x ∈ (⋂₀ S)ᶜ, x ∉ (f x : Set α) := by
    intro x hx
    have h : ∃ s ∈ S, x ∉ s := by simpa using hx
    simp only [f, dif_pos h]
    exact h.choose_spec.2
  refine absurd (least S (U.map f) ?_ fun s hs ↦ ?_) (not_le.2 hS)
  · rw [Ultrafilter.coe_map]
    infer_instance
  · have h1 : f ⁻¹' {s} ∈ U := hs
    have h2 : (s : Set α) ∈ U := hmem s s.2
    refine U.empty_notMem (Filter.mem_of_superset
      (Filter.inter_mem (Filter.inter_mem h1 h2) hN) ?_)
    rintro x ⟨⟨hx, hxs⟩, hxN⟩
    have : f x = s := hx
    exact key x hxN (this ▸ hxs)
```

`S` kümesinin `#α`'dan az elemanı vardır ve bunların hepsi `U`'dadır. Kesişimi `U`'da değilse, kesişimin tümleyeni `U`'dadır. `f` fonksiyonu bu tümleyenin her `x` noktasını, `S`'nin `x`'i içermeyen bir elemanına gönderir. `U.map f` görüntüsü, `S` üzerinde sayılabilir tam bir ultrafiltredir. Temel değildir: tümleyendeki, `f x = s` olan bir `x` noktası `s`'de değildir, ama `s` büyüktür. Demek ki `least`, `#α ≤ #S` verir, bu bir çelişkidir. İspat `hU` varsayımını hiç kullanmaz ve Lean onu kullanılmayan bir değişken olarak bildirir. İddia, temel bir `U` için de doğrudur.
:::
