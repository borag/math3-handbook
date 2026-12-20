---
title: Yerine koyma yöntemi
source: content/S14-linear-functions/07-substitution-method/01-sub-method.md
source_hash: "8e88f0c9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kurdele probleminde bir denklem bize $y$'nin ne olduğunu söyledi: $y = 2x + 1$. Sonra $y$'yi öbür denklemden kaldırabildik. Birçok sistemde böyle bir denklem vardır, ya da biz onu elde edebiliriz. Bu kısımda yöntemi ifade ediyoruz ve yöntemin bütün çözümleri ve yalnızca çözümleri bulduğunu ispatlıyoruz.

## Yöntem

::: definition def:sub-method (Yerine koyma yöntemi) {lean="none: the school name for solving a system by solving one equation for one unknown and putting the result into the other equation"}
**Yerine koyma yöntemi**, $x$ ve $y$ cinsinden iki denklemden oluşan bir sistemi dört adımda çözer.

1. Bir denklemde bir bilinmeyeni yalnız bırakın, örneğin $y = mx + b$.
2. Bu ifadeyi öbür denklemde o bilinmeyenin yerine koyun. Bu, tek bilinmeyenli bir denklem verir.
3. Tek bilinmeyenli denklemi çözün.
4. Çözümünü 1. adımdaki ifadeye koyarak öbür bilinmeyeni bulun.

Sonra bulduğunuz ikiliyi sistemin her iki denkleminde kontrol edin.
:::

“Yerine koymak” sözü, bir şeyin yerine başka bir şeyi koymak demektir. S11'de harflerin yerine sayılar koymuştuk. Burada bir harfin yerine bir ifade koyuyoruz, bu yüzden onu parantez içinde yazarız.

## Yöntem neden doğrudur

Yerine koyma işlemi sistemi değiştirir. Aşağıdaki teorem, yeni sistemin çözümlerinin eski sistemin çözümleriyle tam olarak aynı olduğunu söyler. Yani yöntem hiçbir çözümü kaybetmez ve hiçbir çözüm eklemez.

::: theorem thm:sub-works (Yerine koyma çözümleri korur)
$m$, $b$, $p$, $q$ ve $r$ sayı olsun. Şu sistemin
$$y = mx + b, \qquad px + qy = r$$
çözümleri, şu sistemin çözümleriyle aynıdır:
$$y = mx + b, \qquad px + q(mx + b) = r.$$
Yani çözümleri, $px + q(mx + b) = r$ denklemini sağlayan $x$ sayıları için $(x, mx + b)$ ikilileridir.
:::

::: proof
$(x, y)$, birinci sistemin bir çözümü olsun. O zaman $y = mx + b$ olur, yani $y$ ile $mx + b$ aynı sayıdır. Bu sayıyı $px + qy = r$ denkleminde $y$'nin yerine koyalım: $px + q(mx + b) = r$ elde ederiz. Demek ki $(x, y)$ ikinci sistemin bir çözümüdür.

Tersine, $(x, y)$ ikinci sistemin bir çözümü olsun. Yine $y = mx + b$ olur, bu yüzden $px + qy = px + q(mx + b) = r$ olur. Demek ki $(x, y)$ birinci sistemin bir çözümüdür.

İki sistemin çözümleri aynıdır. İkinci sistemde $px + q(mx + b) = r$ denklemi yalnızca $x$ içerir. Bir ikili, ancak ve ancak $x$ bu denklemi sağlıyorsa ve $y = mx + b$ ise çözümdür.
:::

::: example ex:sub-ribbon (Kurdele)
$y = 2x + 1$, $x + y = 7$ sistemini çözün.

Adım 1. Birinci denklem zaten $y$'yi veriyor: $y = 2x + 1$.

Adım 2. İkinci denklemde $y$'nin yerine $2x + 1$ koyun: $x + (2x + 1) = 7$.

Adım 3. Çözün: $3x + 1 = 7$, yani $3x = 6$ ve $x = 2$.

Adım 4. $x = 2$'yi 1. adıma koyun: $y = 2 \times 2 + 1 = 5$.

Kontrol: $5 = 2 \times 2 + 1$ ve $2 + 5 = 7$. Çözüm $(2, 5)$'tir, yani @fig:sub-opening içindeki kesişim noktası.
:::

Cevap bir ikilidir. 3. adım yalnızca $x$'i verir, $y$ için 4. adım gerekir. Yalnızca bir bilinmeyeni bulunmuş bir çözüm bitmiş sayılmaz.

::: example ex:sub-x-first (x'in yerine koymak)
$x = 3y - 2$, $2x + y = 10$ sistemini çözün.

Adım 1. Birinci denklem $x$'i veriyor.

Adım 2. $x$'in yerine $3y - 2$ koyun: $2(3y - 2) + y = 10$.

Adım 3. Parantezi açın: $6y - 4 + y = 10$, yani $7y = 14$ ve $y = 2$.

Adım 4. O zaman $x = 3 \times 2 - 2 = 4$.

Kontrol: $4 = 6 - 2$ ve $8 + 2 = 10$. Çözüm $(4, 2)$'dir.
:::

::: example ex:sub-same-equation (Örnek olmayan bir durum: aynı denkleme geri koymak)
Bao, $x + y = 7$, $2x - y = 2$ sistemini çözüyor. Birinci denklemden $y = 7 - x$ yazıyor ve bunu yine birinci denkleme koyuyor: $x + (7 - x) = 7$, yani $7 = 7$. Bu doğrudur ama $x$ hakkında hiçbir şey söylemez. Bao, başladığı denkleme geri koydu, bu yüzden yeni bir şey öğrenmedi. İkinci denkleme koymalıydı: $2x - (7 - x) = 2$, yani $3x = 9$, $x = 3$ ve $y = 4$.
:::

::: pitfall pit:sub-half-answer (Yarım cevap)
Mai, $y = x + 4$, $3x + y = 16$ sistemini çözüyor ve $4x + 4 = 16$ buluyor, yani $x = 3$. “Cevap 3” yazıyor. Ama sistem bir ikili istiyor. 4. adım $y = 3 + 4 = 7$ verir ve çözüm $(3, 7)$'dir. Kontrol: $9 + 7 = 16$. Her zaman iki bilinmeyenle bitirin ve iki denklemi de kontrol edin.
:::

::: check chk:sub-method
1. $y = x + 3$, $2x + y = 12$ sistemini yerine koyma yöntemiyle çözün.
2. $x = 2y$, $x + y = 9$ sistemini yerine koyma yöntemiyle çözün.
3. $y = 4 - x$, $3x - y = 8$ sistemini yerine koyma yöntemiyle çözün.
4. Tuan, $x + y = 5$ denkleminden $y = 5 - x$ yazıyor, bunu $x + y = 5$ denklemine koyuyor ve $5 = 5$ buluyor. Neyi yanlış yaptı?
:::
