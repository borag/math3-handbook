---
title: Diller ve terimler
source: content/F2-logic/05-first-order-languages/02-fol-terms.md
source_hash: "f1b9933e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birinci mertebeden bir formül, tıpkı bir önerme formülü gibi, bir sembol dizgisidir. Bu kısım sembolleri belirler ve ilk dizgi türünü, yani terimleri tanımlar. Bir terim, aritmetikte $x + y$ ya da $S(0)$ teriminin yaptığı gibi, bir nesneyi adlandırır. Sonraki kısım formülleri terimlerden kurar.

## Semboller ve diller

Bazı semboller her birinci mertebeden dilde aynıdır. Bunlar mantıksal sembollerdir. Geri kalanlar konuya bağlıdır: aritmetik için $0$, $+$ ve $<$ gerekir, çizge teorisi için ise ayrıt bağıntısı için bir sembol gerekir.

::: definition def:fol-language (Birinci mertebeden dil)
*Mantıksal semboller* şunlardır:

1. her doğal sayı için bir tane olmak üzere $v_0, v_1, v_2, \dots$ değişkenleri;
2. $\bot$ sabiti, $\neg$, $\wedge$, $\vee$, $\to$ ve $\leftrightarrow$ bağlaçları ile $\forall$ ve $\exists$ niceleyicileri;
3. $=$ eşitlik sembolü ve $($ ile $)$ parantezleri.

Bir **birinci mertebeden dil** (first-order language) $\mathcal{L}$, mantıksal sembollerden ayrık, üç türden başka sembollerin bir kümesidir:

1. sabit sembolleri;
2. fonksiyon sembolleri; her birinin bir $n \geq 1$ doğal sayısı, *argüman sayısı* vardır;
3. bağıntı sembolleri; her birinin bir $n \geq 1$ doğal sayısı, argüman sayısı vardır.

Bu üç türün sembollerine **sabit sembolü** (constant symbol), **fonksiyon sembolü** (function symbol) ve **bağıntı sembolü** (relation symbol) denir. Argüman sayısı $n$ olan bir fonksiyon ya da bağıntı sembolü $n$-lidir; argüman sayısı $1$ ya da $2$ ise tekli ya da ikilidir.
:::

::: lean def:fol-language
:::

Değişkenler için $x$, $y$, $z$, $u$ ve $w$ yazarız, tıpkı önerme değişkenleri için $p$, $q$ ve $r$ yazdığımız gibi. Her değişken tek bir semboldür. Bir sabit sembolü bir nesneyi, $n$-li bir fonksiyon sembolü $n$ girdili bir işlemi, $n$-li bir bağıntı sembolü de $n$ nesne arasındaki bir bağıntıyı adlandıracaktır. Ama dilin kendisi bir anlam vermez. Dil, argüman sayılarıyla birlikte bir sembol listesidir ve anlamı @sec:fol-structures kısmı ekler.

Eşitlik sembolü mantıksal bir semboldür ve her zaman eşitlik anlamına gelecektir. Bağıntı sembolüne yüklem sembolü de denir, çünkü tekli bir bağıntı sembolü bir yüklemin (@def:predicate) yerine geçer.

::: example ex:fol-languages (Bazı diller)
1. Aritmetik dili $\mathcal{L}_{\mathrm{ar}} = \{0, S, +, \cdot, <\}$: bir $0$ sabit sembolü, tekli bir $S$ fonksiyon sembolü (“successor”, yani ardıl için; $n \mapsto n + 1$ fonksiyonu), ikili $+$ ve $\cdot$ fonksiyon sembolleri ve ikili bir $<$ bağıntı sembolü.
2. Sıralamalar dili $\{<\}$, tek bir ikili bağıntı sembolüyle.
3. Çizgeler dili $\{E\}$, ayrıtlar için tek bir ikili $E$ bağıntı sembolüyle.
4. Gruplar dili $\{e, \cdot\}$, bir $e$ sabit sembolü ve ikili bir $\cdot$ fonksiyon sembolüyle.
5. $\{c, f, R\}$ küçük dili; bir $c$ sabit sembolü, tekli bir $f$ fonksiyon sembolü ve ikili bir $R$ bağıntı sembolü vardır. Bu dili, belirli bir anlamı olmayan örneklerde kullanırız.
6. Boş dil $\varnothing$. Formülleri yine de $=$ kullanabilir.
:::

Bir dil sonsuz olabilir; örneğin her $r$ gerçek sayısı için bir $c_r$ sabit sembolü olan bir dil. Bölüm 7 böyle dilleri kullanır. Bu bölümde hiçbir şey dilin büyüklüğüne bağlı değildir.

## Terimler

