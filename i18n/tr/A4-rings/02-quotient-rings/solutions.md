---
title: Çözümler
source: content/A4-rings/02-quotient-rings/solutions.md
source_hash: "e3166513"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rquo-quotients
1. $100 = 14 \cdot 7 + 2$ ve $45 = 6 \cdot 7 + 3$, bu yüzden çarpım $\bar 2 \cdot \bar 3 = \bar 6$ olur.
2. $\alpha^2 = -1$ ve $\alpha^3 = -\alpha$ olduğundan sınıf $-\alpha - 2 + 3 = 1 - \alpha$ olur.
3. $(2 + i)^2 = 3 + 4i$ ve temsilcisi $0 + 1 \cdot i = i$ olur.
4. $0 + 2\mathbb{Z}$ ve $2 + 2\mathbb{Z}$ sınıfları eşittir. $b = \tfrac12$ ile kural birinci için $0 + 2\mathbb{Z}$, ikinci için $1 + 2\mathbb{Z}$ verir ve $1 \notin 2\mathbb{Z}$ olur.
:::

::: answer chk:rquo-first
1. $0$ noktasında değerlendirme $\mathbb{Q}[x]$'i $\mathbb{Q}$'ya örten biçimde gönderir ve çekirdeği $(x)$ olur. Yani $\mathbb{Q}[x]/(x) \cong \mathbb{Q}$.
2. Evet, çünkü $2^2 = 4 \equiv -1 \pmod 5$ olduğundan @ex:rquo-gaussian-z5 içindeki ispat $3$ yerine $2$ ile çalışır. $a + bi = -b(2 - i) + (a + 2b)$ ve $5 = (2 - i)(2 + i)$ olduğundan çekirdek $(2 - i)$ olur.
3. $x^2 - x = x(x - 1)$, $0$ ve $1$ noktalarında sıfır olur.
:::

::: answer chk:rquo-correspondence
1. $18$'i bölen her $d$ için bir ideal $(\bar d)$ vardır: $d = 1, 2, 3, 6, 9, 18$ ve bunların sırasıyla $18, 9, 6, 3, 2, 1$ elemanı vardır.
2. $\gcd(6, 20) = 2$ olduğundan $\mathbb{Z}/20$ içinde $(\bar 6) = (\bar 2)$ olur. Bu, $2\mathbb{Z}$ ile eşleşir.
3. $(\mathbb{Z}/30)/(\bar 6) \cong \mathbb{Z}/6$.
4. $n = 3(c + di)$ tam sayısı için $d = 0$ gerekir, bu yüzden $S \cap I = 3\mathbb{Z}$ olur. $S + I = \{a + 3di\}$ ise $3 \mid b$ olan $a + bi$ sayılarının kümesidir.
:::

::: answer chk:rquo-prime-maximal
1. $(4)$ ne asaldır ne maksimaldir, çünkü $2 \cdot 2 \in (4)$. $(7)$ asal ve maksimaldir. $(0)$ asaldır ama maksimal değildir.
2. $\mathbb{Q}[x]/(x) \cong \mathbb{Q}$ bir cisimdir, bu yüzden $(x)$, $\mathbb{Q}[x]$ içinde maksimaldir. $\mathbb{Z}[x]$ içinde bölüm halkası $\mathbb{Z}$ olur, bu yüzden orada $(x)$ maksimal değildir.
3. @exr:rquo-primes-zn gereğince bunlar $(\bar 2)$ ve $(\bar 3)$ olur.
4. Evet. $f \mapsto \overline{f(0)}$ dönüşümü $\mathbb{F}_3$'e örtendir ve çekirdeği @ex:rquo-zx-chain içindeki gibi $(3, x)$ olur.
:::

::: answer chk:rquo-zorn
1. $(2)$, $(3)$ ve $(5)$: $60$'ın her asal çarpanı için bir tane. Toplam üç tane vardır.
2. $a - b \in U$ ispatında: $U$'nun iki elemanı $\mathcal{C}$'nin aynı ideali içinde olmalıdır.
3. Hayır. $M_0$ içindedir ve $f(t) = t$ fonksiyonu $M_0$ içinde olup ideal içinde değildir, çünkü $f(1) = 1$. Yani $M_0$ onu içeren maksimal bir idealdir, $M_1$ de öyledir.
:::

