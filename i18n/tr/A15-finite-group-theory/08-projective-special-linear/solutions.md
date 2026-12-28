---
title: "Çözümler"
source: content/A15-finite-group-theory/08-projective-special-linear/solutions.md
source_hash: "c92c20d6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pslq-opening
1. $(25 - 1)(25 - 5)/4 = 120$ matris vardır. $M$ ile $-M$ aynı dönüşümü verdiğinden 60 dönüşüm vardır.
2. Altısı, yani 1'den farklı bütün kuvvetleri. Her Sylow 7-alt grubu, mertebesi 7 olan altı eleman içerir ve farklı iki Sylow 7-alt grubunun böyle bir ortak elemanı yoktur. Demek ki $48/6 = 8$ Sylow 7-alt grubu vardır.
3. $f$'nin çekirdeğindeki, sıfırdan farklı üç vektörü.
:::

::: answer chk:pslq-orders
1. $q = 2, 3, 5, 8, 9$ için. Skaler matrislerin sayısı $\gcd(3, q - 1)$'dir ve bu, $q = 4$ ve $q = 7$ için 3'tür.
2. 7 modülünde sıfırdan farklı kareler 1, 2, 4'tür. $x \mapsto 3x$ dönüşümünün determinantı 3'tür, dolayısıyla $\mathrm{PSL}_2(7)$'de değildir. $x \mapsto -1/x$ dönüşümünün, satırları $(0, -1)$ ve $(1, 0)$, determinantı 1 olan bir matrisi vardır, dolayısıyla oradadır.
3. $64 = 2^6$ olduğundan 6 otomorfizması vardır. $\varphi^2$ dönüşümü $x \mapsto x^4$'tür. $x^4 - x$'in kökleri, bir $\mathbb{F}_4$ alt cisminin dört elemanıdır. Bunlar $\mathbb{F}_{64}$'tedir, çünkü mertebesi 63 olan devirli bir grupta $x^3 = 1$'in üç çözümü vardır.
:::

::: answer chk:pslq-transvections
1. Evet. Karakteristik polinom $x^2 - 2x + 1 = (x - 1)^2$'dir. Demek ki $N = M - 1 \ne 0$, $N^2 = 0$ eşitliğini sağlar. Görüntüsü, çekirdeğinin içindeki bir $\langle a \rangle$ doğrusudur, dolayısıyla $f(a) = 0$ olmak üzere $Nv = f(v)a$'dır.
2. Örneğin $u_{21}(4)\,u_{12}(3)\,u_{21}(2)\,u_{12}(1)$. İlk iki matrisin çarpımının satırları $(1, 3)$, $(4, 3)$'tür. Son ikisinin çarpımının satırları $(1, 1)$, $(2, 3)$'tür. Birlikte $(7, 10)$ ve $(10, 13)$ satırlarını verirler; bunlar 5 modülünde $(2, 0)$ ve $(0, 3)$'tür.
3. $s^2 \ne 1$ olan bir $s$ yoktur, çünkü $\mathbb{F}_3$'te $1^2 = 2^2 = 1$'dir.
:::

::: answer chk:pslq-iwasawa
1. Sabitleyen $S_3$'tür ve bunun 1'den farklı tek değişmeli normal alt grubu $A_3$'tür. $A_3$'ün eşlenikleri yalnızca $A_4$'ü üretir, dolayısıyla 2. koşul sağlanmaz. 3. koşul da sağlanmaz, çünkü $S_4$'ün komütatörleri çift permütasyonlardır.
2. $f(a) = 0$ olan $f$ doğrusal formları 2 boyutlu bir uzay oluşturur. Demek ki $|A_x| = 3^2 = 9$'dur.
3. @thm:pslq-simple gereğince bir normal alt grup, grubun tamamı ya da skalerlerden oluşan bir gruptur. $\mathrm{SL}_2(5)$'te skalerler $1$ ve $-1$'dir. Demek ki mertebeleri 1, 2 ve 120 olan üç normal alt grup vardır. $\mathrm{SL}_3(4)$'te skalerler, mertebesi 3 olan bir grup oluşturur. Demek ki yine üç normal alt grup vardır ve mertebeleri 1, 3 ve 60 480'dir.
:::

::: answer chk:pslq-flags
1. $1 \cdot 4 \cdot 13 = 52$ bayrak vardır. $B$'de bir tane Sylow 3-alt grubu vardır, çünkü $U$, $B$'de normaldir.
2. 1. sütunda 0'dan farklı en alttaki eleman 2. satırdadır, dolayısıyla $w(1) = 2$'dir. 1. sütunu 2. sütuna eklemek $(1, 0, 0)$ sütununu verir, dolayısıyla $w(2) = 1$ ve $w(3) = 3$'tür. Bu, 16 elemanlı bir hücredir.
3. Yalnızca $w = 1$ için. Bir alt grup, $B$'de olan birim matrisi içerir ve hücreler ayrıktır.
:::

::: answer chk:pslq-isomorphisms
1. Sabitleyenin mertebesi $360/6 = 60$'tır. $A_6$'da bu, öteki beş harfin çift permütasyonlarının grubudur, dolayısıyla $A_5$'e izomorftur.
2. Adım 1'de normal bir Sylow 7-alt grubunu, etkinin 1'den farklı bir çekirdeğini ve indeksi 2 olan bir $G \cap A_8$ alt grubunu dışlar. Adım 3'te indeksi 3 olan bir normal alt grubu dışlar.
3. Bir $g$ transveksiyonu için $g - 1$ dönüşümünün rankı 1'dir. Burada rank 2'dir.
:::

