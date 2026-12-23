---
title: "Düz ve yerel serbest"
source: content/A7-commutative-algebra/12-flatness/04-flt-local.md
source_hash: "df2bf2c0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Rankı $r$ olan serbest bir modül, $\operatorname{Spec} A$'nın her noktası üzerine boyutu $r$ olan aynı vektör uzayını, yani $A^r \otimes_A k(\mathfrak{p}) = k(\mathfrak{p})^r$'yi koyar (@fig:flt-local). Sonlu sunumlu düz bir modülün her noktanın yakınında böyle göründüğünü gösteririz.

::: figure fig:flt-local {fig=a7-flt-local width=0.9}
Solda: $A = \mathbb{Z}$ üzerinde, her asal üzerindeki lifinin boyutu $2$ olan $A^2$ serbest modülü. Sağda: $\mathbb{Z} \oplus \mathbb{Z}/3$ modülü; lifinin boyutu, $2$ olduğu $(3)$ dışında, $1$'dir. Bu modül düz değildir.
:::

::: proposition prop:flt-local (Düzlük yereldir)
Bir $M$ $A$-modülü için aşağıdakiler denktir.

1. $M$, $A$ üzerinde düzdür.
2. Her $\mathfrak{p}$ asalı için $M_{\mathfrak{p}}$, $A_{\mathfrak{p}}$ üzerinde düzdür.
3. Her $\mathfrak{m}$ maksimal ideali için $M_{\mathfrak{m}}$, $A_{\mathfrak{m}}$ üzerinde düzdür.
:::

::: lean prop:flt-local
:::

İspat @exr:flt-local alıştırmasındadır. İki olguya dayanır. Bir $N$ $A_{\mathfrak{p}}$-modülü için $N \otimes_{A_{\mathfrak{p}}} M_{\mathfrak{p}} \cong N \otimes_A M$'dir ve bir dönüşüm, her maksimal idealde birebir olur olmaz birebirdir (@prop:lclz-exact-local).

## Bir yerel halka üzerinde düz modüller

::: theorem thm:flt-local-free (Bir yerel halka üzerinde sonlu üreteçli düz modüller serbesttir)
$(A, \mathfrak{m})$ bir yerel halka ve $M$ sonlu üreteçli düz bir $A$-modülü olsun. O zaman $M$ serbesttir ve $M$'nin her minimal üreteç kümesi bir tabandır. Özel olarak, bir yerel halka üzerinde her sonlu sunumlu düz modül serbesttir.
:::

::: proof
$x_1, \dots, x_n$ minimal bir üreteç kümesi olsun. A6, @prop:jrad-minimal-generators gereğince bunun görüntüsü $M/\mathfrak{m}M$'nin $A/\mathfrak{m}$ üzerinde bir tabanıdır. $\sum_i a_i x_i = 0$ olsun. @thm:flt-equational gereğince bu bağıntı aşikârdır, dolayısıyla matris biçiminde $aB = 0$ olmak üzere $x = By$'dir. $x_i$'ler $M$'yi üretir, dolayısıyla $A$ üzerinde bir $C$ matrisi için $y = Cx$ ve $x = BCx$ olur. $\mathfrak{m}$ modülünde $x$'in elemanları doğrusal bağımsızdır, dolayısıyla $BC$ birim matrise indirgenir. O hâlde $\det(BC) \equiv 1 \pmod{\mathfrak{m}}$ tersinirdir ve $BC$ tersinir bir matristir. $a(BC) = (aB)C = 0$'dan $a = 0$ elde ederiz. Demek ki $x_i$'ler doğrusal bağımsızdır ve bir taban oluşturur.
:::

::: lean thm:flt-local-free
:::

Modülün sonlu üreteçli olması gerekir. $\mathbb{Z}_{(p)}$-modülü $\mathbb{Q}$ düzdür ve serbest değildir: herhangi iki elemanı doğrusal bağımlıdır ve tek bir elemanla üretilmez.

## Sonlu sunumlu düz modüller

Bir $M$ modülü için, $m$ ve $n$ sonlu olmak üzere bir $A^m \to A^n \to M \to 0$ tam dizisi varsa $M$ sonlu sunumludur. Bir Noether halkası üzerinde her sonlu üreteçli modül sonlu sunumludur.

