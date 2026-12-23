---
title: Çözümler
source: content/A3-groups/11-free-groups/solutions.md
source_hash: "71bd1209"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pres-words
1. $a b b^{-1} a^{-1} b$ kelimesi önce $a a^{-1} b$ kelimesine, sonra $b$ kelimesine indirgenir. $a^{-1} b a b^{-1} b a^{-1}$ kelimesi önce $a^{-1} b a a^{-1}$ kelimesine, sonra $a^{-1} b$ kelimesine indirgenir.
2. $w$ kelimesinin bir temel indirgemesi bir $x x^{-1}$ çiftini siler. Aynı adım, $w^{-1}$ kelimesinden aynadaki yerde $x x^{-1}$ çiftini siler. Böylece $w$ için her indirgeme zinciri $w^{-1}$ için bir indirgeme zinciri verir ve indirgenmiş biçimler @thm:pres-reduced-unique gereğince birbirinin tersidir.
3. İlk harf için 4 seçenek vardır. İkinci harf için 3 seçenek vardır, çünkü ikinci harf birincinin tersi olmamalıdır. Yani 12 kelime vardır.
:::

::: answer chk:pres-free-group
1. $(a b^{-1})(b a^2) = a a^2 = a^3$ ve $(a b)^{-1} = b^{-1} a^{-1}$.
2. $\mathbb{Z}/6$ içinde $\varphi(a^3 b a^{-1} b) = 6 + 3 - 2 + 3 = 10 = 4$ olur. $\varphi(ab) = 5$ elemanı $\mathbb{Z}/6$ grubunu ürettiği için dönüşüm örtendir.
3. $F_3$ içinde uzunluğu 2 olan bir indirgenmiş kelimenin ilk harfi için 6, ikinci harfi için 5 seçenek vardır. Yani böyle 30 köşe vardır.
:::

::: answer chk:pres-presentations
1. $F_1 = \mathbb{Z}$ grubunda toplamsal yazımla, $\{4, 6\}$ kümesinin normal kapanışı $4\mathbb{Z} + 6\mathbb{Z} = 2\mathbb{Z}$ alt grubudur. Yani grup $\mathbb{Z}/2\mathbb{Z}$ olur.
2. $\mathbb{Z}/2$ içinde $r \mapsto 0$ ve $s \mapsto 1$ gönderin. Bağıntı sözcükleri $0$, $2 = 0$ ve $2 = 0$ değerlerine gider. Böylece von Dyck teoremi homomorfizmayı verir ve bu homomorfizma örtendir. $n$ çift olduğunda $r \mapsto (1, 0)$ ve $s \mapsto (0, 1)$ gönderin. O zaman $r^n \mapsto (n, 0) = 0$ olur ve öteki bağıntı sözcükleri de $0$'a gider.
3. $K$ grubu $x$ ve $y$ ile üretilsin ve $x y = y x$ olsun. $a \mapsto x$, $b \mapsto y$ dönüşümü $a b a^{-1} b^{-1}$ kelimesini $e$'ye gönderir. Böylece von Dyck teoremi bir homomorfizma verir ve görüntüsü $x$ ve $y$ üreteçlerini içerir.
:::

::: answer chk:pres-todd-coxeter
1. 1\. satırdan başlayınca $b$ 2. satıra, $a$ 3. satıra, $b$ 3. satıra ve $a$ 2. satıra götürür. Yani $H b a b a = H b$ olur ve bu 2. satırdır. $H b a$ ise 3. satırdır.
2. Tabloda $1 \cdot b a b^{-1} = 6$ olur. Her $i$ satırında, $i \cdot b$ satırının $b^{-1}$ sütununda $i$ vardır. @def:pres-coset-table tanımının 1. koşulu da bunu ister.
3. Yöntem durduğunda tabloda $H$'nin her yan kümesi için bir satır vardır. $H = \{e\}$ üzerinde yan kümeler elemanların kendisidir ve sonsuz bir grubun sonsuz sayıda elemanı vardır.
:::

