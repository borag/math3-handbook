---
title: Hangi alt gruplar var olmak zorundadır?
source: content/A15-finite-group-theory/03-schur-zassenhaus-hall/01-schz-opening.md
source_hash: "ac3f717a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Lagrange teoremi gereğince bir alt grubun mertebesi grubun mertebesini böler. Karşıtı yanlıştır. $A_5$ alterne grubunun mertebesi 60'tır ve mertebeleri 1, 2, 3, 4, 5, 6, 10, 12 ve 60 olan alt grupları vardır. 15, 20 ve 30 bölenleri eksiktir. Sylow teoremi 3, 4 ve 5'in neden listede olduğunu açıklar. Bu sayılar, 60'taki asalların tam kuvvetleridir. Ama teorem, böyle iki kuvvetin çarpımları olan 12, 15 ve 20 hakkında bir şey söylemez.

Şimdi mertebesi 60 olan başka bir grup alın: bir üçgenin ve bir beşgenin simetri gruplarının çarpımı olan $S_3 \times D_5$. Bu grupta hepsi vardır: beşgenin bir $s$ yansıması için mertebesi 12 olan $S_3 \times \langle s \rangle$, mertebesi 15 olan $\mathbb{Z}/3 \times \mathbb{Z}/5$ ve üçgenin bir $t$ yansıması için mertebesi 20 olan $\langle t \rangle \times D_5$. @fig:schz-opening iki grubu karşılaştırır.

Aradaki fark, $S_3 \times D_5$'in [[solvable-group|çözülebilir]] olması, $A_5$'in ise olmamasıdır. Bu bölüm, bütün gruplar bir asal karşısında nasıl davranıyorsa çözülebilir grupların da asal kümeleri karşısında öyle davrandığını gösterir. Dahası, bir grubu çözülebilir yapan bu davranıştır.

## Asal kümeleri

$\pi$ bir asallar kümesi, $\pi'$ de öbür bütün asalların kümesi olsun. Bütün asal bölenleri $\pi$'de olan bir pozitif tam sayıya *$\pi$-sayısı* denir. Yani 1, her $\pi$ için bir $\pi$-sayısıdır. Bir *$\pi$-grubu*, mertebesi bir $\pi$-sayısı olan bir gruptur. $\pi = \{p\}$ için bu bir [[p-group]] olur ve $\{p\}'$ yerine $p'$ yazarız. Ortak asal böleni olmayan iki pozitif tam sayıya *aralarında asal* denir.

Bu bölümün ispatları mertebeleri tekrar tekrar sayar. İki lemma, bunun için gerekenleri bir araya toplar.

::: lemma lem:schz-dedekind (Dedekind kuralı) {lean="none: Mathlib has it as the modular law of the lattice of subgroups"}
$A$, $B$ ve $C$, $G$'nin $A \le C$ olan alt grupları olsun. O zaman $AB \cap C = A(B \cap C)$ olur.
:::

::: proof
Sağ taraf hem $AB$'nin hem de $C$'nin içindedir. Tersine $c \in C$, $a \in A$ ve $b \in B$ olmak üzere $c = ab$ olsun. O zaman $b = a^{-1}c \in C$, dolayısıyla $c \in A(B \cap C)$ olur.
:::

::: lemma lem:schz-coprime-index (Aralarında asal mertebeler ve indeksler) {lean="none: small counting facts, Mathlib has parts of them under several names"}
$H$, $K$ ve $N$, sonlu bir $G$ grubunun alt grupları olsun.

1. $|H|$ ile $|K|$ aralarında asalsa $H \cap K = 1$ ve $|HK| = |H|\,|K|$ olur.
2. $|G : H|$ ile $|G : K|$ aralarında asalsa $G = HK$ ve $|G : H \cap K| = |G : H|\,|G : K|$ olur.
3. $N$ normal olsun ve $|N|$ ile $|G : N|$ aralarında asal olsun. O zaman $N$, $G$'nin mertebesi $|N|$'yi bölen her alt grubunu içerir. Bir $H$ alt grubu ancak ve ancak $|H| = |G : N|$ ise $N$'nin bir tümleyenidir.
:::

::: proof
$|HK| = |H|\,|K|/|H \cap K|$ çarpım formülünü kullanıyoruz, bkz. @eq:cos-product-formula.

1. $H \cap K$'nin mertebesi $|H|$'yi ve $|K|$'yi böler, dolayısıyla 1'dir.
2. $|G : H \cap K|$ indeksi, $|G : H|$'nin ve $|G : K|$'nin bir katıdır, dolayısıyla çarpımlarının da bir katıdır. Demek ki $|H \cap K| \le |H|\,|K|/|G|$ olur. Çarpım formülü $|HK| \ge |G|$ verir. Demek ki $HK = G$ olur ve her yerde eşitlik geçerlidir.
3. $U \le G$ olsun ve $|U|$, $|N|$'yi bölsün. $U$'nun $G/N$ içindeki görüntüsünün mertebesi $|N|$'yi ve $|G : N|$'yi böler. Demek ki görüntü aşikârdır ve $U \le N$ olur. $H$ bir tümleyen ise $H \cong G/N$ grubunun mertebesi $|G : N|$'dir. Tersine $|H| = |G : N|$ ise 1. madde gereğince $N \cap H = 1$ ve $|NH| = |G|$ olur.
:::

Madde 3, böyle bir $N$'nin bir tümleyeninin, mertebesi doğru olan bir alt grup olduğunu söyler, daha fazlasını değil. Böyle bir alt grubun var olduğunu söylemez.

::: example ex:schz-no-fifteen ($A_5$'in eksik mertebeleri)
$H \le A_5$ alt grubunun indeksi 3 ya da 4 olsun. $H$'nin yan kümeleri üzerindeki etki, $A_5$'ten $S_3$'e ya da $S_4$'e bir homomorfizmadır (@prop:act-coset-action). Bu homomorfizma aşikâr değildir, çünkü etki geçişlidir. $A_5$ basit olduğundan çekirdek 1'dir. Ama 60, $|S_4| = 24$'ten büyüktür. Demek ki $A_5$'in mertebesi 20 ya da 15 olan bir alt grubu yoktur. İndeksi 2 olan bir alt grup normal olurdu, dolayısıyla mertebesi 30 olan bir alt grup da yoktur.
:::

Kısımlar, tek bir normal alt gruptan bütün asal kümelerine doğru ilerler. Kısım 3.2 ve 3.3, $|N|$ ile $|G : N|$ aralarında asalken $N$'nin bir tümleyenini bulur. Kısım 3.4 bunu otomorfizma grupları için bir araca dönüştürür. Kısım 3.5-3.7 çözülebilir grupları, Kısım 3.8 ise nilpotent gruplarla çözülebilir gruplar arasındaki bir sınıfı ele alır. Kısım 3.9 hesap yapar.

::: check chk:schz-opening
1. 168'in hangi $d$ bölenleri için $d$ ile $168/d$ aralarında asaldır?
2. Mertebesi 60 olan bir grubun mertebesi 12 olan bir $H$ alt grubu ve mertebesi 20 olan bir $K$ alt grubu vardır. $|H \cap K|$ sayısını ve $HK$'yi bulun.
3. $N \trianglelefteq G$ olsun ve $|N|$ ile $|G : N|$ aralarında asal olsun. $N$'nin, $x^{|N|} = 1$ olan bütün $x \in G$ elemanlarının kümesi olduğunu gösterin.
:::
