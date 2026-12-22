---
title: "Çözümler"
source: content/T2-algebraic-number-theory/08-quadratic-fields/solutions.md
source_hash: "fecf5bbc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:qfld-opening
1. $61 = 4^2 + 5 \cdot 3^2$ ve $109 = 8^2 + 5 \cdot 3^2$'dir. İkinci form için $(x, y) = (4, 1)$, $32 + 8 + 3 = 43$ verir; $(x, y) = (-1, 5)$ ise $2 - 10 + 75 = 67$ verir.
2. $5 = 0^2 + 5 \cdot 1^2$ birinci biçimdedir, $2 = 2 \cdot 1^2$ ikinci biçimdedir. Öteki formlar bu değerleri almaz: $x^2 + 5y^2 \neq 2$'dir ve $2x^2 + 2xy + 3y^2 = 5$, çözümü olmayan $(2x + y)^2 + 5y^2 = 10$'u verirdi.
3. $p$ ve $q$'nun üstündeki $\mathfrak{p}$ ve $\mathfrak{q}$ asalları esas değildir. Grubun iki sınıfı vardır, dolayısıyla $\mathfrak{p}\mathfrak{q}$ esastır ve normu $pq$ olan bir $x + y\sqrt{-5}$ üreteci vardır. $21$ için $21 = 4^2 + 5 \cdot 1^2$'dir.
:::

::: answer chk:qfld-character
1. $\mathbb{Q}(\sqrt{-6})$ için $-24 = 4 \cdot (-6)$, $\mathbb{Q}(\sqrt{21})$ için $21$ ve $\mathbb{Q}(\sqrt{15})$ için $60 = 4 \cdot 15$. Ötekiler temel diskriminant değildir: $-7 \equiv 1 \pmod 4$ ile $-28 = 4 \cdot (-7)$'dir ve $-9$ ile $45$ karesiz değildir.
2. $-24 = (-3) \cdot 8$, $60 = (-3) \cdot 5 \cdot (-4)$ ve $-104 = 13 \cdot (-8)$'dir.
3. Burada $d = 40 = 5 \cdot 8$'dir. $2$ asalı dallanır. $3$ için her iki çarpan da $-1$'dir, dolayısıyla parçalanır. $11$ için $\chi_5(11) = 1$ ve $\chi_8(11) = -1$'dir, dolayısıyla atıldır. Bir asal, iki çarpan eşit olduğunda parçalanır. Bunlar, değerleri $1$ olan $1, 9, 31, 39$ ve değerleri $-1$ olan $3, 13, 27, 37$ kalanlarıdır.
:::

::: answer chk:qfld-norm-euclidean
1. Bölüm $\frac58 - \frac58\sqrt{-7}$'dir. $\kappa = \frac{1 - \sqrt{-7}}{2}$ tam sayısı yakındır ve $\kappa(1 + \sqrt{-7}) = 4$'tür. Demek ki kalan, normu $1$ olan $1$'dir.
2. $\frac{1 + \sqrt{-5}}{2}$ noktasının bütün tam sayılara norm uzaklığı en az $\frac{1 + 5}{4} = \frac32$'dir. Teorem $\mathbb{Q}(\sqrt{-5})$'in norma göre bir Öklid cismi olmadığını söyler ve nedeni bu noktadır.
3. $\frac{1 + \sqrt{-3}}{2}$ noktasının $0$, $1$, $\sqrt{-3}$ ve $1 + \sqrt{-3}$'e uzaklığı $1$'dir ve öteki bütün elemanlar daha uzaktır. Teorem $\mathcal{O}_K$ hakkındadır ve bu nokta $\mathcal{O}_K$'dedir.
:::