::: answer chk:rquo-adjoin
1. $\mathbb{F}_7$ içindeki kareler $0, 1, 2, 4$ olur, bu yüzden $x^2 + 1$'in kökü yoktur ve indirgenemezdir. @ex:rquo-two-steps içindeki gibi $\mathbb{Z}[i]/(7) \cong \mathbb{F}_7[x]/(x^2 + 1)$ bir cisimdir.
2. $\alpha + 1 = \alpha^3$ ve $\alpha^2 + \alpha = \alpha^4$ olduğundan çarpım $\alpha^7 = 1$ olur.
3. $(3 + \sqrt 2)(3 - \sqrt 2) = 7$ olduğundan ters $(3 - \sqrt 2)/7$ olur.
4. Polinom $0$, $1$ ve $2$ noktalarında $1$ değerini alır, bu yüzden indirgenemezdir ve cismin $3^3 = 27$ elemanı vardır.
:::

::: answer chk:rquo-linear
1. $T^2(x, y) = T(y, 2x) = (2x, 2y)$, yani $T^2 = 2I$. $T$, $I$'nın katı olmadığından $m_T = x^2 - 2$ olur. Bu polinom $\mathbb{Q}$ üzerinde indirgenemezdir, bu yüzden $\mathbb{Q}[T] \cong \mathbb{Q}(\sqrt 2)$ bir cisimdir.
2. Hayır. $m_T = x(x - 1)$ indirgenemez değildir ve $T(T - I) = 0$ iken $T \neq 0$ ve $T \neq I$.
:::

## Alıştırmalar

::: solution exr:rquo-tables-z2x
1. Katsayıları 2 modülünde indirgeyin ve $x^2$'nin katlarını atın: her sınıf, $a, b \in \{0, 1\}$ olmak üzere bir $a + bx$ içerir. $(2, x^2)$ elemanlarında $1$ ve $x$'in katsayıları çifttir, bu yüzden bu dört sınıf birbirinden farklıdır.
2. Toplam, $a$ ve $b$'nin 2 modülünde toplanmasıdır, bu yüzden her eleman kendisinin negatifidir. Çarpım için $\alpha^2 = 0$, $\alpha(1 + \alpha) = \alpha$ ve $(1 + \alpha)^2 = 1 + 2\alpha + \alpha^2 = 1$ olur. $1$ elemanı birim elemandır ve $0$ ile herhangi bir şeyin çarpımı $0$'dır.
3. Tersinir elemanlar $1$ ve $1 + \alpha$'dır. Tek sıfır bölen $\alpha$'dır, çünkü $\alpha \cdot \alpha = 0$. Nilpotent elemanlar $0$ ve $\alpha$'dır.
4. Hiçbiriyle izomorf değildir. $R$ içinde $1 + 1 = 0$ olur ama $\mathbb{Z}/4$ içinde olmaz. Ayrıca $R$'nin sıfırdan farklı bir nilpotent elemanı vardır, bir cismin ise yoktur.
:::

::: solution exr:rquo-x2-plus-1
- $\mathbb{R}[x]$: maksimal, çünkü bölüm halkası $\mathbb{C}$'dir (@ex:rquo-complex).
- $\mathbb{C}[x]$: maksimal değil. $x^2 + 1 = (x - i)(x + i)$ ve $(\alpha - i)(\alpha + i) = 0$.
- $\mathbb{F}_2[x]$: maksimal değil. $x^2 + 1 = (x + 1)^2$ ve $\alpha + 1$ bir sıfır bölendir (@ex:rquo-f2-not-field).
- $\mathbb{F}_3[x]$: maksimal (@ex:rquo-f9).
- $\mathbb{F}_5[x]$: maksimal değil. $x^2 + 1 = (x - 2)(x + 2)$ ve $(\alpha - 2)(\alpha + 2) = 0$.
:::

