---
title: Sonsuz güvercin yuvası ilkesi
source: content/D1-discrete-mathematics/04-pigeonhole/06-infinite-pigeonhole.md
source_hash: "545815db"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonsuz sayıda nesneyi sonlu sayıda kutuya koyun. O zaman bir kutuya sonsuz sayıda nesne düşer. Bu, ilkenin sonsuz biçimidir. Hiçbir şeyi saymaz ama @thm:pigeonhole ile aynı yapıya sahiptir ve Bölüm 14'teki Ramsey teorisinin ilk adımıdır.

::: theorem thm:pigeonhole-infinite (Sonsuz güvercin yuvası ilkesi)
$A$ bir [[infinite-set|sonsuz küme]], $B$ bir [[finite-set|sonlu]] küme ve $f : A \to B$ bir fonksiyon olsun. O zaman bir $b \in B$ için $f^{-1}(b)$ lifi sonsuzdur.
:::

::: lean thm:pigeonhole-infinite
:::

Buna **sonsuz güvercin yuvası ilkesi** (infinite pigeonhole principle) denir. Başka bir deyişle: sonlu sayıda sonlu kümenin birleşimi sonludur.

::: proof
Her $f^{-1}(b)$ lifinin sonlu olduğunu varsayın. Lifler ayrıktır ve birleşimleri $A$'dır. Bu yüzden @thm:sum-rule gereğince $A$ kümesi sonludur ve $\lvert A \rvert = \sum_{b \in B} \lvert f^{-1}(b) \rvert$ olur. Bu, $A$'nın sonsuz olduğu varsayımıyla çelişir.
:::

İspat hangi lifin sonsuz olduğunu söylemez ve çoğu zaman kimse bunu bilmez. $\pi = 3.14159\ldots$ sayısının ondalık basamaklarını yazın. Sonsuz sayıda basamak yeri ve on basamak vardır, bu yüzden bir basamak sonsuz sayıda yerde görünür. $\pi$ irrasyonel olduğundan ondalık açılımı tekrar eden bir blokla bitmez, bu yüzden en az iki basamak sonsuz kez görünür. Ama 7 basamağının sonsuz kez göründüğünü kimse ispatlamadı. Mathlib, @thm:pigeonhole-infinite teoremini `Finite.exists_infinite_fiber` olarak ifade eder.

Diziler için teorem şöyle okunur.

::: corollary cor:pig-constant-subsequence (Sabit bir alt dizi)
$(a_n)_{n \ge 1}$ yalnızca sonlu sayıda değer alan bir dizi olsun. O zaman $(a_n)$ dizisinin sabit bir alt dizisi vardır.
:::

::: proof
@thm:pigeonhole-infinite teoremini, pozitif tam sayılardan değerlerin sonlu kümesine giden $n \mapsto a_n$ dönüşümüne uygulayın. Bir $v$ değerinin sonsuz bir lifi vardır: $\{n_1 < n_2 < n_3 < \cdots\}$. O zaman $a_{n_1}, a_{n_2}, \dots$ bütün terimleri $v$'ye eşit olan bir alt dizidir.
:::

::: lean cor:pig-constant-subsequence
:::

## Sonsuz monoton alt diziler

Erdős-Szekeres teoreminin sonsuz bir biçimi vardır. İspatı @thm:pigeonhole-infinite teoremini tekrar tekrar kullanır ve bu tekrarlı kullanım, Bölüm 14'teki sonsuz Ramsey teoreminin örüntüsüdür.

::: proposition prop:pig-infinite-monotone (Sonsuz monoton alt diziler)
Gerçek sayılardan oluşan her $(a_n)_{n \ge 1}$ dizisinin ya kesin artan ya da artmayan bir alt dizisi vardır.
:::

::: proof
$i < j$ indisleri için $a_i < a_j$ ise $(i, j)$ ikilisine *yukarı*, $a_i \ge a_j$ ise *aşağı* deyin. $i_1 < i_2 < \cdots$ indislerini ve $S_0 \supseteq S_1 \supseteq \cdots$ sonsuz kümelerini adım adım seçeriz.

$S_0 = \{1, 2, 3, \dots\}$ ile başlayın. $k \ge 1$ adımında $i_k$, $S_{k-1}$ kümesinin en küçük elemanı olsun. $S_{k-1}$ içinde $j > i_k$ olan her $j$, $(i_k, j)$ ikilisini yukarı ya da aşağı yapar. Bu, sonsuz bir kümeden iki renkli bir kümeye giden bir dönüşümdür. @thm:pigeonhole-infinite gereğince bir rengin, buna $c_k$ deyin, lifi sonsuzdur ve $S_k$ kümesini bu lif olarak alırız. O zaman $S_k \subseteq S_{k-1}$ olur, $S_k$ içindeki bütün elemanlar $i_k$'den büyüktür ve her $j \in S_k$ için $(i_k, j)$ ikilisi $c_k$ rengindedir.

$l > k$ için $i_l \in S_{l-1} \subseteq S_k$ olduğundan, $k < l$ olan her $(i_k, i_l)$ ikilisi $c_k$ rengindedir: renk yalnızca ilk indise bağlıdır. Şimdi @thm:pigeonhole-infinite teoremini bir kez daha, $k \mapsto c_k$ dönüşümüne uygulayın. Bir $c$ rengi sonsuz sayıda $k$ için $c_k$ rengidir, örneğin $k_1 < k_2 < \cdots$ için. $c$ yukarı ise $a_{i_{k_1}} < a_{i_{k_2}} < \cdots$ olur. $c$ aşağı ise $a_{i_{k_1}} \ge a_{i_{k_2}} \ge \cdots$ olur.
:::

::: lean prop:pig-infinite-monotone
:::

N1 Bölüm 3, aynı olguyu tepelerle, yani kendinden sonraki her terimden büyük ya da ona eşit olan terimlerle ispatlar ve onu Bolzano-Weierstrass teoremi için kullanır. Buradaki ispat, gerçek sayılar üzerinde iki terimin karşılaştırılmasından başka bir sıralama kullanmaz. Bu yüzden her ikiliye iki renkten birini veren herhangi bir kural için çalışır. Bu, ikililer için sonsuz Ramsey teoremidir ve Bölüm 14 onu aynı adımlarla ispatlar.

@thm:erdos-szekeres, önermenin bir sınırla verilmiş sonlu biçimidir: $rs + 1$ terim yeterlidir. Sonsuz biçimde belirtilecek bir sınır yoktur. Bölüm 14'te bu iki biçim Ramsey sayılarında yeniden bir araya gelir.

::: check chk:pig-infinite
1. Sonsuz sayıda tam sayı arasında, 7'ye bölmede aynı kalanı veren sonsuz sayıda tam sayı bulunduğunu gösterin.
2. $B$ sonsuz olduğunda @thm:pigeonhole-infinite geçerli midir? Bir örnek verin.
3. @prop:pig-infinite-monotone ispatını $a_n = (-1)^n/n$ dizisi için üç adım boyunca uygulayın. $c_1, c_2, c_3$ renkleri ne çıkar ve ispat hangi monoton alt diziyi verir?
:::
