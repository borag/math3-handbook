---
title: "Soyut Jordan ayrışımı"
source: content/A9-lie-algebras/05-semisimple-weyl/02-ssla-jordan.md
source_hash: "859501b7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yarı basit bir $L$ Lie cebiri, hiçbir seçim gerektirmeyen bir modülle, adjoint modülle birlikte gelir. $\operatorname{ad} x$'i iki parçasına ayırır ve iki parçanın da $L$'nin elemanlarından geldiğini gösteririz.

## Bir türetmenin parçaları

::: lemma lem:ssla-derivation-parts (Bir türetmenin parçaları) {lean="none: needs the Jordan decomposition of a derivation as derivations; Mathlib does not state it"}
$L$, $\mathbb{C}$ üzerinde sonlu boyutlu bir Lie cebiri ve $D$, $L$'nin bir türetmesi olsun. $D = D_s + D_n$, $D$'nin $L$ üzerinde bir operatör olarak Jordan-Chevalley ayrışımı olsun. O zaman $D_s$ ve $D_n$, $L$'nin türetmeleridir.
:::

::: proof
$a \in \mathbb{C}$ için $L_a$, $D$'nin [[generalized-eigenspace|genelleştirilmiş özuzayı]], yani bir $k$ için $(D - a)^kx = 0$ olan $x \in L$'lerin uzayı olsun. $L$ uzayı $L_a$'ların direkt toplamıdır. Önce $D_s$'nin, $L_a$'yı $a$ ile çarpan operatör olduğunu kontrol edelim. $D_sx = ax$ ise $(D - a)x = D_nx$'tir. $D_n$, $D$ ile değişmeli olduğundan $(D - a)^kx = D_n^kx$ çıkar ve bu, büyük $k$ için $0$'dır. Demek ki $D_s$'nin $a$ için özuzayı $L_a$'nın içindedir. İki uzay ailesinin de direkt toplamı $L$'dir, dolayısıyla eşittirler.

