---
title: Merkezî alt gruplar
source: content/A15-finite-group-theory/04-transfer/03-tnsf-center.md
source_hash: "5f3655ec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Transfer için en kolay alt gruplar merkezî olanlardır. O zaman @lem:tnsf-evaluation formülündeki $s_j$ elemanları yok olur ve beklenmeyecek bir homomorfizma kalır: değişmeli olması gerekmeyen bir grup üzerinde bir kuvvet dönüşümü.

## Kuvvet dönüşümü

::: theorem thm:tnsf-center (Merkezî bir alt gruba transfer) {lean="none: Mathlib has the case of the full center as MonoidHom.transfer_center_eq_pow"}
$Z$, $G$'nin sonlu $n$ indeksli merkezî bir alt grubu olsun. O zaman her $g \in G$ için $V_{G \to Z}(g) = g^n$ olur. Demek ki $g \mapsto g^n$, $G$'den $Z$'ye bir homomorfizmadır.
:::

::: proof
$g \in G$ olsun ve @lem:tnsf-evaluation lemmasındaki $r_j$ sayılarını ve $s_j$ elemanlarını alın. $z_j = s_j^{-1}g^{r_j}s_j$ elemanı $Z$'dedir, dolayısıyla $s_j$ ile değişmelidir. Böylece $g^{r_j} = s_jz_js_j^{-1} = z_j$ olur. Transfer, $z_j = g^{r_j}$ elemanlarının çarpımıdır ve $r_j$'lerin toplamı $n$'dir.
:::

$Q_8$'de merkezin mertebesi 2 ve indeksi 4'tür. Teorem $g \mapsto g^4$'ün bir homomorfizma olduğunu söyler; gerçekten de bu dönüşüm aşikârdır. $g \mapsto g^2$ dönüşümünün de değerleri merkezdedir, ama bu bir homomorfizma değildir, çünkü $(ij)^2 = -1$ ve $i^2j^2 = 1$'dir. $n$ üssü ispatın bir rastlantısı değildir.

::: corollary cor:tnsf-central-factor (Schur) {lean="none: a consequence of the transfer that Mathlib does not state"}
$G$, $|Z|$ ile $n = |G : Z|$ aralarında asal olan merkezî bir $Z$ alt grubu bulunan sonlu bir grup olsun. O zaman $K = \{g \in G : g^n = 1\}$ olmak üzere $G = Z \times K$ olur.
:::

::: proof
Teorem gereğince $g \mapsto g^n$, çekirdeği $K$ olan bir $G \to Z$ homomorfizmasıdır. $n$ ile $|Z|$ aralarında asal olduğundan $Z$ üzerinde birebir örtendir. Demek ki $Z \cap K = 1$ olur ve homomorfizma örtendir. Böylece $|G : K| = |Z|$ ve $G = ZK$ olur. Her iki alt grup da normaldir.
:::

Bölüm 3, $K$'yi bir tümleyen olarak bulurdu (@thm:schz-abelian). Burada onu bir çekirdek olarak elde ederiz, dolayısıyla normal olduğunu hemen görürüz.

## Merkezin indeksi sonlu olduğunda

Merkez büyükse komütatörlerin çoğunun aşikâr olması beklenir. Sonsuz bir grup için bu kesinleştirilebilir.

::: theorem thm:tnsf-schur (Schur) {lean="none: Mathlib has the bound Subgroup.card_commutator_le_of_finite_commutatorSet in terms of the number of commutators"}
$G$, merkezinin indeksi sonlu $n$ olan bir grup olsun. O zaman $G'$ komütatör alt grubu sonludur ve her $x \in G'$ için $x^n = 1$ olur.
:::

::: proof
$Z = Z(G)$ olsun. Planın iki adımı vardır. Birincisi, $G'$'yi sonlu sayıda eleman üretir. İkincisi, $G' \cap Z$, bütün mertebeleri $n$'yi bölen, sonlu üreteçli değişmeli bir gruptur.

