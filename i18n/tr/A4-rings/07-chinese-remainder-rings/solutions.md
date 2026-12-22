---
title: Çözümler
source: content/A4-rings/07-chinese-remainder-rings/solutions.md
source_hash: "a0214575"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rcrt-coprime
1. $22 = 15 + 7$ ve $15 = 2 \cdot 7 + 1$, bu yüzden $1 = 15 - 2(22 - 15) = 3 \cdot 15 - 2 \cdot 22$. $a = 45$ ve $b = -44$ alın.
2. $x^2 + 1 = (x + 1)(x - 1) + 2$ ve $2$, $\mathbb{Q}$ içinde tersinir bir elemandır, bu yüzden $(x^2 + 1)$ ve $(x + 1)$ aralarında asaldır. $x + 1$, $x^2 - 1$'i böldüğü için $(x^2 - 1) + (x + 1)$ toplamı $(x + 1)$'dir ve bu $\mathbb{Q}[x]$ değildir. Bu iki ideal aralarında asal değildir.
3. $10\mathbb{Z}$ ve $15\mathbb{Z}$ için: $IJ = 150\mathbb{Z}$ ve $I \cap J = 30\mathbb{Z}$. Aralarında asal olan $10\mathbb{Z}$ ve $21\mathbb{Z}$ için: $IJ = I \cap J = 210\mathbb{Z}$.
:::

::: answer chk:rcrt-theorem
1. $M = 36$. $M_1 = 9 \equiv 1 \pmod 4$, bu yüzden $e_1 = 9$. $M_2 = 4$ sayısının $9$ modülündeki tersi $7$'dir, bu yüzden $e_2 = 28$. O hâlde $x = 3 \cdot 9 + 7 \cdot 28 = 223 \equiv 7 \pmod{36}$. Kontrol: $7 \equiv 3 \pmod 4$.
2. $f = 5 e_1 + e_2 = \tfrac52 (x + 1) + \tfrac12 (1 - x) = 2x + 3$. O hâlde $f(1) = 5$ ve $f(-1) = 1$.
3. $6 \cdot 10 \cdot 15 = 900 = 30 \cdot 30$. $2$ modülünde $6$ ve $10$ çarpanları $0$'dır, $3$ modülünde $6$ ve $15$ çarpanları $0$'dır, $5$ modülünde de $10$ ve $15$ çarpanları $0$'dır. Bu yüzden çarpım $2\mathbb{Z} \cap 3\mathbb{Z} \cap 5\mathbb{Z} = 30\mathbb{Z}$ içindedir. $15$, $10$, $6$ sayıları sırasıyla $2$, $3$, $5$ modülleri için $e_i$'lerdir ve $i \neq j$ için $e_i e_j = 0$'dır.
:::

::: answer chk:rcrt-products
1. $\mathbb{Z}^\times = \{\pm 1\}$ ve $(\mathbb{Z}/4)^\times = \{1, 3\}$, bu yüzden tersinir elemanlar $(1, 1)$, $(1, 3)$, $(-1, 1)$, $(-1, 3)$'tür. İki çarpanın da yalnızca $0$ ve $1$ idempotent elemanları vardır, bu yüzden idempotent elemanlar $(0, 0)$, $(1, 0)$, $(0, 1)$, $(1, 1)$'dir.
2. Bir cismin idealleri $0$ ve cismin kendisidir. Bu yüzden idealler $0 \times 0$, $\mathbb{Q} \times 0$, $0 \times \mathbb{Q}$ ve $\mathbb{Q} \times \mathbb{Q}$'dur. Maksimal olanlar $\mathbb{Q} \times 0$ ve $0 \times \mathbb{Q}$'dur.
3. $5^2 = 25 \equiv 5$, bu yüzden $e = 5$ uygundur ve $1 - e = -4 = 6$. O hâlde birim elemanı $5$ olan $5 \cdot \mathbb{Z}/10 = \{0, 5\}$, $\mathbb{Z}/2$'dir ve birim elemanı $6$ olan $6 \cdot \mathbb{Z}/10 = \{0, 2, 4, 6, 8\}$, $\mathbb{Z}/5$'tir.
:::

