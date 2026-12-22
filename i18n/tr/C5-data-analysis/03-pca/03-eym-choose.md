---
title: "Kaç bileşen"
source: content/C5-data-analysis/03-pca/03-eym-choose.md
source_hash: "4faa894d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Temel bileşenler, $p$ değişkenin yerine $k$ skor koyar. $k$'nin seçimi bir ödünleşimdir: küçük bir $k$ yalın bir resim verir, büyük bir $k$ verinin daha çoğunu korur. Hiçbir teorem $k$'yi belirlemez, ama dört kural yaygın olarak kullanılır. Her biri $S$'nin $\lambda_1 \ge \dots \ge \lambda_p$ özdeğerlerine kendi yolundan bakar.

## Varyansın payı ve yamaç birikinti grafiği

Birinci kural, bileşenleri toplam varyansın verilen bir payını, çoğu zaman $\%80$, $\%90$ ya da $\%95$'ini tutan en küçük $k$'yi alır. @def:explained-variance gereğince bu pay $(\lambda_1 + \dots + \lambda_k) / \operatorname{tr} S$'dir. Rakamlar $\%80$ için 13, $\%90$ için 21, $\%95$ için 29 bileşen ister. $k = 13$'te pay $\%80.29$'dur. `TestDigitCounts` testi üç sayımı `CountFor` fonksiyonuyla kontrol eder.

::: definition def:eym-scree (Yamaç birikinti grafiği)
Bir veri matrisinin temel bileşenlerinin $\lambda_j$ varyanslarının $j = 1, 2, \dots$'ye karşı grafiğine o veri matrisinin **yamaç birikinti grafiği** (scree plot) denir.
:::

::: lean def:eym-scree
:::

R. Cattell grafiğe, bir uçurumun dibinde biriken gevşek taşların (scree) adını verdi [@cattell1966]. Büyük özdeğerler uçurumu oluşturur, küçükler ise düz bir moloz yamacında yatar. Onun kuralı, yamaç başlamadan önceki, yani grafiğin büküldüğü yerden ya da dirseğinden önceki bileşenleri tutar. Dirseği temiz bir örnekte görmek kolay, gerçek veride görmek zordur. @fig:eym-scree içindeki rakamlar ilk altı bileşen boyunca hızlı, sonra yavaş düşer ve keskin bir büküm yoktur.

::: figure fig:eym-scree {fig=c5-eym-scree width=0.9}
Rakamların yamaç birikinti grafiği: bileşenlerin $\lambda_1, \dots, \lambda_{30}$ varyansları (vurgulu noktalar), ortalamaları olan 18.78'deki Kaiser doğrusu (gri çizgi) ve paralel analizin eğrisi (gri kesikli çizgi). Eğri, sütunları bağımsız normal olan ve varyansları piksellerinkiyle aynı olan, $1797 \times 64$ boyutlu 50 simüle matrisin örneklem kovaryansının ortalama özdeğerlerini verir (tohum 20260301). Kaiser kuralı 14, paralel analiz 9 bileşen tutar; $\lambda_9 = 40.31$ eğrinin (38.31) üstünde, $\lambda_{10} = 37.01$ altındadır (37.35).
:::

## Kaiser kuralı

H. Kaiser, varyansı $\operatorname{tr} S / p$ ortalama varyansının üstünde olan bileşenleri tutmayı önerdi [@kaiser1960]. Böyle bir bileşen, ortalama bir değişkenden daha çok varyans tutar. Kaiser bu kuralı, $S$'nin korelasyon matrisi ve ortalamanın 1 olduğu standartlaştırılmış veri için ifade etti. Dolayısıyla standartlaştırılmış veri için kural, $\lambda_j > 1$ olan bileşenleri tutar. Rakamlar için ortalama 18.78'dir ve 14 özdeğer onun üstündedir.

Kural basittir ve $p$ büyük olduğunda çoğu zaman gereğinden fazla bileşen tutar. Hiçbir yapısı olmayan verinin bile ortalamanın üstünde örneklem özdeğerleri vardır. Sonraki kural ne kadar üstünde olduklarını ölçer.

## Paralel analiz

$X$'in sütunları bağımsız normal değişkenler olsun. Gerçek kovaryans köşegendir ve her doğrultu yalnızca değişkenlerin varyansını taşır. Örneklem kovaryansının özdeğerleri yine de eşit değildir, çünkü örnekleme onları yayar. Böyle bir örneklemin en büyük özdeğeri, bir sütunun en büyük varyansının epey üstündedir; $p / n$ büyüdükçe bu fark da büyür.

J. Horn veriyi bu yayılmayla karşılaştırmayı önerdi [@horn1965]. Buna **paralel analiz** (parallel analysis) denir: $X$ ile aynı boyutta, sütunları bağımsız normal olan birçok veri matrisini simüle eder ve bunların örneklem kovaryansının $j$. özdeğerinin ortalaması $\mu_j$'yi hesaplar. $\lambda_j \le \mu_j$ olan ilk $j$'den önce gelen bileşenleri tutar. Horn korelasyon matrisiyle çalıştı. Biz kovaryans matrisini kullanır ve simüle edilen her sütuna $X$'in sütununun varyansını veririz.

