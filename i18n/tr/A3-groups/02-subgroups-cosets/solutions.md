---
title: Çözümler
source: content/A3-groups/02-subgroups-cosets/solutions.md
source_hash: "3b453f5b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cos-subgroups
1. Hayır. $s$ ve $rs$ elemanlarını içerir ama çarpımları olan $s \cdot rs = srs = r^{-1} = r^3$ elemanını içermez.
2. $\{0, 3, 6, 9\}$ bir alt gruptur: sonludur ve 12 modülünde toplamaya göre kapalıdır, bu yüzden @prop:cos-finite-subgroup uygulanır. $\{0, 3, 6\}$ alt grup değildir, çünkü $3 + 6 = 9$ eksiktir.
3. Evet. Üstteki elemanları $a$ ve $b$ olan matrislerin çarpımı, üstteki elemanı $a + b$ olan matristir; birim matriste $a = 0$'dır ve bu elemanı $a$ olan matrisin tersinde bu eleman $-a$'dır.
:::

::: answer chk:cos-cyclic
1. $\langle 6 \rangle = \{0, 6, 12, 3, 9\}$ ve $\langle 9 \rangle = \{0, 9, 3, 12, 6\}$. $\gcd(6, 15) = \gcd(9, 15) = 3$ olduğu için bunlar mertebesi 5 olan aynı alt gruptur.
2. $1$, $3$, $5$ ve $7$, yani 8 ile aralarında asal olan kalanlar (@cor:cos-generators).
3. Evet. 9 modülünde $2$'nin kuvvetleri $2, 4, 8, 7, 5, 1$'dir, bu yüzden $2$'nin mertebesi 6'dır ve $U(9)$'u üretir.
:::

::: answer chk:cos-cayley-graphs
1. $2$ için oklar $0 \to 2 \to 4 \to 0$ ve $1 \to 3 \to 5 \to 1$ olmak üzere iki üçgen oluşturur. $3$ için çizgiler $0$ ile $3$'ü, $2$ ile $5$'i ve $4$ ile $1$'i birleştirir. Çizge bir prizmadır ve bağlantılıdır, çünkü $\{2, 3\}$, $\mathbb{Z}/6$'yı üretir: $3 - 2 = 1$.
2. Yürüyüş $r$, $r^2$, $r^2 s$ köşelerinden geçer ve $r^2 s r = r^2 r^{-1} s = rs$ köşesinde biter.
3. $ij = k$, $ji = -k$ ve $(ij)^2 = k^2 = -1$.
:::

::: answer chk:cos-cosets
1. Yan kümeler $a = 0, 1, \dots, 5$ için $\{a, a + 6\}$ kümeleridir. Bunlardan 6 tane vardır, bu yüzden indeks 6'dır.
2. $r\langle s \rangle = \{r, rs\}$ ve $\langle s \rangle r = \{r, sr\} = \{r, r^3 s\}$. Bunlar farklıdır.
3. Hayır. $1$'i içeren yan küme $1 + \langle 3 \rangle = \{1, 4\}$'tür.
:::

::: answer chk:cos-lagrange
1. 8, 20'yi bölmediği için mertebesi 8 olan eleman yoktur. Lagrange teoremi mertebesi 10 olan bir alt gruba izin verir ve $\mathbb{Z}/20$'nin böyle bir alt grubu vardır: $\langle 2 \rangle$.
2. $\varphi(15) = 8$, yani $7^8 \equiv 1$ ve $7^{100} = (7^8)^{12} \cdot 7^4 \equiv 7^4$. $7^2 = 49 \equiv 4$ ve $4^2 = 16 \equiv 1$ olduğundan cevap $1$'dir.
3. Mertebe 35'i böler, yani 1, 5, 7 ya da 35'tir. Koşullar 1, 5 ve 7'yi dışarıda bırakır, bu yüzden $g$'nin mertebesi 35'tir ve grup devirlidir.
:::

