---
title: Çözümler
source: content/A3-groups/04-group-actions/solutions.md
source_hash: "bdfac493"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:act-actions
1. Genel olarak değil. $g \cdot (h \cdot x) = g^{-1}h^{-1}x = (hg)^{-1}x$ olur, oysa $(gh) \cdot x = (gh)^{-1} x = h^{-1}g^{-1}x$ olur. İkisi, bütün $g$ ve $h$ için yalnızca $G$ değişmeli olduğunda aynıdır.
2. $0 \cdot x = x$ ve $j \cdot (k \cdot x) = x + k + j = (j + k) \cdot x$. Her $x$'i yalnızca $k = 0$ sabit bırakır, bu yüzden çekirdek $\{0\}$'dır.
3. $r \mapsto (1\ 2\ 3\ 4)$ ve $s \mapsto (2\ 4)$.
4. Köşegenler $\{1, 3\}$ ve $\{2, 4\}$'tür. $r$ dönmesi bunları birbiriyle değiştirir. $r^2$, $s = (2\ 4)$ ve $r^2 s = (1\ 3)$ ise her birini yerinde tutar. Bu yüzden çekirdek $\{e, r^2, s, r^2 s\}$'dir ve mertebesi 4'tür.
:::

::: answer chk:act-orbits
1. $\{1, 3\}$, $\{2, 4, 5\}$ ve $\{6\}$.
2. İki köşegen yansımasının her biri karşılıklı iki köşeyi sabit tutar. Bu yüzden $G_1 = \{e, s\}$ ve $s = (2\ 4)$; $G_2 = \{e, r^2 s\}$ ve $r^2 s = (1\ 3)$. $r \cdot 1 = 2$ olduğundan 2. madde $G_2 = r G_1 r^{-1} = \{e, rsr^{-1}\}$ der ve gerçekten $rsr^{-1} = r^2 s$'dir.
3. Evet: $r$'nin kuvvetleri 1'i zaten her köşeye götürür. $\langle r^2 \rangle$ etkisi geçişli değildir. Yörüngeleri $\{1, 3\}$ ve $\{2, 4\}$'tür.
:::

::: answer chk:act-orbit-stabilizer
1. $12/4 = 3$.
2. Yörünge, 3 eksenin tamamıdır, çünkü öbür eksenler etrafındaki çeyrek dönüşler düşey ekseni her yatay eksene götürür. Sabitleyen; düşey eksen etrafındaki 4 dönüşü, yatay yüz eksenleri etrafındaki 2 yarım dönüşü ve yatay ayrıt eksenleri etrafındaki 2 yarım dönüşü içerir. Yani 8 elemanı vardır ve $24 = 3 \cdot 8$.
3. Hayır. Yörünge 6 noktalı olurdu ve 6, 8'i bölmez (@cor:act-orbit-divides).
:::

::: answer chk:act-cayley
1. 2 eklemek $0, 1, 2, 3$'ü $2, 3, 0, 1$'e götürür, yani bu $(1\ 3)(2\ 4)$'tür.
2. Çekirdek, $H$'nin eşleniklerinin kesişimidir. Bunlar $\langle (1\ 2) \rangle$, $\langle (1\ 3) \rangle$ ve $\langle (2\ 3) \rangle$'tür ve kesişimleri $\{e\}$'dir. Yani etki sadıktır ve $S_3$, üç yan kümesi üzerinde $S_3$'ün tamamı olarak etki eder.
3. 2 indeksi, 10'u bölen en küçük asal sayıdır, bu yüzden @cor:act-smallest-prime-index (ya da @prop:hom-index-two) uygulanır. İndeksi 5 olan bir alt grubun mertebesi 2'dir ve $D_5$ içinde $\{e, s\}$ alt grubu normal değildir, çünkü $rsr^{-1} = r^2 s \neq s$.
:::