::: answer chk:qfld-forms
1. Burada $d = -104$ ve $a = 3$, $b = 2$, $c = (4 + 104)/12 = 9$'dur. $[3, 2, 9]$ formu indirgenmiştir.
2. $k = -1$ kaydırmasıyla $[3, 4, 6] \sim [3, -2, 5]$'tir ve $[3, -4, 6] \sim [3, 2, 5]$'tir. Bunlar iki farklı indirgenmiş formdur. @eq:qfld-steps içindeki ikinci adım $[5, 4, 5]$'i $[5, -4, 5]$'e götürür.
3. $10$'a kadar olan değerler $2, 3, 4, 6, 8, 9$'dur. $\mathfrak{p} = \mathbb{Z}2 + \mathbb{Z}\frac{1 + \sqrt{-23}}{2}$ olsun. $\frac{3 + \sqrt{-23}}{2}$ sayısının normu $8$'dir ve bu sayı $2$'ye bölünmez, dolayısıyla $\mathfrak{p}^3$'ü ya da $\mathfrak{p}'^3$'ü üretir. Demek ki $\mathfrak{p}$'nin sınıfının küpü $1$'dir ve $\mathfrak{p}'^2$'nin normu $4$'tür ve $\mathfrak{p}$'nin sınıfındadır.
:::

::: answer chk:qfld-composition
1. $u = 1$, $v = w = 0$ ile $e = \gcd(2, 2, 0) = 2$'dir. Demek ki $A = 1$ ve $B \equiv 2 \cdot (-1)/2 \equiv 1 \pmod 2$ olur. Çarpım, karşıt formlar için olması gerektiği gibi, $[1, 1, 6]$'dır.
2. $w = 1$ ile $e = 1$, $A = 4$ ve $B \equiv (1 - 47)/2 = -23 \equiv 1 \pmod 8$'dir. $[4, 1, 3]$ formu, indirgenmiş olan $[3, -1, 4]$'e denktir.
3. $a_1 = a_2 = 1$, $B = 0$, $C = 5$ ile $X = 4 \cdot 1 - 5 \cdot 1 \cdot 1 = -1$ ve $Y = 4 \cdot 1 + 1 \cdot 1 = 5$ elde ederiz. Gerçekten, $1 + 5 \cdot 25 = 126$'dır.
:::

::: answer chk:qfld-real
1. $d = 24$ için $y = 1$ değeri $20$ ve $28$, $y = 2$ ise $92$ ve $100 = 10^2$ verir. Demek ki $\varepsilon = 5 + 2\sqrt 6$'dır. $d = 60$ ve $y = 1$ için $56$ ve $64 = 8^2$ elde ederiz. Demek ki $\varepsilon = 4 + \sqrt{15}$'tir.
2. $b$ sayısı tek sayıdır ve $b < \sqrt{13}$'tür. $b = 1$ için $ac = -3$ ve $\lvert a + c \rvert < 1$ gerekir, bu ise olanaksızdır. $b = 3$ için $ac = -1$'dir. Demek ki devir $[1, 3, -1], [-1, 3, 1]$'dir ve çarpım $\bigl(\frac{3 + \sqrt{13}}{2}\bigr)^2$'dir. Bu, $\varepsilon^2 = \eta$'dır, çünkü $\varepsilon$'un normu $-1$'dir.
3. Hayır, çünkü $2$, $5$ modülünde bir kare değildir. Birinci devir $[-1, 6, 1]$'i içerir, dolayısıyla $x^2 - 10y^2$, örneğin $(3, 1)$'de, $-1$ değerini alır. İkinci devir $[2, 4, -3]$ ve $[3, 4, -2]$'yi içerir, dolayısıyla $3$ değeri, örneğin $(1, 1)$'de, ortaya çıkar.
:::

::: answer chk:qfld-genus
1. $-104 = 13 \cdot (-8)$ için $t = 2$'dir, dolayısıyla her birinin $6/2 = 3$ sınıfı olan $2$ cins vardır. $-420$ için $t = 4$'tür ve $8$ cins vardır.
2. $x^2 + 21y^2$ formu esas cinsin biricik sınıfıdır. Demek ki koşul $\chi_{-4}(p) = \chi_{-3}(p) = \chi_{-7}(p) = 1$, yani $p \equiv 1 \pmod{12}$ ve $p \equiv 1, 2, 4 \pmod 7$'dir. Bunlar $1$, $25$ ve $37$ kalanlarıdır.
3. Birinci denklem için $-bc = 35 \equiv 2$, $3$ modülünde bir kare olmalıdır, ama değildir. Demek ki sıfırdan farklı çözüm yoktur. $5x^2 + 7y^2 - 3z^2 = 0$ için $21 \equiv 1$'in $5$ modülünde, $15 \equiv 1$'in $7$ modülünde ve $-35 \equiv 1$'in $3$ modülünde bir kare olması gerekir. Hepsi sağlanır ve $(1, 1, 2)$ bir çözümdür.
:::

