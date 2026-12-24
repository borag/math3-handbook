---
title: Bir örnek ve sınırları
source: content/A1-linear-algebra/14-data-pca/06-iris.md
source_hash: "12b88444"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ronald Fisher, Anderson'ın ölçümlerini 1936 tarihli bir makalede tablo olarak yayımladı [@fisher1936] ve bu tablo o zamandan beri istatistik yöntemleri için bir test örneği olmuştur. Tabloda *Iris setosa*, *Iris versicolor* ve *Iris virginica* türlerinin her birinden 50 çiçek, cm cinsinden dört uzunlukla birlikte yer alır. `examples/A1/pca/testdata/iris.csv` dosyası 150 satırı içerir. Verinin internetteki kopyaları Fisher'ın tablosundan birkaç değerde ayrılır. Bizim dosyamız tabloyu izler [@bezdek1999].

| özellik | ortalama | standart sapma |
| --- | --- | --- |
| çanak yaprak uzunluğu | 5.843 | 0.828 |
| çanak yaprak genişliği | 3.057 | 0.436 |
| taç yaprak uzunluğu | 3.758 | 1.765 |
| taç yaprak genişliği | 1.199 | 0.762 |

## Dört bileşen

Test dosyasının örnek fonksiyonu olan bu Go programı dosyayı okur ve temel doğrultuları, varyansları ve paylarıyla birlikte yazdırır:

```go file=examples/A1/pca/pca_test.go region=iris
f, err := os.Open("testdata/iris.csv")
if err != nil {
    panic(err)
}
defer f.Close()
_, x, _, err := ReadCSV(f)
if err != nil {
    panic(err)
}
r := PCA(x)
total := 0.0
for _, v := range r.Variances {
    total += v
}
for k, v := range r.Variances {
    fmt.Printf("w%d = (%6.3f %6.3f %6.3f %6.3f)  variance %.4f  share %4.1f%%\n", k+1,
        r.Directions[0][k], r.Directions[1][k], r.Directions[2][k], r.Directions[3][k],
        v, 100*v/total)
}
```

Programı `examples/A1/pca` klasöründe `go test -run Example -v` ile çalıştırın. Şunu yazdırır:

```text
w1 = ( 0.361 -0.085  0.857  0.358)  variance 4.2282  share 92.5%
w2 = ( 0.657  0.730 -0.173 -0.075)  variance 0.2427  share  5.3%
w3 = (-0.582  0.598  0.076  0.546)  variance 0.0782  share  1.7%
w4 = ( 0.315 -0.320 -0.480  0.754)  variance 0.0238  share  0.5%
```

Varyansların toplamı $4.573$'tür; bu, @eq:pca-iris-covariance içindeki $S$ matrisinin izidir. İlk doğrultu toplam varyansın $\%92.5$'ini, ilk ikisi $\%97.8$'ini açıklar. Belirli bir düzey kuralına göre $\%90$ için bir doğrultu, $\%95$ için iki doğrultu yeter. @fig:scree-plot içindeki resmin sol paneli payları çizer. Böyle bir çizime [yamaç birikinti grafiği]{.idx} denir. İngilizce adı “scree plot”tur; “scree”, bir uçurumun eteğindeki gevşek taşlardır: ilk pay uçurum, ondan sonraki küçük paylar taşlardır.

::: figure fig:scree-plot {fig=a1-scree-plot width=0.95}
İris verisinin dört temel doğrultusunun toplam varyanstaki payları çubuklarla, birikimli toplam ise bir çizgiyle gösterilmiştir. (a) cm cinsinden ham veri: $\%92.5$, $\%5.3$, $\%1.7$, $\%0.5$. (b) Standartlaştırılmış veri: $\%73.0$, $\%22.9$, $\%3.7$, $\%0.5$.
:::

İlk doğrultu $\mathbf{w}_1 = (0.361, -0.085, 0.857, 0.358)$ çanak yaprak genişliği dışındaki üç özelliğe pozitif ağırlık verir ve en büyük ağırlığı taç yaprak uzunluğuna verir. Onun skoru, taç yaprağın öne çıktığı bir tür çiçek büyüklüğüdür. İkinci doğrultu en çok ağırlığı iki çanak yaprak ölçüsüne verir. @fig:iris-pca her çiçeğin ilk iki skorunu, $z_{i1}$'e karşı $z_{i2}$ olarak çizer. Bu, @thm:best-subspace içindeki en iyi düzlemin karşıdan görünüşüdür ve varyansın $\%97.8$'ini korur.

::: figure fig:iris-pca {fig=a1-iris-pca width=0.85}
150 çiçek, ilk iki temel doğrultunun düzleminde: ilk skor yatay, ikinci skor dikey. Şekiller türleri gösterir: *setosa* (dolu daireler), *versicolor* (boş daireler) ve *virginica* (çarpılar). PCA türleri kullanmadı; ilk skor tek başına *setosa*'yı ayırır.
:::

