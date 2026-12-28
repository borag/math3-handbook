---
title: "Simpson paradoksu"
source: content/S22-statistics/11-mistakes/02-mis-simpson.md
source_hash: "f0e954a4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açılıştaki altı bölümün toplamında erkeklerin kabul oranı daha yüksekti, bölümlerin çoğunun içinde ise kadınların oranı daha yüksekti. Bu kısım, ikisinin birden nasıl doğru olabileceğini gösteriyor.

## Küçük bir tabloda tersine dönme

Önce, tersine dönmenin tam olduğu küçük bir örnekle başlıyoruz.

::: example ex:mis-clinics (İki klinik)
Bu örnekteki sayılar gerçek veri değildir. P ve Q klinikleri, bir hastalığın hafif biçimini ve ağır biçimini taşıyan hastaları tedavi ediyor. Tablo, tedavi edilenlerin kaçının iyileştiğini gösteriyor.

| | Hafif | Ağır | Hepsi |
|---|---|---|---|
| P kliniği | 100 kişiden 90 (%90) | 400 kişiden 300 (%75) | 500 kişiden 390 (%78) |
| Q kliniği | 400 kişiden 340 (%85) | 100 kişiden 70 (%70) | 500 kişiden 410 (%82) |

P kliniğinin iyileşme oranı hem hafif biçimde hem ağır biçimde daha yüksektir. Ama bütün hastalar üzerinden bakınca daha yüksek oran Q kliniğindedir.
:::

Tabloda hata yoktur. Nedeni hasta karışımındadır. P kliniği çoğunlukla ağır vakaları tedavi eder: 500 hastasının 400'ü ağırdır. Q kliniği çoğunlukla hafif vakaları tedavi eder. Hafif vakalar iki klinikte de daha sık iyileşir. Böylece Q kliniği, kolay hastalarından yüksek bir genel oran elde eder.

::: definition def:mis-simpson (Simpson paradoksu)
Veriler gruplara ayrılır ve iki tedavi ya da iki tür insan bir oranla karşılaştırılır. Bir karşılaştırma her grubun içinde geçerliyken, tüm grupların toplamlarında bunun tersi geçerliyse **Simpson paradoksu** oluşur.
:::

“Paradoks” adı tam doğru değildir, çünkü hiçbir şey çelişmez. İki karşılaştırma, bir sonraki önermenin göstereceği gibi iki farklı soruyu cevaplar.

## Ağırlıklı ortalama olarak oranlar

Bölüm 1'de, bir değişkenin iki düzeyi olan bir grubun oranının, iki oranın ağırlıklı ortalaması olduğunu bulmuştuk (@prop:sty-rate-mix). Aynısı herhangi sayıda grup için de geçerlidir.

::: proposition prop:mis-rate-weights (Toplam oran bir ağırlıklı ortalamadır)
$n$ kişiyi, büyüklükleri $n_1, \ldots, n_k$ olan $k$ gruba ayırın ve $j$ grubunda bir olayın oranı $q_j$ olsun. O zaman bu olayın $n$ kişinin tamamındaki oranı şudur:
$$ \sum_{j=1}^{k} w_j q_j \quad\text{burada}\quad w_j = \frac{n_j}{n} . $$
$w_j$ ağırlıkları pozitiftir ve toplamları 1'dir.
:::

::: proof
$j$ grubunda olayı yaşayan $n_j q_j$ kişi vardır. Bu yüzden olayı yaşayanların toplam sayısı $\sum_j n_j q_j$ olur ve toplam oran $\frac1n \sum_j n_j q_j = \sum_j \frac{n_j}{n} q_j$ olur. Ağırlıkların toplamı $\frac{1}{n}\sum_j n_j = 1$'dir.
:::

Demek ki toplam oran, grup oranlarının [[weighted-mean|ağırlıklı ortalamasıdır]] (@def:dst-weighted) ve ağırlıklar grupların paylarıdır. İki toplam, grup oranları farklı olduğu için ya da ağırlıklar farklı olduğu için birbirinden ayrılabilir. Ağırlıklar eşitse tersine dönme olamaz.

::: proposition prop:mis-equal-weights (Ağırlıklar eşitse tersine dönme olmaz)
İki tedavinin $j = 1, \ldots, k$ gruplarındaki oranları $p_j$ ve $q_j$ olsun ve her $j$ için $p_j \geq q_j$ olsun. İki tedavinin ağırlıkları da aynı $w_1, \ldots, w_k$ ise şu eşitsizlik geçerlidir:
$$ \sum_{j=1}^{k} w_j p_j \geq \sum_{j=1}^{k} w_j q_j . $$
En az bir $j$ için $p_j > q_j$ ise iki taraf eşit olamaz, yani $>$ geçerlidir.
:::

::: proof
İki tarafın farkı $\sum_j w_j (p_j - q_j)$ olur. Her terim, pozitif bir ağırlıkla en az 0 olan bir sayının çarpımıdır, bu yüzden toplam en az 0'dır. Bir terimde $p_j > q_j$ ise o terim pozitiftir, toplam da öyledir.
:::

