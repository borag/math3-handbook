---
title: "İki aykırı doğru"
source: content/G7-algebraic-varieties/11-cubic-surfaces/05-cubs-rational.md
source_hash: "5346229e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Beş ortak transversal

$l$ ve $m$, pürüzsüz bir $S$ kübik yüzeyi üzerinde iki aykırı doğru olsun. Böyle doğrular @cor:cubs-skew gereğince vardır. İkisini de kesen bir doğruya $l$ ile $m$'nin bir *transversali* deriz.

::: proposition prop:cubs-transversals (İki aykırı doğruyu kesen doğrular) {lean="none: the Lean files state the configuration of the 27 lines, but the lines of a smooth cubic surface that meet two skew lines need the five planes theorem, which is not there"}
$S$'nin tam beş doğrusu hem $l$'yi hem $m$'yi keser. Bu beş doğrunun hiçbir ikisi birbiriyle kesişmez.
:::

::: proof
$H_1, \dots, H_5$, $l$'den geçen üç teğetli düzlemler, $l_i, l_i'$ de @thm:cubs-five-planes teoremindeki doğrular olsun. $m$ doğrusu $l$ ile kesişmediğinden $H_i$ içinde bulunmaz. Demek ki $H_i$'yi tek bir $p$ noktasında keser ve $p$, $l_i$ ya da $l_i'$ üzerindedir. $p$ ikisinin de üzerindeyse $m$, $l_i$, $l_i'$, $S$'nin $p$'den geçen üç doğrusudur. @prop:cubs-three-lines gereğince bir düzlemde bulunurlar ve bu düzlem $H_i$'dir. Bu bir çelişkidir. Demek ki $m$, her çiftin tam olarak bir doğrusunu keser. $S$'nin $l$'yi kesen bütün doğruları bu çiftlerdedir, dolayısıyla beş ortak transversal vardır. Farklı çiftlerin doğruları kesişmez.
:::

## Bir kuadriğe dönüşüm

$S$'nin, $l$ ya da $m$ üzerinde olmayan bir $p$ noktasını alın. $p$'den geçen tam olarak bir doğru hem $l$'yi hem $m$'yi keser. Bu doğru $S$ içinde bulunmuyorsa $S$'yi $l$'nin bir noktasında, $m$'nin bir noktasında ve $p$'de keser. Demek ki $S$'nin bir noktası $l$'nin bir noktasını ve $m$'nin bir noktasını verir. Tersine, biri $l$ üzerinde, öteki $m$ üzerinde olan iki nokta bir doğru tanımlar ve bu doğru $S$ içinde bulunmuyorsa $S$ üzerindeki üçüncü noktası $p$'dir (@fig:cubs-skew). İki doğrunun noktalarından oluşan bir ikili, $\mathbb{P}^1 \times \mathbb{P}^1$'in bir noktasıdır. Şimdi bunu denklemlerle yazalım.

::: figure fig:cubs-skew {fig=g7-cubs-skew width=0.78}
Pürüzsüz bir kübik yüzeyin iki aykırı $l$ ve $m$ doğrusu ve bunların yüzey üzerindeki beş $n_1, \dots, n_5$ transversali. Kesikli doğru, $l$'nin bir noktasını $m$'nin bir noktasına birleştirir ve $p$ onun yüzey üzerindeki üçüncü noktasıdır.
:::

