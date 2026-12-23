---
title: "Burulmuş kübik ve genel konumda noktalar"
source: content/G7-algebraic-varieties/02-projective-varieties/07-pvar-twisted-cubic.md
source_hash: "15ce27c4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Burulmuş kübik

Rankı $3$ olan konik, $[s : t] \mapsto [s^2 : st : t^2]$ dönüşümünün görüntüsüdür. Dereceyi bir artırın; doğru her düzlemden çıkarak bükülür.

::: definition def:pvar-twisted-cubic (Burulmuş kübik)
Şu kümeye **burulmuş kübik** (twisted cubic) denir:
$$ C = \{ [s^3 : s^2t : st^2 : t^3] : [s : t] \in \mathbb{P}^1 \} \subset \mathbb{P}^3 . $$
$C$'nin $\mathbb{P}^3$'ün bir projektif dönüşümü altındaki görüntüsüne de bir burulmuş kübik denir.
:::

::: lean def:pvar-twisted-cubic
:::

$s$ ve $t$ üzerindeki bir $\lambda$ çarpanı dört koordinat üzerinde $\lambda^3$ çarpanını verir ve bunların hepsi birden $0$ değildir. $x_0 \ne 0$ parçasında $s = 1$ alırız ve $C$, @ex:pvar-extra-line örneğindeki $(t, t^2, t^3)$ afin eğrisidir. Başka tek nokta, $s = 0$ için $[0 : 0 : 0 : 1]$'dir (@fig:pvar-twisted).

::: figure fig:pvar-twisted {fig=g7-pvar-twisted width=0.55}
Burulmuş kübiğin $x_0 = 1$ parçasındaki gerçek noktaları: bir kutunun içinde, $-1 \le t \le 1$ için $(t, t^2, t^3)$ eğrisi. Gri eğriler, onun iki duvar ve taban üzerindeki gölgeleridir: $x_2 = x_1^2$, $x_3 = x_1^3$ ve $x_3^2 = x_2^3$.
:::

