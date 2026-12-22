---
title: Çözümler
source: content/F2-logic/10-peano-arithmetic/solutions.md
source_hash: "8c672023"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pa-two-kinds
1. $\mathbb{N}$ üzerinde ardıl fonksiyonu birebirdir ve $\infty$'u kendisine gönderir. Bu yüzden birebirdir ve $0$ bir değer değildir. Tümevarım aksiyomu sağlanmaz: $\mathbb{N}$, $0$'ı içerir ve $s$ altında kapalıdır ama $\infty$'u içermez.
2. Cümle $\bigl( (0 = 0 \vee \exists y \, (0 = S(y))) \wedge \forall x \, (\varphi(x) \to \varphi(S(x))) \bigr) \to \forall x \, \varphi(x)$ cümlesidir. Hükmü doğru olduğu için $\mathfrak{N}$ içinde doğrudur: her $n$, $0$'dır ya da $m + 1$ biçimindedir.
3. $\bar{b}$ parametreleriyle $\mathrm{I}_\varphi$ cümlesi $\forall \bar{y}$ ile başlar ve $\mathfrak{N}$ içinde doğrudur. Bu yüzden her $\bar{b}$ seçimi için $\mathfrak{M}$ içinde de geçerlidir. $\varphi(x, \bar{b})$, $A$ kümesini tanımlasaydı $0$'da geçerli olurdu ve $x$'ten $S(x)$'e geçerdi. Böylece $\mathrm{I}_\varphi$ onun $c$'de de geçerli olmasını sağlardı.
:::

::: answer chk:pa-axioms
1. $\bar{1} + \bar{1} = \bar{1} + S(0) = S(\bar{1} + 0)$ eşitliği Q5 ile, $S(\bar{1} + 0) = S(\bar{1}) = \bar{2}$ eşitliği Q4 ile gelir.
2. $S(-1) = 0$ olduğu için Q1 sağlanmaz. Q8 sıralamayı vermez: $x + S(z) = y$ denkleminin $\mathbb{Z}$ içinde her $x$ ve $y$ için $z = y - x - 1$ çözümü vardır. Bu yüzden Q8, her ikili için $x < y$'yi doğru kılardı.
3. $\mathrm{I}_\varphi$ cümlesi $\forall y \, \bigl( (y + 0 = 0 + y \wedge \forall x \, (y + x = x + y \to y + S(x) = S(x) + y)) \to \forall x \, (y + x = x + y) \bigr)$ cümlesidir. Bir modelde sabit bir $y$ için, $y$ ile değişmeli olan $x$'lerin kümesinden söz eder.
:::

::: answer chk:pa-proves
1. Parametresiz, $\varphi(x)$ yerine $0 + x = x$ alınarak yazılan $\mathrm{I}_\varphi$ aksiyomu.
2. $x \neq 0 \wedge \forall d < S(x) \; \bigl( (\exists w < S(x) \; (d \cdot w = x) \wedge d \neq \bar{1}) \to \exists v < d \; (d = v + v) \bigr)$.
3. $\forall x$ sınırlı olmadığı için bu cümle sınırlı değildir. $\mathfrak{N}$ içinde doğrudur. $\mathsf{PA}$ onu @prop:pa-division ile ispatlar, çünkü $q$ bölümü $q \leq x$ koşulunu sağlar.
:::

::: answer chk:pa-nonstandard
1. $c \neq 0$ olduğu için Q3'e göre $c = S(d)$ ve $d = c - \bar{1}$ olur. $d$ standart olsaydı $c = S(d)$ de standart olurdu. Demek ki en küçük standart olmayan eleman yoktur.
2. $a = \bar{m}$ ve $b = \bar{n}$ ise @prop:pa-numerals gereğince $a + b = \overline{m + n}$ olur.
3. Hayır. Q7'ye göre $c \cdot c = c \cdot (c - \bar{1}) + c$ olur ve $c \cdot (c - \bar{1}) \geq c - \bar{1}$ standart değildir. Yani $c \cdot c$, @thm:pa-order-type ispatındaki gibi $c$'nin standart olmayan bir uzaklık üstünde yer alır.
:::

