---
title: Süpertekil ve sıradan eğriler
source: content/T4-elliptic-curves/06-curves-finite-fields/05-ecff-supersingular.md
source_hash: "8eadf2d8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:ecff-counting içindeki tablolar, asalların yarısında tam olarak $p + 1$ noktası olan iki eğri gösterdi. Bunlar, $p$ karakteristiğinde farklı davranan bir eğri sınıfının ilk örnekleridir.

## Tanım

::: definition def:ecff-supersingular (Süpertekil ve sıradan eğriler)
$E$, $\mathbb{F}_q$ üzerinde, $q = p^k$ ve Frobenius izi $a$ olan bir eliptik eğri olsun. $p \mid a$ ise $E$'ye **süpertekil eliptik eğri** (supersingular elliptic curve), aksi hâlde **sıradan eliptik eğri** (ordinary elliptic curve) denir.
:::

$q = p \ge 5$ asalı için Hasse sınırı, $p > 4$ olduğundan $|a_p| \le 2\sqrt{p} < p$ verir. Bu yüzden $p \mid a_p$ yalnızca $a_p = 0$ iken olur: eğri ancak ve ancak $\#E(\mathbb{F}_p) = p + 1$ ise süpertekildir. $p = 2$ ve $p = 3$ için $a_p = \pm p$ değerlerine de izin verilir. $y^2 + y = x^3 - x$ eğrisi için $a_3 = -3$ olur, dolayısıyla eğri 3'te süpertekildir, ama nokta sayısı olan $7$, $4$'ten farklıdır.

Başka nitelemeler de vardır. $E[p]$, $pP = O$ olan $P \in E(\overline{\mathbb{F}}_q)$ noktalarının grubu olsun. O zaman $E$ ancak ve ancak $E[p] = \{O\}$ ise süpertekildir, ancak ve ancak $E[p] \cong \mathbb{Z}/p$ ise sıradandır [@silverman2009, Teorem V.3.1 ve Alıştırma 5.10]. Bölüm 9, süpertekil bir eğrinin endomorfizmalarının değişmeli olmayan bir halka oluşturabileceğini gösterir.

## İki aile

::: proposition prop:ecff-x3-minus-x ($p \equiv 3 \pmod 4$ için $y^2 = x^3 - x$ eğrisi)
$p$, $p \equiv 3 \pmod 4$ olan bir asal ve $E$, $\mathbb{F}_p$ üzerinde $y^2 = x^3 - x$ eğrisi olsun. O zaman $\#E(\mathbb{F}_p) = p + 1$ olur, yani $a_p = 0$ ve $E$ süpertekildir.
:::

::: proof
Diskriminant 64'tür, bu yüzden tek sayı olan $p$ için $E$, $\mathbb{F}_p$ üzerinde bir eliptik eğridir. $f(x) = x^3 - x$ ve $S = \sum_{x \in \mathbb{F}_p} \left(\frac{f(x)}{p}\right)$ alalım. $x$, $\mathbb{F}_p$ üzerinde dolaşırken $-x$ de dolaşır, bu yüzden $S = \sum_x \left(\frac{f(-x)}{p}\right)$ olur. Şimdi $f(-x) = -f(x)$ ve $(p - 1)/2$ tek sayı olduğundan @thm:qres-supplements gereğince $\left(\frac{-1}{p}\right) = (-1)^{(p-1)/2} = -1$ olur. @prop:qres-multiplicative gereğince
$$ S = \sum_x \left(\frac{-1}{p}\right)\left(\frac{f(x)}{p}\right) = -S . $$
Böylece $S = 0$ olur ve @prop:ecff-legendre-count, $\#E(\mathbb{F}_p) = p + 1$ verir.
:::

