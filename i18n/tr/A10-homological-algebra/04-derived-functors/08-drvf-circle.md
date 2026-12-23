---
title: "Aralık ve çember"
source: content/A10-homological-algebra/04-derived-functors/08-drvf-circle.md
source_hash: "aba0dbbf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir aralığın yüksek kohomolojisi yoktur

Şimdi sonsuz sayıda noktası olan iki uzayın kohomolojisini hesaplıyoruz. Fikir eskidir: uzayı, sınıfın üzerlerinde yok olduğu parçalara kesin ve parçaları yapıştırın.

::: theorem thm:drvf-interval (Bir aralığın kohomolojisi) {lean="none: the statement uses sheaf cohomology of a topological space as derived functors of global sections, which Mathlib does not have"}
$J \subseteq \mathbb{R}$ boş olmayan, açık, kapalı ya da yarı açık, sınırlı ya da sınırsız bir aralık olsun ve $A$ bir değişmeli grup olsun. O zaman $H^0(J, A) = A$'dır ve her $i > 0$ için $H^i(J, A) = 0$'dır.
:::

::: proof
Bir aralık bağlantılıdır, dolayısıyla üzerindeki yerel sabit fonksiyonlar sabittir ve $H^0(J, A) = A$'dır. $i > 0$ olsun.

*Kompakt aralıklar.* $J = [s, t]$ olsun. $s = t$ ise @ex:drvf-one-point örneğini kullanın. $s < t$ ve $\alpha \in H^i(J, A)$ olsun. @prop:drvf-locally-zero gereğince $J$'nin, üzerlerinde $\alpha$'nın $0$ olduğu açık kümelerle bir örtüsü vardır. $\varepsilon$ bu örtünün bir [[lebesgue-number|Lebesgue sayısı]] olsun ve adımları $\varepsilon$'dan kısa olan $s = t_0 < t_1 < \cdots < t_n = t$ noktalarını seçin. Demek ki $\alpha$ her $K_k = [t_{k-1}, t_k]$ üzerinde $0$'dır. $L_k = [t_0, t_k]$ olsun. Tümevarımla $\alpha|_{L_k} = 0$ olduğunu gösteriyoruz. $L_1 = K_1$ olduğundan $k = 1$ için bu geçerlidir. $L_k$ ve $K_{k+1}$ kapalı kümeleri $L_{k+1}$'i örter ve $t_k$ noktasında kesişir. Demek ki @prop:drvf-mayer-vietoris-closed gereğince
$$ H^{i-1}(L_k, A) \oplus H^{i-1}(K_{k+1}, A) \to H^{i-1}(\{t_k\}, A) \to H^i(L_{k+1}, A) \to H^i(L_k, A) \oplus H^i(K_{k+1}, A) $$
tamdır. İlk dönüşüm örtendir: $i = 1$ için $A \oplus A \to A$, $(x, y) \mapsto x - y$'dir ve $i > 1$ için hedefi $0$'dır. Demek ki son dönüşüm birebirdir. $\alpha|_{L_{k+1}}$'i $(\alpha|_{L_k}, \alpha|_{K_{k+1}}) = (0, 0)$'a gönderir. Demek ki $\alpha|_{L_{k+1}} = 0$'dır. @fig:drvf-interval içindeki resim bu adımı gösterir.