::: answer chk:pa-overspill
1. $\varphi(x)$, $d$ parametresiyle $x \cdot x < d$ olsun. Standart $n$ için $\bar{n} \cdot \bar{n} = \overline{n^2}$ standarttır ve bu yüzden $d$'nin altındadır. Taşmaya göre $\varphi[c]$, standart olmayan bir $c$ için geçerlidir.
2. $y \neq 0$ olmasaydı $y = 0$ tanığı her $x$ için işe yarardı, çünkü her $z$, $0$'ı böler. O zaman $d = 0$ standart olmayan bir eleman olmazdı.
3. Çift elemanlar $\exists y \, (x = y + y)$ ile tanımlanır. Standart çift elemanların kümesi tanımlanabilir değildir: $\psi$ onu tanımlasaydı $\psi(x) \vee \exists y \, (x = S(y) \wedge \psi(y))$ standart kısmı tanımlardı. Bu, @prop:pa-standard-not-definable ile çelişir.
:::

::: answer chk:pa-presburger
1. Evet: $\exists z \, (x = z + z + z + S(0))$.
2. Hayır. Asallar $N$'den itibaren $p$ periyoduyla periyodik olsaydı, $q \geq N$ bir asal olarak alınırdı. O zaman $q + p$, $q + 2p$, $\dots$ sayılarının hepsi asal olurdu. Oysa $q + qp = q(1 + p)$ asal değildir.
3. $n^2 + p < (n + 1)^2$ elde etmek için $p < 2n + 1$ gerekir ve bu, $n \geq p$ olduğunda sağlanır.
:::

::: answer chk:pa-independent
1. $35 = 2^5 + 2 + 1 = 2^{2^2 + 1} + 2 + 1$. Yani $\beta_2(35) = 3^{3^3 + 1} + 3 + 1 = 3^{28} + 4 = 22\,876\,792\,454\,965$.
2. $2 = 2^1$ olduğu için $3$ olur ve $g_1 = 2$ bulunur. $3$ tabanında $2$ tek basamaklıdır, bu yüzden $g_2 = 1$ ve $g_3 = 0$ olur.
3. @cor:henk-strong-completeness gereğince $\mathsf{PA}$ bu cümleyi gerektirmez ($\mathsf{PA} \not\models$). Yani $\mathsf{PA}$'nın bir modeli onun değillemesini sağlar. Bu modelde, bir elemandan başlayan Goodstein dizisi hiçbir zaman $0$'a ulaşmaz.
:::

## Alıştırmalar

::: solution exr:pa-numerals
1. $\bar{2} + \bar{2} = S(\bar{2} + \bar{1})$ eşitliği Q5 ile, $\bar{2} + \bar{1} = S(\bar{2} + 0)$ eşitliği Q5 ile ve $\bar{2} + 0 = \bar{2}$ eşitliği Q4 ile gelir. Yani $\bar{2} + \bar{2} = S(S(\bar{2})) = \bar{4}$. Sonra, $\bar{2} \cdot \bar{2} = \bar{2} \cdot \bar{1} + \bar{2}$ eşitliği Q7 ile, $\bar{2} \cdot \bar{1} = \bar{2} \cdot 0 + \bar{2}$ eşitliği Q7 ile, $\bar{2} \cdot 0 = 0$ eşitliği Q6 ile ve $0 + \bar{2} = \bar{2}$ eşitliği Q5 ve Q4'ün ikişer kez kullanılmasıyla gelir. Yani $\bar{2} \cdot \bar{2} = \bar{2} + \bar{2} = \bar{4}$.
2. $S(0) = S(\bar{2})$ ise Q2 gereğince $0 = \bar{2} = S(\bar{1})$ olur ve bu Q1 ile çelişir.
3. $z = \bar{1}$ ile: Q5 ve @chk:pa-axioms hesabı gereğince $\bar{1} + S(\bar{1}) = S(\bar{1} + \bar{1}) = S(\bar{2}) = \bar{3}$. Q8'e göre $\bar{1} < \bar{3}$.
:::

