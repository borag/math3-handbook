---
title: Çarpma
source: content/F3-set-theory/05-ordinal-arithmetic/02-oar-multiplication.md
source_hash: "0104f6c3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Doğal sayılar için $m \cdot n$, $m$'nin kendisiyle $n$ kez toplanmasıdır. Ordinaller için $\alpha \cdot \beta$, $\alpha$'nın kendisiyle $\beta$ kez toplanmasıdır ve her limit adımında supremum alınır. $\alpha \cdot \beta$'nın sıra tipi, $\alpha$'nın $\beta$ kopyasından oluşan bir sıradır.

## Tanım

::: definition def:oar-multiplication (Ordinal çarpma)
$\alpha$ ve $\beta$ ordinalleri için $\alpha \cdot \beta$ çarpımı, $\beta$ üzerinde özyinelemeyle şöyle tanımlanır:

1. $\alpha \cdot 0 = 0$;
2. $\alpha \cdot (\beta + 1) = \alpha \cdot \beta + \alpha$;
3. $\lambda$ bir limit ordinal ise $\alpha \cdot \lambda = \sup \{\alpha \cdot \beta : \beta < \lambda\}$.

Bu işleme **ordinal çarpma** (ordinal multiplication) denir.
:::

::: lean def:oar-multiplication
:::

Toplamada olduğu gibi, @thm:tfr-recursion $\beta \mapsto \alpha \cdot \beta$ fonksiyonunu verir ve doğal sayılar için tanım alışılmış çarpımdır. 2. durum $\alpha \cdot 1 = \alpha$ ve $\alpha \cdot 2 = \alpha + \alpha$ sonucunu verir. Bu yüzden Bölüm 3'teki $\omega \cdot 2$ adı artık $\omega + \omega$ toplamıdır. 3. durum şunu verir:

$$
2 \cdot \omega = \sup \{2 \cdot n : n < \omega\} = \sup \{0, 2, 4, \dots\} = \omega .
$$

Yani $2 \cdot \omega = \omega$ iken $\omega \cdot 2 = \omega + \omega > \omega$ olur ve çarpma değişmeli değildir.

## Sıra tipi olarak çarpımlar

::: definition def:oar-ordered-product (Sıralı çarpım)
$A$ ve $B$ doğrusal sıralamalar olsun. Bunların *sıralı çarpımı* $A \otimes B$, $A \times B$ kümesinin şu sıralamayla donatılmış hâlidir:

$$
(a, b) < (a', b') \iff b < b', \text{ ya da } b = b' \text{ ve } a < a' .
$$
:::

::: lean def:oar-ordered-product
:::

Sıralama önce ikinci koordinatları karşılaştırır. Bu yüzden $A \otimes B$, $A$'nın kopyalarından oluşan bir sıradır: her $b \in B$ için bir kopya $A \times \{b\}$ vardır ve kopyalar $B$'nin sırasıyla dizilir. Bu, iki koordinatın ters sırayla okunduğu Bölüm 3'teki sözlük sıralamasıdır. $A$ ve $B$ iyi sıralamalar ise $A \otimes B$ de bir iyi sıralamadır; bu, @prop:wo-lex-product önermesinin $B \times A$ için uygulanmasından çıkar.

::: proposition prop:oar-mul-type (Sıra tipi olarak çarpım)
$A$ ve $B$ iyi sıralamaları için

