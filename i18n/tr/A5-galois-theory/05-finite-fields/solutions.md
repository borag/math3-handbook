---
title: Çözümler
source: content/A5-galois-theory/05-finite-fields/solutions.md
source_hash: "013f6915"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ffld-order
1. 15 elemanlı bir cisim yoktur, çünkü 15 bir asal sayının kuvveti değildir. @sec:ffld-exist kısmında gösterildiği gibi, $25 = 5^2$ ve $27 = 3^3$ elemanlı cisimler vardır.
2. @ex:ffld-f8 örneğindeki tabloyla $(\alpha^2 + \alpha)(\alpha^2 + \alpha + 1) = \alpha^4\alpha^5 = \alpha^9 = \alpha^2$ bulunur. Sonra $\alpha^2 + 1 = \alpha^6$ olduğundan tersi $\alpha^{-6} = \alpha$'dır. Gerçekten $\alpha(\alpha^2 + 1) = \alpha^3 + \alpha = 1$.
3. $\mathbb{F}_5$ üzerinde $2^2 = 4 = -1$ olduğundan $x^2 + 1 = (x - 2)(x - 3)$. Bölüm halkasında sıfır bölenler vardır: $x - 2$ ve $x - 3$ sınıfları sıfırdan farklıdır ve çarpımları 0'dır.
:::