Terim, değişkenlerden ve sabit sembollerinden fonksiyon sembolleriyle kurulan bir dizgidir. Resmî biçim, @ex:plf-polish örneğindeki Polonya gösteriminin bağlaçlar için yaptığı gibi, her fonksiyon sembolünü argümanlarından önce koyar ve parantez kullanmaz.

::: definition def:fol-term (Terim)
$\mathcal{L}$ bir dil olsun. Her $\tau_k$ dizgisi aşağıdakilerden biri olan sonlu bir $\tau_1, \dots, \tau_m$ dizgi dizisine *terim kuruluş dizisi* denir:

1. bir değişken ya da $\mathcal{L}$'nin bir sabit sembolü, ya da
2. $\mathcal{L}$'nin $n$-li bir $f$ fonksiyon sembolü ve $i_1, \dots, i_n < k$ indisleri için $f \tau_{i_1} \tau_{i_2} \cdots \tau_{i_n}$.

Bir terim kuruluş dizisinin son dizgisine $\mathcal{L}$'nin bir **terim**i (term) denir.
:::

::: lean def:fol-term
:::

Formüllerde olduğu gibi, bir terim kuruluş dizisindeki her dizgi bir terimdir. Her terim ya bir değişkendir, ya bir sabit sembolüdür, ya da $n$-li bir $f$ ve daha kısa $t_1, \dots, t_n$ terimleri için $f t_1 \cdots t_n$ biçimindedir. Tersine, bu dizgiler terimdir. Yani terimler kümesi, değişkenleri ve sabit sembollerini içeren ve fonksiyon sembolleri altında kapalı olan en küçük dizgi kümesidir. Değişkeni olmayan bir terime *kapalı terim* denir.

::: example ex:fol-term (Aritmetikte bir terim)
$\mathcal{L}_{\mathrm{ar}}$ içinde $\cdot + x S 0 y$ dizgisi bir terimdir, çünkü şu terim kuruluş dizisi vardır:
$$
x, \quad 0, \quad S0, \quad + x S 0, \quad y, \quad \cdot + x S 0 y .
$$
Alışılmış gösterimde bu terim $(x + S(0)) \cdot y$ olur. $S 0 0$, $+ x$ ve $x y$ dizgileri terim değildir: her birinde ya ilk sembol için argüman sayısı yanlıştır ya da birden fazla sembol vardır ve başta fonksiyon sembolü yoktur.
:::

Resmî biçimde parantez yoktur ama okuması zordur. Terimler hakkında yazarken alışılmış gösterimi kullanırız: $f t_1 \cdots t_n$ için $f(t_1, \dots, t_n)$, harf olmayan ikili bir sembol için $t_1 + t_2$ ve $t_1 \cdot t_2$, gerekli yerlerde parantezle. Bu, Bölüm 1'de dış parantezleri atmamız gibi, nasıl yazdığımızla ilgili bir anlaşmadır. Terimin kendisi, Polonya biçimindeki dizgidir.

## Terimlerin tek türlü okunabilirliği

Bir terim yalnızca tek bir biçimde okunabilmelidir, yoksa bir yapıdaki değeri tanımlı olmaz. Bölüm 1 bunu formüller için parantezleri sayarak ispatladı (@thm:plf-unique-readability). Terimlerde parantez yoktur, bu yüzden argüman sayılarını sayarız. Her sembole bir *ağırlık* verelim: bir değişkenin ve bir sabit sembolünün ağırlığı $1$, $n$-li bir fonksiyon sembolünün ağırlığı $1 - n$ olsun. Bir dizginin ağırlığı, sembollerinin ağırlıklarının toplamıdır.

::: lemma lem:fol-term-weight (Terimlerin ağırlıkları)
Her terimin ağırlığı $1$'dir ve bir terimin boş olmayan her öz başlangıç diliminin ağırlığı en çok $0$'dır.
:::

::: proof
@thm:plf-induction-formulas teoremindeki gibi, terimler üzerinde tümevarımla. Bir değişkenin ya da bir sabit sembolünün ağırlığı $1$'dir ve boş olmayan öz başlangıç dilimi yoktur. $t = f t_1 \cdots t_n$ olsun ve iddianın $t_1, \dots, t_n$ için doğru olduğunu varsayalım. O zaman $t$'nin ağırlığı $(1 - n) + n \cdot 1 = 1$'dir. $t$'nin boş olmayan bir öz başlangıç dilimi, $1 \leq i \leq n$ olan bir $i$ ve $t_i$'nin bir başlangıç dilimi $u$ için $f t_1 \cdots t_{i - 1} u$ biçimindedir; $i = n$ iken $u \neq t_n$'dir. $u$ boşsa ya da $t_i$'nin öz başlangıç dilimiyse, $u$'nun ağırlığı en çok $0$'dır ve dilimin ağırlığı en çok $(1 - n) + (i - 1) + 0 = i - n \leq 0$ olur. $u = t_i$ ise $i < n$'dir ve dilimin ağırlığı $(1 - n) + i \leq 0$ olur.
:::