::: answer chk:qfld-limits
1. $71 = 2 \cdot 2^2 + 7 \cdot 3^2$ ve $127 = 1^2 + 14 \cdot 3^2$'dir.
2. $8$'in $71$ modülündeki karekökleri $\pm 24$'tür. Demek ki $x^2$, $23$ ya da $-25$ olurdu. Hiçbiri $71$ modülünde bir kare değildir. Demek ki $71$, $x^2 + 14y^2$ değildir.
3. $\chi_5$ ve $\chi_{-4}$ karakterleri gereğince, $20$ ile aralarında asal olan bir değer $20$ modülünde, $x^2 + 5y^2$ için $1$ ya da $9$, $2x^2 + 2xy + 3y^2$ için ise $3$ ya da $7$'dir. Önerme tek bir cinsteki formlar hakkındadır, bunlar ise iki cinstedir.
:::

::: answer chk:qfld-euler
1. Değerler $17, 19, 23, 29, 37, 47, 59, 73, 89, 107, 127, 149, 173, 199, 227, 257$'dir ve hepsi asaldır. Burada $q = 17$ ve $q - 2 = 15$'tir, dolayısıyla $h(-67) = 1$'dir.
2. $41$'in her $n$ katı için değer $41$'e bölünür. Bir $p$ asalı $n^2 + n + 41 = \operatorname{N}(n + \omega)$'yı bölüyorsa, $p \nmid n + \omega$ olduğundan, normu $p$ olan bir ideal vardır. $h(-163) = 1$ olduğu için bu ideal esastır. Demek ki $y \neq 0$ ile $4p = (2x + y)^2 + 163y^2$ ve $p \geq 41$ olur.
3. $n = 10$ için değer $121 = 11^2$, $n = 11$ için $143 = 11 \cdot 13$'tür. $n = 12$ için $167$ asalıdır.
:::

## Alıştırmalar

::: solution exr:qfld-list
Tek sayı olan bir $d \equiv 1 \pmod 4$ karesiz olmalı ve $1$ olmamalıdır. Bu, $\mathbb{Q}(\sqrt d)$ cisimleri için $-19, -15, -11, -7, -3, 5, 13, 17$ verir. Çift sayı olan bir $d = 4m$ için $m$'nin $\lvert m \rvert \leq 5$, karesiz ve $m \equiv 2, 3 \pmod 4$ olması gerekir. Bu, $\mathbb{Q}(\sqrt m)$ cisimleri için $m = -5, -2, -1, 2, 3$ ve $d = -20, -8, -4, 8, 12$ verir. Toplam $13$ temel diskriminant vardır.
:::

::: solution exr:qfld-split-23
@ex:qfld-chi-23 gereğince $2$ ve $3$ asalları parçalanır, $5$ ve $7$ ise atıldır. $p = 2$ ve $b = 1$ için $(1 + 23)/8 = 3$'tür, dolayısıyla form $[2, 1, 3]$'tür. $p = 3$ ve $b = 1$ için $(1 + 23)/12 = 2$'dir, dolayısıyla form $[3, 1, 2] \sim [2, -1, 3]$'tür. Eşlenik ideallerin formları karşıt formlardır.
:::

::: solution exr:qfld-reduce
Diskriminant $121 - 140 = -19$'dur. $k = -1$ kaydırması $[7, -3, 1]$ verir, yer değiştirme $[1, 3, 7]$ verir ve $k = -1$ kaydırması $[1, 1, 5]$ verir. Bu indirgenmiştir. İlk kaydırma $x$'in yerine $x - y$'yi koyar. Demek ki $7x^2 + 11xy + 5y^2$'nin $(-1, 1)$'deki değeri $[7, -3, 1]$'in $(0, 1)$'deki değeridir, bu ise $1$'dir. Gerçekten, $7 - 11 + 5 = 1$'dir.
:::

