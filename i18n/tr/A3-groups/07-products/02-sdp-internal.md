---
title: İç direkt çarpımlar
source: content/A3-groups/07-products/02-sdp-internal.md
source_hash: "357e5eb2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir direkt çarpım dışarıdan kurulur: iki grup alırız ve ikililer oluştururuz. Çoğu zaman önce bir grup verilir ve soru, bu grubun iki alt grubunun direkt çarpımı olup olmadığıdır. $\mathbb{Z}/6$ içinde $H = \{0, 2, 4\}$ ve $K = \{0, 3\}$ alın. $\mathbb{Z}/6$'nın her elemanı, tek bir biçimde $h + k$ toplamı olarak yazılır:
$$ 0 = 0 + 0, \quad 1 = 4 + 3, \quad 2 = 2 + 0, \quad 3 = 0 + 3, \quad 4 = 4 + 0, \quad 5 = 2 + 3 . $$
Yani $\mathbb{Z}/6$, içeriden bakınca $H \times K \cong \mathbb{Z}/3 \times \mathbb{Z}/2$ gibi görünür. Bu kısım bunun koşullarını bulur.

## Tanım

::: definition def:sdp-internal-direct (İç direkt çarpım)
Aşağıdaki koşullar sağlanıyorsa $G$ grubuna, iki alt grubu $H$ ile $K$'nin **iç direkt çarpım**ı (internal direct product) denir:

1. $H$ ve $K$, $G$ içinde normaldir,
2. $H \cap K = \{e\}$ ve
3. $HK = G$, yani $G$'nin her elemanı $h \in H$ ve $k \in K$ olmak üzere bir $hk$ çarpımıdır.
:::

::: lean def:sdp-internal-direct
:::

@def:sdp-direct-product ile verilen $G \times H$ direkt çarpımı, $G \times \{e\}$ ve $\{e\} \times H$ alt gruplarının iç direkt çarpımıdır. İkisi de normaldir, bunu @sec:sdp-external kısmında gördük, yalnızca $(e, e)$ noktasında kesişirler ve $(g, e)(e, h) = (g, h)$ olur. Aşağıdaki teorem bunun karşıtını verir.

::: lemma lem:sdp-commute (Yalnızca birim elemanda kesişen normal alt gruplar)
$H$ ve $K$, $G$'nin $H \cap K = \{e\}$ olan normal alt grupları olsun. O zaman her $h \in H$ ve $k \in K$ için $hk = kh$ olur.
:::

::: proof
$c = h k h^{-1} k^{-1}$ komütatörünü alın. Onu $c = (h k h^{-1}) k^{-1}$ diye gruplayın. $K$ normal olduğu için $h k h^{-1} \in K$ olur, dolayısıyla $c \in K$ olur. Şimdi onu $c = h (k h^{-1} k^{-1})$ diye gruplayın. $H$ normal olduğu için $k h^{-1} k^{-1} \in H$ olur, dolayısıyla $c \in H$ olur. Böylece $c \in H \cap K = \{e\}$ ve $hk = kh$ bulunur.
:::

::: lean lem:sdp-commute
:::

::: theorem thm:sdp-internal-direct (İç ve dış direkt çarpımlar)
$G$, $H$ ve $K$'nin iç direkt çarpımı olsun. O zaman
$$ f \colon H \times K \to G, \qquad f(h, k) = hk $$
dönüşümü bir izomorfizmadır. $G$'nin her elemanı, $h \in H$ ve $k \in K$ olmak üzere tek bir biçimde $hk$ çarpımı olarak yazılır.
:::

::: proof
$f$ dönüşümü bir homomorfizmadır. @lem:sdp-commute gereğince $k_1$'i $h_2$'nin yanından geçirebiliriz:
$$ f(h_1, k_1) f(h_2, k_2) = h_1 k_1 h_2 k_2 = h_1 h_2 k_1 k_2 = f(h_1 h_2, k_1 k_2) . $$
$HK = G$ olduğu için dönüşüm örtendir. Çekirdeği, $hk = e$ olan ikililerin kümesidir, yani $h = k^{-1}$. Böyle bir eleman $H \cap K = \{e\}$ içinde yer alır, dolayısıyla $h = k = e$ olur ve $f$ birebirdir. Birebir örten bir homomorfizma bir izomorfizmadır. Çarpanların tekliği, $f$'nin birebir olmasıdır.
:::

::: lean thm:sdp-internal-direct
:::

Sonlu gruplarda üçüncü koşulun yerine bir sayım koyabiliriz. $H$ ve $K$ normal ve $H \cap K = \{e\}$ ise, çarpım formülü (@prop:cos-product-formula) gereğince $|HK| = |H| \cdot |K|$ olur. Yani ancak ve ancak $|H| \cdot |K| = |G|$ ise $HK = G$ olur.

Tanımdaki koşulların her biri gereklidir. $S_3$ içinde $A_3 = \langle (1\ 2\ 3) \rangle$ ve $K = \langle (1\ 2) \rangle$ alt grupları $\{e\}$ içinde kesişir ve $|A_3| \cdot |K| = 6$ olur, yani $A_3 K = S_3$. Ama $K$ normal değildir ve $S_3$ değişmeli değildir, bu yüzden $\mathbb{Z}/3 \times \mathbb{Z}/2$ ile izomorf değildir. Girişteki @fig:sdp-opening içindeki resmin sol paneli $\mathbb{Z}/3 \times \mathbb{Z}/2$'yi, sağ paneli $S_3$'ü gösterir. Sonraki kısım, $S_3$'e uyan bir çarpım bulur.