::: answer chk:cos-converse
1. Birim eleman ile 4 numaralı köşeden ve karşısındaki yüzün merkezinden geçen eksen etrafında 120 ve 240 derecelik dönmeler. Dönmenin yönü farkıyla bunlar $e$, $(1\ 2\ 3)$ ve $(1\ 3\ 2)$ verir.
2. Evet: $\{e\}$, $\langle s \rangle$, $\langle r \rangle$ ve $D_4$'ün mertebeleri 1, 2, 4 ve 8'dir.
3. $6$, $5$ ve $30$ ve kule kuralının dediği gibi $30 = 6 \cdot 5$.
:::

::: answer chk:cos-lattice
1. $\mathbb{Z}/8$'in alt grupları $\{0\} < \langle 4 \rangle < \langle 2 \rangle < \mathbb{Z}/8$ zincirini oluşturur. $V_4$'ün kafesinde en altta $\{e\}$, ortada üç alt grup $\{e, a\}$, $\{e, b\}$, $\{e, c\}$ ve en üstte $V_4$ vardır.
2. $s \cdot r^2 s = s r^2 s = r^{-2} = r^2$, bu yüzden $\langle s \rangle$ ile $\langle r^2 s \rangle$'nin en küçük ortak üst sınırı $\{e, r^2, s, r^2 s\}$'dir. $s \cdot rs = r^3$ olduğundan $\langle s \rangle$ ile $\langle rs \rangle$'nin en küçük ortak üst sınırı $r^3$ ve $s$'yi içerir, yani $D_4$'ün tamamıdır.
3. $|H| = 3$, $|K| = 2$ ve $H \cap K = \{0\}$, bu yüzden $|H + K| = 6$. Gerçekten $H + K = \{0, 4, 8, 6, 10, 2\} = \langle 2 \rangle$.
:::

::: answer chk:cos-subspaces
1. Beş tane vardır: $\{0\}$, $(1, 0)$, $(0, 1)$ ve $(1, 1)$ ile gerilen üç doğru ve grubun tamamı. $\mathbb{Z}/p$ üzerindeki her alt grupta olduğu gibi hepsi alt uzaydır.
2. $3^2 = 9$ elemanı vardır ve $27/9 = 3$ yan küme vardır.
3. $\mathbb{Q}$, $(\mathbb{R}, +)$ grubunun bir alt grubudur. $\mathbb{R}$ üzerinde alt uzay değildir, çünkü $\sqrt 2 \cdot 1$ rasyonel değildir.
:::

## Alıştırmalar

::: solution exr:cos-subgroups-z8
@thm:cos-cyclic-subgroups gereğince her bölen için tek bir alt grup vardır. $\mathbb{Z}/8$ içinde: $\{0\}$, $\langle 4 \rangle = \{0, 4\}$, $\langle 2 \rangle = \{0, 2, 4, 6\}$ ve $\langle 1 \rangle$, dört elemanlı bir zincir. $\mathbb{Z}/10$ içinde: $\{0\}$, $\langle 5 \rangle = \{0, 5\}$, $\langle 2 \rangle = \{0, 2, 4, 6, 8\}$ ve $\langle 1 \rangle$. Kafesi bir elmastır: 1 ile 10 arasındaki 2 ve 5 bölenleri gibi, $\langle 5 \rangle$ ve $\langle 2 \rangle$ da $\{0\}$ ile $\mathbb{Z}/10$ arasında yan yana durur.
:::

::: solution exr:cos-cosets-4z
1. $4\mathbb{Z}$, $1 + 4\mathbb{Z}$, $2 + 4\mathbb{Z}$ ve $3 + 4\mathbb{Z}$, yani 4 modülündeki kalan sınıfları. İndeks 4'tür.
2. $\{0, 4, 8\}$, $\{1, 5, 9\}$, $\{2, 6, 10\}$ ve $\{3, 7, 11\}$. $\langle 4 \rangle$ gibi her birinin 3 elemanı vardır.
:::

