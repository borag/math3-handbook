---
title: Dağılma özelliği
source: content/S11-expressions-and-equations/03-like-terms/03-distributive-law.md
source_hash: "c2d8e870"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

$6 \cdot 47$ kaç eder? Bunu zihninizden bulabilirsiniz. $47$'yi $40 + 7$ diye ayırın. O zaman $6 \cdot 40 = 240$ ve $6 \cdot 7 = 42$ olur, $240 + 42 = 282$ bulunur. @fig:lik-mental bunun neden doğru olduğunu gösterir: kenarları $6$ ve $47$ olan bir dikdörtgen iki dikdörtgene bölünür.

::: figure fig:lik-mental {fig=s11-lik-mental width=0.6}
Kenarları $6$ ve $47$ olan bir dikdörtgen; kenarları $6$ ve $40$ olan bir dikdörtgenle kenarları $6$ ve $7$ olan bir dikdörtgene bölünmüş. $240$ ve $42$ alanları toplanınca bütün alan elde edilir, bu yüzden $6 \cdot 47 = 282$.
:::

Resimde dikdörtgenin alanı kullanılır: uzunluk çarpı genişlik. Bu bölümün tamamında bu tür resimler kullanacağımız için onlara bir ad veriyoruz.

::: definition def:lik-area-model (Alan modeli) {lean="none: a picture for a product, not a statement"}
Bir çarpımın **alan modeli**, kenarları çarpanlar olan bir dikdörtgendir; böylece alanı çarpımı verir. Bir kenar toplam olduğunda, bir çizgi dikdörtgeni parçalara ayırır; toplamın her terimi için bir parça oluşur.
:::

## Özellik

@fig:lik-mental içindeki kesme işlemi yalnızca $6$, $40$ ve $7$ için değil, bütün pozitif sayılar için işe yarar. Bunu harflerle yazalım.

::: proposition prop:lik-distributive (Dağılma özelliği)
Bütün $a$, $b$ ve $c$ sayıları için $a(b + c) = ab + ac$ eşitliği geçerlidir.
:::

::: lean prop:lik-distributive
:::

Bu kurala **dağılma özelliği** denir. Parantezin önündeki $a$ çarpanı, parantezin içindeki her terime dağıtılır. @fig:lik-area-law bunu bir alan modeliyle gösterir.

::: figure fig:lik-area-law {fig=s11-lik-area-law width=0.55}
Yüksekliği $a$, genişliği $b + c$ olan bir dikdörtgen, alanları $ab$ ve $ac$ olan iki parçaya bölünmüş. Burada $a = 2$, $b = 4$ ve $c = 3$ olduğundan hücreleri sayabilirsiniz: $14 = 8 + 6$.
:::

::: proof
Özelliği pozitif $a$, $b$ ve $c$ sayıları için ispatlayalım. @fig:lik-area-law içindeki gibi, yüksekliği $a$, genişliği $b + c$ olan bir dikdörtgen çizin. Alanı $a(b + c)$ olur. Bir çizgi onu, kenarları $a$ ve $b$ olan bir dikdörtgenle kenarları $a$ ve $c$ olan bir dikdörtgene ayırır. Bu dikdörtgenlerin alanları $ab$ ve $ac$ olur. İki parça bütün dikdörtgeni kaplar ve üst üste gelmez, bu yüzden alanlarının toplamı bütün alanı verir: $a(b + c) = ab + ac$.
:::

::: remark rem:lik-other-numbers (Diğer sayılar)
Bir dikdörtgenin kenarı negatif ya da sıfır olamaz, bu yüzden alanla yapılan ispat pozitif sayılar içindir. Özellik bütün sayılar için doğrudur. $(-2) \cdot 3 = -6$ gibi işaret kuralları, özelliğin doğru kalması için böyle seçilmiştir. Örneğin, $(-2)(3 + 5) = (-2) \cdot 8 = -16$ ve $(-2) \cdot 3 + (-2) \cdot 5 = -6 - 10 = -16$ olur. $ba = ab$ olduğundan özellik $(b + c)a = ba + ca$ eşitliğini de verir. $b - c = b + (-c)$ olduğundan $a(b - c) = ab - ac$ eşitliğini verir.
:::

## Parantezleri açmak

Dağılma özelliği bir çarpımı toplama dönüştürür. $3(x + 2)$ ifadesini ele alalım. Bu, @fig:lik-three-copies içindeki gibi, $x + 2$ ifadesinin üç kopyasıdır. $(x + 2) + (x + 2) + (x + 2)$ ifadesindeki benzer terimleri toplayın: üç $x$ karosu ve altı birim karo vardır. Böylece $3(x + 2) = 3x + 6$ olur.

::: figure fig:lik-three-copies {fig=s11-lik-three-copies width=0.5}
Her halkada bir tane olmak üzere $x + 2$ ifadesinin üç kopyası. Bunlarda toplam üç $x$ karosu ve altı birim karo vardır, bu yüzden $3(x + 2) = 3x + 6$.
:::

