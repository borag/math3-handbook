---
title: Yan kümeler
source: content/A3-groups/02-subgroups-cosets/04-cos-cosets.md
source_hash: "055f45e8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

4 modülünde kalan sınıfları tam sayıları dört şeride böler: 4'ün katları, kalanı 1 olan sayılar ve böyle devam eder. Her şerit, $4\mathbb{Z}$ alt grubunun bir sayıyla kaydırılmış hâlidir. Aynı şey her grupta işe yarar. Bir $H$ alt grubunu grubun her elemanıyla kaydırın: $H$'nin kopyaları grubu üst üste binmeden doldurur. @fig:cos-cosets-d4 içindeki resim, $D_4$'ün iki alt grubunun kopyalarını Cayley çizgesi üzerinde gösterir.

::: figure fig:cos-cosets-d4 {fig=a3-cos-cosets-d4 width=0.95}
$D_4$'ün Cayley çizgesinde $\langle s \rangle$ ve $\langle r^2 \rangle$ alt gruplarının sol yan kümeleri. Her yan küme için bir renk kullanılmıştır. $\langle s \rangle$'nin yan kümeleri, $s$ için kesikli çizgiyle birleştirilen dört ikilidir. $\langle r^2 \rangle$'nin yan kümeleri karşılıklı köşe ikilileridir.
:::

## Sol ve sağ yan kümeler

::: definition def:cos-left-coset (Yan küme)
$H$, bir $G$ grubunun alt grubu ve $g$, $G$'nin bir elemanı olsun. $H$'nin $g$ ile **sol yan küme**si (left coset) $gH = \{gh : h \in H\}$ kümesidir, **sağ yan küme**si (right coset) ise $Hg = \{hg : h \in H\}$ kümesidir. $+$ ile yazılan bir grupta yan kümeler $a + H = \{a + h : h \in H\}$ olur.
:::

::: lean def:cos-left-coset
:::

Değişmeli bir grupta $gH = Hg$ olur ve yalnızca yan kümelerden söz ederiz. $eH$ yan kümesi $H$'nin kendisidir. Cayley çizgesinde $gH$, $g$'den başlayıp yalnızca $H$'nin elemanlarıyla etiketlenmiş oklar kullanan yürüyüşlerin bitiş noktalarının kümesidir. Böylece $D_4$'te $\langle s \rangle$'nin sol yan kümeleri, $s$ için çizilen çizgilerle birleştirilen $\{r^k, r^k s\}$ ikilileridir.

::: example ex:cos-coset-examples (Tanıdık gruplarda yan kümeler)
1. $\mathbb{Z}$'de $4\mathbb{Z}$'nin yan kümeleri $4\mathbb{Z}$, $1 + 4\mathbb{Z}$, $2 + 4\mathbb{Z}$ ve $3 + 4\mathbb{Z}$'dir. Bunlar F1'deki 4 modülünde kalan sınıflarıdır.
2. $D_n$'de $R = \langle r \rangle$ dönmelerin alt grubu olsun. Sol yan kümeler $R$ ve $sR = \{s, sr, \dots, sr^{n-1}\}$'dir. İkincisi $n$ yansımanın kümesidir. Yani $D_n$, dönmelerle yansımaların birleşimidir.
3. Toplama altında $\mathbb{R}^2$'de $L$, orijinden geçen bir doğru olsun. Yan kümeleri $\mathbf{v} + L$, $L$'ye paralel doğrulardır.
4. $\mathbb{Z}/12$'de $\{0, 4, 8\}$'in yan kümeleri $\{0, 4, 8\}$, $\{1, 5, 9\}$, $\{2, 6, 10\}$ ve $\{3, 7, 11\}$'dir.
:::

## Yan kümeler bir bölüntü oluşturur

::: proposition prop:cos-cosets-partition (Yan kümeler bir bölüntü oluşturur)
$H \le G$ olsun. $a^{-1} b \in H$ ile tanımlanan $a \sim b$ bağıntısı $G$ üzerinde bir denklik bağıntısıdır ve $a$'nın sınıfı $aH$ sol yan kümesidir. Dolayısıyla:

1. her $a$ elemanı tek bir sol yan kümede, yani $aH$'de bulunur;
2. iki sol yan küme ya eşittir ya da ayrıktır;
3. ancak ve ancak $a^{-1}b \in H$ ise $aH = bH$ olur; bu da ancak ve ancak $b \in aH$ ise doğrudur.
:::

::: proof
Bağıntı yansıyandır, çünkü $a^{-1}a = e \in H$. Simetriktir: $a^{-1}b \in H$ ise $b^{-1}a = (a^{-1}b)^{-1} \in H$ olur. Geçişkendir: $a^{-1}b$ ve $b^{-1}c$ elemanları $H$'de ise çarpımları $a^{-1}c$ de $H$'dedir. $a$'nın sınıfı, bir $h \in H$ için $a^{-1}b = h$ olan, yani $b = ah$ olan $b$'lerin kümesidir. Bu küme $aH$'dir.