::: proposition prop:ecff-x3-plus-1 ($p \equiv 2 \pmod 3$ için $y^2 = x^3 + 1$ eğrisi)
$p$, $p \equiv 2 \pmod 3$ ve $p \ge 5$ olan bir asal, $E$ de $\mathbb{F}_p$ üzerinde $y^2 = x^3 + 1$ eğrisi olsun. O zaman $\#E(\mathbb{F}_p) = p + 1$ olur, yani $a_p = 0$ ve $E$ süpertekildir.
:::

::: proof
Diskriminant $-432 = -2^4 \cdot 3^3$'tür, bu yüzden $p \ge 5$ için $E$, $\mathbb{F}_p$ üzerinde bir eliptik eğridir. $p - 1 \equiv 1 \pmod 3$ olduğundan 3 ile $p - 1$ aralarında asaldır. Bu yüzden $x \mapsto x^3$ dönüşümü, mertebesi $p - 1$ olan $\mathbb{F}_p^\times$ devirli grubunda birebirdir ve $0 \mapsto 0$ ile birlikte $\mathbb{F}_p$'nin bir birebir örten dönüşümü olur. Dolayısıyla $x$, $\mathbb{F}_p$ üzerinde dolaşırken $u = x^3 + 1$ de $\mathbb{F}_p$ üzerinde tam birer kez dolaşır ve şu eşitlik elde edilir:
$$ \sum_x \left(\frac{x^3 + 1}{p}\right) = \sum_{u \in \mathbb{F}_p} \left(\frac{u}{p}\right) = \frac{p - 1}{2} - \frac{p - 1}{2} = 0 , $$
burada son adım @prop:qres-half gereğincedir. @prop:ecff-legendre-count, $\#E(\mathbb{F}_p) = p + 1$ verir.
:::

Öbür asallarda iki eğri de sıradandır. $y^2 = x^3 - x$ ve $p \equiv 1 \pmod 4$ için $p = A^2 + B^2$ yazın; burada $B$ çift sayıdır ve $A + B \equiv 1 \pmod 4$ olur. O zaman $a_p = 2A$ olur; bu formül Gauss'a kadar uzanır [@irelandrosen1990, Bölüm 18]. $p$ bir kare olmadığından $A \ne 0$ ve $a_p \ne 0$ olur. $p = 13 = 3^2 + 2^2$ için $A = 3$ ve $a_{13} = 6$ bulunur; tablodaki değer de budur. @fig:ecff-supersingular içindeki resim iki tür asalı gösterir.

::: figure fig:ecff-supersingular {fig=t4-ecff-supersingular width=0.9}
$p < 200$ koşulunu sağlayan ve tek sayı olan 45 asal için $y^2 = x^3 - x$ eğrisinin $a_p = p + 1 - \#E(\mathbb{F}_p)$ izi. $p \equiv 3 \pmod 4$ olan 24 asal eksen üzerinde $a_p = 0$ verir. $p \equiv 1 \pmod 4$ olan 21 asal, $\pm 2\sqrt{p}$ eğrileri arasında sıfırdan farklı değerler verir.
:::

## Her değer ortaya çıkar

Hasse sınırı, $\mathbb{F}_p$ üzerinde $2\lfloor 2\sqrt{p} \rfloor + 1$ nokta sayısına yer bırakır. Deuring, tek kısıtın bu sınır olduğunu gösterdi.

::: theorem thm:ecff-deuring (Deuring teoremi)
$p$ bir asal ve $m$, $|m| \le 2\sqrt{p}$ olan bir tam sayı olsun. O zaman $\mathbb{F}_p$ üzerinde tam olarak $p + 1 - m$ noktası olan, yani $a_p = m$ olan bir eliptik eğri vardır.
:::

Deuring bunu, eğrileri karakteristik 0'a yükselterek ve karmaşık çarpımı olan eğrileri sayarak ispatladı [@deuring1941]. Biz ispatlamıyoruz. $p = 101$ için aralık $[82, 122]$'dir ve $a, b \in \mathbb{F}_{101}$ olmak üzere $y^2 = x^3 + ax + b$ eğrileri 41 sayının hepsini verir (@fig:ecff-hasse-interval). İki uç en seyrek ortaya çıkar, her biri 25 kez; ortadaki 102 sayısı ise en sık ortaya çıkar. William Waterhouse 1969'da, her asal kuvveti $q$ için $\mathbb{F}_q$ üzerinde hangi izlerin ortaya çıktığını buldu.

