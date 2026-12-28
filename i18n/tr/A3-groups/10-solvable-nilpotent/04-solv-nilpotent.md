---
title: Nilpotent gruplar
source: content/A3-groups/10-solvable-nilpotent/04-solv-nilpotent.md
source_hash: "b372bcc4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kuaterniyon grubu $Q_8$'de merkez $Z = \{1, -1\}$'dir ve her komütatör $Z$ içinde yer alır (@sec:hom-abelianization). Bu yüzden
$$ Q_8 \supseteq \{1, -1\} \supseteq \{1\} $$
zincirinin çarpanları, çözülebilir bir grupta olduğu gibi değişmelidir, ama zincirde bundan fazlası vardır. Her katman merkezîdir: bir katmandaki bir eleman, bir alttaki katmanın bir elemanı farkıyla, her elemanla değişmelidir. $x$'i soldan ya da sağdan $i$ ile çarpmak bir işaret farkıyla aynı sonucu verir ve işaret $Z$ içindedir. Böyle bir zinciri olan gruplar değişmeliye yakındır. @fig:solv-central-q8 içindeki resim $Q_8$ için zinciri gösterir.

::: figure fig:solv-central-q8 {fig=a3-solv-central-q8 width=0.85}
$Q_8$'in merkezî serisi. İçteki disk, aynı zamanda komütatör alt grubu da olan $Z = \{1, -1\}$ merkezidir. Dıştaki halka $\pm i, \pm j, \pm k$ olmak üzere altı elemanı içerir. $Q_8/Z$ bölüm grubu Klein grubudur ve iki katman da merkezîdir.
:::

## Merkezî seri

$G$'nin $H$ ve $K$ alt grupları için $[H, K]$, $h \in H$ ve $k \in K$ olmak üzere $[h, k]$ komütatörleriyle üretilen alt grup olsun. $[h, k]^{-1} = [k, h]$ olduğundan $[H, K] = [K, H]$ olur ve $[G, G] = G'$ olur.

::: definition def:solv-central-series (Merkezî seri)
$G$ grubunun merkezî serisi, $G$'nin normal alt gruplarından oluşan
$$ G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_n = \{e\} $$
zinciridir ve her $i$ için $[G, G_i] \subseteq G_{i+1}$ koşulunu sağlar.
:::

::: lean def:solv-central-series
:::

Bu koşul, $G_i/G_{i+1}$'in $G/G_{i+1}$'in merkezinde yer aldığını söyler. Gerçekten, $x \in G$ ve $y \in G_i$ için $xG_{i+1}$ ve $yG_{i+1}$ yan kümeleri ancak ve ancak $[x, y] \in G_{i+1}$ olduğunda birbiriyle değişmelidir. Özellikle her $G_i/G_{i+1}$ çarpanı değişmelidir.

::: definition def:solv-nilpotent (Nilpotent grup)
Bir $G$ grubunun bir merkezî serisi varsa bu gruba **nilpotent grup** (nilpotent group) denir.
:::

::: lean def:solv-nilpotent
:::

Değişmeli bir $G$ grubu, $G \supseteq \{e\}$ merkezî serisiyle nilpotenttir. Yukarıdaki zincir $Q_8$'in nilpotent olduğunu gösterir. Aynısı $D_4$ için de geçerlidir: merkezi ve komütatör alt grubu ikisi de $\{e, r^2\}$'dir ve $D_4 \supseteq \{e, r^2\} \supseteq \{e\}$ bir merkezî seridir.

::: proposition prop:solv-nilpotent-solvable (Nilpotent gruplar çözülebilirdir)
Her nilpotent grup çözülebilirdir.
:::

::: proof
Bir merkezî seri $G$'nin normal alt gruplarından oluşur, bu yüzden her $G_{i+1}$, $G_i$ içinde normaldir ve seri bir alt normal seridir. Yukarıda gördüğümüz gibi çarpanları değişmelidir.
:::

::: lean prop:solv-nilpotent-solvable
:::

Karşıtı doğru değildir. $S_3$'ün merkezi $\{e\}$'dir, bu yüzden $S_3$'ün bir merkezî serisinin hiçbir katmanı $\{e\}$'den başlayamaz: sondaki aşikâr olmayan $G_{n-1}$ terimi $[G, G_{n-1}] = \{e\}$ koşulunu sağlardı ve dolayısıyla merkezde yer alırdı. Demek ki $S_3$ çözülebilirdir ama nilpotent değildir.