## Örnekler

::: example ex:sdp-internal (İç direkt çarpımlar)
1. @def:grp-klein-four içindeki Klein dörtlü grubu $V_4 = \{e, a, b, c\}$ değişmelidir, bu yüzden her alt grup normaldir. $\langle a \rangle$ ve $\langle b \rangle$ alt grupları $\{e\}$ içinde kesişir ve çarpımlarının $2 \cdot 2 = 4$ elemanı vardır. Yani $V_4 \cong \mathbb{Z}/2 \times \mathbb{Z}/2$. $\langle a \rangle$, $\langle c \rangle$ ikilisi de işe yarar, bu yüzden çarpanlar grup tarafından belirlenmez.
2. $\mathbb{Z}/6$ içinde $\{0, 2, 4\} \cong \mathbb{Z}/3$ ve $\{0, 3\} \cong \mathbb{Z}/2$ alt grupları $\{0\}$ içinde kesişir ve $3 \cdot 2 = 6$ olur. Bu, @thm:sdp-crt içindeki gibi yine $\mathbb{Z}/6 \cong \mathbb{Z}/3 \times \mathbb{Z}/2$ sonucudur.
3. $\mathbb{Z}/4$ devirli grubu, iki has alt grubunun iç direkt çarpımı değildir. Mertebesi 2 olan tek alt grubu $\{0, 2\}$'dir ve mertebesi 2 olan iki alt grubun $\{0\}$ içinde kesişmesi gerekirdi.
4. $G$, mertebesi $mn$ ve $\gcd(m, n) = 1$ olan değişmeli bir grup olsun. $H = \{g : g^m = e\}$ ve $K = \{g : g^n = e\}$ alın. O zaman $G$, $H$ ve $K$'nin iç direkt çarpımıdır (@exr:sdp-coprime-split). Bölüm 8 bu ayrışımdan başlar.
:::

## Altıgen

Düzgün altıgenin dihedral grubu $D_6$'nın 12 elemanı vardır: $e, r, \dots, r^5$ dönmeleri ve $s, rs, \dots, r^5 s$ yansımaları (@thm:grp-dihedral-elements). İçinde iki normal alt grup buluruz.

Yarım dönüş $r^3$ her elemanla değişmelidir. Dönmelerle değişmelidir ve @prop:grp-dihedral-relations içindeki $s r^k = r^{-k} s$ kuralı ile, $r^6 = e$ olduğundan, $s r^3 = r^{-3} s = r^3 s$ olur. Yani $K = \{e, r^3\}$, mertebesi 2 olan bir normal alt gruptur.

$H = \{e, r^2, r^4, s, r^2 s, r^4 s\}$ olsun. $120$ ve $240$ derecelik dönmeler ile $H$ içindeki üç yansıma, $p_1, p_3, p_5$ köşelerinin oluşturduğu üçgeni kendi üzerine taşır. Yani $H$ bu üçgenin $D_3$ grubudur ve üç köşe üzerindeki etkisiyle $D_3 \cong S_3$ olur. $H$ alt grubunun $D_6$ içindeki indeksi 2'dir, bu yüzden @prop:hom-index-two gereğince normaldir. Son olarak $r^3 \notin H$ olduğundan $H \cap K = \{e\}$ olur ve $|H| \cdot |K| = 12$ olur.

::: proposition prop:sdp-hexagon (Altıgenin grubu)
$D_6 \cong S_3 \times \mathbb{Z}/2$. $S_3$ çarpanı $p_1 p_3 p_5$ üçgeninin grubudur ve $\mathbb{Z}/2$ çarpanı yarım dönüşle üretilir.
:::

İspat, yukarıdaki sayımın @thm:sdp-internal-direct ile birleşmesidir. Aynı yöntem, $n = 2m$ ve $m$ tek sayı olan $D_n$ için de işe yarar (@exr:sdp-dihedral-product). $D_4$ için işe yaramaz. $D_4$ içinde mertebesi 4 olan her alt grup $r^2$ yarım dönüşünü içerir ve mertebesi 2 olan tek normal alt grup $\{e, r^2\}$'dir. Aslında $D_4$, hiçbir iki has alt grubunun direkt çarpımı değildir (@chk:sdp-internal).

::: check chk:sdp-internal
1. $\mathbb{Z}/12$ içinde $\langle 4 \rangle$ ve $\langle 3 \rangle$ alt gruplarının bir iç direkt çarpım verdiğini gösterin. Bu, devirli grupların hangi çarpımıdır?
2. $U(8) = \{1, 3, 5, 7\}$ grubunu, mertebesi 2 olan iki alt grubun iç direkt çarpımı olarak yazın.
3. $D_4$'ün, mertebesi 4 olan hiçbir $H$ ve mertebesi 2 olan hiçbir $K$ grubu için $H \times K$ ile neden izomorf olmadığını açıklayın.
:::