::: answer chk:pslq-subgroups
1. Burada $q = 9$ ve $d = 2$'dir, dolayısıyla $5 = (q + 1)/d$'dir. Bu gruplar üçüncü türdendir ve bunlardan $9 \cdot 8/2 = 36$ tane vardır.
2. Evet. $\mathrm{PSL}_2(2) \cong S_3$, indeksi 2 olan $A_3$'ü ve $\mathrm{PSL}_2(3) \cong A_4$, indeksi 3 olan $V_4$'ü içerir.
3. İndeks, $H$'nin $N = (p^2 - 1)/2$ mertebesini verir. Bu, sabitleyenler için sınır olan $(p + 1)/2$'den büyüktür ve $p$'ye bölünmez.
:::

::: answer chk:pslq-automorphisms
1. $q = 8$ için $d = 1$ ve $f = 3$'tür, dolayısıyla mertebe $3 \cdot 504 = 1512$'dir. Ancak ve ancak $d = f = 1$ ise her otomorfizma içtir. Bu yalnızca $q = 2$ için olur.
2. $a$ bir sütun ve $f$ bir satır olsun. O zaman $g = 1 + af$ ve $(g^T)^{-1} = 1 - f^Ta^T$'dir. Demek ki merkez $\langle f^T \rangle$'dir ve eksen, $a^Tv = 0$ olan $v$ vektörlerinden oluşur. Nokta ile hiperdüzlem rollerini değiştirmiştir.
3. Toplamları korumaz. Örneğin $\tau(1 + 1) = 32 = 4$'tür, ama $\tau(1) + \tau(1) = 2$'dir. Demek ki $\tau$, ötelemelerin grubunu normallemez.
:::

::: answer chk:pslq-computing
1. $(3^4 - 1)/2 = 40$ nokta ve sıfırdan farklı $80$ vektör vardır. Oran, $\mathrm{SL}_4(3)$'teki skaler matrislerin sayısıdır ve bu $\gcd(4, 2) = 2$'dir.
2. Sıfırdan farklı son koordinata bölün. Bu, $(1, 2, 0) \cdot 3 = (3, 1, 0)$ verir ve $(3, 1, 0)$ olduğu gibi kalır. Demek ki iki vektör aynı noktaya aittir.
3. $(1 - 0.907)^2 \approx 0.0086$.
:::

## Alıştırmalar

::: solution exr:pslq-psl33
$\gcd(3, 2) = 1$ olduğundan @thm:pslq-orders gereğince mertebe $3^3(3^2 - 1)(3^3 - 1) = 27 \cdot 8 \cdot 26 = 5616$'dır. Alterne gruplar için $7!/2 = 2520$ ve $8!/2 = 20\,160$'tır, dolayısıyla 5616 bunların mertebelerinden biri değildir. $\mathrm{PSL}_2(q)$ için $q$ tek sayı iken mertebeler $q(q^2 - 1)/2$'dir. Bu, $q$ ile büyür ve $q = 19$ için $3420$, $q = 23$ için $6072$'dir. 19 ile 23 arasında tek sayı olan bir asal kuvveti yoktur. $q$ çift sayı iken mertebe, $q = 16$ için $4080$ ve $q = 32$ için $32\,736$'dır.
:::

::: solution exr:pslq-center-sl45
@lem:pslq-points gereğince merkez, $\lambda^4 = 1$ olan $\lambda 1$ matrislerinden oluşur. $\mathbb{F}_5$'te sıfırdan farklı dört elemanın hepsi bunu sağlar. Demek ki merkez $\{\lambda 1 : \lambda = 1, 2, 3, 4\}$'tür ve $2 \cdot 1$'in ürettiği, mertebesi 4 olan devirli bir gruptur. Böylece $|\mathrm{SL}_4(5)| = 4\,|\mathrm{PSL}_4(5)|$'tir.
:::

::: solution exr:pslq-transvection-inverse
1. @eq:pslq-rules gereğince $t_{a,f}\,t_{a,-f} = t_{a,0} = 1$'dir. Aynı biçimde $t_{a,f}^k = t_{a,kf}$'dir. Bu, ancak ve ancak $kf = 0$ ise, yani ancak ve ancak $p$, $k$'yi bölüyorsa 1'dir.
2. Bütün $v$'ler için $f(v)a = g(v)b$ olduğunu varsayalım. $f \ne 0$ olduğundan $f(v) \ne 0$ olan bir $v$ vardır ve o zaman $a$, $b$'nin bir katıdır. Demek ki $c \ne 0$ ile $b = ca$'dır ve bütün $v$'ler için $f(v) = cg(v)$'dir. Böylece koşul, bir $c \in \mathbb{F}_q^\times$ için $b = ca$ ve $g = c^{-1}f$ olmasıdır. Tersine, bu ikililer aynı dönüşümü verir.
:::

::: solution exr:pslq-lines
1 boyutlu $(q^3 - 1)/(q - 1) = q^2 + q + 1$ tane $L$ alt uzayı vardır. Bunların her birinin $q^3/q = q^2$ farklı $v + L$ yan kümesi vardır. Demek ki 0'dan geçen $q^2 + q + 1$ doğru ve toplam $q^2(q^2 + q + 1)$ doğru vardır. $q = 2$ için bu, 7 ve 28 verir. $q = 3$ için 13 ve 117 verir.
:::