Koordinatları, $l$, $z = w = 0$ ve $m$, $x = y = 0$ olacak biçimde seçelim. $F$ iki doğru üzerinde de $0$ olduğundan $F$'nin her terimi $x, y$'den birini ve $z, w$'den birini içerir. Demek ki
$$ F = P + R , $$ {#eq:cubs-pr}
burada $P$'nin derecesi $x, y$'ye göre $2$ ve $z, w$'ye göre $1$, $R$'nin derecesi ise $x, y$'ye göre $1$ ve $z, w$'ye göre $2$'dir. Şöyle yazalım:
$$ P = zP_1(x, y) + wP_2(x, y) , \qquad R = xR_1(z, w) + yR_2(z, w) . $$ {#eq:cubs-pr-parts}
$l$'nin bir $[x : y : 0 : 0]$ noktasında $F$'nin türevleri $0, 0, P_1, P_2$'dir. $F$ pürüzsüz olduğundan $P_1$ ve $P_2$'nin $\mathbb{P}^1$ içinde ortak sıfırı yoktur. Aynı biçimde $R_1$ ve $R_2$'nin de ortak sıfırı yoktur.

$\mathbb{P}^1 \times \mathbb{P}^1$'in bir $q = ([x : y], [z : w])$ noktası için, $q$'ya ait doğrunun noktaları $[\sigma x : \sigma y : \tau z : \tau w]$'dir ve
$$ F(\sigma x, \sigma y, \tau z, \tau w) = \sigma\tau \, \big( \sigma P(x, y, z, w) + \tau R(x, y, z, w) \big) . $$ {#eq:cubs-third-point}
$\tau = 0$ ve $\sigma = 0$ sıfırları, $l$ ve $m$ üzerindeki noktalardır. Üçüncü sıfır $[\sigma : \tau] = [R : -P]$'dir.

::: theorem thm:cubs-rational (Pürüzsüz kübik yüzeyler rasyoneldir) {lean="none: Mathlib has no morphisms of a cubic surface to P^1 x P^1 and no birational equivalence of varieties, so this theorem has no statement there"}
$S$, yukarıdaki koordinatlarda iki aykırı $l$, $m$ doğrusu olan pürüzsüz bir kübik yüzey olsun.

1. $l$ ve $m$'nin dışında $\varphi([x : y : z : w]) = ([x : y], [z : w])$ olan bir $\varphi : S \to \mathbb{P}^1 \times \mathbb{P}^1$ morfizması vardır.
2. $\varphi$ bir birasyonel denkliktir ve tersi şudur:
$$ \psi : \mathbb{P}^1 \times \mathbb{P}^1 \dashrightarrow S , \qquad ([x : y], [z : w]) \mapsto [xR : yR : -zP : -wP] . $$ {#eq:cubs-psi}
3. $S$ bir rasyonel varyetedir.
:::

::: proof
*Madde 1.* $[x : y : z : w] \mapsto [z : w]$ dönüşümü $S \setminus l$ üzerinde bir morfizmadır. $l$'nin yakınında başka bir formül gerekir. $R$'nin her terimi $z$'yi ya da $w$'yi iki kez içerir, dolayısıyla $U$, $V$, terimleri $z$ ya da $w$ içeren $2$ dereceli formlar olmak üzere $R = zU + wV$'dir. $S$ üzerinde şu vardır:
$$ 0 = P + R = z(P_1 + U) + w(P_2 + V) . $$
Demek ki $S$'nin, iki tarafın da tanımlı olduğu bütün noktalarında $[z : w] = [-(P_2 + V) : P_1 + U]$ olur. $l$ üzerinde $U = V = 0$'dır ve $P_1$, $P_2$'nin ikisi birden $0$ değildir. Demek ki sağ taraf $l$'nin her noktasında tanımlıdır ve iki formül birlikte bir $S \to \mathbb{P}^1$ morfizması tanımlar. Simetri gereğince $[x : y]$ de bir morfizmaya genişler.

*Madde 2.* $\psi$'nin bileşenlerinin derecesi $x, y$'ye göre $2$ ve $z, w$'ye göre $2$'dir. @eq:cubs-third-point gereğince değerler $S$ içindedir. $P_1, P_2$'nin ortak sıfırı olmadığından ve aynısı $R_1, R_2$ için de doğru olduğundan $P$ de $R$ de $0$ değildir. Demek ki $\psi$ bir rasyonel dönüşümdür ve $P$ ile $R$'nin ikisinin birden $0$ olmadığı yerde tanımlıdır. $P$ ve $R$'nin ikisinin de $0$'dan farklı olduğu yerde $\varphi(\psi(q)) = q$ olur. Şimdi $p = [x : y : z : w] \in S$, $l$ ve $m$'nin dışında, $R(p) \ne 0$ olan bir nokta olsun. O zaman $P(p) = -R(p)$'dir, dolayısıyla
$$ \psi(\varphi(p)) = [xR : yR : -zP : -wP] = [xR : yR : zR : wR] = p . $$
Böyle noktalar vardır. $S$ indirgenemezdir ve hiçbir düzlemde bulunmaz; $R$ de $S$ üzerinde özdeş olarak $0$ değildir, çünkü $R$, $F = P + R$'nin bir katı değildir. Demek ki kullandığımız açık kümeler yoğundur ve $\varphi$ ile $\psi$, rasyonel dönüşümler olarak birbirinin tersidir.

*Madde 3.* $\mathbb{P}^1 \times \mathbb{P}^1$, $\mathbb{A}^1 \times \mathbb{A}^1 = \mathbb{A}^2$ açık kümesini içerir (@prop:mrat-product). Demek ki $\mathbb{P}^2$'ye birasyoneldir, $S$ de öyledir.
:::

$l$'nin noktalarında da dönüşümün geometrik bir anlamı vardır. $p = [x : y : 0 : 0] \in l$ için teğet düzlemin denklemi $zP_1(x, y) + wP_2(x, y) = 0$'dır. $l$'yi içerir ve $m$'yi $[z : w] = [-P_2 : P_1]$ noktasında keser. Demek ki $\varphi$'nin ikinci bileşeni $p$'yi $\mathbb{T}_pS \cap m$ noktasına gönderir.

::: example ex:cubs-fermat-map (Fermat yüzeyi)
$\operatorname{char} k \ne 3$ ve $\zeta \ne 1$, $1$'in bir küpkökü olsun; o zaman $1 + \zeta + \zeta^2 = 0$'dır. Fermat yüzeyi için $m$'yi $x + y = z + w = 0$, $l$'yi $x + \zeta y = z + \zeta w = 0$ alalım. $u_1 = x + y$, $u_2 = z + w$, $v_1 = x + \zeta y$, $v_2 = z + \zeta w$ formları koordinatlardır. $x + \zeta^2y = -\zeta(u_1 + \zeta v_1)$'dir, $z$ ve $w$ için de benzerdir. Demek ki
$$ x^3 + y^3 + z^3 + w^3 = -\zeta u_1v_1(u_1 + \zeta v_1) - \zeta u_2v_2(u_2 + \zeta v_2) = -\zeta(P + R) $$
olur; burada $P = u_1^2v_1 + u_2^2v_2$ ve $R = \zeta(u_1v_1^2 + u_2v_2^2)$'dir. @eq:cubs-psi gereğince yüzeyin $([u_1 : u_2], [v_1 : v_2])$ ikilisine ait noktasının yeni koordinatları $u_1R$, $u_2R$, $-v_1P$, $-v_2P$'dir. Bu, $27$ doğrunun dışındaki bütün noktaları polinomlarla verir. Transversaller $P$ ve $R$'nin beş ortak sıfırına aittir: $u_1 = v_2 = 0$ olan ve $u_2 = v_1 = 0$ olan ikililer ile $[u_1 : u_2] = [v_1 : v_2]$ ve $u_1^3 = -u_2^3$ olan üç ikili.
:::

::: check chk:cubs-rational
1. $\varphi$, $S$'nin hangi eğrilerini bir noktaya gönderir?
2. $P(q) = 0$ ve $R(q) \ne 0$ olan bir $q \in \mathbb{P}^1 \times \mathbb{P}^1$ alın. $\psi(q)$ nedir?
3. $S$'nin kaç doğrusu $l$'yi de $m$'yi de kesmez?
:::