::: solution exr:qfld-39
$a \leq \sqrt{13} < 4$ olması ve $b$'nin tek sayı olması gerekir. $b = \pm 1$ için $ac = 10$'dur ve bu $[1, 1, 10]$, $[2, 1, 5]$ ve $[2, -1, 5]$ verir. $b = \pm 3$ için $a \geq 3$ ile $ac = 12$'dir ve bu $[3, 3, 4]$ verir. Demek ki $h(-39) = 4$'tür.

$[2, 1, 5]$'in $C$ sınıfının karesi için $e = 1$, $w = 1$, $A = 4$ ve $B \equiv (1 - 39)/2 = -19 \equiv 5 \pmod 8$'dir. Bu, $[4, 5, 4] \sim [4, -3, 3] \sim [3, 3, 4]$'tür. Esas sınıf değildir, dolayısıyla $C$'nin mertebesi $4$'tür ve grup devirlidir.
:::

::: solution exr:qfld-norm-nine
$10 \equiv 1 \pmod 3$ olduğundan $\mathfrak{p} \neq \mathfrak{p}'$ ile $(3) = \mathfrak{p}\mathfrak{p}'$'dür. Normu $9$ olan idealler $(3)$, $\mathfrak{p}^2$ ve $\mathfrak{p}'^2$'dir. $1 + \sqrt{10}$ sayısının normu $-9$'dur ve bu sayı $3$'e bölünmez, dolayısıyla $\mathfrak{p}^2$'yi ya da $\mathfrak{p}'^2$'yi üretir ve eşleniği ötekini üretir. $\varepsilon = 3 + \sqrt{10}$ biriminin normu $-1$'dir. Demek ki $(1 + \sqrt{10})(3 + \sqrt{10}) = 13 + 4\sqrt{10}$, normu $9$ olan bir üreteçtir ve $13 - 4\sqrt{10}$ eşlenik ideali üretir.

Normu $1$ olan birimler, $\eta = \varepsilon^2 = 19 + 6\sqrt{10}$ ile $\pm\eta^n$'dir. Demek ki çözümler şununla verilir:
$$ x + y\sqrt{10} = \pm 3\eta^n, \quad \pm(13 + 4\sqrt{10})\eta^n, \quad \pm(13 - 4\sqrt{10})\eta^n, \qquad n \in \mathbb{Z} . $$
Örneğin $(13 - 4\sqrt{10})\eta = 7 + 2\sqrt{10}$ ve $49 - 40 = 9$'dur.
:::

::: solution exr:qfld-six
Burada $d = -24 = (-3) \cdot 8$'dir. İndirgenmiş formlar için $a \leq \sqrt 8 < 3$'tür ve $b$ çift sayıdır. Bunlar $[1, 0, 6]$ ve $[2, 0, 3]$'tür; $a = b = 2$ için $c = 28/8$ sayısı bir tam sayı değildir. Demek ki $h(-24) = 2$'dir ve her birinin tek bir sınıfı olan iki cins vardır.

@cor:qfld-genus-primes gereğince bir $p \nmid 24$ asalı ancak ve ancak $\chi_{-3}(p) = \chi_8(p) = 1$ ise $x^2 + 6y^2$'dir. Bu, $p \equiv 1 \pmod 3$ ve $p \equiv \pm 1 \pmod 8$, yani $p \equiv 1$ ya da $7 \pmod{24}$ demektir. $2x^2 + 3y^2$ formu, her iki değeri de $-1$ olan asalları alır: $p \equiv 2 \pmod 3$ ve $p \equiv \pm 3 \pmod 8$, yani $p \equiv 5$ ya da $11 \pmod{24}$. $2$ ve $3$ asallarını da alır.
:::

::: solution exr:qfld-sqrt-three
Tam sayılar $\mathbb{Z}[\sqrt 3]$'tür. $\xi = r + s\sqrt 3 \in K$ olsun. $\lvert r - x \rvert \leq \frac12$ ve $\lvert s - y \rvert \leq \frac12$ olan $x, y$ tam sayılarını seçin ve $\kappa = x + y\sqrt 3$ koyun. O zaman şu geçerlidir:
$$ -\frac34 \leq \operatorname{N}(\xi - \kappa) = (r - x)^2 - 3(s - y)^2 \leq \frac14 , $$
dolayısıyla $\lvert \operatorname{N}(\xi - \kappa) \rvert < 1$ olur.
:::