::: answer chk:rcrt-interpolation
1. $f = ax^2 + bx + c$ olsun. O hâlde $c = 1$, $a - b + 1 = 4$ ve $a + b + 1 = 0$, bu yüzden $a = 1$, $b = -2$ ve $f = x^2 - 2x + 1 = (x - 1)^2$.
2. $f$, $2$ ve $3$ noktalarında sıfırdır, bu yüzden $f = c(x - 2)(x - 3)$. O hâlde $f(1) = 2c = 1$ ile $c = 3$ bulunur ve $\mathbb{F}_5$ üzerinde $f = 3x^2 - 15x + 18 = 3x^2 + 3$.
3. $f \equiv 1 + 2x \pmod{x^2}$, bu yüzden $f = 1 + 2x + cx^2$. O hâlde $f(1) = 3 + c = 0$ ve $f = 1 + 2x - 3x^2$.
:::

::: answer chk:rcrt-computing
1. Kalanlar $123 \cdot 45 \equiv 4 \cdot 3 \equiv 5 \pmod 7$, $\equiv 2 \cdot 1 = 2 \pmod{11}$ ve $\equiv 6 \cdot 6 \equiv 10 \pmod{13}$'tür. Geri kurulan sayı $530$'dur. Ama $123 \cdot 45 = 5535 > 1001$, bu yüzden $M$ çok küçüktür ve $530 = 5535 - 5 \cdot 1001$. Dördüncü bir asal olan $17$, $M = 17017$ verir ve bu yeterlidir.
2. Çarpım en çok $200$ basamaklıdır. $9000$ ile $10^4$ arasındaki bir asal $3.95$ basamaktan fazladır ve $51 \cdot 3.95 > 201$. Bu yüzden böyle $51$ asal yeterlidir. $10^4$'ten küçük elli asal her zaman yeterli değildir, çünkü çarpımları $10^{200}$'ün altındadır ve iki sayının çarpımı bundan büyük olabilir.
3. $18$, $5$ modülünde $3$, $7$ modülünde $4$'tür. $-17.5$ ile $17.5$ arasındaki aralıkta bu sayı $18 - 35 = -17$'dir.
:::

::: answer chk:rcrt-zn
1. $45 = 9 \cdot 5$, bu yüzden $(\mathbb{Z}/45)^\times \cong (\mathbb{Z}/9)^\times \times (\mathbb{Z}/5)^\times \cong \mathbb{Z}/6 \times \mathbb{Z}/4$ ve $\varphi(45) = 24$.
2. $36 = 4 \cdot 9$ iki asal çarpana sahiptir, bu yüzden $4$ idempotent vardır: $0$, $1$, $9$ ($4$ modülünde $1$, $9$ modülünde $0$) ve $28$ ($4$ modülünde $0$, $9$ modülünde $1$).
3. $24 = 8 \cdot 3$, bu yüzden $4 \cdot 2 = 8$ tane vardır. Bunlar $1, 5, 7, 11, 13, 17, 19, 23$'tür, yani $\mathbb{Z}/24$'ün bütün tersinir elemanları.
:::

## Alıştırmalar

::: solution exr:rcrt-system
1. $M = 180$. $M_1 = 45 \equiv 1 \pmod 4$, bu yüzden $e_1 = 45$. $M_2 = 20 \equiv 2 \pmod 9$ ve tersi $5$'tir, bu yüzden $e_2 = 100$. $M_3 = 36 \equiv 1 \pmod 5$, bu yüzden $e_3 = 36$. O hâlde $x = 45 + 200 + 108 = 353 \equiv 173 \pmod{180}$. Kontrol: $173 = 43 \cdot 4 + 1 = 19 \cdot 9 + 2 = 34 \cdot 5 + 3$.
2. $x \equiv 5 \pmod 6$ denkliği, $x \equiv 1 \pmod 2$ ve $x \equiv 2 \pmod 3$ ikilisidir. Birincisi $x \equiv 3 \pmod 4$ denkliğinden çıkar. Bu yüzden sistem, modülleri aralarında asal olan $x \equiv 3 \pmod 4$, $x \equiv 2 \pmod 3$ sistemidir ve çözümleri $x \equiv 11 \pmod{12}$'dir.
3. $x \equiv 1 \pmod 4$ denkliğine göre $x$ tek sayıdır, $x \equiv 2 \pmod 6$ denkliğine göre ise çift sayıdır.
:::