::: corollary cor:fol-term-no-prefix (Hiçbir terim başka bir terimle başlamaz)
Hiçbir terim, başka bir terimin öz başlangıç dilimi değildir.
:::

::: proof
Bir terimin ağırlığı $1$'dir ve bir terimin boş olmayan bir öz başlangıç diliminin ağırlığı en çok $0$'dır.
:::

::: theorem thm:fol-unique-readability (Terimlerin tek türlü okunabilirliği)
Her $t$ terimi şu biçimlerden tek birindedir: bir değişken, bir sabit sembolü ya da $n$-li bir $f$ fonksiyon sembolü ve $t_1, \dots, t_n$ terimleri için $f t_1 \cdots t_n$. Son durumda $f$ ve $t_1, \dots, t_n$ terimleri $t$ tarafından belirlenir.
:::

::: proof
$t$'nin ilk sembolü biçimi belirler ve son durumda bu sembol $f$'dir. $t_i$ ve $u_i$ terimleri için $f t_1 \cdots t_n = f u_1 \cdots u_n$ olsun. $f$'yi çıkarın: $t_1 \cdots t_n$ ve $u_1 \cdots u_n$ dizgileri eşittir. O zaman $t_1$ ve $u_1$'den biri ötekinin başlangıç dilimidir, dolayısıyla @cor:fol-term-no-prefix gereğince $t_1 = u_1$ olur. $t_1$'i iki dizgiden de çıkarın ve aynı gerekçeyi $t_2$ ve $u_2$ için tekrarlayın, böyle $t_n = u_n$'ye kadar sürdürün.
:::

::: lean thm:fol-unique-readability
:::

Böylece, her önerme formülünün @cor:plf-unique-tree gereğince olduğu gibi, her terimin tek bir oluşum ağacı vardır. Yapraklar değişkenler ve sabit sembolleridir, her iç düğüm bir fonksiyon sembolüdür ve her argüman için bir çocuğu vardır. @fig:fol-term-tree içindeki resim, @ex:fol-term örneğindeki terimin ağacını gösterir.

::: figure fig:fol-term-tree {fig=f2-fol-term-tree width=0.85}
$\cdot + x S 0 y$ teriminin, yani $(x + S(0)) \cdot y$ teriminin oluşum ağacı. Her iç düğüm bir fonksiyon sembolüdür ve her argüman için bir çocuğu vardır. Her sembolün yanında ağırlığı yazılıdır; sağdaki tablo dizginin sembollerini ağırlıkları ve ara toplamlarıyla listeler. Bütün dizginin ağırlıklarının toplamı $1$, her öz başlangıç diliminin ağırlıklarının toplamı ise en çok $0$'dır.
:::

Tek türlü okunabilirlik, @thm:plf-recursion-formulas ile aynı ispatla, terimler üzerinde özyinelemeyle tanım yapmayı sağlar. Örneğin bir $t$ teriminin değişkenlerinin $\operatorname{var}(t)$ kümesi, bir $x$ değişkeni için $\{x\}$, bir sabit sembolü için $\varnothing$, $f t_1 \cdots t_n$ için de $\operatorname{var}(t_1) \cup \dots \cup \operatorname{var}(t_n)$ olur. Bir terimin bir yapıdaki değeri (@prop:fol-term-value) ve bir değişkenin yerine bir terim koymak (@def:fol-term-substitution) aynı biçimde tanımlanır.

Bir program bir terimi dizgisi olarak değil, ağacı olarak saklar. examples/F2/fol paketinde bir `Term` tipi vardır: bir değişken adı ya da bir fonksiyon sembolü ile argüman terimlerinin bir listesi. Orada bir sabit sembolü, argümanı olmayan bir fonksiyon sembolüdür. `Vars` fonksiyonu $\operatorname{var}(t)$'yi yukarıdaki özyinelemeyle hesaplar ve `String` terimi alışılmış gösterimle yazdırır.

::: check chk:fol-terms
1. $\mathcal{L}_{\mathrm{ar}}$ içinde $S(x + S(S(0))) \cdot (y + 0)$ terimini Polonya biçiminde yazın ve ağırlığını verin.
2. Şu dizgilerden hangileri $\mathcal{L}_{\mathrm{ar}}$ terimidir: $+ + x y z$, $+ x + y$, $S S S 0$, $\cdot 0$?
3. Bir terimde $k$ tane ikili fonksiyon sembolü var, başka fonksiyon sembolü ve hiç sabit sembolü yok. Terimde, tekrarlarıyla sayılırsa, kaç değişken vardır?
:::