::: solution exr:cos-orders-u12
$1$'in mertebesi 1'dir. $5^2 = 25$, $7^2 = 49$ ve $11^2 = 121$, 12 modülünde $1$ olduğu için diğer üçünün mertebesi 2'dir. Hiçbir elemanın mertebesi 4 değildir, bu yüzden $U(12)$ devirli değildir. Çarpımlar $5 \cdot 7 = 35 \equiv 11$, $5 \cdot 11 = 55 \equiv 7$ ve $7 \cdot 11 = 77 \equiv 5$'tir. Yani $5$, $7$, $11$'in herhangi ikisinin çarpımı üçüncüsüdür. Bu, $a = 5$, $b = 7$, $c = 11$ ile $V_4$'ün tablosudur (@def:grp-klein-four).
:::

::: solution exr:cos-which-subgroups
1. Evet, bu $\langle 4 \rangle$'tür.
2. Evet. Küme sonludur ve herhangi iki elemanının çarpımı kümenin içindedir: $(1\ 2)(3\ 4)$, $(1\ 2)$ ile $(3\ 4)$'ün çarpımıdır ve $(1\ 2)(3\ 4)$ ile $(1\ 2)$'nin çarpımı $(3\ 4)$ verir. Bu yüzden @prop:cos-finite-subgroup uygulanır.
3. Hayır. $(1\ 2)(1\ 3) = (1\ 3\ 2)$ kümenin içinde değildir.
4. Evet. Böyle iki matrisin çarpımı pozitif elemanlı bir köşegen matristir ve $\mathrm{diag}(a, b)$'nin tersi $\mathrm{diag}(1/a, 1/b)$'dir.
5. Hayır. $2 \cdot 2 = 4$'ün modülü 4'tür ve $1$ eksiktir.
:::

::: solution exr:cos-cyclic-order
1. $\langle 8 \rangle = \{0, 8, 4\}$'ün mertebesi $12/\gcd(12, 8) = 3$'tür.
2. $(1\ 2\ 3)(4\ 5)$'in mertebesi 3 ile 2'nin en küçük ortak katıdır, yani 6'dır.
3. 7 modülünde 3'ün kuvvetleri $3, 2, 6, 4, 5, 1$'dir, bu yüzden $\langle 3 \rangle = U(7)$'nin mertebesi 6'dır ve $U(7)$ devirlidir.
4. $r$'nin mertebesi 6'dır, bu yüzden @prop:grp-order-of-power gereğince $r^2$'nin mertebesi $6/\gcd(6, 2) = 3$'tür: $\langle r^2 \rangle = \{e, r^2, r^4\}$.
:::

::: solution exr:cos-subgroups-z24
24'ün bölenleri 1, 2, 3, 4, 6, 8, 12 ve 24'tür. Mertebesi $d$ olan alt grup $\langle 24/d \rangle$'dir:

| Mertebe | 1 | 2 | 3 | 4 | 6 | 8 | 12 | 24 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Üreteç | $0$ | $12$ | $8$ | $6$ | $4$ | $3$ | $2$ | $1$ |

24'ün $a$ ve $b$ bölenleri için ancak ve ancak $a \mid b$ ise $\langle b \rangle \subseteq \langle a \rangle$ olur. Yani $\langle 8 \rangle$; $\langle 1 \rangle$, $\langle 2 \rangle$, $\langle 4 \rangle$ ve $\langle 8 \rangle$ içinde yer alır. $\langle 4 \rangle$ içindeki alt gruplar $\langle 4 \rangle$, $\langle 8 \rangle$, $\langle 12 \rangle$ ve $\{0\}$'dır.
:::

::: solution exr:cos-union
$H \subseteq K$ ise $H \cup K = K$ bir alt gruptur ve $K \subseteq H$ olduğunda da aynı durum geçerlidir. İkisi de doğru olmasın ve $h \in H \setminus K$ ile $k \in K \setminus H$ alalım. $hk \in H$ ise $k = h^{-1}(hk) \in H$ olur, bu yanlıştır. $hk \in K$ ise $h = (hk)k^{-1} \in K$ olur, bu da yanlıştır. Demek ki $hk \notin H \cup K$ ve $H \cup K$ çarpıma göre kapalı değildir.
:::