::: solution exr:rcrt-idempotents-z12
1. $0, 1, \dots, 11$ sayılarının $12$ modülündeki kareleri $0, 1, 4, 9, 4, 1, 0, 1, 4, 9, 4, 1$'dir. Bu yüzden $x^2 = x$ eşitliği $x = 0, 1, 4, 9$ için sağlanır.
2. $12 = 4 \cdot 3$ iki asal çarpana sahiptir, bu yüzden $2^2 = 4$ idempotent vardır. $4$, $4$ modülünde $0$ ve $3$ modülünde $1$'dir; $9$ ise $4$ modülünde $1$ ve $3$ modülünde $0$'dır.
3. $4 \cdot \mathbb{Z}/12 = \{0, 4, 8\}$ kümesinin birim elemanı $4$'tür, çünkü $4 \cdot 4 = 16 = 4$ ve $4 \cdot 8 = 32 = 8$. Bu küme $\mathbb{Z}/3$'tür. $9 \cdot \mathbb{Z}/12 = \{0, 3, 6, 9\}$ kümesinin birim elemanı $9$'dur, çünkü $9 \cdot 3 = 27 = 3$, $9 \cdot 6 = 54 = 6$ ve $9 \cdot 9 = 81 = 9$. Toplama altında $9$ tarafından üretilen, mertebesi $4$ olan devirli bir gruptur, yani $\mathbb{Z}/4$'tür. Buradan $\mathbb{Z}/12 \cong \mathbb{Z}/3 \times \mathbb{Z}/4$ çıkar.
:::

::: solution exr:rcrt-three-values
1. $-1$, $1$, $2$ düğümleri için:
   $$ l_0 = \frac{(x - 1)(x - 2)}{6}, \qquad l_1 = -\frac{(x + 1)(x - 2)}{2}, \qquad l_2 = \frac{(x + 1)(x - 1)}{3} . $$
   Bu yüzden $f = 2 l_0 + 5 l_2 = \frac13 (x^2 - 3x + 2) + \frac53 (x^2 - 1) = 2x^2 - x - 1$. Kontrol: $f(2) = 8 - 2 - 1 = 5$.
2. $f = ax^2 + bx + c$ olsun. O hâlde $c = 1$, $a + b = 1$ ve $4a + 2b = 3$. Bu yüzden $2a = 3 - 2 = 1$, $a = 4$ ve $b = -3 = 4$. Böylece $f = 4x^2 + 4x + 1 = (2x + 1)^2$ ve $\mathbb{F}_7$ içinde $f(2) = 25 = 4$.
:::

::: solution exr:rcrt-x-and-x-minus-1
1. $x - (x - 1) = 1$. Çarpımları $(x(x - 1)) = (x^2 - x)$'tir.
2. $0$ noktasında değerlendirme $\mathbb{Z}[x]/(x) \cong \mathbb{Z}$ verir, $1$ noktasında değerlendirme de $\mathbb{Z}[x]/(x - 1) \cong \mathbb{Z}$ verir (@prop:pring-factor-theorem). @thm:rcrt-crt izomorfizmayı verir.
3. $x \in (x)$ ve $1 - x \in (x - 1)$ olmak üzere $1 = x + (1 - x)$ eşitliğinden, $(x)$ ideali için eleman $e_1 = 1 - x$'tir ve değerleri $(1, 0)$'dır; $(x - 1)$ için eleman $e_2 = x$'tir ve değerleri $(0, 1)$'dir. $x^2 - x$ modülünde $x^2 \equiv x$ ve $(1 - x)^2 = 1 - 2x + x^2 \equiv 1 - x$.
4. $f(2) - f(0)$, $j \geq 1$ için $a_j 2^j$ terimlerinin toplamıdır, bu yüzden çifttir. Bu yüzden $(0, 1)$ bir $(f(0), f(2))$ ikilisi değildir. $(x)$ ve $(x - 2)$ idealleri aralarında asal değildir (@ex:rcrt-coprime-poly).
:::