::: solution exr:qfld-cycles-60
$b$ sayısı, $b^2 < 60$ olan bir çift sayıdır ve $\lvert ac \rvert = (60 - b^2)/4$, $b = 2$ için $14$, $b = 4$ için $11$ ve $b = 6$ için $6$'dır. $b > \lvert a + c \rvert$ koşulu $14 = 1 \cdot 14 = 2 \cdot 7$ için ve $11 = 1 \cdot 11$ için sağlanmaz. $6 = 1 \cdot 6 = 2 \cdot 3$ için sağlanır, çünkü $5 < 6$ ve $1 < 6$'dır. Demek ki sekiz indirgenmiş form vardır. $[a, 6, c]$'nin sağ komşusu $[c, 6, a]$'dır, çünkü $c \mid 6$ için $6 \equiv -6 \pmod{2c}$'dir. Devirler şunlardır:
$$ \begin{gathered} [1, 6, -6], [-6, 6, 1]; \qquad [-1, 6, 6], [6, 6, -1]; \\ [2, 6, -3], [-3, 6, 2]; \qquad [-2, 6, 3], [3, 6, -2] . \end{gathered} $$
Demek ki $h^+(60) = 4$'tür. $\varepsilon = 4 + \sqrt{15}$ biriminin normu $1$'dir, dolayısıyla $h(60) = 2$'dir. $60 = (-3) \cdot 5 \cdot (-4)$'ün üç asal böleni olduğundan, her birinin tek bir sınıfı olan $4$ cins vardır.
:::

::: solution exr:qfld-narrow
$[\mathfrak{a}]^+ \mapsto [\mathfrak{a}]$ dönüşümü $\operatorname{Cl}^+(K)$'den $\operatorname{Cl}(K)$'ye giden örten bir homomorfizmadır. Çekirdeği, $(\lambda)$ esas ideallerinin dar sınıflarından oluşur. $\operatorname{N}(\lambda) > 0$ ise bu sınıf $1$'dir. $\operatorname{N}(\lambda) < 0$ ise $(\lambda) = \lambda/\sqrt d \cdot (\sqrt d)$ ve $\operatorname{N}(\lambda/\sqrt d) = -\operatorname{N}(\lambda)/d > 0$'dır, dolayısıyla bu, $(\sqrt d)$'nin sınıfıdır. Demek ki çekirdek $\{1, [(\sqrt d)]^+\}$'dır.

$(\sqrt d)$'nin sınıfı ancak ve ancak bu idealin, $u$ bir birim olmak üzere, normu pozitif olan bir $u\sqrt d$ üreteci varsa $1$'dir. $\operatorname{N}(u\sqrt d) = -d\operatorname{N}(u)$ olduğundan bu, normu $-1$ olan bir birim olduğu anlamına gelir. Bütün birimler, normu $\operatorname{N}(\varepsilon)^k$ olan $\pm\varepsilon^k$'lerdir, dolayısıyla bu $\operatorname{N}(\varepsilon) = -1$ demektir. Bu durumda çekirdeğin tek bir elemanı vardır ve $h^+(d) = h(d)$'dir. Bunun dışında iki elemanı vardır ve $h^+(d) = 2h(d)$'dir.
:::

::: solution exr:qfld-lucky
Her durumda $b$ tek sayıdır ve $\lvert b \rvert \leq a \leq \sqrt{\lvert d \rvert/3}$'tür. $d = -43$ için $a \leq 3$'tür ve $ac = (b^2 + 43)/4$, $11$ ya da $13$'tür. $d = -67$ için $a \leq 4$'tür ve $\lvert b \rvert = 1, 3$ için $ac$, $17$ ya da $19$'dur. $d = -163$ için $a \leq 7$'dir ve $ac$, $41, 43, 47$ ya da $53$'tür. Bütün bu sayılar asaldır ve $a < c$'dir, dolayısıyla $a = 1$'dir. O zaman $b = 1$'dir ve tek bir indirgenmiş form vardır.

Teorem, $n^2 + n + 11$'in $0 \leq n \leq 9$ için, $n^2 + n + 17$'nin $0 \leq n \leq 15$ için ve $n^2 + n + 41$'in $0 \leq n \leq 39$ için asal olduğunu söyler.
:::

