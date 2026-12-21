---
title: Komşuluklar ve diziler
source: content/G1-topology/01-spaces-and-bases/03-tsp-neighbourhoods.md
source_hash: "19c744b4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda $X$ bir topolojik uzaydır.

::: definition def:tsp-neighbourhood (Komşuluk)
$x \in U \subseteq N$ koşulunu sağlayan bir $U$ açık kümesi varsa, bir $N \subseteq X$ kümesine $x$ noktası için bir **komşuluk** (neighbourhood) denir.
:::

::: lean def:tsp-neighbourhood
:::

@fig:tsp-neighbourhoods içindeki resimde olduğu gibi, bir komşuluğun açık olması gerekmez. Bir metrik uzayda $N$, ancak ve ancak bir $B(x, r)$ yuvarını içeriyorsa $x$ noktasının komşuluğudur.

::: figure fig:tsp-neighbourhoods {fig=g1-tsp-neighbourhoods width=0.9}
Solda: $x \in U \subseteq N$ koşulunu sağlayan bir $U$ açık kümesi var, dolayısıyla $N$, $x$ noktasının komşuluğudur. Sağda: kapalı kare $S$, kenarındaki bir $x$ noktasının komşuluğu değildir, çünkü $x$ merkezli her daire $S$'nin dışına taşar.
:::

Bir $U$ kümesi, ancak ve ancak kendi noktalarının her birinin komşuluğuysa açıktır. $U$ açıksa $U$'nun kendisini alın. Tersine, her $x \in U$ için $x \in U_x \subseteq U$ koşulunu sağlayan bir $U_x$ açık kümesi seçin. O zaman $U$, $U_x$ kümelerinin birleşimidir, dolayısıyla açıktır.

$\mathcal{N}(x)$, $x$ noktasının komşuluklarının ailesi olsun. Bu ailenin dört özelliği vardır.

1. $X \in \mathcal{N}(x)$ ve her $N \in \mathcal{N}(x)$ için $x \in N$.
2. $N \in \mathcal{N}(x)$ ve $N \subseteq M$ ise $M \in \mathcal{N}(x)$.
3. $N, M \in \mathcal{N}(x)$ ise $N \cap M \in \mathcal{N}(x)$.
4. Her $N \in \mathcal{N}(x)$, kendi noktalarının her birinin komşuluğu olan bir $M \in \mathcal{N}(x)$ içerir.

Özellik 3 için iki açık kümenin kesişimini alın; özellik 4 için $M$ olarak tanımdaki $U$ açık kümesini alın. Tersine, bu dört özelliği olan aileler tek bir topolojiden gelir, bu yüzden bir topoloji komşuluklarıyla da verilebilir. Hausdorff işe bu yolla komşuluklardan başlamıştır (@exr:tsp-hausdorff-axioms).

## Yakınsak diziler

::: definition def:tsp-convergence (Yakınsak dizi)
$x$'in her $N$ komşuluğu için, her $n \ge n_0$ için $x_n \in N$ koşulunu sağlayan bir $n_0$ varsa, $X$ içindeki bir $(x_n)$ dizisi bir $x$ noktasına **yakınsar** (converges). O zaman $x$'e dizinin bir **limit**i denir ve $x_n \to x$ yazarız.
:::

::: lean def:tsp-convergence
:::

Bir metrik uzayda $x$ merkezli her yuvar bir komşuluktur ve her komşuluk bir yuvar içerir, dolayısıyla bu, @def:mtop-limit ile verilen yakınsamadır. Genel bir uzayda limitlerin tek olması gerekmez. Aşikâr topolojide her noktanın tek komşuluğu $X$'tir, bu yüzden her dizi her noktaya yakınsar. Sierpiński uzayında $1, 1, 1, \dots$ sabit dizisi hem $1$'e hem de $0$'a yakınsar.

@thm:mtop-closed-sequential sonucunun yarısı her uzayda geçerlidir. $F$ kapalı olsun, her $n$ için $x_n \in F$ olsun ve $x_n \to x$ olsun. $x \notin F$ ise $X \setminus F$, hiçbir $x_n$ içermeyen bir $x$ komşuluğudur. Dolayısıyla $x \in F$ olur. Öteki yarısı bozulur.

::: proposition prop:tsp-cocountable-sequences (Sayılabilir tümleyenler topolojisinde diziler)
$\mathbb{R}$'ye sayılabilir tümleyenler topolojisini verin. Bir dizi, ancak ve ancak yeterince büyük her $n$ için $x_n = x$ ise $x$'e yakınsar.
:::

::: proof
Belli bir yerden sonra sabit olan bir dizi yakınsar. Tersine, $x_n \to x$ olsun. $C = \{ x_n : x_n \ne x \}$ kümesi sayılabilirdir, bu yüzden $U = \mathbb{R} \setminus C$ açıktır ve $x \in U$. Dolayısıyla yeterince büyük her $n$ için $x_n \in U$ olur ve o zaman $x_n = x$ olur.
:::

Yani bu uzayda her $A$ kümesi, $A$ içindeki dizilerin limitlerini içerir. Buna karşın kapalı kümeler $\mathbb{R}$ ve sayılabilir kümelerdir ve $[0, 1]$ kapalı değildir. Kapanışı $\mathbb{R}$'dir, çünkü boş olmayan her açık kümenin tümleyeni sayılabilirdir ve $[0, 1]$ ile kesişir. Diziler burada kapanışı bulamaz. Bölüm 8 onların yerine, kapanışı bulan ağları ve filtreleri koyar.

::: check chk:tsp-neighbourhoods
1. $\mathbb{R}$ içinde $[0, 1]$, $1/2$ noktasının komşuluğu mudur? $1$ noktasının komşuluğu mudur? $\mathbb{Q}$, $0$ noktasının komşuluğu mudur?
2. Sierpiński uzayında $0, 1, 0, 1, \dots$ dizisinin bütün limitlerini bulun.
3. Ayrık topolojide hangi diziler yakınsar?
:::
