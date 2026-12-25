---
title: "Koni"
source: content/A10-homological-algebra/02-long-exact-sequences/04-lexh-cone.md
source_hash: "00f78a37"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İki kompleksin arasında bir kompleks

Bir $f\colon A \to B$ morfizmasının bir kuazi izomorfizma olup olmadığını tek bir kompleks belirler. Bu, @lem:chcx-row-cone lemmasındaki $E$ kompleksidir.

::: definition def:lexh-cone (Bir morfizmanın konisi)
$f\colon A \to B$ bir toplamsal kategoride komplekslerin bir morfizması olsun. $f$'ye ait **kompleks morfizmasının konisi** (cone of a morphism), şu $\operatorname{cone}(f)$ kompleksidir:
$$ \operatorname{cone}(f)^i = A^{i+1} \oplus B^i, \qquad d(a, b) = (-da,\ fa + db) . $$ {#eq:lexh-cone}
Koni, komplekslerin şu iki morfizmasıyla birlikte gelir:
$$ B \xrightarrow{\ \iota\ } \operatorname{cone}(f) \xrightarrow{\ \pi\ } A[1], \qquad \iota(b) = (0, b), \qquad \pi(a, b) = a . $$ {#eq:lexh-iota-pi}
:::

::: lean def:lexh-cone
:::

Bölüm 1'deki gibi $a$ ve $b$ harfleri bir $X$ nesnesinden gelen morfizmaları gösterir. $d^2(a, b) = (d^2a,\ -fda + dfa + d^2b) = 0$'dır. Bunu sağlayan, birinci bileşendeki eksi işaretidir ve bu aynı zamanda $A[1]$ kaydırılmışının işaretidir. Demek ki $\iota$ ve $\pi$ diferansiyellerle değişmelidir ve @sec:chcx-shift kısmında söz verildiği gibi $A[1]$ kendi diferansiyeliyle ortaya çıkar. @fig:lexh-cone üç oku gösterir.

::: figure fig:lexh-cone {fig=a10-lexh-cone width=0.95}
$f$'nin konisi. Üst satır, $-d$ diferansiyeliyle, $A[1]$'dir; alt satır $B$'dir. Renkli $f$ oku onları birleştirir. İki yolu olan bir kare $fda$ ve $-fda$ verir, dolayısıyla $d^2 = 0$'dır.
:::

::: example ex:lexh-cones (Üç koni)
1. *Nesnelerin bir dönüşümü.* $u\colon M \to N$ bir Abel kategorisinin, $0$ derecesinde komplekslerin bir morfizması olarak okunan bir morfizması olsun. O zaman $\operatorname{cone}(u)$, $-1$ ve $0$ derecelerinde $M \xrightarrow{u} N$'dir. Kohomolojisi $H^{-1} = \ker u$ ve $H^0 = \operatorname{coker} u$'dur.
2. *$\mathbb{Z}$ üzerinde $6$ ile çarpma.* Koni, $H^{-1} = 0$ ve $H^0 = \mathbb{Z}/6$ olmak üzere, $\mathbb{Z} \xrightarrow{6} \mathbb{Z}$'dir. Genel olarak, $C$ burulmasız grupların bir kompleksi ise $n\colon C \to C$'nin konisinin kohomolojisi $C/nC$'ninkidir. Bunun nedenini @prop:lexh-ses-cone verir.
3. *Birim morfizma.* $\operatorname{cone}(1_A)$'nın terimleri $A^{i+1} \oplus A^i$'dir ve $d(a, a') = (-da,\ a + da')$'dür. $h(a, a') = (a', 0)$ alın. O zaman
$$ dh(a, a') + hd(a, a') = (-da',\ a') + (a + da',\ 0) = (a, a') . $$ {#eq:lexh-cone-identity}
olur. Demek ki $\operatorname{cone}(1_A)$ her $A$ kompleksi için büzülebilirdir.
:::

## Bir koninin dizisi

::: proposition prop:lexh-cone-sequence (Koninin dizisi) {lean="none: the proof is long and is left to a later pass"}
$f\colon A \to B$ bir Abel kategorisinde komplekslerin bir morfizması olsun. Şu dizi
$$ 0 \to B \xrightarrow{\ \iota\ } \operatorname{cone}(f) \xrightarrow{\ \pi\ } A[1] \to 0 $$ {#eq:lexh-cone-ses}
tamdır ve $H^i(A[1]) = H^{i+1}(A) \to H^{i+1}(B)$ bağlantı morfizması $H^{i+1}(f)$'dir. Demek ki şu uzun tam dizi vardır:
$$ \cdots \to H^i(A) \xrightarrow{H^i(f)} H^i(B) \xrightarrow{H^i(\iota)} H^i(\operatorname{cone}(f)) \xrightarrow{H^i(\pi)} H^{i+1}(A) \xrightarrow{H^{i+1}(f)} H^{i+1}(B) \to \cdots . $$ {#eq:lexh-cone-long}
:::

::: proof
Dizi her derecede tamdır. $a\colon X \to A^{i+1}$, $da = 0$ eşitliğini sağlasın. $(a, 0)$'a kaldırılır ve $d(a, 0) = (0, fa) = \iota(fa)$'dır. @prop:lexh-delta-formula gereğince bağlantı morfizması $[a]$'yı $[fa]$'ya gönderir.
:::

::: corollary cor:lexh-cone-qis (Koni belirler)
Bir Abel kategorisinde komplekslerin bir $f$ morfizması, ancak ve ancak $\operatorname{cone}(f)$ asiklik ise bir kuazi izomorfizmadır.
:::

::: proof
@eq:lexh-cone-long dizisinde bütün $H^i(\operatorname{cone}(f))$'ler ancak ve ancak bütün $H^i(f)$'ler izomorfizma ise $0$'dır.
:::

::: lean cor:lexh-cone-qis
:::

Bu, daha kısa bir ispatla, yine @lem:chcx-row-cone lemmasıdır.

::: algorithm alg:lexh-cone (Koninin matrisleri)
Girdi: sonlu ranklı serbest modüllerin iki sınırlı kompleksi ve bir $A \to B$ morfizmasının $f^i$ matrisleri. Çıktı: $\operatorname{cone}(f)$'nin diferansiyelinin matrisleri.

1. Her $i$ için $A^{i+1}$'in tabanını ve ardından $B^i$'nin tabanını kullanın.
2. $A^{i+1}$'den $A^{i+2}$'ye giden bloğa $-d_A^{i+1}$'i, $A^{i+1}$'den $B^{i+1}$'e giden bloğa $f^{i+1}$'i ve $B^i$'den $B^{i+1}$'e giden bloğa $d_B^i$'yi koyun.
:::

```go file=examples/A10/lexh/cone.go region=cone
put(d, 0, 0, -1, a.D(i+1))
put(d, a.Dim(i+2), 0, 1, f(i+1))
put(d, a.Dim(i+2), a.Dim(i+1), 1, b.D(i))
```

## Büzülebilir koniler

::: theorem thm:lexh-cone-contractible (Büzülebilir koniler) {lean="none: the proof is long and is left to a later pass"}
Bir toplamsal kategoride komplekslerin bir $f\colon A \to B$ morfizması, ancak ve ancak $\operatorname{cone}(f)$ büzülebilir ise bir homotopi denkliğidir.
:::

::: proof
$h$, $\operatorname{cone}(f)$ üzerinde $dh + hd = 1$ olan bir homotopi olsun. Dört bileşeni vardır:
$$ h(a, b) = (pa + gb,\ ta + qb) $$
burada her $i$ için $p\colon A^{i+1} \to A^i$, $g\colon B^i \to A^i$, $t\colon A^{i+1} \to B^{i-1}$ ve $q\colon B^i \to B^{i-1}$'dir. Şunu hesaplarız:
$$ \begin{aligned} dh(a, b) &= \bigl(-dpa - dgb,\ fpa + fgb + dta + dqb\bigr), \\ hd(a, b) &= \bigl(-pda + gfa + gdb,\ -tda + qfa + qdb\bigr) . \end{aligned} $$ {#eq:lexh-contraction}
Toplam $(a, b)$'dir. Birinci bileşende $b$'li terimleri karşılaştırın: $gd = dg$'dir, dolayısıyla $g\colon B \to A$ komplekslerin bir morfizmasıdır. Birinci bileşendeki $a$'lı terimler $gf - 1 = dp + pd$ verir. İkinci bileşendeki $b$'li terimler $1 - fg = dq + qd$ verir. Demek ki $g$, $\mathsf{K}(\mathcal{A})$'da $f$'nin bir tersidir.

Tersine, $g$, $gf - 1 = dp + pd$ ve $1 - fg = dq + qd$ olan, komplekslerin bir morfizması olsun. $h_0(a, b) = (pa + gb,\ qb)$ alın. Bu, $t = 0$ ile $h$'dir ve @eq:lexh-contraction şunu verir:
$$ dh_0 + h_0d = 1 + N, \qquad N(a, b) = \bigl(0,\ (fp + qf)a\bigr) . $$
Burada $N^2 = 0$'dır. Ayrıca $d(dh_0 + h_0d) = dh_0d = (dh_0 + h_0d)d$ olduğundan $dh_0 + h_0d$, $d$ ile değişmelidir. Demek ki $N$, $d$ ile değişmelidir. $h = h_0(1 - N)$ alın. O zaman
$$ dh + hd = (dh_0 + h_0d)(1 - N) = (1 + N)(1 - N) = 1 . $$
olur. Demek ki $\operatorname{cone}(f)$ büzülebilirdir.
:::

$p$ ve $q$ homotopileri birbirinden bağımsız seçildiğinden $N$ ile yapılan düzeltme gereklidir. Demek ki büzülebilir koniler homotopi denkliklerine, asiklik koniler kuazi izomorfizmalara aittir.

::: check chk:lexh-cone
1. $A$ bir Abel kategorisinde bir kompleks olsun. $0\colon A \to 0$'ın konisi nedir ve $0\colon 0 \to A$'nın konisi nedir?
2. $P$, $-1$ ve $0$ derecelerinde $\mathbb{Z} \xrightarrow{2} \mathbb{Z}$ olsun ve $f\colon P \to \mathbb{Z}/2$ kuazi izomorfizmasını alın. $\operatorname{cone}(f)$'yi yazın. Asiklik midir ve büzülebilir midir?
3. $d(a, b) = (da,\ fa + db)$ ile ne yanlış gider?
:::
