---
title: p-adik değerlemelerle ispat
source: content/T4-elliptic-curves/03-torsion/04-tors-proof.md
source_hash: "0586ec40"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım @thm:tors-nagell-lutz teoremini ispatlar. Araç, bir $p$ asalının bir rasyonel sayının payını ya da paydasını kaç kez böldüğünü ölçen $p$-adik değerlemedir.

## Rasyonel sayıların değerlemeleri

T1, sıfırdan farklı bir $n$ tam sayısı için $v_p(n)$ değerini tanımlar (@def:cheb-valuation). Sıfırdan farklı bir $r = m/n$ rasyonel sayısı için $v_p(r) = v_p(m) - v_p(n)$ alın. Bu, $r$'nin nasıl yazıldığına bağlı değildir. Ayrıca $v_p(0) = \infty$ alın. $r = p^i u$ yazın; burada $u$'nun payı ve paydası $p$ ile aralarında asaldır. O zaman $i = v_p(r)$ olur ve şu kurallar geçerlidir:
$$ v_p(rs) = v_p(r) + v_p(s) , \qquad v_p(r + s) \geq \min(v_p(r), v_p(s)) , $$
ikinci kuralda $v_p(r) \neq v_p(s)$ olduğunda eşitlik vardır. $v_p(r - s) \geq m$ olduğunda $r \equiv s \pmod{p^m}$ yazarız. Bu kısımda $p$ sabittir ve $v = v_p$ alınır.

::: lemma lem:tors-denominators (Paydaların biçimi)
$a, b \in \mathbb{Z}$ olmak üzere $E : y^2 = x^3 + ax + b$ olsun ve $(x, y) \in E(\mathbb{Q})$ olsun. $v(x) < 0$ ise bir $j \geq 1$ tam sayısı için $v(x) = -2j$ ve $v(y) = -3j$ olur. $v(x) \geq 0$ ise $v(y) \geq 0$ olur.
:::

::: proof
$v(x) = -i < 0$ olsun. O zaman $v(x^3) = -3i$ olur. Öte yandan $v(ax) \geq -i$ ve $v(b) \geq 0$ olur. Dolayısıyla $v(x^3 + ax + b) = -3i$ ve $2v(y) = -3i$ bulunur. Buradan $i$ çifttir, $i = 2j$ ve $v(y) = -3j$ olur. $v(x) \geq 0$ ise $v(y^2) = v(x^3 + ax + b) \geq 0$ olur, yani $v(y) \geq 0$ bulunur.
:::

