---
title: Denklemleri toplamak ve çıkarmak
source: content/S14-linear-functions/08-elimination-method/01-elm-adding.md
source_hash: "5f69c280"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan bir defter ve bir kalem alıyor ve 10 ödüyor. Bao bir defter ve iki kalem alıyor ve 13 ödüyor. Bao, Canan'dan bir kalem fazla aldı ve 3 fazla ödedi. Demek ki bir kalem 3, bir defter de 7 eder. Denklemlerle $n + p = 10$ ve $n + 2p = 13$ yazarız. Birinci denklemi ikinciden çıkardık: $(n + 2p) - (n + p) = 13 - 10$, yani $p = 3$. Bu kısımda böyle adımların her zaman geçerli olduğunu ispatlayacağız.

## İki eski denklemden yeni bir denklem

İki denklem doğruysa sol tarafların toplamı sağ tarafların toplamına eşittir. Aynısı fark için de geçerlidir. Bir denklemle ötekinin bir katının toplamı için de geçerlidir. Sıradaki teorem daha fazlasını söyler: yeni denklem eski denklemlerden birinin yerine geçebilir ve çözümler değişmez.

::: theorem thm:elm-add (Bir denklemin katını eklemek)
$a$, $b$, $c$, $d$, $e$, $f$ ve $k$ birer sayı olsun.
$$ax + by = c, \qquad dx + ey = f$$
sisteminin çözümleri ile aşağıdaki sistemin çözümleri aynıdır:
$$ax + by = c, \qquad (d + ka)x + (e + kb)y = f + kc.$$
:::

::: proof
$(x, y)$, birinci sistemin bir çözümü olsun. O zaman $ax + by = c$ olur, dolayısıyla $k(ax + by) = kc$ olur. Bunu $dx + ey = f$ denklemine ekleyelim: $dx + ey + k(ax + by) = f + kc$ elde ederiz. Açıp terimleri toplayalım: $(d + ka)x + (e + kb)y = f + kc$. Demek ki $(x, y)$ ikinci sistemin bir çözümüdür.

Tersine, $(x, y)$ ikinci sistemin bir çözümü olsun. Yine $k(ax + by) = kc$ olur. Bunu $(d + ka)x + (e + kb)y = f + kc$ denkleminden çıkaralım: $dx + ey = f$ elde ederiz. Demek ki $(x, y)$ birinci sistemin bir çözümüdür.
:::

$k = 1$ için birinci denklemi ikinciye ekleriz. $k = -1$ için ondan çıkarırız. @fig:elm-family, teoremi baştaki doğrularla gösteriyor.

::: figure fig:elm-family {fig=s14-elm-family width=0.55}
$x + y = 10$ ve $x - y = 4$ doğruları $(7, 3)$ noktasında kesişir. Toplamları olan $2x = 14$, $x = 7$ düşey doğrusudur. Farkları olan $2y = 6$ ise $y = 3$ yatay doğrusudur. Dört doğrunun hepsi $(7, 3)$ noktasından geçer.
:::

Teoremdeki her yeni denklem için $(7, 3)$ kesişme noktası bir çözümdür, bu yüzden denklemin doğrusu o noktadan geçer. $k$ iyi seçilirse katsayılardan biri 0 olan bir doğru elde edilir ve bu doğru kolayca okunur.

## Yöntem

::: definition def:elm-method (Yok etme yöntemi) {lean="none: the school name for solving a system by adding or subtracting multiples of its equations until one unknown is gone"}
**Yok etme yöntemi**, $x$ ve $y$ cinsinden iki birinci dereceden denklemden oluşan bir sistemi dört adımda çözer.

1. Gerekirse denklemlerden birini ya da ikisini 0'dan farklı sayılarla çarpın. Böylece bir bilinmeyenin katsayısı iki denklemde aynı ya da ters işaretli olur.
2. Katsayılar aynıysa denklemlerden birini ötekinden çıkarın. Katsayılar ters işaretliyse denklemleri toplayın. O bilinmeyen yok olur ve tek bilinmeyenli bir denklem kalır.
3. Tek bilinmeyenli denklemi çözün.
4. Bulduğunuz çözümü verilen denklemlerden birinde yerine koyun ve öteki bilinmeyeni bulun.

Sonra ikiliyi verilen iki denklemde de kontrol edin.
:::

“Yok etmek”, ortadan kaldırmak demektir. 1. adım çözümleri değiştirmez, bunu Bölüm 6 gösterir. 2. adım da çözümleri değiştirmez, bunu @thm:elm-add gösterir.

::: example ex:elm-sum-diff (Toplamak)
$x + y = 10$, $x - y = 4$ sistemini çözün.

Adım 1. $y$'nin katsayıları 1 ve $-1$'dir, yani ters işaretlidir.

Adım 2. Denklemleri toplayın: $2x = 14$.

Adım 3. Buradan $x = 7$ bulunur.

Adım 4. $x = 7$ değerini birinci denklemde yerine koyun: $7 + y = 10$, yani $y = 3$.

Kontrol: $7 + 3 = 10$ ve $7 - 3 = 4$. Çözüm $(7, 3)$'tür.
:::

::: example ex:elm-subtract (Çıkarmak)
$3x + 2y = 16$, $x + 2y = 8$ sistemini çözün.

Adım 1. $y$'nin katsayılarının ikisi de 2'dir.

Adım 2. İkinci denklemi birinciden çıkarın: $(3x + 2y) - (x + 2y) = 16 - 8$, yani $2x = 8$.

Adım 3. Buradan $x = 4$ bulunur.

Adım 4. $x = 4$ değerini ikinci denklemde yerine koyun: $4 + 2y = 8$, yani $y = 2$.

Kontrol: $12 + 4 = 16$ ve $4 + 4 = 8$. Çözüm $(4, 2)$'dir.
:::

::: example ex:elm-no-cancel (Örnek olmayan bir durum: hiçbir şey yok olmuyor)
Bao, $x + y = 10$, $2x + y = 13$ sisteminin denklemlerini topluyor. $3x + 2y = 23$ buluyor. Bu denklem çözüm için doğrudur ama iki bilinmeyeni de içerdiği için işe yaramaz. $y$'nin katsayıları aynı, bu yüzden çıkarması gerekir: $(2x + y) - (x + y) = 13 - 10$ denkleminden $x = 3$ bulunur, sonra da $y = 7$ olur.
:::

::: pitfall pit:elm-sign (Çıkarmada işaretler)
Mai, $2x + 3y = 13$, $2x - y = 1$ sisteminin ikinci denklemini birinciden çıkarıyor. $3y - y = 2y$ yazıyor, böylece $2y = 12$ ve $y = 6$ buluyor. Oysa $-y$ terimini çıkarıyor ve $3y - (-y) = 4y$ olur. Doğru sonuç $4y = 12$'dir, yani $y = 3$ ve $x = 2$ olur. Çıkarılan denklemi parantez içine alın: $(2x + 3y) - (2x - y) = 13 - 1$. Sonra dikkatle açın.
:::

::: check chk:elm-adding
1. $x + y = 9$, $x - y = 3$ sistemini çözün.
2. $2x + y = 11$, $2x - 3y = -1$ sistemini çözün.
3. $3x - 2y = 4$, $5x + 2y = 28$ sistemini çözün.
4. $x + 4y = 14$, $3x + 4y = 18$ denklemlerini toplamalı mısınız, çıkarmalı mısınız? Sistemi çözün.
:::
