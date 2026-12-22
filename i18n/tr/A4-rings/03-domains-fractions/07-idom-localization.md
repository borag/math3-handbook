---
title: Kesirler halkaları
source: content/A4-rings/03-domains-fractions/07-idom-localization.md
source_hash: "e3114017"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{Q}$ cismi sıfırdan farklı her tam sayıyı tersinir yapar. Yalnızca bazılarını da tersinir yapabiliriz. $a$ ve $k \geq 0$ tam sayılar olmak üzere $a/2^k$ kesirleri bir halka oluşturur: bu tür iki kesrin toplamı ya da çarpımı yine böyle bir kesirdir. Paydası tek sayı olan $a/b$ kesirleri de bir halka oluşturur. Bu halkalar $\mathbb{Z}$ ile $\mathbb{Q}$ arasında yer alır. Bu kısım, A7'nin bütün değişmeli halkalar için geliştirdiği yapıya ilk bakıştır.

## Çarpımsal kümeler

Paydaların kümesi çarpımlar altında kapalı olmalıdır, çünkü $\frac{a}{s} \cdot \frac{b}{t} = \frac{ab}{st}$.

::: definition def:idom-multiplicative-set (Çarpımsal küme)
$R$ değişmeli bir halka olsun. $1 \in S$ olan ve $S$'deki her $s$ ve $t$ için $st \in S$ olan bir $S \subseteq R$ alt kümesine $R$'nin bir **çarpımsal küme**si (multiplicative set) denir.
:::

::: lean def:idom-multiplicative-set
:::

::: example ex:idom-multiplicative-sets (Çarpımsal kümeler)
1. Bir $f$ elemanının $1, f, f^2, \dots$ kuvvetleri. $\mathbb{Z}$ içinde $f = 2$ için bunlar $2^k$ sayılarıdır.
2. $R$ bir tamlık bölgesi olduğunda $R \setminus \{0\}$ kümesi. Bu, tamlık bölgesinin tanımının ta kendisidir.
3. Bir $P$ asal idealinin tümleyeni $R \setminus P$. $P \neq R$ olduğundan $1$'i içerir. $s, t \notin P$ ise asal idealin tanımına göre $st \notin P$.
4. Bir $p$ asalı için, $p$'nin bölmediği tam sayılar. Bu, bir önceki örneğin $P = p\mathbb{Z}$ durumudur.
5. Tersinir elemanlar grubu $R^{\times}$.
:::

## S⁻¹R halkası

Bu kısmın geri kalanında $R$ bir tamlık bölgesidir ve $S$, $0 \notin S$ olan bir çarpımsal kümedir. Paydaları $S$'den, $\operatorname{Frac} R$ cisminin içinde alırız.

::: definition def:idom-ring-of-fractions (Kesirler halkası)
$R$ bir tamlık bölgesi ve $S$, $R$'nin $0 \notin S$ olan bir çarpımsal kümesi olsun. $R$'nin paydaları $S$'de olan **kesirler halkası** (ring of fractions) şu kümedir:
$$ S^{-1}R = \Big\{ \frac{a}{s} : a \in R, \ s \in S \Big\} \subseteq \operatorname{Frac} R . $$
:::

::: lean def:idom-ring-of-fractions
:::

::: proposition prop:idom-ring-of-fractions (Kesirler halkaları halkadır)
$S^{-1}R$ kümesi, $\operatorname{Frac} R$ cisminin $R$'yi içeren bir alt halkasıdır ve $S$'nin her elemanı $S^{-1}R$'nin bir tersinir elemanıdır.
:::

::: proof
Küme $1 = 1/1$'i ve $R$'deki her $a$ için $a = a/1$'i içerir. $S^{-1}R$ içindeki $a/s$ ve $b/t$ için
$$ \frac{a}{s} - \frac{b}{t} = \frac{at - bs}{st}, \qquad \frac{a}{s} \cdot \frac{b}{t} = \frac{ab}{st} , $$
ve $st \in S$ olur. Böylece @prop:rng-subring-test gereğince $S^{-1}R$ bir alt halkadır. $S$'deki her $s$ için $1/s$ elemanı $S^{-1}R$ içindedir ve $s \cdot (1/s) = 1$.
:::

::: lean prop:idom-ring-of-fractions
:::

Kesirler halkası, bir cismin alt halkası olduğu için bir tamlık bölgesidir. Kesirler cismi yine $\operatorname{Frac} R$'dir, çünkü $b \neq 0$ olan her $a/b$, $S^{-1}R$ içinde $a$ ile $b$'nin oranıdır.

::: example ex:idom-rings-of-fractions (Kesirler halkaları)
1. $\mathbb{Z}$ içinde $S = \{1, 2, 4, \dots\}$, $a/2^k$ kesirlerinin oluşturduğu $\mathbb{Z}[\tfrac12]$ halkasını verir. Tersinir elemanları $k \in \mathbb{Z}$ için $\pm 2^k$ sayılarıdır.
2. $S = \mathbb{Z} \setminus p\mathbb{Z}$, $p \nmid b$ olan $a/b$ kesirlerinin oluşturduğu $\mathbb{Z}_{(p)}$ halkasını verir. $p = 3$ için $\tfrac12$ ve $\tfrac57$ bu halkadadır ama $\tfrac13$ değildir.
3. $S = R \setminus \{0\}$, $S^{-1}R = \operatorname{Frac} R$ verir.
4. $S = R^{\times}$, $S^{-1}R = R$ verir, çünkü $a/u = au^{-1}$ zaten $R$ içindedir.
5. $R$'nin bir $P$ asal ideali için $S = R \setminus P$, $R_P$ halkasını verir. Bu, $R$'nin $P$'deki yerelleştirmesidir. Yani $\mathbb{Z}_{(p)}$, $\mathbb{Z}$'nin $p\mathbb{Z}$'deki yerelleştirmesidir.
:::