::: solution exr:rcrt-product-intersection
1. $(I \cap J)(I + J)$, $c \in I \cap J$, $a \in I$ ve $b \in J$ olmak üzere $c(a + b)$ çarpımları tarafından üretilir. Burada $c \in J$ olduğu için $ca = ac$, $IJ$ içindedir ve $c \in I$ olduğu için $cb$ de $IJ$ içindedir.
2. $I + J = R$ ise $I \cap J = (I \cap J)R \subseteq IJ \subseteq I \cap J$.
3. $IJ = (x^2, xy)$ ve $(x) \subseteq (x, y)$ olduğu için $I \cap J = (x)$. $(x^2, xy)$ içindeki bir elemanın her teriminin toplam derecesi en az $2$'dir, bu yüzden $x \notin IJ$. Burada $I + J = (x, y)$ bütün halka değildir.
:::

::: solution exr:rcrt-gaussian-5
1. @prop:ufd-gaussian-mod-p gereğince $\mathbb{Z}[i]/(5) \cong \mathbb{F}_5[x]/(x^2 + 1)$. $\mathbb{F}_5$ içinde $x^2 + 1 = x^2 - 4 = (x - 2)(x + 2)$. $(x + 2) - (x - 2) = 4$ tersinir olduğu için iki çarpan aralarında asaldır. Bu yüzden $f \mapsto (f(2), f(-2))$ ile $\mathbb{F}_5[x]/(x^2 + 1) \cong \mathbb{F}_5 \times \mathbb{F}_5$ olur ve $i$, $(2, -2)$'ye gider.
2. Değerleri $(1, 0)$ olan eleman $(x + 2)/4 = 4(x + 2) = 4x + 3$'tür, yani $3 + 4i$. Gerçekten $(3 + 4i)^2 = -7 + 24i \equiv 3 + 4i \pmod 5$. Öbürü $1 - (3 + 4i) \equiv 3 + i$'dir ve $(3 + i)^2 = 8 + 6i \equiv 3 + i$.
3. $\mathbb{Z}[i]/(3) \cong \mathbb{F}_3[x]/(x^2 + 1)$. $x^2 + 1$ polinomu $0, 1, 2$ noktalarında $1, 2, 2$ değerlerini alır, yani kökü yoktur ve $\mathbb{F}_3$ üzerinde indirgenemezdir. Bölüm halkası $9$ elemanlı bir cisimdir. Bir cismin yalnızca $0$ ve $1$ idempotent elemanları vardır, bu yüzden @prop:rcrt-idempotent-split gereğince sıfırdan farklı iki halkanın çarpımı değildir.
:::

::: solution exr:rcrt-hermite-one
1. $c_2 = f''(1)/2 = 2$ olduğu için $f = 2 - (x - 1) + 2(x - 1)^2 = 2x^2 - 5x + 5$.
2. $f \equiv 1 \pmod{x^2}$ demek $f(0) = 1$ ve $f'(0) = 0$ demektir, bu yüzden $f = 1 + cx^2$. O hâlde $f(1) = 1 + c = 0$ ve $f = 1 - x^2$.
3. Katlılığı $m$ olan tek bir $a$ noktası için, derecesi $m$'den küçük olan tek $f$, $f$'nin $(x - a)^m$ modülündeki sınıfıdır ve bu sınıf $\sum_{j < m} \frac{f^{(j)}(a)}{j!} (x - a)^j$'dir. Bu, $a$ noktasındaki Taylor formülünün $m - 1$ dereceli terimden sonra kesilmiş hâlidir.
:::

::: solution exr:rcrt-roots-105
1. @ex:rcrt-sunzi örneğindeki gibi $e_1 = 70$, $e_2 = 21$, $e_3 = 15$.
2. $105$ modülünde $\pm 70 \pm 21 \pm 15$ toplamları şunlardır:
   $$ 1, \ 76, \ 64, \ 34, \ 71, \ 41, \ 29, \ 104 $$
   İşaretler sırasıyla $+++$, $++-$, $+-+$, $+--$, $-++$, $-+-$, $--+$, $---$'dir. Örneğin $29^2 = 841 = 8 \cdot 105 + 1$.
