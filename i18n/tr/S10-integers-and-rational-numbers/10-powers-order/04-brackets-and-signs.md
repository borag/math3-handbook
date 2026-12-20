---
title: Parantezler ve işaretler
source: content/S10-integers-and-rational-numbers/10-powers-order/04-brackets-and-signs.md
source_hash: "a6de1472"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

$3^{2} + 2 \times (5 - 7)$ ifadesinin değerini bulun. Önce parantez gelir: $5 - 7 = -2$. Sonra kuvvet: $3^{2} = 9$. Sonra çarpım: $2 \times (-2) = -4$. En son toplama: $9 + (-4) = 5$. @fig:pwr-tree bu dört adımı bir ağaç olarak gösteriyor. Her kutu, altındaki kutuların değerlerini alır; bu yüzden bir kutu ancak altındaki kutular hesaplandıktan sonra hesaplanabilir.

::: figure fig:pwr-tree {fig=s10-pwr-tree width=0.8}
$3^{2} + 2 \times (5 - 7) = 5$ işleminin adımları. Parantez ve kuvvet önce gelir, sonra çarpım, en son da toplama.
:::

Parantezler iç içe olabilir. O zaman içten dışa doğru çalışın. Örneğin, $2 \times (10 - (3 + 4)) = 2 \times (10 - 7) = 6$. Bazı kitaplar, parantez çiftlerini daha kolay görebilmeniz için dıştaki parantezleri köşeli parantez olarak yazar: $2 \times [10 - (3 + 4)]$. İki parantez türü de aynı anlama gelir.

## Parantezin önündeki eksi işareti

Çoğu zaman, önce parantezin içini hesaplamak yerine parantezi kaldırmak isteriz. Parantezin önünde artı işareti varsa bu kolaydır: birleşme özelliğine göre $a + (b + c) = a + b + c$. Parantezin önündeki eksi işareti daha fazla dikkat ister.

::: proposition prop:pwr-minus-bracket (Parantezin önündeki eksi işareti)
Her $a$ ve $b$ sayısı için
$$-(a + b) = -a - b \quad \text{ve} \quad -(a - b) = -a + b.$$
Yani parantezin önündeki eksi işareti, parantezin içindeki her terimin işaretini değiştirir.
:::

::: proof
Bölüm 5'e göre $-(a + b) = (-1) \times (a + b)$ olur. Dağılma özelliğine göre bu, $(-1) \times a + (-1) \times b = (-a) + (-b)$ olur; bu da $-a - b$ demektir. İkinci kural için Bölüm 4'e göre $a - b = a + (-b)$ olur. Böylece ilk kurala göre $-(a - b) = -a - (-b)$ olur. Bölüm 2'ye göre de $-(-b) = b$ olur. Yani $-(a - b) = -a + b$.
:::

::: example ex:pwr-brackets (Parantezler ve işaretler)
1. $10 - (3 - 8) = 10 - (-5) = 15$. Parantezin içini hesaplamadan: $10 - 3 + 8 = 15$.
2. $7 - (2 + 6) = 7 - 2 - 6 = -1$.
3. $-(4 - 9) = -4 + 9 = 5$.
4. $4 \times [(-2) - (1 - 6)] = 4 \times [(-2) - (-5)] = 4 \times 3 = 12$.
:::

::: example ex:pwr-brackets-non (Örnek olmayan bir durum)
Leo, $10 - (3 - 8) = 10 - 3 - 8 = -1$ yazıyor. Parantezi kaldırıyor ama 8'in işaretini değiştirmiyor. Parantezin önündeki eksi işareti içerideki her işareti değiştirir, bu yüzden $-(3 - 8) = -3 + 8$ olur. Doğru değer $10 - 3 + 8 = 15$'tir; bu, $10 - (-5)$ ile aynıdır.
:::

## Kesir çizgisi ve hesap makinesi

Kesir çizgisi bir bölmeyi gösterir ve aynı zamanda parantez görevi görür. $\tfrac{6 + 4}{7 - 2}$ ifadesinde önce payı ve paydayı hesaplar, sonra bölersiniz: $\tfrac{10}{5} = 2$. Yani $\tfrac{6 + 4}{7 - 2}$, $(6 + 4) \div (7 - 2)$ demektir. Parantezler olmadan yazılan $6 + 4 \div 7 - 2$ ise farklı bir sayıdır.

İşlem önceliğini uygulayan bir hesap makinesi kesir çizgisini görmez. Çizginin gizlediği parantezleri siz tuşlamalısınız. Aynı şekilde, $(-3)^{2}$ değerini bulmak için $-3$'ün çevresindeki parantezleri de tuşlamalısınız.

## Her ifade için bir yöntem

::: example ex:pwr-method-brackets (Parantezler ve kuvvetler içeren bir ifade)
Aşağıdaki ifadenin değerini bulun:
$$\frac{(-2)^{3} + 4 \times (1 - 3)}{-4}.$$

Adım 1. Kesir çizgisi bir parantezdir, bu yüzden önce payı hesaplayın. Parantezin içinde: $1 - 3 = -2$.

Adım 2. Kuvvet: $(-2)^{3} = -8$. Pay artık $(-8) + 4 \times (-2)$ olur.

Adım 3. Çarpım: $4 \times (-2) = -8$. Pay $(-8) + (-8) = -16$ olur.

Adım 4. Paydaya bölün: $(-16) \div (-4) = 4$. İşaretler aynı olduğu için bölüm pozitiftir. Değer 4'tür.
:::

::: pitfall pit:pwr-calculator (Gizli parantezleri tuşlayın)
Hesap makinesinde $\tfrac{12 + 18}{2 + 3}$ değerini bulmak için $12 + 18 \div 2 + 3$ tuşlarına basarsanız $12 + 9 + 3 = 24$ sonucunu alırsınız. Bu yanlıştır. Doğru değer olan 6'yı bulmak için $(12 + 18) \div (2 + 3)$ ifadesini tuşlayın. Yanlış bir cevabı fark edebilmek için önce sonucu tahmin edin.
:::

::: check chk:pwr-brackets-and-signs
1. $15 - (4 - 11)$ değerini iki yolla bulun: birinde önce parantezin içini hesaplayarak, diğerinde parantezi kaldırarak.
2. Parantezleri kaldırın: $-(a + 3)$ ve $-(5 - b)$; burada $a$ ve $b$ birer sayıdır.
3. $\tfrac{3^{2} - 1}{(-2)^{2}}$ değerini bulun.
4. Hesap makinesinde $\tfrac{20}{4 + 6}$ değerini hangi tuşlar verir?
:::