::: solution exr:pslq-sl23
1. $M^2 = 1$ ise $(M - 1)(M + 1) = 0$'dır. $\mathbb{F}_3$'te $1 \ne -1$ olduğundan uzay, $1$ ve $-1$ özuzaylarının direkt toplamıdır. Determinant 1'dir, dolayısıyla iki boyut birden 1 olamaz. Demek ki $M = 1$ ya da $M = -1$'dir.
2. $Q$ ters görüntüsünün mertebesi 8'dir ve $-1$'i içerir. $M \in Q$ ve $M \ne 1, -1$ olsun. Görüntüsünün mertebesi 2'dir, dolayısıyla $M^2 = 1$ ya da $M^2 = -1$'dir ve madde 1 gereğince $M^2 = -1$'dir. Şu matrislerin
$$
I = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}, \qquad J = \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}
$$
determinantı 1'dir ve $I^2 = J^2 = -1$'dir. Demek ki görüntüleri $A_4$'te mertebesi 2 olan iki farklı elemandır ve mertebesi 4 olan normal alt gruptadır. Böylece $I, J \in Q$'dur. $IJ = \begin{pmatrix} -1 & 1 \\ 1 & 1 \end{pmatrix}$ ve $JI = -IJ$ olduğunu hesaplarız. Bunlar $Q_8$'in bağıntılarıdır ve $Q = \{1, -1, I, -I, J, -J, IJ, -IJ\}$'dir.
3. $G/Q$ grubunun mertebesi 3'tür, dolayısıyla değişmelidir ve $G' \le Q$'dur. $I$ ile $J$'nin komütatörü $-1$'dir, dolayısıyla $-1 \in G'$'dür. $G'$'nün $A_4$'teki görüntüsü $A_4$'ün komütatör alt grubudur ve bunun mertebesi 4'tür. Demek ki $|G'| = 8$ ve $G' = Q$'dur.
:::

::: solution exr:pslq-transvection-classes
$n = 2$ için bir transveksiyonun ekseni merkezini içerir ve ikisinin de boyutu 1'dir. Demek ki eşittirler. @eq:pslq-rules gereğince, merkezi $\langle a \rangle$ olan transveksiyonlar ve 1 bir grup oluşturur. Elemanlarını $f(a) = 0$ olan $f$ doğrusal formları verir, dolayısıyla mertebesi $q$'dur. $q + 1$ merkez vardır, dolayısıyla $(q + 1)(q - 1) = q^2 - 1$ transveksiyon vardır.

$\mathrm{SL}_2(q)$ grubu noktalar üzerinde geçişlidir, dolayısıyla her transveksiyon, $c \ne 0$ olan bir $u_{12}(c)$'ye eşleniktir. $hu_{12}(c)h^{-1} = u_{12}(c')$ olduğunu varsayalım. O zaman $h$, $\langle e_1 \rangle$ merkezini sabit bırakır, dolayısıyla $h$, köşegen elemanları $s, s^{-1}$ olan bir üst üçgensel matristir. @eq:pslq-commutator-two içindeki gibi $c' = s^2c$ elde ederiz. Tersine, $h(s)$ ile eşleme $u_{12}(c)$'yi $u_{12}(s^2c)$'ye gönderir. Demek ki $u_{12}(c)$ ve $u_{12}(c')$ ancak ve ancak $c'/c$ bir kare ise eşleniktir.

$q$ çift sayı ise her eleman bir karedir ve tek bir sınıf vardır. $q$ tek sayı ise iki sınıf vardır. Bunların her biri, $q + 1$ merkezin her biri için $(q - 1)/2$ eleman içerir.
:::

::: solution exr:pslq-two-transitive
1. $\langle a \rangle \ne \langle b \rangle$ olsun. $a, b$'yi bir tabana genişletin. Sütunları bunlar olan matris $\langle e_1 \rangle, \langle e_2 \rangle$'yi $\langle a \rangle, \langle b \rangle$'ye gönderir. Şimdi $n = 2$ olsun ve $\langle c \rangle$ üçüncü bir nokta olsun. O zaman $\alpha, \beta \ne 0$ ile $c = \alpha a + \beta b$'dir. Sütunları $\alpha a$ ve $\beta b$ olan matris $\langle e_1 \rangle, \langle e_2 \rangle, \langle e_1 + e_2 \rangle$'yi verilen üç noktaya gönderir.
2. Üç farklı noktanın gerdiği alt uzayın boyutu 2 ya da 3'tür ve grubun her elemanı bu boyutu korur. Boyut 3 ise noktaların $a, b, c$ vektörleri bir tabana genişletilebilir. Demek ki bütün bu üçlüler tek bir yörüngededir. Boyut 2 ise yine $\alpha, \beta \ne 0$ ile $c = \alpha a + \beta b$'dir. $\alpha a, \beta b$'yi $\mathbb{F}_q^n$'nin bir tabanına genişletin. Sütunları bunlar olan matris $\langle e_1 \rangle, \langle e_2 \rangle, \langle e_1 + e_2 \rangle$ üçlüsünü verilen üçlüye gönderir. Demek ki bu üçlüler de tek bir yörünge oluşturur. Birinci tür $n \ge 3$ olduğu için vardır. Yörüngeleri ayıran, noktaların projektif uzayın bir doğrusu üzerinde olup olmadığıdır.
:::

