---
title: Büyük kümelerde düzen
source: content/F8-model-theory/02-compactness-uses/08-cpct-ramsey.md
source_hash: "3e0659de"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her doğal sayı ikilisini kırmızıya ya da maviye boyayın. @thm:club-ramsey gereğince, renklendirmenin kuralı ne olursa olsun, bütün ikililerinin rengi aynı olan sonsuz bir küme vardır. Bu teoreme daha büyük alt kümeler ve daha çok renk için ihtiyacımız var ve sonlu kümeler hakkında ne söylediğini bilmek istiyoruz.

## Sonsuz teorem

Bir $X$ kümesi ve $k \geq 1$ için $[X]^k$, $X$'in tam olarak $k$ elemanlı bütün alt kümelerinin kümesi olsun. $[X]^k$ üzerinde bir $c$ fonksiyonu için, $c$, $[H]^k$ üzerinde sabitse $H \subseteq X$ kümesi *homojendir*. Sıradaki teorem **sonsuz Ramsey teoremi**dir (infinite Ramsey theorem).

::: theorem thm:cpct-infinite-ramsey (Sonsuz kümeler için Ramsey teoremi)
$X$ sonsuz bir küme, $k, r \geq 1$ ve $c \colon [X]^k \to \{1, \dots, r\}$ olsun. O zaman $X$'in sonsuz bir homojen alt kümesi vardır.
:::

::: proof
$k$ üzerinde tümevarım yaparız. $k = 1$ için $c$ fonksiyonu $X$'in elemanlarını renklendirir. Sonsuz bir küme $r$ tane sonlu kümenin birleşimi değildir, dolayısıyla sonsuz sayıda elemanın rengi aynıdır.

Teorem $k$ için geçerli olsun ve $c \colon [X]^{k + 1} \to \{1, \dots, r\}$ olsun. $x_0, x_1, \dots$ elemanlarını ve $X = X_0 \supseteq X_1 \supseteq \cdots$ sonsuz kümelerini seçeriz. $X_i$ verildiğinde $x_i \in X_i$ seçin ve $X_i \setminus \{x_i\}$'nin $k$ elemanlı $s$ alt kümelerini şöyle renklendirin:
$$ c_i(s) = c(\{x_i\} \cup s) . $$
Tümevarım hipotezi gereğince, üzerinde $c_i$'nin tek bir sabit $d_i$ değerini aldığı sonsuz bir $X_{i + 1} \subseteq X_i \setminus \{x_i\}$ kümesi vardır.

$x_i$'ler birbirinden farklıdır ve bütün $j > i$ için $x_j \in X_{i + 1}$ olur. Bir $d$ rengi sonsuz sayıda $i$ için $d_i$'ye eşittir. $H = \{x_i : d_i = d\}$ olsun. $H$'nin $k + 1$ elemanını alın ve $x_i$ bunlardan indisi en küçük olanı olsun. Öbürleri bir $s \subseteq X_{i + 1}$ kümesi oluşturur. Demek ki renk $c_i(s) = d_i = d$'dir.
:::

::: example ex:cpct-divides (Böler ya da bölmez)
$X = \{2, 3, 4, \dots\}$ olsun ve bir $x < y$ ikilisini “$x$, $y$'yi böler mi?” sorusunun cevabıyla renklendirin. @fig:cpct-ramsey ispatın üç adımını gösterir. $x_0 = 2$ alırız. 2'nin katları sonsuz sayıdadır, tek sayılar da öyledir. Tek sayıları seçeriz, dolayısıyla $d_0$ “hayır”dır. Sonra kalan en küçük sayıyı alır ve katlarını çıkarırız, böyle süreriz. Bu, Eratosthenes kalburudur ve $x_0, x_1, x_2, \dots$ asal sayılardır. Hiçbir asal sayı başka bir asal sayıyı bölmez, demek ki $H$ bütün asal sayıların kümesidir. Her adımda katları tutarsak $2, 4, 8, 16, \dots$ ve “evet” rengini elde ederiz. Teorem renklerden birini vaat eder, burada ikisi de ortaya çıkar.
:::