::: solution exr:qfld-composition
$s = (b_1 + b_2)/2$ olsun. $b_1, b_2, d$ sayılarının paritesi aynıdır, dolayısıyla $s$ ve $(b_1b_2 + d)/2$ tam sayıdır. $\mathfrak{a}_1\mathfrak{a}_2$ idealini $\mathbb{Z}$ üzerinde şu dört çarpım üretir:
$$ a_1a_2, \quad \frac{a_1b_2 + a_1\sqrt d}{2}, \quad \frac{a_2b_1 + a_2\sqrt d}{2}, \quad \frac{\frac{b_1b_2 + d}{2} + s\sqrt d}{2} . $$
@prop:idfn-quadratic-ideals gereğince bu ideal, $c, A \geq 1$ ve $B$ tam sayılarıyla $c\bigl(\mathbb{Z}A + \mathbb{Z}\frac{B + \sqrt d}{2}\bigr)$'dir. $\frac{\sqrt d}{2}$'nin, elemanlarındaki katsayıları $c$'nin katlarıdır. Listeye göre bunlar $\gcd(a_1, a_2, s) = e$'nin katlarıdır. Demek ki $c = e$'dir. Norm $e^2A = \operatorname{N}\mathfrak{a}_1\operatorname{N}\mathfrak{a}_2 = a_1a_2$'dir, dolayısıyla $A = a_1a_2/e^2$'dir.

Son üç çarpımı $u$, $v$, $w$ katsayılarıyla birleştirir ve şu elemanı elde ederiz:
$$ \frac12\Bigl(ua_1b_2 + va_2b_1 + w\frac{b_1b_2 + d}{2}\Bigr) + e\frac{\sqrt d}{2} $$
Bu, idealin bir elemanıdır. Katsayısı $e$ olan elemanlar, $k \in \mathbb{Z}$ olmak üzere $e\frac{B + \sqrt d}{2} + eAk$'dir. Karşılaştırma, $B$ için $2A$ modülündeki denkliği verir. @ex:qfld-form-of-ideal gereğince idealin formu $[A, B, (B^2 - d)/(4A)]$'dır, çünkü $e > 0$ çarpanının normu pozitiftir ve bu çarpan dar sınıfı değiştirmez.
:::

::: solution exr:qfld-order-two
$[a, b, c]$'nin $C$ sınıfı için ancak ve ancak $C = C^{-1}$, yani $[a, b, c] \sim [a, -b, c]$ ise $C^2 = 1$'dir. $b = 0$ ise iki form eşittir. $a = b$ ise $k = -1$ kaydırması $[a, a, c]$'yi $[a, -a, c]$'ye götürür. $a = c$ ise yer değiştirme $[a, b, a]$'yı $[a, -b, a]$'ya götürür.

Tersine, üç koşuldan hiçbirinin sağlanmadığını varsayın. $\lvert b \rvert = a$ olan bir indirgenmiş form için $b = a$'dır, dolayısıyla $0 < \lvert b \rvert < a < c$ olur. O zaman $[a, -b, c]$ de indirgenmiştir ve farklı bir formdur. @thm:qfld-reduced gereğince formlar denk değildir.
:::

::: solution exr:qfld-negative-unit
Burada $d = p$ ve $t = 1$'dir, dolayısıyla @thm:qfld-genus gereğince yalnızca bir belirsiz sınıf vardır, o da birim elemandır. $(\sqrt p)$ idealinin karesi $\operatorname{N}(p) > 0$ olan $(p)$'dir, dolayısıyla dar sınıfı belirsizdir. Buradan, bir $u$ birimi ve $\operatorname{N}(u\sqrt p) = -p\operatorname{N}(u) > 0$ ile $(\sqrt p) = (u\sqrt p)$ olur. Demek ki $\operatorname{N}(u) = -1$'dir. $u = \pm\varepsilon^k$ olduğundan $\operatorname{N}(\varepsilon) = -1$ elde ederiz ve @prop:qfld-narrow gereğince $h^+(p) = h(p)$'dir. Mertebesi $2$ olan elemanı bulunmayan bir grubun mertebesi tek sayıdır, dolayısıyla $h(p)$ tek sayıdır.
:::

