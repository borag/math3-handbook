---
title: "Rastgele kontrollü deneyler"
source: content/S22-statistics/01-studies-experiments/05-sty-experiments.md
source_hash: "ff1f3a26"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1950'lerin başında çocuk felci Amerika Birleşik Devletleri'nde en çok korkulan hastalıklardan biriydi. En çok küçük çocukları vuruyor ve birçoğunu felçli bırakıyordu. 1954'te Jonas Salk'ın yaptığı bir aşı bir milyondan fazla çocuk üzerinde denendi [@meier1972]. Çocuk felci seyrekti: 1950'lerin ortalama bir yılında 100 000 kişide yaklaşık 50 vaka görülüyordu ve oranı yerden yere, yıldan yıla çok değişiyordu [@meier1972]. Bu yüzden aşıdan sonra oranın düşmesi hiçbir şeyi ispatlamazdı. Denemenin bir kontrol grubuna ihtiyacı vardı ve bu grubun nasıl seçildiği, sonuca güvenilip güvenilemeyeceğini belirledi.

## Deney

::: definition def:sty-rce (Rastgele kontrollü deney)
Araştırmacıların kimin uygulamayı alacağına karar verdiği bir çalışmaya **deney** denir. Denekleri deney grubuna ve kontrol grubuna bir şans yöntemi yerleştiriyorsa, bu çalışmaya **rastgele kontrollü deney** denir. Deney grubu için deneklerin basit rastgele örneklemini seçmek bunun bir örneğidir.
:::

::: definition def:sty-placebo (Plasebo ve çift kör)
Gerçek uygulamaya benzeyen ama etkin bir maddesi olmayan sahte bir uygulamaya (tuzlu su enjeksiyonu gibi) **plasebo** denir. Ne deneklerin ne de yanıtı ölçen kişilerin kimin hangi grupta olduğunu bildiği bir deneye **çift kör deney** denir.
:::

@fig:sty-design planı gösteriyor. Plasebo gereklidir, çünkü insanlar bir uygulama fikrine de tepki verir: hastalar çoğu zaman herhangi bir hap aldıktan sonra kendilerini daha iyi hisseder. Plasebo ile iki grup da “bir uygulama” alır ve yalnızca etkin madde farklı olur. Doktorların körlüğü gereklidir, çünkü birçok tanı yargı ister. Bir çocuğun aşı olduğunu bilen doktor, istemeden, kuşkulu bir vakaya çocuk felcinden başka bir ad verebilir [@meier1972].

::: figure fig:sty-design {fig=s22-sty-design width=1}
Rastgele kontrollü bir deneyin planı. Hangi gönüllünün hangi grupta olacağına yalnızca şans karar verir.
:::

## 1954 çocuk felci denemesi

Denemede aslında farklı bölgelerde kullanılan iki tasarım vardı [@meier1972]. Bazı bölgelerde aşı ikinci sınıftaki bütün çocuklara sunuldu ve birinci ile üçüncü sınıfların çocukları kontrol oldu. Bunlara gözlenen kontroller denir. Öbür bölgelerde ailesi onay veren çocuklar rastgele bir aşı grubuna ve bir plasebo grubuna ayrıldı ve deney çift kör yapıldı. @fig:sty-salk, 100 000 çocukta vaka sayısı olarak çocuk felci oranlarını gösteriyor.

::: figure fig:sty-salk {fig=s22-sty-salk width=1}
1954 denemesinde 100 000 çocukta çocuk felci vakaları [@meier1972]. (a) Rastgele çift kör bölgeler. (b) Gözlenen kontrollü bölgeler.
:::

Rastgele bölgelerde aşılanan 200 745 çocuktan 57'si, plasebo verilen 201 229 çocuktan 142'si çocuk felcine yakalandı. Oranlar şöyledir:
$$ \frac{57}{200745} \cdot 100000 \approx 28 \quad\text{ve}\quad \frac{142}{201229} \cdot 100000 \approx 71 . $$
Aşı, oranı yarısının da altına indirdi. Bölüm 10, 200 000 kişilik gruplar arasındaki bu büyüklükte bir farkın şansın işi olamayacak kadar büyük olduğunu gösterir.

Şimdi onayı olmayan çocuklara bakın. Rastgele bölgelerde bu çocukların oranı, ailesi onay veren ama aşı olmayan çocukların oranından düşüktü: 71'e karşı 46. Gönüllü olan aileler daha eğitimli ve daha varlıklı olma eğilimindeydi [@meier1972]. Böyle ailelerin çocukları çocuk felcine daha çok yakalanıyordu. Freedman ve ortak yazarları bunu hijyenle açıklar: temiz olmayan evlerdeki çocuklar virüsle çoğu zaman erken yaşta, annelerinden gelen antikorlar onları hâlâ korurken karşılaşır [@freedman2007, Bölüm 1]. Yani onay bir karıştırıcı değişkendir.