3. $u = 29, 34, 41, 64, 71, 76$ için $\gcd(28, 105) = 7$, $\gcd(33, 105) = 3$, $\gcd(40, 105) = 5$, $\gcd(63, 105) = 21$, $\gcd(70, 105) = 35$, $\gcd(75, 105) = 15$. Her biri, $u \equiv 1 \pmod p$ olan $p$ asallarının çarpımıdır.
:::

::: solution exr:rcrt-crt-induction
1. $a + b = 1$ olsun, $a \in I$, $b \in J$. $(r + I, s + J)$ ikilisi $rb + sa$'nın görüntüsüdür, çünkü $I$ modülünde $b \equiv 1$ ve $a \equiv 0$, $J$ modülünde $b \equiv 0$ ve $a \equiv 1$ olur. Çekirdek, @prop:rcrt-product-inter gereğince $I \cap J = IJ$'dir.
2. $I_k$, $I_1, \dots, I_{k-1}$'in her biriyle aralarında asaldır, bu yüzden @lem:rcrt-coprime-product gereğince çarpımları $J$ ile de aralarında asaldır. $k = 2$ durumu $R/JI_k \cong R/J \times R/I_k$ verir.
3. Tümevarımla $R/J \cong R/I_1 \times \dots \times R/I_{k-1}$. İki izomorfizmayı birleştirin. İkisi de $r$'nin sınıfını her bileşendeki $r$ sınıflarına gönderir, bu yüzden sonuç @eq:rcrt-map dönüşümüdür.
:::

::: solution exr:rcrt-split-direct
1. $re + se = (r + s)e$ ve $(re)(se) = (rs)e^2 = (rs)e$, bu yüzden $Re$ kapalıdır. $0 = 0e$ ve $-re = (-r)e$ elemanlarını içerir. Her $re$ için $e \cdot re = re^2 = re$, yani $e$ onun birim elemanıdır. Halka aksiyomları $R$ içinde geçerli olduğu için burada da geçerlidir.
2. Dönüşüm toplamları korur. Çarpımları da korur, çünkü $(rs)e = (re)(se)$ ve $(rs)(1 - e) = (r(1 - e))(s(1 - e))$, ve $1$'i birim eleman olan $(e, 1 - e)$'ye gönderir. $re = 0$ ve $r(1 - e) = 0$ ise $r = re + r(1 - e) = 0$. Örtenlik için, $e(1 - e) = 0$ olduğundan $ae + b(1 - e)$, $(ae, b(1 - e))$'ye gider.
3. Bir tamlık bölgesinde $e(1 - e) = 0$ eşitliği $e = 0$ ya da $e = 1$ verir. Sıfırdan farklı iki halkanın $R \times S$ çarpımının, ne $0$ ne de $1$ olan $(1, 0)$ idempotent elemanı vardır.
4. $(e + f)^2 = e^2 + 2ef + f^2 = e + f$.
:::

::: solution exr:rcrt-x4-minus-1
1. $x^4 - 1 = (x - 1)(x + 1)(x - i)(x + i)$, ikişer ikişer aralarında asal dört doğrusal çarpandır, bu yüzden halka $\mathbb{C}^4$'tür ve $16$ idempotent eleman vardır.
2. $x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$ ve $x^2 + 1$, $\mathbb{R}$ üzerinde indirgenemezdir. Üç çarpan ikişer ikişer aralarında asaldır, bu yüzden halka $\mathbb{R} \times \mathbb{R} \times \mathbb{C}$'dir ve $8$ idempotent eleman vardır.
3. $\mathbb{F}_5$ üzerinde $1, 2, 3, 4$ elemanları köktür, bu yüzden $x^4 - 1 = (x - 1)(x - 2)(x - 3)(x - 4)$ ve halka $\mathbb{F}_5^4$'tür, $16$ idempotent eleman vardır. $\mathbb{F}_3$ üzerinde $x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$ ve $x^2 + 1$ indirgenemezdir, bu yüzden halka $\mathbb{F}_3 \times \mathbb{F}_3 \times \mathbb{F}_3[x]/(x^2 + 1)$'dir. Bu, sırasıyla $3$, $3$ ve $9$ elemanlı cisimlerin çarpımıdır ve $8$ idempotent eleman vardır.
:::