::: solution exr:pa-bounded
1. Birinci ve ikinci formül sınırlıdır: ikincisi $\forall y < x \; (y + y < x + x)$ biçimindedir. Üçüncü formül sınırlı değildir, çünkü sınır olan $y$ bağlı değişkendir. Dördüncü formül de sınırlı değildir.
2. $\exists z < S(y) \; (x \cdot z = y)$; $\exists y < S(x) \; (y \cdot y = x)$. En büyük ortak bölen için: $z$, $x$ ve $y$'yi böler ve $x$ ile $y$'yi bölen her $w < S(x + y)$, $z$'yi böler. Burada “böler” ilk formüldür.
3. Cümle sınırlıdır ve $y = 3$ ile $\mathfrak{N}$ içinde doğrudur. @prop:pa-delta-zero-absolute gereğince $\mathsf{Q}$ onu ispatlar.
:::

::: solution exr:pa-periodic
1. $0$'dan itibaren $3$ periyoduyla periyodiktir. $\exists y \, (x = y + y + y)$ ile tanımlanabilir.
2. $0$'dan itibaren $10$ periyoduyla periyodiktir. Tanımlanabilir.
3. @chk:pa-presburger cevabına göre periyodik değildir. Tanımlanabilir değildir.
4. $10$'dan itibaren $1$ periyoduyla periyodiktir. Tanımlanabilir.
5. Periyodik değildir: $2^k$ ile $2^{k + 1}$ arasındaki aralık büyür. @prop:dfn-presburger-periodic gereğince tanımlanabilir değildir.
:::

::: solution exr:pa-successor
1. $x = 0$ için Q1'e göre $S(0) \neq 0$. $S(S(x)) = S(x)$ ise Q2'ye göre $S(x) = x$ olur. Yani adım geçerlidir ve tümevarım iddiayı verir.
2. $x + y = x$ ve $y = S(z)$ ise $x + S(z) = x$ olur. Q8'e göre $x < x$ çıkar ve bu @prop:pa-order içindeki madde 1 ile çelişir. Yani Q3'e göre $y = 0$. $x + y = 0$ ve $y = S(z)$ ise $S(x + z) = 0$ olur ve bu Q1 ile çelişir. Yani $y = 0$ ve $x = x + 0 = 0$.
3. @prop:pa-q-not-commutative modelinde $a + \bar{1} = a$ ve $\bar{1} \neq 0$.
:::

::: solution exr:pa-q-model
1. $x = a$, $y = 3$ için: $a \cdot 4 = a$ ve $a \cdot 3 + a = a + a = a$. $x = 2$, $y = b$ için: $2 \cdot S(b) = 2 \cdot b = b$ ve $2 \cdot b + 2 = b + 2 = b$.
2. $0 + a = a$ ve $0 + b = b$, yani evet. Çarpma değişmeli değildir: $a \cdot b = a$ ve $b \cdot a = b$.
3. $\varphi(x, y)$ yerine $y + x = x + y$ alın. $y = a$ ile $0$'da geçerlidir, çünkü $a + 0 = a = 0 + a$. $n \in \mathbb{N}$ için $a + n = n + a$ ise $n + 1$'de de iki taraf $a$ olur. Yeni $x$ için de adım geçerlidir, çünkü $S(x) = x$. Ama $x = b$'de sağlanmaz. Yani $\mathrm{I}_\varphi$ yanlıştır.
:::

::: solution exr:pa-sigma-one
1. Tanık $x = 4$'tür: $16 = 8 + 8$. $\bar{4} \cdot \bar{4} = \bar{2} \cdot \bar{4} + \bar{8}$ formülü sınırlıdır ve doğrudur. Bu yüzden $\mathsf{Q}$ onu ispatlar ve böylece $\sigma$'yı da ispatlar.
2. @prop:pa-q-not-commutative modelinde $S(a) = a$. Yani $\mathsf{Q}$'nun bu modeli cümleyi sağlar ve $\mathsf{Q}$ onun değillemesini ispatlamaz. Yani $\mathsf{Q}$ her doğru $\Sigma_1$ cümlesini ispatlar ama yanlış olanların hepsini çürütmez.
3. Evet, @exr:pa-successor gereğince.
:::

::: solution exr:pa-no-sup
1. Standart olmayan her $c$, standart kısmın bir üst sınırıdır (@prop:pa-standard-initial). @chk:pa-nonstandard gereğince standart olmayan $c - \bar{1}$ de öyledir. Yani hiçbir üst sınır en küçük değildir. Standart bir eleman üst sınır değildir, çünkü ardılı standarttır.
2. $c$ en küçük olsaydı $c - \bar{1}$ daha küçük ve standart olmayan bir eleman olurdu.
3. En küçük sayı ilkesi yalnızca bir formülle tanımlanan kümelere uygulanır. Standart olmayan elemanların kümesi tanımlanabilir değildir (@prop:pa-standard-not-definable).
:::

