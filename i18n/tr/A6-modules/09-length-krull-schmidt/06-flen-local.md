---
title: Yerel halkalar
source: content/A6-modules/09-length-krull-schmidt/06-flen-local.md
source_hash: "a3d0e798"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tanım

Bir halkanın tersinir elemanının iki yandan tersi vardır (@def:rng-unit). Paydası tek sayı olan $a/b$ kesirlerinden oluşan $\mathbb{Z}_{(2)}$ halkasında tersinir elemanlar, payı da tek sayı olan kesirlerdir. Tersinir olmayan elemanlar ise payı çift olan kesirlerdir (@prop:idom-local). Bu tür iki kesrin toplamının payı yine çifttir (@fig:flen-local). Krull-Schmidt teoreminin ispatı için gereken özellik budur.

::: definition def:flen-local-ring (Yerel halka)
Bir $R \neq 0$ halkasında tersinir olmayan herhangi iki elemanın toplamı da tersinir değilse bu halkaya **yerel halka** (local ring) denir.
:::

::: lean def:flen-local-ring
:::

::: figure fig:flen-local {fig=a6-flen-local width=0.85}
$\mathbb{Z}_{(2)}$ halkasının $|a| \leq 6$ ve $b \in \{1, 3, 5, 7\}$ olan $a/b$ kesirleri, $(a, b)$ noktasında gösterilmiştir. $a$ çift olan tersinir olmayan elemanlar, vurgu renginde gösterilen sütunları oluşturur. Bu elemanlar toplama altında kapalıdır ve $2\mathbb{Z}_{(2)}$ idealini oluşturur.
:::

::: proposition prop:flen-local-ideal (Yerel halkanın maksimal ideali) {lean="none: Mathlib has the maximal ideal of a local ring only for commutative rings"}
$R$ bir yerel halka olsun ve $\mathfrak{m}$ onun tersinir olmayan elemanlarının kümesi olsun.

1. Bir yandan tersi olan eleman tersinirdir.
2. $\mathfrak{m}$ bir iki yanlı idealdir ve $R$'nin tek maksimal sol idealidir.
3. $R/\mathfrak{m}$ bir bölme halkasıdır.
:::

::: proof
Önce $0$ ve $1$'in tek idempotent elemanlar olduğunu gösterelim. Gerçekten, $e^2 = e$ ve $e \neq 0, 1$ ise $e(1 - e) = 0$ olur ve $1 - e \neq 0$ olduğundan $e$ tersinir değildir. Aynı şekilde $1 - e$ de tersinir değildir. Ama toplamları olan $1$ tersinirdir.

Madde 1 için $yx = 1$ olsun. O zaman $(xy)^2 = x(yx)y = xy$ olur, yani $xy = 0$ ya da $xy = 1$ olur. $xy = 0$ ise $x = x(yx) = (xy)x = 0$ olur ve $1 = yx = 0$ çıkar. $R \neq 0$ olduğundan bu yanlıştır. Demek ki $xy = 1$ ve $x$ tersinirdir. Bunun yerine $x$'in sağ tersi varsa $x$ ile $y$'nin rollerini birbiriyle değiştirin.

Madde 2 için $x \in \mathfrak{m}$ ve $r \in R$ olsun. $rx$ bir $u$ tersinir elemanı olsaydı $(u^{-1}r)x = 1$ olurdu ve 1. madde gereğince $x$ tersinir olurdu. Demek ki $rx \in \mathfrak{m}$ ve aynı şekilde $xr \in \mathfrak{m}$ olur. Ayrıca $0 \in \mathfrak{m}$ ve $-x = (-1)x \in \mathfrak{m}$ olur. Tanımla birlikte bunlar, $\mathfrak{m}$'nin bir iki yanlı ideal olduğunu gösterir ve $1 \notin \mathfrak{m}$ olduğundan $\mathfrak{m} \neq R$ olur. $L \neq R$ olan bir sol idealin tersinir elemanı yoktur, bu yüzden $L \subseteq \mathfrak{m}$ olur. Yani $\mathfrak{m}$ tek maksimal sol idealdir. 3. madde için $x \notin \mathfrak{m}$ ise $x$ tersinirdir, dolayısıyla $x + \mathfrak{m}$, $R/\mathfrak{m}$ halkasının tersinir elemanıdır.
:::

## Örnekler

