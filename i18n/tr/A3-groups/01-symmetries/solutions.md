---
title: Çözümler
source: content/A3-groups/01-symmetries/solutions.md
source_hash: "a0a22cf5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:grp-symmetries
1. Dört: birim eleman, merkez etrafında yarım dönüş ve karşılıklı kenarların orta noktalarından geçen iki eksene göre yansımalar. Çeyrek dönüş ve köşegenlere göre yansımalar dikdörtgeni kendi üzerine götürmez.
2. $sr$, 1 numaralı yerdeki köşeyi 4 numaralı yere, 2 numaralı yerdeki köşeyi 3 numaralı yere gönderir. Bu, yatay eksene göre yansımadır ve resimde $r^3 s$ ile gösterilir.
3. Evet. Harfin merkezi etrafında yarım dönüş Z'yi kendi üzerine götürür. Z'nin bir yansıma ekseni yoktur.
:::

::: answer chk:grp-axioms
1. Evet. Tablonun satırları $1 \cdot 1 = 1$, $1 \cdot (-1) = -1$ ve $(-1) \cdot 1 = -1$, $(-1)(-1) = 1$ biçimindedir. Birim eleman $1$'dir ve her elemanın tersi kendisidir.
2. Tersler: $0$'ın tersi yoktur, çünkü her $x$ için $0 \cdot x = 0 \neq 1$'dir. Kapalılık, birleşme özelliği ve $1$ birim elemanı sağlanır.
3. Soldan $a^{-1}$ ile, sağdan $b^{-1}$ ile çarpın: $x = a^{-1} c b^{-1}$. Grup değişmeli olmak zorunda olmadığı için çarpanların sırası önemlidir.
:::

::: answer chk:grp-examples
1. $U(12) = \{1, 5, 7, 11\}$. $5^2 = 25$, $7^2 = 49$ ve $11^2 = 121$ sayılarının hepsi 12 modülünde $1$ olduğu için her elemanın tersi kendisidir.
2. Hayır. Determinantı $2$ olan iki matrisin çarpımının determinantı $4$'tür (@thm:det-product), bu yüzden küme çarpma altında kapalı değildir. Birim matrisi de içermez.
3. Dördü de, çünkü $1^4 = (-1)^4 = i^4 = (-i)^4 = 1$. Bunlar bir grup oluşturur: iki dördüncü dereceden birim kökün çarpımı yine bir dördüncü dereceden birim köktür, $1$ kümededir ve terslerin değerleri $1, -1, -i, i$'dir.
:::

::: answer chk:grp-dihedral
1. @eq:grp-dihedral-products eşitliklerinden $r^3 s \cdot r^2 = r^{3-2} s = rs$.
2. $r^2 r^4 = r^6 = e$ olduğu için $r^2$'nin tersi $r^4$'tür. $r^2 s$ bir yansımadır, bu yüzden tersi kendisidir: $(r^2 s)(r^2 s) = r^0 = e$.
3. $e$ ve $r^2$. Bir $r^a$ dönmesi $s$ ile yalnızca $r^a s = s r^a = r^{-a} s$ olduğunda, yani $2a \equiv 0 \pmod 4$ olduğunda değişmelidir. Bir $r^a s$ yansıması $r$ ile değişmeli değildir, çünkü $r \cdot r^a s = r^{a+1} s$ ve $r^a s \cdot r = r^{a-1} s$.
:::

::: answer chk:grp-permutations
1. Sağdan sola: $1 \mapsto 1 \mapsto 2$, $2 \mapsto 2 \mapsto 3$, $3 \mapsto 4 \mapsto 4$, $4 \mapsto 3 \mapsto 1$. Yani $(1\ 2\ 3)(3\ 4) = (1\ 2\ 3\ 4)$.
2. Her devri ters çevirin: $(1\ 5\ 3)(2\ 4)$.
3. Program önce $(1\ 2)$'yi, sonra $(2\ 3)$'ü uygular. Bu, bizim $(2\ 3)(1\ 2)$ yazımımızdır. $1 \mapsto 2 \mapsto 3$, $3 \mapsto 3 \mapsto 2$ ve $2 \mapsto 1 \mapsto 1$ olduğu için sonuç $(1\ 3\ 2)$'dir.
:::