::: solution exr:pa-descending
1. $c_{k + 1}$, $c = c_k$ için @thm:pa-order-type ispatındaki $d$ olsun: $c_k = d + d$ ya da $c_k = d + d + \bar{1}$. İspat, $c_{k + 1}$'in standart olmadığını ve daha alçak bir blokta yer aldığını gösterir.
2. $c_{k + 1}' = c_k' + c_k'$ olsun ve $c_0' = c$ ile başlasın.
3. $\mathbb{N}$ içinde dizinin terimlerinin kümesinin bir en küçük elemanı vardır ve bu, diziyi bitirir. $\mathfrak{M}$ içinde $\{c_0, c_1, \dots\}$ kümesi tanımlanabilir değildir, bu yüzden en küçük sayı ilkesi ona uygulanmaz.
:::

::: solution exr:pa-goodstein-hand
1. $35 = 2^{2^2 + 1} + 2 + 1$ ve $100 = 2^6 + 2^5 + 2^2 = 2^{2^2 + 2} + 2^{2^2 + 1} + 2^2$.
2. $5 = 2^2 + 1$, $3^3 + 1 - 1 = 27$ verir. $3$ tabanında $27 = 3^3$, $4^4 - 1 = 255$ verir. $4$ tabanında $255 = 3 \cdot 4^3 + 3 \cdot 4^2 + 3 \cdot 4 + 3$, $3 \cdot 125 + 3 \cdot 25 + 3 \cdot 5 + 3 - 1 = 467$ verir. Yani dizi $5, 27, 255, 467$ ile başlar.
3. $m \geq 4$ için $m$'nin baş terimi $e \geq 2$ olmak üzere $2^e$'dir ve $3^{\beta_2(e)} \geq 3^e \geq 2^e + 2$ olur. Diğer terimler küçülmez. Yani $\beta_2(m) \geq m + 2$ ve $g_1 \geq m + 1$.
:::

::: solution exr:pa-compute
1. Diziler $1, 0$; $2, 2, 1, 0$ ve $3, 3, 3, 2, 1, 0$'dır. $4$'ten başlayınca ilk terimler $4, 26, 41, 60, 83, 109, 139, 173, 211, 253, 299, 348, \dots$'dir. Örneğin $4$ tabanında $41 = 2 \cdot 4^2 + 2 \cdot 4 + 1$.
2. $10^4$'ü aşan ilk terim, $90$ tabanında yazılan $g_{88} = 10\,085$'tir. $10^5$'i aşan ilk terim, $307$ tabanında $g_{305} = 100\,465$'tir.
3. Liste $0$, $1$ ve $100$'ün altındaki asallardır. $x = 0$ için $y < 0$ yoktur ve $x = 1$ için tek çarpım $0 \cdot 0 = 0$'dır. Yani formül ikisinde de doğrudur ve “asal” için fazladan $\bar{1} < x$ koşulu gerekir.
:::

::: solution exr:pa-arith-laws
1. $z$ üzerinde tümevarım: $z = 0$ için Q4 kullanılır. $x + S(z) = y + S(z)$ ise Q5'e göre $S(x + z) = S(y + z)$ ve Q2'ye göre $x + z = y + z$ olur.
2. Önce $x \cdot (y + z) = x \cdot y + x \cdot z$ dağılma özelliği, $z$ üzerinde tümevarımla, Q6, Q7 ve $+$'nın birleşme özelliğiyle gösterilir. Sonra $0 \cdot x = 0$, $x$ üzerinde tümevarımla gösterilir. Sonra $S(x) \cdot y = x \cdot y + y$, $y$ üzerinde tümevarımla gösterilir: adım, $+$'nın özellikleriyle $S(x) \cdot S(y) = S(x) \cdot y + S(x) = x \cdot y + y + S(x) = x \cdot y + x + S(y) = x \cdot S(y) + S(y)$ olur. Değişme özelliği, @prop:pa-add-commutative içindeki gibi bu ikisinden $y$ üzerinde tümevarımla çıkar. Birleşme özelliği, dağılma özelliğiyle $z$ üzerinde tümevarımla çıkar.
3. $x + S(u) = y$ ise $+$'nın özelliklerine göre $(x + z) + S(u) = y + z$ olur. Çarpım için $y \cdot z = (x + S(u)) \cdot z = x \cdot z + S(u) \cdot z$ ve $z = S(v)$ ile $S(u) \cdot z = u \cdot z + z$ olur. Yani $S(u) \cdot z = S(u \cdot z + v)$ ve $x \cdot z < y \cdot z$.
:::

