---
title: Önce parantezler
source: content/S11-expressions-and-equations/08-fractions-brackets/01-brackets-first.md
source_hash: "b17d10aa"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Bir sayı tutun. 2 çıkarın ve 3 ile çarpın. Bir arkadaşınız da aynı sayıyı tutuyor, 1 ekliyor ve 2 ile çarpıyor. İkiniz de aynı sonucu buluyorsunuz. Sayı için $x$ harfini kullanırsak denklem şudur:

$$
3(x - 2) = 2(x + 1).
$$

Harf parantezlerin içinde olduğu için henüz bir terimi diğer tarafa geçiremez ya da bölme yapamayız. Önce [[distributive-law|dağılma özelliği]] ile parantezleri [[expand|açarız]]. @fig:fra-expand-tiles, iki tarafı da [[algebra-tile|cebir karolarıyla]] gösteriyor: her biri $x - 2$ olan üç sıra, üç uzun karo ve altı negatif birim karo verir; her biri $x + 1$ olan iki sıra ise iki uzun karo ve iki birim karo verir.

::: figure fig:fra-expand-tiles {fig=s11-fra-expand-tiles width=0.75}
Her satır parantezin bir kopyasıdır. $x - 2$ ifadesinin üç kopyası $3x$ ve altı adet $-1$ karosu içerir, bu yüzden $3(x - 2) = 3x - 6$. $x + 1$ ifadesinin iki kopyası $2x$ ve iki adet $1$ karosu içerir, bu yüzden $2(x + 1) = 2x + 2$.
:::

Parantezler açıldıktan sonra denklemde parantez kalmaz ve onu Bölüm 7'deki adımlarla çözersiniz.

::: example ex:fra-brackets (Önce açın, sonra çözün)
$3(x - 2) = 2(x + 1)$ denklemini çözün.

$$
\begin{aligned} 3(x - 2) &= 2(x + 1) && \text{denklem} \\ 3x - 6 &= 2x + 2 && \text{iki parantezi de açın} \\ x - 6 &= 2 && \text{her iki taraftan } 2x \text{ çıkarın} \\ x &= 8 && \text{her iki tarafa } 6 \text{ ekleyin} \end{aligned}
$$

İlk denklemde kontrol edin: $3(8 - 2) = 3 \cdot 6 = 18$ ve $2(8 + 1) = 2 \cdot 9 = 18$. İki taraf da 18 olduğundan denklemin [[solution|çözümü]] $x = 8$ olur. Her satırın sağ tarafını kapatın ve adımları kâğıt üzerinde yeniden yapın.
:::

Her adım, bir önceki denklemle aynı çözümlere sahip bir denklem verir. Açma işlemi bir ifadeyi denk bir ifadeye dönüştürür, bu yüzden çözümleri değiştirmez. Bir [[table-of-values|değer tablosu]] aynı cevabı başka bir yolla gösterir. @fig:fra-brackets-table, iki tarafın bazı sayılar için değerlerini listeliyor. Bunlar yalnızca bir yerde aynıdır.

::: figure fig:fra-brackets-table {fig=s11-fra-brackets-table width=0.7}
$3(x - 2)$ ve $2(x + 1)$ ifadelerinin $x = 5$ ile $10$ arasındaki değerleri. İlk satırdaki değerler üçer, ikinci satırdakiler ikişer artar, bu yüzden ilk satır ikinciye yetişir. Yalnızca $x = 8$ için eşittirler.
:::

## Parantezin önündeki eksi işareti

Parantezin önündeki eksi işareti, parantezdeki her terimi $-1$ ile çarpar. Bu yüzden $-(x - 3) = -x + 3$ ve $-2(x - 3) = -2x + 6$ olur.

::: example ex:fra-minus-bracket (Parantezin önünde eksi işareti)
$5 - 2(x - 3) = x + 2$ denklemini çözün.

$$
\begin{aligned} 5 - 2(x - 3) &= x + 2 && \text{denklem} \\ 5 - 2x + 6 &= x + 2 && \text{açın: } -2 \cdot (-3) = 6 \\ 11 - 2x &= x + 2 && \text{benzer terimleri toplayın} \\ 9 &= 3x && \text{iki tarafa da } 2x \text{ ekleyin, iki taraftan da } 2 \text{ çıkarın} \\ x &= 3 && \text{iki tarafı da } 3\text{'e bölün} \end{aligned}
$$

Kontrol: $5 - 2(3 - 3) = 5 - 0 = 5$ ve $3 + 2 = 5$.
:::

::: pitfall pit:fra-minus-bracket (Eksi işareti her terime uygulanır)
$5 - 2(x - 3)$ ifadesinde çarpan $2$ değil, $-2$'dir. $5 - 2x - 6$ yazarsanız $-1 - 2x = x + 2$ denklemini ve yanlış $x = -1$ cevabını elde edersiniz. Kontrol hatayı gösterir: $5 - 2(-1 - 3) = 5 + 8 = 13$, oysa $-1 + 2 = 1$. Parantezdeki her terimi, işareti dahil, $-2$ ile çarpın.
:::

## Ne zaman açmamalı

İlk adım her zaman açmak olmak zorunda değildir. Bir taraf bir sayı ile bir parantezin çarpımı, diğer taraf da bir sayıysa önce bölebilirsiniz.

::: example ex:fra-divide-first (Önce bölün)
$4(x + 1) = 20$ denkleminde parantezi açıp $4x + 4 = 20$, sonra $4x = 16$ ve $x = 4$ elde edebilirsiniz. İki tarafı da doğrudan 4'e de bölebilirsiniz: $x + 1 = 5$, buradan $x = 4$. İki yol da aynı cevabı verir. İkinci yol daha kısadır, çünkü 20, 4'ün katıdır.
:::

Bu yöntem $3(x - 2) = 2(x + 1)$ için işe yaramaz: hiçbir bölme işlemi iki parantezi de aynı anda kaldıramaz. Burada önce parantezleri açarsınız.

::: check chk:fra-brackets
1. $4(x - 3) = 2(x + 1)$ denklemini çözün ve cevabınızı kontrol edin.
2. $7 - (x - 2) = 3$ denklemini çözün.
3. $6(x + 2) = 30$ denklemini iki yolla çözün: önce parantezi açarak ve önce bölerek.
:::