::: answer chk:grp-order
1. $3$'ün mertebesi $10/\gcd(10, 3) = 10$, $4$'ün mertebesi $10/\gcd(10, 4) = 5$'tir.
2. $\operatorname{lcm}(4, 2) = 4$.
3. $g^4$'ün mertebesi $10/\gcd(10, 4) = 5$, $g^5$'in mertebesi $10/\gcd(10, 5) = 2$'dir.
:::

::: answer chk:grp-isomorphic
1. $0 \mapsto e$ ve $1 \mapsto s$. $1 + 1 = 0$ kuralı $s s = e$'ye gider.
2. Evet. 7 modülünde $3$'ün kuvvetleri $3, 2, 6, 4, 5, 1$'dir, yani $3$'ün mertebesi 6'dır. $k \mapsto 3^k \bmod 7$ dönüşümü $\mathbb{Z}/6$'dan $U(7)$'ye bir izomorfizmadır.
3. İkisi için de hayır. $\mathbb{Z}/8$ ve $U(15)$ değişmelidir, $D_4$ ise değişmeli değildir (@prop:grp-isomorphism-invariants).
:::

## Alıştırmalar

::: solution exr:grp-fill-tables
1. $a$'nın satırı, 3 modülünde $a, a + 1, a + 2$ listesidir. Tersler $0 \mapsto 0$, $1 \mapsto 2$, $2 \mapsto 1$'dir.
2. 10 modülünde çarpımlar $3 \cdot 3 = 9$, $3 \cdot 7 = 1$, $3 \cdot 9 = 7$, $7 \cdot 7 = 9$, $7 \cdot 9 = 3$, $9 \cdot 9 = 1$'dir ve $1$ ile çarpılan her şey kendisidir. Tersler $1 \mapsto 1$, $3 \mapsto 7$, $7 \mapsto 3$, $9 \mapsto 9$'dur.
3. Çarpımlar $i^2 = (-i)^2 = -1$, $i(-i) = 1$, $(-1)^2 = 1$, $(-1)i = -i$ ve $(-1)(-i) = i$'dir. Tersler $1 \mapsto 1$, $-1 \mapsto -1$, $i \mapsto -i$, $-i \mapsto i$'dir.
:::

::: solution exr:grp-test-axioms
1. Grup değil: çıkarma birleşme özelliğine sahip değildir, çünkü $(1 - 2) - 3 = -4$ ve $1 - (2 - 3) = 2$.
2. Grup. Birim eleman $1$'dir ve ters $1/x$'tir.
3. Grup değil: $1 + 1 = 2$ tek sayı değildir, bu yüzden küme kapalı değildir.
4. Grup değil: $0$ ve $2$'nin tersi yoktur, çünkü 4 modülünde $0 \cdot x$ ve $2 \cdot x$ çifttir.
5. Grup. $a * b = (1 + a)(1 + b) - 1$ olduğuna dikkat edin. $a \neq -1$ ve $b \neq -1$ ise $(1 + a)(1 + b) \neq 0$ olur, yani küme kapalıdır. $a \mapsto 1 + a$ dönüşümü $*$ işlemini sıfırdan farklı gerçek sayıların çarpımına çevirir. Bu yüzden $*$ birleşmelidir, birim eleman $0$'dır ve $a$'nın tersi $1/(1 + a) - 1 = -a/(1 + a)$'dır.
:::

::: solution exr:grp-orders-small
1. @prop:grp-order-of-power gereğince $k$'nin mertebesi $8/\gcd(8, k)$'dir: $0$'ın mertebesi 1, $4$'ün mertebesi 2, $2$ ve $6$'nın mertebesi 4, $1, 3, 5, 7$'nin mertebesi 8'dir.
2. $1$'in mertebesi 1, $9$'un mertebesi 2'dir. $3$'ün kuvvetleri $3, 9, 7, 1$ ve $7$'nin kuvvetleri $7, 9, 3, 1$'dir, yani ikisinin de mertebesi 4'tür. $3$'ün kuvvetleri $U(10)$'un tamamını verir.
:::