::: solution exr:rquo-order-zi-3
$(n)$ ideali, $n(c + di) = nc + ndi$ biçimindeki sayıların kümesidir. Yani $a + bi$ ve $a' + b'i$, ancak ve ancak $n$ hem $a - a'$ hem $b - b'$ sayısını bölüyorsa aynı sınıftadır. $a$ ve $b$ yerine $n$ ile bölümlerinden kalanları koyun: bu, $0 \leq a, b \leq n - 1$ olan bir temsilci verir ve aynı sınıftaki bu tür iki temsilci eşittir. Bunlardan $n \cdot n$ tane vardır. $n = 3$ için bunlar, boyalı karonun dokuz noktasıdır.
:::

::: solution exr:rquo-zx-mod-x
1. $a$ noktasında değerlendirme $\mathbb{Z}[x]$'i $\mathbb{Z}$'ye örten biçimde gönderir. $x - a$ monik olduğundan bölme $\mathbb{Z}$ üzerinde çalışır: $f = q \cdot (x - a) + f(a)$. Yani ancak ve ancak $f \in (x - a)$ ise $f(a) = 0$ olur ve birinci izomorfizma teoremi $\mathbb{Z}[x]/(x - a) \cong \mathbb{Z}$ verir.
2. $x$'in $\alpha$ sınıfı sıfırdan farklıdır ama $\alpha^2 = 0$. Sınıflar, $a, b \in \mathbb{Z}$ olmak üzere $a + b\alpha$ biçimindedir ve $(a + b\alpha)^k = a^k + k a^{k-1} b \alpha$ olur. Yani $a + b\alpha$, ancak ve ancak $a = 0$ ise nilpotenttir. Nilpotent elemanlar $b\alpha$ biçimindekilerdir.
3. Hayır. $x^2 - x = x(x - 1)$ olduğundan $\alpha(\alpha - 1) = 0$ olur ve iki çarpan da sıfırdan farklıdır, çünkü $x^2 - x$, birinci dereceden sıfırdan farklı bir polinomu bölmez.
:::

::: solution exr:rquo-primes-zn
@thm:rquo-correspondence gereğince $\mathbb{Z}/n$'nin idealleri, $d \mid n$, $d \geq 1$ olmak üzere $(\bar d)$ idealleridir. @prop:rquo-third-isomorphism gereğince $(\mathbb{Z}/n)/(\bar d) \cong \mathbb{Z}/d$. @thm:rquo-prime-maximal gereğince $(\bar d)$ ideali, ancak ve ancak $\mathbb{Z}/d$ bir tamlık bölgesi ise asaldır ve ancak ve ancak $\mathbb{Z}/d$ bir cisim ise maksimaldir. @cor:rquo-zn-field gereğince ikisi de ancak ve ancak $d$ asal ise gerçekleşir. $n = 60$ için asal idealler $(\bar 2)$, $(\bar 3)$ ve $(\bar 5)$'tir.
:::

::: solution exr:rquo-zi-mod-1-plus-i
$\mathbb{F}_2$ içinde $1^2 = 1 = -1$ olur, bu yüzden $\bar 1$, $i$'nin rolünü oynar. Toplamlar açıktır. Çarpımlar için $(a + bi)(c + di)$'nin $\varphi$ altındaki görüntüsü $\overline{ac - bd + ad + bc}$ olur ve $(a + b)(c + d) = ac + ad + bc + bd$. İkisi $2bd$ kadar farklıdır ve bu sayı çifttir. Dönüşüm örtendir, çünkü $\varphi(1) = \bar 1$.

Çekirdek $1 + i$'yi içerir. Tersine, $a + b$ çift olsun. O zaman $a - b$ de çifttir; $a - b = 2k$ olsun. Bu durumda şu eşitlik sağlanır:
$$ a + bi = b(1 + i) + (a - b) = b(1 + i) + (1 + i)(1 - i)k . $$
Yani çekirdek $(1 + i)$'dir ve $\mathbb{Z}[i]/(1 + i) \cong \mathbb{F}_2$. $\mathbb{F}_2$ bir cisim olduğundan $(1 + i)$ maksimaldir.
:::