*Sonlu sayıda komütatör.* $z, z' \in Z$ ise $[xz, yz'] = [x, y]$ olur. Demek ki bir komütatör yalnızca $Z$'nin iki yan kümesine bağlıdır ve en çok $n^2$ komütatör vardır. Bunlar $G'$'yi üretir.

*Kesişim.* $A = G' \cap Z$ olsun. $G'$'deki indeksi en çok $n$'dir. Sonlu ranklı bir $F$ serbest grubundan $G'$ üzerine bir homomorfizma alın. $A$'nın ters görüntüsünün $F$'deki indeksi sonludur, dolayısıyla @prop:pres-schreier-index gereğince sonlu üreteçlidir. Böylece $A$ sonlu üreteçlidir.

*Mertebeler.* @thm:tnsf-center gereğince $g \mapsto g^n$ dönüşümü $G$'den değişmeli $Z$ grubuna bir homomorfizmadır. $G'$ üzerinde aşikârdır, dolayısıyla her $x \in G'$ için $x^n = 1$ olur. Özel olarak $A$, sonlu üreteçli değişmeli bir gruptur ve üreteçlerinin her birinin mertebesi $n$'yi böler. Demek ki $A$ sonludur ve $|G'| = |G' : A|\,|A|$ da sonludur.
:::

::: example ex:tnsf-infinite (Üç sonsuz grup)
$G$, $S_3$ ile $\mathbb{Z}$'nin direkt çarpımı olsun. Merkez $1 \times \mathbb{Z}$'dir, indeksi 6'dır ve $G'$'nin mertebesi 3'tür.

Sonsuz dihedral grupta, yani $\mathbb{Z}$'nin $x \mapsto \pm x + b$ dönüşümlerinin grubunda, merkez aşikârdır ve indeksi sonsuzdur. Komütatör alt grubu $x \mapsto x + 2b$ dönüşümlerinden oluşur ve sonsuzdur.