::: solution exr:pa-underspill
1. Her sınırın ötesinde $\varphi$'nin sağlanmadığı standart elemanlar olsaydı, $\chi(x)$ yerine $\exists y \, (x \leq y \wedge \neg \varphi(y, \bar{b}))$ alın. O zaman $\chi$ her standart elemanda geçerlidir. Taşmaya göre $\chi$ standart olmayan bir $c$'de geçerlidir. Yani $\neg \varphi$, $c \leq y$ olan bir $y$'de geçerlidir ve bu $y$ standart değildir. Bu, varsayımla çelişir.
2. $\chi(x)$ ipucundaki formül olsun. Her standart $\bar{n}$'de, standart bir $y \geq \bar{n}$ ile geçerlidir. Taşmaya göre standart olmayan bir $c$'de geçerlidir. O zaman $\varphi$, standart olmayan bir $y \geq c$'de geçerlidir.
:::

::: solution exr:pa-nonstandard-prime
1. Her $n$ için $\mathbb{N}$ içinde $n$'den büyük bir asal $q$ vardır. Yani $\Sigma_1$ cümlesi, sınırlı bir matrisle $\mathfrak{N}$ içinde doğrudur. @prop:pa-delta-zero-absolute gereğince $\mathfrak{M}$ içinde de geçerlidir.
2. $\varphi(x)$, $\exists p \, (x < p \wedge \pi(p))$ olsun. Madde 1 gereğince her standart elemanda geçerlidir. Taşmaya göre standart olmayan bir $c$'de geçerlidir. Bu, $\mathfrak{M}$ içinde $p > c$ olan bir asal $p$ verir ve $p$ standart değildir.
3. $d$, $\bar{1}$ ve $p$'den farklı olarak $p$'yi bölseydi, $p = d \cdot w$ ve $d, w < p$ olurdu. $\pi(p)$ bunu dışlar. $n \geq 2$ olan standart bir $\bar{n}$, $p$ de değildir, $\bar{1}$ de değildir. Bu yüzden $p$'yi bölmez.
:::

::: solution exr:pa-divisible-induction
1. $x = 0$ için $y = \bar{1}$ alın. $y$, $x$ için işe yarıyorsa $y \cdot S(x)$, $S(x)$ için işe yarar: $x$'e eşit ya da ondan küçük her $z$, $y$'yi böler ve $S(x)$, $y \cdot S(x)$'i böler.
2. $x$ standart olmayan bir eleman ve $y$ bir tanık olsun. $n \geq 1$ olan her standart $\bar{n}$, $x$'ten büyük değildir, bu yüzden $y$'yi böler. @prop:pa-divisible-element içindeki gibi $y$ standart değildir.
3. $n \geq 2$ olan $\bar{n}$, $k d + \bar{1}$'i bölseydi, $k d$'yi de böldüğü için $\bar{1}$'i bölerdi.
:::

::: solution exr:pa-order-only
1. @exr:dfn-ehrenfeucht gereğince $\mathbb{N} + \mathbb{Z} \equiv (\mathbb{N}, <)$, yani $\operatorname{Th}(\mathbb{N}, <)$'nin bir modelidir. Standart olmayan elemanları, $\mathbb{Z}$ kopyasının elemanlarıdır ve bunlar tek bir blok oluşturur.
2. “En küçük blok yok”, “en büyük blok yok” ve “yoğunluk” adımları $c = d + d$ ya da $d + d + 1$ olan $d$'yi, $c + c$ elemanını ve $a + f$'yi kullanır. Hepsi toplamayı kullanır. $\mathbb{N} + \mathbb{Z}$ içinde tek blok hem en küçük hem en büyüktür, bu yüzden ilk ikisi sağlanmaz.
3. Evet. Kopyalayan, $\mathbb{N} + \mathbb{Z}$ ve $\mathbb{N} + \mathbb{Z} + \mathbb{Z}$ üzerinde $n$ turluk oyunu, $\mathbb{N}$ ve $\mathbb{N} + \mathbb{Z}$ için olan stratejiyle kazanır. Farklı bloklardaki iki nokta $2^n$'den büyük bir uzaklıktadır ve bu yüzden aynı blokta birbirinden uzak iki nokta gibi görünür.
:::