::: solution exr:rquo-build-f8
1. $x^3 + x^2 + 1$ polinomu $0$ ve $1$ noktalarında $1$ değerini alır ve derecesi 3'tür, bu yüzden indirgenemezdir. @thm:rquo-adjoin-root gereğince $K$, $2^3 = 8$ elemanlı bir cisimdir.
2. $\beta^3 = \beta^2 + 1$ ile: $\beta^0 = 1$, $\beta$, $\beta^2$, $\beta^3 = \beta^2 + 1$, $\beta^4 = \beta^2 + \beta + 1$, $\beta^5 = \beta + 1$, $\beta^6 = \beta^2 + \beta$ ve $\beta^7 = \beta^3 + \beta^2 = 1$. Yedi kuvvet birbirinden farklıdır, bu yüzden $\beta$'nın mertebesi 7'dir.
3. $\gamma = \alpha^2 + 1 = \alpha^6$. O zaman $\gamma^2 = \alpha^{12} = \alpha^5$ ve $\gamma^3 = \alpha^{18} = \alpha^4$. Yani $\gamma^3 + \gamma^2 + 1 = (\alpha^2 + \alpha) + (\alpha^2 + \alpha + 1) + 1 = 0$. Demek ki $\gamma$ noktasında değerlendirme $x^3 + x^2 + 1$'i sıfırlar ve @prop:rquo-universal gereğince $\beta \mapsto \gamma$ olan, $K$'den çıkan bir homomorfizma verir. $K$ bir cisim olduğundan birebirdir, iki cismin de sekiz elemanı olduğundan örtendir.
:::

::: solution exr:rquo-third-proof
$\pi : R \to R/I$ bölüm dönüşümü örtendir, bu yüzden @prop:rquo-image-preimage gereğince $J/I = \pi(J)$ bir idealdir. $R \to R/J$ bölüm dönüşümü $I$'yı sıfırlar, çünkü $I \subseteq J$. @prop:rquo-universal gereğince $\psi(a + I) = a + J$ olan bir $\psi : R/I \to R/J$ homomorfizması verir. Bu dönüşüm örtendir. Çekirdeği, $a \in J$ olan $a + I$ sınıflarının kümesidir, yani $J/I$'dır. @thm:rquo-first-isomorphism gereğince $(R/I)/(J/I) \cong R/J$ olur ve $(a + I) + J/I \mapsto a + J$.
:::

::: solution exr:rquo-preimage-prime
1. $P$, $S$ içinde asal olsun ve $Q = \varphi^{-1}(P)$ olsun. @prop:rquo-image-preimage gereğince bu bir idealdir. $R$'ye eşit değildir, çünkü $\varphi(1) = 1 \notin P$. $ab \in Q$ ise $\varphi(a)\varphi(b) \in P$ olur, yani $\varphi(a) \in P$ ya da $\varphi(b) \in P$, yani $a \in Q$ ya da $b \in Q$.
2. $R \to S \to S/M$ dönüşümü örtendir ve çekirdeği $\varphi^{-1}(M)$'dir. Yani $R/\varphi^{-1}(M) \cong S/M$ bir cisimdir ve @thm:rquo-prime-maximal gereğince $\varphi^{-1}(M)$ maksimaldir.
3. $i$ noktasında değerlendirme bir $\mathbb{Z}[x] \to \mathbb{Z}[i]$ homomorfizmasıdır. $(2 + i)$ ideali asaldır, çünkü $\mathbb{Z}[i]/(2 + i) \cong \mathbb{Z}/5$ bir tamlık bölgesidir. Sözü edilen küme, bu idealin ters görüntüsüdür.
:::

::: solution exr:rquo-prime-maximal-proof
1. $M + (a)$, $M$'yi içeren bir idealdir ve $a \notin M$ olduğundan $M$'ye eşit değildir. $M$ maksimal olduğundan $R$'ye eşittir. Yani $1 = m + ra$ ve $R/M$ içinde $\bar r \bar a = \bar 1$ olur. Ayrıca $M \neq R$ olduğundan $\bar 1 \neq \bar 0$. Yani sıfırdan farklı her sınıfın tersi vardır ve $R/M$ bir cisimdir.
2. $R/M$ bir cisim olduğundan $\bar 1 \neq \bar 0$, yani $M \neq R$. $\bar a$ sınıfı sıfır değildir, bu yüzden $\bar a \bar b = \bar 1$ olan bir $b$ vardır, yani $ab - 1 \in M \subseteq J$. $ab \in J$ olduğundan $1 \in J$ ve $J = R$ olur. Yani $M$ maksimaldir.
:::