1. Bir bölme halkası yereldir ve $\mathfrak{m} = 0$ olur.
2. @prop:idom-local gereğince $\mathbb{Z}_{(p)}$ yereldir ve $\mathfrak{m} = p\mathbb{Z}_{(p)}$ olur.
3. Bir cisim üzerindeki kuvvet serileri halkası $k[[x]]$ yereldir. $a_0 + a_1x + \cdots$ serisi ancak ve ancak $a_0 \neq 0$ ise tersinirdir, dolayısıyla $\mathfrak{m} = (x)$ olur.
4. $k[x]/(x^n)$ yereldir ve $\mathfrak{m} = (x)/(x^n)$ olur. $a_0 \neq 0$ ise $a = a_0(1 - y)$ yazılır, burada $y \in (x)$ ve $y^n = 0$ olur. Bu yüzden $a^{-1} = a_0^{-1}(1 + y + \dots + y^{n-1})$ olur. Aynı şekilde $\mathbb{Z}/p^k$ yereldir ve $\mathfrak{m} = (p)$ olur.
5. $\mathbb{Z}$, $\mathbb{Z}/6$ ve $k \times k$ yerel değildir. $\mathbb{Z}$ içinde tersinir olmayan $3$ ve $-2$ elemanlarının toplamı $1$'dir. $\mathbb{Z}/6$ içinde $3 + 4 = 1$ olur ve $k \times k$ içinde $(1, 0) + (0, 1) = (1, 1)$ olur.
6. $n \geq 2$ için $T_n(k)$ yerel değildir. Bir çarpımın köşegeni köşegenlerin çarpımıdır, bu yüzden köşegene giden dönüşüm bir $T_n(k) \to k^n$ homomorfizmasıdır. Bu dönüşüm tersinir elemanları tersinir elemanlara götürür. Bu yüzden $E_{11}$ ve $I - E_{11}$ tersinir değildir ve toplamları $I$'dır.

$e \neq 0, 1$ olan bir idempotent elemanı bulunan halka, ispatın ilk adımı gereğince asla yerel değildir. Dolayısıyla @thm:lmod-summands-idempotents gereğince ayrışabilir bir modülün endomorfizma halkası yerel değildir.

## Ayrışmaz modüllerin endomorfizmaları

::: theorem thm:flen-local-endomorphisms (Yerel endomorfizma halkaları) {lean="none: the proof needs the theory of noncommutative local rings, which Mathlib does not have"}
$M$ sonlu uzunluklu olsun. O zaman $M$ ancak ve ancak $\operatorname{End}_R(M)$ yerel ise ayrışmazdır. Bu durumda $\operatorname{End}_R(M)$ halkasının tersinir olmayan elemanları nilpotent endomorfizmalardır.
:::

::: proof
$\operatorname{End}_R(M)$ yerel ise $0$ değildir, yani $M \neq 0$ olur ve tek idempotent elemanları $0$ ile $1$'dir. Dolayısıyla @thm:lmod-summands-idempotents gereğince $M$ ayrışmazdır.

Şimdi $M$ ayrışmaz olsun. O zaman $\operatorname{End}_R(M) \neq 0$ olur ve @cor:flen-nilpotent-or-unit gereğince tersinir olmayan elemanları nilpotent endomorfizmalardır. $f$ ve $g$ tersinir olmayan elemanlar olsun ve $f + g = u$ elemanının tersinir olduğunu varsayalım. O zaman $u^{-1}f + u^{-1}g = 1$ olur. $f = uh$ olduğundan $h = u^{-1}f$ tersinir değildir, dolayısıyla bir $m$ için $h^m = 0$ olur. O zaman $u^{-1}g = 1 - h$ tersinirdir ve tersi $1 + h + \dots + h^{m-1}$ olur. Yani $g = u(1 - h)$ tersinirdir, bu da yanlıştır.
:::

Örneğin $\operatorname{End}(\mathbb{Z}/8) \cong \mathbb{Z}/8$ yereldir. $\mathbb{Z}$ ayrışmaz olduğu hâlde $\operatorname{End}(\mathbb{Z}) \cong \mathbb{Z}$ yerel değildir.

::: check chk:flen-local
1. $\mathbb{Z}/9$, $\mathbb{Z}/10$ ve $\mathbb{Q}[x]/(x^2 + 1)$ halkalarından hangileri yerel halkadır?
2. $\mathbb{F}_2[x]/(x^3)$ halkasının tersinir olmayan elemanlarını bulun ve bir ideal oluşturduklarını kontrol edin.
3. $R$, $k$ üzerinde $\begin{bmatrix} a & b \\ 0 & a \end{bmatrix}$ matrislerinin halkası olsun. $R$'nin yerel olduğunu gösterin ve $\mathfrak{m}$'yi bulun.
:::