::: solution exr:cos-cayley-z2-z4
1. $(0, 1)$ için oklar iki kare oluşturur: $(0, 0) \to (0, 1) \to (0, 2) \to (0, 3) \to (0, 0)$ ve ilk koordinatı 1 olan aynı kare. $(1, 0)$ için çizgiler $(0, b)$ ile $(1, b)$'yi birleştirir. Çizge, bir küp gibi çizilen kare bir prizmadır.
2. $(0, 0)$'ın mertebesi 1'dir. $(1, 0)$, $(0, 2)$ ve $(1, 2)$'nin mertebesi 2'dir. $b$ bileşeni tek sayı olan dört $(a, b)$ elemanının mertebesi 4'tür. Hiçbir elemanın mertebesi 8 değildir, bu yüzden $G$ devirli değildir. $G$ değişmelidir, $D_4$ değildir, dolayısıyla $G \not\cong D_4$. Mertebesi 2 olan eleman sayıları da farklıdır: burada 3, $D_4$'te 5.
:::

::: solution exr:cos-product-formula-s3
1. $H \cap K = \{e\}$, bu yüzden $|HK| = 2 \cdot 3/1 = 6$ ve $HK = S_3$. Çarpımlar $e$, $(1\ 2\ 3)$, $(1\ 3\ 2)$, $(1\ 2)$, $(1\ 2)(1\ 2\ 3) = (2\ 3)$ ve $(1\ 2)(1\ 3\ 2) = (1\ 3)$'tür.
2. $srs = r^{-1}$ olduğu için $HK = \{e, rs, s, s \cdot rs\} = \{e, s, rs, r^3\}$. $KH = \{e, s, rs, rs \cdot s\} = \{e, s, rs, r\}$. Bunlar farklıdır. İkisi de alt grup değildir: $r^3 \cdot r^3 = r^2$ elemanı $HK$ içinde değildir ve $r \cdot r = r^2$, $KH$ içinde değildir. Çarpım formülünün dediği gibi ikisinin de $2 \cdot 2/1 = 4$ elemanı vardır.
:::

::: solution exr:cos-cosets-d4-right
$Hg = \{g, sg\}$. $sr^k = r^{-k} s$ ile sağ yan kümeler $H = \{e, s\}$, $Hr = \{r, r^3 s\}$, $Hr^2 = \{r^2, r^2 s\}$ ve $Hr^3 = \{r^3, rs\}$'dir. Sol yan kümeler $\{e, s\}$, $\{r, rs\}$, $\{r^2, r^2 s\}$ ve $\{r^3, r^3 s\}$'dir. Yani $H$ ve $Hr^2 = r^2 H$ hem sol hem sağ yan kümedir, diğer iki sağ yan küme ise sol yan küme değildir.
:::

::: solution exr:cos-subgroups-s4
Paketin test dosyasındaki gibi üreteçlerden `cayley.Closure` ile tabloyu kurun ve `subgroups.All` çağırın. Alt grupların mertebeye göre sayıları şöyledir:

| Mertebe | 1 | 2 | 3 | 4 | 6 | 8 | 12 | 24 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Alt gruplar | 1 | 9 | 4 | 7 | 4 | 3 | 1 | 1 |

1. Toplam 30 tanedir. Mertebesi 2 olan 9 alt grubu 6 transpozisyon ve ayrık iki transpozisyonun 3 çarpımı üretir. Mertebesi 3 olan 4 alt grubu 3-devirler üretir, her alt grupta ikişer tane.
2. 24'ün her böleni ortaya çıkar. Mertebesi 6 olan 4 alt grup dört noktadan birini sabit tutar. Mertebesi 8 olan 3 alt grup $D_4$'ün kopyalarıdır, 1, 2, 3, 4'ü bir karenin köşelerine yerleştirmenin her yolu için bir tane. Mertebesi 12 olan alt grup $A_4$'tür.
3. Yedi alt grubun üçü devirlidir ve altı 4-devir tarafından üretilir, her alt grupta ikişer tane. Diğer dördü devirli değildir: sorudaki alt grup ve $\{e, (1\ 2), (3\ 4), (1\ 2)(3\ 4)\}$ biçimindeki üç alt grup.
:::