::: solution exr:grp-permutation-products
$\sigma\tau = (1\ 2\ 4\ 3)$: $1 \mapsto 1 \mapsto 2$, $2 \mapsto 4 \mapsto 4$, $4 \mapsto 2 \mapsto 3$, $3 \mapsto 3 \mapsto 1$. Aynı biçimde $\tau\sigma = (1\ 4\ 2\ 3)$, yani $\sigma\tau \neq \tau\sigma$. Sonra $\sigma^{-1} = (1\ 3\ 2)$ ve $(\sigma\tau)^{-1} = (1\ 3\ 4\ 2)$. Son olarak $\tau^{-1}\sigma^{-1} = (2\ 4)(1\ 3\ 2)$, $1 \mapsto 3 \mapsto 3$, $3 \mapsto 2 \mapsto 4$, $4 \mapsto 4 \mapsto 2$ ve $2 \mapsto 1 \mapsto 1$ gönderir, bu da $(1\ 3\ 4\ 2)$'dir.
:::

::: solution exr:grp-roots-of-unity
1. $\zeta^0 = 1$, $\zeta = \tfrac12 + \tfrac{\sqrt3}{2} i$, $\zeta^2 = -\tfrac12 + \tfrac{\sqrt3}{2} i$, $\zeta^3 = -1$, $\zeta^4 = -\tfrac12 - \tfrac{\sqrt3}{2} i$, $\zeta^5 = \tfrac12 - \tfrac{\sqrt3}{2} i$.
2. $\zeta$'nın mertebesi 6'dır, bu yüzden $\zeta^k$'nin mertebesi $6/\gcd(6, k)$'dir: $\zeta$ ve $\zeta^5$'in mertebesi 6, $\zeta^2$ ve $\zeta^4$'ün mertebesi 3, $\zeta^3$'ün mertebesi 2, $1$'in mertebesi 1'dir.
3. Çarpımlar $\zeta^2 \zeta^2 = \zeta^4$, $\zeta^2 \zeta^4 = \zeta^6 = 1$ ve $\zeta^4 \zeta^4 = \zeta^8 = \zeta^2$'dir, yani küme kapalıdır. $1$'i içerir ve $\zeta^2$ ile $\zeta^4$ birbirinin tersidir. Birleşme özelliği $\mathbb{C}$'de sağlanır.
:::

::: solution exr:grp-table-d4
$x$ satırı ile $y$ sütununun kesiştiği eleman $xy$'dir.

| | $e$ | $r$ | $r^2$ | $r^3$ | $s$ | $rs$ | $r^2 s$ | $r^3 s$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $e$ | $e$ | $r$ | $r^2$ | $r^3$ | $s$ | $rs$ | $r^2 s$ | $r^3 s$ |
| $r$ | $r$ | $r^2$ | $r^3$ | $e$ | $rs$ | $r^2 s$ | $r^3 s$ | $s$ |
| $r^2$ | $r^2$ | $r^3$ | $e$ | $r$ | $r^2 s$ | $r^3 s$ | $s$ | $rs$ |
| $r^3$ | $r^3$ | $e$ | $r$ | $r^2$ | $r^3 s$ | $s$ | $rs$ | $r^2 s$ |
| $s$ | $s$ | $r^3 s$ | $r^2 s$ | $rs$ | $e$ | $r^3$ | $r^2$ | $r$ |
| $rs$ | $rs$ | $s$ | $r^3 s$ | $r^2 s$ | $r$ | $e$ | $r^3$ | $r^2$ |
| $r^2 s$ | $r^2 s$ | $rs$ | $s$ | $r^3 s$ | $r^2$ | $r$ | $e$ | $r^3$ |
| $r^3 s$ | $r^3 s$ | $r^2 s$ | $rs$ | $s$ | $r^3$ | $r^2$ | $r$ | $e$ |

Birim elemanın mertebesi 1'dir, $r$ ve $r^3$'ün mertebesi 4'tür, $r^2$ ile dört yansımanın mertebesi 2'dir.
:::