::: answer chk:act-class-equation
1. $Z(Q_8) = \{1, -1\}$ ve öbür sınıflar $\{i, -i\}$, $\{j, -j\}$ ve $\{k, -k\}$'dır. Yani $8 = 2 + 2 + 2 + 2$.
2. $C_{D_4}(s) = \{e, r^2, s, r^2 s\}$ ve indeksi 2'dir. $s$'nin sınıfı $\{s, r^2 s\}$'dir.
3. Hayır. O zaman $G/Z(G)$'nin mertebesi 3 olurdu, yani devirli olurdu ve $G$ değişmeli olurdu (@exr:hom-center-cyclic-quotient). Ama o zaman $Z(G) = G$ olur ve mertebesi 27'dir.
4. Her sınıfın büyüklüğü, @prop:act-class-size gereğince grubun mertebesini böler ve 3, 10'u bölmez.
:::

::: answer chk:act-counting
1. $(16 + 2 + 4 + 2)/4 = 6$. Bu, ızgara için bulunan sayımla aynıdır, çünkü ızgaranın bir çeyrek dönüşü dört hücreyi tek bir 4-devir içinde hareket ettirir, tıpkı bir kolyenin dönüşü gibi.
2. $(81 + 3 + 9 + 3)/4 = 96/4 = 24$.
3. Birim eleman yüzler üzerinde 4 devire sahiptir. Bir köşe ile karşısındaki yüzden geçen eksen etrafındaki 8 üçte bir dönüş 2 devire sahiptir. Karşılıklı ayrıtların orta noktalarından geçen eksenler etrafındaki 3 yarım dönüş 2 devire sahiptir. Böylece sayım $(16 + 8 \cdot 4 + 3 \cdot 4)/12 = 60/12 = 5$ olur: boyamayı, 0'dan 4'e kadar kırmızı yüz sayısı belirler.
:::

::: answer chk:act-cauchy
1. Evet, Cauchy teoremine göre, çünkü 7, 35'i böler. Cauchy teoremi, asal olmayan 35 için soruyu karara bağlamaz. Bölüm 5, mertebesi 35 olan her grubun devirli olduğunu gösterir, yani cevap evettir.
2. 2 büyüklüğündeki bir yörünge, $a \neq a^{-1}$ olan bir $a$ elemanı için $\{(a, a^{-1}), (a^{-1}, a)\}$'dir; yani $a$, mertebesi 2'den büyük bir elemandır.
3. Tek sayıda, çünkü bu sayı 2 modülünde $-1$'e denktir. Devirli grup $\mathbb{Z}/10$'un mertebesi 2 olan 1 elemanı vardır, $D_5$'in ise 5 elemanı vardır.
:::

## Alıştırmalar

::: solution exr:act-orbits-examples
1. Yörüngeler $\{1, 2, 3\}$, $\{4, 5\}$ ve $\{6\}$'dır. Grubun mertebesi 6'dır ve $g^k$, 1'i ancak ve ancak $3 \mid k$ ise sabit tutar, bu yüzden sabitleyen $\{e, g^3\} = \{e, (4\ 5)\}$'dir. O zaman $6 = 3 \cdot 2$.
2. Yörüngeler orijin etrafındaki çemberler ve orijinin kendisidir. $(1, 0)$'ın sabitleyeni yalnızca birim elemandır.
3. Yörüngeler $\{0\}$ ve $\mathbb{R}^2 \setminus \{0\}$'dır. $(1, 0)$'ın sabitleyeni, $d \neq 0$ olan tersinir $\begin{pmatrix} 1 & b \\ 0 & d \end{pmatrix}$ matrislerinin kümesidir.
4. Tek bir yörünge vardır: dört kenarın hepsi. Üst kenarın sabitleyeni, birim eleman ve düşey eksene göre yansımadır ve $8 = 4 \cdot 2$.
:::

::: solution exr:act-classes-d4
$C_{D_4}(r) = \langle r \rangle$ ve indeksi 2'dir. $r$'nin sınıfı $\{r, r^3\}$'tür. $C_{D_4}(r^2) = D_4$ ve indeksi 1'dir, çünkü $r^2$ merkezdedir. $C_{D_4}(s) = \{e, r^2, s, r^2 s\}$ ve indeksi 2'dir. $s$'nin sınıfı $\{s, r^2 s\}$'dir.
:::