## Alt ve üst merkezî seriler

Çözülebilir gruplarda olduğu gibi, aramayı sizin yerinize iki seri yapar. Biri $G$'den aşağı iner, öbürü $\{e\}$'den yukarı çıkar.

::: definition def:solv-lower-central (Alt merkezî seri)
$G$ bir grup olsun. $\gamma_1(G) = G$ ve $\gamma_{i+1}(G) = [G, \gamma_i(G)]$ olsun. $\gamma_1(G) \supseteq \gamma_2(G) \supseteq \dots$ zincirine $G$'nin **alt merkezî seri**si (lower central series) denir.
:::

::: lean def:solv-lower-central
:::

$\gamma_i(G)$ için $\gamma_i$ yazarız. Böylece $\gamma_2 = G'$ olur. Her $\gamma_i$, @lem:solv-derived-normal ispatındaki gibi $G$ içinde normaldir: bir otomorfizma, $y \in \gamma_i$ olmak üzere $[x, y]$'yi, $\varphi(y) \in \gamma_i$ olmak üzere $[\varphi(x), \varphi(y)]$'ye götürür. Zincir aşağı iner, çünkü $x \in G$ ve $y \in \gamma_i$ için $[x, y] = (xyx^{-1})y^{-1}$ komütatörü $\gamma_i$ içindedir.

::: definition def:solv-upper-central (Üst merkezî seri)
$G$ bir grup olsun. $Z_0 = \{e\}$ olsun ve şunu tanımlayın:
$$ Z_{i+1} = \{ x \in G : [x, y] \in Z_i \text{, şu değerlerin her biri için: } y \in G \}. $$
$Z_0 \subseteq Z_1 \subseteq Z_2 \subseteq \dots$ zincirine $G$'nin **üst merkezî seri**si (upper central series) denir.
:::

::: lean def:solv-upper-central
:::

Böylece $Z_1 = Z(G)$ merkezdir. Genel olarak $Z_{i+1}/Z_i$, $G/Z_i$'nin merkezidir, çünkü $xZ_i$ ancak ve ancak her $y$ için $[x, y] \in Z_i$ olduğunda her $yZ_i$ ile değişmelidir. Karşılık teoremine (@thm:hom-correspondence) göre $Z_{i+1}$, $G$'nin normal bir alt grubudur. Alt seri aşağı inmenin en hızlı yoludur, üst seri ise yukarı çıkmanın en hızlı yoludur.

::: proposition prop:solv-lower-upper (İki seri ve herhangi bir merkezî seri)
$G = G_0 \supseteq G_1 \supseteq \dots \supseteq G_n = \{e\}$ bir merkezî seri olsun. O zaman $0 \leq i \leq n$ için $\gamma_{i+1} \subseteq G_i$ ve $G_{n-i} \subseteq Z_i$ olur. Ayrıca her $c \geq 0$ için ancak ve ancak $Z_c = G$ ise $\gamma_{c+1} = \{e\}$ olur.
:::

::: proof
Önce $\gamma_1 = G = G_0$ olur. $\gamma_{i+1} \subseteq G_i$ ise $\gamma_{i+2} = [G, \gamma_{i+1}] \subseteq [G, G_i] \subseteq G_{i+1}$ olur. Bu, ilk kapsamayı tümevarımla ispatlar.

Sonra $G_n = \{e\} = Z_0$ olur. $G_{n-i} \subseteq Z_i$ olduğunu varsayalım ve $x \in G_{n-i-1}$ alalım. Her $y \in G$ için $[x, y] \in [G_{n-i-1}, G] \subseteq G_{n-i} \subseteq Z_i$ olur. Böylece $x \in Z_{i+1}$ ve $G_{n-i-1} \subseteq Z_{i+1}$ olur.

$\gamma_{c+1} = \{e\}$ olsun. $[G, \gamma_i] = \gamma_{i+1}$ olduğundan $\gamma_1 \supseteq \dots \supseteq \gamma_{c+1}$ zinciri $n = c$ olan bir merkezî seridir. $i = c$ için ikinci kapsama $G = \gamma_1 \subseteq Z_c$ verir. Tersine, $Z_c = G$ olsun. $Z_{i+1}$'in tanımına göre $[G, Z_{i+1}] \subseteq Z_i$ olduğundan $G = Z_c \supseteq Z_{c-1} \supseteq \dots \supseteq Z_0 = \{e\}$ zinciri bir merkezî seridir. $i = c$ için ilk kapsama $\gamma_{c+1} \subseteq Z_0 = \{e\}$ verir.
:::