::: answer chk:pres-nielsen-schreier
1. $5 (3 - 1) + 1 = 11$.
2. $F_2$ içinde indeksi $n$ olan bir alt grubun rankı $n + 1$'dir. Yani rank 4 indeks 3'te, rank 10 indeks 9'da ortaya çıkar. Tam olarak $m \geq 2$ olan ranklar ortaya çıkar: rank $m$ için indeks $m - 1$ gerekir ve $F_2$ grubunun her sonlu indeksten alt grubu vardır ($a \mapsto (1\ 2\ \cdots\ n)$, $b \mapsto e$ altında bir noktanın sabitleyeni $n$ indeksine sahiptir).
3. Şimdi $t_H = 1$, $t_{Ha} = a$ ve $t_{Hab} = a b^{-1}$ olur, çünkü $Ha$ noktasından $Hab$ noktasına ağaç yolu bir $b$ okunu geriye doğru izler. Ağaç dışındaki oklar $a \cdot a \cdot 1 = a^2$, $1 \cdot b \cdot 1 = b$, $a \cdot b \cdot (a b^{-1})^{-1} = a b^2 a^{-1}$ ve $a b^{-1} \cdot a \cdot (a b^{-1})^{-1} = a b^{-1} a b a^{-1}$ elemanlarını verir.
:::

::: answer chk:pres-word-problem
1. $a b a^{-1} b^{-1} a b^{-1} a^{-1} b$ kelimesinde birbirinin tersi olan iki komşu harf yoktur, yani kelime indirgenmiştir. Boş olmadığı için $F_2$ içinde $1$ değildir. $\mathbb{Z}^2$ içinde $a$ üslerinin toplamı $1 - 1 + 1 - 1 = 0$ ve $b$ üslerinin toplamı da $0$'dır. Yani kelime $\mathbb{Z}^2$ içinde $e$'ye eşittir.
2. $S_3$ içinde görüntüler $(1\ 2)(2\ 3)$ ve $(2\ 3)(1\ 2)$ olur ve bunlar iki farklı 3-devirdir. Yani $\sigma_1 \sigma_2 \neq \sigma_2 \sigma_1$.
3. $\mathbb{Z}$ içinde ikisinin de görüntüsü 6'dır. $S_3$ içinde $\sigma_1 \sigma_2$ görüntüsü bir 3-devirdir ve küpü $e$'dir. $\sigma_1 \sigma_2 \sigma_1$ görüntüsü $(1\ 3)$'tür ve karesi $e$'dir. Gerçekte iki örgü eşittir (@exr:pres-braid-center).
:::

## Alıştırmalar

::: solution exr:pres-reduce-words
1. $b$.
2. $a^{-1} b a b^{-1} b a^{-1} b^{-1} a \to a^{-1} b a a^{-1} b^{-1} a \to a^{-1} b b^{-1} a \to a^{-1} a \to 1$.
3. $a b a^{-1} b^{-1} b a b^{-1} a^{-1} \to a b a^{-1} a b^{-1} a^{-1} \to a b b^{-1} a^{-1} \to a a^{-1} \to 1$.
4. Kelime, $u = (ab)^3$ olmak üzere $u u^{-1}$ biçimindedir. Bu yüzden ortadan dışa doğru $1$'e indirgenir.

Yani 2, 3 ve 4. kelimeler $1$'e eşittir.
:::

::: solution exr:pres-small-orders
1. Mertebesi 6 olan $\mathbb{Z}/6$ devirli grubu.
2. Üreteçler değişmelidir ve mertebeleri en çok 2'dir. Bu yüzden her eleman, $i, j \in \{0, 1\}$ için $a^i b^j$ biçimindedir. $\mathbb{Z}/2 \times \mathbb{Z}/2$ grubu bağıntıları sağlar. Böylece von Dyck teoremi grubun mertebesi 4 olan $\mathbb{Z}/2 \times \mathbb{Z}/2$ olduğunu gösterir.
3. $a$ bağıntı sözcüğü $a = e$ yapar. Grup, mertebesi 3 olan $\langle b \mid b^3 \rangle \cong \mathbb{Z}/3$ olur.
4. $b$ bağıntı sözcüğü $b = e$ yapar ve o zaman $(ab)^2 = a^2$ olur. Grup, mertebesi 2 olan $\langle a \mid a^2 \rangle \cong \mathbb{Z}/2$ olur.
:::