Teoremin karşıtı yanlıştır. $U$, $\mathbb{F}_p$ üzerinde yalnızca sonlu sayıda elemanı 0'dan farklı olan bütün sonsuz dizilerin uzayı olsun. $a \cdot b = \sum a_ib_i$ olsun. $U \times U \times \mathbb{F}_p$ kümesi üzerinde
$$
(a, b, c)(a', b', c') = (a + a',\ b + b',\ c + c' + a \cdot b')
$$
kuralı bir grup verir. $(a, b, c)$ ile $(a', b', c')$'nin komütatörü $(0, 0, a \cdot b' - a' \cdot b)$'dir. Demek ki $G'$'nin mertebesi $p$'dir. $a \ne 0$ ya da $b \ne 0$ olan bir eleman öbür elemanların hepsiyle değişmeli değildir, dolayısıyla merkez $0 \times 0 \times \mathbb{F}_p$'dir ve indeksi sonsuzdur.
:::

## Gauss lemması

Değişmeli bir grupta her alt grup merkezîdir, dolayısıyla transfer bir kuvvet dönüşümüdür. Tanım aynı dönüşümü düzeltmelerle hesaplar. İki hesap bir asal modülündeki tersinir elemanlar için yapıldığında sonuç, sayılar teorisinin iyi bilinen bir lemmasıdır.

::: proposition prop:tnsf-gauss (Gauss lemması) {lean="none: Mathlib has the statement as ZMod.gauss_lemma, with the Legendre symbol and without the transfer"}
$p$ tek sayı olan bir asal, $S = \{1, 2, \dots, (p-1)/2\}$ ve $a$, $p$'nin bölmediği bir tam sayı olsun. $m$, $as$'nin $p$ modülündeki kalanı $(p-1)/2$'den büyük olan $s \in S$ elemanlarının sayısı olsun. O zaman
$$
V_{\mathbb{F}_p^\times \to \{1, -1\}}(a) = a^{(p-1)/2} = (-1)^m \quad \text{şurada: } \mathbb{F}_p ,
$$ {#eq:tnsf-gauss}
ve $a$, ancak ve ancak $m$ çift sayı ise $p$ modülünde bir karedir.
:::

::: proof
$G = \mathbb{F}_p^\times$ ve $H = \{1, -1\}$ olsun. $H$'nin indeksi $(p-1)/2$'dir. Demek ki @thm:tnsf-center $V_{G \to H}(a) = a^{(p-1)/2}$ verir.

Şimdi tanımı kullanın. Her $\{s, -s\}$ yan kümesinin $S$'de tam olarak bir elemanı vardır, dolayısıyla $S$'nin elemanları temsilcilerdir. $s \in S$ için $s' \in S$ ve $h = \pm 1$ olmak üzere $as = s' \cdot h$ olur. Burada ancak ve ancak $as$'nin kalanı $S$'de değilse $h = -1$'dir. Düzeltmelerin çarpımı $(-1)^m$'dir.

Geriye, $a$'nın ancak ve ancak $a^{(p-1)/2} = 1$ ise bir kare olduğunu göstermek kalır. @prop:fab-field-cyclic gereğince $G$ grubunu, mertebesi $p - 1$ olan bir $w$ elemanı üretir. $a = w^k$ olsun. O zaman $a^{(p-1)/2} = w^{k(p-1)/2}$, ancak ve ancak $p - 1$, $k(p-1)/2$'yi bölüyorsa, yani $k$ çift sayı ise 1'dir. $p - 1$ çift sayı olduğundan $w^k$, ancak ve ancak $k$ çift sayı ise bir karedir.
:::

::: example ex:tnsf-gauss (7 modülünde 3 sayısı)
Temsilciler $S = \{1, 2, 3\}$'tür. 3'ün katları şunlardır:
$$
3 \cdot 1 = 3, \qquad 3 \cdot 2 = 6 = 1 \cdot (-1), \qquad 3 \cdot 3 = 9 = 2 .
$$
Üç düzeltmeden biri $-1$'dir, bkz. @fig:tnsf-gauss. Demek ki $m = 1$'dir ve 3, 7 modülünde bir kare değildir. Kuvvet de aynısını verir: 7 modülünde $3^3 = 27 = -1$'dir. $a = 2$ için katlar 2, 4 ve 6'dır. 4 ve 6 kalanları 3'ten büyüktür. Demek ki $m = 2$'dir ve 2 bir karedir. Gerçekten de $3^2 = 9 = 2$'dir.
:::

::: figure fig:tnsf-gauss {fig=a15-tnsf-gauss width=0.85}
7 modülündeki altı tersinir eleman, üç $\{s, -s\}$ çifti olarak. Her çiftin üstteki sayısı temsilcidir. Oklar temsilciler üzerinde 3 ile çarpmayı gösterir. İki ok bir temsilcide biter; kesikli ok ise alttaki 6 sayısında, $-1$ düzeltmesiyle biter.
:::

Yöntem genel bir asal için de işe yarar. $a = 2$ için $m$ sayısı, $2s > (p-1)/2$ olan $s \in S$ elemanlarını sayar. $p = 8k + 1$, $8k + 3$, $8k + 5$ ve $8k + 7$ için bu sayı sırasıyla $2k$, $2k + 1$, $2k + 1$ ve $2k + 2$'dir. Böylece ancak ve ancak $p$, 8 modülünde 1 ya da 7 ise çift sayıdır. Demek ki tek sayı olan asallar arasında 2, tam olarak bu $p$'ler için $p$ modülünde bir karedir.

::: check chk:tnsf-center
1. $D_4$'ün merkezinin mertebesi 2'dir. @thm:tnsf-center, $D_4$'ten merkezine hangi homomorfizmayı verir? $g \mapsto g^2$ de bir homomorfizma mıdır?
2. 5'in 11 modülünde bir kare olup olmadığına @prop:tnsf-gauss ile karar verin.
3. $|G : Z(G)| = 4$ olan bir $G$ grubu bulun. @thm:tnsf-schur, $G'$'nin elemanları hakkında ne söyler ve bunların mertebeleri nelerdir?
:::