::: definition def:flt-locally-free (Yerel serbest modül)
Her $\mathfrak{p}$ asalı için $M_{\mathfrak{p}}$ serbest bir $A_{\mathfrak{p}}$-modülü ise $M$ $A$-modülüne **yerel serbest modül** (locally free module) denir. Her $\mathfrak{p}$ asalı için $M_{\mathfrak{p}} \cong A_{\mathfrak{p}}^r$ ise $M$, rankı $r$ olan yerel serbest bir modüldür.
:::

::: lean def:flt-locally-free
:::

$\mathfrak{m}$ maksimal idealleri için $M_{\mathfrak{m}}$'nin serbest olduğunu bilmek yeter, çünkü $\mathfrak{p} \subseteq \mathfrak{m}$ iken $M_{\mathfrak{p}}$, $M_{\mathfrak{m}}$'nin bir yerelleştirmesidir.

::: proposition prop:flt-projective (Düz, projektif ve yerel serbest)
Sonlu sunumlu bir $M$ $A$-modülü için aşağıdakiler denktir.

1. $M$ düzdür.
2. $M$ projektiftir.
3. $M$ yerel serbesttir.

$r \ge 0$ olsun ve $\operatorname{Fitt}_{-1}(M) = 0$ koyun. Sonlu üreteçli bir $M$ $A$-modülü ancak ve ancak $\operatorname{Fitt}_r(M) = A$ ve $\operatorname{Fitt}_{r - 1}(M) = 0$ ise rankı $r$ olan yerel serbest bir modüldür.
:::

::: proof
*1, 2'yi gerektirir.* $x = (x_i)$ üreteçlerin bir sütunu olsun ve $m \times n$ büyüklüğünde bir $P$ matrisinin satırları bunlar arasındaki bağıntıları üretsin; böylece $Px = 0$ olur. @thm:flt-equational teoreminin 3. maddesi gereğince $PB = 0$ ve $y \in M^q$ olmak üzere $x = By$'dir. $s : M \to A^q$'yu, $x_i$'yi $B$'nin $i$'inci satırına göndererek tanımlayın. Bu iyi tanımlıdır, çünkü $PB = 0$, $B$'nin satırlarının bütün bağıntıları sağladığını söyler. $\pi : A^q \to M$'yi $e_j \mapsto y_j$ ile tanımlayın. O zaman $\pi s(x_i) = \sum_j b_{ij} y_j = x_i$, dolayısıyla $\pi s = 1_M$ olur. O hâlde $M$, $A^q$'nun bir direkt toplam terimidir ve projektiftir (A6, @thm:proj-equivalent).

*2, 3'ü gerektirir.* $M \oplus N$ serbest ise $A_{\mathfrak{p}}$ üzerinde $M_{\mathfrak{p}} \oplus N_{\mathfrak{p}}$ de serbesttir. Demek ki $M_{\mathfrak{p}}$ sonlu üreteçli ve projektiftir ve A6, @prop:jrad-local-free gereğince serbesttir.

*3, 1'i gerektirir.* Serbest modüller düzdür, dolayısıyla @prop:flt-local gereğince $M$ düzdür.

*Fitting idealleri.* Bunlar üreteçlere bağlı değildir (A6, @thm:talg-fitting-invariant) ve yerelleştirme bağıntıları koruduğundan $\operatorname{Fitt}_j(M_{\mathfrak{p}}) = \operatorname{Fitt}_j(M)A_{\mathfrak{p}}$'dir (@sec:lclz-nakayama). Her $\mathfrak{p}$ için $M_{\mathfrak{p}} \cong A_{\mathfrak{p}}^r$ ise bir taban üzerinde bağıntı yoktur, dolayısıyla her $\mathfrak{p}$ için $\operatorname{Fitt}_{r - 1}(M)A_{\mathfrak{p}} = 0$ ve $\operatorname{Fitt}_r(M)A_{\mathfrak{p}} = A_{\mathfrak{p}}$ olur. @prop:lclz-exact-local gereğince $\operatorname{Fitt}_{r - 1}(M) = 0$'dır. $\operatorname{Fitt}_r(M)$ ideali hiçbir asalın içinde değildir, dolayısıyla $A$'dır.