::: lean prop:solv-lower-upper
:::

Demek ki bir grup ancak ve ancak alt merkezî serisi $\{e\}$'ye ulaşıyorsa nilpotenttir, yine ancak ve ancak üst merkezî serisi $G$'ye ulaşıyorsa nilpotenttir. İkisi de aynı sayıda adım atar.

::: definition def:solv-class (Nilpotentlik sınıfı)
Nilpotent bir $G$ grubunun **nilpotentlik sınıfı** (nilpotency class), $\gamma_{c+1} = \{e\}$ olan, ya da aynı şekilde $Z_c = G$ olan en küçük $c \geq 0$ sayısıdır.
:::

::: lean def:solv-class
:::

Aşikâr grubun sınıfı 0'dır, aşikâr olmayan bir değişmeli grubun sınıfı 1'dir. $Q_8$ ve $D_4$ gruplarının sınıfı 2'dir. İki serinin uzunluğu aynı olabilir ve yine de terim terim farklı olabilir. @fig:solv-upper-lower bunları mertebesi 16 olan iki grup için karşılaştırır. Düzgün sekizgenin simetrileri olan $D_8$'de aynı alt grupları kullanırlar. $\mathbb{Z}/2 \times D_4$'te $Z_1 = \mathbb{Z}/2 \times \{e, r^2\}$ merkezinin mertebesi 4'tür, $\gamma_2 = \{0\} \times \{e, r^2\}$'nin mertebesi ise 2'dir.

::: figure fig:solv-upper-lower {fig=a3-solv-upper-lower width=0.9}
Mertebesi 16 olan iki grup için $\gamma_i$ alt merkezî serisinin ve $Z_i$ üst merkezî serisinin terimlerinin mertebeleri. Solda $D_8$: iki seri de aynı alt gruplarda 16, 4, 2, 1 mertebelerinden geçer. Sağda $\mathbb{Z}/2 \times D_4$: ikisinin de uzunluğu 2'dir ama $\gamma_2$'nin mertebesi 2, $Z_1$'in mertebesi 4'tür.
:::

## Heisenberg grubu

$p$ bir asal olsun. $p$ modülünde Heisenberg grubu, matris çarpımı altında
$$ \begin{pmatrix} 1 & a & b \\ 0 & 1 & c \\ 0 & 0 & 1 \end{pmatrix}, \qquad a, b, c \in \mathbb{Z}/p, $$
matrislerinin $H_p$ grubudur. Bu matris için $(a, b, c)$ yazın. İki matrisin çarpımı şudur:
$$ (a, b, c)(a', b', c') = (a + a', \; b + b' + ac', \; c + c'). $$ {#eq:solv-heisenberg}
Böylece $H_p$'nin $p^3$ elemanı vardır. $x = (a, b, c)$ ve $y = (a', b', c')$ için $xy$ ve $yx$ çarpımları yalnızca ortadaki elemanda, $ac' - a'c$ kadar farklıdır. $(0, b, 0)$ elemanları her elemanla değişmelidir ve onlarla çarpmak ortadaki elemana ekleme yapar. Bu yüzden
$$ [x, y] = (0, \; ac' - a'c, \; 0). $$
Merkez $Z = \{(0, b, 0)\}$'dır: $a \neq 0$ olan bir $(a, b, c)$ elemanı $(0, 0, 1)$ ile değişmeli değildir, $c \neq 0$ olan bir eleman ise $(1, 0, 0)$ ile değişmeli değildir. Her komütatör $Z$ içindedir ve $[(1, 0, 0), (0, 0, 1)] = (0, 1, 0)$ elemanı $Z$'yi üretir. Böylece $\gamma_2 = Z$ ve $\gamma_3 = [H_p, Z] = \{e\}$ olur. Heisenberg grubunun sınıfı her $p$ asalı için 2'dir. @fig:solv-heisenberg, $H_3$'ü merkezi üzerinde katmanlar hâlinde çizer.

::: figure fig:solv-heisenberg {fig=a3-solv-heisenberg width=0.85}
Mertebesi 27 olan $H_3$ Heisenberg grubu. $3 \times 3$ ızgaranın $(a, c)$ hücresi, $b = 0, 1, 2$ için $(a, b, c)$ elemanlarını içerir ve bunlar merkezin bir yan kümesini oluşturur. Gölgeli hücre $Z = H_3'$ merkezidir ve ızgaranın kendisi $H_3/Z \cong (\mathbb{Z}/3)^2$ bölüm grubudur.
:::