::: solution exr:qfld-principal-genus
$-56 = (-7) \cdot 8$'dir ve @ex:qfld-genus-56 gereğince esas cins $x^2 + 14y^2$ ve $2x^2 + 7y^2$'nin sınıflarından oluşur. İkinci form $2$ ve $7$ değerlerini alır. Bir $p \nmid 56$ asalı için @cor:qfld-genus-primes, $\chi_{-7}(p) = \chi_8(p) = 1$ koşulunu verir. Bu, $p \equiv 1, 2, 4 \pmod 7$ ve $p \equiv 1, 7 \pmod 8$ demektir. Çin kalan teoremi altı kalanı verir: $1, 9, 25$ ($8$ modülünde $1$ için) ve $15, 23, 39$ ($8$ modülünde $7$ için).
:::

::: solution exr:qfld-5460
@prop:idfn-class-bound gereğince her sınıf, $\mathcal{O}_K$'nin normu en çok $\sqrt{1820} < 43$ olan bir idealini içerir. Bu ideal, normu en çok $42$ olan asal ideallerin bir çarpımıdır. Demek ki sınıf grubunu bu asallar üretir.

$2, 3, 5, 7, 13$ asalları dallanır ve ideallerinin kareleri $(p)$'dir. $d$'nin $11, 17, 19, 23, 29, 31, 41$ modülündeki kalanları $7, 14, 12, 14, 21, 27, 34$'tür. Bunların hiçbiri bir kare değildir, dolayısıyla bu asallar atıldır ve idealleri esastır. Kalan asal $37$'dir. $4^2 + 5460 = 4 \cdot 37 \cdot 37$ olduğundan $[37, 4, 37]$ formu vardır ve bu form $37$'nin üstündeki bir asal ideale aittir. $a = c$ ile indirgenmiştir, dolayısıyla @exr:qfld-order-two gereğince sınıfının mertebesi en çok $2$'dir. Eşlenik idealin sınıfı ters sınıftır.

Demek ki sınıf grubunu mertebesi en çok $2$ olan elemanlar üretir ve her sınıf belirsizdir. $t = 5$ olduğundan @thm:qfld-genus, $h(d) = 2^4 = 16$ ve $16$ cins verir. Demek ki her cinsin tek bir sınıfı vardır.
:::

::: solution exr:qfld-real-euclidean
*1. ve 2. maddeler.* Her iki durumda da $\mathcal{O}_K = \mathbb{Z}[\sqrt m]$'dir. $K$'nin norma göre bir Öklid cismi olduğunu varsayın. $\xi = \frac tm\sqrt m$ için $\bigl\lvert \operatorname{N}\bigl(z + (x - \frac tm)\sqrt m\bigr) \bigr\rvert < 1$ olan $z, x$ tam sayıları vardır. $m$ ile çarpar ve $X = mx - t$ koyarız. O zaman şunlar geçerlidir:
$$ \lvert X^2 - mz^2 \rvert < m, \qquad X^2 - mz^2 \equiv t^2 \pmod m . $$
1\. maddede, $t^2$'nin sınıfında olan ve mutlak değeri $m$'den küçük olan sayılar $t^2 - 5m$ ve $t^2 - 6m$'dir. Demek ki $X^2 - t^2$, $m(z^2 - 5)$ ya da $m(z^2 - 6)$'dır. $8$ modülünde $t^2 \equiv 1$ ve $X^2 \equiv 0, 1, 4$'tür, dolayısıyla sol taraf $7$, $0$ ya da $3$'tür. Sağ tarafta $z^2 - 5$ sayısı $3$, $4$ ya da $7$, $z^2 - 6$ sayısı ise $2$, $3$ ya da $6$'dır. $m \equiv 3 \pmod 8$ için çarpımlar $1, 4, 5$ ve $6, 1, 2$'dir. $m \equiv 7 \pmod 8$ için $5, 4, 1$ ve $6, 5, 2$'dir. Bunların hiçbiri $0$, $3$ ya da $7$ değildir. Bu bir çelişkidir.