::: solution exr:pslq-two-point
1. $G$, 2 kat geçişli olduğundan iki noktanın her sabitleyeni $G_{0,\infty}$'a eşleniktir. @eq:pslq-stabilizers gereğince bu, $s \in S$ olan $x \mapsto sx$ dönüşümlerinin grubudur. $S$'ye izomorftur. Kareler, devirli $\mathbb{F}_q^\times$ grubunun, çekirdeğinin $d$ elemanı olan $s \mapsto s^2$ dönüşümünün görüntüsünü oluşturur. Demek ki $S$, mertebesi $(q - 1)/d$ olan devirli bir gruptur.
2. Her üçlü, $x \in \mathbb{F}_q^\times$ olan bir $(\infty, 0, x)$ üçlüsüne taşınabilir. Böyle iki üçlü ancak ve ancak $G_{0,\infty}$'un bir elemanı birini ötekine gönderiyorsa aynı yörüngededir. Bu, $x$ sayılarının $S$'nin $\mathbb{F}_q^\times$'teki aynı yan kümesinde olması demektir. $d$ yan küme vardır. Demek ki $G$ ancak ve ancak $d = 1$ ise, yani $q$ çift sayı ise 3 kat geçişlidir.
:::

::: solution exr:pslq-sylow-count
1. $n$ üzerinde tümevarım kullanıyoruz. $n = 1$ için yalnızca boş bayrak vardır. $W_1$, $U$'nun sabit bıraktığı bir tam bayrağın birinci uzayı olsun. $U$ grubu, $W_1$'in sıfırdan farklı $q - 1$ vektörü üzerinde skalerlerle etki eder. Bu skalerler, mertebesi $q - 1$'i bölen bir grup oluşturur, ama $|U|$, $p$'nin bir kuvvetidir. Demek ki $U$ her $v \in W_1$ vektörünü sabit bırakır. $v$'nin, $j \ge 2$ olan bir $v_j \ne 0$ koordinatı varsa $u_{1j}(1)v = v + v_je_1 \ne v$ olur. Demek ki $W_1 = \langle e_1 \rangle = V_1$'dir. $V/V_1$ üzerinde $U$ grubu, boyutu $n - 1$ olan birim üst üçgensel matrislerin grubunun tamamı olarak etki eder. Demek ki tümevarımla öteki uzaylar $V_2, \dots, V_{n-1}$'dir.
2. $U$ grubu $B$'de normaldir, çünkü $B$'den $T$'ye giden ve yalnızca köşegeni tutan homomorfizmanın çekirdeğidir. Tersine, $gUg^{-1} = U$ olsun ve $F$ standart bayrak olsun. O zaman $gF$'yi $gUg^{-1} = U$ sabit bırakır. Madde 1 gereğince $gF = F$'dir, dolayısıyla $g \in B$'dir. Böylece Sylow $p$-alt gruplarının sayısı $|\mathrm{GL}_n(q) : B|$'dir. Bu, @eq:pslq-flag-count içindeki tam bayrak sayısıdır.
:::

::: solution exr:pslq-unipotent
1. $g - 1$ nilpotent ise $(g - 1)^4 = g^4 - 1 = 0$'dır, dolayısıyla $g$'nin mertebesi 4'ü böler. Tersine, $g^4 = 1$ ise $(g - 1)^4 = 0$'dır. Demek ki unipotent elemanlar, mertebesi 1, 2 ve 4 olan elemanlardır. @ex:pslq-gl3 gereğince bunlardan $1 + 21 + 42 = 64$ tane vardır.
2. Sylow 2-alt grupları $U = B$'nin eşlenikleridir. @exr:pslq-sylow-count gereğince 21 bayrağa karşılık gelirler ve $g$ ancak ve ancak bir bayrağı sabit bırakıyorsa o bayrağın grubundadır. $N = g - 1$ alın. Bir bayrak, bir nokta ile bir düzlemden oluşan bir $V_1 \subset W$ ikilisidir.

    *Mertebe 4.* Şimdi $N^2 \ne 0$'dır, dolayısıyla $N$'nin rankı 2, çekirdeğinin boyutu 1'dir. Sabit bir noktanın sıfırdan farklı vektörü $\ker N$'dedir, dolayısıyla tam olarak bir sabit nokta vardır. $W$ sabit bir düzlem ise $g$, sıfırdan farklı tek bir vektörü olan $\mathbb{F}_2^3/W$ uzayı üzerinde birim dönüşüm olarak etki eder. Demek ki $N$'nin görüntüsü $W$'nin içindedir ve ikisinin de boyutu 2 olduğundan eşittirler. Demek ki $g$ en çok bir bayrağı sabit bırakır. Bir Sylow 2-alt grubunda olduğundan en az birini sabit bırakır.

    *Mertebe 2.* Şimdi $g(v) = v + f(v)a$'dır. Sabit noktalar $\ker f$'deki üç vektördür. Sabit düzlemler $a$'yı içeren düzlemlerdir ve bunlardan üç tane vardır. $\langle a \rangle$ noktası üç düzlemin hepsindedir. Başka bir $\langle b \rangle$ sabit noktası bunların birinde, $\langle a, b \rangle = \ker f$ düzlemindedir. Demek ki $3 + 1 + 1 = 5$ bayrak vardır.

    *İkililer.* 21 Sylow 2-alt grubunun her birinin 8 elemanı vardır; bu, $21 \cdot 8 = 168$ ikili verir. Öteki sayım $1 \cdot 21 + 21 \cdot 5 + 42 \cdot 1 = 168$'dir.
:::

::: solution exr:pslq-a5-iwasawa
$A_5$ grubu beş nokta üzerinde 2 kat geçişlidir, dolayısıyla @prop:prim-two-transitive gereğince ilkeldir ve etki sadıktır. Bir noktanın sabitleyeni, değişmeli $V_4$ normal alt grubuyla $A_4$'tür.

*Koşul 2.* $V_4$'ün eşlenikleri, iki ayrık transpozisyonun bütün çarpımlarını içerir. $(1\,2)(3\,4) \cdot (1\,2)(3\,5) = (3\,4)(3\,5)$'tir ve bu bir 3-devirdir. Aynı biçimde bütün 3-devirleri elde ederiz ve bunlar $A_5$'i üretir.