@fig:lik-area-bracket aynı sonucu bir alan modeliyle verir. Dikdörtgenin yüksekliği $3$ ve genişliği $x + 2$ olur. İki parçasının alanları $3 \cdot x = 3x$ ve $3 \cdot 2 = 6$ olur.

::: figure fig:lik-area-bracket {fig=s11-lik-area-bracket width=0.5}
$3(x + 2)$ çarpımının alan modeli. Yüksekliği $3$, genişliği $x + 2$ olan dikdörtgenin alanları $3x$ ve $6$ olan iki parçası vardır.
:::

::: definition def:lik-expand (Açmak) {lean="none: the name of a step of work, not a statement"}
Parantez içeren bir çarpımı **açmak**, onu dağılma özelliğiyle terimlerin toplamı olarak yazmak demektir: parantezin önündeki çarpanı, parantezdeki her terimle çarparsınız.
:::

::: example ex:lik-expand (Bir parantezi açın)
$4(2x - 5)$ ve $-2(x + 3)$ ifadelerini açın.

$$
\begin{aligned} 4(2x - 5) &= 4 \cdot 2x + 4 \cdot (-5) && \text{her terimi işaretiyle birlikte çarpın} \\ &= 8x - 20 && \text{çarpımları hesaplayın} \end{aligned}
$$

$$
\begin{aligned} -2(x + 3) &= (-2) \cdot x + (-2) \cdot 3 && \text{her terimi çarpın} \\ &= -2x - 6 && \text{işaret kurallarını kullanın} \end{aligned}
$$

$x = 1$ için kontrol edin: $4(2 - 5) = -12$ ve $8 - 20 = -12$; $-2(1 + 3) = -8$ ve $-2 - 6 = -8$.
:::

Bu özellik, bir çarpanla bir toplamın çarpımı içindir. $3 \cdot (2x)$ ifadesinde parantez tek bir terim içerir ve bu terim bir çarpımdır; dağıtılacak bir şey yoktur. Yalnızca bir kez çarparsınız: $3 \cdot (2x) = 6x$. İki çarpanı da $3$ ile çarparsanız $(3 \cdot 2)(3x) = 18x$ elde edersiniz ve bu yanlıştır: $x = 1$ için değer $6$'dır, $18$ değil.

::: pitfall pit:lik-first-term-only (3(x + 2), 3x + 2 değildir)
Çarpan, parantezdeki yalnızca ilk terimi değil, her terimi çarpar. $x = 1$ için $3(x + 2) = 3 \cdot 3 = 9$ olur, ama $3x + 2 = 5$ olur. Doğru sonuç $3x + 6$ olur; $x = 1$ için bu ifadenin değeri $9$ olur. Çarpandan parantezdeki her terime bir ok çizin.
:::

## Parantezin önünde eksi işareti

$-(x - 4)$ ifadesi, $x - 4$ ifadesinin ters işaretlisidir. Bu ifade $(-1)(x - 4)$ biçiminde yazılabilir, bu yüzden dağılma özelliği $(-1) \cdot x + (-1) \cdot (-4) = -x + 4$ verir. Parantezdeki her terimin işareti değişir. Karolarla, @fig:lik-minus-bracket içindeki gibi her karoyu ters işaretlisine çevirirsiniz.

::: figure fig:lik-minus-bracket {fig=s11-lik-minus-bracket width=0.7}
$x - 4$ ifadesinin karoları ve (b) kısmında her karonun ters işaretlisi. $x - 4$ ifadesinin ters işaretlisi $-x + 4$ olur: bir $-x$ karosu ve dört birim karo.
:::

::: example ex:lik-minus (Parantezi kaldırın)
$10 - (x - 4)$ ifadesini sadeleştirin.

Adım 1. Eksi işaretini $-1$ çarpanı olarak yazın: $10 + (-1)(x - 4)$.

Adım 2. Açın: $(-1)(x - 4) = -x + 4$.

Adım 3. Benzer terimleri toplayın: $10 - x + 4 = 14 - x$.

$x = 1$ için kontrol edin: $10 - (1 - 4) = 10 + 3 = 13$ ve $14 - 1 = 13$.
:::

::: pitfall pit:lik-minus-bracket (-(x - 4), -x + 4 olur, -x - 4 değil)
Parantezin önündeki eksi işareti, içerideki her terimin işaretini değiştirir; son teriminki de değişir. $x = 0$ için $-(x - 4) = -(-4) = 4$ olur, ama $-x - 4 = -4$ olur. Doğru sonuç olan $-x + 4$ ifadesinin $x = 0$ için değeri $4$'tür.
:::

::: check chk:lik-expand
1. $5(x + 4)$ ifadesini açın.
2. $-3(2a - 1)$ ifadesini açın.
3. Parantezi kaldırın: $-(3 - m)$.
4. $8 \cdot 53$ çarpımını dağılma özelliğiyle zihninizden bulun.
:::