::: solution exr:pres-dihedral-check
$2\pi/5$ kadar bir dönmenin mertebesi 5, bir yansımanın mertebesi 2'dir. $s r$ elemanı yönelimi tersine çevirir, yani bir yansımadır ve $(s r)^2 = e$ olur. Bu aynı zamanda $s r s = r^{-1}$ verir, dolayısıyla $s r^2 s = (s r s)^2 = r^{-2}$ olur. Böylece $r s r^2 s r = r \cdot r^{-2} \cdot r = e = r^0 s^0$.
:::

::: solution exr:pres-rank-count
$F_2$ içinde indeks 4, $4 \cdot 1 + 1 = 5$ rankı verir. $F_5$ içinde indeks 2, $2 \cdot 4 + 1 = 9$ rankı verir. $F_3$ içinde rank $2n + 1$ olur ve bu bir tek sayıdır, yani hiçbir zaman 4 olmaz.
:::

::: solution exr:pres-torsion-free
İndirgenmiş $w \neq 1$ kelimesini, $u$ olabildiğince uzun olacak şekilde $u v u^{-1}$ olarak yazın. O zaman $v$ boş değildir: yoksa $w = u u^{-1}$ olurdu ve bu yalnızca $u$ boşken indirgenmiştir, o zaman da $w = 1$ olurdu. $v$'nin ilk harfi son harfinin tersi değildir, yoksa $u$ bir harf daha uzun olabilirdi. $v$ tek harfliyse bu doğrudur, çünkü bir harf kendi tersi değildir. Yani $m \geq 1$ için $v^m$ indirgenmiştir. $u v u^{-1}$ indirgenmiş olduğundan ve $v^m$, $v$ ile aynı harflerle başlayıp bittiğinden $u v^m u^{-1}$ kelimesi de indirgenmiştir. Boş değildir, dolayısıyla $w^m = u v^m u^{-1} \neq 1$ olur. $w^{-m} = (w^m)^{-1}$ olduğundan, $w$'nin sıfırdan farklı hiçbir kuvveti $1$ değildir.
:::

::: solution exr:pres-two-reflections
$G$ sunumla verilen grup olsun ve $c = ab$ alın. $a^2 = b^2 = e$ olduğundan $a c a^{-1} = a a b a = b a = b^{-1} a^{-1} = c^{-1}$ olur. Yani $a c = c^{-1} a$ ve $c^n = e$ olduğundan $a$ ve $c$ cinsinden her kelime, $0 \leq m < n$ ve $\epsilon \in \{0, 1\}$ için $c^m a^\epsilon$ biçiminde yazılabilir. $b = a c$ olduğundan $a$ ve $c$ elemanları $G$'yi üretir. Böylece $|G| \leq 2n$ olur.

$D_n$ içinde $s$ ve $s r$ yansımadır, yani mertebeleri 2'dir. Çarpımları $s \cdot s r = r$ elemanının mertebesi $n$'dir. Yani $a \mapsto s$, $b \mapsto s r$ bağıntılara uyar ve görüntüsü $s$ ile $r$'yi içerir, dolayısıyla tüm $D_n$'dir. Von Dyck teoremi gereğince $|G| \geq 2n$ olur. Böylece dönüşüm bir izomorfizmadır. $n = 2$ için $D_2$, @exr:pres-small-orders alıştırmasındaki $\mathbb{Z}/2 \times \mathbb{Z}/2$ grubudur.
:::

::: solution exr:pres-quaternion
$G$ sunumla verilen grup olsun. $j i j^{-1} = i^{-1}$ bağıntısı $j i = i^{-1} j$ verir. $j i^{-1} j^{-1} = i$ bağıntısının iki tarafını tersleyince de $j i^{-1} = i j$ elde edilir. Böylece her $j^{\pm 1}$ harfini sağa taşıyabilirsiniz ve her eleman, $m, n \in \mathbb{Z}$ için $i^m j^n$ biçimindedir. $j^2 = i^2$ ve $i^4 = e$ olduğundan $0 \leq n < 2$ ve $0 \leq m < 4$ alabilirsiniz. Yani $|G| \leq 8$.