*Koşul 3.* $x = (1\,2\,3)$ ve $y = (1\,2)(3\,4)$ olsun. O zaman $xyx^{-1} = (2\,3)(1\,4) \ne y$'dir. Demek ki $[x, y] = xyx^{-1}y^{-1}$ komütatörü $V_4$'ün 1'den farklı bir elemanıdır. Komütatör alt grubu normaldir, dolayısıyla bu elemanın bütün eşleniklerini içerir. Bunlar iki ayrık transpozisyonun bütün çarpımlarıdır, çünkü bu çarpımlar $A_5$'te eşleniktir. Koşul 2 gereğince $A_5$'i üretirler.

@lem:pslq-iwasawa gereğince $A_5$ basittir.

$A_4$ için bir noktanın sabitleyeni, değişmeli olan $A_3$'tür ve eşlenikleri $A_4$'ü üretir. Ama $A_4$ mükemmel değildir, dolayısıyla koşul 3 sağlanmaz. $A_6$ için bir noktanın sabitleyeni $A_5$'tir. Bu grup basittir, dolayısıyla 1'den farklı değişmeli normal alt grubu yoktur. Lemma bu etkiye uygulanamaz. @thm:pslq-isomorphisms teoreminin ispatındaki, on nokta üzerindeki etkiye ise uygulanır.
:::

::: solution exr:pslq-involutions
*q çift sayı.* @thm:pslq-partition içindeki devirli grupların $q - 1$ ve $q + 1$ mertebeleri tek sayıdır. Demek ki mertebesi 2 olan elemanlar, $U_x$ gruplarının 1'den farklı elemanlarıdır. Böylece $(q + 1)(q - 1) = q^2 - 1$ involüsyon vardır. Bunlar transveksiyonların görüntüleridir ve transveksiyonlar @exr:pslq-transvection-classes gereğince eşleniktir.

