---
title: Her yerde aynı görünen diziler
source: content/F8-model-theory/02-compactness-uses/09-cpct-indiscernibles.md
source_hash: "86170025"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$a_0 < a_1 < a_2 < \cdots$ rasyonel sayılarını alın. $\{<\}$ dilinde hiçbir formül $(a_0, a_1)$ ikilisi ile $(a_5, a_{70})$ ikilisi arasında bir fark görmez. Ramsey teoremi her sonsuz dizinin yakınında böyle diziler bulur.

## Tanım ve örnekler

::: definition def:cpct-indiscernible (Ayırt edilemez dizi)
$\mathfrak{M}$ bir $\mathcal{L}$-yapısı, $A \subseteq M$ ve $I$ bir doğrusal sıralama olsun. $(a_i)_{i \in I}$, $M$'nin elemanlarından ya da $M$ içinde hepsi aynı uzunlukta olan sıralılardan oluşan bir aile olsun. Bütün $n$, bütün $\varphi(x_1, \dots, x_n)$ $\mathcal{L}(A)$-formülleri ve $I$ içindeki bütün $i_1 < \dots < i_n$ ve $j_1 < \dots < j_n$ için
$$ \mathfrak{M} \models \varphi(a_{i_1}, \dots, a_{i_n}) \iff \mathfrak{M} \models \varphi(a_{j_1}, \dots, a_{j_n}) $$
geçerliyse bu aileye $A$ üzerinde bir **ayırt edilemez dizi** (indiscernible sequence) denir. “$A$ üzerinde” demezsek $A = \emptyset$ demek isteriz.
:::

$x_1 = x_2$ formülü, üyelerin ya hepsinin eşit ya da hepsinin farklı olduğunu gösterir. Sabit bir dizi ayırt edilemezdir, ama ilginç değildir. Tanım yalnızca artan sıradaki sıralıları karşılaştırır. Denklik farklı indislerin bütün sıralıları için geçerliyse dizinin *her sırada ayırt edilemez* olduğunu söyleriz.

::: example ex:cpct-indiscernibles (Üç örnek ve bir başarısızlık)

1. $(\mathbb{Q}, <)$ içinde her artan dizi ayırt edilemezdir. @thm:dfn-dlo-qe gereğince bir formül niceleyicisiz bir formüle denktir ve bu formül yalnızca elemanların sırasını görür. Dizide “her sırada ayırt edilemez” olma özelliği yoktur; bunun nedeni $x_1 < x_2$ formülüdür.
2. $V$, bir $K$ cismi üzerinde, her skaler için bir fonksiyon sembolüyle, bir vektör uzayı olsun. Bir tabanın farklı elemanlarından oluşan her $(b_i)$ dizisi her sırada ayırt edilemezdir. $(i_1, \dots, i_n)$ ve $(j_1, \dots, j_n)$ farklı indislerin sıralılarıysa, tabanın en az bir permütasyonu her $s$ için $b_{i_s}$'yi $b_{j_s}$'ye götürür. Bu permütasyon birebir örten bir doğrusal dönüşüme genişler (@thm:fld-free-on-basis). Bu, yapının bir otomorfizmasıdır, dolayısıyla her formülün doğruluğunu korur.
3. $(t_i)$, $\mathbb{Q}$ üzerinde birlikte cebirsel bağımsız olan farklı karmaşık sayılar olsun. $\mathbb{C}$ cisminde bunlar her sırada ayırt edilemezdir. Bir $B$ aşkınlık tabanına aittirler (@thm:aclo-degree-invariant). $B$'nin bir permütasyonu $\mathbb{Q}(B)$'nin bir otomorfizmasını verir ve bu, $\mathbb{C}$'nin bir otomorfizmasına genişler (@thm:aclo-uniqueness).
4. $(\mathbb{Z}, <)$ içinde, üyeleri birbirinden farklı olan sonsuz bir ayırt edilemez dizi yoktur. $a_0, a_1, a_2$, $I$'nın sırasında üyeler olsun. $a_0$ ile $a_1$'in kesin olarak arasında tam olarak $d$ tam sayı varsa bunu bir formül söyler, dolayısıyla aynısı $a_1, a_2$ için ve $a_0, a_2$ için doğrudur. Ama farklı üç tam sayının uzaklıkları eşit olamaz.
:::

## Teorem

Son örnek, bir elemanter genişlemeye geçmek zorunda olduğumuzu gösterir.

::: theorem thm:cpct-indiscernibles (Ayırt edilemez diziler vardır)
$\mathfrak{M}$ bir $\mathcal{L}$-yapısı, $A \subseteq M$, $(b_n)_{n \in \mathbb{N}}$ $M$ içinde bir dizi ve $I$ bir doğrusal sıralama olsun. O zaman $\mathfrak{M}$'nin bir $\mathfrak{N}$ elemanter genişlemesi ve $N$ içinde, $A$ üzerinde ayırt edilemez olan ve şu özelliği taşıyan bir $(a_i)_{i \in I}$ dizisi vardır. Bir $\varphi$ $\mathcal{L}(A)$-formülü $\mathfrak{M}$ içinde bütün $m_1 < \dots < m_n$ için $(b_{m_1}, \dots, b_{m_n})$ hakkında doğruysa, $\mathfrak{N}$ içinde $I$'daki bütün $i_1 < \dots < i_n$ için $(a_{i_1}, \dots, a_{i_n})$ hakkında doğrudur.
:::

