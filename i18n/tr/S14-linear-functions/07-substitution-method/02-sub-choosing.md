---
title: Neyi yalnız bırakacağımızı seçmek
source: content/S14-linear-functions/07-substitution-method/02-sub-choosing.md
source_hash: "a4de21bc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çoğu zaman iki denklemden hiçbiri $y = \dots$ ya da $x = \dots$ biçiminde başlamaz. $3x + y = 5$, $2x - 3y = 7$ sistemini alın. Yerine koyma yönteminin 1. adımı, bir denklemde bir bilinmeyeni yalnız bırakmamızı ister. Dört seçenek vardır: birinci ya da ikinci denklemden $x$ veya $y$. Bazı seçimler tam sayı verir, bazıları kesir verir. Bu kısımda 1. adımın her zaman yapılabileceğini ispatlayacak ve iyi seçim yapmayı öğreneceğiz.

## Bir denklemde bir bilinmeyeni yalnız bırakmak

::: proposition prop:sub-solve-for (y'yi yalnız bırakmak)
$p$, $q$ ve $r$ sayıları için $q \neq 0$ olsun. $px + qy = r$ denkleminin çözümleri, şu denklemin çözümleriyle aynıdır:
$$y = \frac{r - px}{q}.$$
Aynı biçimde, $p \neq 0$ ise çözümleri $x = \frac{r - qy}{p}$ denkleminin çözümleriyle de aynıdır.
:::

::: proof
$px + qy = r$ denkleminin iki tarafından $px$ çıkarın. Bu, [[equivalent-equations|denk denklem]] olan $qy = r - px$ denklemini verir. $q \neq 0$ olduğu için iki tarafı $q$'ya bölebiliriz ve denk denklem olan $y = \frac{r - px}{q}$ denklemini elde ederiz. Her adımdan geri dönülebilir: $q$ ile çarpın, sonra $px$ ekleyin. Demek ki iki denklemin çözümleri aynıdır. $x$ için ispat, $x$ ile $y$'nin rolleri değiştirilerek aynı biçimde yapılır.
:::

Önerme $q \neq 0$ olmasını ister. $2x + 0 \times y = 6$ denkleminde $y$ yalnız bırakılamaz: denklem $y$ hakkında hiçbir şey söylemez. Bunun yerine $x = 3$ sonucunu verir.

Yani denklem bilinmeyeni içerdiğinde 1. adım her zaman yapılabilir. @thm:sub-works ile birlikte yöntem, iki bilinmeyenli ve bir denklemi $y$ ya da $x$ içeren her birinci dereceden denklem sisteminde işe yarar. Denklemin ve bilinmeyenin seçimi işi değiştirir ama cevabı değiştirmez.

## İyi bir seçim

Katsayısı 1 ya da $-1$ olan bir bilinmeyen arayın. O zaman 1. adım kesir vermez. @fig:sub-choose yukarıdaki sistem için dört adımı gösteriyor.

::: figure fig:sub-choose {fig=s14-sub-choose width=0.9}
$3x + y = 5$, $2x - 3y = 7$ sisteminin çözümü. Birinci denklemde $y$'nin katsayısı 1'dir, bu yüzden $y$'yi yalnız bırakırız. $5 - 3x$ ifadesi parantez içinde ikinci denkleme girer. Oklar, yöntemin adımlarıyla numaralanmıştır.
:::

::: example ex:sub-choose (Katsayısı 1 olan bilinmeyen)
$3x + y = 5$, $2x - 3y = 7$ sistemini çözün.

Adım 1. $3x + y = 5$ denkleminde $y$ bilinmeyeninin katsayısı 1'dir. $3x$ çıkarın: $y = 5 - 3x$.

Adım 2. İkinci denklemde parantezle yerine koyun: $2x - 3(5 - 3x) = 7$.

Adım 3. [[expand|Açın]]: $2x - 15 + 9x = 7$, yani $11x - 15 = 7$, $11x = 22$ ve $x = 2$.

Adım 4. O zaman $y = 5 - 3 \times 2 = -1$.

Kontrol: $3 \times 2 + (-1) = 5$ ve $2 \times 2 - 3 \times (-1) = 4 + 3 = 7$. Çözüm $(2, -1)$'dir.
:::

::: pitfall pit:sub-brackets (Unutulan parantezler)
@ex:sub-choose örneğinde Canan parantez kullanmadan $2x - 3 \times 5 - 3x = 7$ yazıyor. $-x - 15 = 7$ ve $x = -22$ buluyor. Oysa $y$'nin yerine $5 - 3x$ ifadesinin tamamı geçer, bu yüzden $-3$ her iki terimle de çarpılır: $-3(5 - 3x) = -15 + 9x$. Yerine koyduğunuz ifadeyi her zaman parantez içinde yazın, sonra açın. Her iki denklemde yapılan kontrol hatayı bulur: $x = -22$ ve $y = 5 - 3 \times (-22) = 71$ ile $2 \times (-22) - 3 \times 71 = -257$ çıkar, 7 değil.
:::

## Katsayısı 1 olan bilinmeyen yoksa

Hiçbir katsayı 1 ya da $-1$ değilse 1. adım bir kesir verir. Yöntem yine işler. Kesirden kurtulmak için yeni denklemin iki tarafını paydayla çarpın. @fig:sub-fractions bir sonraki örneğin sistemini gösteriyor.

::: figure fig:sub-fractions {fig=s14-sub-fractions width=0.55}
$2x + 3y = 12$ ve $5x - 4y = 7$ doğruları $(3, 2)$ noktasında kesişir. Hiçbir katsayı 1 değildir ama yerine koyma yine de kesişme noktasının tam yerini verir.
:::

::: example ex:sub-fractions (1. adımda kesirler)
$2x + 3y = 12$, $5x - 4y = 7$ sistemini çözün.

Adım 1. @prop:sub-solve-for önermesindeki gibi birinci denklemde $x$'i yalnız bırakın: $x = \frac{12 - 3y}{2}$.

Adım 2. Yerine koyun: $5 \times \frac{12 - 3y}{2} - 4y = 7$.

Adım 3. İki tarafı 2 ile çarpın: $5(12 - 3y) - 8y = 14$. Açın: $60 - 15y - 8y = 14$, yani $-23y = -46$ ve $y = 2$.

Adım 4. O zaman $x = \frac{12 - 3 \times 2}{2} = \frac{6}{2} = 3$.

Kontrol: $6 + 6 = 12$ ve $15 - 8 = 7$. Çözüm $(3, 2)$'dir.
:::

::: example ex:sub-bad-choice (Örnek olmayan bir durum: zor bir seçim)
@ex:sub-choose örneğinde Tuan, ikinci denklem olan $2x - 3y = 7$ denkleminde $x$'i yalnız bırakıyor: $x = \frac{7 + 3y}{2}$. Bu doğrudur ama bir kesir getirir. $3 \times \frac{7 + 3y}{2} + y = 5$ elde eder, sonra $21 + 9y + 2y = 10$, $11y = -11$ ve $y = -1$ bulur. Cevap yine $(2, -1)$ olur, ama işlem daha uzundur. Bir seçim yanlış değildir, yalnızca daha kolay ya da daha zordur.
:::

::: check chk:sub-choosing
1. $x - 4y = 2$, $3x + 2y = 20$ sistemini çözün. Önce hangi bilinmeyeni yalnız bırakırsınız?
2. $2x + y = 1$, $3x - 2y = 12$ sistemini çözün.
3. Tuan $x + y = 5$, $3x - 2y = 5$ sistemini çözüyor. $y = 5 - x$ yazıyor, sonra $3x - 2 \times 5 - x = 5$ yazıyor. Hatasını bulun ve sistemi çözün.
4. $2x + 3y = 7$, $3x + 2y = 8$ sistemini çözün.
:::