::: answer chk:ffld-exist
1. $\alpha^2 = \alpha + 1$ olduğundan $(x + \alpha)(x + \alpha + 1) = x^2 + x + \alpha^2 + \alpha = x^2 + x + 1$. Sonra $x(x + 1)(x^2 + x + 1) = x(x^3 + 1) = x^4 + x$ ve karakteristik 2'de $x^4 + x = x^4 - x$.
2. $x^q - x$ polinomunun türevi $qx^{q-1} - 1 = -1$'dir ve bunun kökü yoktur, bu yüzden katlı kök yoktur. Ama Frobenius dönüşümüyle $x^q - 1 = (x - 1)^q$, yani 1, katlılığı $q$ olan bir köktür.
3. 4 elemanlı bir alt cismin elemanları $a^4 = a$ eşitliğini, büyük cismin elemanları ise $a^8 = a$ eşitliğini sağlar. O zaman $a^8 = (a^4)^2 = a^2$, yani $a^2 = a$ ve $a \in \{0, 1\}$. Geriye 4 değil, 2 eleman kalır. (Kule yasası da aynısını verir: $[\mathbb{F}_8 : \mathbb{F}_2] = 3$, 2'nin katı değildir.)
:::

::: answer chk:ffld-cyclic
1. $\varphi(8) = 4$ üreteç vardır. $g = 1 + i$ ile bunlar $g, g^3, g^5, g^7$'dir, yani $1 + i$, $1 + 2i$, $2 + 2i$, $2 + i$.
2. Tablo $\alpha^3 + \alpha^2 + 1 = \alpha^{13}$ verir, yani indeks 13'tür. Sonra $\alpha^3 + 1 = \alpha^{14}$ olduğundan tersi $\alpha^{-14} = \alpha$'dır. Kontrol: $\alpha(\alpha^3 + 1) = \alpha^4 + \alpha = 1$.
3. Hayır. $\alpha^6$'nın mertebesi $15/\gcd(6, 15) = 5$'tir.
:::

::: answer chk:ffld-subfields
1. 6'nın bölenleri 1, 2, 3, 6'dır, bu yüzden alt cisimler $\mathbb{F}_3$, $\mathbb{F}_9$, $\mathbb{F}_{27}$ ve $\mathbb{F}_{729}$'dur. Kafes bir elmas biçimindedir: $\mathbb{F}_9$ ve $\mathbb{F}_{27}$ alt ile üst arasında yer alır ve hiçbiri ötekini içermez.
2. 3, 6'yı böldüğü için $\mathbb{F}_8 \subset \mathbb{F}_{64}$, yani kesişim $\mathbb{F}_8$'dir. $\mathbb{F}_4$ ve $\mathbb{F}_8$'in bileşik cismi $2^c$ elemanlıdır ve $2 \mid c$, $3 \mid c$ olmalıdır. $\mathbb{F}_{64}$ ikisini de içerdiğinden bileşik cisim $\mathbb{F}_{64}$'tür.
3. Tablodan $\alpha^{10} = \alpha^2 + \alpha + 1$ ve $\alpha^5 = \alpha^2 + \alpha$. Böylece $\alpha^5 + \alpha^{10} = 1$ ve $\alpha^5\alpha^{10} = \alpha^{15} = 1$. Bunlar $x^2 + x + 1$ polinomunun köklerinin toplamı ve çarpımıdır ve $\alpha^5$ köklerden biridir.
:::

::: answer chk:ffld-frobenius
1. Yörüngeler $\{0\}$, $\{1\}$, $\{\alpha, \alpha^2, \alpha^4\}$ ve $\{\alpha^3, \alpha^6, \alpha^5\}$'tir, çünkü $\alpha^{12} = \alpha^5$. Minimal polinomlar $x$, $x + 1$, $x^3 + x + 1$ ve $x^3 + x^2 + 1$'dir. Çarpımları $x^8 - x$'tir.
2. $\operatorname{Fr}$ yalnızca $x^3 - x$ polinomunun köklerini, yani $0, 1, 2$'yi sabit bırakır. $\operatorname{Fr}(1 + i) = 1 + i^3 = 1 - i$ olduğundan minimal polinom $(x - 1 - i)(x - 1 + i) = x^2 - 2x + 2 = x^2 + x + 2$'dir.
3. $\operatorname{Fr}$'nin $\mathbb{F}_{81}$ üzerindeki mertebesi 4'tür. $\operatorname{Fr}^2$'nin sabit noktaları $x^9 - x$ polinomunun kökleridir, yani $\mathbb{F}_9$ alt cismi.
:::

::: answer chk:ffld-irreducible
1. $N_2(6) = (2^6 - 2^3 - 2^2 + 2)/6 = 54/6 = 9$ ve $N_3(4) = (3^4 - 3^2)/4 = 72/4 = 18$.
2. 3\. dereceden çarpanlar $x^3 + x + 1$ ve $x^3 + x^2 + 1$'dir. 1, 2, 3, 6. derecelerden sırasıyla 2, 1, 2, 9 çarpan vardır ve $2 \cdot 1 + 1 \cdot 2 + 2 \cdot 3 + 9 \cdot 6 = 64$.
3. $n$'nin her has böleni $m$, $n$'yi bölen bir $\ell$ asalı için $n/\ell$'yi böler. O zaman $m$ dereceli bir çarpan $x^{p^{n/\ell}} - x$ polinomunu da böler. Bu yüzden $x^{p^{n/\ell}} - x$ ile en büyük ortak bölen onu zaten yakalar.
:::

::: answer chk:ffld-lfsr
1. Durumlar $1000, 0100, 0010, 0001, 1100, 0110$'dır. Sonuncusu $x + x^2$'dir ve bu, $x^4 + x + 1$ modülünde $x^5$'e eşittir.
2. $x^3 + x + 1$ indirgenemezdir ve $x$, $\mathbb{F}_8^\times$ grubunu üretir, bu yüzden periyot 7'dir. Sonra $x^3 + x^2 + x + 1 = (x + 1)^3$ ve $x^4 + 1 = (x + 1)^4$, onun böldüğü ilk $x^k + 1$ olduğundan periyot 4'tür.
3. $\texttt{80} = x^7$ ve $x \cdot x^7 = x^8 = x^4 + x^3 + x + 1$, yani $\texttt{1B}$ baytı. Sonra $\texttt{03} \cdot \texttt{03} = (x + 1)^2 = x^2 + 1$, yani $\texttt{05}$ baytı.
:::

## Alıştırmalar

::: solution exr:ffld-f8-inverse
$\alpha^2 + \alpha + 1 = \alpha^5$ olduğundan tersi $\alpha^2$'dir. $100 = 14 \cdot 7 + 2$ olduğundan $\alpha^{100} = \alpha^2$. Karekök için $b = \alpha^k$ ise $2k \equiv 1 \pmod 7$ gerekir, yani $k = 4$ ve $b = \alpha^4 = \alpha^2 + \alpha$. Kontrol: $(\alpha^2 + \alpha)^2 = \alpha^4 + \alpha^2 = \alpha$. Yalnızca bir karekök vardır, çünkü kare alma Frobenius dönüşümüdür ve birebirdir.
:::

::: solution exr:ffld-f13-generator
Burada $q - 1 = 12 = 2^2 \cdot 3$. @prop:ffld-generators gereğince $2^6 = 64 = 12 \neq 1$ ve $2^4 = 16 = 3 \neq 1$ test edilir, yani 2 bir üreteçtir. Ama $3^3 = 27 = 1$, yani 3'ün mertebesi 3'tür. Üreteçler $\gcd(k, 12) = 1$ olan $2^k$ elemanlarıdır: $2^1 = 2$, $2^5 = 6$, $2^7 = 11$ ve $2^{11} = 7$.
:::

::: solution exr:ffld-f64-subfields
$\mathbb{F}_{64}$'ün alt cisimleri $\mathbb{F}_2, \mathbb{F}_4, \mathbb{F}_8, \mathbb{F}_{64}$'tür, yani @fig:ffld-lattices içindeki elmas. $\mathbb{F}_{4096}$'nın alt cisimleri $m = 1, 2, 3, 4, 6, 12$ için $\mathbb{F}_{2^m}$'dir ve kapsamalar $1 \to 2 \to 4 \to 12$, $1 \to 3 \to 6 \to 12$ ve $2 \to 6$'dır. Mertebesi $d$ olan bir eleman, ancak ve ancak $d$, $2^m - 1$'i bölüyorsa $\mathbb{F}_{2^m}$ içindedir. Ancak ve ancak $3 \mid m$ ise $7 \mid 2^m - 1$ olduğundan, mertebesi 7 olan elemanlar $\mathbb{F}_8$ ve $\mathbb{F}_{64}$ içindedir. 2'nin 9 modülündeki mertebesi 6 olduğundan, mertebesi 9 olan elemanlar yalnızca $\mathbb{F}_{64}$ içindedir.
:::

::: solution exr:ffld-frobenius-f27
$0, 1, 2$ noktalarındaki değerler $-1, -1, 5 = 2$'dir, yani kök yoktur ve kökü olmayan bir kübik indirgenemezdir. Sonra $\operatorname{Fr}(\beta) = \beta^3 = \beta + 1$ ve $\operatorname{Fr}^2(\beta) = (\beta + 1)^3 = \beta^3 + 1 = \beta + 2$. Toplam $3\beta + 3 = 0$'dır. Bu bir rastlantı değildir: @prop:ffld-conjugates gereğince üçü de $x^3 - x - 1$ polinomunun kökleridir ve toplamları $x^2$ katsayısının eksilisidir.
:::

::: solution exr:ffld-f32-generators
$\mathbb{F}_{32}^\times$ grubunun mertebesi asal olan 31'dir. Bir elemanın mertebesi 31'i böler, bu yüzden 1'den farklı her elemanın mertebesi 31'dir. Bu 30 üreteç verir. 5 asal olduğundan tek has alt cisim $\mathbb{F}_2$'dir. Bu yüzden $\mathbb{F}_2$ dışındaki 30 elemanın her birinin $\mathbb{F}_2$ üzerindeki derecesi 5'tir ve @prop:ffld-conjugates gereğince $\operatorname{Fr}$ altındaki yörüngesi 5 elemanlıdır. 30 eleman, her indirgenemez beşinci derece polinom için bir tane olmak üzere 6 yörüngeye ayrılır ve bu $N_2(5) = (32 - 2)/5 = 6$ ile uyuşur. Bunlardan herhangi biri için, $\mathbb{F}_2[x]/(f) \cong \mathbb{F}_{32}$ içinde $x$ sınıfı 0 ya da 1 değildir, yani bir üreteçtir ve $f$ ilkeldir. `TestExercises` testi 30 üreteci sayar.
:::

::: solution exr:ffld-discrete-log
Logaritmalar $\operatorname{ind}_\alpha(\alpha^3 + \alpha + 1) = 7$, $\operatorname{ind}_\alpha(\alpha^3 + \alpha^2 + \alpha) = 11$ ve $\operatorname{ind}_\alpha(\alpha^2 + 1) = 8$'dir. Bu yüzden bölüm $\alpha^{7 + 11 - 8} = \alpha^{10} = \alpha^2 + \alpha + 1$'dir. Sonra $\alpha^3 + \alpha = \alpha^9$ ve $b = \alpha^k$ için $2k \equiv 9 \pmod{15}$ gerekir, yani $k = 12$ ve $b = \alpha^3 + \alpha^2 + \alpha + 1$. Son olarak $(\alpha^7)^j = \alpha^9$ için $7j \equiv 9 \pmod{15}$ gerekir. $7 \cdot 13 = 91 \equiv 1$ olduğundan $j = 9 \cdot 13 = 117 \equiv 12$. Kontrol: $7 \cdot 12 = 84 \equiv 9 \pmod{15}$.
:::

::: solution exr:ffld-count-degree-six
Möbius formülüyle, $\mu(1) = 1$, $\mu(2) = \mu(3) = -1$, $\mu(6) = 1$ ve $\mu(4) = \mu(12) = 0$ alınarak,
$$ N_3(6) = \frac{3^6 - 3^3 - 3^2 + 3}{6} = \frac{696}{6} = 116 , \qquad N_2(12) = \frac{2^{12} - 2^6 - 2^4 + 2^2}{12} = \frac{4020}{12} = 335 . $$
İkinci toplamda $d = 4$ ve $d = 12$ terimleri düşer, çünkü $\mu(4) = \mu(12) = 0$. Onlar $2^3$ ve $2^1$ taşıyacaktı.
:::

::: solution exr:ffld-sum-two-squares
$q$ çift ise Frobenius dönüşümü $a \mapsto a^2$ örtendir, bu yüzden bir $b$ için $c = b^2 + 0^2$. $q$ tek sayı ise $a^2 = b^2$ eşitliği ancak ve ancak $b = \pm a$ ise geçerlidir ve $a \neq 0$ için $a \neq -a$. Böylece 0 dahil olmak üzere kareler kümesi $S$, $1 + (q - 1)/2 = (q + 1)/2$ elemanlıdır. $c - S = \{c - b^2\}$ kümesi de $(q + 1)/2$ elemanlıdır. Birlikte $q + 1 > q$ elemanları vardır, yani kesişirler: bir $a, b$ için $a^2 = c - b^2$. `TestExercises` testi $\mathbb{F}_9$'un her elemanını kontrol eder.
:::

::: solution exr:ffld-x4-plus-1
$p = 2$ için $x^4 + 1 = (x + 1)^4$. $p$ tek sayı olsun. O zaman $p^2 - 1 = (p - 1)(p + 1)$ ardışık iki çift sayının çarpımıdır ve bunlardan biri 4'e bölünür, yani $8 \mid p^2 - 1$. Bu durumda devirli $\mathbb{F}_{p^2}^\times$ grubunda mertebesi 8 olan bir $\zeta$ elemanı vardır. Onun $\zeta^4$ kuvvetinin mertebesi 2'dir ve mertebesi 2 olan tek eleman $-1$'dir, yani $\zeta^4 = -1$. Böylece $\zeta$, $x^4 + 1$ polinomunun $\mathbb{F}_{p^2}$ içinde bulunan bir köküdür ve $\mathbb{F}_p$ üzerindeki minimal polinomunun derecesi 1 ya da 2'dir. Bu, $x^4 + 1$ polinomunun has bir çarpanıdır. `TestExercises` testi bunu $p \leq 23$ için doğrular.
:::

::: solution exr:ffld-lfsr-cycles
Adım $(s_0, s_1, s_2, s_3) \mapsto (s_3, s_0 + s_3, s_1 + s_3, s_2 + s_3)$ biçimindedir. $1000$'dan başlayınca durumlar $1000, 0100, 0010, 0001, 1111$ olur ve sonra yine $1000$ gelir. Yani periyot 5'tir, nitekim $x^5 - 1 = (x - 1)(x^4 + x^3 + x^2 + x + 1)$. Polinom indirgenemezdir, bu yüzden @prop:ffld-lfsr-period gereğince sıfırdan farklı her durumun periyodu 5'tir. On beş durum üç döngüye ayrılır. $1100$'ün döngüsü $1100, 0110, 0011, 1110, 0111$'dir ve üçüncü döngü $1010, 0101, 1101, 1001, 1011$'dir.
:::

::: solution exr:ffld-primitive-table
`TestPrimitiveTable` testi $n = 1, \dots, 8$ için 2, 1, 2, 3, 6, 9, 18, 30 indirgenemez polinomun içinden sırasıyla 1, 1, 2, 2, 6, 6, 18, 16 ilkel polinom bulur. Bunlar $\varphi(2^n - 1)/n$ değerine eşittir: örneğin $\varphi(255)/8 = 128/8 = 16$ ve $\varphi(63)/6 = 36/6 = 6$. Nedeni şudur: $\mathbb{F}_{2^n}^\times$ grubunun bir üreteci hiçbir has alt cisimde değildir, bu yüzden minimal polinomunun derecesi $n$'dir ve ilkeldir. Onun $n$ eşleniğinin mertebesi aynıdır, bu yüzden her ilkel polinom $\varphi(2^n - 1)$ üretecin $n$ tanesini karşılar.
:::

::: solution exr:ffld-lean-generator
```lean
example : (3 : ZMod 7) ^ 6 = 1 ∧ (3 : ZMod 7) ^ 2 ≠ 1 ∧ (3 : ZMod 7) ^ 3 ≠ 1 := by
  decide
```
`ZMod 7` içinde kuvvetler $3^2 = 2$, $3^3 = 6$ ve $3^6 = 1$'dir ve `decide` bunları hesaplar. Burada $6 = 2 \cdot 3$, yani $6/3 = 2$ ve $6/2 = 3$, @prop:ffld-generators önermesinin 3. maddesinin istediği iki üstür.
:::

::: solution exr:ffld-wilson
$g$ bir üreteç olsun. Sıfırdan farklı elemanların çarpımı $g^{0 + 1 + \dots + (q-2)} = g^{(q-1)(q-2)/2}$'dir. $q$ tek sayı ise $h = g^{(q-1)/2}$ için $h^2 = 1$ ve $h \neq 1$'dir, yani $h = -1$ ve $q - 2$ tek sayı olduğundan çarpım $h^{q-2} = -1$'dir. $q$ çift ise çarpım $(g^{q-1})^{(q-2)/2} = 1 = -1$'dir. Toplam için $0^k = 0$ ve öbür terimler $0 \leq j \leq q - 2$ için $(g^k)^j$ kuvvetleridir. $g^k \neq 1$ olduğundan geometrik toplam $\bigl((g^k)^{q-1} - 1\bigr)/(g^k - 1) = 0$'dır.
:::

::: solution exr:ffld-euler-criterion
$g$ bir üreteç ve $a = g^j$ olsun. $j$ çift ise $a = (g^{j/2})^2$. $a = (g^i)^2$ ise $j \equiv 2i \pmod{q - 1}$ ve $q - 1$ çift olduğundan $j$ çifttir. Yani $a$, ancak ve ancak $j$ çiftse bir karedir ve bu, $0 \leq j < q - 1$ üslerinin $(q - 1)/2$ tanesi için geçerlidir. Sonra $a^{(q-1)/2} = g^{j(q-1)/2}$ ifadesi, ancak ve ancak $q - 1$, $j(q-1)/2$'yi bölüyorsa, yani $j$ çiftse 1'dir. Son olarak @exr:ffld-wilson alıştırmasındaki gibi $-1 = g^{(q-1)/2}$, bu yüzden $-1$, ancak ve ancak $(q - 1)/2$ çiftse, yani $q \equiv 1 \pmod 4$ ise bir karedir.
:::

::: solution exr:ffld-intersection
$d = \gcd(m, n)$ olsun. Kesişim $E$, hem $\mathbb{F}_{p^m}$ hem $\mathbb{F}_{p^n}$ içinde bir alt cisimdir. @thm:ffld-subfields gereğince $k \mid m$ ve $k \mid n$ olmak üzere $p^k$ elemanı vardır, yani $k \mid d$. Tersine, $a^{p^d} = a$ ise bunu $m/d$ kez uygulamak $a^{p^m} = a$ verir ve aynı şekilde $a^{p^n} = a$. Bu yüzden $\mathbb{F}_{p^d} = \{a : a^{p^d} = a\}$ ikisinin de içindedir ve $E = \mathbb{F}_{p^d}$. Bileşik cisim $C$'nin $p^c$ elemanı olsun. $\mathbb{F}_{p^m}$ ve $\mathbb{F}_{p^n}$ onun alt cisimleridir, yani $m \mid c$ ve $n \mid c$, ve böylece $e = \operatorname{lcm}(m, n)$, $c$'yi böler. $e \mid N$ olduğundan $\mathbb{F}_{p^e}$ alt cismi vardır ve yukarıdaki argümanla ikisini de içerir. Bu yüzden $C = \mathbb{F}_{p^e}$.
:::

::: solution exr:ffld-trace
Her $a \mapsto a^{q^i}$ dönüşümü $\operatorname{Fr}$'nin bir kuvvetidir, bu yüzden toplamsaldır. $c \in \mathbb{F}_q$ için $(ca)^{q^i} = c^{q^i}a^{q^i} = ca^{q^i}$. Yani $\operatorname{Tr}$, $\mathbb{F}_q$-doğrusaldır. Sonra
$$ \operatorname{Tr}(a)^q = a^q + a^{q^2} + \dots + a^{q^n} = \operatorname{Tr}(a) , $$
çünkü $a^{q^n} = a$. Yani $\operatorname{Tr}(a)$, $x^q - x$ polinomunun bir köküdür ve $\mathbb{F}_q$ içindedir. Son olarak $\operatorname{Tr}(a)$, $a$'nın $q^{n-1}$ dereceli bir polinomudur, bu yüzden en çok $q^{n-1} < q^n$ kökü vardır. O zaman görüntü, $\mathbb{F}_q$'nun sıfırdan farklı bir $\mathbb{F}_q$-alt uzayıdır ve bu, $\mathbb{F}_q$'nun tamamıdır.
:::

::: solution exr:ffld-closure
$K$ sonluysa $g = 1 + \prod_{a \in K}(x - a)$ polinomunun derecesi $\lvert K\rvert \geq 2$'dir ve her $a \in K$ için $g(a) = 1$. Bu yüzden $K$ cebirsel olarak kapalı değildir.

$f$, $\Omega$ üzerinde sabit olmayan bir polinom olsun. Katsayıları $Q = p^{n!}$ için bir $\mathbb{F}_{Q}$ içinde yer alır. $g$, $f$'nin $\mathbb{F}_Q$ üzerinde $d$ dereceli indirgenemez bir çarpanı olsun. $Q^d$ elemanlı $\mathbb{F}_Q[x]/(g)$ cisminde, @prop:ffld-roots-xq gereğince $x$ sınıfı $x^{Q^d} - x$ polinomunun bir köküdür. Yani $g$, $x^{Q^d} - x$ polinomunu böler. $m = n + d$ olsun. $(n + 1)(n + 2)\cdots(n + d)$ çarpımı $d$'nin bir katını içerir, bu yüzden $n!\,d$, $m!$'i böler. @thm:ffld-subfields gereğince $\mathbb{F}_{p^{m!}}$, $x^{Q^d} - x$ polinomunun $Q^d = p^{n!d}$ kökünü içerir, yani bu polinom orada parçalanır. Onun çarpanı $g$'nin $\mathbb{F}_{p^{m!}} \subset \Omega$ içinde bir kökü vardır ve $f$'nin de vardır.
:::

::: solution exr:ffld-galois-imaginaries
$F$ indirgenemez olduğundan $\mathbb{F}_p[x]/(F)$ bir cisimdir ve ifadeler onun, her biri bir kez yazılmış elemanlarıdır. Tersinir elemanlar grubunun $N = p^\nu - 1$ elemanı vardır, bu yüzden $a \neq 0$ için Lagrange teoremiyle $a^N = 1$. Her $d \mid N$ için $\psi(d)$, mertebesi $d$ olan elemanların sayısı olsun. $\psi(d) > 0$ ise mertebesi $d$ olan bir $a$ seçin. Kuvvetleri, en çok $d$ kökü olan $x^d - 1$ polinomunun $d$ farklı köküdür. Yani mertebesi $d$ olan her eleman $a$'nın bir kuvvetidir ve $\psi(d) = \varphi(d)$. Dolayısıyla her $d$ için $\psi(d) \leq \varphi(d)$. $N$ mertebeli devirli grup $\sum_{d \mid N}\varphi(d) = N$ olduğunu gösterir ve $\sum_{d \mid N}\psi(d) = N$ de geçerlidir. Bu yüzden her $d$ için $\psi(d) = \varphi(d)$ ve $\psi(N) = \varphi(N) \geq 1$.
:::

::: solution exr:ffld-moore
$K$ cismi $\mathbb{F}_p$'yi içerir ve sıfırdan farklı her eleman $g$'nin bir kuvvetidir, bu yüzden $K = \mathbb{F}_p(g)$. $g$'de değerlendirme $\mathbb{F}_p[x]/(m) \cong \mathbb{F}_p(g) = K$ verir ve $\deg m = n$. $g^{p^n} = g$ olduğundan $m$, $x^{p^n} - x$ polinomunu böler. $K'$ içinde @prop:ffld-roots-xq, $x^{p^n} - x = \prod_{b \in K'}(x - b)$ verir. $K'[x]$ içinde tek türlü çarpanlamayla, monik çarpan $m$, bazı $x - b$ çarpanlarının çarpımıdır, yani $K'$ içinde bir $b$ kökü vardır. O zaman $x \mapsto b$ bir $\mathbb{F}_p[x]/(m) \to K'$ halka dönüşümü tanımlar. Kaynağı bir cisim olduğu için birebirdir ve iki tarafın da $p^n$ elemanı vardır. Bu yüzden $K \cong \mathbb{F}_p[x]/(m) \cong K'$.
:::