Demek ki bir rasyonel noktada, en sade biçimde $x = m/e^2$ ve $y = n/e^3$ olur; burada $e > 0$'dır. Bu, planın 1. adımıdır. $k \geq 1$ için şunu tanımlayın:
$$ E(p^k) = \{ O \} \cup \{ (x, y) \in E(\mathbb{Q}) : v_p(x) \leq -2k \} . $$ {#eq:tors-filtration-def}
$E(p^j) \setminus E(p^{j+1})$ kümesindeki bir noktada $v(x) = -2j$ olur; $j$'ye bu noktanın seviyesi deyin. $E(p)$ dışındaki noktaların seviyesi 0'dır.

## Filtrasyon teoremi

$O$ yakınında $x$ ve $y$ koordinatları büyüktür. Daha iyi koordinatlar şunlardır:
$$ t = \frac{x}{y} , \qquad s = \frac{1}{y} . $$
$y^2 = x^3 + ax + b$ denklemini $y^3$'e bölmek şu denklemi verir:
$$ s = t^3 + ats^2 + bs^3 . $$ {#eq:tors-ts-curve}
Projektif terimlerle $t = X/Y$ ve $s = Z/Y$ olur. Bu yüzden bu harita $Y \neq 0$ olan her noktayı içerir ve $O = [0 : 1 : 0]$ noktası, başlangıç noktası $(0, 0)$'dır. $-P$ noktasının koordinatları $(-t, -s)$'dir. Seviyesi $j \geq 1$ olan bir noktada $v(t) = j$ ve $v(s) = 3j$ olur. Seviyesi 0 olan bir noktada $v(s) \leq 0$ ya da $y = 0$ olur.

::: theorem thm:tors-filtration (Paydalara göre filtrasyon)
$a, b \in \mathbb{Z}$ olmak üzere $E : y^2 = x^3 + ax + b$ ve $4a^3 + 27b^2 \neq 0$ olsun. $p$ herhangi bir asal ve $k \geq 1$ olsun. $P \neq O$ olan $P \in E(p)$ için $t(P) = x/y$ ve $t(O) = 0$ alın.

1. $E(p^k)$, $E(\mathbb{Q})$ grubunun bir alt grubudur ve $E(\mathbb{Q}) \supseteq E(p) \supseteq E(p^2) \supseteq \cdots$ olur.
2. $P_1, P_2 \in E(p^k)$ için $t(P_1 + P_2) \equiv t(P_1) + t(P_2) \pmod{p^{5k}}$ olur.
3. $E(p)$ içindeki sonlu mertebeli tek nokta $O$'dur.
:::

::: proof
$P_1 = (t_1, s_1)$ ve $P_2 = (t_2, s_2)$ noktaları $E(p^k)$ içinde olsun. Bunlardan biri $O$ ise ya da $P_2 = -P_1$ ise 1. ve 2. maddeler geçerlidir, çünkü $t(-P) = -t(P)$'dir. Bu yüzden ikisinin de $O$ olmadığını ve $P_2 \neq -P_1$ olduğunu varsayın.

Adım 1: doğru. İki noktanın @eq:tors-ts-curve denklemlerini birbirinden çıkarın ve terimleri düzenleyin:
$$ (s_1 - s_2)\, U = (t_1 - t_2)\, V , \quad U = 1 - at_1(s_1 + s_2) - b(s_1^2 + s_1s_2 + s_2^2) , \quad V = t_1^2 + t_1t_2 + t_2^2 + as_2^2 . $$
$v(t_i) \geq k$ ve $v(s_i) \geq 3k$ olduğundan, $U$'daki 1'den sonraki terimlerin değerlemesi en az $4k$'dır. Dolayısıyla $v(U) = 0$ ve $U \neq 0$ olur. $t_1 = t_2$ ise bu, $s_1 = s_2$ ve $P_1 = P_2$ verir.

$\alpha = V/U$ olsun. $P_1 \neq P_2$ ise $t_1 \neq t_2$ olur ve $\alpha$, bu iki noktadan geçen doğrunun eğimi $(s_1 - s_2)/(t_1 - t_2)$'dir. $P_1 = P_2$ ise @eq:tors-ts-curve denkleminde kapalı türev almak, teğet eğimini $(3t_1^2 + as_1^2)/(1 - 2at_1s_1 - 3bs_1^2)$ olarak verir; bu da $V/U$'dur. Her iki durumda $v(\alpha) \geq 2k$ olur. Doğru $s = \alpha t + \beta$'dır, burada $\beta = s_1 - \alpha t_1$ ve $v(\beta) \geq 3k$'dır.

Adım 2: üçüncü nokta. @eq:tors-ts-curve denkleminde $s = \alpha t + \beta$ yazın. Bu, $t$ cinsinden, en yüksek iki katsayısı aşağıda görülen bir kübik denklem verir:
$$ (1 + a\alpha^2 + b\alpha^3)\, t^3 + (2a\alpha\beta + 3b\alpha^2\beta)\, t^2 + \cdots = 0 . $$
Baş katsayının değerlemesi 0'dır, dolayısıyla sıfır değildir. Bu yüzden doğrunun $E$ üzerinde $[X : 0 : Z]$ biçiminde bir noktası yoktur; böyle bir nokta $Z = \alpha X$ ve $(1 + a\alpha^2 + b\alpha^3)X^3 = 0$ gerektirirdi. Üç kesişim noktasının hepsi haritadadır ve kübiğin kökleri $t_1$, $t_2$ ve üçüncü bir $t_3$'tür; bunlar @def:cubc-multiplicity tanımındaki katlılıklarla sayılır. Böylece doğru $E$ ile $P_1$, $P_2$ ve $P_3 = (t_3, \alpha t_3 + \beta)$ noktalarında kesişir ve @exr:glaw-collinear-sum gereğince $P_1 + P_2 + P_3 = O$ olur. Köklerin toplamı şudur:
$$ t_1 + t_2 + t_3 = -\frac{2a\alpha\beta + 3b\alpha^2\beta}{1 + a\alpha^2 + b\alpha^3} , $$
ve bu toplamın değerlemesi en az $v(\alpha\beta) \geq 5k$'dır.

Adım 3: toplam. Böylece $v(w) \geq 5k$ olmak üzere $t_3 = -(t_1 + t_2) + w$ olur. Dolayısıyla $v(t_3) \geq k$'dır ve $s_3 = \alpha t_3 + \beta$ için $v(s_3) \geq 3k$ olur. $s_3 = 0$ ise @eq:tors-ts-curve denklemi $t_3 = 0$ verir ve $P_3 = O$ olur. Aksi halde $P_3$ noktasında $y = 1/s_3$ ve $v(y) < 0$'dır; bu yüzden $P_3$, seviyesi $v(t_3) \geq k$ olan bir nokta olarak $E(p)$ içindedir. Her iki durumda $P_3 \in E(p^k)$ olur ve $P_1 + P_2 = -P_3 \in E(p^k)$ için şu bulunur:
$$ t(P_1 + P_2) = -t_3 = t_1 + t_2 - w \equiv t_1 + t_2 \pmod{p^{5k}} . $$
Bu, 2. maddeyi ispatlar. $P \in E(p^k)$ için $-P \in E(p^k)$ olmasıyla birlikte 1. maddeyi de ispatlar.

Adım 4: burulma yok. $P \in E(p)$, $P \neq O$ noktasının mertebesi sonlu bir $n$ sayısı olsun ve $k$ onun seviyesi olsun; yani $v(t(P)) = k$'dır. 2. madde ve tümevarımla her $m \geq 1$ için $t(mP) \equiv m\,t(P) \pmod{p^{5k}}$ olur.

$p \nmid n$ ise $0 = t(nP) \equiv n\,t(P)$ olur, yani $v(n\,t(P)) \geq 5k$'dır. Ama $v(n\,t(P)) = k < 5k$'dır; bu bir çelişkidir.

$p \mid n$ ise $Q = (n/p)P$ noktasının mertebesi $p$'dir ve bu nokta 1. madde gereğince $E(p)$ içindedir. Seviyesi $k'$ olsun. O zaman $0 = t(pQ) \equiv p\,t(Q) \pmod{p^{5k'}}$ olur, yani $1 + k' \geq 5k'$ olur. Bu, $k' \geq 1$ için imkânsızdır.
:::

İspat hiçbir yerde 2'ye ya da 3'e bölmez, bu yüzden $p = 2$ ve $p = 3$ için de geçerlidir. 2 asalı bu özeni gerektirir. Seviyesi $k$ olan $E(2)$ içindeki bir $P$ için 2. madde $t(2P) \equiv 2t(P) \pmod{2^{5k}}$ verir; bu yüzden $2P$ noktasının seviyesi $k + 1$ olur.

@fig:tors-filtration, $y^2 = x^3 - 2$ üzerindeki $P = (3, 5)$ noktasının katları için seviyeleri gösterir. Örneğin $2P = (129/100, -383/1000)$ noktasının seviyesi $p = 2$ ve $p = 5$ için 1'dir.

::: figure fig:tors-filtration {fig=t4-tors-filtration width=0.75}
$y^2 = x^3 - 2$ üzerinde $P = (3, 5)$ ve $n \leq 12$ için $nP$ noktasının $k$ seviyesi. Üstte $p = 2$: çift sayılı bir katı ikiye katlamak seviyeyi 1 artırır. Altta $p = 5$: seviye yalnızca $10P = 5 \cdot 2P$ noktasında artar. Tek sayılı katların seviyesi iki asalda da 0'dır.
:::

Bu örüntü 2. maddeden çıkar. $p = 2$ için $t(2Q) \equiv 2t(Q)$, $t$'nin değerlemesini bir artırır; bu yüzden $2P$, $4P$, $8P$ noktalarının seviyeleri 1, 2, 3 olur. $p = 5$ için ikiye katlama seviyeyi korur, $t(5Q) \equiv 5t(Q)$ ise onu artırır: $10P = 5(2P)$ noktasının seviyesi 2'dir.

## Nagell-Lutz teoreminin ispatı

::: proof (@thm:tors-nagell-lutz teoreminin ispatı)
$P = (x, y)$ noktası sonlu mertebeli olsun. Adım 1, @lem:tors-denominators lemmasıdır.

Adım 2 ve 3. Bir $p$ asalı için $v_p(x) < 0$ ise @lem:tors-denominators gereğince $P \in E(p)$ ve $P \neq O$ olur. Bu, @thm:tors-filtration teoreminin 3. maddesiyle çelişir. Dolayısıyla her $p$ için $v_p(x) \geq 0$'dır ve $x$ bir tam sayıdır. Lemma gereğince her $p$ için $v_p(y) \geq 0$'dır; bu yüzden $y$ de bir tam sayıdır.

Adım 4. $y \neq 0$ olsun. O zaman $P \neq -P$'dir, yani $2P \neq O$'dur ve $2P$ sonlu mertebelidir. Adım 2 ve 3 $2P$'ye uygulanınca $X = x(2P)$ sayısı bir tam sayıdır. @eq:tors-double-x gereğince $x^4 - 2ax^2 - 8bx + a^2 = 4y^2X$ olur. Bunu ve $x^3 + ax + b = y^2$ eşitliğini @eq:tors-identity içine yazın:
$$ D = y^2 \left( 4X(3x^2 + 4a) - (3x^3 - 5ax - 27b) \right) . $$
Parantezin içi bir tam sayıdır, dolayısıyla $y^2 \mid D$ olur.
:::

::: check chk:tors-proof
1. $v_2(3/40)$ ve $v_5(3/40)$ değerleri nedir?
2. $y^2 = x^3 - 2$ eğrisinin $2P = (129/100, -383/1000)$ noktası hangi $p$ asalları için $E(p)$ içindedir?
3. @thm:tors-filtration teoreminin ispatının Adım 4'ünde, mertebesi $p$ olan bir nokta neden $1 + k' \geq 5k'$ verir?
:::
