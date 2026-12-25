---
title: "Zaman nerede?"
source: content/N16-ergodic-theory/12-amenable-groups/01-flr-opening.md
source_hash: "c26c0b85"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $T$ dönüşümü tek bir zaman doğrusu verir. Şimdi $S$ ve $T$, $X$'in $ST = TS$ olan tersinir dönüşümleri olsun. $i, j \in \mathbb{Z}$ olmak üzere $S^iT^jx$ noktaları bir ızgara oluşturur ve hiçbir nokta bir sonraki nokta değildir. Bir ortalama için sonlu $(i, j)$ ikilisi kümeleri, örneğin kareler seçmemiz gerekir:
$$ A_n f(x) = \frac{1}{n^2} \sum_{0 \le i, j < n} f(S^iT^jx) . $$ {#eq:flr-square-average}

Bölüm 3'te $x$ ve $Tx$'teki ortalamalar yalnızca iki terimde farklıydı. Karede ise bir $S$ adımı indis kümesini $(1, 0)$ kadar kaydırır. $n$ noktalık bir sütun kümeden çıkar ve yeni bir sütun girer. Bu $2n$ noktanın oranı $\frac2n$'dir. Bu oran $0$'a yakınsar, dolayısıyla değişmez bir limit umabiliriz.

## Sınırı büyük olan bir grup

Şimdi $S$ ve $T$, aralarında hiçbir bağıntı olmayan tersinir dönüşümler olsun. Zamanlar $S$, $T$ ve terslerinden oluşan kelimelerdir. Bunlar iki harfli, $a, b$ üzerindeki $F$ serbest grubunu oluşturur; burada $a$ harfi $S$'nin, $b$ harfi $T$'nin yerini tutar (@fig:riem-free-group). Doğal bir sonlu küme, en çok $n$ harfli indirgenmiş kelimelerin $B_n$ yuvarıdır.

::: example ex:flr-free-balls (Serbest grubun yuvarları)
$n \ge 1$ için tam olarak $n$ harfli $4 \cdot 3^{n-1}$ indirgenmiş kelime vardır. Demek ki $\lvert B_n \rvert = 1 + 4(1 + 3 + \dots + 3^{n-1}) = 2 \cdot 3^n - 1$'dir. $B_n$'nin bütün kelimelerini soldan $a$ ile çarpın. Bir kelime, $n$ harfliyse ve $a^{-1}$ ile başlamıyorsa yuvardan çıkar. $n \ge 1$ için bunlar $n$ harfli kelimelerin dörtte üçüdür, yani $3^n$ tanedir. $aB_n$'de aynı sayıda yeni kelime vardır. $A \triangle B$, $A$ ve $B$'nin tam olarak birinde olan noktaların kümesi olsun. O zaman $\lvert aB_n \triangle B_n \rvert / \lvert B_n \rvert = 2 \cdot 3^n / (2 \cdot 3^n - 1)$'dir. $n = 1, 2, 3$ için bu $\frac65$, $\frac{18}{17}$ ve $\frac{54}{53}$'tür. $0$'a değil, $1$'e yakınsar.
:::

Serbest grubun yuvarında noktaların çoğu sınırdadır (@fig:flr-opening). Demek ki $f$'nin ve $f \circ S$'nin $B_n$ üzerindeki ortalamaları birbirine yakın olmayabilir. Sınırı iki adım için birden küçük hâle gelen, sonlu kelime kümelerinden oluşan bir dizi bulunmadığını göreceğiz.

Hangi gruplar için ortalama alabiliriz? Üç yanıt veriyoruz: sınırı küçük olan sonlu kümeler, bütün sınırlı fonksiyonlar üzerinde hiçbir adımın değiştirmediği bir ortalama ve grup üzerinde neredeyse değişmez olan olasılıklar. Bunlar aynı grupları tanımlar (@thm:flr-folner). Sonra Bölüm 3 ve 5'ten geriye ne kaldığını sorarız.

::: check chk:flr-opening
1. @eq:flr-square-average içinde karenin yerine $0 \le i < n$, $0 \le j < k$ koyun. $S$ ve $T$ adımları hangi oranı değiştirir?
2. $B_1$'in ve $aB_1$'in kelimelerini listeleyin. Hangi kelimeler ikisinde de vardır?
:::
