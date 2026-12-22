---
title: "Öngörü için bootstrap"
source: content/C5-data-analysis/06-model-selection/07-msel-bootstrap.md
source_hash: "02774a5f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım bir öngörü hatasını kestirmek için P2, Bölüm 9'un bootstrap yöntemini kullanır ve yalın kestirimin neden fazla küçük olduğunu gösterir.

## Yalın bootstrap kestirimi

Bir bootstrap örneklemi, verinin $n$ satırından geri koyarak rastgele $n$ satır çeker (@def:boot-bootstrap-law). $B$ örneklem çekin ve $\hat f^{*b}$, $b$ örneklemine yapılan uyum olsun. Öngörü hatasının yalın bootstrap kestirimi her uyumu özgün satırlar üzerinde ölçer:
$$ \widehat{\operatorname{Err}}_{\text{boot}} = \frac{1}{B} \sum_{b=1}^B \frac{1}{n} \sum_{i=1}^n L\big(y_i, \hat f^{*b}(x_i)\big) . $$
Bu kestirim fazla küçüktür. Özgün satırlar test kümesinin rolünü oynar, ama her bootstrap örneklemi onların birçoğunu içerir ve $\hat f^{*b}$ uyumu o satırları görmüştür. Kaç tanesini?

::: proposition prop:msel-bootstrap-distinct (Bir bootstrap örneklemindeki satırlar)
Büyüklüğü $n$ olan bir bootstrap örnekleminde verilen bir satırın bulunma olasılığı $1 - (1 - 1/n)^n$'dir. Bu aynı zamanda örneklemdeki farklı satırların beklenen oranıdır ve $n \to \infty$ iken $1 - 1/e \approx 0.632$'ye yakınsar.
:::

::: proof
$n$ çekilişin her biri $i$ satırını, ötekilerden bağımsız olarak, $1 - 1/n$ olasılığıyla kaçırır. Dolayısıyla bütün çekilişler onu $(1 - 1/n)^n$ olasılığıyla kaçırır. Farklı satırların sayısı, $i$ satırının bulunması olaylarının $n$ göstergesinin toplamıdır ve beklenen değeri $n(1 - (1 - 1/n)^n)$'dir. Son olarak, $h \to 0$ iken $\log(1 - h)/h \to -1$ olduğundan $n \log(1 - 1/n) \to -1$'dir, dolayısıyla $(1 - 1/n)^n \to e^{-1}$'dir.
:::

::: lean prop:msel-bootstrap-distinct
:::

Olasılık $n = 2$ için 0.75, $n = 10$ için 0.651 ve $n = 1000$ için 0.632'dir (@fig:msel-bootstrap). `TestBootstrap` testi 1 tohumuyla, büyüklüğü 1000 olan 1000 örneklem çeker ve farklı satırların ortalama oranını 0.632'ye en çok 0.01 uzaklıkta bulur. Demek ki yalın kestirimdeki satırların yaklaşık $\%63$'ü uyumun gördüğü satırlardır.

::: figure fig:msel-bootstrap {fig=c5-msel-bootstrap width=0.85}
Verilen bir satırın büyüklüğü $n$ olan bir bootstrap örnekleminde bulunmasının $1 - (1 - 1/n)^n$ olasılığı, 1'den 1000'e kadar $n$'ye karşı, logaritmik ölçekte. $n = 1$'deki 1'den noktalı $1 - 1/e = 0.632$ limitine doğru düşer.
:::

## Görülen satırları dışarıda bırakmak

Birini dışarıda bırakan bootstrap her satırı yalnızca onu içermeyen örneklemler üzerinde ölçer. $C_i$, $i$ satırını içermeyen $b$ örneklemlerinin kümesi olsun. O zaman
$$ \widehat{\operatorname{Err}}^{(1)} = \frac{1}{n} \sum_{i=1}^n \frac{1}{\lvert C_i \rvert} \sum_{b \in C_i} L\big(y_i, \hat f^{*b}(x_i)\big) . $$
Artık her satır kendi uyumları için gerçek bir test satırıdır. Ama her uyum yalnızca yaklaşık $0.632n$ farklı satır kullanmıştır; bu yüzden $n$ satırın hepsine yapılan bir uyumdan daha kötüdür ve $\widehat{\operatorname{Err}}^{(1)}$ fazla büyüktür. Efron'un .632 kestiricisi iki yanlılığı karıştırır [@efron1983]:
$$ \widehat{\operatorname{Err}}^{(.632)} = 0.368\, \overline{\operatorname{err}} + 0.632\, \widehat{\operatorname{Err}}^{(1)} . $$

## Şaraplar üzerinde en küçük kareler

Standartlaştırılmış 1199 eğitim şarabına on bir ölçümle en küçük kareleri uyduruyoruz. SplitMix64'ten 9 tohumuyla $B = 200$ bootstrap örneklemi çekiyoruz: her çekiliş, düzgün dağılımlı bir $u$ sayısı için, 0'dan sayılarak $\lfloor n u \rfloor$ numaralı satırı alır. Bootstrap kestirimleri ve iki çapraz doğrulama hatası şunlardır:

| kestirim | değer |
| --- | --- |
| eğitim hatası $\overline{\operatorname{err}}$ | 0.412 |
| yalın bootstrap | 0.417 |
| birini dışarıda bırakan bootstrap | 0.427 |
| .632 kestiricisi | 0.422 |
| 10-katlı çapraz doğrulama, tohum 6 | 0.423 |
| birini dışarıda bırakan çapraz doğrulama | 0.422 |

400 test şarabı üzerindeki hata 0.436'dır. Yalın bootstrap eğitim hatasından yalnızca biraz uzaklaşır. .632 kestiricisi iki tür çapraz doğrulamayla da uyuşur. Hepsi 0.436'nın altındadır.

On iki parametre ve 1199 satırla en küçük karelerin aşırı uyumu azdır, bu yüzden her dürüst kestirim eğitim hatasına yakındır. Esnek uyumlar için yalın bootstrap, aşağıdaki soruların ikincisinin gösterdiği gibi, çok fazla küçük olabilir.

::: check chk:msel-bootstrap
1. 50 eğitim otomobilinden bir bootstrap örneklemi çekiliyor. Yaklaşık kaç farklı otomobil içerir?
2. 1-en yakın komşu regresyonu için $\widehat{\operatorname{Err}}^{(1)}$ neden 0 değildir, buna karşılık 1-en yakın komşunun yalın bootstrap kestirimi neden küçüktür?
3. $\hat y = y$ olan bir uyumun .632 kestirimi dürüst müdür? Onu $\widehat{\operatorname{Err}}^{(1)}$ cinsinden hesaplayın.
:::
