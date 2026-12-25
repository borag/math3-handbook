---
title: Orantı sabiti
source: content/S9-ratio-and-rate/09-proportional/02-constant-of-proportionality.md
source_hash: "64f0a400"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir doğru orantıda $y \div x$ değeri her ikili için aynıdır. Elmalar için bu değer 4, Mai'nin limonatası için 2.5'tir. Bu tek sayı bütün ilişkiyi anlatır.

## $k$ sayısı

::: definition def:prp-constant (Orantı sabiti) {lean="none: school name for the factor k in y = k x; the proposition below gives the content"}
$y$, $x$ ile doğru orantılı olsun. $x$'i 0 olmayan ikililerin $y \div x$ değerine **orantı sabiti** denir. Bu, her böyle ikili için aynı sayıdır ve onu $k$ ile gösteririz.
:::

Sabit, 1 birim $x$ için $y$ miktarıdır. Yani Bölüm 3'teki birim orandır (@def:urt-unit-rate) ve $y : x$ oranının değeridir (@def:eqr-value). Elmalar için $k = 4$'tür: 1 kg'ın fiyatı. Bir tankı sabit hızla dolduran bir musluk için $k$, her dakikadaki litre sayısıdır.

::: proposition prop:prp-equation ($y = k \times x$ denklemi)
$k$ bir sayı olsun. $y$'nin $x$ ile $k$ sabitiyle doğru orantılı olması için gerek ve yeter koşul, birbirine karşılık gelen her değer ikilisinin şu eşitliği sağlamasıdır:
$$y = k \times x.$$
:::

::: proof
$y$, $x$ ile $k$ sabitiyle doğru orantılı olsun. $x$'i 0 olmayan bir ikili için $y \div x = k$ olur. İki tarafı $x$ ile çarpalım: $y = k \times x$. $x = 0$ olan bir ikilide $y : 0$ oranı, diğer oranlara ancak $y = 0$ iken denktir ve bu durumda $y = k \times 0$ da doğrudur.

Şimdi her ikili için $y = k \times x$ olsun. $x$'i 0 olmayan bir ikilide iki tarafı $x$'e bölelim: $y \div x = k$. Yani bütün ikililerin değeri aynı $k$'dir ve @prop:eqr-values uyarınca $y : x$ oranları denktir.
:::

Denklem, bütün tabloyu yazmanın kısa bir yoludur. Elmalar için “fiyat $= 4 \times$ kütle” her kütlenin fiyatını verir: 7 kg $4 \times 7 = 28$ lira, 2.5 kg $4 \times 2.5 = 10$ lira tutar.

@fig:prp-k içindeki resim sabiti bir çift sayı doğrusunda gösteriyor. Alttaki doğrudaki her sayı, üstündeki sayının $k$ katıdır.

::: figure fig:prp-k {fig=s9-prp-k width=1}
Bir musluk bir tankı her dakika 3 L suyla dolduruyor. Çift sayı doğrusunda her litre sayısı, üstündeki dakika sayısının 3 katıdır. Aşağı oklar $\times 3$, yukarı oklar $\div 3$ işlemidir.
:::

::: example ex:prp-tap (Musluktan akan su)
Bir musluk her dakika 3 L su veriyor. Denklemi yazın ve 12 dakikadaki suyu bulun. 45 L su vermesi ne kadar sürer?

Litre cinsinden su miktarı $w$, dakika cinsinden süre $t$ ile doğru orantılıdır ve $k = 3$'tür. Yani $w = 3 \times t$. 12 dakikada $w = 3 \times 12 = 36$ L olur. 45 L için $45 = 3 \times t$ olur, yani $t = 45 \div 3 = 15$ dakika.
:::

::: example ex:prp-from-one-pair (Bir ikiliden sabit)
$y$, $x$ ile doğru orantılıdır ve $x = 4$ iken $y = 14$'tür. $k$'yi bulun ve $x = 10$ iken $y$'yi bulun.

$k = 14 \div 4 = 3.5$. Yani $y = 3.5 \times x$ ve $x = 10$ için $y = 35$.
:::

İlişkinin doğru orantılı olduğunu biliyorsanız $k$'yi bulmak için bir ikili yeter. Ama bir ikili, ilişkinin doğru orantılı olduğunu söyleyemez. Bunun için hikâyeye ya da daha fazla ikiliye ihtiyaç vardır.

## Öbür yönden

Fiyat kütlenin 4 katıysa kütle, fiyat bölü 4'tür. Yani kütle de fiyatla doğru orantılıdır.

::: proposition prop:prp-swap (İki niceliğin yerini değiştirmek)
$y$, $x$ ile $k$ sabitiyle doğru orantılı olsun ve $k$ 0 olmasın. O zaman $x$, $y$ ile $\tfrac{1}{k}$ sabitiyle doğru orantılıdır.
:::

::: proof
Her ikili için $y = k \times x$ olur. İki tarafı $k$'ye bölelim: $x = \tfrac{1}{k} \times y$. @prop:prp-equation uyarınca $x$, $y$ ile $\tfrac{1}{k}$ sabitiyle doğru orantılıdır.
:::

Elmalar için kütle $\tfrac{1}{4} \times$ fiyat $= 0.25 \times$ fiyattır. Ödediğiniz her 1 lira için 0.25 kg alırsınız.

::: pitfall pit:prp-which-k (Hangi nicelik $x$?)
Bir tarif 4 kek için 200 g un kullanıyor. Leo $k = 4 \div 200 = 0.02$ yazıyor, Mai ise $k = 200 \div 4 = 50$ yazıyor. İkisi de doğrudur ama farklı soruları cevaplar. Mai'nin $k$'si 1 kek için gereken undur, 50 g: un $= 50 \times$ kek. Leo'nun $k$'si 1 g una düşen kek sayısıdır: kek $= 0.02 \times$ un. $k$'yi bulmadan önce hangi niceliğin $y$, hangisinin $x$ olduğunu söyleyin.
:::

::: check chk:prp-constant
1. $y$, $x$ ile doğru orantılıdır ve $x = 6$ iken $y = 21$'dir. $k$'yi bulun, denklemi yazın ve $x = 10$ iken $y$'yi bulun.
2. Bir yazıcı sabit hızla 3 dakikada 24 sayfa basıyor. $t$ dakikadaki $p$ sayfa için denklemi yazın. 120 sayfa kaç dakikada basılır?
3. İpin fiyatı uzunluğuyla doğru orantılıdır ve her metre için $k = 6$'dır. Uzunluğu fiyatın bir katı olarak yazın.
:::
