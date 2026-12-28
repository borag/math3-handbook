---
title: "Bir oran için aralık"
source: content/S22-statistics/09-confidence-intervals/02-cfi-proportion.md
source_hash: "13402c29"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 8 şu soruyu cevapladı: $p$'yi biliyorsak $\hat{p}$ nereye düşer? Uygulamada $\hat{p}$'yi biliriz ve $p$'yi isteriz. Uzaklıklarla ilgili basit bir özellik, birinci soruyu ikinciye çevirir.

## Kuralı tersine çevirmek

::: proposition prop:cfi-turn (İki yönde uzaklık)
$x$, $p$ ve $m \ge 0$ birer sayı olsun. O zaman $|x - p| \le m$ eşitsizliği, ancak ve ancak $x - m \le p \le x + m$ ise sağlanır.
:::

::: proof
$|x - p| \le m$ demek $-m \le x - p \le m$ demektir. Soldaki eşitsizlikte $p$ ekleyin ve $m$ çıkarın: $-m \le x - p$ eşitsizliği $p \le x + m$ ile aynıdır. Aynı biçimde $x - p \le m$ eşitsizliği $x - m \le p$ ile aynıdır.
:::

Sözle: $x$, $p$'ye en çok $m$ uzaklıktaysa $p$ de $x$'e en çok $m$ uzaklıktadır. Tersi de doğrudur. Uzaklık iki yönde de aynıdır.

::: theorem thm:cfi-cover (Aralık parametreyi kapsar)
$\hat{p}$'nin örnekleme dağılımı normal olsun, merkezi $p$ ve standart hatası $\operatorname{SE}$ olsun. O zaman $\hat{p} - 1.96\operatorname{SE}$ ile $\hat{p} + 1.96\operatorname{SE}$ arasındaki aralığın $p$'yi içerme olasılığı 0.95'tir.
:::

::: proof
@prop:cfi-turn önermesini $x = \hat{p}$ ve $m = 1.96\operatorname{SE}$ ile uygulayalım. Aralık, ancak ve ancak $|\hat{p} - p| \le 1.96\operatorname{SE}$ ise $p$'yi içerir. Demek ki iki olay aynı olaydır ve olasılıkları da aynıdır. @prop:sdi-95 uyarınca bu olasılık 0.95'tir.
:::

@fig:cfi-turn içindeki resim, ispatı $p = 0.4$ ve $n = 100$ için gösteriyor. $\hat{p}$ değeri boyalı bandın içinde olan bir örneklem, $p$'ye ulaşan bir aralık verir. $\hat{p}$ değeri bandın dışında olan bir örneklem ise $p$'yi içermeyen bir aralık verir.

::: figure fig:cfi-turn {fig=s22-cfi-turn width=1}
$p = 0.4$ ve $n = 100$ için $\hat{p}$'nin örnekleme dağılımı. Ortadaki %95 boyalıdır ve 0.304 ile 0.496 arasındadır. Üç örneklem $\hat{p} = 0.35$, 0.45 ve 0.53 verir ve her birinin aralığı $\hat{p} \pm 1.96\operatorname{SE}$'dir. İlk ikisi $p$'yi içerir, üçüncüsü içermez.
:::

## Güven aralığı

::: definition def:cfi-interval (Güven aralığı)
Bir parametre için **güven aralığı**, bir örneklemden öyle bir yöntemle hesaplanan aralıktır ki bu yöntem, bütün örneklemlerin bilinen bir $C$ oranında parametreyi içeren bir aralık verir. $C$ oranına yöntemin **güven düzeyi** denir.
:::

@thm:cfi-cover teoremindeki standart hata bilinmeyen $p$'yi içeriyor. Kısım 1'deki gibi onun yerine $\hat{p}$'yi kullanırız. Bu, anketlerin kullandığı aralığı verir.

::: definition def:cfi-proportion-interval (Bir oran için aralık)
Büyüklüğü $n$ olan ve örneklem oranı $\hat{p}$ olan bir rastgele örneklem için $p$'nin %95 güven aralığı şu iki sayı arasındaki aralıktır:
$$ \hat{p} - 1.96\sqrt{\frac{\hat{p}(1 - \hat{p})}{n}} \quad \text{ile} \quad \hat{p} + 1.96\sqrt{\frac{\hat{p}(1 - \hat{p})}{n}} . $$
:::

Bu değişiklikten sonra düzey hâlâ %95 mi? Aralığın uzunluğu artık rastgeledir, bu yüzden @thm:cfi-cover teoremi doğrudan uygulanmaz. Bunu binom dağılımıyla tam olarak kontrol edebiliriz. $p = 0.4$ ve $n = 100$ için, $\hat{p} = \frac{k}{100}$ için bulunan aralığın 0.4'ü içerdiği, 0'dan 100'e kadar bütün $k$ değerlerinin olasılıklarını toplayın. Toplam yaklaşık 0.948'dir. $p = 0.5$ ve $n = 1000$ için yaklaşık 0.946'dır. Demek ki örneklemde en az 10 başarı ve 10 başarısızlık varsa, yani Bölüm 8'deki kural sağlanıyorsa düzey %95'e yakındır.

::: example ex:cfi-park (Park)
$\hat{p} = 0.52$ olan, 1000 seçmenlik ankette hata payı yaklaşık 0.031'dir. $p$ için %95 güven aralığı $0.52 - 0.031 = 0.489$ ile $0.52 + 0.031 = 0.551$ arasındadır. Yani parka verilen destek yarının altında olabilir. Anket, çoğunluğun parkı desteklediğini göstermez.
:::

::: example ex:cfi-small-poll (İki anket)
@fig:cfi-opening içindeki 400 seçmenlik ankette $\hat{p} = 0.55$ ve hata payı $1.96\sqrt{\frac{0.55 \cdot 0.45}{400}} \approx 0.049$'dur. Aralığı 0.501 ile 0.599 arasındadır. 1500 seçmenlik ankette $\hat{p} = 0.51$ ve hata payı 0.025'tir, bu yüzden aralığı 0.485 ile 0.535 arasındadır. İki aralık da 0.501 ile 0.535 arasındaki değerleri içerir.
:::

::: pitfall
10 başarı ve 10 başarısızlık kuralı önemlidir. $p = 0.05$ ve $n = 20$ için @def:cfi-proportion-interval tanımındaki aralık, bütün örneklemlerin yalnızca yaklaşık %64'ünde $p$'yi içerir. Bir neden: hiç başarı içermeyen bir örneklem $\hat{p} = 0$ verir ve 0 ile 0 arasındaki aralığı oluşturur. Bu aralık $p > 0$ olan hiçbir $p$'yi içermez.
:::

::: check chk:cfi-proportion
1. 500 öğrencilik bir rastgele örneklemde öğrencilerin %60'ının bir çalgı çaldığı görülüyor. Bütün öğrencilerin oranı için %95 güven aralığını bulun.
2. Bir anket 0.42 ile 0.48 arasında bir aralık veriyor. $\hat{p}$ neydi ve hata payı neydi?
3. Birinci sorudaki aralık, 10 başarı ve 10 başarısızlık kuralına göre güvenilir midir?
:::
