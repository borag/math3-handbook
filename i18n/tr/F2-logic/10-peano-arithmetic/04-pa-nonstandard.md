---
title: Standart olmayan modeller
source: content/F2-logic/10-peano-arithmetic/04-pa-nonstandard.md
source_hash: "1523c263"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 8, $\operatorname{Th}(\mathfrak{N})$ için $\mathfrak{N}$ ile izomorf olmayan bir model kurdu. Bu kısım, bu türden her sayılabilir modelin sıralamasını yalnızca $\mathsf{PA}$ aksiyomlarını kullanarak bulur.

## Standart ve standart olmayan elemanlar

::: definition def:pa-standard-element (Standart eleman)
$\mathfrak{M}$, $\mathsf{PA}$'nın bir modeli olsun. $M$'nin bir elemanı, bir sayı teriminin $\bar{n}^{\mathfrak{M}}$ değeri ise *standart*, değilse *standart olmayan* elemandır. Standart elemanlar kümesi $\mathfrak{M}$'nin *standart kısmı*dır. Modelin standart olmayan bir elemanı varsa model *standart olmayan* bir modeldir.
:::

::: lean def:pa-standard-element
:::

::: proposition prop:pa-standard-initial (Standart kısım bir başlangıç dilimidir)
$\mathfrak{M} \models \mathsf{PA}$ olsun.

1. $n \mapsto \bar{n}^{\mathfrak{M}}$ dönüşümü birebirdir ve $0$, $S$, $+$, $\cdot$ ile $<$ sembollerinin anlamlarını korur.
2. $b < \bar{n}^{\mathfrak{M}}$ ise $b$ standarttır. Standart olmayan her eleman, her standart elemanın üstündedir.
3. Ancak ve ancak $\mathfrak{M}$ standart olmayan bir model değilse $\mathfrak{M} \cong \mathfrak{N}$ olur.
:::

::: proof
Madde 1, @prop:pa-numerals ile aynıdır. Madde 2'de $b$, @prop:pa-numerals içindeki madde 3 gereğince $\bar{0}, \dots, \overline{n - 1}$ terimlerinin değerlerinden biridir. $c$ standart olmayan ve $n \in \mathbb{N}$ ise $c \neq \bar{n}^{\mathfrak{M}}$ olur ve $c < \bar{n}^{\mathfrak{M}}$ olsaydı $c$ standart olurdu. Dolayısıyla @prop:pa-order içindeki madde 2 gereğince $\bar{n}^{\mathfrak{M}} < c$ olur. Madde 3 için: her eleman standartsa madde 1'deki dönüşüm örtendir, yani bir izomorfizmadır. $h \colon \mathfrak{N} \to \mathfrak{M}$ bir izomorfizma ise $n$ üzerinde tümevarımla $h(n) = \bar{n}^{\mathfrak{M}}$ olur, yani her eleman standarttır.
:::

Demek ki $\mathsf{PA}$'nın bir modeli $\mathbb{N}$'nin bir kopyasıyla başlar ve varsa standart olmayan elemanları bu kopyanın üstünde yer alır. Bu elemanların varlığı kompaktlıktan gelir.

::: theorem thm:pa-nonstandard-exists (Standart olmayan modeller vardır)
$T$, $\mathfrak{N}$'de doğru olan $\mathcal{L}_A$ cümlelerinin bir kümesi olsun, örneğin $\mathsf{PA}$ ya da $\operatorname{Th}(\mathfrak{N})$. O zaman $T$'nin sayılabilir, standart olmayan bir modeli vardır.
:::

::: proof
Bu, $\operatorname{Th}(\mathfrak{N})$ yerine $T$ alınmış hâliyle @prop:lsk-nonstandard-n ispatıdır. Bir $c$ sabiti ekleyin ve $T' = T \cup \{ \bar{n} < c : n \in \mathbb{N} \}$ olsun. $T'$'nin sonlu bir parçası $\bar{n} < c$ cümlelerinden yalnızca $n \leq m$ için olanları içerir ve $c = m + 1$ ile $\mathfrak{N}$ onun bir modelidir. @thm:lsk-compactness ve @cor:henk-countable-model ile $T'$'nin sayılabilir bir modeli vardır. Bu modelde $c$ her standart elemanın üstündedir, yani standart değildir.
:::