Bir denklik bağıntısının sınıfları kümenin bir bölüntüsünü oluşturur (@thm:equivalence-partition). Bu yüzden her eleman tek bir sınıfta bulunur ve iki sınıf ya eşittir ya da ayrıktır (@prop:class-equal-or-disjoint). İki sınıf, ancak ve ancak elemanları ilişkiliyse eşittir. Bu da üçüncü iddiadır.
:::

::: lean prop:cos-cosets-partition
:::

::: proposition prop:cos-coset-size (Bütün yan kümeler alt grubun büyüklüğündedir)
$G$'deki her $g$ için $h \mapsto gh$ dönüşümü $H$'den $gH$'ye birebir örten bir fonksiyondur. Dolayısıyla sonlu bir $H$ alt grubunun her sol yan kümesi $|H|$ elemanlıdır.
:::

::: proof
Dönüşüm, $gH$'nin tanımı gereğince $gH$ üzerine örtendir. Sadeleştirme ile birebirdir: $gh = gh'$ ise $h = h'$ olur.
:::

::: lean prop:cos-coset-size
:::

Aynı ispatlar, $ab^{-1} \in H$ bağıntısıyla sağ yan kümeler için de geçerlidir. $H$'nin sol yan kümelerini sıralamak için bir $g_1$ elemanı alın ve $g_1 H$'yi yazın. Sonra henüz yazılmamış bir $g_2$ elemanı alın ve $g_2 H$'yi yazın, böyle devam edin. $g_1, g_2, \dots$ elemanları, her yan küme için bir tane olmak üzere [yan küme temsilcileri]{.idx}dir.

## Sol ve sağ yan kümeler farklı olabilir

Değişmeli bir grupta sol ve sağ yan kümeler aynıdır. $S_3$'te aynı olmak zorunda değildir. $H = \langle (1\ 2) \rangle = \{e, (1\ 2)\}$ olsun. Sağdan sola çarparak:
$$ (1\ 3)H = \{(1\ 3), (1\ 2\ 3)\}, \qquad H(1\ 3) = \{(1\ 3), (1\ 3\ 2)\} , $$
$$ (2\ 3)H = \{(2\ 3), (1\ 3\ 2)\}, \qquad H(2\ 3) = \{(2\ 3), (1\ 2\ 3)\} . $$
Demek ki $(1\ 3)H \neq H(1\ 3)$ olur ve üç sol yan kümeden yalnızca $H$ bir sağ yan kümedir. @fig:cos-left-right içindeki resim iki bölüntüyü de çizer.

::: figure fig:cos-left-right {fig=a3-cos-left-right width=0.9}
$S_3$'te $H = \langle (1\ 2) \rangle$ alt grubunun sol yan kümeleri (solda) ve sağ yan kümeleri (sağda). Altı eleman iki panelde de aynı yerlerdedir ve her yan küme kendi renginde bir çizgidir. Yalnızca $H$ iki bölüntüde de vardır.
:::

İki bölüntünün parça sayısı yine aynıdır: burada üçtür. $x \mapsto x^{-1}$ dönüşümü $gH$'yi $\{h^{-1}g^{-1}\} = Hg^{-1}$'ye gönderir, yani sol yan kümeleri sağ yan kümelerin üzerine birebir taşır. Bölüm 3, iki bölüntünün aynı olduğu alt grupları inceler.

::: definition def:cos-index (İndeks)
$H$'nin $G$'deki sol yan kümelerinin sayısına $H$'nin $G$'deki **indeks**i (index) denir ve bu sayı $[G : H]$ ile yazılır. Sonsuz olabilir.
:::

::: lean def:cos-index
:::

Yukarıdaki akıl yürütmeye göre $[G : H]$ aynı zamanda sağ yan kümelerin sayısıdır. Örneğin $[\mathbb{Z} : 4\mathbb{Z}] = 4$, $[D_n : \langle r \rangle] = 2$, $[S_3 : \langle (1\ 2) \rangle] = 3$ ve $[G : \{e\}] = |G|$. Orijinden geçen bir $L$ doğrusunun $\mathbb{R}^2$'deki indeksi sonsuzdur. $\mathbb{Z}$'nin $\mathbb{R}$'deki indeksi de sonsuzdur.

::: check chk:cos-cosets
1. $\mathbb{Z}/12$'de $\{0, 6\}$'nın yan kümelerini sıralayın. İndeks kaçtır?
2. $D_4$'te $r\langle s \rangle$ ve $\langle s \rangle r$ kümelerini bulun.
3. $\{1, 3\}$, $\mathbb{Z}/6$'da $\langle 3 \rangle$'ün bir yan kümesi midir?
:::