::: algorithm alg:eym-parallel (Paralel analiz)
1. $l = 1, \dots, p$ için $s_l \leftarrow$ $X$'in $l$. sütununun standart sapması
2. $j = 1, \dots, \min(n, p)$ için $\mu_j \leftarrow 0$
3. $R$ kez yineleyin:
4. | $Y \leftarrow$ her $g_{il}$ standart normal olmak üzere $y_{il} = s_l g_{il}$ olan $n \times p$ matris
5. | $t_1 \ge t_2 \ge \dots \leftarrow$ merkezlenmiş $Y_c$'nin tekil değerleri
6. | her $j$ için $\mu_j \leftarrow \mu_j + t_j^2 / \bigl( (n - 1) R \bigr)$
7. $k \leftarrow$ her $i \le j$ için $\lambda_i > \mu_i$ olan en büyük $j$ ya da $\lambda_1 \le \mu_1$ ise 0
8. $\mu$'yü ve $k$'yi döndürün
:::

`pca` paketinin `Parallel` fonksiyonu 1-6. satırları sabit bir tohumla, `Retained` ise 7. satırı yapar. Her yinelemenin maliyeti bir indirgenmiş tekil değer ayrışımı, yani $O(np \min(n, p))$ işlemdir. 5. satır, @sec:eym-svd kısmındaki nedenlerle tekil değer ayrışımını kullanır.

```go file=examples/C5/pca/pca.go region=eym-parallel
for r := 0; r < reps; r++ {
    Y := mat.New(n, p)
    for i := 0; i < n; i++ {
        for j := 0; j < p; j++ {
            Y.Set(i, j, sd[j]*rng.NormFloat64())
        }
    }
    Yc, _ := Centre(Y)
    s, err := svd.Values(Yc)
    if err != nil {
        return nil, err
    }
    for j := range mean {
        mean[j] += s[j] * s[j] / float64(n-1) / float64(reps)
    }
}
```

Rakamlar için paralel analiz 9 bileşen tutar. @fig:eym-scree içinde dokuzuncu özdeğer 40.31, eğrinin 38.31 değerinin üstünde, onuncu özdeğer 37.01 ise 37.35'in altındadır. `TestParallelDigits` testi başka bir tohumla aynı sayımı bulur. Simüle edilen eğri 47'ye yakın başlar ve yavaş düşer; bir pikselin ortalama varyansı olan 18.78'in çok üstündedir. Demek ki Kaiser doğrusu gürültünün büyük bölümünün altındadır ve kuralı, rastgele verinin de üreteceği bileşenleri tutar.

## İki veri kümesi

Bu ciltteki Bölüm 1'in penguenlerinin farklı birimlerde dört vücut ölçümü vardır, bu yüzden önce onları standartlaştırırız [@gorman2014]. Dört ölçümünün hepsi bulunan 342 kuş için korelasyon matrisinin özdeğerleri 2.754, 0.773, 0.365 ve 0.108'dir. Toplamları, değişkenlerin sayısı olan 4'tür. Paylar $\%68.84$, $\%19.31$, $\%9.13$ ve $\%2.71$'dir. Demek ki iki bileşen varyansın $\%88.16$'sını, üç bileşen $\%97.29$'unu tutar.

Kaiser kuralı penguenler için bir bileşen tutar, çünkü yalnızca $2.754$ değeri 1'in üstündedir. Paralel analiz de bir tane tutar ve `TestPenguinShares` payları ve bu sayımı kontrol eder. Düzlemdeki bir resim yine de iki bileşen ister ve @sec:eym-beyond kısmının gösterdiği gibi ikincisi bir türü ayırır. Rakamlar için kurallar 9, 13, 14 ve 21 bileşen verir. Aralarında amaç karar verir: bir resim için iki, sıkıştırma için varyansın bir payı, yapıyı gürültüden ayırmak için paralel analiz.

## İyi huylu, dışbükey olmayan bir problem

@eq:eym-trace-max içindeki maksimum, sütunları ortonormal olan $W$ matrisleri üzerinden alınır. Bu küme dışbükey değildir, problem de değildir; bu yüzden dışbükey optimizasyonun yöntemleri uygulanamaz. Yine de problem kolaydır. $\lambda_k > \lambda_{k+1}$ olsun. $\operatorname{tr}(W^{\mathsf T} S W)$'nin bu küme üzerindeki kritik noktaları, sütunları $S$'nin herhangi $k$ ortonormal özvektörüyle aynı alt uzayı geren $W$'lerdir. Yalnızca $V_k$'nin gerdiği uzay bir yerel maksimum verir. Başka her kritik noktada fonksiyon hâlâ bir yönde artar. Bu yüzden fonksiyonu tırmanan ve böyle noktalarda durmayan bir yöntem temel alt uzayı bulur. C4 Optimizasyon, Bölüm 12 böyle iyi huylu, dışbükey olmayan problemleri inceler.

::: check chk:eym-choose
1. $p$ değişkenin bir korelasyon matrisinin özdeğerlerinin toplamı neden her zaman $p$'dir?
2. Iris çiçeklerinin kovaryans özdeğerleri 4.2282, 0.2427, 0.0782 ve 0.0238'dir. Kaiser kuralı kaç bileşen tutar?
3. Paralel analizde, simüle edilen en büyük özdeğerin ortalaması neden bir sütunun en büyük varyansından büyüktür?
:::
