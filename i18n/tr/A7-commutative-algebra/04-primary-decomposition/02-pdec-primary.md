---
title: "Yeniden primer idealler"
source: content/A7-commutative-algebra/04-primary-decomposition/02-pdec-primary.md
source_hash: "47b955ea"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A4, @sec:noeth-primary kısmındaki tanımları bu kitabın gösterimiyle hatırlıyoruz. $A$ bir halka olsun. Bir $\mathfrak{q} \neq A$ ideali, $ab \in \mathfrak{q}$ ve $a \notin \mathfrak{q}$ olması bir $n \ge 1$ için $b^n \in \mathfrak{q}$ olmasını gerektiriyorsa primerdir (A4, @def:noeth-primary). Başka bir deyişle, $A/\mathfrak{q}$'nun her sıfır böleni nilpotenttir. O zaman $\mathfrak{p} = \operatorname{rad}(\mathfrak{q})$ radikali asaldır ve $\mathfrak{q}$'yu içeren en küçük asaldır (A4, @prop:noeth-primary-radical). $\mathfrak{q}$'ya $\mathfrak{p}$-primer deriz. A4 radikal için $\sqrt{I}$ yazar; biz @def:prsp-radical tanımındaki gibi $\operatorname{rad}(I)$ yazmayı sürdürüyoruz.

## İki araç