2\. maddede sayılar $t^2 - 2m$ ve $t^2 - 3m$'dir, dolayısıyla $X^2 - t^2$, $m(z^2 - 2)$ ya da $m(z^2 - 3)$'tür. Sol taraf $8$ modülünde yine $7$, $0$ ya da $3$'tür. Sağ taraf çift sayıdır, dolayısıyla $8$ modülünde $0$ olmalıdır. Ama $m \equiv 2 \pmod 4$'tür ve ne $z^2 - 2$ ne de $z^2 - 3$, $4$'e bölünür. Bu bir çelişkidir.

*3. madde.* Uzunluğu $2$'den büyük olan bir açık aralık, tek sayı olan bir tam sayı içerir. $m \geq 88$ için $\sqrt{6m} - \sqrt{5m} > 2$, $m \geq 40$ için ise $\sqrt{3m} - \sqrt{2m} > 2$'dir. Demek ki yalnızca küçük $m$'ler kalır. $m \equiv 3 \pmod 4$ için, $15$ için $t = 9$, $23$ için $t = 11$, $31$ için $t = 13$, $39, 43$ için $t = 15$, $51, 55$ için $t = 17$, $67, 71$ için $t = 19$ ve $79, 83, 87$ için $t = 21$ alırız. $m \equiv 2 \pmod 4$ için, $10$ için $t = 5$, $22$ için $t = 7$ ve $30, 34, 38$ için $t = 9$ alırız. Geriye kalan karesiz sayılar $3, 7, 11, 19, 35, 47, 59$ ve $2, 6, 14, 26$'dır.

$m = 14, 26, 35, 47, 59$ olan cisimler başka argümanlar gerektirir. $m \equiv 2, 3 \pmod 4$ olan ötekiler için, örneğin $m = 2$ ve $3$ için, norma göre Öklid cismi oldukları gösterilir. $m = 2$ için @exr:qfld-sqrt-three alıştırmasının tahmini $\lvert \operatorname{N}(\xi - \kappa) \rvert \leq \frac12$ verir. @eq:qfld-euclidean-list listesinin tamamını ispatlamıyoruz. Literatürde $m = 97$ olan cisim, 1952'de Barnes ve Swinnerton-Dyer onu çıkarana kadar on yıl boyunca listedeydi [@lemmermeyer1995].
:::

::: solution exr:qfld-table
Bunu `quadratic` paketinin `Fundamental` ve `Reduced` fonksiyonları yapar. $3043$ temel diskriminant vardır. $1$ sınıf sayısı @thm:qfld-class-number-one teoreminin $9$ diskriminantı için, $2$ sınıf sayısı @sec:qfld-euler kısmındaki $18$ diskriminant için, $3$ sınıf sayısı ise $-23$'ten $-907$'ye kadar $16$ diskriminant için ortaya çıkar. En büyük sınıf sayısı, $d = -9239$'da $139$'dur.
:::

::: solution exr:qfld-lean
```lean
import Mathlib.NumberTheory.Zsqrtd.Basic
import Mathlib.Tactic.Linarith

example (x : ℤ√(-5)) : IsUnit x ↔ x = 1 ∨ x = -1 := by
  rw [← Zsqrtd.norm_eq_one_iff' (by norm_num)]
  constructor
  · intro h
    rw [Zsqrtd.norm_def] at h
    have him : x.im = 0 := by
      by_contra hne
      have : 0 < x.im * x.im := mul_self_pos.mpr hne
      nlinarith [mul_self_nonneg x.re]
    have hre : (x.re - 1) * (x.re + 1) = 0 := by
      rw [him] at h
      linarith
    rcases mul_eq_zero.mp hre with h1 | h1
    · left
      ext
      · simp only [Zsqrtd.re_one]; linarith
      · simpa using him
    · right
      ext
      · simp only [Zsqrtd.re_neg, Zsqrtd.re_one]; linarith
      · simpa using him
  · rintro (rfl | rfl) <;> simp [Zsqrtd.norm_def]
```

$x$ biriminin normu $1$'dir, dolayısıyla iki koordinatı için $x_1^2 + 5x_2^2 = 1$'dir. İkinci koordinat `x.im` $0$ değilse karesi en az $1$ ve toplam en az $5$'tir. Demek ki $0$'dır ve $(x_1 - 1)(x_1 + 1) = 0$ olur.
:::