::: solution exr:rcrt-needs-coprime
1. $r$, $(1, 0)$'a gidiyorsa $1 - r \in I$ ve $r \in J$, bu yüzden $1 = (1 - r) + r \in I + J$. Tersine, $I + J = R$ ise dönüşüm @thm:rcrt-crt gereğince örtendir.
2. $\gcd(m, n) = 1$ ise bu, @cor:rcrt-f1 sonucudur. $\gcd(m, n) = d > 1$ ise $\operatorname{lcm}(m, n) = mn/d < mn$, $(0, 0)$'a gider ama $\mathbb{Z}/mn$ içinde $0$ değildir. Bu yüzden dönüşüm birebir değildir ve iki tarafın da $mn$ elemanı olduğu için örten de değildir.
3. Görüntüsü $(1, 0)$ olan bir eleman, $x$'in $2$ modülünde $1$ olan bir $xg$ katı olurdu. Bu katın sabit terimi $0$'dır, oysa $2$ modülünde $1$ olan bir polinomun sabit terimi tek sayıdır.
:::

::: solution exr:rcrt-sunzi
1. $70 = 2 \cdot 35$ ve $2 \cdot 35 \equiv 1 \pmod 3$, $21 = 1 \cdot 21$ ve $21 \equiv 1 \pmod 5$, $15 = 1 \cdot 15$ ve $15 \equiv 1 \pmod 7$. Her biri öbür iki modülde $0$'dır. $105$ modülünde: $70^2 = 4900 = 46 \cdot 105 + 70$, $21^2 = 441 = 4 \cdot 105 + 21$ ve $15^2 = 225 = 2 \cdot 105 + 15$.
2. $2 \cdot 70 + 3 \cdot 21 + 2 \cdot 15 = 233$ ve $233 - 2 \cdot 105 = 23$. Kontrol: $23 = 7 \cdot 3 + 2 = 4 \cdot 5 + 3 = 3 \cdot 7 + 2$.
3. $M = 180$. Sayılar, $4$ modülü için $45$ ($45 \equiv 1 \pmod 4$ olduğundan), $5$ için $36$ ($36 \equiv 1 \pmod 5$ olduğundan) ve $9$ için $100$'dür ($100 \equiv 1 \pmod 9$ olduğundan). Her biri öbür iki modülde $0$'dır.
:::

::: solution exr:rcrt-qin
1. Bir çözüm, $\gcd(12, 18) = 6$ modülünde $x \equiv a$ ve $x \equiv b$ koşullarını sağlar, bu yüzden $a \equiv b \pmod 6$. Tersine, $a \equiv b \pmod 6$ olsun ve $x$, @cor:rcrt-f1 gereğince çözümü olan $x \equiv a \pmod 4$, $x \equiv b \pmod 9$ sistemini çözsün. O hâlde $x \equiv b \equiv a \pmod 3$, bu yüzden $x \equiv a \pmod{12}$. Ayrıca $x \equiv a \equiv b \pmod 2$, bu yüzden $x \equiv b \pmod{18}$.
2. Birinci sistemin bir çözümü $x \equiv a \pmod 4$ ve $x \equiv b \pmod 9$ koşullarını sağlar ve 1. madde karşıtını verir. $a = 5$, $b = 11$ için: $x \equiv 1 \pmod 4$ ve $x \equiv 2 \pmod 9$ koşulları $x \equiv 29 \pmod{36}$ verir. Kontrol: $29 \equiv 5 \pmod{12}$ ve $29 \equiv 11 \pmod{18}$.
3. En az bir $m_i$'yi bölen her $p$ asalı için, $p$'nin $m_i$ sayılarından en az birini bölen en büyük kuvveti $p^e$ olsun ve $p^e \mid m_i$ olan bir $i$ seçin. $n_i$, $i$'ye verilen asal kuvvetlerin çarpımı olsun. O hâlde $n_i \mid m_i$, $n_i$'ler ikişer ikişer aralarında asaldır ve çarpımları $\operatorname{lcm}(m_1, \dots, m_k)$'dır. Sistem çözülebilirse, her asal için 1. maddedeki akıl yürütmeyle $x \equiv a_i \pmod{n_i}$ sistemiyle aynı çözümlere sahiptir.
:::