PCA türleri hiç görmedi ama grafik onları kısmen ayırır. *Setosa*'nın ilk skorları $-3.22$ ile $-2.20$ arasındadır, öbür iki türünkiler $-0.91$'in üstündedir. *Versicolor*'un ilk skorları $-0.91$ ile $1.56$ arasında, *virginica*'nınkiler $0.52$ ile $3.80$ arasındadır. Bu yüzden bu iki tür örtüşür. PCA en büyük varyans doğrultularını bulur ve bunlar grupları en iyi ayıran doğrultular olmak zorunda değildir. Fisher aynı makalede tür etiketlerini kullandı ve dört özelliğin iki türü en iyi ayıran bileşimini, yani birinci doğrusal ayırıcıyı buldu.

## Ölçek

İris verisinin dört özelliğinin hepsi cm cinsinden uzunluktur, bu yüzden ham veri adil bir seçimdir. Ama taç yaprak uzunluğunun ilk doğrultuda baskın olmasının bir nedeni de varyansının, $3.116$'nın, en büyük olmasıdır. Çanak yaprak genişliğinin mm ile kaydedildiğini düşünün. Varyansı $0.190$'dan $19.0$'a çıkar ve ilk doğrultu $(-0.037, 0.976, -0.202, -0.076)$ olur: neredeyse yalnızca çanak yaprak genişliği; bu doğrultu varyansın $\%84.6$'sını taşır. Çiçekler değişmedi, yalnızca bir birim değişti.

Standartlaştırılmış veri birimleri ortadan kaldırır. Bu verinin kovaryans matrisi, korelasyonların matrisidir:
$$ R = \begin{bmatrix} 1 & -0.118 & 0.872 & 0.818 \\ -0.118 & 1 & -0.428 & -0.366 \\ 0.872 & -0.428 & 1 & 0.963 \\ 0.818 & -0.366 & 0.963 & 1 \end{bmatrix} , $$
özdeğerleri $2.918$, $0.914$, $0.147$ ve $0.021$'dir. Toplamları $4 = \operatorname{tr} R$ eder. İlk doğrultu $(0.521, -0.269, 0.580, 0.565)$ olup çanak yaprak genişliği dışındaki üç özelliğe hemen hemen eşit ağırlık verir ve $\%73.0$'ı açıklar. İkincisi $(0.377, 0.923, 0.024, 0.067)$ olup neredeyse yalnızca çanak yaprak genişliğidir ve $\%22.9$'u açıklar. @fig:scree-plot içindeki resmin sağ paneli payları gösterir. Ham PCA ile standartlaştırılmış PCA farklı soruları yanıtlar ve genel olarak hiçbiri tek doğru seçim değildir. @exr:pca-standardized iki özellik için ikisini karşılaştırır.

## PCA'nın göremedikleri

PCA bir bulutu ortalaması ve kovaryans matrisi ile, yani bir elipsoitle betimler. Bir elipsoidin kötü betimlediği bulutlar yanıltıcı sonuçlar verir. @fig:pca-fails üç türünü gösterir.

::: figure fig:pca-fails {fig=a1-pca-fails width=0.98}
PCA'nın yanılttığı üç bulut. Oklar ortalamadan çıkan $2\sqrt{\lambda_1}\,\mathbf{w}_1$ ve $2\sqrt{\lambda_2}\,\mathbf{w}_2$'dir. (a) Bir çember üzerinde on iki nokta: $S = \tfrac{6}{11}I$ ve her doğrultunun varyansı aynıdır. (b) Bir çemberin dörtte üçü üzerinde on dokuz nokta: en iyi doğru, bir sayının (eğri boyunca yerin) betimlediği eğriyi kaçırır. (c) Beş nokta ve $(10, 0)$'daki uzak bir nokta: ilk doğrultu $45°$'den $-31.5°$'ye döner.
:::

- *Tercih edilen doğrultu yok.* Bir çember üzerinde düzgün dağılmış noktalar için $S$, $I$'nın bir katıdır. Her birim vektör bir özvektördür, bu yüzden temel doğrultular tanımlı değildir ve bir program, yuvarlama hatalarının seçtiği bir dik vektör ikilisi döndürür. Verideki küçük bir değişiklik bunları herhangi bir açıyla döndürebilir.
- *Eğri yapı.* (b) panelindeki noktalar bir eğriye yakın durur, bu yüzden her biri tek bir sayıyla betimlenir. Ama hiçbir doğru eğriye yakın değildir: ilk doğrultu varyansın yalnızca $\%64$'ünü korur ve ikincisi de gerekir. PCA yalnızca düz yapıyı bulur.
- *Aykırı değerler.* Varyans bir kareler toplamıdır, bu yüzden uzak bir noktanın ağırlığı büyüktür. (c) panelinde altıncı nokta, beş noktanın ilk doğrultusunu $76.5°$ döndürür. Diğerlerinden uzak bir noktaya PCA'dan önce bakmak gerekir: verideki bir hata olabilir.

::: check chk:pca-iris
1. İris verisinin son iki doğrultusu birlikte varyansın yüzde kaçını açıklar?
2. Standartlaştırılmış iris verisinin özdeğerleri neden toplamda 4 eder?
3. @fig:pca-fails içindeki (a) panelinde on iki nokta $k = 0, \dots, 11$ için $(\cos 30k°, \sin 30k°)$'dir. $S = \tfrac{6}{11}I$ olduğunu kontrol edin.
:::