::: lean thm:pa-nonstandard-exists
:::

## Bloklar

$\mathsf{PA}$'nın standart olmayan bir $\mathfrak{M}$ modelini sabitleyin. Standart olmayan bir $c$ elemanı $\bar{n}$'nin üstündedir. Bu yüzden Q8 ve @prop:pa-add-commutative ile bir $d$ elemanı için $c = d + \bar{n}$ olur ve $d$ sadeleştirme ile tektir. $d$ yerine $c - \bar{n}$ yazarız. Bir $n \in \mathbb{N}$ için $b = a + \bar{n}$ ya da $a = b + \bar{n}$ olduğunda $a \sim b$ yazın: iki eleman arasında sonlu bir uzaklık vardır. $\sim$ bağıntısının sınıflarına $\mathfrak{M}$'nin *blokları* denir.

::: lemma lem:pa-blocks (Bloklar)
$\mathfrak{M}$, $\mathsf{PA}$'nın standart olmayan bir modeli olsun.

1. $\sim$ bir denklik bağıntısıdır ve standart kısım sınıflarından biridir.
2. $c$ standart olmayan olsun. $k \geq 0$ için $k \mapsto c + \bar{k}$ ve $k < 0$ için $k \mapsto c - \overline{(-k)}$ dönüşümü, $(\mathbb{Z}, <)$'den $c$'nin bloğu üzerine bir sıralama izomorfizmasıdır.
3. $a < b$ ve $a \not\sim b$ ise her $a' \sim a$ ve her $b' \sim b$ için $a' < b'$ olur.
:::

::: proof
1. $a = a + \bar{0}$ olur, tanım simetriktir ve birleşme özelliği ile @prop:pa-numerals gereğince $(a + \bar{m}) + \bar{n} = a + \overline{m + n}$ olur. Standart elemanlar $0 + \bar{n}$ elemanlarıdır.
2. Dönüşüm, @prop:pa-order içindeki madde 5 gereğince sıralamayı korur. Her $b \sim c$ elemanı $c + \bar{n}$ ya da $c - \bar{n}$ biçimindedir, yani dönüşüm örtendir. @prop:pa-order içindeki madde 3 gereğince $c + \bar{k}$ ile $c + \overline{k + 1} = S(c + \bar{k})$ arasında kesin olarak hiçbir eleman yoktur.
3. Önce, her $n$ için $a + \bar{n} < b$ olur. Aksi hâlde $a < b \leq a + \bar{n}$ olur, yani $S(z) \leq \bar{n}$ olacak biçimde $b = a + S(z)$ yazılır. O zaman @prop:pa-standard-initial gereğince $S(z)$ standarttır ve $a \sim b$ olur. Şimdi bir $m$ ve bir $n$ için $a' \leq a + \bar{m}$ ve $b' \geq b - \bar{n}$ olur; burada $b$, başka bir bloktaki $a$'nın üstünde olduğu için standart değildir. $b - \bar{n} \leq a + \bar{m}$ olsaydı $b \leq a + \overline{m + n}$ olurdu ve bu daha önce dışlandı. Dolayısıyla $a' \leq a + \bar{m} < b - \bar{n} \leq b'$ olur.
:::

Madde 3 gereğince bloklar sıralanır: bir bloğun bütün elemanları başka bir bloğun bütün elemanlarının altındaysa birinci blok ikincinin altındadır. Standart kısım en küçük bloktur. @fig:pa-z-blocks, standart olmayan bir elemanı ve etrafındaki iki bloğu gösteriyor.

::: figure fig:pa-z-blocks {fig=f2-pa-z-blocks width=0.95}
Standart olmayan bir modelin üç bloğu. $c$'nin bloğu $\dots, c - 1, c, c + 1, \dots$ elemanlarını, yani $\mathbb{Z}$'nin bir kopyasını içerir. Onun altında $d$'nin bloğu yer alır; burada $c = d + d$ ya da $c = d + d + 1$ olur. Üstünde ise $c + c$'nin bloğu yer alır. Herhangi ikisinin arasında sonsuz sayıda blok vardır.
:::

## Sıra tipi