::: solution exr:pa-paris-harrington
$n$, $k$ ve $m$ için her $N$'nin kötü bir $C_N$ boyaması olduğunu varsayın: $|H| \geq m$ ve $|H| \geq \min H$ olan hiçbir $H \subseteq \{1, \dots, N\}$ kümesinin $n$ elemanlı alt kümeleri tek renkte değildir. $\{1, \dots, N\}$ kümesinin alt kümelerinin boyamaları, kısıtlama altında sonlu dallanan bir ağaç oluşturur ve König lemması, $\mathbb{N}$'nin $n$ elemanlı alt kümelerinin, her $\{1, \dots, N\}$ üzerindeki kısıtlaması kötü olan bir $C$ boyamasını verir. Sonsuz Ramsey teoremine göre $C$'nin tek renkli sonsuz bir $H$ kümesi vardır. $H$'nin ilk $\max(m, \min H)$ elemanını ve bunların en büyüğü olarak $N$'yi alın. Bu küme, $C$'nin $\{1, \dots, N\}$ üzerindeki kısıtlaması için iyidir ve bu bir çelişkidir. Zor yarı bağımsızlıktır; [@paris1977] bunu $\mathsf{PA}$'nın standart olmayan modelleriyle ispatlar.
:::

::: solution exr:pa-kirby-paris
İkili tabanda $4 = 2^2$, $\omega^{\omega}$ ordinalini verir. Sonra $26 = 2 \cdot 3^2 + 2 \cdot 3 + 2$, $\omega^2 \cdot 2 + \omega \cdot 2 + 2$'yi, $41$, $\omega^2 \cdot 2 + \omega \cdot 2 + 1$'i, $60 = 2 \cdot 5^2 + 2 \cdot 5$, $\omega^2 \cdot 2 + \omega \cdot 2$'yi ve $83 = 2 \cdot 6^2 + 6 + 5$, $\omega^2 \cdot 2 + \omega + 5$'i verir. Ordinaller azalır. [@kirby1982] bağımsızlığı $\mathsf{PA}$'nın standart olmayan modelleriyle ispatlar. Bunun arkasındaki nedenlerden biri şudur: $m$'yi $m$'den başlayan adımların sayısına gönderen fonksiyon, $\mathsf{PA}$'nın her yerde tanımlı olduğunu ispatladığı her fonksiyondan daha hızlı büyür.
:::

::: solution exr:pa-tennenbaum
$p_n$, $n$-inci asal olsun. Her $N$ için şu cümle $\mathfrak{N}$ içinde doğrudur ve $\Sigma_1$'dir: $n \in A$, $n < N$ için $p_n \mid c$ ve $n \in B$, $n < N$ için $p_n \nmid c$ olan bir $c$ vardır. $A$ ve $B$'yi bir sınıra kadar listeleyen bir formülle yazılınca taşma, bütün standart $n$ için işe yarayan bir $c$ verir. $C$, $p_n \mid c$ olan $n$'lerin kümesi olsun. O zaman $A \subseteq C$ ve $C \cap B = \emptyset$. $+^{\mathfrak{M}}$ hesaplanabilir olsaydı, $r < p_n$ olmak üzere $c = q \cdot p_n + r$, $q$ ve $r$ üzerinde arama yapılarak bulunabilirdi ve $q \cdot p_n$, $q$'nun $p_n$ kopyasının toplamı olarak hesaplanırdı. Yani $C$ karar verilebilir olurdu ve bu $A$ ile $B$'nin seçimiyle çelişirdi. [@kaye1991], $A$ ve $B$'yi listeleyen formül de dâhil ayrıntıları verir.
:::