$Q_8$ içinde $i^4 = 1$ ve $i^2 = -1 = j^2$ olur. Ayrıca $j i = -k$ ve $j^{-1} = -j$ olduğundan $j i j^{-1} = k j = -i = i^{-1}$ olur. $k = i j$ olduğundan $i$ ve $j$ elemanları $Q_8$'i üretir. Von Dyck teoremi gereğince $|G| \geq 8$ ve $G \cong Q_8$.
:::

::: solution exr:pres-abelianize-free
$x_1, \dots, x_n$ serbest üreteçler, $e_1, \dots, e_n$ da $\mathbb{Z}^n$ içindeki standart taban olsun. Evrensel özellik, $\varphi(x_i) = e_i$ olan bir $\varphi : F_n \to \mathbb{Z}^n$ verir. $\mathbb{Z}^n$ değişmeli olduğundan $F_n'$ çekirdeğin içinde yer alır, dolayısıyla $\varphi$ bir $\bar\varphi : F_n / F_n' \to \mathbb{Z}^n$ dönüşümü doğurur. Öbür yönde $\psi(m_1, \dots, m_n) = x_1^{m_1} \cdots x_n^{m_n} F_n'$ bir homomorfizmadır, çünkü $F_n / F_n'$ değişmelidir. O zaman $\bar\varphi \psi$ birim dönüşümdür ve $\psi \bar\varphi$, $F_n / F_n'$ grubunun her $x_i F_n'$ üretecini sabit bırakır, yani o da birim dönüşümdür.
:::

::: solution exr:pres-tc-small
1\. satır $H$'dir ve $a \in H$ olduğundan $1 \cdot a = 1$ olur. $1 \cdot b = 2$ tanımlayın. 1. satırdan $b^2$ bağıntı sözcüğü $2 \cdot b = 1$ verir. 1. satırdan $abab$ bağıntı sözcüğü $1 \xrightarrow{a} 1 \xrightarrow{b} 2$ yolunu izler. Sonra $2 \cdot a$, $j \cdot b = 1$ olan bir $j$ satırına gitmelidir, yani $j = 2$ ve $2 \cdot a = 2$ olur. Şimdi her bağıntı sözcüğü 1. ve 2. satırlardan kendi satırına döner, yani tablo iki satırla kapanır:

| satır | $a$ | $b$ |
| --- | --- | --- |
| 1 | 1 | 2 |
| 2 | 2 | 1 |

Yani $[G : H] = 2$ ve $|G| \leq 2 \cdot 3 = 6$ olur. $S_3$ içinde $(1\ 2\ 3)$ ve $(1\ 2)$ elemanları bağıntıları sağlar, çünkü çarpımları bir transpozisyondur, ve $S_3$'ü üretir. Yani $G \cong S_3$ ve $|G| = 6$.
:::

::: solution exr:pres-braid-center
Örgü bağıntısıyla $\sigma_2 \Delta = \sigma_2 \sigma_1 \sigma_2 \sigma_1 = \sigma_1 \sigma_2 \sigma_1 \sigma_1 = \Delta \sigma_1$ ve $\sigma_1 \Delta = \sigma_1 \sigma_1 \sigma_2 \sigma_1 = \sigma_1 \sigma_2 \sigma_1 \sigma_2 = \Delta \sigma_2$ olur. Yani $\Delta^2 \sigma_1 = \Delta \sigma_2 \Delta = \sigma_1 \Delta^2$ ve aynı biçimde $\Delta^2 \sigma_2 = \sigma_2 \Delta^2$ olur. $\sigma_1$ ve $\sigma_2$ elemanları $B_3$'ü ürettiğinden $\Delta^2$, her elemanla değişmelidir. Açık yazılırsa $\Delta^2 = \sigma_1 \sigma_2 \sigma_1 \sigma_2 \sigma_1 \sigma_2 = (\sigma_1 \sigma_2)^3$ olur. $\mathbb{Z}$'ye giden dönüşüm altındaki görüntüsü 6'dır, yani $\Delta^2 \neq e$.
:::

