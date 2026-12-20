---
title: Kümelerin indisli aileleri
source: content/F1-proofs/04-sets/05-indexed-families.md
source_hash: "2bc023d4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki kümenin birleşimi üç kümeye genişler ve @prop:sets-basic-laws gereğince parantezlerin önemi yoktur. Çoğu zaman birçok kümenin, hatta sonsuz sayıda kümenin birleşimine aynı anda ihtiyaç duyarız. Her kümeye bir indisle ad veririz, örneğin $A_1, A_2, A_3, \dots$, ve hepsinin birleşimini oluştururuz.

::: definition def:indexed-union (Bir ailenin birleşimi ve kesişimi)
$I$ bir küme olsun ve her $i \in I$ için $A_i$ bir küme olsun. $A_i$ kümeleri, $I$ indis kümesiyle bir **indisli aile** (indexed family) $(A_i)_{i \in I}$ oluşturur. Ailenin birleşimi ve kesişimi şöyledir:
$$ \bigcup_{i \in I} A_i = \{x \mid x \in A_i \text{, en az bir } i \in I\}, \qquad \bigcap_{i \in I} A_i = \{x \mid x \in A_i \text{, her } i \in I\} . $$
Kesişim için $I$'nın boş olmamasını isteriz.
:::

Bir ailenin birleşimi, Bölüm 2'deki “vardır” niceleyicisine, kesişimi ise “her” niceleyicisine karşılık gelir. $I = \{1, 2\}$ olduğunda ailenin birleşimi $A_1 \cup A_2$, kesişimi $A_1 \cap A_2$ olur. Demek ki tanım, @sec:set-operations kısmındaki işlemleri genişletir. $I = \{1, 2, 3, \dots\}$ olduğunda $\bigcup_{n=1}^{\infty} A_n$ ve $\bigcap_{n=1}^{\infty} A_n$ yazarız. Üstteki $\infty$ işareti yalnızca indisin bütün pozitif tam sayıları dolaştığını söyler.

Kesişim için neden $I \neq \varnothing$ gerekir? $I$ boşsa “her $i \in I$ için $x \in A_i$” önermesi her $x$ nesnesi için boş yere doğrudur. O zaman kesişim her nesneyi içerirdi ve @sec:russell-paradox böyle bir topluluğun küme olmadığını gösterir. Bir $U$ evrensel kümesi içinde boş kesişimin $U$ olduğu üzerinde anlaşabiliriz, ama buna ihtiyacımız yok.

::: example ex:sets-finite-family (Üç kümelik bir aile)
$A_1 = \{1, 2\}$, $A_2 = \{2, 3, 4\}$ ve $A_3 = \{3, 4, 5, 6\}$ olsun; bu, $I = \{1, 2, 3\}$ olan bir ailedir. Birleşim $\{1, 2, 3, 4, 5, 6\}$ kümesidir. Kesişim boştur: hiçbir sayı üç kümenin hepsinde yoktur. Yine de ailenin ardışık her iki kümesi kesişir: $A_1 \cap A_2 = \{2\}$ ve $A_2 \cap A_3 = \{3, 4\}$. Bir elemanın kesişimde olması için her sınavı geçmesi gerekir.
:::

## Aralık aileleri

En ilginç sonuçları sonsuz aileler verir. Sayı doğrusunun aralıklarıyla iki örnek görelim.

::: example ex:sets-union-intervals (Aralıkların birleşimi)
$n = 2, 3, 4, \dots$ için $A_n = (\tfrac1n, 1]$ olsun. Şunu iddia ediyoruz:
$$ \bigcup_{n=2}^{\infty} \left(\tfrac1n, 1\right] = (0, 1] . $$
@fig:indexed-union içindeki resim ilk aralıkları gösterir. Aralıklar sola doğru büyür ve 0'a hiç ulaşmaz.

Önce $\subseteq$ kapsamasına bakalım. $x$ birleşimde olsun. O zaman bir $n \geq 2$ için $x \in (\tfrac1n, 1]$ olur. Yani $0 < \tfrac1n < x \leq 1$ ve $x \in (0, 1]$ bulunur.

Şimdi $\supseteq$ kapsaması. $x \in (0, 1]$ olsun. O zaman $1/x$ pozitif bir gerçek sayıdır ve $n \geq 2$ ile $n > 1/x$ koşullarını sağlayan bir tam sayı $n$ vardır. Bu durumda $\tfrac1n < x$ olur, yani $x \in (\tfrac1n, 1] = A_n$ ve $x$ birleşimdedir. 0 sayısı hiçbir $A_n$ içinde değildir, bu yüzden birleşimde yer almaz.
:::

::: figure fig:indexed-union {fig=f1-indexed-union width=0.9}
$n = 2$ ile $8$ arasında $A_n = (\tfrac1n, 1]$ aralıkları; her biri sol ucunda açık, 1'de kapalıdır. En alttaki çubuk, bütün $n \geq 2$ için bunların birleşimidir: 0'da açık olan $(0, 1]$ aralığı.
:::