## Dihedral gruplar ve p-grupları

$srs^{-1} = r^{-1}$ olan $D_n$'de iki hesap, bir dönmeyle komütatörleri verir:
$$ [r^j, s] = r^j \, s r^{-j} s^{-1} = r^{2j}, \qquad [r^j s, r^t] = r^j s r^t s^{-1} r^{-j} r^{-t} = r^{-2t}, $$
ve dönmeler birbirleriyle değişmelidir. İki yansıma $[r^j s, r^t s] = (r^{j-t})^2 = r^{2(j-t)}$ verir, çünkü $r^j s \, r^t s = r^{j-t}$ olur ve her yansıma kendi tersidir. Böylece $\gamma_2 = \langle r^2 \rangle$ olur ve tümevarımla $i \geq 1$ için $\gamma_{i+1} = \langle r^{2^i} \rangle$ olur: $G$'nin elemanlarının $r^{2^{i-1}}$'nin kuvvetleriyle komütatörleri, $r^{2^i}$'nin kuvvetleridir.

::: example ex:solv-dihedral (Nilpotent dihedral gruplar)
$n = 2^k$ olsun. O zaman $\gamma_{k+1} = \langle r^{2^k} \rangle = \{e\}$ ve $\gamma_k = \langle r^{2^{k-1}} \rangle \neq \{e\}$ olur, yani $D_{2^k}$ sınıfı $k$ olan nilpotent bir gruptur. $D_8$ için bu, @fig:solv-upper-lower içindeki $16, 4, 2, 1$ mertebelerini verir.

Şimdi $n = 2^a m$ olsun ve $m > 1$ tek sayı olsun. Mertebesi $n$ olan $\langle r \rangle$ devirli grubunda $\langle r^{2^i} \rangle$ alt grubunun mertebesi $n / \gcd(n, 2^i)$'dir ve bu en az $m$'dir. Böylece her $i$ için $\gamma_i \neq \{e\}$ olur ve $D_n$ nilpotent değildir. $D_6$'nın alt merkezî serisi $D_6 \supseteq \langle r^2 \rangle$ olup mertebeleri $12, 3$'tür ve sonra mertebe 3'te kalır. Demek ki $D_n$ ancak ve ancak $n$ 2'nin bir kuvveti olduğunda nilpotenttir.
:::

$D_{2^k}$ grupları 2-gruplarıdır. Mertebesi bir asalın kuvveti olan her grup, merkezle yapılan kısa bir akıl yürütmeyle nilpotenttir.

::: proposition prop:solv-p-group-nilpotent (p-grupları nilpotenttir)
Her sonlu $p$-grubu nilpotenttir.
:::

::: proof
$G$ mertebesi $p^n$ olan bir grup olsun. $Z_i \neq G$ olsun. O zaman $G/Z_i$ birden fazla elemanı olan bir $p$-grubudur, bu yüzden merkezi $Z_{i+1}/Z_i$ aşikâr değildir (@prop:act-p-group-center) ve $Z_{i+1} \supsetneq Z_i$ olur. Üst merkezî seri $G$'ye ulaşana kadar kesin olarak büyür ve $G$ sonlu olduğundan bir $c$ için $Z_c = G$ olur.
:::

::: lean prop:solv-p-group-nilpotent
:::

İspat sınıfı da sınırlar. $|G| = p^n$ ve $n \geq 2$ olsun ve $G$'nin sınıfı $c \geq 2$ olsun. $G/Z_{c-1}$ bölüm grubu, $G/Z_{c-2}$'nin kendi merkezine göre bölüm grubudur. Bu grup devirli olsaydı $G/Z_{c-2}$ değişmeli olurdu (@exr:hom-center-cyclic-quotient) ve $Z_{c-1}$ bütün $G$ olurdu. Demek ki $G/Z_{c-1}$'in mertebesi en az $p^2$'dir ve altındaki $c - 1$ adımın her birinin indeksi en az $p$'dir. Dolayısıyla $c \leq n - 1$ olur.

::: check chk:solv-nilpotent
1. $D_4$'ün alt ve üst merkezî serilerini bulun.
2. $S_4$ için $\gamma_2$ ve $\gamma_3$'ü bulun. $S_4$ nilpotent midir?
3. Düzgün 16-genin simetri grubu $D_{16}$'nın sınıfı kaçtır?
:::
