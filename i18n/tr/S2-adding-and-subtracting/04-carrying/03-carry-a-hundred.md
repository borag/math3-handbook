---
title: Yüzlüğe elde
source: content/S2-adding-and-subtracting/04-carrying/03-carry-a-hundred.md
source_hash: "6540ef76"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sabah 254 kişi hayvanat bahçesini geziyor. Öğleden sonra 172 kişi daha geliyor. O gün hayvanat bahçesini kaç kişi geziyor? $254 + 172$ işlemini yapalım.

İki sayıyı da bloklarla kurun ve bir araya getirin. @fig:carry-hundred-steps (a) içindeki gibi 3 plaka, 12 çubuk ve 6 küçük küp elde edersiniz. Önce birliklere bakın: $4 + 2 = 6$. Bu 9 ya da daha az, bu yüzden elde yoktur. Şimdi onluklara bakın: $5 + 7 = 12$. Bu 9'dan büyük.

::: figure fig:carry-hundred-steps {fig=s2-carry-hundred-steps width=1}
Bloklarla $254 + 172$. (a) Bir arada: 3 plaka, 12 çubuk ve 6 küçük küp. Kesikli çizgi on çubuğu çevreliyor. (b) On çubuk artık bir plaka (beyaz): 4 plaka, 2 çubuk ve 6 küçük küp.
:::

O hâlde @fig:carry-hundred-steps (b) içindeki gibi on çubuğu bir plakayla değiştirin. On onluk bir yüzlüktür, bu yüzden miktar aynı kalır. Şimdi 4 plaka, 2 çubuk ve 6 küçük küp var. Yani $254 + 172 = 426$ ve hayvanat bahçesini 426 kişi geziyor.

@fig:carry-hundred-written aynı adımları alt alta gösteriyor. Birliklerde elde yoktur. Onluklar 12 onluk eder. Onlar basamağına 2 yazın ve yüzlüklerin üstüne küçük bir 1 yazın: bu, elde edilen yüzlüktür. Sonra yüzlükler: $1 + 2 + 1 = 4$.

::: figure fig:carry-hundred-written {fig=s2-carry-hundred-written width=0.3}
Alt alta $254 + 172$. Yüzlüklerin üstündeki küçük 1, elde edilen yüzlüktür.
:::

::: proposition prop:carry-next-place (Sonraki basamağa elde aktarın)
Bir basamağın toplamı 10 ya da daha fazlaysa, onlardan onunu soldaki sonraki basamağın bir birimi yapın. On birlik bir onluk, on onluk bir yüzlük eder. Kalanı basamağa yazın ve elde edilen 1'i sonraki basamağa ekleyin.
:::

::: proof (Neden işe yarar)
Bir onluk on birlik olduğu gibi bir yüzlük de on onluktur (@prop:break-a-hundred). Bu yüzden değiştirme toplamı değiştirmez. Bir basamakta en çok $9 + 9 = 18$ olur, o basamağa elde gelmişse 1 fazla olur. Bu en çok 19 eder. Bu yüzden her basamaktan bir elde her zaman yeter ve kalan tek bir rakamdır.
:::

::: example ex:carry-two-carries (İki elde)
$257 + 175$ kaçtır? Birlikler: $7 + 5 = 12$. 2 yazın ve 1'i onluklara elde olarak aktarın. Onluklar: $1 + 5 + 7 = 13$. 3 yazın ve 1'i yüzlüklere elde olarak aktarın. Yüzlükler: $1 + 2 + 1 = 4$. Yani $257 + 175 = 432$. Bölüm 5'te $432 - 175 = 257$ bulmuştunuz (@ex:brk-two-breaks). İki cevap birbirine uyar: toplamdaki eldeler, farkta tersine yapılan onluk bozmalardır.
:::

::: example ex:carry-tens-only (Yalnızca onluklarda elde)
$381 + 145$ kaçtır? Birlikler: $1 + 5 = 6$, elde yok. Onluklar: $8 + 4 = 12$. 2 yazın ve 1'i elde olarak aktarın. Yüzlükler: $1 + 3 + 1 = 5$. Yani $381 + 145 = 526$.
:::

::: pitfall pit:carry-each-place (Her basamağa bakın)
Kim $254 + 172$ işlemini yapıyor. Birliklerde elde olmadığı için onluklarda da olmadığını düşünüyor. $5 + 7 = 12$ sonucunu 2 diye yazıyor, elde edilen yüzlüğü unutuyor ve 326 buluyor. Her basamağa ayrı ayrı bakmak gerekir. Elde her basamakta çıkabilir: birliklerde, onluklarda, ikisinde de ya da hiçbirinde. Cevabı zihinden bir toplamla kontrol edin: 254, 250'den büyük, 172 de 150'den büyük, bu yüzden toplam 400'den büyüktür.
:::

::: check chk:carry-hundred
1. $163 + 254$ işlemini yapın.
2. $348 + 276$ işlemini yapın. Kaç elde gerekir?
3. Bir okulda 186 kız ve 207 erkek öğrenci var. Okulda kaç öğrenci var?
:::