*Öteki bütün aralıklar.* $J$'yi, $J$'de açık olan $U_0 \subseteq U_1 \subseteq \cdots$ aralıklarının birleşimi olarak, $U_n$ kompakt bir $K_n \subseteq U_{n+1}$ aralığının içinde olacak biçimde yazın. $J = [0, 1)$ için $U_n = [0, 1 - \tfrac{1}{n+2})$ ve onun kapanışı $K_n$'yi alın. $\underline{A} \to \mathcal{G}$, $J$ üzerinde gevşek bir çözülüm olsun. $\mathcal{G}^m(U_{n+1}) \to \mathcal{G}^m(U_n)$ dönüşümleri örtendir ve demet koşulu gereğince $\mathcal{G}^m(J) = \lim \mathcal{G}^m(U_n)$'dir. Demek ki @thm:drvf-milnor ve @thm:drvf-flasque şu tam diziyi verir:
$$ 0 \to R^1\lim H^{i-1}(U_n, A) \to H^i(J, A) \to \lim H^i(U_n, A) \to 0 . $$ {#eq:drvf-exhaustion}
$m \geq 1$ için $H^m(U_{n+1}, A) \to H^m(U_n, A)$ dönüşümü $H^m(K_n, A) = 0$ üzerinden çarpanlara ayrılır. Demek ki $H^m(U_n, A)$ kulesinin bütün dönüşümleri $0$'dır ve $\lim$'i ile $R^1\lim$'i $0$'dır (@prop:drvf-mittag-leffler). $H^0(U_n, A)$ kulesi birim dönüşümlerle $A$'dır, dolayısıyla $R^1\lim$'i $0$'dır. Demek ki her $i \geq 1$ için @eq:drvf-exhaustion dizisinin iki ucu da $0$'dır.
:::

::: figure fig:drvf-interval {fig=a10-drvf-interval width=0.95}
Kompakt bir aralık üzerinde bir sınıf. Kısa kapalı $K_k$ aralıklarının her biri üzerinde $0$'dır. Üzerinde sınıfın $0$ olduğu bilinen $L_k$ aralığı her seferinde tek bir parça büyür. İki parça tek bir noktada kesişir ve o nokta üzerindeki bir sabit $L_k$'ye genişler. Demek ki yapıştırmayı hiçbir şey durdurmaz.
:::

$H^i(U_n, A)$ gruplarının limiti genel olarak yanıtın yalnızca yarısıdır; öteki yarıyı bir derece aşağıdaki kule verir.

## Çember

::: proposition prop:drvf-circle (Çemberin kohomolojisi) {lean="none: the statement uses sheaf cohomology of a topological space as derived functors of global sections, which Mathlib does not have"}
$A$ bir değişmeli grup olsun. O zaman $H^0(S^1, A) \cong A$ ve $H^1(S^1, A) \cong A$'dır, $i \geq 2$ için de $H^i(S^1, A) = 0$'dır.
:::

::: proof
Çember, @fig:drvf-circle içindeki gibi, $p$ ve $q$ gibi iki noktada kesişen $Z_1$ ve $Z_2$ kapalı yaylarının birleşimidir. Her yay $[0, 1]$'e homeomorftur, dolayısıyla @thm:drvf-interval gereğince $i > 0$ için $H^i(Z_k, A) = 0$'dır. $\{p, q\}$ uzayı ayrıktır, dolayısıyla $H^0(\{p, q\}, A) = A \oplus A$'dır ve daha yüksek gruplar $0$'dır. @prop:drvf-mayer-vietoris-closed gereğince
$$ 0 \to H^0(S^1, A) \to A \oplus A \xrightarrow{(x, y) \mapsto (x - y,\, x - y)} A \oplus A \xrightarrow{\ \delta\ } H^1(S^1, A) \to 0 $$
dizisi tamdır ve $i \geq 2$ için $H^i(S^1, A) = 0$'dır. Ortadaki dönüşümün çekirdeği köşegendir, yani $A$'nın bir kopyasıdır. Görüntüsü de köşegendir ve $(u, v) \mapsto v - u$, koçekirdekten $A$'ya bir izomorfizma indükler.
:::

::: figure fig:drvf-circle {fig=a10-drvf-circle width=0.95}
İki ortak noktası olan iki kapalı yay. $Z_1$ üzerindeki bir $x$ sabiti ile $Z_2$ üzerindeki bir $y$ sabitinin $p$'deki ve $q$'daki $x - y$ farkı aynıdır. Demek ki $p$ ve $q$'daki değerlerin $u \neq v$ olan bir $(u, v)$ ikilisi sabitlerin farkı değildir ve $v - u$, onun $H^1(S^1, A)$'daki sınıfıdır.
:::

Bu, @ex:drvf-finite-circle örneğindeki hesabın aynısıdır: yaylar $c$ ve $d$ noktaları, ortak noktalar $a$ ve $b$'dir. Hesap logaritmayı da açıklar. $\delta(z)$'nin birim çembere kısıtlaması, $z$'nin $S^1$ üzerinde sürekli bir logaritmasının önündeki engeldir. Kısıtlama, $0$'ı çıkarılmış düzlemin üstel dizisini $S^1$'inkine gönderir ve $2\pi i\mathbb{Z}$ sabitleri üzerinde birim dönüşümdür. Demek ki kısıtlanmış sınıf, $S^1$ üzerindeki $z$ fonksiyonunun $\delta$'sıdır. @sec:drvf-sheaf kısmındaki argüman yalnızca $S^1$'in noktalarını kullanır, dolayısıyla bu sınıf $0$ değildir. Her $Z_k$ yayı üzerinde engel grubu $0$'dır, dolayısıyla $z$'nin orada sürekli bir logaritması vardır. İki logaritmanın $p$'deki farkı da $q$'daki farkı da $2\pi i$'nin birer tam katıdır ve bu iki fark eşit olamaz.

Bir aralık büzülebilirdir ve daha fazlası ispatlanabilir: homotop dönüşümler $H^i(-, A)$ üzerinde aynı dönüşümleri indükler. İyi uzaylar için $H^i(X, A)$, cebirsel topolojinin tekil kohomolojisidir. Bu olguları kullanmıyoruz. Bölüm 10, birçok kümeli örtülere ve sürekli bir dönüşümün demet kohomolojisine geri döner.

::: check chk:drvf-circle
1. @thm:drvf-interval teoreminin ispatı $[s, t]$'nin kompakt olduğunu nerede kullanır?
2. $S^1$'i iki açık yayın birleşimi olarak yazın ve $H^1(S^1, A)$'yı @thm:drvf-mayer-vietoris ile bulun.
3. $X$, tek bir ortak uç noktası olan üç doğru parçasının birleşimi olsun. $H^i(X, A)$'yı hesaplayın.
:::