$\mathbb{Q} \times \mathbb{Z}$ kümesine, $p < p'$ olduğunda ya da $p = p'$ ve $k < k'$ olduğunda $(p, k) < (p', k')$ olacak biçimde bir sıralama verin. Bu, her rasyonel sayı için $\mathbb{Z}$'nin bir kopyasıdır ve kopyalar $\mathbb{Q}$'nun sırasındadır. $\mathbb{N} + \mathbb{Q} \times \mathbb{Z}$, önce $\mathbb{N}$ gelen ve üstünde $\mathbb{Q} \times \mathbb{Z}$ bulunan sıralamadır.

::: theorem thm:pa-order-type (Sayılabilir, standart olmayan bir modelin sıra tipi)
$\mathfrak{M}$, $\mathsf{PA}$'nın sayılabilir, standart olmayan bir modeli olsun. O zaman $(M, <^{\mathfrak{M}})$, $\mathbb{N} + \mathbb{Q} \times \mathbb{Z}$ ile izomorftur.
:::

::: proof
$B$, standart kısım dışındaki blokların kümesi olsun ve yukarıdaki gibi sıralansın. Bu küme sayılabilirdir ve boş değildir. Uç noktaları olmayan yoğun bir sıralama olduğunu gösteriyoruz.

*En küçük blok yoktur.* $c$ standart olmayan olsun. @prop:pa-division ile bir $d$ için $c = d + d$ ya da $c = d + d + \bar{1}$ olur. Standart elemanların toplamı standart olduğundan $d$ standart değildir. $d \sim c$ ise bir $n$ için $c = d + \bar{n}$ olur ve sadeleştirme $d = \bar{n}$ ya da $d + \bar{1} = \bar{n}$ verir. İkisi de $d$'yi standart yapar. Dolayısıyla $d$'nin bloğu $c$'nin bloğunun altındadır.

*En büyük blok yoktur.* $c + c = c + \bar{n}$ ise sadeleştirmeyle $c = \bar{n}$ olur. Yani $c + c \not\sim c$ olur ve $c + c$'nin bloğu $c$'nin bloğunun üstündedir.

*Yoğunluk.* $a < b$, farklı ve standart olmayan bloklarda yer alsın ve $b = a + e$ olsun. $a \not\sim b$ olduğundan $e$ standart değildir. $e = f + f$ ya da $e = f + f + \bar{1}$ yazın ve $d = a + f$ olsun. İlk adımdaki gibi $f$ standart değildir. Şimdi $d = a + f$ olur ve $b = d + f$ ya da $b = d + f + \bar{1}$ olur. Dolayısıyla $d$, $a$'nın standart olmayan bir uzaklık üstünde ve $b$'nin standart olmayan bir uzaklık altındadır, bloğu da onların bloklarının kesin olarak arasındadır.

Cantor teoremi (@thm:dfn-cantor) ile bir $g \colon (\mathbb{Q}, <) \to B$ izomorfizması vardır. Her $p \in \mathbb{Q}$ için $g(p)$ bloğundan bir $c_p$ elemanı seçin. $n \in \mathbb{N}$ elemanını $\bar{n}^{\mathfrak{M}}$'ye, $(p, k)$ elemanını ise $g(p)$'nin, @lem:pa-blocks içindeki madde 2'de $c = c_p$ alınarak verilen elemanına gönderin. Her eleman tek bir blokta yer aldığından bu dönüşüm birebir örtendir. Her blok içinde @lem:pa-blocks ile, bloklar arasında ise $g$'nin seçimiyle sıralamayı korur.
:::

İspat, $\mathsf{PA}$'yı yalnızca toplamanın yasaları, sıralama ve $\bar{2}$'ye bölme aracılığıyla kullanır. Sayılamaz modellerde bloklar yine uç noktaları olmayan yoğun bir sıralama oluşturur ama bu artık $\mathbb{Q}$'nun bir kopyası değildir.

::: check chk:pa-nonstandard
1. $c$ standart olmayan olsun. $c - \bar{1}$'in standart olmadığını gösterin. En küçük standart olmayan eleman var mıdır?
2. @thm:pa-order-type ispatında iki standart elemanın toplamı neden standarttır?
3. $c$ standart olmayan olsun. $c$ ile $c \cdot c$ aynı blokta yer alır mı?
:::