::: solution exr:grp-order-of-power
1. @prop:grp-order-of-power gereğince: $g^4$'ün mertebesi $18/2 = 9$, $g^6$'nın mertebesi $18/6 = 3$, $g^9$'un mertebesi $18/9 = 2$, $g^{10}$'un mertebesi $18/2 = 9$'dur.
2. @prop:grp-exponent-laws gereğince $(g^{-1})^n = (g^n)^{-1}$'dir ve bu, ancak ve ancak $g^n = e$ ise $e$'dir. Yani $g$ ve $g^{-1}$ için aynı $n$ üsleri işe yarar ve en küçüğü de aynıdır.
3. İçteki $h^{-1} h$ çarpanları sadeleştiği için $(hgh^{-1})^n = h g^n h^{-1}$'dir. Ayrıca ancak ve ancak $g^n = h^{-1} e h = e$ ise $h g^n h^{-1} = e$ olur.
:::

::: solution exr:grp-exponent-two
Her elemanın tersi kendisidir, bu yüzden @prop:grp-inverse-of-product gereğince $ab = (ab)^{-1} = b^{-1} a^{-1} = ba$. Klein dörtlü grubu $V_4$ bir örnektir.
:::

::: solution exr:grp-square-of-product
$G$ değişmeliyse $(ab)^2 = abab = aabb = a^2 b^2$. Tersine, $abab = aabb$ ise soldan $a$'yı, sağdan $b$'yi sadeleştirin (@prop:grp-cancellation). Bu, $ba = ab$ verir.
:::

::: solution exr:grp-units-isomorphic
1. $3$'ün $U(10)$'daki mertebesi 4'tür (@exr:grp-orders-small). Yani $k \mapsto 3^k \bmod 10$, $\mathbb{Z}/4$'ten $U(10)$'a birebir örten bir dönüşümdür ve $3^{a+b} = 3^a 3^b$'dir.
2. İki grupta da $1$'den farklı her elemanın mertebesi 2'dir ve $1$'den farklı iki ayrı elemanın çarpımı üçüncüsüdür. Bu yüzden $1$'i $1$'e götüren her birebir örten dönüşüm bir izomorfizmadır, örneğin $1 \mapsto 1$, $3 \mapsto 5$, $5 \mapsto 7$, $7 \mapsto 11$. Bir çarpımı kontrol edin: 8 modülünde $3 \cdot 5 = 15 = 7$ ve 12 modülünde $5 \cdot 7 = 35 = 11$.
3. $\mathbb{Z}/8$'in mertebesi 8 olan bir elemanı vardır. $U(16)$'da $7, 9, 15$ elemanlarının mertebesi 2, $3, 5, 11, 13$ elemanlarının mertebesi 4'tür: örneğin $3^2 = 9$ ve $3^4 = 81 = 1$. Yani $U(16)$'da mertebesi 8 olan eleman yoktur (@prop:grp-isomorphism-invariants).
:::

::: solution exr:grp-dihedral-reflections
1. @eq:grp-dihedral-products eşitliklerinden $(r^k s)(r^k s) = r^{k-k} = e$ ve $r^k s \neq e$.
2. Bu, @eq:grp-dihedral-products içindeki son kuraldır. $srs = r^{-1}$ kuralının $b$ kez uygulanmasından gelen $s r^b s = r^{-b}$ eşitliğinden çıkar.
3. $(rs)s = r$, yani $r$ iki yansımanın çarpımıdır. O zaman her $r^k$ ve her $r^k s$ de öyledir.
:::

::: solution exr:grp-closure-compute
1. Program 24 eleman bulur, yani $S_4$'ün tamamını. Mertebesi 1 olan 1, mertebesi 2 olan 9, mertebesi 3 olan 8 ve mertebesi 4 olan 6 eleman vardır.
2. Program 8 eleman bulur: mertebesi 1 olan 1, mertebesi 2 olan 5 ve mertebesi 4 olan 2 eleman. $(1\ 3)$ permütasyonu, karenin 2. ve 4. yerlerden geçen köşegene göre yansımasıdır, bu yüzden grup $D_4$'tür.
3. Program 12 eleman bulur: mertebesi 1 olan 1, mertebesi 2 olan 3 ve mertebesi 3 olan 8 eleman. Bölüm 2 bu grupla bir dörtyüzlünün dönmeleri olarak yeniden karşılaşır.

