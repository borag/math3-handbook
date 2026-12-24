---
title: Cevap uyuyor mu?
source: content/S3-multiplying-and-dividing/11-stories-in-two-steps/05-does-it-fit.md
source_hash: "533cb6f3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:find-the-hidden-number kısmında Canan'ın annesi her birinde 6 yumurta olan 3 kutu aldı, 7 yumurta kullandı ve 11 yumurta kaldı. 11 doğru mu? Cevaptan geriye doğru çalışın. Önce son adımın tersini yapın: 7 yumurta kullanıldı, o hâlde onları geri koyun, $11 + 7 = 18$. Sonra ilk adımın tersini yapın: 3 kutudaki 18 yumurta, her kutuda $18 \div 3 = 6$ yumurta eder. @fig:tws-check içinde gösterildiği gibi, hikâyedeki 6 yumurtaya geri dönersiniz. Cevap uyuyor.

::: figure fig:tws-check {fig=s3-tws-check width=1}
Kontrol için geriye doğru çalışın. Üst satır ileri gider: 6 yumurta, 3 ile çarpınca 18, 7 çıkarınca 11. Alt satır ters işlemlerle geri gider: 11, 7 ekleyince 18, 3'e bölünce 6.
:::

::: proposition prop:tws-back (Geriye doğru çalışarak kontrol edin)
Bir hikâyenin cevabını kontrol etmek için cevabınızdan başlayın ve adımların tersini yapın, önce son adımın. Her adım için ters işlemi kullanın: toplama için çıkarma, çıkarma için toplama, çarpma için bölme, bölme için çarpma. Hikâyedeki sayılara geri dönerseniz cevap uyar.
:::

::: proof (Neden işe yarar)
Her işlemin bir ters işlemi vardır. Çıkarma, toplamanın ters işlemidir (@prop:bar-four-facts), bölme de çarpmanın ters işlemidir (@prop:shr-tables). Tersi önce yapılacak adım, son adımdır; tıpkı çorapları çıkarmadan önce ayakkabıları çıkardığınız gibi. Bu yüzden geri adımlar sizi cevaptan, başladığınız sayılara götürür.
:::

::: example ex:tws-estimate (Kontrol için tahmin edin)
Bir okul her birinde 19 top olan 4 kutu alıyor. 15 top sönük. Okulun kaç sağlam topu var? 1. adım: $4 \times 19 = 76$ top. 2. adım: $76 - 15 = 61$ sağlam top. Tahmin: 19, 20'ye yakındır ve $4 \times 20 = 80$, $80 - 15 = 65$ eder. 61 cevabı 65'e yakındır, bu yüzden uyuyor.
:::

::: pitfall pit:tws-cannot-be (Doğru olamayacak bir cevap)
Bir torbada 24 şeker var. 4 çocuk onları eşit olarak paylaşıyor. Eren çarpıyor: $24 \times 4 = 96$ ve her çocuğun 96 şeker aldığını söylüyor. Ama bir torbadan düşen pay, bütün torbadan büyük olamaz. Cevabınızı hikâyenin içinde okuyun. Mantıklı mı? Burada mantıklı değil: her çocuk $24 \div 4 = 6$ şeker alır.
:::

::: check chk:tws-check
1. Kim, her birinde 8 portakal olan 3 torbadan 5 çürük portakal çıkarınca 19 sağlam portakal kaldığını söylüyor. Cevabını geriye doğru çalışarak kontrol edin.
2. Önce tahmin edin, sonra cevabı bulun: bir sinemada her birinde 21 koltuk olan 6 sıra var ve 30 koltuk boş. Sinemada kaç kişi oturuyor?
3. Eren şöyle diyor: “4 arkadaş 36 çıkartmayı paylaşıyor, bu yüzden her arkadaş 40 alır.” İşlem yapmadan, cevabının neden doğru olamayacağını açıklayın.
:::