::: solution exr:rquo-finite-prime-maximal
1. $P$, sonlu bir değişmeli $R$ halkasında asal ise $R/P$ sonlu bir tamlık bölgesidir. @exr:rng-finite-domain gereğince bu bir cisimdir, bu yüzden $P$ maksimaldir.
2. $P = \{0\} \times \mathbb{Z}$, $\mathbb{Z} \times \mathbb{Z}$'i $\mathbb{Z}$'ye örten biçimde gönderen $(a, b) \mapsto a$ dönüşümünün çekirdeğidir. $\mathbb{Z}$ bölüm halkası bir tamlık bölgesidir ama cisim değildir, bu yüzden $P$ asaldır ama maksimal değildir.
:::

::: solution exr:rquo-sum-quotient
1. $I + J$, $I$'yı içeren bir idealdir. $J$'nin görüntüsü, $b \in J$ olan $b + I$ sınıflarının kümesidir. $a \in I$ için $a + b + I = b + I$ olduğundan bu küme aynı zamanda $I + J$ elemanlarının sınıflarının kümesidir, yani $(I + J)/I$'dır. Şimdi @prop:rquo-third-isomorphism önermesini $I \subseteq I + J$ için uygulayın.
2. $\mathbb{Z}$ içinde $I = (m)$ ve $J = (n)$ alın. Bézout gereğince $(m) + (n) = (\gcd(m, n))$ olur ve madde 1 iddiayı verir.
3. Önce $x^2 + 1$'i sıfırlamak $\mathbb{Z}[i]/(i - 2) = \mathbb{Z}[i]/(2 - i)$ verir. Önce $x - 2$'yi sıfırlamak @exr:rquo-zx-mod-x gereğince $\mathbb{Z}$ verir ve $x^2 + 1$, $5$'e gider, bu yüzden sonuç $\mathbb{Z}/5$ olur. Yani $\mathbb{Z}[i]/(2 - i) \cong \mathbb{Z}/5$. Karmaşık eşlenik alma altında $(2 + i)$ idealinin görüntüsü $(2 - i)$ idealidir ve bu @ex:rquo-gaussian-z5 ile uyuşur.
:::

::: solution exr:rquo-2x-not-principal
$(2, x) = (g)$ olsun. O zaman bir $h$ için $2 = gh$ olur. $\mathbb{Z}[x]$ içinde dereceler toplanır, bu yüzden $g$ bir sabittir ve 2'yi böler: $g \in \{\pm 1, \pm 2\}$. $g = \pm 1$ ise $(2, x) = \mathbb{Z}[x]$ olur, ama $\mathbb{Z}[x]/(2, x) \cong \mathbb{F}_2$ sıfır halkası değildir (@ex:rquo-zx-chain). $g = \pm 2$ ise bir $k \in \mathbb{Z}[x]$ için $x = 2k$ olur, ama sağ taraftaki $x$ katsayısı çifttir. Yani $(2, x)$ esas değildir.
:::

::: solution exr:rquo-kronecker
1. Katsayıların $p$ modülünde indirgenmesi $\mathbb{Z}[x]$'i $\mathbb{F}_p[x]$'e örten biçimde gönderir; bu dönüşümün çekirdeği $(p)$, $(p, f)$ idealinin görüntüsü ise $(\bar f)$'dir. @exr:rquo-sum-quotient gereğince $\mathbb{Z}[x]/(p, f) \cong \mathbb{F}_p[x]/(\bar f)$. @thm:rquo-adjoin-root gereğince bu, $p^n$ elemanlı bir cisimdir, bu yüzden $(p, f)$ maksimaldir.
2. @ex:rquo-two-steps içindeki işlemi 3 yerine $p$ ile tekrarlayın.
3. $p = 2$ için $x^2 + 1 = (x + 1)^2$. $p \equiv 1 \pmod 4$ ve $m = (p - 1)/2$ olsun, bu sayı çifttir. $(p - 1)!$ içinde $k$ ile $p - k \equiv -k$ sayılarını eşleyin:
$$ -1 \equiv (p - 1)! \equiv \prod_{k = 1}^{m} k(-k) = (-1)^m (m!)^2 = (m!)^2 \pmod p . $$
Yani $m!$, $x^2 + 1$'in bir köküdür ve polinom indirgenemez değildir. $p \equiv 3 \pmod 4$ olsun ve $\mathbb{F}_p$ içinde $a^2 = -1$ olduğunu varsayalım. O zaman $a^4 = 1$ ve $a^2 \neq 1$, yani $a$'nın $\mathbb{F}_p^{\times}$ içinde mertebesi 4'tür. Lagrange teoremi gereğince 4, $p - 1$'i böler, ama $p - 1 \equiv 2 \pmod 4$. Yani kök yoktur ve kökü olmayan ikinci dereceden bir polinom indirgenemezdir.
4. $(p)$ ideali, ancak ve ancak $\mathbb{Z}[i]/(p) \cong \mathbb{F}_p[x]/(x^2 + 1)$ bir cisim ise maksimaldir; bu da ancak ve ancak $x^2 + 1$ polinomu $\mathbb{F}_p$ üzerinde indirgenemez ise, yani ancak ve ancak $p \equiv 3 \pmod 4$ ise gerçekleşir.
:::

