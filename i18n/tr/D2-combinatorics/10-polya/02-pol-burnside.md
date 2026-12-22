---
title: Burnside lemması
source: content/D2-combinatorics/10-polya/02-pol-burnside.md
source_hash: "ead0b44b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1, kolyeleri (çevirme, sabit kelime) ikililerini sayarak saydı ve Bölüm 7 aynı işi devir yapısı için yaptı. Bu sayım her grup için işe yarar. Bu kısım bunu ispatlar ve herhangi bir sayıda renkle kolyeleri ve bilezikleri sayar.

## Lemma

$g \in G$ için $\operatorname{fix}(g)$, $g \cdot y = y$ olan $y \in Y$ noktalarının sayısı olsun.

::: theorem thm:pol-burnside (Burnside lemması)
Bir $G$ permütasyon grubu sonlu bir $Y$ kümesi üzerinde etki etsin. O zaman yörünge sayısı şudur:
$$ \frac{1}{\lvert G \rvert} \sum_{g \in G} \operatorname{fix}(g) . $$ {#eq:pol-burnside}
:::

::: proof
$g \in G$, $y \in Y$ ve $g \cdot y = y$ olan $(g, y)$ ikililerini sayın. Sabit bir $g$ için bunlardan $\operatorname{fix}(g)$ tane vardır, bu yüzden ikililerin sayısı $\sum_g \operatorname{fix}(g)$ olur. Sabit bir $y$ için $\lvert G_y \rvert$ tane vardır. @thm:pol-orbit-stabilizer gereğince $\lvert G_y \rvert = \lvert G \rvert / \lvert G \cdot y \rvert$ olur. Bir $O$ yörüngesinin $y$ noktaları üzerinden toplayın: her terim $\lvert G \rvert / \lvert O \rvert$ değerindedir ve $\lvert O \rvert$ terim vardır, bu yüzden yörüngenin katkısı $\lvert G \rvert$ olur. Dolayısıyla ikililerin sayısı, $\lvert G \rvert$ ile yörünge sayısının çarpımıdır.
:::

::: lean thm:pol-burnside
:::

Lemmanın diliyle, yörünge sayısı $G$'nin bir elemanının sabit nokta sayısının ortalamasıdır. @fig:pol-necklace-orbits içindeki kolyeler için $e$ çevirmesi 16 kelimenin hepsini sabitler, $\rho^2$ çevirmesi $0000$, $0101$, $1010$ ve $1111$ olan 4 kelimeyi sabitler, $\rho$ ve $\rho^3$ ise her biri $0000$ ve $1111$'i sabitler. Ortalama $(16 + 2 + 4 + 2)/4 = 6$ olur.

Boyamalar için sabit noktaları saymak kolaydır.

::: lemma lem:pol-fixed-colourings (Bir permütasyonun sabitlediği boyamalar)
$g$, $X$ üzerinde $c(g)$ devri olan bir permütasyon olsun ve $K$, $k$ renkten oluşan bir küme olsun. Bir $f : X \to K$ boyaması ancak ve ancak $f$, $g$'nin her devri üzerinde sabit ise $g \cdot f = f$ koşulunu sağlar. Böylece $g$, $k^{c(g)}$ boyamayı sabitler.
:::

::: proof
@eq:pol-colouring-action gereğince $g \cdot f = f$, $f \circ g^{-1} = f$ demektir ve bu $f \circ g = f$ ile aynıdır. Yani her $x$ için $f(g(x)) = f(x)$ olur ve $f$, $x$'in devri olan $x, g(x), g^2(x), \dots$ üzerinde aynı değeri alır. Tersine, devirler üzerinde sabit olan bir boyama $f(g(x)) = f(x)$ koşulunu sağlar. Devirler üzerinde sabit olan bir boyama, $c(g)$ devrin her birine birer renk seçmek demektir.
:::

::: lean lem:pol-fixed-colourings
:::

Böylece $X$'in $k$ renkle, $G$ farkıyla boyamalarının sayısı şudur:
$$ \frac{1}{\lvert G \rvert} \sum_{g \in G} k^{c(g)} . $$ {#eq:pol-colour-count}
Küp için, düşey eksen etrafında $90$ derecelik bir dönmenin devirleri $\{\text{üst}\}$, $\{\text{alt}\}$ ve 4 yan yüzdür, bu yüzden bu dönme iki renkli 64 boyamadan $2^3 = 8$ tanesini sabitler. @sec:pol-cycle-index kısmında 24 dönmenin hepsinin devirleri bulunur ve ortalama 10 çıkar.

## Kolyeler

::: definition def:pol-necklace (Kolye)
$n$ boncuklu ve $k$ renkli bir **kolye** (necklace), $\{0, 1, \dots, n - 1\}$ yerlerinin $k$ renkle boyamalarının $C_n$ devirli grubu altındaki bir yörüngesidir.
:::

::: lean def:pol-necklace
:::

Yerlerin bir boyaması $n$ uzunluğunda bir kelimedir, bu yüzden bir kolye, D1 ve Bölüm 7'deki gibi çevirme farkıyla bir kelimedir. $\rho^r$ çevirmesi $i$'yi $i + r$'ye gönderir, bu yüzden $i$'den geçen devri $n$ modunda $i + \{0, r, 2r, \dots\}$ kümesidir. @fig:pol-fixed-points içindeki resim bu devirleri $n = 6$ için gösterir.

::: figure fig:pol-fixed-points {fig=d2-pol-fixed-points width=1.0}
6 boncuklu bir kolyenin yerlerinin 6 çevirmesi. Her altıgende oklar $i$'yi $i + r$'ye bağlar ve $\rho^r$'nin her devrinin kendi rengi vardır. Her altıgenin altında devirlerin sayısı $\gcd(r, 6)$ ve $\rho^r$'nin sabitlediği ikili kelimelerin sayısı $2^{\gcd(r, 6)}$ yazılıdır. $64, 2, 4, 8, 4, 2$ sayılarının ortalaması $84/6 = 14$'tür.
:::

::: theorem thm:pol-necklaces (Kolyelerin sayılması) {lean="none: needs the count `k^gcd(r,n)` of colourings fixed by a rotation, which needs the cycles of rotations of `ZMod n`"}
$n$ boncuklu ve $k$ renkli kolyelerin sayısı şudur:
$$ N_k(n) = \frac{1}{n} \sum_{d \mid n} \varphi(d) \, k^{n/d} . $$ {#eq:pol-necklaces}
:::

::: proof
$0 \le r < n$ ve $g = \gcd(r, n)$ olsun, $\gcd(0, n) = n$ alınır. $g$, $r$ ile $n$'nin $a r + b n$ biçiminde bir tam sayı katsayılı toplamı olduğu için $r$'nin $n$ modundaki katları $g$'nin katlarıdır. Böylece $\rho^r$'nin $i$'den geçen devri $i + \{0, g, 2g, \dots\}$ olur, $n/g$ yeri vardır ve $\rho^r$'nin $g$ devri bulunur. @lem:pol-fixed-colourings gereğince $\rho^r$, $k^g$ kelimeyi sabitler.

$\gcd(r, n) = n/d$ olan $r$ değerleri, $0 \le j < d$ ve $\gcd(j, d) = 1$ olmak üzere $r = (n/d) j$ biçimindedir ve bunlardan $\varphi(d)$ tane vardır. @eq:pol-burnside içindeki terimleri $d$'ye göre gruplayın.
:::

$n = 6$ ve $k = 2$ için formül $(2^6 + 2^3 + 2 \cdot 2^2 + 2 \cdot 2)/6 = 14$ verir, @fig:pol-fixed-points ve @eq:smb-necklaces içindeki gibi. $n$ boncuklu kolyeler, Bölüm 9'daki ilkel kolyelerle ilişkilidir. @lem:mob-primitive gereğince her kolye, $d \mid n$ uzunluğunda ilkel bir $u$ için $u^{n/d}$ kelimesinin yörüngesidir. Böylece $N_k(n) = \sum_{d \mid n} M_k(d)$ olur, burada $M_k$, @eq:mob-lyndon içindeki sayıdır.

Formülün sayı teorik bir sonucu vardır.

::: corollary cor:pol-fermat (Fermat'nın küçük teoremi)
$p$ bir asal ve $k \ge 1$ olsun. O zaman $N_k(p) = (k^p - k)/p + k$ olur ve $p$, $k^p - k$'yı böler.
:::

::: proof
$p$'nin bölenleri $1$ ve $p$'dir ve $\varphi(p) = p - 1$'dir. Böylece $p \, N_k(p) = k^p + (p - 1) k$ olur, bu da formülü verir. $N_k(p)$ bir tam sayı olduğundan $p$, $k^p - k$'yı böler.
:::

::: lean cor:pol-fermat
:::

İspat aynı zamanda kolyeleri de sayar. Bütün harfleri aynı olan $k$ kelimeyi her çevirme sabit bırakır. Diğer her kelime için yörüngesinin büyüklüğü @thm:pol-orbit-stabilizer gereğince $p$'yi böler ve 1 değildir. Böylece diğer $k^p - k$ kelime $p$ büyüklüğünde yörüngelere ayrılır. [[fermat-little-theorem|Fermat'nın küçük teoreminin]] kolyelerle yapılan bu ispatı 1956'da S. W. Golomb tarafından yayımlandı.

## Bilezikler

Bir ipe dizilmiş boncuklardan oluşan bir kolye ters de çevrilebilir. Ters çevrilen kolye kelimeyi geriye doğru okur.

::: definition def:pol-bracelet (Bilezik)
$n$ boncuklu ve $k$ renkli bir **bilezik** (bracelet), $\{0, 1, \dots, n - 1\}$ yerlerinin $k$ renkle boyamalarının $D_n$ dihedral grubu altındaki bir yörüngesidir.
:::

::: lean def:pol-bracelet
:::

Her bilezik ya tek bir kolyedir ya da birbirinin ayna görüntüsü olan iki kolyenin birleşimidir. @fig:pol-bracelets içindeki resim, 6 boncuklu en küçük ikili örneği gösterir.

::: figure fig:pol-bracelets {fig=d2-pol-bracelets width=0.85}
$001011$ ve $001101$ kelimeleri farklı kolyelerdedir: hiçbir çevirme birini ötekine götürmez. Bir yansıma götürür, bu yüzden bunlar tek bir bileziktir. Sağdaki çember, soldakinin kesikli doğruya göre ayna görüntüsüdür ve her kelime, renkli işaretli boncuktan başlayarak saat yönünde okunur.
:::

::: theorem thm:pol-bracelets (Bileziklerin sayılması) {lean="none: rests on necklaces and the reflections"}
$n$ boncuklu ve $k$ renkli bileziklerin sayısı şudur:
$$ \frac{1}{2} N_k(n) + \begin{cases} \tfrac{1}{2} k^{(n+1)/2} & n \text{ tek} , \\ \tfrac{1}{4} \bigl( k^{n/2} + k^{n/2 + 1} \bigr) & n \text{ çift} . \end{cases} $$ {#eq:pol-bracelets}
:::

::: proof
$D_n$'nin $n$ çevirmesi, @thm:pol-necklaces ispatı gereğince @eq:pol-burnside toplamında $n N_k(n)$ sabit kelime verir. $\lvert D_n \rvert = 2n$'ye bölününce bu $N_k(n)/2$ olur.

$\tau_r$ yansıması $i$'yi $r - i$'ye gönderir ve $\tau_r^2 = e$'dir. Böylece $\tau_r$'nin her devri 1 ya da 2 yer içerir ve $2i \equiv r \pmod{n}$ ise $i$ sabit bir yerdir. $n$ tek sayı ise bu denkliğin tek bir çözümü vardır, bu yüzden $\tau_r$'nin $1 + (n - 1)/2 = (n + 1)/2$ devri olur. $n$ çift sayı ise $r$ çift sayıyken 2 çözümü vardır, $r$ tek sayıyken hiç çözümü yoktur. Böylece yansımaların $n/2$ tanesinin $2 + (n - 2)/2 = n/2 + 1$ devri, diğer $n/2$ tanesinin $n/2$ devri olur. @lem:pol-fixed-colourings lemmasını uygulayın ve $2n$'ye bölün.
:::

$n = 6$ ve $k = 2$ için $7 + (8 + 16)/4 = 13$ bilezik vardır. 14 kolyeden biri eksilir: @fig:pol-bracelets içindeki çift. $n \le 5$ ve iki renk için her kolye kendi ayna görüntüsüdür ve bilezikler kolyelerle aynıdır.

::: check chk:pol-burnside
1. 4 boncuklu ve 3 renkli kolyeleri sayın.
2. 5 boncuklu ve 2 renkli bilezikleri sayın ve kolyelerle karşılaştırın.
3. 12 boncuklu bir kolyeyi 8 yer çeviren çevirmenin kaç devri vardır ve 2 renkli kaç kelimeyi sabitler?
:::