::: solution exr:pres-compute
1. Mertebeler $4, 6, 8, 10, 12, 14, 16$ olur, yani $2n$. Sunum, $a$ ve $b$'nin başka rollerde olduğu @exr:pres-two-reflections sunumudur: $a^n = e$, $b^2 = e$ ve $b a b^{-1} = a^{-1}$.
2. Mertebe 168'dir ve $\langle b \rangle$ alt grubunun indeksi 56'dır. Bu grup $\mathrm{PSL}_2(\mathbb{F}_7)$ grubudur ve Bölüm 12 ona yeniden değinir.
3. Fonksiyon, çok fazla satır gerektiğini bildiren bir hatayla durur. Grup sonsuzdur. $\omega = e^{2\pi i/3}$ için düzlemin $z \mapsto \omega z$ ve $z \mapsto \omega z + 1$ dönüşümlerinin mertebesi 3'tür ve çarpımlarının da mertebesi 3'tür, çünkü çarpım $z \mapsto \omega^2 z + c$ biçimindedir. Yani bağıntıları sağlarlar ve sonsuz mertebeli $z \mapsto z + 1$ ötelemesini üretirler.
:::

::: solution exr:pres-universal-unique
$F(S)$'nin evrensel özelliği, $\iota$ üzerine uygulandığında $x \in S$ için $\varphi(x) = \iota(x)$ olan bir $\varphi : F(S) \to G$ homomorfizması verir. $G$'nin özelliği, $S$'nin $F(S)$ içine kapsama dönüşümüne uygulandığında $\psi(\iota(x)) = x$ olan bir $\psi : G \to F(S)$ verir. $\psi \varphi : F(S) \to F(S)$ homomorfizması her $x \in S$ elemanını sabit bırakır. Birim dönüşüm de öyle yapar ve @thm:pres-universal içindeki teklik gereğince $\psi \varphi$ birim dönüşümdür. Aynı biçimde $\varphi \psi \circ \iota = \iota$ olur ve $G$'nin özelliğindeki teklik $\varphi \psi = \mathrm{id}_G$ verir. Yani $\varphi$ bir izomorfizmadır.
:::