::: solution exr:rquo-primes-zx
1. $P \cap \mathbb{Z}$, $\mathbb{Z} \to \mathbb{Z}[x]$ içerme dönüşümü altında $P$'nin ters görüntüsüdür, bu yüzden @exr:rquo-preimage-prime gereğince asaldır.
2. $J \neq (0)$ bir ideal olsun ve $g \in J$, sıfırdan farklı en küçük dereceli eleman olsun. $f \in J$ için bölün: $\deg r < \deg g$ ya da $r = 0$ olmak üzere $f = qg + r$. O zaman $r = f - qg \in J$ olur, bu yüzden $g$'nin seçiminden dolayı $r = 0$. Yani $J = (g)$.
3. $P$, $(p)$'yi içerir, bu yüzden @thm:rquo-correspondence gereğince $\mathbb{Z}[x]/(p) \cong \mathbb{F}_p[x]$'in bir asal idealiyle eşleşir. Madde 2 gereğince bu ideal, bir $\bar g$ için $(\bar g)$'dir ve $\bar g$'yi monik ya da sıfır alırız. $\bar g = 0$ ise $P = (p)$. Değilse $\mathbb{F}_p[x]/(\bar g)$ bir tamlık bölgesidir, bu yüzden @prop:rquo-irreducible-maximal gereğince $\bar g$ indirgenemezdir. $\bar g$'yi $\mathbb{Z}[x]$ içinde monik bir $f$'ye yükseltin. O zaman $P$, $(\bar g)$'nin ters görüntüsüdür, yani $(p, f)$. $(p, f)$ idealleri @exr:rquo-kronecker gereğince maksimaldir. $(p)$ ideali maksimal değildir, çünkü $\mathbb{F}_p[x]$ bir cisim değildir.
4. $a$, $f$'nin baş katsayısı olsun ve $p$, $a$'yı bölmeyen bir asal olsun. O zaman $\bar f$'nin $\mathbb{F}_p[x]$ içinde derecesi en az 1'dir, yani tersinir değildir ve $\mathbb{Z}[x]/(p, f) \cong \mathbb{F}_p[x]/(\bar f)$ sıfır halkası değildir. Yani $(p, f)$ hastır. $P = (f)$'yi içerir ve ondan büyüktür, çünkü $P \cap \mathbb{Z} = (0)$ olduğundan $p \notin P$. Yani $P$ maksimal değildir.
:::

::: solution exr:rquo-compute-tables
`fpoly` ile `NewQuotient(f)` halkayı kurar, `Tables` iki tabloyu verir ve `IsField`, sıfırdan farklı her elemanın tersi olup olmadığını test eder.

1. $x^2 + 1$ idealine göre bölüm halkası, $p = 3, 7, 11$ için bir cisimdir, $p = 2, 5, 13$ için değildir. @exr:rquo-kronecker alıştırmasında ispatlandığı gibi, bunlar $p \equiv 3 \pmod 4$ olan asallardır.
2. Yalnızca $x^3 + x + 1$ ve $x^3 + x^2 + 1$ cisim verir. Diğer altısının kökü $0$ ya da $1$ olur.
:::
