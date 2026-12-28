---
title: Çözümler
source: content/A3-groups/09-composition-series/solutions.md
source_hash: "768ad93f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:jh-series
1. $\mathbb{Z}/30 \supseteq \langle 2 \rangle \supseteq \langle 6 \rangle \supseteq \{0\}$, mertebeleri $30, 15, 5, 1$ olur. Çarpanlar $\mathbb{Z}/2$, $\mathbb{Z}/3$, $\mathbb{Z}/5$'tir.
2. Hayır. Son çarpan $\langle r \rangle \cong \mathbb{Z}/4$ basit değildir, çünkü mertebesi 2 olan $\langle r^2 \rangle$ alt grubunu içerir. $D_4 \supseteq \langle r \rangle \supseteq \langle r^2 \rangle \supseteq \{e\}$ zinciri bir bileşim serisidir ve üç tane $\mathbb{Z}/2$ çarpanı vardır.
3. $S_3$'ün normal alt grupları $\{e\}$, $A_3$ ve $S_3$'tür, bu yüzden $A_3$ tek maksimal normal alt gruptur. $A_3 \cong \mathbb{Z}/3$ basit olduğu için $S_3 \supseteq A_3 \supseteq \{e\}$ tek bileşim serisidir.
:::

::: answer chk:jh-theorem
1. $36 = 2^2 \cdot 3^2$, bu yüzden çarpanlar $\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/3, \mathbb{Z}/3$'tür. Bir seri mertebeyi bir sırayla $2, 2, 3, 3$ ile böler ve $4!/(2! \, 2!) = 6$ sıra vardır, yani 6 bileşim serisi vardır.
2. $|G| = 2 \cdot 3 \cdot 2 = 12$. Uzunluğu 2 olan bir bileşim serisi olamaz, çünkü @thm:jh-jordan-holder gereğince $G$'nin her bileşim serisinin uzunluğu 3'tür.
3. $G$ basitse $G \supseteq \{e\}$ uzunluğu 1 olan bir bileşim serisidir. $G$'nin bileşim uzunluğu 1 ise $G \supseteq \{e\}$ bir bileşim serisidir, bu yüzden $G \cong G/\{e\}$ basittir.
:::

::: answer chk:jh-refinement
1. $H$ mertebeleri $12, 3, 1$ olan seri, $K$ mertebeleri $12, 2, 1$ olan seri olsun. $H_{i,j}$ terimlerinin mertebeleri $12, 6, 3, 1, 1$'dir ve çarpanları $\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/3, \{0\}$'dır. $K_{j,i}$ terimlerinin mertebeleri $12, 6, 2, 1, 1$'dir ve çarpanları $\mathbb{Z}/2, \mathbb{Z}/3, \mathbb{Z}/2, \{0\}$'dır. Birincinin $(0, 1)$ yerindeki $\mathbb{Z}/2$ çarpanı, ikincinin $(1, 0)$ yerindeki çarpanla eşleşir. $(1, 0)$ yerindeki $\mathbb{Z}/3$ çarpanı da $(0, 1)$ yerindeki çarpanla eşleşir.
2. @prop:jh-z-no-series ispatındaki gibi, bir bileşim serisinin son terimi $G_{n-1}$, $\mathbb{Q}$'nun $\{0\}$'dan farklı basit bir alt grubu olurdu. İçinde $x \neq 0$ alın. O zaman $\langle 2x \rangle$, $G_{n-1}$'in $\{0\}$'dan farklı bir alt grubudur ve $x$'i içermez. Demek ki $G_{n-1}$ basit değildir.
3. Bu seçimlerle $A^*(A \cap B) = A$, $A^*(A \cap B^*) = A \cap N$, $B^*(A \cap B) = NA$ ve $B^*(A^* \cap B) = N$ olur. Lemma bu durumda $A \cap N$'nin $A$'da normal olduğunu ve $A/(A \cap N) \cong AN/N$ olduğunu söyler. Bu, ikinci izomorfizma teoremidir.
:::

::: answer chk:jh-examples
1. $D_5$'in çarpanları $\mathbb{Z}/2$ ve $\mathbb{Z}/5$'tir. $\mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/3$ grubunun çarpanları, @cor:jh-product-factors gereğince $\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/3$'tür.
2. $72 = 2^3 \cdot 3^2$, bu yüzden $5!/(3! \, 2!) = 10$ bileşim serisi vardır.
3. $A_4 \times \mathbb{Z}/5$'in çarpanları $\mathbb{Z}/3, \mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/5$'tir. $S_5 \times S_3$'ün çarpanları $\mathbb{Z}/2, A_5, \mathbb{Z}/2, \mathbb{Z}/3$'tür.
:::