::: solution exr:pres-rank-abelianize
Bir $\theta : F(S) \to F(T)$ izomorfizması komütatörleri komütatörlere gönderir. Yani $\theta(F(S)') = F(T)'$ olur ve $\theta$ bir $F(S) / F(S)' \to F(T) / F(T)'$ izomorfizması doğurur. @exr:pres-abelianize-free gereğince bu gruplar $\mathbb{Z}^{|S|}$ ve $\mathbb{Z}^{|T|}$ gruplarıdır. @thm:fab-rank-invariant gereğince $|S| = |T|$ olur.
:::

::: solution exr:pres-index-two
İndeksi 2 olan bir alt grup normaldir ve $\mathbb{Z}/2$ bölüm grubuna giden örten homomorfizmanın çekirdeğidir. Bir $F_2 \to \mathbb{Z}/2$ homomorfizması $a$ ve $b$'nin görüntüleriyle belirlenir ve dört seçimden üçü örtendir. Yani indeksi 2 olan tam üç alt grup vardır.

1. $a \mapsto 1$, $b \mapsto 0$ dönüşümünün çekirdeği. Schreier çizgesinin köşeleri $H$ ve $Ha$'dır, aralarında iki $a$ oku vardır ve her köşede bir $b$ ilmeği vardır. $H \xrightarrow{a} Ha$ ağacıyla taban $a^2$, $b$, $a b a^{-1}$ olur.
2. $a \mapsto 0$, $b \mapsto 1$ dönüşümünün çekirdeği. Aynı biçimde taban $b^2$, $a$, $b a b^{-1}$ olur.
3. $a \mapsto 1$, $b \mapsto 1$ dönüşümünün çekirdeği, yani uzunluğu çift olan kelimeler. Köşeler $H$ ve $Ha = Hb$'dir ve her etiket her yönde bir ok verir. $H \xrightarrow{a} Ha$ ağacıyla taban $a^2$, $b a^{-1}$, $a b$ olur.

Her birinin rankı 3'tür. @eq:pres-schreier-rank, $n = 2$ ve $k = 2$ için bunu verir.
:::

::: solution exr:pres-commutator-infinite
1. $\varphi$, $\mathbb{Z}^2$'ye giden dönüşüm olsun. $\mathbb{Z}^2$ değişmeli olduğundan $F_2' \subseteq \ker \varphi$ olur. @exr:pres-abelianize-free gereğince doğan $F_2 / F_2' \to \mathbb{Z}^2$ dönüşümü bir izomorfizmadır, dolayısıyla $\ker \varphi = F_2'$.
2. Birinci izomorfizma teoremi gereğince $N g$ yan kümeleri $\varphi(g) \in \mathbb{Z}^2$ noktalarına karşılık gelir. $a$ oku $N g$ yan kümesinden $N g a$ yan kümesine, yani $(i, j)$ noktasından $(i + 1, j)$ noktasına gider. $b$ oku $(i, j)$ noktasından $(i, j + 1)$ noktasına gider. Bu, @fig:pres-z2-cells içindeki ızgaradır.
3. Ağaç olarak $j = 0$ yatay doğrusunu ve bütün düşey doğruları alın. Bu ağaç tüm köşeleri birleştirir ve döngüsü yoktur. @prop:pres-schreier-index ispatı sonluluğu yalnızca okları saymak için kullanır. Yani $N$ serbesttir ve tabanı $B$, ağaç dışındaki her $e$ oku için $\gamma_e$ elemanlarından oluşur. Bunlar $j \neq 0$ olan yatay oklardır ve sonsuz sayıdadır. Evrensel özellik gereğince bir $N \to \mathbb{Z}/2$ homomorfizması herhangi bir $B \to \mathbb{Z}/2$ dönüşümüdür, yani sonsuz sayıda homomorfizma vardır. $m$ elemanla üretilen bir grubun $\mathbb{Z}/2$'ye en çok $2^m$ homomorfizması vardır. Yani $N$ sonlu üreteçli değildir.
:::

::: solution exr:pres-von-dyck
1. $\langle b \rangle$ üzerinde Todd-Coxeter yöntemi, $n = 2, 3, 4, 5$ için sırasıyla $2$, $4$, $8$ ve $20$ satırla kapanır. $b^3 = e$ olduğundan mertebeler en çok $6$, $12$, $24$ ve $60$'tır. Alt sınırlar için von Dyck teoremini şu elemanlarla kullanın:
   - $S_3$: $a = (1\ 2)$ ve $b = (1\ 2\ 3)$, çarpımları bir transpozisyondur.
   - $A_4$: $a = (1\ 2)(3\ 4)$ ve $b = (1\ 2\ 3)$, çarpımlarının mertebesi 3'tür.
   - $S_4$: $a = (1\ 2)$ ve $b = (2\ 3\ 4)$, çarpımları bir 4-devirdir. Mertebesi 3 ve 4 olan elemanlar ile tek permütasyon olan bir eleman içeren bir alt grup üretirler, bu da $S_4$'tür.
   - $A_5$: $a = (1\ 2)(3\ 4)$ ve $b = (1\ 3\ 5)$, çarpımları bir 5-devirdir. Mertebesi 2, 3 ve 5'e bölünen bir $A_5$ alt grubunu üretirler. Mertebesi 30 olan bir alt grubun indeksi 2 olurdu ve bu alt grup normal olurdu, ama $A_5$ basittir. Yani alt grup $A_5$'tir.
2. $\alpha$ ve $\beta$ dönüşümleri $\mathbb{C}$'nin birebir örten dönüşümleridir ve $\alpha^2 = \beta^3 = \mathrm{id}$ sağlarlar. İki sıradaki çarpımları da $z \mapsto c - \omega z$ biçimindedir ve $-\omega$ altıncı dereceden ilkel bir birim köktür. $\mu \neq 1$ olan bir $z \mapsto \mu z + c$ dönüşümü $z_0 = c/(1 - \mu)$ noktasını sabit bırakır ve $z - z_0 \mapsto \mu (z - z_0)$ olarak etki eder. Yani mertebesi $\mu$'nün mertebesidir, burada 6'dır. Böylece $a \mapsto \alpha$, $b \mapsto \beta$ dönüşümü $G_6$'nın bağıntılarına uyar. Görüntü $\beta \alpha \beta^{-1} : z \mapsto \omega - z$ dönüşümünü içerir, sonra da $\alpha \circ \beta \alpha \beta^{-1} : z \mapsto z + 1 - \omega$ dönüşümünü içerir. Bu öteleme sonsuz mertebelidir, dolayısıyla $G_6$ sonsuzdur. Düzlemin eşkenar üçgenlerle döşemesinin $\mathbb{Z}[\omega]$ köşelerini, komşu köşelerin renkleri farklı olacak biçimde üç renkle boyayın. O zaman $G_6$, döşemenin, $\alpha \circ \beta$'nın merkezi olan $-\omega$'nın renk sınıfını koruyan dönmelerinin ve ötelemelerinin grubu olarak etki eder. $\alpha$ dönüşümü öbür iki sınıfın yerini değiştirir.
:::

::: solution exr:pres-schreier-transversal
1. Ağaçta $H$'den $v$'ye giden yolda geri dönüş yoktur, yani $t_v$ indirgenmiştir ve yürüyüşü $v$'de biter, dolayısıyla $t_v$, $v$ yan kümesindedir. Yolun bir baş kısmı bir $u$ köşesinde biter ve bu, $u$'ya giden ağaç yoludur, çünkü bir ağaçta iki köşe arasında geri dönüşsüz tek bir yol vardır. Yani $t_v$'nin her baş kısmı bir $t_u$'dur.
2. $T$ bir Schreier transversali olsun ve $t \in T$ için $v_t = H t$ yazın. $t \neq 1$ için $t = t' x$ yazın, $x$ son harf olsun. O zaman $t' \in T$ olur ve $t$, $v_{t'}$ köşesinden $v_t$ köşesine $x$ etiketli oku verir. $x$ bir ters harfse $v_t$ köşesinden $v_{t'}$ köşesine $x^{-1}$ etiketli oku verir. Bu $n - 1$ ok farklıdır, çünkü farklı $v_t$ köşelerine giderler. Her $v_t$ köşesi, $t$'nin uzunluğu üzerinden tümevarımla, bu oklarla $H$'ye bağlanır. $n$ köşeli ve $n - 1$ oklu bağlantılı bir çizgenin döngüsü yoktur. Yani oklar bir kapsayan ağaç oluşturur ve $v_t$'ye giden yolu $t$'yi okur.
3. 2\. maddedeki ağacı seçin. $t x (\overline{tx})^{-1}$ elemanı, $H t$'den $x$ etiketiyle çıkan $e$ oku için $\gamma_e$'dir. Ağaç oku için $1$'dir. Ağaç dışı bir ok için, @prop:pres-schreier-index ispatının son kısmı gereğince $1$ değildir. Yani $1$'den farklı elemanlar, ağaç dışı oklar için $\gamma_e$ elemanlarıdır ve $H$'nin bir tabanını oluştururlar.
:::

::: solution exr:pres-tc-octahedral
Sayım 8 satırla kapanır, `Enumerate` fonksiyonu da bunu doğrular. $b^3 = e$ olduğundan $|H| \leq 3$ ve $|G| \leq 24$ olur. $S_4$ içinde $(1\ 2)$ ve $(2\ 3\ 4)$ elemanları bağıntıları sağlar ve $S_4$'ü üretir (@exr:pres-von-dyck), yani $|G| = 24$ ve $G \cong S_4$.

Küpün dönme grubu dört uzun köşegeni permüte eder ve bu, $S_4$ ile bir izomorfizma verir. Bir köşeyi sabit bırakan dönme, o köşeden geçen köşegen etrafında döner. Yani bir köşenin sabitleyeni 3 mertebelidir ve 8 köşe tek bir yörünge oluşturur. $S_4$ içinde mertebesi 3 olan her alt grup bir Sylow 3-alt grubudur, dolayısıyla hepsi eşleniktir. Yani $H$, bir $v$ köşesinin sabitleyenine karşılık gelir ve $H g \mapsto v \cdot g$ dönüşümü 8 yan kümeyi 8 köşeyle eşleştirir.
:::