$$
\operatorname{type}(A \otimes B) = \operatorname{type}(A) \cdot \operatorname{type}(B).
$$ {#eq:oar-mul-type}
:::

::: proof
@prop:oar-add-type ispatında olduğu gibi, $\beta$ üzerinde tümevarımla yalnızca $\alpha$ ve $\beta$ ordinallerini ele almak yeter.

1. $\alpha \otimes 0$ kümesi boştur ve tipi $0$'dır.
2. $\alpha \otimes (\beta + 1)$ sıralaması, $\alpha \otimes \beta$ sıralamasını ve ardından $\alpha$'nın bir kopyası olan $\alpha \times \{\beta\}$ kümesini içerir. Dolayısıyla $(\alpha \otimes \beta) \oplus \alpha$ ile izomorftur. @prop:oar-add-type ve hipotez gereğince bunun tipi $\alpha \cdot \beta + \alpha$'dır.
3. $\lambda$ bir limit ise $\beta < \lambda$ için $\alpha \otimes \beta$ kümeleri $\alpha \otimes \lambda$ sıralamasının başlangıç dilimleridir ve birleşimleri $\alpha \otimes \lambda$ olur. @lem:oar-union lemmasını uygulayın.
:::

::: lean prop:oar-mul-type
:::

Girişteki iki çarpım şöyle görünür. $2 \otimes \omega$ sıralaması, bir nokta çiftinin $\omega$ kopyasıdır: ilk noktası olan, son noktası olmayan ve her noktanın bir sonraki noktası bulunan bir sıradır, yani $\omega$'nın bir kopyasıdır. $\omega \otimes 2$ sıralaması ise art arda gelen iki $\omega$ kopyasıdır. @fig:oar-omega-times-two içindeki resim iki sırayı gösterir.

::: figure fig:oar-omega-times-two {fig=f3-oar-omega-times-two width=0.9}
$2 \cdot \omega$ ve $\omega \cdot 2$ çarpımları. İlk sıra, bir çiftin $\omega$ kopyasıdır (çiftler parantezle gösterilmiştir) ve yine $\omega$'nın bir kopyasıdır. İkinci sıra, $\omega$'nın iki kopyasıdır. İkinci kopyanın ilk noktasının altında sonsuz çoklukta nokta vardır.
:::

## Çarpmanın yasaları

::: proposition prop:oar-mul-laws (Çarpma yasaları)
Her $\alpha$, $\beta$ ve $\gamma$ ordinali için:

1. $0 \cdot \alpha = 0$ ve $1 \cdot \alpha = \alpha = \alpha \cdot 1$;
2. $(\alpha \cdot \beta) \cdot \gamma = \alpha \cdot (\beta \cdot \gamma)$;
3. $\alpha \cdot (\beta + \gamma) = \alpha \cdot \beta + \alpha \cdot \gamma$ (soldan dağılma);
4. $\alpha > 0$ ve $\beta < \gamma$ ise $\alpha \cdot \beta < \alpha \cdot \gamma$;
5. $\alpha > 0$ ve $\alpha \cdot \beta = \alpha \cdot \gamma$ ise $\beta = \gamma$;
6. $\beta \le \gamma$ ise $\beta \cdot \alpha \le \gamma \cdot \alpha$;
7. $\alpha \cdot \beta = 0$ ise $\alpha = 0$ ya da $\beta = 0$;
8. boş olmayan bir $S$ ordinaller kümesi için $\alpha \cdot \sup S = \sup \{\alpha \cdot \beta : \beta \in S\}$.
:::

::: proof
@prop:oar-mul-type önermesini ve @prop:oar-add-laws yöntemini kullanırız.

1. $0 \times \alpha$ kümesi boştur. $1 \otimes \alpha$ ve $\alpha \otimes 1$ ise $\alpha$'nın kopyalarıdır.
2. $((a, b), c) \mapsto (a, (b, c))$ dönüşümü, $(\alpha \otimes \beta) \otimes \gamma$ sıralamasından $\alpha \otimes (\beta \otimes \gamma)$ sıralamasına bir izomorfizmadır. İki sıralama da önce $c$'yi, sonra $b$'yi, sonra $a$'yı karşılaştırır.
3. $\alpha \otimes (\beta \oplus \gamma)$ sıralaması $\alpha$'nın kopyalarından oluşan bir sıradır: önce $\beta$'nın her elemanı için bir kopya, sonra $\gamma$'nın her elemanı için bir kopya gelir. Bu, izomorfizma farkıyla $(\alpha \otimes \beta) \oplus (\alpha \otimes \gamma)$ sıralamasıdır.
4. $a_0 = 0$, $\alpha$'nın en küçük elemanı olsun. $\beta < \gamma$ ise $\alpha \otimes \beta$, $\alpha \otimes \gamma$ sıralamasının $(0, \beta)$ noktasının altındaki öz dilimidir. İspatı @prop:oar-add-laws içindeki madde 3'te olduğu gibi bitirin.
5. Bu, toplamadaki soldan sadeleştirme gibi, madde 4'ten çıkar.
6. $\beta \times \alpha$ kümesinin birim dönüşümü, $\beta \otimes \alpha$ sıralamasından $\gamma \otimes \alpha$ sıralamasına artan bir dönüşümdür. @lem:oar-embed lemmasını uygulayın.
7. Bir $\alpha \times \beta$ çarpım kümesi ancak çarpanlardan biri boşsa boştur.
8. $\alpha = 0$ için iki taraf da $0$'dır. $\alpha > 0$ için @prop:oar-add-laws içindeki madde 7'nin ispatını, madde 3 yerine madde 4'ü kullanarak tekrarlayın.
:::

::: lean prop:oar-mul-laws
:::

Dolayısıyla $\alpha > 0$ için $\beta \mapsto \alpha \cdot \beta$ bir normal fonksiyondur. Doğal sayıların üç yasası bozulur. Değişme özelliği bozulur, çünkü $2 \cdot \omega \ne \omega \cdot 2$. Sağdan sadeleştirme bozulur, çünkü $1 \cdot \omega = 2 \cdot \omega$. Sağdan dağılma da bozulur:

$$
(\omega + 1) \cdot 2 = (\omega + 1) + (\omega + 1) = \omega + (1 + \omega) + 1 = \omega + \omega + 1 = \omega \cdot 2 + 1 ,
$$

oysa $\omega \cdot 2 + 1 \cdot 2 = \omega \cdot 2 + 2$. Ortadaki adım birleşme özelliğini ve $1 + \omega = \omega$ eşitliğini kullanır. $(\omega + 1) \otimes 2$ sıralamasında, $\omega + 1$'in ilk kopyasındaki fazladan nokta $\omega$'nın ikinci kopyasının önüne düşer ve orada soğurulur. @fig:oar-not-right-distributive içindeki resim bunu gösterir.

::: figure fig:oar-not-right-distributive {fig=f3-oar-not-right-distributive width=0.9}
Sağdan dağılma bozulur. İlk sıra $(\omega + 1) \cdot 2$, yani $\omega + 1$'in iki kopyasıdır. İlk kopyanın fazladan noktası (dolu) $\omega$'nın ikinci kopyasının başında durur ve yalnızca sondaki fazladan nokta kalır. İkinci sıra $\omega \cdot 2 + 2$'dir ve $\omega$'nın iki kopyasından sonra iki noktası vardır.
:::

::: check chk:oar-multiplication
1. $3 \cdot \omega$, $\omega \cdot 3$ ve $(\omega \cdot 3) \cdot \omega$ değerlerini hesaplayın.
2. Soldan dağılmayı kullanarak $\omega \cdot (\omega + 2)$ ifadesini bir toplam olarak yazın.
3. Yukarıdaki eşitlikteki soğurulmayı kullanarak $(\omega + 2) \cdot 3$ değerini hesaplayın.
:::