::: solution exr:act-tetrahedron
Köşeler üzerinde: yörünge 4 noktalıdır. Bir köşenin sabitleyeni, o köşeden ve karşı yüzün merkezinden geçen eksen etrafındaki 3 dönüştür, yani mertebe $4 \cdot 3 = 12$'dir. Yüzler üzerinde sayım aynıdır ve eksenler de aynıdır. Ayrıtlar üzerinde: yörünge 6 noktalıdır. Bir ayrıtın sabitleyeni, birim eleman ile o ayrıtın orta noktasından ve karşı ayrıtın orta noktasından geçen eksen etrafındaki yarım dönüştür. Yani mertebe $6 \cdot 2 = 12$'dir.
:::

::: solution exr:act-check-action
1. Bir etkidir: $eA = A$ ve $g(hA) = (gh)A$.
2. Bir etkidir, @pit:act-right-multiplication uyarısındaki gibi.
3. Bir etkidir: $0$ hiçbir şeyi oynatmaz ve önce $t$ kadar sonra $s$ kadar oynatmak $s + t$ kadar oynatmaktır.
4. Bir etkidir: $s \cdot (t \cdot (x, y)) = (x + ty + sy, y) = (s + t) \cdot (x, y)$. Her $t$ bir kayma olarak etki eder.
5. Bir etkidir, çünkü $a^2 b^2 x = (ab)^2 x$ ve $1^2 x = x$. Sadık değildir: $-1$ birim eleman gibi etki eder ve çekirdek $\{1, -1\}$'dir.
:::

::: solution exr:act-necklaces-count
$N(5, 3) = (3^5 + 4 \cdot 3)/5 = 255/5 = 51$; bu, $(k^p + (p - 1)k)/p$ asal formülüdür. $N(6, 3) = (3^6 + 3 + 3^2 + 3^3 + 3^2 + 3)/6 = 780/6 = 130$.
:::

::: solution exr:act-cube-faces
1. Birim eleman dışındaki bir dönme bir yüzü oynatır, bu yüzden altı farklı renkle yapılmış hiçbir boyamayı sabit tutmaz. Burnside $6!/24 = 720/24 = 30$ verir.
2. Birim eleman $\binom{6}{3} = 20$ boyamayı sabit tutar. Sabit bir boyama, toplam 3 yüz içeren devirlerin birleşimidir. Çeyrek dönüşlerin devir büyüklükleri $1, 1, 4$'tür: hiçbiri. Yüz eksenleri etrafındaki yarım dönüşlerde $1, 1, 2, 2$ vardır: her biri 4, toplam 12. Köşe eksenleri etrafındaki dönüşlerde $3, 3$ vardır: her biri 2, toplam 16. Ayrıt eksenleri etrafındaki yarım dönüşlerde $2, 2, 2$ vardır: hiçbiri. Böylece sayım $(20 + 12 + 16)/24 = 2$ olur: ya üç kırmızı yüz bir köşede buluşur ya da ikisi karşılıklıdır.
:::

::: solution exr:act-normalizers-s4
$N(\langle (1\ 2\ 3) \rangle)$, $\{1, 2, 3\}$'ün permütasyonlarının grubudur ve mertebesi 6'dır, yani $24/6 = 4$ eşlenik vardır. Bunlar 8 tane 3-devri ikişer ikişer taşır. $N(\langle (1\ 2\ 3\ 4) \rangle)$, $(1\ 2\ 3\ 4)$ ve $(1\ 3)$ ile üretilen $D_4$ kopyasıdır ve mertebesi 8'dir, yani 3 eşlenik vardır. Bunlar 6 tane 4-devri taşır. $C((1\ 2)) = \{e, (1\ 2), (3\ 4), (1\ 2)(3\ 4)\}$ ve mertebesi 4'tür, yani $\langle (1\ 2) \rangle$'nin $24/4 = 6$ eşleniği vardır, her transpozisyon için bir tane. Mertebesi 2 olan bir alt grup için normalleyen, üretecinin merkezleyenidir.
:::