Go ile kısa bir program:

```text
r := perm.MustParse("(1 2 3 4)", 4)
t := perm.MustParse("(1 2)", 4)
g := cayley.Closure(perm.Identity(4), []perm.Perm{r, t}, perm.Mul, perm.Perm.Key)
fmt.Println(g.Order(), g.OrderProfile())
```
:::

::: solution exr:grp-cancellation-group
1. $G$'de bir $a$ seçin. $x \mapsto xa$ dönüşümü sağdan sadeleştirme kuralı gereğince birebirdir, $G$ sonlu olduğu için de örtendir. Aynı biçimde $x \mapsto ax$ örtendir. $ae = a$ olacak şekilde bir $e$ seçin. Herhangi bir $b$ için $b = ya$ yazın; o zaman $be = yae = ya = b$, yani $e$ sağ birim elemandır. O zaman $ee = e$ ve $b(eb) = (be)b = bb$ olur, yani soldan sadeleştirmeyle $eb = b$. Tersler için $bc = e$ olacak şekilde bir $c$ seçin. O zaman $(cb)c = c(bc) = c = ec$ olur ve sağdan sadeleştirme $cb = e$ verir.
2. Toplama altında pozitif tam sayılar birleşmelidir ve iki sadeleştirme kuralına da sahiptir, ama birim elemanı yoktur. $n \geq 0$ tam sayılarının birim elemanı $0$'dır, ama $1$'in tersi yoktur.
:::

::: solution exr:grp-cube-rotations
1. Bir dönme, verilen bir yüzü altı yüzün herhangi birine götürebilir, sonra onu o yüzün ekseni etrafında dört biçimde döndürebilir. Bu $6 \cdot 4 = 24$ konumun hepsi farklıdır ve her biri bir dönmeden gelir.
2. Yüzler: 3 eksen vardır ve her birinde $90$ ve $270$ derecelik dönmeler (mertebesi 4 olan 6 dönme) ile $180$ derecelik dönme (mertebesi 2 olan 3 dönme) bulunur. Köşeler: 4 eksen vardır ve her birinde $120$ ve $240$ derecelik dönmeler (mertebesi 3 olan 8 dönme) bulunur. Ayrıtlar: 6 eksen vardır ve her birinde $180$ derecelik bir dönme (mertebesi 2 olan 6 dönme) bulunur. Birim elemanla birlikte $1 + 6 + 3 + 8 + 6 = 24$.
3. Küpte mertebeleri 1, 2, 3 ve 4 olan sırasıyla 1, 9, 8 ve 6 eleman vardır; bunlar $S_4$'tekilerle aynı sayılardır. @prop:grp-isomorphism-invariants içindeki değişmezler uyuşur. Bu, grupların izomorf olduğunu ispatlamaz. Aslında izomorftur: her dönme küpün dört uzun köşegenini permüte eder ve bu dönüşüm bir izomorfizmadır, bunu burada ispatlamıyoruz.
:::

::: solution exr:grp-bracketings
1. $a_1 a_2 \cdots a_n$ çarpımının bir parantezlenişinde son çarpım, çarpanları $1 \leq k \leq n - 1$ olan bir $k$ için $a_1 \cdots a_k$ ve $a_{k+1} \cdots a_n$ diye ikiye böler. İki parça birbirinden bağımsız olarak $b_k$ ve $b_{n-k}$ biçimde parantezlenebilir.
2. $b_3 = 2$ ve $b_4 = 5$, bu yüzden $b_5 = 5 + 2 + 2 + 5 = 14$ ve $b_6 = 14 + 5 + 4 + 5 + 14 = 42$. Bunlar Catalan sayılarıdır.
:::