::: answer chk:jh-simple
1. Tek bir bileşim çarpanı olan gruplar, @sec:jh-theorem kısmındaki kontrolün üçüncü sorusu gereğince basit gruplardır.
2. $S_5$'in çarpanları $\mathbb{Z}/2$ ve $A_5$'tir, $\mathbb{Z}/6$'nın çarpanları ise $\mathbb{Z}/2$ ve $\mathbb{Z}/3$'tür. Bu yüzden $S_5 \times \mathbb{Z}/6$'nın çarpanları $\mathbb{Z}/2, A_5, \mathbb{Z}/2, \mathbb{Z}/3$'tür.
3. $\mathbb{Z}/9$ ve $\mathbb{Z}/3 \times \mathbb{Z}/3$. Yalnızca birincide mertebesi 9 olan bir eleman vardır.
:::

## Alıştırmalar

::: solution exr:jh-cyclic-count
$\mathbb{Z}/105 \supseteq \langle 3 \rangle \supseteq \langle 15 \rangle \supseteq \{0\}$, mertebeleri $105, 35, 7, 1$ olur ve çarpanları $\mathbb{Z}/3, \mathbb{Z}/5, \mathbb{Z}/7$'dir. $105 = 3 \cdot 5 \cdot 7$ olduğu için $3! = 6$ bileşim serisi vardır. $\mathbb{Z}/16$ grubunun $16, 8, 4, 2, 1$ mertebelerinin her birinden tek bir alt grubu vardır, bu yüzden tek bir bileşim serisi vardır: $\mathbb{Z}/16 \supseteq \langle 2 \rangle \supseteq \langle 4 \rangle \supseteq \langle 8 \rangle \supseteq \{0\}$. Dört tane $\mathbb{Z}/2$ çarpanı vardır.
:::

::: solution exr:jh-which-series
1. Hayır. Son çarpan $V \cong \mathbb{Z}/2 \times \mathbb{Z}/2$ basit değildir.
2. Evet. Çarpanlar $\mathbb{Z}/2, \mathbb{Z}/3, \mathbb{Z}/2, \mathbb{Z}/2$'dir.
3. Hayır. İlk çarpan $(\mathbb{Z}/8)/\langle 4 \rangle$'ün mertebesi 4'tür, bu yüzden basit değildir.
4. Hayır. Tekrarlanan terim aşikâr bir çarpan verir ve aşikâr grup basit değildir.
:::

::: solution exr:jh-d6-series
$r$, mertebesi 6 olan dönme olsun. O zaman mertebeleri $12, 6, 3, 1$ olan $D_6 \supseteq \langle r \rangle \supseteq \langle r^2 \rangle \supseteq \{e\}$ serisinin çarpanları $\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/3$'tür. Mertebeleri $12, 6, 2, 1$ olan $D_6 \supseteq \langle r \rangle \supseteq \langle r^3 \rangle \supseteq \{e\}$ serisinin çarpanları $\mathbb{Z}/2, \mathbb{Z}/3, \mathbb{Z}/2$'dir.
:::

::: solution exr:jh-q8-series
$Q_8$'de mertebesi 2 olan tek eleman $-1$'dir. Bu yüzden her bileşim serisi $\langle -1 \rangle \supseteq \{1\}$ ile biter ve mertebesi 4 olan terim $\langle i \rangle$, $\langle j \rangle$ ya da $\langle k \rangle$'dır. Bunların her birinin indeksi 2'dir, bu yüzden normaldir ve $\langle -1 \rangle$'i indeks 2 ile içerir. Böylece her biri üç tane $\mathbb{Z}/2$ çarpanı olan tam üç seri vardır.
:::

::: solution exr:jh-pq-squared
$\mathbb{Z}/p^2 q$ grubunun, $p^2 q$'yu bölen her mertebeden tek bir alt grubu vardır. Bir bileşim serisi mertebeyi bir sırayla $p, p, q$ ile böler ve üç sıra vardır. Serilerin mertebeleri şunlardır:
$$ p^2 q, \ pq, \ q, \ 1; \qquad p^2 q, \ pq, \ p, \ 1; \qquad p^2 q, \ p^2, \ p, \ 1 . $$
Her birinde iki tane $\mathbb{Z}/p$ ve bir tane $\mathbb{Z}/q$ çarpanı vardır, bu yüzden seriler denktir.
:::