::: solution exr:rcrt-garner
1. $m_1$ modülünde $v_1$ dışındaki her terim $0$'dır, bu yüzden $v_1 = a_1 \bmod m_1$. $m_2$ modülünde yalnızca $v_1 + v_2 m_1$ kalır, bu yüzden $v_2 m_1 \equiv a_2 - v_1$ ve $v_2 = (a_2 - v_1) c \bmod m_2$.
2. $v_i = (a_i - s_i) c_i \bmod m_i$, burada $s_i = v_1 + v_2 m_1 + \dots + v_{i-1} m_1 \cdots m_{i-2}$ ve $c_i$, $m_1 \cdots m_{i-1}$'in $m_i$ modülündeki tersidir. $s_i \bmod m_i$ değerini Horner kuralıyla hesaplayın: $s = v_{i-1}$, sonra $s = s \cdot m_{i-2} + v_{i-2}$ ve böyle devam edin; her adım $m_i$ modülünde yapılır. İçindeki her sayı $m_i$'den küçüktür ya da iki böyle sayının çarpımıdır. $c_i$ sabitleri yalnızca modüllere bağlıdır ve bir kez hesaplanabilir.
3. $v_1 = 2$. $v_2 = (3 - 2) \cdot 2 \bmod 5 = 2$, çünkü $5$ modülünde $3^{-1} = 2$, bu yüzden $x \equiv 2 + 2 \cdot 3 = 8 \pmod{15}$. $v_3 = (2 - 8) \cdot 1 \bmod 7 = 1$, çünkü $15 \equiv 1 \pmod 7$. Böylece $x = 8 + 1 \cdot 15 = 23$.
4. Basamaklar, tek sözcükler üzerinde yaklaşık $k^2/2$ işlem tutar. Son toplam, uzun bir sayının tek bir sözcükle çarpımlarıyla yaklaşık $k^2/2$ sözcük işlemi tutar. @alg:rcrt-integers da $k^2$'nin bir katı kadar sözcük işlemi ister, ama uzun $M / m_i$ bölmeleri ve uzun $u_i M_i$ çarpımlarıyla. Yani sayımlar aynı mertebededir; Garner yönteminin sabiti daha küçüktür ve uzun bölme gerektirmez.
:::

::: solution exr:rcrt-multiply-go
1. Çarpım $10^{2000}$'in altındadır, bu yüzden $M$ sayısı $2000$'den fazla basamaklı olmalıdır. $2^{31}$'in altındaki en büyük $214$ asalın çarpımı $1998$ basamaklıdır, bu çok küçüktür; en büyük $215$ asalın çarpımı ise $2007$ basamaklıdır. Bu yüzden $215$ asal gerekir. `Primes(215, 1<<31)` onları bulur.
2. $50$ rastgele çiftle yapılan bir çalıştırmada her sonuç `math/big` çarpımıyla uyuştu. Paketin `TestMulModular` testi, $220$ asalla $5$ çift için aynısını yapar.
3. $100$ asalla sonuç $ab \bmod M$'ye eşittir ve bunu `math/big`'in `Mod` fonksiyonu doğrular.
4. Bir sunucuda yapılan bir çalıştırmada `MulModular` her çift için yaklaşık $5$ milisaniye sürdü, `math/big` çarpımı ise yaklaşık $5$ mikrosaniye. Yöntem tek bir çarpım için yaklaşık $1000$ kat yavaştır. Geri kurmanın $215$ adımının her biri yaklaşık $215$ sözcüklük sayılarla çalışır, `math/big` ise yaklaşık $52$ sözcüklük iki sayıyı doğrudan çarpar. @sec:rcrt-computing kısmında söylendiği gibi yöntem, tek bir geri kurmadan önce kalanlar üzerinde çok iş yapıldığında karşılığını verir.
:::
