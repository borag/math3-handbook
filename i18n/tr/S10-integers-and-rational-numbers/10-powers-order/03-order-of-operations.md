---
title: İşlem önceliği
source: content/S10-integers-and-rational-numbers/10-powers-order/03-order-of-operations.md
source_hash: "d10afa08"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: ""
---

Açılıştaki soruya dönelim: $2 + 3 \times 4$ ifadesi 20'ye mi, 14'e mi eşittir? Bir dükkân düşünün. Tanesi 1 liradan 2 kalem ve tanesi 4 liradan 3 kutu alıyorsunuz. Toplam $2 + 3 \times 4$ olur ve her dükkân sahibi 14 lira bulur: 3 kutu birlikte 12 lira tutar, sonra kalemler buna 2 lira ekler. Bir çarpım tek bir tutardır, bu yüzden toplamadan önce onu hesaplarız. Matematikte herkes bu konuda ve birkaç kuralda daha anlaşmıştır.

::: definition def:pwr-order (İşlem önceliği) {lean="none: a convention of school notation for reading expressions; in Lean the parser fixes the precedence of + and * and ^, and Mathlib gives each expression a tree"}
Bir ifadenin değerini bulmak için şu sırayla çalışın:

1. Önce her parantez çiftinin içini hesaplayın.
2. Sonra kuvvetleri hesaplayın.
3. Sonra soldan sağa doğru çarpma ve bölme yapın.
4. En son soldan sağa doğru toplama ve çıkarma yapın.
:::

@fig:pwr-levels dört adımı gösteriyor. Bu sıra bir uzlaşımdır, yani matematik yazan herkes arasında yapılmış bir anlaşmadır. Bu sayede her ifadenin tam olarak bir değeri olur ve okuyan kişi, yazan kişiyle aynı sayıyı bulur. Parantezler önce gelir; böylece yazan kişi istediğinde her zaman farklı bir sırayı zorunlu kılabilir: $(2 + 3) \times 4 = 20$.

::: figure fig:pwr-levels {fig=s10-pwr-levels width=0.75}
Yukarıdan başlayarak işlem önceliği. 3. ve 4. adımlarda soldan sağa doğru çalışın.
:::

::: example ex:pwr-order (İşlem önceliğini kullanmak)
1. $2 + 3 \times 4 = 2 + 12 = 14$.
2. $20 - 4 \times 3 + 2 = 20 - 12 + 2 = 8 + 2 = 10$.
3. $2 \times 3^{2} = 2 \times 9 = 18$. Önce kuvvet alınır, bu yüzden bu $6^{2} = 36$ değildir.
4. $12 \div 3 \times 2 = 4 \times 2 = 8$. Soldan sağa doğru çarpın ve bölün.
5. $(-4) + 6 \div (-2) = (-4) + (-3) = -7$.
:::

::: example ex:pwr-order-non (Örnek olmayan bir durum)
Leo $12 \div 3 \times 2 = 12 \div 6 = 2$ yazıyor. Önce çarpma yapıyor, çünkü “çarpma bölmeden önce gelir” diye düşünüyor. Ama çarpma ve bölme aynı adımdadır ve soldan sağa doğru yapılır. Bu yüzden önce $12 \div 3 = 4$ gelir, sonra $4 \times 2 = 8$ olur. Aynı şekilde $10 - 4 + 3 = 9$ olur, $10 - 7 = 3$ değil.
:::

## Bir kuvvetin önündeki eksi işareti

$-3^{2}$ nedir? Bir sayının önündeki eksi işareti onun ters işaretli sayısını verir. Bölüm 5'te gösterildiği gibi, bir sayının ters işaretli sayısı, sayının $-1$ ile çarpımıdır. Yani eksi işareti gizli bir çarpmadır ve kuvvet ondan önce alınır.

::: proposition prop:pwr-minus-power (Bir kuvvetin önündeki eksi işareti)
Her $a$ sayısı ve $n \ge 1$ olan her $n$ doğal sayısı için $-a^{n} = (-1) \times a^{n}$ olur; bu, $a^{n}$'nin ters işaretli sayısıdır. Özellikle $-a^{2}$ hiçbir zaman pozitif değildir, oysa $(-a)^{2} = a^{2}$.
:::

::: proof
Bölüm 5'e göre her $b$ sayısı için $-b = (-1) \times b$ olur. $-a^{n}$ ifadesindeki işlemler kuvvet alma ve $-1$ ile çarpmadır. Önce kuvvet alınır, bu yüzden $-a^{n} = (-1) \times a^{n}$ olur. $a^{2}$ karesi hiçbir zaman negatif değildir, bu yüzden onun ters işaretli sayısı olan $-a^{2}$ hiçbir zaman pozitif değildir. $(-a)^{2}$ ifadesinde önce parantezler gelir ve $(-a) \times (-a) = a \times a = a^{2}$.
:::

Demek ki $-3^{2} = -9$, ama $(-3)^{2} = 9$. Tabanın $3$ mü yoksa $-3$ mü olduğunu parantezler belirler.

## Uzun bir ifade için bir yöntem

::: example ex:pwr-method-order (Sırayla çalışmak)
$5 + 2 \times (-3)^{2} - 8 \div 4$ ifadesinin değerini bulun.

Adım 1. Parantezler: parantezin içinde yalnızca $-3$ var, bu yüzden içeride hesaplanacak bir şey yok.

Adım 2. Kuvvetler: $(-3)^{2} = 9$. İfade artık $5 + 2 \times 9 - 8 \div 4$ olur.

Adım 3. Soldan sağa doğru çarpma ve bölme: $2 \times 9 = 18$ ve $8 \div 4 = 2$. İfade artık $5 + 18 - 2$ olur.

Adım 4. Soldan sağa doğru toplama ve çıkarma: $5 + 18 = 23$ ve $23 - 2 = 21$. Böylece değer 21 olur.
:::

::: pitfall pit:pwr-minus-square (Eksi üçün karesi)
$-3^{2} = -9$, çünkü eksi işaretinden önce kare alınır. $-3$'ün karesini almak için parantezleri yazın: $(-3)^{2} = 9$. Birçok kişi ve bazı hesap makineleri $-3^{2}$ ifadesini farklı biçimlerde okur, bu yüzden $(-3)^{2}$ demek istediğinizde parantezleri yazın.
:::

::: check chk:pwr-order-of-operations
1. $18 - 6 \times 2$ ve $(18 - 6) \times 2$ değerlerini bulun.
2. $3 \times 2^{3}$ ve $(3 \times 2)^{3}$ değerlerini bulun.
3. $-4^{2}$, $(-4)^{2}$ ve $-(-4)^{2}$ değerlerini bulun.
4. $24 \div 4 \div 2$ ve $24 \div (4 \div 2)$ değerlerini bulun.
:::
