---
title: Önce tahmin edin
source: content/S2-adding-and-subtracting/07-check-and-estimate/04-estimate-first.md
source_hash: "df0f070d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tahmin, cevaba yakın olan ama tam olması gerekmeyen bir sayıdır (@sec:estimate-a-lot). Cevabı bulmadan önce tahmini aklınızdan bulabilirsiniz. Sayıları yuvarlayın, sonra yuvarlak sayıları toplayın ya da çıkarın. Yuvarlak sayıları toplamak kolaydır.

Şenlikte cumartesi günü 468, pazar günü 357 bilet satıldı. Bu yaklaşık kaç bilet eder? En yakın yüzlüğe yuvarlayın: 468 yaklaşık 500, 357 yaklaşık 400'dür. Demek ki toplam yaklaşık $500 + 400 = 900$'dür.

Daha yakın bir tahmin için en yakın onluğa yuvarlayın: 468 yaklaşık 470, 357 yaklaşık 360'tır. O zaman $470 + 360 = 830$ olur. @fig:est-near içindeki şekle bakın. Cevap 825'tir. 830 olan tahmin cevaptan 5 uzaktadır. 900 olan tahmin cevaptan 75 uzaktadır.

::: figure fig:est-near {fig=s2-est-near width=0.9}
$468 + 357 = 825$ toplamı ve ona ait iki tahmin. En yakın onluğa yuvarlamak toplama yakın olan 830'u verir. En yakın yüzlüğe yuvarlamak daha uzak olan 900'ü verir.
:::

::: proposition prop:est-near (Tahmin ne kadar yakındır)
İki sayının her birini en yakın onluğa yuvarlayın ve yuvarlak sayıları toplayın. O zaman tahmininiz toplamdan en fazla 10 uzaktadır.
:::

::: proof (Neden işe yarar)
Bir sayıyı en yakın onluğa yuvarladığınızda onu en fazla 5 adım kaydırırsınız. Birinci sayı en fazla 5 adım, ikinci sayı da en fazla 5 adım kayar. İkisi birlikte toplamı en fazla $5 + 5 = 10$ adım kaydırır.
:::

En yakın yüzlüğe yuvarlamak daha hızlıdır ama tahmin daha uzak olabilir. Her sayı 50 adıma kadar kayabilir, bu yüzden toplam 100 adıma kadar kayabilir. Yakın bir tahmin için onlukları seçin. Hızlı bir tahmin için yüzlükleri seçin.

Bir farkı da aynı yolla tahmin edebilirsiniz. $604 - 278$ için en yakın onluğa yuvarlayın: $600 - 280 = 320$. Cevap olan 326, 320'ye yakındır. Kim, @sec:undo-to-check kısmında 326 bulmuştu, yani onun cevabı da bu kontrolden geçer.

::: example ex:est-enough (500 yeter mi?)
Bir sınıfın 500 çıkartması var. Bir oyun için 238, başka bir oyun için 247 çıkartmaya ihtiyacı var. 500 çıkartma yeter mi? Tahmin edin: 238 yaklaşık 240, 247 yaklaşık 250'dir. Demek ki sınıfın yaklaşık $240 + 250 = 490$ çıkartmaya ihtiyacı var. Bu, 500'e yakındır, bu yüzden tahmin size kesin bir şey söylemez. Cevabı bulun: $238 + 247 = 485$. 485, 500'den azdır, yani çıkartmalar yeter ve 15 tane artar.
:::

::: pitfall pit:est-not-answer (Tahmin cevap değildir)
Eren'den $468 + 357$ toplamını bulması isteniyor ve Eren 830 yazıyor. Ama 830 bir tahmindir. Soru toplamı istiyor ve toplam 825'tir. Tahmini cevabınızı kontrol etmek için kullanın, cevabın yerine değil. Tahmin verirken “yaklaşık” deyin: “yaklaşık 830”.
:::

::: check chk:est-first
1. $382 + 211$ işlemini en yakın yüzlüğe yuvarlayarak tahmin edin.
2. $56 + 29$ işlemini en yakın onluğa yuvarlayarak tahmin edin.
3. $713 - 488$ işlemini en yakın onluğa yuvarlayarak tahmin edin. Sonra cevabı bulun.
:::