*q tek sayı, bir sınıf.* $M \in \mathrm{SL}_2(q)$'nun görüntüsü bir involüsyon olsun. O zaman $M^2 = 1$ ya da $M^2 = -1$'dir. Birinci durumda, @exr:pslq-sl23 içindeki gibi, $M$, $1$ ya da $-1$ olurdu. Demek ki $M^2 = -1$'dir. $M$ skaler olmadığından $v, Mv$ bir taban olacak biçimde bir $v$ vektörü vardır. $\beta(v)$, sütunları $v, Mv$ olan matrisin determinantı olsun. $v' = av + bMv$ için $Mv' = aMv - bv$'dir, dolayısıyla
$$
\beta(v') = (a^2 + b^2)\beta(v) .
$$
$a^2 + b^2 = \beta(v)^{-1} = c$ olacak biçimde $a, b$ seçiyoruz. Bu olanaklıdır: $\{a^2\}$ ve $\{c - b^2\}$ kümelerinin her birinin $(q + 1)/2$ elemanı vardır ve bu toplam $q$'dan büyüktür. Demek ki kesişirler. O zaman $h = (v', Mv')$'nün determinantı 1'dir ve $h^{-1}Mh$, sütunları $e_2, -e_1$ olan matristir. Demek ki bütün bu $M$ matrisleri $\mathrm{SL}_2(q)$'da eşleniktir.

*q tek sayı, involüsyonların sayısı.* Mertebesi çift sayı olan devirli bir grubun, mertebesi 2 olan tam olarak bir elemanı vardır. $q \equiv 1 \pmod 4$ ise $(q - 1)/2$ çift, $(q + 1)/2$ tek sayıdır. Demek ki iki noktanın $q(q + 1)/2$ sabitleyeninin her biri için bir involüsyon vardır. $q \equiv 3 \pmod 4$ ise $(q + 1)/2$ çift, $(q - 1)/2$ tek sayıdır. Demek ki $q(q - 1)/2$ involüsyon vardır. $q = 7$ için bu 21'dir.
:::

::: solution exr:pslq-sylow-dihedral
$G = \mathrm{PSL}_2(q)$ ve $\varepsilon = \pm 1$, $q \equiv \varepsilon \pmod 4$ olsun. $m = (q - \varepsilon)/2$ alın; bu bir çift sayıdır. O zaman $|G| = q \cdot (q + \varepsilon)/2 \cdot 2m$'dir ve $q$ ile $(q + \varepsilon)/2$ çarpanları tek sayıdır. Demek ki $G$'de, mertebesi $2m$ olan bir $D$ dihedral alt grubu bulmak yeter. Çünkü o zaman $D$'nin bir Sylow 2-alt grubu $G$'nin de bir Sylow 2-alt grubudur. $r^m = s^2 = 1$ ve $srs^{-1} = r^{-1}$ olmak üzere $D = \langle r, s \rangle$ ise ve $2^k$, 2'nin $m$'yi bölen en büyük kuvveti ise $\langle r^{m/2^k}, s \rangle$, mertebesi $2 \cdot 2^k \ge 4$ olan bir dihedral gruptur. Bütün Sylow 2-alt grupları eşleniktir.

*Şu durum:* $\varepsilon = 1$. $G_{0,\infty}$ devirli grubunun mertebesi $m = (q - 1)/2$'dir ve bu grup, $a \in S$ olan $r(x) = ax$ dönüşümlerinden oluşur. $s(x) = -1/x$ olsun; bu, $G$'dedir ve mertebesi 2'dir. O zaman $srs^{-1}(x) = s(-a/x) = x/a$'dır. Demek ki $s$ ile eşleme $G_{0,\infty}$'un her elemanını tersine gönderir ve birlikte, mertebesi $2m$ olan bir dihedral grup üretirler.

*Şu durum:* $\varepsilon = -1$. $K$, @thm:pslq-partition teoreminin ispatındaki $q^2$ elemanlı cisimlerden biri olsun. Elemanları $\mathbb{F}_q^2$ üzerinde etki eder. Sıfırdan farklı bir $v$ vektörü seçin. $k \mapsto kv$ dönüşümü $\mathbb{F}_q$ üzerinde doğrusal ve birebirdir, dolayısıyla birebir örtendir. Demek ki uzayımız olarak $K$'nin kendisini alabiliriz ve $k \in K$ çarpmayla etki eder. $\sigma(x) = x^q$ olsun. Bu, $\mathbb{F}_q$ üzerinde $\sigma^2 = 1$ olan bir doğrusal dönüşümdür ve $\sigma k\sigma^{-1} = k^q$'dur. $\mathbb{F}_q$'nun elemanlarını sabit bırakır ve $\sigma \ne 1$'dir. Demek ki özdeğerleri $1$ ve $-1$'dir ve $\det \sigma = -1$'dir.

Aynı ispat gereğince $\det k = k^{q+1}$'dir. $K^\times$'ten $\mathbb{F}_q^\times$'e giden $k \mapsto k^{q+1}$ homomorfizmasının çekirdeğinin mertebesi $q + 1$'dir, dolayısıyla görüntüsünün mertebesi $q - 1$'dir. Bu homomorfizma örtendir. $k_0^{q+1} = -1$ olan bir $k_0 \in K$ seçin ve $s = k_0\sigma$ olsun. O zaman $\det s = (-1)(-1) = 1$'dir. $k^{q+1} = 1$ olan $k \in K$ için $sks^{-1} = k^q = k^{-1}$'dir, çünkü $K$'nin elemanları birbiriyle değişmelidir. Üstelik $s^2 = k_0\sigma k_0\sigma = k_0k_0^q = -1$'dir. Demek ki $G$'de $s$'nin görüntüsünün mertebesi 2'dir ve bununla eşleme, mertebesi $m = (q + 1)/2$ olan $C_K$ devirli grubunun her elemanını tersine gönderir. Bu görüntü $C_K$'de değildir, çünkü $\sigma \notin K$'dir. Birlikte, mertebesi $2m$ olan bir dihedral grup üretirler.
:::

::: solution exr:pslq-inverse-transpose
1. $g$'nin satırları, $ad - bc = 1$ olmak üzere $(a, b)$ ve $(c, d)$ olsun. O zaman $g^{-1}$'in satırları $(d, -b)$ ve $(-c, a)$'dır, dolayısıyla $(g^T)^{-1}$'in satırları $(d, -c)$ ve $(-b, a)$'dır. Öteki yandan $Jg$'nin satırları $(c, d)$ ve $(-a, -b)$'dir. $J^{-1}$ matrisinin satırları $(0, -1)$ ve $(1, 0)$'dır. Demek ki $JgJ^{-1}$'in satırları $(d, -c)$ ve $(-b, a)$'dır.
2. Böyle bir $\tau$ olduğunu varsayalım. $P$, $\langle e_1 \rangle$ noktasının $\mathrm{PSL}_n(q)$'daki sabitleyeni olsun. O zaman $\alpha(P) = \tau P\tau^{-1}$, $\tau\langle e_1 \rangle$ noktasını sabit bırakır. $\alpha(P)$'nin hiçbir noktayı sabit bırakmadığını gösteriyoruz. $P$'nin elemanları, determinantı 1 olan ve birinci sütunu $e_1$'in bir katı olan matrislerden gelir. Demek ki $\alpha(P)$'nin elemanları, determinantı 1 olan ve birinci satırı $(1, 0, \dots, 0)$'ın bir katı olan bütün matrislerden gelir.

    Bu matrislerin arasında, $j \ge 2$ için $u_{j1}(1)$ vardır. $v$, $v_1 \ne 0$ olan bir vektör ise $u_{j1}(1)v = v + v_1e_j$'nin birinci koordinatı $v$'ninkiyle aynıdır ve bu vektör $v$'den farklıdır. Demek ki $v$'nin bir katı değildir ve $\langle v \rangle$ sabit kalmaz. Bu matrislerin arasında, $2, \dots, n$ numaralı satırlarında ve sütunlarında $\mathrm{SL}_{n-1}(q)$'nun bir bloku olanlar da vardır. $n - 1 \ge 2$ olduğundan @lem:pslq-points gereğince bu grup $\langle e_2, \dots, e_n \rangle$'nin noktaları üzerinde geçişlidir ve bu noktalardan en az üç tane vardır. Demek ki $v_1 = 0$ olan hiçbir nokta da sabit kalmaz.

    İç, köşegen ve cisim otomorfizmaları noktaların permütasyonlarından gelir. Bunların bir çarpımı da bu biçimdedir, dolayısıyla $\alpha$ böyle bir çarpım değildir.
:::

::: solution exr:pslq-m10
$G = \mathrm{PSL}_2(9)$ olsun.

1. $K$, @thm:pslq-partition teoreminin ispatındaki gibi, $\mathbb{F}_9$ üzerindeki $2 \times 2$ matrislerin halkasının içinde 81 elemanlı bir cisim olsun. $K^\times$ grubu, mertebesi 80 olan devirli bir gruptur ve sıfırdan farklı 8 skaleri içerir. Demek ki $\mathrm{PGL}_2(9)$'daki görüntüsü, mertebesi 10 olan devirli bir gruptur.
2. $M_{10}$'un $G$'nin dışındaki bir elemanı $h = g\varphi$ biçimindedir; burada $g$, $\Delta$ determinantı bir kare olmayan bir $M$ matrisinden gelir. $\bar{M}$, elemanları $M$'nin elemanlarının üçüncü kuvvetleri olan matris olsun. O zaman $h^2$, $M\bar{M}$'den gelir. $h^2 = 1$ olduğunu varsayalım; o zaman $M\bar{M} = \lambda 1$'dir. Determinant $\Delta^4 = \lambda^2$'dir. $\Delta$, mertebesi 8 olan $\zeta$ üretecinin, üssü tek sayı olan bir kuvveti olduğundan $\Delta^4 = \zeta^4 = -1$'dir. Demek ki $\lambda^2 = -1$'dir. Öteki yandan $\bar{M} = \lambda M^{-1}$'dir, dolayısıyla $\bar{M}M = \lambda 1$ de olur. $M\bar{M} = \lambda 1$'de bütün elemanların üçüncü kuvvetini alırsak $\bar{M}M = \lambda^3 1$ elde ederiz. Demek ki $\lambda^3 = \lambda$ ve $\lambda^2 = 1$'dir; bu bir çelişkidir.
3. $S_6$ grubunda mertebesi 10 olan eleman yoktur, çünkü bunun için bir 5-devir ve bir 2-devir, dolayısıyla en az 7 harf gerekir. $h \in M_{10}$'un mertebesinin 10 olduğunu varsayalım. @thm:pslq-partition gereğince $G$'nin bir elemanının mertebesi 1, 2, 3, 4 ya da 5'tir, dolayısıyla $h \notin G$'dir. O zaman $h^5$, $G$'nin dışında mertebesi 2 olan bir elemandır; bu, madde 2 ile çelişir. Demek ki $\mathrm{PGL}_2(9)$ öteki iki grubun hiçbirine izomorf değildir. Son olarak, $M_{10}$'un mertebesi 2 olan bütün elemanları $G \ne M_{10}$ alt grubundadır. $S_6$ grubunu transpozisyonları, yani mertebesi 2 olan elemanlar üretir. Demek ki $S_6 \not\cong M_{10}$'dur.
:::

::: solution exr:pslq-subgroups-seven
$G = \mathrm{GL}_3(2)$ ve $H$ bir alt grup olsun.

*Durum 1: 7, $|H|$'yi böler.* $H$'nin yalnızca bir $P$ Sylow 7-alt grubu varsa $P \le H \le N_G(P)$'dir ve $N_G(P)$'nin mertebesi 21'dir. Demek ki $H = P$ ya da $H = N_G(P)$'dir. Değilse $H$'nin 8 Sylow 7-alt grubu vardır ve 8, $|H|$'yi böler. Demek ki $|H| = 56$ ya da $168$'dir. İndeksi 3 olan bir alt grup, $G$ basit grubundan $S_3$'e aşikâr olmayan bir homomorfizma verirdi ve böyle bir homomorfizma yoktur. Demek ki $H = G$'dir. $P$ grupları eşleniktir, normalleyenleri de öyledir. Her birinden 8 tane vardır.

*Durum 2: 7, $|H|$'yi bölmez.* O zaman $|H|$, 24'ü böler. $H$'nin sıfırdan farklı yedi vektör üzerindeki yörüngelerine bakıyoruz. Uzunlukları 24'ü böler ve 7 değildir. $H$'nin sıfırdan farklı hiçbir vektörü sabit bırakmadığını varsayalım. Uzunlukların toplamı 7'dir, dolayısıyla uzunluklardan en az biri tek sayıdır ve 3 olmak zorundadır. $\{a, b, c\}$ bu yörünge olsun. O zaman $H$, $a + b + c$'yi sabit bırakır, dolayısıyla $a + b + c = 0$'dır. Böylece $\{0, a, b, c\}$, $H$'nin sabit bıraktığı bir düzlemdir.

Demek ki $H$, bir düzlemin $G_W$ sabitleyeninin ya da bir vektörün $G_v$ sabitleyeninin içindedir. İkisinin de mertebesi $168/7 = 24$'tür. $G_W$ grubu, $W$'nin dışındaki dört vektörü permüte eder. Bunlar uzayı gerer, dolayısıyla etki sadıktır ve $G_W \cong S_4$'tür. $g \mapsto (g^T)^{-1}$ otomorfizması iki sabitleyen türünün yerlerini değiştirir, dolayısıyla $G_v \cong S_4$ de olur.

*Durum 2'deki sınıflar.* $S_4$'ün alt gruplarının tipleri $1$, $\mathbb{Z}/2$, $\mathbb{Z}/3$, $\mathbb{Z}/4$, $V_4$, $S_3$, $D_4$, $A_4$, $S_4$'tür. Bunları tek tek ele alıyoruz.

1. Bir tane aşikâr alt grup vardır. 21 involüsyon transveksiyondur ve @thm:pslq-perfect gereğince eşleniktir. Demek ki 21 tane $\mathbb{Z}/2$ grubundan oluşan bir sınıf vardır.
2. $\mathbb{Z}/3$ grupları Sylow 3-alt gruplarıdır. Eşleniktirler ve $56/2 = 28$ tanedirler. Demek ki bir normalleyenin mertebesi $168/28 = 6$'dır. Bir $S_3$ alt grubu, mertebesi 3 olan alt grubunun normalleyeninin içindedir, dolayısıyla bu normalleyene eşittir. $G_W \cong S_4$ grupları böyle alt gruplar içerir, dolayısıyla 28 normalleyenin hepsi $S_3$ grubudur. Böylece 28 tane $S_3$ grubundan oluşan bir sınıf vardır.
3. Mertebesi 4 olan bir $g$ elemanını, $N = g - 1$ olmak üzere bir $v, Nv, N^2v$ tabanı verir, bkz. @ex:pslq-gl3. Herhangi iki tabandan birini ötekine $G$'nin bir elemanı gönderir. Demek ki mertebesi 4 olan 42 eleman eşleniktir ve $42/2 = 21$ tane $\mathbb{Z}/4$ grubundan oluşan bir sınıf vardır.
4. $D_4$ grupları Sylow 2-alt gruplarıdır. 21 gruptan oluşan bir sınıf vardır.
5. Her $V_4$ grubu bir Sylow 2-alt grubunun içindedir, dolayısıyla eşleme farkıyla $U$'nun içindedir. $U \cong D_4$ grubunun iki $V_4$ alt grubu vardır. Biri 1 ile merkezi $V_1$ olan transveksiyonlardan, öteki 1 ile ekseni $V_2$ olan transveksiyonlardan oluşur. Birinci grup sıfırdan farklı yalnızca bir vektörü sabit bırakır, ikincisi $V_2$'nin sıfırdan farklı üç vektörünü sabit bırakır. Demek ki eşlenik değildirler. Birinci tür 7 vektöre, ikinci tür 7 düzleme karşılık gelir. Böylece her biri 7 gruptan oluşan iki sınıf vardır.
6. $H$ bir $A_4$ ya da $S_4$ alt grubu olsun ve $V_4 \le H$ onun mertebesi 4 olan normal alt grubu olsun. O zaman $H$, $V_4$'e karşılık gelen vektörü ya da düzlemi sabit bırakır. Demek ki $H$, bir $S_4$ grubu olan $G_v$ ya da $G_W$'nin içindedir. Bu grubun kendisi ya da onun tek $A_4$ alt grubudur. Demek ki $S_4$ gruplarının iki, $A_4$ gruplarının da iki sınıfı vardır ve her sınıfta 7 grup bulunur.

| tip | $1$ | $\mathbb{Z}/2$ | $\mathbb{Z}/3$ | $\mathbb{Z}/4$ | $V_4$ | $S_3$ | $\mathbb{Z}/7$ | $D_4$ | $A_4$ | mertebe 21 | $S_4$ | $G$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| sınıf sayısı | 1 | 1 | 1 | 1 | 2 | 1 | 1 | 1 | 2 | 1 | 2 | 1 |
| grup sayısı | 1 | 21 | 28 | 21 | 14 | 28 | 8 | 21 | 14 | 8 | 14 | 1 |

15 sınıf ve 179 alt grup vardır. Bu bölümün bir programı aynı sayıları bulur.
:::

::: solution exr:pslq-generating
1. $g' = kgk^{-1}$ ise $(g, h) \mapsto (g', khk^{-1})$, $g$ ile başlayan üreten ikililer ile $g'$ ile başlayanlar arasında birebir örten bir dönüşümdür. Bu yüzden her sınıftan bir $g$ alıyor, $h$'leri sayıyor ve sınıfın büyüklüğüyle çarpıyoruz. Aynı biçimde $g$'nin merkezleyeni $h$ elemanları üzerinde etki eder. Bu yüzden her yörüngesinden yalnızca bir $h$'yi test ediyor ve yörüngenin uzunluğuyla çarpıyoruz.

    | $p$ | 2 | 3 | 5 | 7 | 11 | 13 |
    | --- | --- | --- | --- | --- | --- | --- |
    | $m(p)$ | 18 | 96 | 2280 | 19 152 | 335 280 | 1 081 080 |
    | $\pi(p)$ | 0.5000 | 0.6667 | 0.6333 | 0.6786 | 0.7697 | 0.9066 |

    | $p$ | 17 | 19 | 23 | 29 | 31 |
    | --- | --- | --- | --- | --- | --- |
    | $m(p)$ | 5 542 272 | 10 738 800 | 34 986 864 | 141 897 000 | 212 337 600 |
    | $\pi(p)$ | 0.9248 | 0.9181 | 0.9489 | 0.9565 | 0.9590 |