::: solution exr:act-order-p-cubed
1. @prop:act-p-group-center gereğince $|Z(G)|$ sayısı $p$, $p^2$ ya da $p^3$'tür. $p^3$ olamaz, çünkü $G$ değişmeli değildir. $p^2$ olsaydı $G/Z(G)$'nin mertebesi $p$ olurdu, yani devirli olurdu ve @exr:hom-center-cyclic-quotient gereğince $G$ değişmeli olurdu.
2. $G/Z(G)$'nin mertebesi $p^2$'dir, bu yüzden @cor:act-order-p-squared gereğince değişmelidir ve @exr:hom-center-cyclic-quotient gereğince devirli değildir. Yani birim eleman dışındaki her elemanın mertebesi $p$'dir. $a \neq e$ ve $b \notin \langle a \rangle$ seçin. Mertebesi $p$ olan $\langle a \rangle$ ve $\langle b \rangle$ alt grupları yalnızca $e$'de kesişir, bu yüzden $(i, j) \mapsto a^i b^j$, aşikâr çekirdekli bir $\mathbb{Z}/p \times \mathbb{Z}/p \to G/Z(G)$ homomorfizmasıdır. İki tarafın da $p^2$ elemanı vardır, yani bu bir izomorfizmadır.
3. $Z(D_4) = \{e, r^2\}$ ve $D_4/Z(D_4)$'nin mertebesi en çok 2 olan dört elemanı vardır. $Z(Q_8) = \{1, -1\}$ ve $Q_8/\{1, -1\}$ Klein dörtlü grubudur (@chk:hom-quotients).
:::

::: solution exr:act-heisenberg
Matris için $M(a, b, c)$ yazın. Çarpmak $M(a, b, c) M(a', b', c') = M(a + a', b + b', c + c' + ab')$ verir.

1. $a$, $b$, $c$'nin her biri için $p$ seçenek vardır. $M(1, 0, 0) M(0, 1, 0) = M(1, 1, 1)$ ama $M(0, 1, 0) M(1, 0, 0) = M(1, 1, 0)$.
2. Çarpım formülü, $M(a, b, c)$ matrisinin $M(x, y, z)$ ile ancak ve ancak $ay = xb$ ise değişmeli olduğunu gösterir. Bu, ancak ve ancak $a = b = 0$ ise bütün $x, y$ için geçerlidir.
3. Bir hesap $M(x, y, z) M(a, b, c) M(x, y, z)^{-1} = M(a, b, c + xb - ya)$ verir. $(a, b) \neq (0, 0)$ ise $xb - ya$, $\mathbb{Z}/p$ içindeki her değeri alır, bu yüzden $M(a, b, c)$'nin sınıfı $M(a, b, c')$ biçimindeki $p$ matrisin kümesidir. Böyle $p^2 - 1$ sınıf vardır ve $p^3 = p + (p^2 - 1) p$.
4. $p = 2$ için: $8 = 2 + 2 + 2 + 2$. Bu, iki merkezî sınıf birlikte alınırsa $8 = 1 + 1 + 2 + 2 + 2$ olan $D_4$ ile aynıdır. Gerçekten de $p = 2$ için $H \cong D_4$'tür.
:::

::: solution exr:act-cube-axes-s3
1. Düşey eksen etrafındaki bir çeyrek dönüş iki yatay ekseni birbiriyle değiştirir ve düşey ekseni sabit bırakır, bu yüzden görüntüde bir transpozisyon vardır. Bir köşe ekseni etrafındaki üçte bir dönüş üç ekseni bir 3-devir içinde permüte eder. Bir transpozisyon ve bir 3-devir $S_3$'ü üretir.
2. Birinci izomorfizma teoremine göre çekirdeğin $24/6 = 4$ elemanı vardır. Birim eleman ve yüz eksenleri etrafındaki üç yarım dönüş her ekseni yerinde tutar, yani çekirdek bunlardır.
3. Dört köşegen üzerinde, yüz eksenleri etrafındaki üç yarım dönüş, @ex:act-cube-s4 örneğine göre iki ayrık transpozisyonun çarpımı olarak etki eder. Yani çekirdek $V$ normal alt grubudur ve @ex:hom-s4-mod-v örneğindeki gibi $S_4/V \cong S_3$'tür.
:::