::: solution exr:grp-gl2-f2
1. İlk sütun, sıfırdan farklı üç vektörden herhangi biri olabilir. İkinci sütun ilkinin bir katı olmamalıdır, yani $\{0, \text{ilk sütun}\}$ dışındaki $4 - 2 = 2$ vektörden biridir. Bu, $3 \cdot 2 = 6$ tersinir matris eder. Bunlar şunlardır:
$$ \begin{bmatrix} 1 & 0 \\ 0 & 1 \end{bmatrix}, \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}, \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}, \begin{bmatrix} 1 & 0 \\ 1 & 1 \end{bmatrix}, \begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix}, \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix} . $$
2. Tersinir bir $A$, sıfırdan farklı vektörleri sıfırdan farklı vektörlere birebir götürür, yani sıfırdan farklı üç vektörü permüte eder. Bu permütasyona $\varphi(A)$ deyin. $(AB)v = A(Bv)$ olduğu için $\varphi(AB) = \varphi(A)\varphi(B)$. $\varphi(A)$ birim permütasyonsa $A$, $(1, 0)$ ve $(0, 1)$'i sabit bırakır, yani $A = I$. Demek ki $\varphi$ birebirdir. İki grubun da altı elemanı olduğu için $\varphi$ birebir örtendir ve bir izomorfizmadır.
:::

::: solution exr:grp-cayley-1854
1. $g$'nin mertebesi 3 olsun ve $h$ dördüncü eleman olsun. O zaman $gh$, $e$, $g$, $g^2$ ya da $h$ değildir: bunlar sırasıyla $h = g^2$, $h = e$, $h = g$ ya da $g = e$ verirdi. Bu imkânsızdır. Yani $e$'den farklı her elemanın mertebesi 2 ya da 4'tür. Birinin mertebesi 4 ise kuvvetleri $G$'yi doldurur ve $G \cong \mathbb{Z}/4$'tür. Aksi hâlde her $g$ için $g^2 = e$ olur. O zaman $e$'den farklı iki $a \neq b$ elemanı için $ab$, $e$, $a$ ya da $b$ değildir, yani üçüncü elemandır. Bu, $V_4$'ün tablosudur.
2. $g$'nin mertebesi 5 ve $h$ altıncı eleman ise $gh$, $h$ ya da $g$'nin bir kuvvetidir ve ikisi de imkânsızdır. $g$'nin mertebesi 4 ise, diğer iki eleman $h$ ve $k$ olsun; o zaman $gh = k$ olur ve $g^2 h$ ne $g$'nin bir kuvvetidir, ne $h$'dir, ne de $k = gh$'dir. Yani mertebeler 1, 2, 3 ya da 6'dır. $e$'den farklı her elemanın mertebesi 2 olsaydı, @exr:grp-exponent-two gereğince $G$ değişmeli olurdu. $e$'den farklı $a \neq b$ için $\{e, a, b, ab\}$ kümesi kapalı olurdu ve bunun dışındaki bir $c$ için $\{c, ca, cb, cab\}$ dört eleman daha verirdi. Bu 8 eder, yani fazladır.
3. $G$'nin mertebesi 6 olan bir elemanı varsa $G \cong \mathbb{Z}/6$'dır. Aksi hâlde mertebesi 3 olan bir $a$ ve $b \notin \{e, a, a^2\}$ olan bir $b$ alın. Sadeleştirme ile $b$, $ab$ ve $a^2 b$ birbirinden farklıdır ve $a$'nın kuvvetleri değildir, yani diğer üç elemandır. Şimdi $b^2$, $b$, $ab$ ya da $a^2 b$ değildir, yoksa $b$, $a$'nın bir kuvveti olurdu. $b^2 = a$ ya da $b^2 = a^2$ ise $b$'nin mertebesi 6 olur. Yani $b^2 = e$. Aynı biçimde $ba$, $ab$ ya da $a^2 b$'dir. $ba = ab$ ise $ab$'nin mertebesi 6'dır. $ba = a^2 b$ ise tablo, $a = (1\ 2\ 3)$ ve $b = (1\ 2)$ olan $S_3$ tablosudur, çünkü $(1\ 2)(1\ 2\ 3) = (1\ 3\ 2)(1\ 2)$. Cayley, mertebesi 6 olan iki tabloyu [@cayley1854] içinde sıralar.
:::
