---
title: Bütün alt kümeler üzerinde bir ölçü
source: content/F9-forcing/10-measurable-cardinals/01-msbl-opening.md
source_hash: "bee1eb79"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Lebesgue ölçüsü birçok gerçek sayı kümesine bir sayı verir ama hepsine vermez. $[0, 1]$ aralığının bütün alt kümelerinin ölçülebilir olmasını istiyorsak ölçünün özelliklerinden birinden vazgeçmeliyiz. Alışılmış seçim, ötelemeler altında değişmezliktir. Daha ileri gidip kümeyi de serbest bırakırsak ne olur? Bu soruyu Stefan Banach sordu ve Stanisław Ulam 1930 tarihli bir makalede inceledi [@ulam1930].

## Ulam'ın sorusu

Şu üç özelliği taşıyan bir $m : \mathcal{P}(S) \to [0, 1]$ fonksiyonu olan bir $S$ kümesi var mıdır?

1. $m(S) = 1$.
2. Her $s \in S$ noktası için $m(\{s\}) = 0$.
3. $S$'nin ikişer ikişer ayrık alt kümelerinin her $(A_n)_{n \in \omega}$ dizisi için $m(\bigcup_n A_n) = \sum_n m(A_n)$.

Özellik 2, ucuz cevabı dışlamak için vardır. O olmasaydı bir $a$ noktası seçip $a \in A$ ise $m(A) = 1$, değilse $m(A) = 0$ alabilirdik. Özellik 2 ve 3 birlikte, her sayılabilir kümenin ölçüsünün $0$ olduğunu söyler. Demek ki $S$ sayılamaz olmalıdır. $m$ yalnızca $0$ ve $1$ değerlerini alıyorsa, @thm:club-ulam gereğince $S$ kümesi $\omega_1$ olamaz.

İki durum vardır. $m(A) > 0$ ise ve her $B \subseteq A$ için $m(B) = 0$ ya da $m(B) = m(A)$ ise $A$ kümesine $m$'nin bir *atomu* deyin.

- *Bir $A$ atomu vardır.* O zaman $m'(B) = m(B \cap A) / m(A)$ yine böyle bir fonksiyondur ve yalnızca $0$ ve $1$ değerlerini alır.
- *Atom yoktur.* O zaman $S$'yi eşit ölçülü iki yarıya, sonra dört tane dörtte bire bölebilir ve böyle devam edebiliriz. Bu, $[0, 1]$ aralığının bütün alt kümeleri üzerinde Lebesgue ölçüsünü genişleten bir ölçü verir. Demek ki bu durumda $[0, 1]$ aralığının kendisi Ulam'ın sorusundaki gibi bir kümedir. @exr:msbl-real-valued bunu ispatlar ve bunun CH için ne anlama geldiğini söyler.

Bu bölüm birinci durumu ele alır. İki değerli bir $m$ fonksiyonu, $U = \{A \subseteq S : m(A) = 1\}$ ailesini biliyorsak bilinir. F3'ün Kısım 9.7'sinde olduğu gibi, $m$'nin üç özelliği, $U$'nun $S$ üzerinde sayılabilir kesişimler altında kapalı olan ve temel olmayan bir [[set-ultrafilter|ultrafiltre]] olduğunu söyler. Böylece Ulam'ın sorusu şuna dönüşür:

*Üzerinde sayılabilir kesişimler altında kapalı olan ve temel olmayan bir ultrafiltre bulunan bir küme var mıdır?*

## İlk sonsuz küme fazla küçüktür

$\omega$ üzerinde temel olmayan birçok ultrafiltre vardır (@thm:club-ultrafilter-exists). Bunların hiçbiri sayılabilir kesişimler altında kapalı değildir. $U$ bunlardan biri olsun. $A_n = \{k \in \omega : k > n\}$ kümesinin tümleyeni sonludur, bu yüzden bu küme $U$'dadır (@prop:club-finite-principal). Ama $\bigcap_n A_n = \emptyset$ ve $\emptyset \notin U$.

Bu küçük başarısızlığın, ileride ters yönde ihtiyaç duyacağımız bir sonucu vardır. $f_n : \omega \to \omega$ fonksiyonu şu olsun:
$$ f_n(k) = \max(k - n, 0) . $$ {#eq:msbl-descending}
Bütün $k > n$ için $f_{n + 1}(k) < f_n(k)$ olur. Demek ki her $n$ için $\{k : f_{n + 1}(k) < f_n(k)\} \in U$.

| $k$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | $\dots$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $f_0(k)$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | $\dots$ |
| $f_1(k)$ | 0 | 0 | 1 | 2 | 3 | 4 | 5 | $\dots$ |
| $f_2(k)$ | 0 | 0 | 0 | 1 | 2 | 3 | 4 | $\dots$ |
| $f_3(k)$ | 0 | 0 | 0 | 0 | 1 | 2 | 3 | $\dots$ |

İki fonksiyonu, $U$'daki bir küme üzerinde ne yaptıklarına göre karşılaştırın. O zaman $f_0 > f_1 > f_2 > \dots$ fonksiyonların sonsuz azalan bir dizisidir, oysa tablonun her sütunu yalnızca sonlu kez azalabilir. Ultrakuvvetlerin diliyle: $(\omega, <)^\omega / U$ ultrakuvveti $(\omega, <)$ ile aynı cümleleri sağlar ama bir iyi sıralama değildir.

Şimdi $U$'nun, bir $S$ kümesi üzerinde, sayılabilir kesişimler altında kapalı olduğunu varsayalım. $f_0, f_1, \dots$, $S$'den ordinallere giden ve her $n$ için $B_n = \{s : f_{n + 1}(s) < f_n(s)\} \in U$ koşulunu sağlayan fonksiyonlar olsun. $\bigcap_n B_n$ kümesi $U$'dadır, bu yüzden boş değildir. İçinde bir $s$ noktası alın. O zaman $f_0(s) > f_1(s) > f_2(s) > \dots$ ordinallerin sonsuz azalan bir dizisidir ve bu olanaksızdır.

Demek ki böyle bir küme üzerinde fonksiyonların sonsuz azalan dizileri yoktur. Bizim için ana özellik budur ve onu iki kez kullanacağız. Kısım 10.3'te bir en küçük fonksiyon verir. Kısım 10.4'te evrenin ultrakuvvetinin iyi temelli olduğunu gösterir.

::: check chk:msbl-opening
1. $m$, $S$ üzerinde 1 ile 3 arasındaki özellikleri taşıyan bir fonksiyon olsun ve $f : S \to T$, her $t \in T$ için $m(f^{-1}(\{t\})) = 0$ olan bir dönüşüm olsun. $T$ üzerinde böyle bir fonksiyon bulun.
2. $U$, $\langle \{5\} \rangle$ temel ultrafiltresi ise $\omega$ için verilen argüman nerede bozulur? @eq:msbl-descending ile verilen fonksiyonlardan hangileri bu $U$'daki bir küme üzerinde eşittir?
3. $U$, $S$ üzerinde sayılabilir kesişimler altında kapalı olan bir ultrafiltre olsun ve $g : S \to \mathbb{N}$ bir fonksiyon olsun. $g$'nin $U$'daki bir küme üzerinde sabit olduğunu gösterin.
:::
