---
title: "Yitirilen eleman nereye gider"
source: content/A10-homological-algebra/04-derived-functors/01-drvf-opening.md
source_hash: "14fa92ed"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sabit kalan bir sınıfın engeli

$C_2 = \{1, s\}$ olsun. $\mathbb{Z}[C_2]$ grup halkası üzerindeki bir modül, $s^2 = 1$ olan bir $s$ otomorfizmasıyla birlikte bir $A$ değişmeli grubudur. Bu modülün *değişmezleri*, $s$'nin sabit bıraktığı elemanlardır; bunların grubu için $A^{C_2}$ yazarız. Modüllerin bir homomorfizması değişmezleri değişmezlere gönderir, dolayısıyla $A \mapsto A^{C_2}$ bir funktördür. Bu funktör soldan tamdır, çünkü $A^{C_2}$, $s - 1$'in $A$ üzerindeki çekirdeğidir.

$0 \to A \to B \to C \to 0$, $A \subseteq B$ olmak üzere, böyle modüllerin bir tam dizisi olsun ve $c \in C$ değişmez olsun. $c$ ne zaman $B$'nin bir değişmezinden gelir? Herhangi bir $b \in B$ kaldırması alın. O zaman
$$ a = sb - b $$ {#eq:drvf-lift}
elemanı $C$'de $sc - c = 0$'a gider, dolayısıyla $a \in A$'dır. $b$ kaldırması ancak ve ancak $a = 0$ ise değişmezdir. Başka herhangi bir kaldırma, $a' \in A$ olmak üzere $b + a'$'dır ve $a$'yı $a + (sa' - a')$ yapar. Demek ki değişmez bir kaldırma, ancak ve ancak $a$, $a' \in A$ olmak üzere $sa' - a'$ biçimindeyse vardır.

$a$ elemanının bir özelliği daha vardır. $s^2 = 1$ olduğundan $sa + a = (b - sb) + (sb - b) = 0$ olur. Demek ki $a$, şu grupta bir sınıf tanımlar:
$$ T^1(A) = \{ a \in A : sa = -a \} \,/\, \{ sa' - a' : a' \in A \} , $$ {#eq:drvf-t1}
bu sınıf kaldırmaya bağlı değildir ve ancak ve ancak $c$, $B^{C_2}$'den geliyorsa $0$'dır. $T^1(A)$ grubu $B$ ve $C$ hakkında hiçbir şey bilmez. $A$ ile başlayan her dizi için, yitirilen elemanların gittiği yerdir.

::: example ex:drvf-opening (İşaret etkisi)
$\mathbb{Z}^-$, $s = -1$ ile alınan $\mathbb{Z}$ olsun. O zaman her $a$, $sa = -a$ eşitliğini sağlar ve $sa' - a' = -2a'$'dır. Demek ki $T^1(\mathbb{Z}^-) = \mathbb{Z}/2$'dir. $0 \to \mathbb{Z}^- \xrightarrow{2} \mathbb{Z}^- \to \mathbb{Z}/2 \to 0$ dizisinde $c = 1$ sınıfının $b = 1$ kaldırması vardır ve $sb - b = -2$, $-1$'in görüntüsüdür. Demek ki yitirilen sınıf $\mathbb{Z}/2$'nin üretecine gider ve beş grup şu tam diziyi oluşturur:
$$ 0 \to 0 \to 0 \to \mathbb{Z}/2 \xrightarrow{\ \sim\ } T^1(\mathbb{Z}^-) . $$
Aşikâr etkide, yani $\mathbb{Z}$ üzerinde $s = 1$ iken, $T^1(\mathbb{Z})$ grubu $\{a : 2a = 0\} = 0$'dır ve hiçbir şey yitirilemez.
:::

## Grubun arkasındaki kompleks

$T^1(A)$ grubu, bir koçevrim grubunun bir kosınır grubuna göre bölüm grubudur. Kompleksi şudur:
$$ A \xrightarrow{\ s - 1\ } A \xrightarrow{\ s + 1\ } A \xrightarrow{\ s - 1\ } A \xrightarrow{\ s + 1\ } \cdots $$ {#eq:drvf-c2-complex}
Burada ilk terim $0$ derecesindedir. Bileşkeler $s^2 - 1 = 0$'dır. $0$ derecesindeki kohomoloji $A^{C_2}$, $1$ derecesindeki ise $T^1(A)$'dır. Demek ki yitirilen elemanlar, komplekslerin bir kısa tam dizisinin uzun tam kohomoloji dizisinden gelir. Kompleks sürer ve $T^2, T^3, \dots$ gruplarını da bekleyebiliriz.

Bu tek funktör için şanslıydık: $s$ ile yazılan bir formül vardı. Bölümün soruları ise her soldan tam $F$ funktörü hakkındadır.

1. Yalnızca $A$'ya ve $F$'ye bağlı olan ve yitirilen elemanları alan bir grup her zaman var mıdır? @sec:drvf-derived kısmı böyle grupların bir dizisini kurar.
2. Başkaları da var mıdır, yoksa bunlar biricik midir? $T^1$ bunlardan biri midir? @sec:drvf-universal kısmı iki soruyu da yanıtlar.
3. Büyük olan injektif nesneler olmadan bunlar nasıl hesaplanır? Araç @sec:drvf-acyclic kısmındadır.

::: check chk:drvf-opening
1. $s$, $A = \mathbb{Z}^2$'nin iki koordinatının yerlerini değiştirsin. $T^1(A)$'yı hesaplayın.
2. $A$, $\mathbb{Z}[C_2]$ üzerinde, $2$ ile çarpmanın birebir örten olduğu bir modül olsun. $T^1(A) = 0$ olması neden doğrudur?
:::