::: solution exr:act-necklaces-compute
1. $n = 1, \dots, 12$ için sayımlar $2, 3, 4, 6, 8, 14, 20, 36, 60, 108, 188, 352$'dir ve @eq:act-necklaces ile uyumludur. $\mathbb{Z}/n$ grubunu $i \mapsto i + 1 \bmod n$ dönüşüyle üretin, `Elements` alın, her elemana $k = 2$ ile `Induced` uygulayın ve `CountOrbits` çağırın.
2. İkinci bir üreteç olarak $i \mapsto -i \bmod n$ yansımasını ekleyin. 13 bilezik vardır. Eşit aralıklı olmayan üç koyu boncuğa sahip $001011$ ve $001101$ dizgilerinin kolyeleri birbirinin ayna görüntüsüdür ve tek bir bilezik olur. Diğer her kolye kendi ayna görüntüsüdür.
:::

::: solution exr:act-smallest-prime-proof
1. $K \subseteq H$ olduğundan $[G : K] = [G : H][H : K] = p \, [H : K]$. $G/K$ grubu $S_p$'nin bir alt grubuna izomorftur, bu yüzden Lagrange teoremi gereğince $[G : K]$ sayısı $p!$'i böler.
2. $p$'ye bölün: $[H : K]$ sayısı $(p - 1)!$'i böler. Ayrıca $[H : K]$ sayısı $|H|$'i böler, o da $|G|$'yi böler.
3. $[H : K]$'yi bölen bir asal $(p - 1)!$'i böler, yani $p$'den küçüktür ve $|G|$'yi böler. Böyle bir asal yoktur, çünkü $p$, $|G|$'yi bölen en küçük asaldır. Yani $[H : K] = 1$ ve $H = K$'dir; bu da bir çekirdek olarak normaldir.
:::

::: solution exr:act-index-two-odd
1. $\lambda_t$, $x \mapsto tx$ permütasyonu olsun. Hiç sabit noktası yoktur, çünkü $tx = x$ ise $t = e$ olur, ve $\lambda_t^2 = \lambda_{t^2}$ birim permütasyondur. Yani $2m$ elemanı $m$ tane $\{x, tx\}$ çifti hâlinde değiş tokuş eder ve $m$ ayrık transpozisyonun çarpımıdır.
2. İşareti $(-1)^m = -1$'dir. Yani $\operatorname{sgn} \circ \lambda : G \to \{1, -1\}$ örten bir homomorfizmadır ve çekirdeği indeksi 2 olan normal bir alt gruptur.
3. $m > 1$ için çekirdeğin mertebesi $m$'dir ve $1 < m < 2m$ olduğundan bu, $\{e\}$ ve $G$ dışında bir normal alt gruptur. $D_5$ içinde bu, dönmeler grubudur.
:::

::: solution exr:act-cauchy-count
İspatta sabit demetler, $a^p = e$ olan $(a, \dots, a)$ biçimindedir. Sayıları $p$ modülünde 0'a denktir. Bunlardan biri $(e, \dots, e)$'dir, geri kalanlar mertebesi $p$ olan elemanlardır, bu yüzden onların sayısı $-1$'e denktir. Mertebesi $p$ olan her alt grup mertebesi $p$ olan $p - 1$ eleman içerir ve böyle iki alt grup yalnızca $e$'de kesişir. $s$ alt grupla $s(p - 1) \equiv -1$ olur, yani $-s \equiv -1$ ve $s \equiv 1 \pmod p$. $S_4$ içinde mertebesi 2 olan $6 + 3 = 9$ eleman 9 alt gruptadır ve $9 \equiv 1 \pmod 2$. Mertebesi 3 olan 8 eleman 4 alt gruptadır ve $8 \equiv -1$, $4 \equiv 1 \pmod 3$.
:::

::: solution exr:act-union-conjugates
$m = [G : H] \geq 2$ olsun. @prop:act-class-size gereğince $H$'nin $[G : N_G(H)]$ eşleniği vardır ve $H \subseteq N_G(H)$ olduğundan bu sayı en çok $m$'dir. Her eşleniğin $|H|$ elemanı vardır ve hepsi $e$'yi içerir. Yani birleşimin en çok $m(|H| - 1) + 1 = |G| - m + 1 < |G|$ elemanı vardır.
:::