İspatta gerçek sayılar hakkında tek bir olgu kullandık: her $t$ gerçek sayısı için $n > t$ olan bir tam sayı $n$ vardır. Bu olgu Arşimet özelliğidir. Okuldan bilirsiniz; gerçek sayılar üzerine olan cilt onu $\mathbb{R}$'nin aksiyomlarından ispatlar.

::: example ex:sets-intersection-intervals (Boş bir kesişim)
$n = 1, 2, 3, \dots$ için $B_n = (0, \tfrac1n)$ olsun. Şunu iddia ediyoruz:
$$ \bigcap_{n=1}^{\infty} \left(0, \tfrac1n\right) = \varnothing . $$
Bir $x$ sayısının kesişimde olduğunu varsayalım. O zaman $x \in B_1$ olur, yani $x > 0$. $n > 1/x$ olan bir tam sayı $n$ alın. O zaman $\tfrac1n < x$ olur, yani $x \notin B_n$ ve $x$ sonuçta kesişimde değildir. Bu bir çelişkidir, dolayısıyla kesişim boştur.
:::

@fig:indexed-intersection içindeki resim $B_n$ çubuklarını gösterir. Her pozitif sayı bir noktada çubuklardan çıkar: $x = 0.3$ sayısı $B_1$, $B_2$ ve $B_3$ içindedir ama $B_4 = (0, 0.25)$ içinde değildir. Bunu ailenin sonlu bir parçasıyla karşılaştırın. Her $N$ için $B_1 \cap \dots \cap B_N$ kesişimi $B_N = (0, \tfrac1N)$ olur ve bu boş değildir. Yani ailenin her sonlu parçasının kesişimi boş değildir, bütün ailenin kesişimi ise boştur. Sonsuz aileler, sonlu ailelerin gösteremeyeceği biçimlerde davranabilir.

::: figure fig:indexed-intersection {fig=f1-indexed-intersection width=0.9}
$n = 1$ ile $7$ arasında $B_n = (0, \tfrac1n)$ aralıkları; iki ucunda da açıktır. $x = 0.3$ noktasındaki kesikli doğru $B_1$, $B_2$ ve $B_3$ ile kesişir ama $B_4$ ile kesişmez, çünkü $\tfrac14 < 0.3$. Hiçbir sayı bütün çubukların içinde değildir.
:::

## Aileler için De Morgan yasaları

@sec:set-algebra kısmındaki yasalar ailelere genişler. İşte De Morgan yasaları. İspatları, “ve” ile “veya” için De Morgan yasalarının yerine Bölüm 2'deki niceleyicilerin değillemesini kullanır.

::: proposition prop:sets-de-morgan-families (Aileler için De Morgan yasaları)
$(A_i)_{i \in I}$, $U$ evrensel kümesinin alt kümelerinden oluşan bir aile olsun ve $I \neq \varnothing$ olsun. O zaman
$$ \Bigl(\bigcup_{i \in I} A_i\Bigr)^{c} = \bigcap_{i \in I} A_i^{c} \quad\text{ve}\quad \Bigl(\bigcap_{i \in I} A_i\Bigr)^{c} = \bigcup_{i \in I} A_i^{c} . $$
:::

::: proof
Her $x \in U$ için $x \notin \bigcup_i A_i$ önermesi “değil ($x \in A_i$ olan bir $i$ vardır)” demektir. Bölüm 2'deki değilleme kuralına göre bu, “her $i$ için $x \notin A_i$”, yani $x \in \bigcap_i A_i^{c}$ demektir. İkinci yasa, “her” niceleyicisinin değillemesinden aynı biçimde çıkar.
:::

::: lean prop:sets-de-morgan-families
:::

İndis kümesi yalnızca tam sayılardan oluşan bir küme değil, herhangi bir küme olabilir. Her $r$ gerçek sayısı için $L_r = \{(x, y) \in \mathbb{R}^2 \mid y = x + r\}$ doğrusu bir nokta kümesidir ve $(L_r)_{r \in \mathbb{R}}$, indis kümesi $\mathbb{R}$ olan bir ailedir. Birleşimi bütün düzlemdir ve ailenin birbirinden farklı iki doğrusu ayrıktır. Bölüm 5, bir ailenin indis kümesinden kümelere giden bir fonksiyon olduğunu gösterir.

::: check chk:sets-families
1. $n \in \mathbb{N}$ için $A_n = \{n, n + 1\}$ olsun. $\bigcup_{n \in \mathbb{N}} A_n$ ve $A_3 \cap A_4$ kümelerini bulun.
2. $\bigcup_{n=1}^{\infty} [0, n]$ ve $\bigcap_{n=1}^{\infty} [0, \tfrac1n]$ kümelerini bulun.
3. Madde 2'deki kesişim neden boş değildir, oysa @ex:sets-intersection-intervals örneğindeki kesişim boştur?
:::
