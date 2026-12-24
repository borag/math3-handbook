---
title: On birlik bir onluk yapar
source: content/S2-adding-and-subtracting/04-carrying/02-ten-ones-make-a-ten.md
source_hash: "b8a40069"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi $47 + 26$ işlemini, Eren'in çubuklarıyla yaptığı gibi bulun. 47 ve 26'yı bloklarla kurun ve bir araya getirin. @fig:carry-ten-steps (a) içindeki gibi 6 çubuk ve 13 küçük küp elde edersiniz. Cevap 6 onluk ve 13 birlik midir? Bu doğrudur ama henüz yazabileceğiniz bir sayı değildir. Bir basamağa yalnızca bir rakam yazılabilir ve bir rakam hiçbir zaman 9'dan büyük olmaz.

::: figure fig:carry-ten-steps {fig=s2-carry-ten-steps width=1}
Bloklarla $47 + 26$. (a) Bir arada: 6 çubuk ve 13 küçük küp. Kesikli çizgi küçük küplerden onunu çevreliyor. (b) On küçük küp şimdi bir çubuk (beyaz): 7 çubuk ve 3 küçük küp.
:::

O hâlde küçük küplerden onunu alın ve bir çubukla değiştirin, @fig:carry-ten-steps (b) içindeki gibi. Şimdi 7 çubuk ve 3 küçük küp var. Miktar hâlâ aynıdır, çünkü bir çubuk on küçük küptür (@prop:break-a-hundred). Artık her basamakta 9 ya da daha az var. Demek ki $47 + 26 = 73$.

Birliklerin toplamı on ya da daha fazla olursa on birlikten bir onluk yaparız. Bu onluğa **elde** deriz ve onu onlukların üstüne yazarız. Böyle toplamaya eldeli toplama denir. Bu, Bölüm 5'te bir onluğu bozarken yapacağınız değişimin aynısıdır, ama ters yöndedir.

::: proposition prop:carry-ten (Eldeyi onluklara ekleyin)
Birliklerin toplamı 10 ya da daha fazlaysa onlardan onunu bir onluk yapın. Geriye kalan birlikleri birler basamağına yazın. Yeni onluğu onluklara ekleyin.
:::

::: proof (Neden işe yarar)
On birlik bir onluktur (@prop:break-a-hundred), bu yüzden değişim toplamı değiştirmez. Bir değişim de her zaman yeter. Her sayıda en çok 9 birlik vardır, bu yüzden birliklerin toplamı en çok $9 + 9 = 18$ olur. Bunlardan on tanesini alınca en çok 8 birlik kalır. Bu da tek bir rakamdır.
:::

## Eldeyi yazın

Blokları her seferinde çizmeniz gerekmez. @fig:carry-written (a), eldeden sonraki toplamı bir basamak tablosunda gösteriyor: 7 onluk ve 3 birlik. Eldeki onluk beyazdır. @fig:carry-written (b) içinde aynı adımları alt alta yazıyoruz.

::: figure fig:carry-written {fig=s2-carry-written width=0.9}
Eldeden sonra $47 + 26$. (a) Bir basamak tablosunda: 7 onluk ve 3 birlik. (b) Alt alta: eldeki onluk, onlar sütununun üstündeki küçük 1'dir ve cevap 73'tür.
:::

Birliklerle başlayın: $7 + 6 = 13$. Bu 1 onluk ve 3 birliktir. 3'ü çizginin altına, birler basamağına yazın. Onlukların üstüne küçük bir 1 yazın: bu, eldeki onluktur. Sonra onlukları toplayın ve küçük 1'i unutmayın: $1 + 4 + 2 = 7$. Demek ki $47 + 26 = 73$.

::: example ex:carry-fifty-eight (Elli sekiz ve otuz dört)
$58 + 34$ kaçtır? Birlikler: $8 + 4 = 12$. Bu 1 onluk ve 2 birliktir. 2'yi yazın, 1'i onluklara elde olarak aktarın. Onluklar: $1 + 5 + 3 = 9$. Demek ki $58 + 34 = 92$.
:::

::: example ex:carry-zero-ones (Tam on birlik)
$36 + 44$ kaçtır? Birlikler: $6 + 4 = 10$. Bu 1 onluk ve 0 birliktir. Birler basamağına 0 yazın ve 1'i elde olarak aktarın. Onluklar: $1 + 3 + 4 = 8$. Demek ki $36 + 44 = 80$. 0 birler basamağının yerini tutar, bu yüzden onu atlamayın.
:::

::: pitfall pit:carry-whole-thirteen (Birliklerin altına yalnızca birlikleri yazın)
Eren, @fig:carry-pitfall (a) içindeki gibi $47 + 26 = 613$ yazıyor. Birlikler 13 ediyor ve o, 13'ün tamamını çizginin altına yazıyor. Sonra onluklar 6 ediyor ve 6'yı 13'ün önüne yazıyor. Ama 13 birler basamağına sığmaz: o 1 onluk ve 3 birliktir. Kim başka bir hata yapıyor, @fig:carry-pitfall (b) içindeki gibi. 3'ü yazıyor ama eldeki onluğu unutuyor ve 63 buluyor. Şunu sorun: “Cevap makul mü?” 47 ve 26'nın ikisi de 50'den küçüktür, bu yüzden toplam 100'den küçüktür. Bu, 613'ü eler. 63 ise çok küçüktür. Onluklar $40 + 20 = 60$ verir, birlikler de $7 + 6$ verir ve bu 10'dan büyüktür. Demek ki toplam 70'ten büyüktür. Doğru cevap 73'tür.
:::

::: figure fig:carry-pitfall {fig=s2-carry-pitfall width=0.55}
$47 + 26$ için iki yanlış cevap. (a) Eren, 13'ün tamamını çizginin altına yazdı. (b) Kim, eldeki onluğu unuttu.
:::

::: check chk:carry-ten
1. $29 + 45$ işlemini yapın.
2. $63 + 27$ işlemini yapın.
3. $52 + 36$ işleminde elde var mı? $57 + 36$ işleminde? İki cevabı da bulun.
:::