Özel olarak $b_n$'ler birbirinden farklıysa $a_i$'ler de farklıdır.

::: proof
*Adım 1, yeni semboller.* $M$'nin elemanlarının adlarını ve her $i \in I$ için yeni bir $d_i$ sabiti alın.

*Adım 2, cümleler.* $\Sigma$ üç kümenin birleşimi olsun:

1. $\operatorname{Diag}_{\mathrm{el}}(\mathfrak{M})$ elemanter diyagramı;
2. $(b_n)$'den alınan bütün artan sıralılar için doğru olan $\varphi$ $\mathcal{L}(A)$-formülleri için, $i_1 < \dots < i_n$ olan bütün $\varphi(d_{i_1}, \dots, d_{i_n})$;
3. $i_1 < \dots < i_n$, $j_1 < \dots < j_n$ ve $\varphi$ bir $\mathcal{L}(A)$-formülü olmak üzere bütün $\varphi(d_{i_1}, \dots, d_{i_n}) \leftrightarrow \varphi(d_{j_1}, \dots, d_{j_n})$.

*Adım 3, sonlu bir parça.* İndisleri $i_1 < \dots < i_q$ olan sonlu sayıda $d_i$ sabiti içerir. $\varphi_1, \dots, \varphi_p$, üçüncü türden cümlelerindeki formüller olsun ve $\varphi_s$'nin $n_s$ değişkeni olsun.

*Adım 4, sonlu parçanın bir modeli.* $k \geq 1$ her $n_s$'den büyük ya da ona eşit olsun. Doğal sayıların bir $\{m_1 < \dots < m_k\}$ kümesini, aşağıdakini sağlayan bütün $s$'lerin kümesiyle renklendirin:
$$ \mathfrak{M} \models \varphi_s(b_{m_1}, \dots, b_{m_{n_s}}) . $$
En çok $2^p$ renk vardır. @thm:cpct-infinite-ramsey gereğince sonsuz bir $H$ homojen kümesi vardır. $m_1 < \dots < m_{n_s}$, $H$ içinde olsun. $k$ tane oluncaya kadar $H$'nin daha büyük elemanlarını ekleyebiliriz. Demek ki $\varphi_s$'nin $(b_{m_1}, \dots, b_{m_{n_s}})$ için doğru olup olmadığına $H$'nin $k$ elemanlı alt kümelerinin ortak rengi karar verir ve cevap $H$ içindeki bütün artan sıralılar için aynıdır. Şimdi $h_1 < \dots < h_q$, $H$'nin elemanları olsun ve $d_{i_1}, \dots, d_{i_q}$'ya $b_{h_1}, \dots, b_{h_q}$ değerlerini verin. O zaman $\mathfrak{M}_M$ bu değerlerle sonlu parçayı sağlar: ikinci türü formüllerin seçimi gereğince, üçüncü türü $H$'nin seçimi gereğince.

Kompaktlık gereğince $\Sigma$'nın bir modeli vardır. @prop:mstr-diagram gereğince onu $\mathfrak{M}$'nin bir $\mathfrak{N}$ elemanter genişlemesi olarak alabiliriz; $a_i$ de $d_i$'nin değeridir.
:::

$b_n$'ler hepsi aynı uzunlukta olan sıralılarsa aynı ispat, sabitlerin bir $d_i$ sıralısıyla işler.

::: example ex:cpct-far-apart (Birbirinden uzaklaşan sayılar)
$\mathfrak{M} = (\mathbb{N}, <)$, $b_n = n$ ve $I = \mathbb{Z}$ olsun. Teorem, $\cdots < a_{-1} < a_0 < a_1 < \cdots$ elemanları olan bir elemanter genişleme verir. @ex:cpct-indiscernibles örneğinin dördüncü maddesindeki gibi, bunlardan ikisinin uzaklığı hiçbir zaman sonlu değildir. Demek ki $b_n$ ile $b_{n + 1}$'in uzaklığı 1 olduğu hâlde $a_i$ ile $a_{i + 1}$ arasında sonsuz sayıda eleman vardır. Yeni dizi, eskisinin bütün artan sıralıları için doğru olanı korur, ama komşular için doğru olanı korumaz.
:::

Bölüm 11 bir adım daha ileri gider. Her elemanın, böyle bir dizideki bir terimin değeri olduğu modeller kurar ve o zaman $I$'nın otomorfizmaları modelin otomorfizmalarını verir.

::: check chk:cpct-indiscernibles

1. $1, 2, 3, \dots$ dizisi $(\mathbb{Q}, <)$ içinde ayırt edilemez midir? Ya $(\mathbb{Q}, <, +)$ içinde?
2. Bir dizi $A$ üzerinde ayırt edilemez ve $A' \subseteq A$. Dizi $A'$ üzerinde ayırt edilemez midir? $I$'nın en az iki elemanı varsa, üyeleri farklı olan bir dizinin bir üyesi $A$ içinde olabilir mi?
3. @thm:cpct-indiscernibles ispatı $k$'nin her $n_s$'den büyük ya da ona eşit olduğunu nerede kullanır?
:::