Primer idealler hakkındaki iki olgu tekrar tekrar karşımıza çıkar. Birincisi, bir $I$ idealinin bir $x$ elemanına göre
$$ (I : x) = \{ a \in A : ax \in I \} $$ {#eq:pdec-colon}
*ideal bölümü*nü kullanır. Bu, $I$'yı içeren bir idealdir ve ancak ve ancak $x \in I$ ise $(I : x) = A$ olur. $A/I$ içinde bu, $x$'in sınıfının sıfırlayanının $A$'ya geri çekilmişidir.

::: lemma lem:pdec-colon-primary (Primer bir idealin ideal bölümleri)
$\mathfrak{q}$, $\mathfrak{p}$-primer ve $x \in A$ olsun.

1. $x \in \mathfrak{q}$ ise $(\mathfrak{q} : x) = A$ olur.
2. $x \notin \mathfrak{q}$ ise $(\mathfrak{q} : x)$, $\mathfrak{p}$-primerdir.
3. $x \notin \mathfrak{p}$ ise $(\mathfrak{q} : x) = \mathfrak{q}$ olur.
:::

::: proof
1\. madde tanım gereği geçerlidir. 2. madde için $x \notin \mathfrak{q}$ olsun. $a \in (\mathfrak{q} : x)$ ise $x \notin \mathfrak{q}$ olmak üzere $ax \in \mathfrak{q}$ olur, dolayısıyla bir $n$ için $a^n \in \mathfrak{q}$ ve $a \in \mathfrak{p}$ olur. Demek ki $\mathfrak{q} \subseteq (\mathfrak{q} : x) \subseteq \mathfrak{p}$ olur ve radikal almak $\operatorname{rad}(\mathfrak{q} : x) = \mathfrak{p}$ verir. Şimdi $b \notin \mathfrak{p}$ olmak üzere $ab \in (\mathfrak{q} : x)$ olsun. O zaman $(ax) b \in \mathfrak{q}$ olur ve $b$'nin hiçbir kuvveti $\mathfrak{q}$ içinde değildir. Demek ki $ax \in \mathfrak{q}$ ve $a \in (\mathfrak{q} : x)$ olur. Bu, $(\mathfrak{q} : x)$'in primer olduğunu gösterir. 3. madde için $ax \in \mathfrak{q}$ olsun. $x$'in hiçbir kuvveti $\mathfrak{q}$ içinde değildir, dolayısıyla $a \in \mathfrak{q}$ olur.
:::

::: lean lem:pdec-colon-primary
:::

::: lemma lem:pdec-intersection (Radikali aynı olan primer idealler)
$\mathfrak{q}_1, \dots, \mathfrak{q}_r$, $\mathfrak{p}$-primer ise $\mathfrak{q} = \mathfrak{q}_1 \cap \dots \cap \mathfrak{q}_r$ de öyledir.
:::

::: proof
Sonlu bir kesişimin radikali radikallerin kesişimidir, dolayısıyla $\operatorname{rad}(\mathfrak{q}) = \mathfrak{p}$ olur. $a \notin \mathfrak{q}$ olmak üzere $ab \in \mathfrak{q}$ olsun. O zaman bir $j$ için $a \notin \mathfrak{q}_j$, dolayısıyla bir $n$ için $b^n \in \mathfrak{q}_j$ ve $b \in \mathfrak{p} = \operatorname{rad}(\mathfrak{q})$ olur.
:::

::: lean lem:pdec-intersection
:::

Radikaller burada önemlidir. $k[x, y]$'nin $(x)$ ve $(y)$ idealleri asaldır, ama $(x) \cap (y) = (xy)$ primer değildir.

## Maksimal bir radikal

Bölüm 3, $(x^2, xy, y^3)$ idealinin $(x, y)^3$ ile $(x, y)$ arasında sıkıştığını belirtmişti (@ex:nart-staircase). Böyle bir ideal her zaman primerdir.

::: proposition prop:pdec-maximal-radical (Maksimal bir radikal primer bir ideal verir)
$\mathfrak{q}$, $A$'nın, radikali $\mathfrak{m}$ bir maksimal ideal olan bir ideali olsun. O zaman $\mathfrak{q}$, $\mathfrak{m}$-primerdir. Özel olarak bir maksimal idealin her $\mathfrak{m}^n$ kuvveti $\mathfrak{m}$-primerdir.
:::

::: proof
$A/\mathfrak{q}$'nun asalları, $A$'nın $\mathfrak{q}$'yu içeren asallarıyla eşleşir. Bunların her biri $\operatorname{rad}(\mathfrak{q}) = \mathfrak{m}$'yi içerir, dolayısıyla $\mathfrak{m}$'ye eşittir. Demek ki $A/\mathfrak{q}$'nun tam olarak bir asalı, $\mathfrak{m}/\mathfrak{q}$ vardır ve bu, @cor:prsp-radical-primes gereğince onun nilradikalidir. $\mathfrak{m}/\mathfrak{q}$'nun dışındaki bir eleman hiçbir maksimal idealin içinde değildir, dolayısıyla tersinirdir. Bir sıfır bölen tersinir değildir, dolayısıyla $\mathfrak{m}/\mathfrak{q}$'nun içindedir ve nilpotenttir. Ayrıca $\operatorname{rad}(\mathfrak{q}) \neq A$ olduğundan $\mathfrak{q} \neq A$ olur. Son iddia için, bir asal ancak ve ancak $\mathfrak{m}$'yi içeriyorsa $\mathfrak{m}^n$'yi içerdiğinden $\operatorname{rad}(\mathfrak{m}^n) = \mathfrak{m}$ olur.
:::

::: lean prop:pdec-maximal-radical
:::

@exr:pdec-maximal-radical ayrıntıları sorar. Demek ki $(x^2, xy, y^3)$, $(x^2, y)$ ve $(x, y)^n$, $(x, y)$-primerdir ve bir $p$ asalı için $(p^n, x)$, $\mathbb{Z}[x]$ içinde $(p, x)$-primerdir.

Radikal yalnızca asal değil, maksimal olmalıdır. $k[x, y]$ içinde $(x^2, xy)$ idealinin radikali $(x)$ asaldır, ama ideal primer değildir: $x \cdot y \in (x^2, xy)$ olur, oysa $x \notin (x^2, xy)$'dir ve $y$'nin hiçbir kuvveti $(x)$ içinde değildir.

## Asalların kuvvetleri

A4, @pit:noeth-prime-power, karesi primer olmayan bir asal buldu. Resmin tamamı, $xy = z^2$ konisi üzerinde, şöyledir (@fig:pdec-cone).

::: proposition prop:pdec-power-not-primary (Primer olmayan bir kare)
$A = k[x, y, z]/(xy - z^2)$ olsun ve değişkenlerin sınıfları için $x, y, z$ yazın. $\mathfrak{p} = (x, z)$ ve $\mathfrak{m} = (x, y, z)$ olsun.

1. $\mathfrak{p}$ ideali asaldır ve $\mathfrak{m}$ maksimaldir.
2. $\mathfrak{p}^2$ ideali primer değildir.
3. $\mathfrak{p}^2 = (x) \cap \mathfrak{m}^2$ olur; burada $(x)$, $\mathfrak{p}$-primer ve $\mathfrak{m}^2$, $\mathfrak{m}$-primerdir.
:::

::: proof
$xy - z^2$ bağıntısı, derecesi $2$ olan homojen bir bağıntıdır, dolayısıyla $A$ derecelidir ve $x, y, z$, derecesi $1$ olan kısmının bir tabanıdır. $A/\mathfrak{p} \cong k[y]$ ve $A/\mathfrak{m} \cong k$ olduğundan 1. madde geçerlidir. 2. madde için, $xy = z^2 \in \mathfrak{p}^2$ olur. Ama $\mathfrak{p}^2$'nin her elemanının terimlerinin derecesi en az $2$ olduğundan $x \notin \mathfrak{p}^2$'dir ve $y$'nin hiçbir kuvveti $\operatorname{rad}(\mathfrak{p}^2) = \mathfrak{p}$ içinde değildir.

3\. madde için, $z^2 = xy$ olduğundan $\mathfrak{p}^2 = (x^2, xz, z^2) = (x^2, xz, xy) = x \mathfrak{m}$ olur. $A/(x) \cong k[y, z]/(z^2)$ bölüm halkasının nilradikali $(z)$'dir. $(z)$'nin dışındaki bir eleman, $f, g \in k[y]$ ve $f \neq 0$ olmak üzere $f + zg$ biçimindedir. $u, v \in k[y]$ olmak üzere $(f + zg)(u + zv) = 0$ ise $fu = 0$ ve $fv + gu = 0$, dolayısıyla $u = v = 0$ olur. Demek ki her sıfır bölen $(z)$'nin içindedir ve $(x)$ primerdir, radikali $(x, z) = \mathfrak{p}$'dir. $\mathfrak{m}^2$ ideali @prop:pdec-maximal-radical gereğince $\mathfrak{m}$-primerdir. Şimdi $x \mathfrak{m}$ ikisinin de içindedir. Tersine, $xg \in \mathfrak{m}^2$ olsun ve $c \in k$, $h \in \mathfrak{m}$ olmak üzere $g = c + h$ yazın. O zaman $xh \in \mathfrak{m}^2$, dolayısıyla $cx \in \mathfrak{m}^2$ olur ve derecelendirme gereğince $c = 0$ olur. Demek ki $xg = xh \in x \mathfrak{m}$ olur.
:::

::: lean prop:pdec-power-not-primary
:::

@exr:pdec-power-not-primary adımları tamamlar. @sec:pdec-opening kısmındaki gibi $\mathfrak{p}$ bir doğrudur, burada koni üzerindeki $x = z = 0$ doğrusudur; $\mathfrak{p}^2$ ise tepe noktasında gömülü bir noktası olan, iki kat alınmış doğrudur.

::: figure fig:pdec-cone {fig=a7-pdec-cone width=0.6}
Gerçek $xy = z^2$ konisi ve üzerindeki $x = z = 0$ doğrusu; bu doğru $\mathfrak{p} = (x, z)$'nin sıfır kümesidir. $\mathfrak{p}^2$ karesi, koninin tekil olduğu tepe noktasında gömülü bir noktası olan, iki kat alınmış doğrudur.
:::

## Sembolik kuvvetler

Yukarıdaki $\mathfrak{p}^2$'nin iyi kısmı $(x)$'tir. Bunun bir adı vardır.

::: definition def:pdec-symbolic-power (Sembolik kuvvet)
$\mathfrak{p}$, $A$'nın bir asalı ve $n \ge 1$ olsun. $\mathfrak{p}$'nin $n$. **sembolik kuvvet**i (symbolic power) şudur:
$$ \mathfrak{p}^{(n)} = \{ a \in A : sa \in \mathfrak{p}^n \text{, şu elemanlardan biri için: } s \notin \mathfrak{p} \} . $$
:::

::: lean def:pdec-symbolic-power
:::

$\iota : A \to A_{\mathfrak{p}}$, yerel halkaya giden dönüşüm olsun. O zaman $\mathfrak{p}^{(n)} = \iota^{-1}(\mathfrak{p}^n A_{\mathfrak{p}})$ olur. Gerçekten $sa \in \mathfrak{p}^n$ ise $a/1 = sa/s$, $\mathfrak{p}^n A_{\mathfrak{p}}$ içindedir. $b \in \mathfrak{p}^n$ olmak üzere $a/1 = b/s$ ise bir $t \notin \mathfrak{p}$ için $tsa = tb \in \mathfrak{p}^n$ olur. Demek ki $\mathfrak{p}^{(n)}$, $\mathfrak{p}^n$'yi içerir ve $\mathfrak{p}$'nin içindedir.

::: proposition prop:pdec-symbolic (Sembolik kuvvet primerdir)
$\mathfrak{p}^{(n)}$ ideali $\mathfrak{p}$-primerdir ve $\mathfrak{p}^n$'yi içeren en küçük $\mathfrak{p}$-primer idealdir. Demek ki ancak ve ancak $\mathfrak{p}^n$ primer ise $\mathfrak{p}^{(n)} = \mathfrak{p}^n$ olur.
:::

::: proof
@prop:lclz-operations önermesinin 4. maddesi gereğince $\mathfrak{p}^n A_{\mathfrak{p}}$'nin radikali, @prop:lclz-local içindeki maksimal ideal olan $\mathfrak{p} A_{\mathfrak{p}}$'dir. Demek ki $\mathfrak{p}^n A_{\mathfrak{p}}$, @prop:pdec-maximal-radical gereğince primerdir. Primer bir idealin bir halka homomorfizması boyunca daraltılmışı primerdir ve radikali daraltılmış radikaldir. Gerçekten $\varphi : A \to B$ ve $B$ içinde primer $\mathfrak{Q}$ için $A/\varphi^{-1}(\mathfrak{Q})$ halkası, $B/\mathfrak{Q}$'nun sıfırdan farklı bir alt halkasıdır, dolayısıyla sıfır bölenleri nilpotenttir. Ayrıca ancak ve ancak $\varphi(a)^n \in \mathfrak{Q}$ ise $a^n \in \varphi^{-1}(\mathfrak{Q})$ olur. $\mathfrak{p} A_{\mathfrak{p}}$'nin daraltılmışı @thm:lclz-prime-correspondence gereğince $\mathfrak{p}$'dir, dolayısıyla $\mathfrak{p}^{(n)}$, $\mathfrak{p}$-primerdir. $\mathfrak{q} \supseteq \mathfrak{p}^n$, $\mathfrak{p}$-primer ve $a \in \mathfrak{p}^{(n)}$ olsun. O zaman bir $s \notin \mathfrak{p}$ için $sa \in \mathfrak{q}$ olur. $s$'nin hiçbir kuvveti $\mathfrak{q}$ içinde değildir, dolayısıyla $a \in \mathfrak{q}$ olur.
:::

::: lean prop:pdec-symbolic
:::

Koni üzerinde $y \notin \mathfrak{p}$ ve $yx = z^2 \in \mathfrak{p}^2$, dolayısıyla $x \in \mathfrak{p}^{(2)}$ olur. $(x)$, $\mathfrak{p}$-primer olduğundan ve $\mathfrak{p}^2$'yi içerdiğinden önerme $\mathfrak{p}^{(2)} \subseteq (x)$ verir. Demek ki $\mathfrak{p}^{(2)} = (x)$ olur; bu, $\mathfrak{p}^2$'yi kesin olarak içerir (@exr:pdec-symbolic-square). $k$ üzerindeki bir polinom halkasında değişkenlerin ürettiği bir asalın kuvvetleri primerdir, dolayısıyla sembolik kuvvetleri olağan kuvvetleridir (@exr:pdec-variables).

::: check chk:pdec-primary
1. $(x^3, y^2)$, $k[x, y]$ içinde primer midir? Radikali nedir?
2. $k[x, y]$ içinde $((x^2, y) : x)$'i ve $((x^2, y) : y + 1)$'i bulun.
3. $(4, 2x)$, $\mathbb{Z}[x]$ içinde primer midir?
:::