::: solution exr:jh-dihedral
Dönmeler, indeksi 2 olan normal bir alt grup $\langle r \rangle \cong \mathbb{Z}/n$ oluşturur. @prop:jh-normal-factors gereğince $D_n$'nin çarpanları, $\mathbb{Z}/n$'nin çarpanları ile $D_n / \langle r \rangle \cong \mathbb{Z}/2$'dir. $30 = 2 \cdot 3 \cdot 5$ olduğu için $D_{30}$'un bileşim uzunluğu $3 + 1 = 4$'tür.
:::

::: solution exr:jh-length-bound
Lagrange teoremi gereğince $|G|$, bileşim çarpanlarının mertebelerinin çarpımıdır ve her mertebe en az 2'dir. Mertebesi $m$ olan bir çarpan, $|G|$'ye $\Omega(m) \geq 1$ asal çarpan katar, bu yüzden uzunluk en çok $\Omega(|G|)$'dir. Eşitlik ancak ve ancak her çarpanın mertebesi asal ise sağlanır ve asal mertebeli bir grup devirlidir.
:::

::: solution exr:jh-order-eight
Her grubun mertebesi $2^3$'tür, bu yüzden @prop:jh-p-group-series gereğince her birinin üç tane $\mathbb{Z}/2$ çarpanı vardır. Üç değişmeli grup, Bölüm 8 gereğince izomorf değildir. $D_4$ ve $Q_8$ değişmeli değildir ve $D_4$'ün mertebesi 2 olan beş elemanı varken $Q_8$'in ise bir tane vardır. Demek ki bileşim çarpanları grubu belirlemez.
:::

::: solution exr:jh-abelian-finite
Basit bir değişmeli grup $S$, asal mertebeli devirli bir gruptur. $S$'nin her alt grubu normaldir, bu yüzden her $g \neq e$ için $S = \langle g \rangle$ olur. $S$ sonsuz olamaz, çünkü o zaman $\langle g^2 \rangle$, $\{e\}$'den farklı bir has alt gruptur. Devirli bir $\mathbb{Z}/n$ grubu yalnızca $n$ asal olduğunda basittir. Değişmeli bir $G$ grubunun bir bileşim serisi varsa her çarpan değişmeli ve basittir, dolayısıyla sonludur ve $|G|$ çarpanların mertebelerinin çarpımıdır. Tersine, her sonlu grubun @prop:jh-existence gereğince bir bileşim serisi vardır. $\mathbb{Z}$ ve $\mathbb{Q}$ gruplarının ikisi de sonsuz ve değişmelidir.
:::

::: solution exr:jh-series-compute
1. Sayılar $D_4$ için 7, $A_4$ için 3 ve $\mathbb{Z}/2 \times \mathbb{Z}/6$ için 9'dur.
2. $D_4$'ün indeksi 2 olan üç alt grubu vardır: $\langle r \rangle$ ve iki Klein dörtlü grubu $\{e, r^2, s, r^2 s\}$ ile $\{e, r^2, rs, r^3 s\}$. Her biri normaldir. Devirli $\langle r \rangle$ grubunun indeksi 2 olan tek bir alt grubu, her Klein dörtlü grubunun ise indeksi 2 olan üç alt grubu vardır. Böylece $1 + 3 + 3 = 7$ seri vardır.
3. Her seride çarpanların mertebeleri $2, 2, 3$ ya da $2, 3, 2$ ya da $3, 2, 2$'dir.
:::

::: solution exr:jh-subgroup-series
1. $h \in H \cap G_i$ ve $x \in H \cap G_{i+1}$ için $h x h^{-1}$ elemanı $H$'dedir. $G_{i+1}$, $G_i$'de normal olduğu için aynı zamanda $G_{i+1}$'dedir.
2. $G_i$ içinde $H \cap G_i$ alt grubuna ve $G_{i+1}$ normal alt grubuna ikinci izomorfizma teoremini uygulayın. $(H \cap G_i) \cap G_{i+1} = H \cap G_{i+1}$ olduğu için $(H \cap G_i)/(H \cap G_{i+1}) \cong (H \cap G_i) G_{i+1} / G_{i+1}$ elde edilir ve bu, $G_i / G_{i+1}$'in bir alt grubudur.
3. $A_5$'in bileşim uzunluğu 1'dir. $A_4$'ün bileşim uzunluğu 3'tür ve çarpanları $\mathbb{Z}/3, \mathbb{Z}/2, \mathbb{Z}/2$'dir. Basit $A_5$ grubunun $A_4$ alt grubu basit değildir.
:::