Tersine, $\operatorname{Fitt}_r(M) = A$ ve $\operatorname{Fitt}_{r - 1}(M) = 0$ olsun. @prop:lclz-fitting-generators gereğince $M_{\mathfrak{p}}$, $r$ elemanla üretilir. $r = 0$ için sıfırdır. $r \ge 1$ için $\operatorname{Fitt}_{r - 1}(M_{\mathfrak{p}}) = 0$ ideali bu $r$ eleman arasındaki bütün bağıntıların katsayılarıyla üretilir. Demek ki sıfır bağıntısından başka bağıntı yoktur ve $M_{\mathfrak{p}} \cong A_{\mathfrak{p}}^r$ olur.
:::

::: lean prop:flt-projective
:::

$M$ sonlu sunumlu ve düz olsun. O zaman $M$'nin yalnızca her $\mathfrak{p}$ asalında değil, onun yakınında da bir tabanı vardır. $x_1, \dots, x_r \in M$, $M_{\mathfrak{p}}$'nin bir tabanını versin. $A^r \to M$, $e_i \mapsto x_i$'nin $C$ koçekirdeği sonlu üreteçlidir ve $C_{\mathfrak{p}} = 0$'dır. Demek ki bir $f \notin \mathfrak{p}$, $C$'yi sıfırlar ve $A_f^r \to M_f$ örtendir. $M_f$ modülü projektiftir, dolayısıyla bu dönüşüm parçalanır. Bu yüzden $K$ çekirdeği sonlu üreteçlidir ve $K_{\mathfrak{p}} = 0$'dır. Demek ki bir $g \notin \mathfrak{p}$, $K$'yi sıfırlar ve $M_{fg} \cong A_{fg}^r$ olur. Birçok kitap yerel serbest olmayı, her noktanın çevresindeki bir $D(h)$ açık kümesi üzerinde bir tabanla tanımlar. Sonlu sunumlu modüller için iki tanım çakışır.

Global bir taban bulunmayabilir. $\mathbb{Z}[\sqrt{-5}]$'in $(2, 1 + \sqrt{-5})$ ideali projektiftir ve rankı $1$ olan yerel serbest bir modüldür, ama serbest değildir (@sec:lclz-local). @ex:lclz-fitting içindeki $M = \mathbb{Z}/2 \oplus \mathbb{Z}/10$ için $\operatorname{Fitt}_0(M) = (20)$, $\operatorname{Fitt}_1(M) = (2)$ ve $\operatorname{Fitt}_2(M) = \mathbb{Z}$'dir, dolayısıyla $M$'nin sabit bir rankı yoktur. Bir tamlık bölgesi üzerinde sonlu sunumlu düz bir modülün rankı sabittir, çünkü her $M_{\mathfrak{p}}$ serbest modülü daha ileri yerelleştirilince $M_{(0)}$'ı verir. Demek ki $M$ düz değildir.

Yalnızca sonlu üreteçli olan modüller için 2. madde geçersizdir. $A = \prod_{n \ge 1} \mathbb{F}_2$ ve $I$, yalnızca sonlu sayıda terimi $1$ olan dizilerin ideali olsun. O zaman $A/I$ düzdür ve tek bir elemanla üretilir, ama projektif değildir (@exr:flt-not-projective). Hatta @thm:flt-local-free gereğince, @def:flt-locally-free anlamında yerel serbesttir. Ama her noktanın yakınında bir tabanı yoktur. $\operatorname{Spec} A$'nın her noktasının yakınında sonlu sunumlu olan bir modül sonlu sunumludur, dolayısıyla $A/I$ projektif olurdu.

::: check chk:flt-local
1. $\mathbb{Z}/2$, $\mathbb{Z}/6$ üzerinde düz bir modül müdür? Projektif midir ve serbest midir?
2. $\mathbb{Z}^2/(1, 2)\mathbb{Z}$ $\mathbb{Z}$-modülünün Fitting ideallerini bulun ve düz olup olmadığına karar verin.
3. $\mathfrak{m} = (x, y) \subseteq k[x, y]$ yerel serbest midir?
:::