Şimdi $x \in L_a$ ve $y \in L_b$ olsun. Türetme kuralı şunu verir:
$$ (D - a - b)[x, y] = [(D - a)x, y] + [x, (D - b)y] . $$
Bunu $k$ kez uygularız. Binom teoremindeki gibi, tümevarım adımında $\binom{k}{i} + \binom{k}{i-1} = \binom{k+1}{i}$ ile,
$$ (D - a - b)^k[x, y] = \sum_{i=0}^{k} \binom{k}{i} \left[(D - a)^ix, (D - b)^{k-i}y\right] . $$ {#eq:ssla-binomial}
Büyük $k$ için her terimde $(D - a)^ix = 0$ ya da $(D - b)^{k-i}y = 0$'dır. Demek ki $[x, y] \in L_{a+b}$'dir ve
$$ D_s[x, y] = (a + b)[x, y] = [D_sx, y] + [x, D_sy] . $$
İki taraf da $x$ ve $y$'ye göre çift doğrusaldır ve $L_a$ uzayları $L$'yi gerer. Demek ki $D_s$ bir türetmedir. Türetmeler bir vektör uzayı oluşturur, dolayısıyla $D_n = D - D_s$ de bir türetmedir.
:::

## $L$'deki ayrışım

::: theorem thm:ssla-abstract-jordan (Soyut Jordan ayrışımı) {lean="none: Mathlib has no abstract Jordan decomposition in a semisimple Lie algebra"}
$L$, $\mathbb{C}$ üzerinde yarı basit bir Lie cebiri ve $x \in L$ olsun. $L$'de şu özellikleri taşıyan biricik $x_s$ ve $x_n$ elemanları vardır:

1. $x = x_s + x_n$;
2. $\operatorname{ad} x_s$ köşegenleştirilebilir ve $\operatorname{ad} x_n$ nilpotenttir;
3. $[x_s, x_n] = 0$.

$y \in L$ ve $[x, y] = 0$ ise $[x_s, y] = [x_n, y] = 0$'dır.
:::

::: proof
$Z(L)$ merkezi değişmeli bir idealdir, dolayısıyla $0$'dır (@prop:nsol-no-abelian). Demek ki $x \mapsto \operatorname{ad} x$ dönüşümü birebirdir. @thm:kill-derivations-inner gereğince görüntüsü $\operatorname{Der} L$'nin tamamıdır.

$D = \operatorname{ad} x$ olsun. @lem:ssla-derivation-parts gereğince $D_s$ ve $D_n$ türetmelerdir. Demek ki biricik $x_s, x_n \in L$ için $D_s = \operatorname{ad} x_s$ ve $D_n = \operatorname{ad} x_n$'dir. $\operatorname{ad}(x_s + x_n) = \operatorname{ad} x$'ten 1. maddeyi elde ederiz. 2. madde, $D_s$ ve $D_n$'nin seçimi gereğince geçerlidir. Ayrıca $\operatorname{ad}[x_s, x_n] = [D_s, D_n] = 0$'dır, dolayısıyla $[x_s, x_n] = 0$'dır.

Teklik için, $x = s + n$ üç özelliği taşısın. O zaman $\operatorname{ad} x = \operatorname{ad} s + \operatorname{ad} n$, birbiriyle değişmeli olan köşegenleştirilebilir bir operatör ile nilpotent bir operatörün toplamıdır. @thm:minp-jordan-chevalley gereğince bu operatörler $D_s$ ve $D_n$'dir. $\operatorname{ad}$ birebir olduğundan $s = x_s$ ve $n = x_n$'dir.

Son olarak $[x, y] = 0$ olsun. O zaman $Dy = 0$'dır, dolayısıyla $y \in L_0$'dır ve $D_s$, $L_0$ üzerinde $0$'dır. Demek ki $[x_s, y] = D_sy = 0$ ve $[x_n, y] = Dy - D_sy = 0$'dır.
:::

::: definition def:ssla-abstract-jordan (Soyut Jordan ayrışımı) {lean="none: Mathlib has no abstract Jordan decomposition in a semisimple Lie algebra"}
$L$, $\mathbb{C}$ üzerinde yarı basit bir Lie cebiri ve $x \in L$ olsun. @thm:ssla-abstract-jordan teoremindeki $x = x_s + x_n$ eşitliğine $x$'in **soyut Jordan ayrışımı** (abstract Jordan decomposition) denir. $x_s$'ye $x$'in yarı basit parçası, $x_n$'ye $x$'in nilpotent parçası deriz.
:::

::: definition def:ssla-semisimple-element (Yarı basit eleman)
$L$, $\mathbb{C}$ üzerinde yarı basit bir Lie cebiri olsun. $\operatorname{ad} x$ köşegenleştirilebilir olduğunda bir $x \in L$ elemanına **Lie cebirinin yarı basit elemanı** (semisimple element of a Lie algebra) denir.
:::

::: lean def:ssla-semisimple-element
:::

Demek ki $x$, ancak ve ancak $x_n = 0$ ise yarı basittir. Ancak ve ancak $x_s = 0$ ise [[ad-nilpotent-element|ad-nilpotenttir]] (@def:nsol-ad-nilpotent). Yalnızca $x = 0$ ikisi birdendir: hem köşegenleştirilebilir hem nilpotent olan bir operatör $0$'dır ve $\operatorname{ad}$ birebirdir.

## Bir matrisin parçaları

$L$ matrislerden oluştuğunda $x$'in bir matris olarak da parçaları vardır. İki çifti karşılaştırırız.

$V$, $\mathbb{C}$ üzerinde sonlu boyutlu bir uzay ve $x = s + n$, $x \in \mathfrak{gl}(V)$'nin Jordan-Chevalley ayrışımı olsun. $V$'nin, $s = \operatorname{diag}(a_1, \dots, a_m)$ olan bir tabanını seçin. O zaman $[s, E_{ij}] = (a_i - a_j)E_{ij}$'dir, dolayısıyla $\operatorname{ad} s$, $\mathfrak{gl}(V)$ üzerinde köşegenleştirilebilirdir. $\operatorname{ad} n$ dönüşümü @lem:nsol-ad-of-nilpotent gereğince nilpotenttir. $[\operatorname{ad} s, \operatorname{ad} n] = \operatorname{ad}[s, n] = 0$ olduğundan ikisi birbiriyle değişmelidir. Demek ki $\mathfrak{gl}(V)$ üzerinde
$$ (\operatorname{ad} x)_s = \operatorname{ad} s, \qquad (\operatorname{ad} x)_n = \operatorname{ad} n . $$ {#eq:ssla-ad-parts}

Şimdi $L \subseteq \mathfrak{gl}(V)$ yarı basit ve $x \in L$ olsun. $s$ ve $n$, $L$'nin içindeyse $\operatorname{ad} s$ ve $\operatorname{ad} n$, $L$'yi kendi içine götürür. $L$ üzerinde de köşegenleştirilebilir ve nilpotent kalırlar. Demek ki @thm:ssla-abstract-jordan teoremindeki teklik gereğince $x_s = s$ ve $x_n = n$'dir. $L = \mathfrak{sl}_n$ için $s$ ve $n$'nin gerçekten $L$'nin içinde olduğunu Kısım 5.1'de gördük. Demek ki $\mathfrak{sl}_n$'de soyut ayrışım, matrislerin ayrışımıdır. Kısım 5.6 aynısını her yarı basit $L \subseteq \mathfrak{gl}(V)$ için ispatlar.

::: example ex:ssla-ad-sl3 (Kısım 5.1'deki matrisin adjoint dönüşümü)
@ex:ssla-sl3-parts örneğindeki $x = s + n$'yi alın. $s$ matrisi $\operatorname{diag}(1, 1, -2)$ ile eşleniktir ve eşlenik alma $\mathfrak{sl}_3$'ün bir otomorfizmasıdır. Demek ki $\operatorname{ad} s$'nin $\mathfrak{sl}_3$ üzerindeki özdeğerleri, $i \neq j$ için $a_i - a_j$ farkları ile izi $0$ olan köşegen matrisler için iki kez $0$'dır. Bu, ikişer kez $3$ ve $-3$, dört kez de $0$ verir. Özdeğerlerin sayılarının toplamı $8$'dir.

$n = E_{12}$ için $n^2 = 0$'dır, dolayısıyla $(\operatorname{ad} n)^3 = 0$'dır (@lem:nsol-ad-of-nilpotent). Ayrıca
$$ (\operatorname{ad} n)^2E_{21} = [E_{12}, E_{11} - E_{22}] = -2E_{12} \neq 0 . $$
Demek ki $\operatorname{ad} x$'in özdeğerleri $\operatorname{ad} s$'ninkilerle aynıdır ve $\operatorname{ad} x$ köşegenleştirilebilir değildir.
:::

::: example ex:ssla-sl2-parts ($\mathfrak{sl}_2$'deki parçalar)
@ex:ssla-sl2-types gereğince her $x \in \mathfrak{sl}_2(\mathbb{C})$ bir matris olarak köşegenleştirilebilirdir ya da nilpotenttir. Demek ki $\det x \neq 0$ olduğunda $x = x_s$, $\det x = 0$ olduğunda $x = x_n$'dir. Nilpotent $\alpha e + \beta h + \gamma f$ elemanları, $\beta^2 + \alpha\gamma = 0$ olanlardır; bunlar $\mathfrak{sl}_2$'de bir konidir. $x \mapsto x_s$ dönüşümü doğrusal değildir. Örneğin $e_s = f_s = 0$'dır, ama $(e + f)_s = e + f$'dir.
:::

Teorem yarı basit bir $L$ gerektirir. $1$ boyutlu $\mathbb{C}x$ cebirinde $\operatorname{ad}$, $0$'dır ve $x$'i göremez. Heisenberg cebirinde bütün $\operatorname{ad} x$'ler nilpotenttir ve $x_n$ biricik olmazdı, çünkü ona merkezin bir elemanını ekleyebilirdik.

::: check chk:ssla-jordan
1. $\mathfrak{sl}_2(\mathbb{C})$'de $h + e$'nin soyut Jordan ayrışımını bulun.
2. $L = L_1 \oplus L_2$, $\mathbb{C}$ üzerinde iki yarı basit idealin toplamı olsun ve $y \in L_1$ ve $z \in L_2$ olmak üzere $x = y + z$ olsun. $x_s$'yi $y$ ve $z$'nin parçalarıyla ifade edin.
3. $x \in L$ ve $a \in \mathbb{C}$ olsun. $(ax)_s$'yi bulun.
:::