Gözlenen kontrollü tasarım, hepsinin onayı olan aşılı çocukları, onaylı ve onaysız bütün birinci ve üçüncü sınıf çocuklarıyla karşılaştırır. Kontrol grubu oranı yüksek çocukların ve oranı düşük çocukların karışımıdır, bu yüzden grubun oranı (54) fazla düşüktür. Tasarım aşıyı olduğundan daha zayıf gösterir: 25'e karşı 54. Rastgele tasarım ise 28'e karşı 71 verir. Sınıflar yaş bakımından da farklıdır ve doktorlar hangi çocukların ikinci sınıfta olduğunu biliyordu.

## Rastgele atama neden iki grubu dengeler

Araştırmacılar grupları neden kendileri seçip birbirine benzetmez? Yaş gibi bildikleri değişkenleri dengeleyebilirler. Ama bilmediklerini dengeleyemezler ve kendi seçimleri, fark etmeden, bir grubu kayırabilir. Şans yöntemi, bilinen ve bilinmeyen bütün değişkenleri ortalamada aynı anda dengeler. Sıradaki önerme bunu kesinleştirir.

::: proposition prop:sty-balance (Rastgele atama her özelliği dengeler)
$2m$ denek var ve bunlardan $k$ tanesi belli bir özelliği taşıyor. $m$ deneğin basit rastgele örneklemi deney grubunu, diğer $m$ denek kontrol grubunu oluşturuyor. O hâlde deney grubunda bu özelliği taşıyan deneklerin beklenen sayısı $\frac{k}{2}$'dir ve aynısı kontrol grubu için de geçerlidir.
:::

::: proof
Özelliği taşıyan denekleri 1'den $k$'ye kadar numaralandırın. $i$ numaralı denek deney grubundaysa $X_i = 1$, değilse $X_i = 0$ olsun. $n = m$ ve $N = 2m$ alınırsa, @prop:sty-srs-chance gereğince $i$ numaralı denek deney grubunda $\frac{m}{2m} = \frac12$ olasılıkla bulunur. Yani $X_i$'nin beklenen değeri $1 \cdot \frac12 + 0 \cdot \frac12 = \frac12$'dir. Deney grubunda özelliği taşıyan deneklerin sayısı $X_1 + \cdots + X_k$'dir. Beklenen değerin doğrusallığına göre bunun beklenen değeri $\frac12 + \cdots + \frac12 = \frac{k}{2}$'dir. Özelliği taşıyan diğer denekler kontrol grubundadır, bu yüzden orada beklenen sayı $k - \frac{k}{2} = \frac{k}{2}$'dir.
:::

Önerme her özellik için aynı anda geçerlidir, henüz kimsenin keşfetmediği bir gen için de. Tek bir deneyde iki grup tam olarak eşit olmaz, ama büyük gruplarda şansa bağlı farklar küçüktür ve Bölüm 10 bunları ölçer. Yani iki grup yanıtta şansın açıklayabileceğinden çok daha fazla farklılaşıyorsa geriye kalan tek neden uygulamadır. Rastgele kontrollü bir deneyin neden-sonuç ilişkisini gösterebilmesinin, tek bir gözlemsel çalışmanın ise buna yetmemesinin sebebi budur.

::: pitfall pit:sty-volunteers (Gönüllüler bir kontrol grubu değildir)
Bir uygulamayı seçenlerle seçmeyenleri karşılaştırmak, uygulamayı araştırmacılar verse bile, gözlemsel bir çalışmadır. Çocuk felci denemesinde onayı olmayan çocukların oranı plasebo grubundan düşüktü. Aşılı çocukları onlarla karşılaştıran bir çalışma aşıyı olduğundan az değerlendirirdi. Gönüllüler arasında rastgele atama yapın ve yalnızca gönüllüleri karşılaştırın.
:::

Deneylerin sınırları vardır. Bazı uygulamalar etik nedenlerle insanlar üzerinde denenemez, bazılarının etki etmesi on yıllar alır. O zaman gözlemsel çalışmaları kullanmak ve onları karıştırıcı değişkenlere gösterdikleri özenle değerlendirmek gerekir.

::: check chk:sty-experiments
1. Bir okul, yeni bir okuma programının işe yarayıp yaramadığını test etmek istiyor. 60 öğrenciyle rastgele kontrollü bir deney tasarlayın. Plasebo rolünü ne oynar?
2. @prop:sty-balance önermesinde, 30'u 60 yaşından büyük olan 100 denek alın. Bu 30 kişiden deney grubundakilerin beklenen sayısı kaçtır?
3. Onayı olmayan çocuklar arasındaki çocuk felci oranı neden plasebo grubundakinden düşüktü?
:::