::: solution exr:jh-quotient-series
$G_i \to G_i N / G_{i+1} N$, $g \mapsto g G_{i+1} N$ dönüşümü örtendir, çünkü $G_i N = G_i (G_{i+1} N)$. Burada $G_{i+1} N$, $G_i N$'de normaldir, çünkü $G_i$ ve $N$ ikisi de onu normalleştirir. Çekirdek $G_{i+1}$'i içerir. Demek ki $G_i N/G_{i+1} N$, basit $G_i/G_{i+1}$ grubunun bir bölüm grubudur, bu yüzden ya aşikârdır ya da ona izomorftur. Üçüncü izomorfizma teoremi gereğince $(G_i N/N)/(G_{i+1} N/N)$'ye izomorftur. Tekrarlanan terimleri çıkarmak $G/N$'nin bir bileşim serisini verir. Böylece aşikâr olmayan çarpanların sayısı $G/N$'nin bileşim uzunluğudur ve @prop:jh-normal-factors gereğince aşikâr olanların sayısı $N$'nin bileşim uzunluğudur.
:::

::: solution exr:jh-p-group-orders
1. @prop:jh-p-group-series içindeki $G_{n-k}$ terimi $p^k$ mertebelidir ve $G$'de normaldir.
2. $H$'nin altında $H$ için @prop:jh-p-group-series önermesini kullanın. $H$'nin üstünde, $|G|$ üzerinden tümevarımla, bir $H$ has alt grubunun, içinde normal olduğu bir $H'$ alt grubunda indeks $p$ ile bulunduğunu gösteririz. $Z$, $G$'nin merkezi olsun; aşikâr değildir (@prop:act-p-group-center). $Z \not\subseteq H$ ise $H$, $HZ$'de normaldir ve $H \subsetneq HZ$ olur. $HZ/H$'nin mertebesi $p$ olan bir alt grubunu ve onun ters görüntüsünü alın. $Z \subseteq H$ ise $G/Z$ içindeki $H/Z$'ye tümevarımı uygulayın ve karşılık teoremiyle geri taşıyın. $G$'ye varana kadar adımı tekrarlayın.
:::

::: solution exr:jh-direct-cancel
@cor:jh-product-factors gereğince $G \times K$'nın çarpanları $G$ ve $K$'nin çarpanlarıdır, $H \times K$'nın çarpanları ise $H$ ve $K$'nin çarpanlarıdır. @thm:jh-jordan-holder gereğince bu iki liste aynıdır, bu yüzden $K$'nin çarpanlarını çıkarmak $G$ ve $H$ için aynı listeyi bırakır. Karşıt için $G = \mathbb{Z}/4$ ve $H = \mathbb{Z}/2 \times \mathbb{Z}/2$ alın. İkisinin de çarpanları $\mathbb{Z}/2, \mathbb{Z}/2$'dir. $\mathbb{Z}/4 \times \mathbb{Z}/2$'nin mertebesi 4 olan bir elemanı vardır, $(\mathbb{Z}/2)^3$'ün ise yoktur.
:::

::: solution exr:jh-two-maximal
@thm:jh-jordan-holder ispatındaki gibi $MN = G$ olur ve ikinci izomorfizma teoremi $G/M = NM/M \cong N/(M \cap N)$ verir. $G \to G/M \times G/N$, $g \mapsto (gM, gN)$ dönüşümü, çekirdeği $M \cap N$ olan bir homomorfizmadır. Örtendir: $(aM, bN)$ verilsin, $a^{-1} b = mn$ yazın ($m \in M$, $n \in N$) ve $g = am = bn^{-1}$ alın. O zaman $gM = aM$ ve $gN = bN$ olur. Birinci izomorfizma teoremi ispatı bitirir.
:::