@ex:mis-clinics örneğinde ağırlıklar farklıdır. P kliniğinin hafif ve ağır için ağırlıkları 0.2 ve 0.8, Q kliniğinin ağırlıkları 0.8 ve 0.2'dir. Toplam oranlar $0.2 \cdot \%90 + 0.8 \cdot \%75 = \%78$ ve $0.8 \cdot \%85 + 0.2 \cdot \%70 = \%82$ olur. Q kliniğine P kliniğinin ağırlıklarını verirsek oranı $0.2 \cdot \%85 + 0.8 \cdot \%70 = \%73$ olur. Şimdi P daha iyidir, tıpkı @prop:mis-equal-weights önermesinin söylediği gibi.

Yani tersine dönme için iki şey gerekir: gruptan gruba güçlü biçimde değişen grup oranları ve grup karışımları farklı olan iki tedavi. Grupları tanımlayan değişken, burada hastalığın biçimi, bir [[confounding-variable|karıştırıcı değişkendir]] (@def:sty-confounding): klinikle bağlantılıdır ve iyileşme şansını değiştirir.

## Berkeley kabulleri

Artık açılıştaki verileri okuyabiliriz. Tablo, 1973'te en büyük altı bölümün sayılarını veriyor [@bickel1975].

| Bölüm | Kabul edilen erkek | Başvuran erkek | Oran | Kabul edilen kadın | Başvuran kadın | Oran |
|---|---|---|---|---|---|---|
| A | 512 | 825 | %62.1 | 89 | 108 | %82.4 |
| B | 353 | 560 | %63.0 | 17 | 25 | %68.0 |
| C | 120 | 325 | %36.9 | 202 | 593 | %34.1 |
| D | 138 | 417 | %33.1 | 131 | 375 | %34.9 |
| E | 53 | 191 | %27.7 | 94 | 393 | %23.9 |
| F | 22 | 373 | %5.9 | 24 | 341 | %7.0 |
| Hepsi | 1198 | 2691 | %44.5 | 557 | 1835 | %30.4 |

@fig:mis-shares içindeki resim ağırlıkları, yani başvuranların her bölüme düşen paylarını gösteriyor. 2691 erkeğin 825 + 560 = 1385'i, yani %51.5'i A ve B bölümlerine başvurdu. Bu bölümler başvuranların %60'ından fazlasını kabul etti. 1835 kadının yalnızca 133'ü, yani %7.2'si A ve B'ye başvurdu. Diğer kadınların hepsi, başvuranların yaklaşık %35'ini ya da daha azını kabul eden C, D, E ve F bölümlerine başvurdu.

::: figure fig:mis-shares {fig=s22-mis-shares width=1}
1973'te bütün erkek adayların (beyaz sütunlar) ve bütün kadın adayların (boyalı sütunlar) yüzde kaçının Berkeley'deki altı bölümün her birine başvurduğu [@bickel1975]. Her bölümün altında, erkeklerle kadınların birlikte kabul oranı yer alıyor.
:::

@prop:mis-rate-weights önermesine göre erkeklerin genel oranı, kolay bölümlere büyük ağırlık veren bir ağırlıklı ortalamadır. Kadınların genel oranı ise zor bölümlere büyük ağırlık verir. Bu yüzden genel oranlar çoğunlukla bölümlerin kararlarını değil, bölüm seçimlerini karşılaştırır.

::: example ex:mis-standard (Berkeley için eşit ağırlıklar)
Kadınların oranlarına erkeklerin ağırlıklarını verin. Bu, A için $\frac{825}{2691}$, B için $\frac{560}{2691}$ ve böyle devam eden ağırlıklar demektir. Kadın oranlarının ağırlıklı ortalaması o zaman yaklaşık %51.6 olur, aynı ağırlıklarla erkekler için bu %44.5'tir. Şimdi erkeklerin oranlarına kadınların ağırlıklarını verin. Ağırlıklı ortalama yaklaşık %30.2 olur, kadınlar için bu %30.4'tür. İki eşit ağırlık seçiminde de kadınların oranı en az erkeklerin oranı kadar yüksektir.
:::

Bickel, Hammel ve O'Connell, Berkeley'deki bütün bölümleri bu yolla inceledi [@bickel1975]. Toplamlardaki farkın, bölümlerin kadınlara karşı bir yanlılığından değil, kadınların başvurduğu bölümlerden geldiği sonucuna vardılar. Pek çok kadının seçtiği bölümlerde kontenjan başına daha çok başvuran vardı ve bu bölümler herkesin daha küçük bir payını kabul ediyordu.

::: pitfall pit:mis-always-split (Ayırmak her zaman doğru değildir)
Bu örnekten sonra ayrılmış tablonun her zaman doğru tablo olduğu düşünülebilir. Bu yanlıştır. Ayırma, tedaviden önce gelen ve sonucu etkileyen bir değişkenle yapılmalıdır; hastalığın biçimi ya da bölüm gibi. Tedavinin kendisinin değiştirdiği bir değişkenle ayırırsak, ayırma gerçek bir etkiyi gizleyebilir. Hangi tablonun kullanılacağı, hesaba değil, soruya bağlıdır.
:::

::: check chk:mis-simpson
1. @ex:mis-clinics örneğinde P kliniğine Q kliniğinin ağırlıklarını, hafif için 0.8 ve ağır için 0.2 verin. Oranını bulun ve %82 ile karşılaştırın.
2. Bir okulda iki dersin her birinde geçme oranı erkekler için %70, kızlar için %60'tır. İki ders birlikte alındığında kızların geçme oranı daha yüksek olabilir mi? Ağırlıklarla açıklayın.
3. Berkeley tablosunda, A bölümünün erkeklerle kadınların birlikte oranını bulun.
:::