::: solution exr:cos-finite-order-test
1. $h \in H$ elemanının mertebesi $n$ olsun. O zaman $e = h^n \in H$ ve $h^0 = e$ olmak üzere $h^{-1} = h^{n-1} \in H$. Yani $H$, $e$'yi ve kendi elemanlarının terslerini içerir ve @prop:cos-subgroup-test gereğince bir alt gruptur.
2. $H = \{1, 2, 3, \dots\}$ toplamaya göre kapalıdır ama alt grup değildir. Her elemanının mertebesi sonsuzdur.
:::

::: solution exr:cos-finitely-many-subgroups
Önce $g$'nin mertebesinin sonsuz olduğunu varsayalım. $k = 1, 2, 3, \dots$ için $\langle g^k \rangle$ alt grupları farklıdır. Gerçekten, $0 < k < m$ ve $g^k \in \langle g^m \rangle$ ise bir $j$ tam sayısı için $g^k = g^{mj}$ olur ve $m$, $k$'yi bölmediği için $k - mj \neq 0$ olur. Bu da $g$'nin mertebesinin sonlu olmasını gerektirir. Demek ki grubun sonsuz sayıda alt grubu vardır. Şimdi her elemanın mertebesinin sonlu olduğunu varsayalım. O zaman $G$, $\langle g \rangle$ sonlu kümelerinin birleşimidir. Bunlardan yalnızca sonlu sayıda varsa $G$ sonludur. Her iki durumda da sonlu sayıda alt grubu olan bir grup sonludur.
:::

::: solution exr:cos-a4-second-proof
1. $A_4$; $e$'yi, mertebesi 2 olan $(1\ 2)(3\ 4)$, $(1\ 3)(2\ 4)$, $(1\ 4)(2\ 3)$ elemanlarını ve mertebesi 3 olan sekiz 3-devri içerir. Hiçbir elemanın mertebesi 6 değildir.
2. @exr:grp-cayley-1854 gereğince $H \cong \mathbb{Z}/6$ ya da $H \cong S_3$. Birincisi mertebesi 6 olan bir eleman ister, bu yüzden $H \cong S_3$ olur ve bunun mertebesi 2 olan üç elemanı vardır.
3. $A_4$'te mertebesi 2 olan tek elemanlar iki transpozisyonun üç çarpımıdır, bu yüzden üçü de $H$ içindedir. $e$ ile birlikte mertebesi 4 olan bir $V$ alt grubu oluştururlar: herhangi ikisinin çarpımı üçüncüsüdür. O zaman $V \le H$ ve Lagrange teoremi $4 \mid 6$ verir, bu yanlıştır.
:::

::: solution exr:cos-even-order
Her $g$'yi $g^{-1}$ ile eşleyin. $g \ne g^{-1}$ olan $\{g, g^{-1}\}$ ikililerinin ikişer elemanı vardır, bu yüzden $g = g^{-1}$ olan elemanların sayısı $|G|$ ile aynı eşlik taşır, yani çifttir. Bu elemanlar $e$ ve mertebesi 2 olan elemanlardır. $e$ bunlardan biri olduğu için en az bir tane daha vardır ve onun mertebesi 2'dir.
:::

::: solution exr:cos-wilson
1. $x^2 \equiv 1 \pmod p$ ise $p \mid (x - 1)(x + 1)$. $p$ asal olduğu için $x - 1$'i ya da $x + 1$'i böler (@thm:euclid-lemma), yani $x \equiv 1$ ya da $x \equiv -1 \equiv p - 1$.
2. $(p - 1)!$, $U(p)$'nin bütün elemanlarının çarpımıdır. $1$ ve $p - 1$ dışındaki her eleman, kendisinden farklı olan tersiyle eşleşir ve her çiftin çarpımı $1$'dir. Bu yüzden $(p - 1)! \equiv 1 \cdot (p - 1) \equiv -1 \pmod p$. $p = 2$ için iki taraf da $1$'dir.
:::