$\mathbb{F}_5$ üzerinde sınır $2, \dots, 10$ arasındaki dokuz sayıya izin verir. $4a^3 + 27b^2 \ne 0$ olan 20 tane $(a, b) \in \mathbb{F}_5^2$ ikilisi bunların hepsini verir.

| $\#E(\mathbb{F}_5)$ | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|
| $a_5$ | 4 | 3 | 2 | 1 | 0 | $-1$ | $-2$ | $-3$ | $-4$ |
| $(a, b)$ ikilileri | 1 | 2 | 3 | 2 | 4 | 2 | 3 | 2 | 1 |
| $y^2 = f(x)$ eğrisi için $f(x)$ | $x^3 + 2x$ | $x^3 + 4x + 2$ | $x^3 + x$ | $x^3 + 3x + 2$ | $x^3 + 1$ | $x^3 + 2x + 1$ | $x^3 + 4x$ | $x^3 + x + 1$ | $x^3 + 3x$ |

$N$ ve $12 - N$ sayıları eşit sıklıkta ortaya çıkar. Aynı gerekçe her $p \ge 5$ için geçerlidir ve $N$ ile $2p + 2 - N$ sayılarını eşler. $\mathbb{F}_p$ içinde bir kare olmayan $d$ seçin ve $f(x) = x^3 + ax + b$ ile $f_d(x) = x^3 + d^2 a x + d^3 b$ alın. O zaman $f_d(dx) = d^3 f(x)$ olur ve $d^3$ kare değildir. Bu yüzden $\left(\frac{f_d(dx)}{p}\right) = -\left(\frac{f(x)}{p}\right)$ olur. $x$, $\mathbb{F}_p$ üzerinde dolaşırken $dx$ de dolaşır ve @eq:ecff-legendre-count, $y^2 = f(x)$ eğrisinin $a_p$ izini $y^2 = f_d(x)$ eğrisi için $-a_p$'ye çevirir. $4(d^2a)^3 + 27(d^3b)^2 = d^6(4a^3 + 27b^2)$ olduğundan $(a, b) \mapsto (d^2 a, d^3 b)$ dönüşümü, $4a^3 + 27b^2 \neq 0$ olan ikililerin birebir örten bir dönüşümüdür. $\mathbb{F}_5$ üzerinde $d = 2$ ile $y^2 = x^3 + 2x$ eğrisi $y^2 = x^3 + 3x$ eğrisine dönüşür.

::: figure fig:ecff-hasse-interval {fig=t4-ecff-hasse-interval width=0.9}
$p = 101$ için Hasse aralığı $[82, 122]$ içindeki 41 $N$ tam sayısının her biri için, $y^2 = x^3 + ax + b$ eğrisinin $N$ noktası olduğu, $4a^3 + 27b^2 \ne 0$ olan $(a, b) \in \mathbb{F}_{101}^2$ ikililerinin sayısı. Her sütunun yüksekliği pozitiftir. 10 100 ikili, 102 noktalı 700 eğri verir; bunlar süpertekil eğrilerdir.
:::

::: check chk:ecff-supersingular
1. $y^2 = x^3 + 1$ eğrisi $\mathbb{F}_{11}$ üzerinde süpertekil midir? $\mathbb{F}_{13}$ üzerinde?
2. $\mathbb{F}_3$ üzerindeki süpertekil eğrilere hangi $\#E(\mathbb{F}_3)$ sayıları karşılık gelir?
3. $y^2 = x^3 - x$ için $a_{17}$ değerini $17 = A^2 + B^2$ yazarak bulun ve tabloyla karşılaştırın.
:::