::: solution exr:act-stabilizer-conjugate
1. $h \in G_x$ ise $(ghg^{-1}) \cdot (g \cdot x) = g \cdot (h \cdot x) = g \cdot x$, yani $g G_x g^{-1} \subseteq G_{g \cdot x}$. Öbür kapsamayı elde etmek için bunu $g^{-1}$ ve $g \cdot x$ noktasına uygulayın.
2. $g \cdot x = x$ ise $(hgh^{-1}) \cdot (h \cdot x) = h \cdot x$. Yani $h \cdot X^g \subseteq X^{hgh^{-1}}$ ve öbür kapsama $h^{-1}$ ile gelir. $x \mapsto h \cdot x$ dönüşümü birebir örtendir, bu yüzden iki kümenin büyüklüğü aynıdır.
3. Çekirdek, bütün $G_y$ sabitleyenlerinin kesişimidir. Etki geçişli olduğunda her $y$, bir $g$ için $g \cdot x$ biçimindedir ve 1. madde gereğince $G_{g \cdot x} = g G_x g^{-1}$'dir.
:::

::: solution exr:act-polya
1. Bir boyama, ancak ve ancak $g$'nin her devri üzerinde sabitse $g$ tarafından sabit tutulur, bu yüzden $g$, $k^{c_1(g) + c_2(g) + \cdots}$ boyamayı sabit tutar. Bu, her $x_i = k$ alındığında $g$'nin terimidir. Burnside lemmasını uygulayın.
2. @ex:act-cube-colourings örneğindeki listeden:
$$ Z = \tfrac{1}{24} \left( x_1^6 + 6 x_1^2 x_4 + 3 x_1^2 x_2^2 + 8 x_3^2 + 6 x_2^3 \right) . $$
3. Beş terimde $r^3 b^3$'ün katsayıları $20$, $0$, $4$, $2$ ve $0$'dır. Yani katsayı $(20 + 3 \cdot 4 + 8 \cdot 2)/24 = 48/24 = 2$'dir; bu, @exr:act-cube-faces alıştırmasının cevabıdır.
4. $j$ kırmızı yüzlü boyamaların $X_j$ kümesi her dönme tarafından yerinde tutulur. $X_j$ içinde $g$ tarafından sabit tutulan bir boyama, $g$'nin bazı devirlerinde kırmızı, diğerlerinde mavidir ve $j$ kırmızı yüzü vardır. $\prod_i (r^i + b^i)^{c_i(g)}$ çarpımında her çarpan bir devirdir ve $r^i$ ya da $b^i$ seçmek o devri kırmızıya ya da maviye boyar. Yani $r^j b^{n - j}$'nin katsayısı $|X_j^g|$'dir. $g$ üzerinden ortalama alın ve Burnside lemmasını $X_j$ için uygulayın.
:::

::: solution exr:act-commuting-probability
1. $G$ kendi üzerinde eşleme ile etki ederken yörüngeler $k$ sınıftır ve $x$'in sabit noktaları $C_G(x)$'i oluşturur. Burnside lemması $\sum_x |C_G(x)| = k \, |G|$ verir. Toplam, birbiriyle değişmeli olan ikilileri sayar, bu yüzden olasılık $k/|G|$'dir.
2. @exr:hom-center-cyclic-quotient gereğince $G/Z(G)$ devirli değildir. Yani mertebesi 1 değildir ve asal değildir (@cor:cos-prime-order), en az 4'tür.
3. Büyüklüğü 1 olan $|Z(G)|$ sınıf vardır ve diğer sınıfların her biri en az 2 eleman içerir, bu yüzden bunların sayısı en çok $(|G| - |Z(G)|)/2$'dir. Böylece
$$ \frac{k}{|G|} \leq \frac{1}{2} + \frac{|Z(G)|}{2 |G|} \leq \frac{1}{2} + \frac{1}{8} = \frac{5}{8} . $$
4. $D_4$ ve $Q_8$'in mertebesi 8'dir ve 5 sınıfı vardır, bu yüzden olasılık $5/8$'dir. $S_3$'ün 3 sınıfı vardır ve $3/6 = 1/2$ verir, $S_4$'ün 5 sınıfı vardır ve $5/24$ verir.
:::