::: figure fig:cpct-ramsey {fig=f8-cpct-ramsey width=0.95}
“Böler” ile yapılan renklendirmede üç adım. Her satır sonsuz bir $X_i$ kümesinin 32'nin altındaki bölümünü gösterir. Satırın ilk sayısı, çemberin içindeki $x_i$'dir. Böldüğü sayılar bir sonraki satırda çıkarılmıştır. Çember içindeki bir sayının, alttaki satırlardaki bütün sayılarla rengi “hayır”dır.
:::

## Sonlu teorem

::: corollary cor:cpct-finite-ramsey (Sonlu kümeler için Ramsey teoremi)
Bütün $k, r, m \geq 1$ için öyle bir $n$ sayısı vardır ki en az $n$ elemanlı her $X$ kümesi için her $c \colon [X]^k \to \{1, \dots, r\}$ fonksiyonunun $m$ elemanlı bir homojen kümesi vardır.
:::

::: proof
$m \geq k$ varsayabiliriz, çünkü homojen bir kümenin bir alt kümesi homojendir. Böyle bir $n$ olmadığını varsayalım. Kötü bir renklendirmesi olan bir kümenin daha küçük her büyüklükte alt kümeleri vardır ve renklendirme bunlar üzerinde de kötüdür. Demek ki her $n$ için, $[\{1, \dots, n\}]^k$'nin $m$ elemanlı homojen kümesi olmayan bir renklendirmesi vardır.

*Adım 1, yeni semboller.* $a_1, a_2, \dots$ sabitlerini ve $k$ yerli $P_1, \dots, P_r$ yüklemlerini alın.

*Adım 2, cümleler.* $\Sigma$, $a_i$'lerin birbirinden farklı olduğunu ve bütün $i_1 < \dots < i_k$ için $P_1, \dots, P_r$'den tam olarak birinin $(a_{i_1}, \dots, a_{i_k})$ için doğru olduğunu söylesin. Bütün $i_1 < \dots < i_m$ ve her $j$ rengi için de, $a_{i_1}, \dots, a_{i_m}$'den alınan artan sıralı $k$-lilerden en az biri için $P_j$'nin yanlış olduğunu söylesin.

*Adım 3, sonlu bir parça.* Bir $n$ için yalnızca $a_1, \dots, a_n$ arasındaki sabitlerden söz eder.

*Adım 4, sonlu parçanın bir modeli.* $\{1, \dots, n\}$ evrenini alın, $a_i$ $i$ olsun ve $P_j$'leri $m$ elemanlı homojen kümesi olmayan bir renklendirmeden okuyun.

Kompaktlık gereğince $\Sigma$'nın bir modeli vardır. Bu model $[\mathbb{N}_{\geq 1}]^k$'nin $r$ renkle bir renklendirmesini verir: $\{i_1 < \dots < i_k\}$'nin rengi, $P_j$'nin doğru olduğu $j$'dir. Bunun $m$ elemanlı homojen kümesi yoktur; bu @thm:cpct-infinite-ramsey ile çelişir.
:::

İspat $n$'nin var olduğunu gösterir, ama bir sınır vermez; en küçük sayının $n = 6$ olduğu $k = r = 2$ ve $m = 3$ için bile vermez. D4 sınırları bir sayımla ispatlar. F13, sonlu ifadenin Paris ve Harrington'a ait küçük bir değişikliğini inceler; bunun Peano aritmetiğinde hiçbir ispatı yoktur.

::: check chk:cpct-ramsey

1. $\mathbb{N}$ içindeki bir $x < y$ ikilisini $x + y$'nin ikili yazılışının son rakamıyla renklendirin. Sonsuz bir homojen kümesi olan her renk için böyle bir küme bulun.
2. @thm:cpct-infinite-ramsey ispatı sonlu sayıda renk olduğunu nerede kullanır?
3. $k = r = 2$ ve $m = 3$ için beş noktanın yetmediğini gösterin.
:::