2. $g$ ve $h$'yi sabit bırakan bir otomorfizma, bunların ürettiği grubun her elemanını sabit bırakır. Demek ki 1'den farklı bir otomorfizma her üreten ikiliyi yerinden oynatır ve $\operatorname{Aut}(G)$'nin üreten ikililer üzerindeki bütün yörüngelerinin $|\operatorname{Aut}(G)|$ elemanı vardır. $f = 1$ ile @thm:pslq-aut-two gereğince bu sayı her $p$ asalı için $p(p^2 - 1)$'dir. $p = 5, 7, 11, 13$ için oranlar $19, 57, 254, 495$'tir.
3. Madde 2 gereğince $A_5 \cong \mathrm{PSL}_2(5)$ için sınıf sayısı $2280/120 = 19$'dur.
:::

::: solution exr:pslq-lean-card
```lean
import Mathlib.LinearAlgebra.Matrix.SpecialLinearGroup
import Mathlib.Data.ZMod.Basic

open Matrix

theorem card_sl23 :
    Fintype.card (SpecialLinearGroup (Fin 2) (ZMod 3)) = 24 := by
  decide +kernel
```

Tip, $3^4 = 81$ matrisin tipinin bir alt tipidir; Lean bunları tek tek dolaşır ve determinantları hesaplar. `+kernel` ile bu hesabı doğrudan Lean'in çekirdeği yapar. Daha büyük cisimler için bütün matrislerin sayılması yavaşlar ve @thm:pslq-orders formülü daha iyi yoldur.
:::