$C$'nin noktaları derecesi $2$ olan üç denklemi sağlar:
$$ Q_1 = x_0x_2 - x_1^2 , \qquad Q_2 = x_0x_3 - x_1x_2 , \qquad Q_3 = x_1x_3 - x_2^2 . $$ {#eq:pvar-three-quadrics}

::: proposition prop:pvar-twisted-cubic (Burulmuş kübiğin denklemleri) {lean="none: Mathlib has no projective closure, and the ideal of the twisted cubic needs a computation with polynomial ideals that Mathlib does not give"}
1. $C = V(Q_1, Q_2, Q_3)$'tür, dolayısıyla $C$ bir projektif varyetedir.
2. $C$, $\{ (t, t^2, t^3) : t \in k \}$ afin eğrisinin projektif kapanışıdır.
3. $I(C) = (Q_1, Q_2, Q_3)$.
:::

::: proof
1. $x_i = s^{3 - i}t^i$ koyun. Üç formun hepsi $0$ olur, dolayısıyla $C \subseteq V(Q_1, Q_2, Q_3)$'tür. Tersine $p = [a_0 : a_1 : a_2 : a_3]$ bir ortak sıfır olsun. $a_0 \ne 0$ ise $a_0 = 1$ alabiliriz. O zaman $a_2 = a_1^2$ ve $a_3 = a_1a_2 = a_1^3$'tür, dolayısıyla $p$, $C$'nin $[s : t] = [1 : a_1]$ olan noktasıdır. $a_0 = 0$ ise $Q_1$, $a_1 = 0$; $Q_3$ ise $a_2 = 0$ verir. Demek ki $p = [0 : 0 : 0 : 1]$'dir ve bu, $s = 0$ olan noktadır.
2. $X$ bu afin eğri olsun. $C$ kümesi 1. madde gereğince kapalıdır ve $X$'i içerir, dolayısıyla $\overline{X} \subseteq C$'dir. $C$ kümesinin $X$'ten bir fazla noktası vardır. $F$, derecesi $d$ olan ve $X$ üzerinde sıfır olan bir form olsun. O zaman $F(s^3, s^2t, st^2, t^3)$, $s$ ve $t$'nin bütün $[1 : t]$'lerde sıfır olan bir formudur. Bunlar sonsuz sayıda sıfırdır, dolayısıyla o, sıfır polinomudur (@prop:pvar-line-hypersurface). Demek ki $F$ son noktada da sıfır olur ve $C \subseteq \overline{X}$'tir.
3. Bu, @exr:pvar-cubic-ideal alıştırmasıdır.
:::

::: example ex:pvar-planes-cubic (Düzlemler kübiği en çok üç noktada keser)
Bir $c_0x_0 + c_1x_1 + c_2x_2 + c_3x_3 = 0$ düzlemi $C$'yi $c_0s^3 + c_1s^2t + c_2st^2 + c_3t^3 = 0$ olan yerde keser. Bu, iki değişkenli, derecesi $3$ olan sıfırdan farklı bir formdur, dolayısıyla @prop:pvar-line-hypersurface gereğince en az bir ve en çok üç sıfırı vardır. $x_3 = x_1$ düzlemi $t^3 - s^2t = t(t - s)(t + s)$ verir, dolayısıyla $C$'yi $t/s = 0$, $1$ ve $-1$ olan noktalarda keser.
:::

$\mathbb{P}^3$'te bir doğruyu iki denklem kesip çıkarır. Ama üç kuadriğimizin hiçbir ikisi yetmez ve @fig:pvar-two-quadrics, birinci ile üçüncünün ortak neyi olduğunu gösterir.

::: proposition prop:pvar-two-quadrics (Üç kuadriğin ikisi) {lean="none: the zero sets of two of the three quadrics are a computation with points of P^3 that Mathlib does not give as a short proof"}
$$ V(Q_1, Q_2) = C \cup \{ x_0 = x_1 = 0 \} , \quad V(Q_1, Q_3) = C \cup \{ x_1 = x_2 = 0 \} , \quad V(Q_2, Q_3) = C \cup \{ x_2 = x_3 = 0 \} . $$
Üç doğrunun hiçbiri $C$'nin içinde değildir.
:::

::: proof
@prop:pvar-twisted-cubic önermesinin 1. maddesi gereğince $C$, üç kümenin her birinin içindedir ve denklemlerden gördüğümüz gibi her doğru da öyledir. $C$'de olan bir doğru bir düzlemdedir; bu, @ex:pvar-planes-cubic ile çelişir. Şimdi iki formun bir $a$ ortak sıfırını alın.

- $Q_1(a) = Q_2(a) = 0$ olsun. $a_0 \ne 0$ ise, yalnızca bu iki formu kullanan @prop:pvar-twisted-cubic ispatındaki gibi, $a \in C$'dir. $a_0 = 0$ ise $a_1^2 = 0$'dır ve $a$ doğrunun üzerindedir.
- $Q_1(a) = Q_3(a) = 0$ olsun. O zaman $a_1^2a_2^2 = a_0a_2 \cdot a_1a_3$, dolayısıyla $a_1a_2(a_1a_2 - a_0a_3) = 0$'dır. $a_1a_2 \ne 0$ ise $Q_2(a) = 0$ ve $a \in C$'dir. $a_1 = 0$ ise $Q_3$, $a_2 = 0$ verir. $a_2 = 0$ ise $Q_1$, $a_1 = 0$ verir. Her iki durumda da $a$ doğrunun üzerindedir.
- $Q_2(a) = Q_3(a) = 0$ durumu, $Q_1$ ile $Q_3$'ün yerlerini değiştiren, $Q_2$ ile $C$'yi koruyan $x_i \mapsto x_{3 - i}$ koordinat değişikliğinden sonra birinci durumdur.
:::

::: figure fig:pvar-two-quadrics {fig=g7-pvar-two-quadrics width=0.55}
$x_0 = 1$ parçasında $x_2 = x_1^2$ ve $x_1x_3 = x_2^2$ kuadrikleri. Kalın çizilen burulmuş kübikte ve düşey $x_1 = x_2 = 0$ doğrusunda kesişirler. Birinci yüzey bir parabolün üzerindeki bir silindirdir, ikincisi ise tepe noktası orijinde olan bir konidir.
:::

İki $f, g \in I(C)$ polinomu hiçbir zaman $I(C)$'yi üretmez. Bu ideal homojendir. Sıfırdan farklı sabit içermez ve @ex:pvar-planes-cubic gereğince derecesi $1$ olan sıfırdan farklı form içermez, dolayısıyla $f$ ile $g$'nin bütün parçalarının derecesi en az $2$'dir. $af + bg$'nin derecesi $2$ olan parçası $a(0)f_2 + b(0)g_2$'dir. Bu formlar boyutu en çok $2$ olan bir uzayı gerer, $Q_1, Q_2, Q_3$ ise bağımsızdır.

## Genel doğrusal konumda noktalar

::: definition def:pvar-general-position (Genel doğrusal konum)
$n \ge 1$ olsun. $\mathbb{P}^n$'nin $m \ge n + 1$ noktasından oluşan sonlu bir kümenin hiçbir $n + 1$ noktası bir hiperdüzlemde değilse bunlara **genel doğrusal konumda noktalar** (points in general linear position) denir. Başka bir deyişle, koordinat vektörlerinin herhangi $n + 1$ tanesi $k^{n + 1}$'in bir tabanıdır.
:::

::: lean def:pvar-general-position
:::

$\mathbb{P}^1$ üzerinde bu, noktaların farklı olduğunu söyler. $\mathbb{P}^2$'de, bunların hiçbir üçünün bir doğru üzerinde olmadığını söyler. @ex:pvar-planes-cubic gereğince burulmuş kübiğin en az dört noktasından oluşan her küme $\mathbb{P}^3$'te genel doğrusal konumdadır.

::: proposition prop:pvar-frames (Noktaları taşımak) {lean="none: Mathlib has no projective maps of P^n, so the unique map that moves n + 2 points in general position has no statement there"}
$n \ge 1$ olsun ve $p_0, \dots, p_{n + 1}$ ile $q_0, \dots, q_{n + 1}$, $\mathbb{P}^n$'nin genel doğrusal konumda $n + 2$ noktasının iki listesi olsun. Öyle yalnız bir $T$ projektif dönüşümü vardır ki her $i$ için $T(p_i) = q_i$ olur.
:::

::: proof
@exr:pvar-frames, böyle en çok bir dönüşüm olduğunu ispatlar. Biz bir tane kurarız. $e_0, \dots, e_n$ standart taban ve $u = e_0 + \dots + e_n$ olsun. $[e_0], \dots, [e_n], [u]$'yu $p_0, \dots, p_{n + 1}$'e taşıyan bir projektif dönüşüm bulmak yeter. Sonra aynısını $q_i$'ler için yapar ve ikinci dönüşümü birincinin tersiyle bileştiririz.

$p_i = [a_i]$ olan $a_i$ vektörleri seçin. $a_0, \dots, a_n$ vektörleri bir tabandır, dolayısıyla $c_i \in k$ olmak üzere $a_{n + 1} = c_0a_0 + \dots + c_na_n$'dir. Bir $c_i$, $0$ ise $a_{n + 1}$ ile, $j \le n$ ve $j \ne i$ olan $n$ tane $a_j$ vektörü bağımlıdır; bu, varsayımla çelişir. Demek ki bütün $c_i \ne 0$'dır. Sütunları $c_0a_0, \dots, c_na_n$ olan $A$ matrisi tersinirdir ve $Ae_i = c_ia_i$, $Au = a_{n + 1}$'dir. Demek ki $[e_i] \mapsto p_i$ ve $[u] \mapsto p_{n + 1}$'dir.
:::

$\mathbb{P}^1$ üzerinde önerme, herhangi üç farklı noktanın herhangi başka üç noktaya taşınabileceğini söyler.

## Beş noktadan geçen konik

$x, y, z$'nin derecesi $2$ olan bir formunun altı katsayısı vardır ve bir $Q(p) = 0$ koşulu, bunlar için bir doğrusal denklemdir. Demek ki beş nokta bir koniği belirlemelidir. Bir istisnayla, belirler.

::: proposition prop:pvar-five-points (Beş noktadan geçen konik) {lean="none: Mathlib has no count of the conditions that five points put on a conic, which needs the linear algebra of the space of quadratic forms in three variables"}
$p_1, \dots, p_5$, $\mathbb{P}^2$'nin hiçbir dördü bir doğru üzerinde olmayan beş farklı noktası olsun. O zaman beş noktadan yalnız bir konik geçer: sabit bir çarpan farkıyla, $Q(p_i) = 0$ eşitliğini her $i$ için sağlayan, derecesi $2$ olan sıfırdan farklı yalnız bir $Q$ formu vardır. Noktaların hiçbir üçü bir doğru üzerinde değilse $Q$ indirgenemezdir.
:::

::: proof
@eq:pvar-dim-forms gereğince derecesi $2$ olan formlar, boyutu $6$ olan bir uzaydır. Beş doğrusal denklem boyutu en az $1$ olan bir uzay bırakır, dolayısıyla bir $Q \ne 0$ formu vardır.

*Bir doğru üzerinde üç nokta.* $p_1, p_2, p_3$, $\ell = 0$ doğrusunun üzerinde olsun ve $Q$, beş noktada sıfır olan, derecesi $2$ olan sıfırdan farklı herhangi bir form olsun. Bu doğru üzerinde $Q$'nun en az üç sıfırı, yani derecesinden çok sıfırı vardır, dolayısıyla doğrunun tamamında sıfır olur. $\ell = x$ olan koordinatlarda, $x = 0$ için sıfır olan bir form $x$'e bölünür. Demek ki bir $m$ doğrusal formuyla $Q = \ell m$'dir. $p_4$ ve $p_5$ noktaları $\ell = 0$ üzerinde değildir, çünkü noktaların hiçbir dördü bir doğru üzerinde değildir. O hâlde $m$, $p_4$ ve $p_5$'te sıfır olur ve bir çarpan farkıyla, bunlardan geçen doğrunun denklemidir. Demek ki $Q$, bir çarpan farkıyla biriciktir.

*Bir doğru üzerinde üç nokta yok.* $Q$ ve $Q'$'nün beş noktada sıfır olduğunu ve orantılı olmadığını varsayalım. $\ell = 0$, $p_1$ ve $p_2$'den geçen doğru olsun ve onun üzerinde üçüncü bir $p$ noktası seçin. $aQ(p) + bQ'(p) = 0$ koşulu $(a, b)$ için bir doğrusal denklemdir; burada $p$'nin sabit tutulan bir koordinat vektörüyle hesap yaparız. Bir $(a, b) \ne (0, 0)$ çözümü vardır. $R = aQ + bQ'$ formu $0$ değildir ve doğru üzerinde üç $p_1, p_2, p$ sıfırı vardır. Önceki gibi $R = \ell m$'dir. $p_3, p_4, p_5$ noktaları $\ell = 0$ üzerinde değildir, dolayısıyla $m = 0$ doğrusunun üzerindedir. Ama noktaların hiçbir üçü bir doğru üzerinde değildir; bu bir çelişkidir.

$Q$ iki doğrusal formun çarpımıysa beş nokta iki doğrunun üzerindedir ve bunların üçü iki doğrudan birinin üzerindedir. Demek ki noktaların hiçbir üçü bir doğru üzerinde değilse $Q$ indirgenemezdir.
:::

Varsayım keskindir. $p_1, \dots, p_4$, $\ell = 0$ doğrusunun üzerindeyse $m(p_5) = 0$ olan her $\ell m = 0$ koniği beş noktadan geçer ve böyle sonsuz sayıda $m$ doğrusu vardır.

::: example ex:pvar-five-points (Beş noktadan geçen bir konik)
$[1 : 0 : 0]$, $[0 : 1 : 0]$, $[0 : 0 : 1]$, $[1 : 1 : 1]$ ve $[1 : 2 : 3]$'ü alın. İlk üç nokta, $x^2$, $y^2$ ve $z^2$'nin katsayısının $0$ olduğunu söyler. Demek ki $Q = axy + byz + cxz$'dir ve öteki iki nokta şunu verir:
$$ a + b + c = 0 , \qquad 2a + 6b + 3c = 0 . $$
İkinci denklemde $c = -a - b$ koyun: $-a + 3b = 0$. $b = 1$ ile $a = 3$ ve $c = -4$ elde ederiz, dolayısıyla
$$ Q = 3xy + yz - 4xz . $$ {#eq:pvar-five}
$z = 1$ parçasında konik $y = 4x/(3x + 1)$'dir; bu, $(0, 0)$, $(1, 1)$ ve $(\tfrac13, \tfrac23)$'ten geçen bir hiperboldür. Sonsuzdaki iki noktası, listenin ilk iki noktasıdır (@fig:pvar-five).
:::

::: figure fig:pvar-five {fig=g7-pvar-five width=0.95}
Beş noktadan geçen $3xy + yz - 4xz = 0$ koniği. (a) $z = 1$ parçası: noktaların üçü görünür, öteki ikisi eksenlerin yönlerinde sonsuzdadır. (b) $[x : y : z]$ noktası, bir üçgenin $A, B, C$ köşelerindeki $x, y, z$ kütlelerinin kütle merkezine çizilmiştir ve beş noktanın hepsi görünür.
:::

(b)'de üç kütlenin hepsini aynı sayıyla çarptığımızda kütle merkezi değişmez, dolayısıyla yalnızca $[x : y : z]$ noktasına bağlıdır. Bir kütle negatif olabilir ve o zaman nokta üçgenin dışındadır. Bu resmin sonsuzdaki doğrusu $x + y + z = 0$'dır.

::: check chk:pvar-twisted-cubic
1. $x_0 = x_3$ düzlemi burulmuş kübiği $\mathbb{C}$ üzerinde hangi noktalarda keser?
2. $[1 : 0 : 0]$, $[0 : 1 : 0]$, $[1 : 1 : 0]$ ve $[0 : 0 : 1]$ noktaları $\mathbb{P}^2$'de genel doğrusal konumda mıdır?
3. $[1 : 0 : 0]$, $[0 : 1 : 0]$, $[1 : 1 : 0]$, $[0 : 0 : 1]$ ve $[1 : 1 : 1]$'den geçen koniği bulun.
:::