@fig:idom-tower içindeki resim, $\mathbb{Z}_{(3)}$ halkasını $\mathbb{Z}$ ile $\mathbb{Q}$ arasında, iki tamlık bölgesi ve onların kesirler cisimleriyle yan yana gösterir. @fig:idom-localization içindeki resim, $\mathbb{Z}_{(3)}$ halkasının paydası küçük kesirlerini gösterir.

::: figure fig:idom-tower {fig=a4-idom-tower width=0.9}
Solda: $\mathbb{Z} \subset \mathbb{Z}_{(3)} \subset \mathbb{Q}$. Ortada: $\mathbb{Z}[i] \subset \mathbb{Q}(i)$. Sağda: $F[x] \subset F(x)$. Her kutu, altındaki halkanın içermediği bir eleman taşır. Boyalı kutular cisimlerdir.
:::

::: figure fig:idom-localization {fig=a4-idom-localization width=0.9}
$[0, 2]$ aralığındaki en sade biçimli $a/b$ kesirleri; paydası $b = 1, \dots, 9$ olan kesirler $b$ satırındadır. Dolu noktalar $\mathbb{Z}_{(3)}$ içindedir. $b = 3, 6, 9$ satırlarındaki boş noktalar ise içinde değildir.
:::

## Z_(p) halkası

$\mathbb{Z}_{(p)}$ halkası, $\mathbb{Q}$'dan sonra en basit kesirler halkasıdır. İdeallerini listelemek kolaydır. $\mathbb{Z}_{(p)}$'nin sıfırdan farklı her elemanı, $p \nmid b$ olmak üzere en sade biçimde $a/b$ şeklindedir. $a = p^k a'$ yazabiliriz; burada $k \geq 0$ ve $p \nmid a'$. O zaman
$$ \frac{a}{b} = p^k \cdot \frac{a'}{b} . $$ {#eq:idom-zp-form}
İkinci çarpan, tersi $b/a'$ olan bir tersinir elemandır.

::: proposition prop:idom-local (Z_(p) halkasının tek bir maksimal ideali vardır)
$p$ bir asal olsun. $\mathbb{Z}_{(p)}$'nin tersinir elemanları, $p \nmid a$ olan en sade biçimli $a/b$ kesirleridir. Tersinir olmayan elemanların kümesi $M = p\mathbb{Z}_{(p)}$ bir idealdir ve $\mathbb{Z}_{(p)}$'nin tek maksimal idealidir.
:::

::: proof
$p \nmid a$ ise $b/a$, $\mathbb{Z}_{(p)}$ içindedir ve $a/b$'nin tersidir. $p \mid a$ ve $p \nmid e$ için $(a/b)(c/e) = 1$ ise $ac = be$ olur, yani $p$, $be$'yi böler ve Öklid lemmasına göre $p \mid b$ ya da $p \mid e$ olur. Bu yanlıştır. Demek ki tersinir olmayan elemanlar, $0$ ve @eq:idom-zp-form içinde $k \geq 1$ olan elemanlardır; bunlar $M = p\mathbb{Z}_{(p)}$ kümesini oluşturur. Bu küme bir esas idealdir. $I \neq \mathbb{Z}_{(p)}$ olan bir ideal tersinir eleman içermez, bu yüzden $I \subseteq M$. Dolayısıyla $M$ maksimaldir ve bütün halkadan farklı her ideal $M$ içindedir. Yani $M$ tek maksimal idealdir.
:::

::: lean prop:idom-local
:::

Tek bir maksimal ideali olan değişmeli halkaya yerel halka denir. A7'nin göstereceği gibi, $R_P$ yerelleştirmesi her zaman yereldir ve maksimal ideali $P R_P$'dir. @exr:idom-zp-ideals, $\mathbb{Z}_{(p)}$'nin ideallerinin şu zinciri oluşturduğunu gösterir:
$$ \mathbb{Z}_{(p)} \supset p\mathbb{Z}_{(p)} \supset p^2\mathbb{Z}_{(p)} \supset \dots \supset (0) . $$
$\mathbb{Z}$ içinde her asal bir maksimal ideal verir. $\mathbb{Z}_{(p)}$ içinde öbür asallar tersinir eleman olmuştur ve yalnızca $p$ kalmıştır. Yerelleştirme bir asalı tutar, gerisini unutur. A7'nin bir halkayı her seferinde tek bir asala bakarak incelemek için bunu kullanmasının nedeni budur.

::: check chk:idom-localization
1. $\{1, 3, 9, 27, \dots\}$, $\{1\} \cup 2\mathbb{Z}$, tek tam sayılar ve $\{1, 2, 3\}$ kümelerinden hangileri $\mathbb{Z}$'nin çarpımsal kümeleridir?
2. $\tfrac{10}{21}$, $\mathbb{Z}_{(3)}$ içinde mi? $\mathbb{Z}_{(5)}$ içinde mi? Bu iki halkadan birinde tersinir midir?
3. $\tfrac{18}{5}$ sayısını $\mathbb{Z}_{(3)}$ içinde @eq:idom-zp-form içindeki $p^k u$ biçiminde yazın.
:::