::: solution exr:cos-q8-cosets
1. Alt gruplar $\{1\}$, $\{1, -1\}$, $\langle i \rangle$, $\langle j \rangle$, $\langle k \rangle$ ve $Q_8$'dir (@fig:cos-q8-lattice). $\{1\}$ ve $Q_8$ için iddia açıktır. $-1$ her elemanla değişmelidir, bu yüzden $g\{1, -1\} = \{g, -g\} = \{1, -1\}g$. Diğer üç alt grubun indeksi 2'dir. Böyle bir $H$ ve $g \in H$ için $gH = H = Hg$. $g \notin H$ için iki sol yan küme $H$ ve $gH$'dir, bu yüzden $gH$, $H$'nin tümleyenidir ve aynı şekilde $Hg$ de $H$'nin tümleyenidir.
2. $D_4$ içindeki $\langle s \rangle$ için $r\langle s \rangle = \{r, rs\}$ ama $\langle s \rangle r = \{r, r^3 s\}$.
:::

::: solution exr:cos-finite-field-cyclic
1. $g$'nin mertebesi $d$ olsun. $\langle g \rangle$'nin $d$ elemanı $x^d = 1$ denklemini sağlar. $x^d - 1$ polinomunun en çok $d$ kökü vardır, bu yüzden kökleri tam olarak $\langle g \rangle$'nin elemanlarıdır. Mertebesi $d$ olan her eleman bir köktür, dolayısıyla $\langle g \rangle$ içindedir. Mertebesi $d$ olan devirli bir grubun $\varphi(d)$ tane mertebesi $d$ olan elemanı vardır (@cor:cos-generators). Yani $\psi(d)$, $0$ ya da $\varphi(d)$'dir.
2. Lagrange teoremi gereğince her elemanın mertebesi $n$'yi bölen bir $d$'dir. Bu yüzden $n$'nin bölenleri $d$ üzerinden $\psi(d)$ toplamı $n$'dir. @prop:cos-phi-sum gereğince $\varphi(d)$ toplamı da $n$'dir. Her $d$ için $\psi(d) \le \varphi(d)$ olduğundan her $d$ için eşitlik vardır. Özellikle $\psi(n) = \varphi(n) \geq 1$, yani $G$'nin mertebesi $n$ olan bir elemanı vardır.
3. 11 modülünde 2'nin kuvvetleri $2, 4, 8, 5, 10, 9, 7, 3, 6, 1$, 13 modülünde ise $2, 4, 8, 3, 6, 12, 11, 9, 5, 10, 7, 1$'dir. Yani $2$ her iki grubu da üretir.
:::

::: solution exr:cos-lagrange-original
$f(x_{\sigma(1)}, \dots, x_{\sigma(n)})$ fonksiyonuna $\sigma f$ diyelim. $x_i$ yerine $x_{\sigma(i)}$, sonra $x_j$ yerine $x_{\tau(j)}$ koymak, $x_i$ yerine $x_{\tau(\sigma(i))}$ koymaktır, bu yüzden $\tau(\sigma f) = (\tau\sigma) f$.

1. $e f = f$. $\sigma f = f$ ve $\tau f = f$ ise $(\tau\sigma) f = \tau(\sigma f) = \tau f = f$ ve $\sigma^{-1} f = \sigma^{-1}(\sigma f) = e f = f$.
2. Ancak ve ancak $(\tau^{-1}\sigma) f = f$ ise, yani $\tau^{-1}\sigma \in H$ ya da başka bir deyişle $\sigma H = \tau H$ ise $\sigma f = \tau f$ olur. Demek ki farklı fonksiyonlar $H$'nin sol yan kümelerine karşılık gelir ve bunların sayısı $[S_n : H] = n!/|H|$'dir.
3. Fonksiyonlar $x_1 x_2 + x_3 x_4$, $x_1 x_3 + x_2 x_4$ ve $x_1 x_4 + x_2 x_3$'tür; $\{1, 2, 3, 4\}$ kümesini iki çifte ayırmanın her yolu için bir tane. $H$, $\{1, 2\}$, $\{3, 4\}$ ayrımını koruyan permütasyonları içerir: $e$, $(1\ 2)$, $(3\ 4)$, $(1\ 2)(3\ 4)$, $(1\ 3)(2\ 4)$, $(1\ 4)(2\ 3)$, $(1\ 3\ 2\ 4)$ ve $(1\ 4\ 2\ 3)$. O zaman $24/8 = 3$.
:::