::: solution exr:jh-chief-series
1. $G \neq \{e\}$ ise $G$'nin, $G$'den farklı ve mertebesi en büyük olan bir $G_1$ normal alt grubunu seçin. Sonra $G_1$'in içinde, $G_1$'den farklı ve mertebesi en büyük olan, $G$'nin bir $G_2$ normal alt grubunu seçin ve böyle sürdürün. Mertebeler azalır, bu yüzden zincir $\{e\}$'ye ulaşır.
2. $G$'nin normal alt gruplarının çarpımı ve kesişimi $G$'de normaldir.
3. İkinci madde gereğince, @thm:jh-schreier içindeki iki esas serinin inceltmeleri $G$'nin normal alt gruplarından oluşur. @cor:jh-any-group ispatındaki gibi, bir esas serinin $G$'nin normal alt grupları ile inceltmesi yalnızca terimleri tekrarlar. İki taraftaki aşikâr çarpanları çıkarmak iki esas serinin çarpanlarını eşleştirir.
4. $S_4 \supsetneq A_4 \supsetneq V \supsetneq \{e\}$. $V$'nin mertebesi 2 olan üç alt grubu $S_4$'te eşleniktir, bu yüzden $S_4$'ün hiçbir normal alt grubu $V$ ile $\{e\}$ arasında kesin olarak yer almaz. $A_4$ ile $V$ arasında kesin olarak yer alan bir alt grubun mertebesi 4'ün katı olurdu, 12'yi böler ve 4 ile 12 arasında kesin olarak bulunurdu; böyle bir sayı yoktur. $A_4$'ün $S_4$ içinde indeksi 2'dir. $V \cong \mathbb{Z}/2 \times \mathbb{Z}/2$ çarpanı basit değildir.
:::

::: solution exr:jh-zassenhaus-cyclic
1. $A^*(A \cap B)$ alt grubu, mertebeleri $a^*$ ve $\gcd(a, b)$ olan alt grupların toplamıdır, bu yüzden mertebesi $\operatorname{lcm}(a^*, \gcd(a, b))$'dir. Diğer üç alt grup da aynı biçimde bulunur.
2. Birinci bölüm grubunun mertebesi $\operatorname{lcm}(4, 30) / \operatorname{lcm}(4, 5) = 60/20 = 3$, ikincisinin mertebesi $\operatorname{lcm}(5, 30)/\operatorname{lcm}(5, \gcd(4, 30)) = 30/10 = 3$'tür.
3. Bir asal sabitleyin ve $\alpha^* \leq \alpha$ ile $\beta^* \leq \beta$, bu asalın $a^*, a, b^*, b$ içindeki üsleri olsun. Birinci mertebedeki üs $\max(\alpha^*, \min(\alpha, \beta)) - \max(\alpha^*, \min(\alpha, \beta^*))$'dır. $\min(\alpha, \beta) \leq \max(\alpha^*, \beta^*)$ ise bunun $0$ olduğunu kontrol edin. Değilse $\min(\alpha, \beta) - \max(\alpha^*, \beta^*)$'dır. İkinci mertebe simetriyle aynı değeri verir, çünkü $\max(0, \min(\alpha, \beta) - \max(\alpha^*, \beta^*))$ formülü $\alpha$ ile $\beta$'nın ve $\alpha^*$ ile $\beta^*$'ın yerlerini değiştirdiğimizde değişmez.
:::

::: solution exr:jh-refine-to-composition
1. Tekrarlanan terimleri çıkarın. Her $G_i \supsetneq G_{i+1}$ adımı için $G_i/G_{i+1}$ grubunun @prop:jh-existence gereğince bir bileşim serisi vardır. Terimleri, $G_{i+1}$ ile $G_i$ arasındaki alt gruplar $K$ için $K/G_{i+1}$'dir ve üçüncü izomorfizma teoremi, @prop:jh-normal-factors ispatındaki gibi bu $K$'lerin basit çarpanlar verdiğini gösterir. Bunları $G_i$ ile $G_{i+1}$ arasına koyun.
2. Serinin bir bileşim serisine inceltmesi en az seri kadar uzundur. @thm:jh-jordan-holder gereğince uzunluğu $G$'nin bileşim uzunluğudur.
3. @prop:jh-normal-factors gereğince $G$'nin çarpanları, katlılıklarıyla sayılmış olarak $N$'nin ve $G/N$'nin çarpanlarıdır. Bunları sayın.
:::
