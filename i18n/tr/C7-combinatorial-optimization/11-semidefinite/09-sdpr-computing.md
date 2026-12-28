---
title: Hesaplama ve bilinenler
source: content/C7-combinatorial-optimization/11-semidefinite/09-sdpr-computing.md
source_hash: "dd864697"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

1000 köşeli bir çizgenin matrisinde yarım milyon farklı eleman vardır. @thm:sdpr-low-rank gereğince 44 boyutlu vektörler yeter ve bunlar 44 000 sayıdır. Bu yüzden vektörlerle hesap yaparız.

## Her seferinde bir vektör

$v_i$ dışındaki bütün vektörleri sabit tutun. Değer $v_i$'ye yalnızca $-\frac12 v_i \cdot s_i$ terimiyle bağlıdır; burada $s_i = \sum_j w_{ij} v_j$'dir. Cauchy-Schwarz eşitsizliği gereğince en iyi birim vektör $s_i$'nin karşıt yönünü gösterir: $-v_i \cdot s_i \le \lVert s_i \rVert$'dir ve $v_i = -s_i / \lVert s_i \rVert$ için eşitlik geçerlidir. Bunu köşeler için birbiri ardına yaparız.

::: algorithm alg:sdpr-low-rank (Satır adımları, sertifika ve yuvarlama)
**Girdi.** Ağırlıkları $w \ge 0$ tam sayıları olan bir çizge, bir $r$ boyutu, bir $\tau > 0$ sayısı, düzlemlerin $N$ sayısı ve bir $q \ge 1$ tam sayısı.

**Çıktı.** Bir kesim ve bütün kesimler için üst sınır olan bir kesir.

1. Rastgele $v_1, \dots, v_n \in \mathbb{R}^r$ birim vektörleri seçin.
2. $i = 1, \dots, n$ için $s_i = \sum_j w_{ij} v_j$'yi hesaplayın. $s_i \neq 0$ ise $v_i = - s_i / \lVert s_i \rVert$ koyun. $s_i = 0$ ise $v_i$'yi olduğu gibi bırakın.
3. Bir tur değeri $\tau$'dan az artırana kadar 2 numaralı adımı yineleyin.
4. Her $i$ için $\frac14 (d_i + \lVert s_i \rVert)$'yi hesaplayın ve onu, paydası $q$ olan bir $y_i$ kesrine yukarı yuvarlayın.
5. $4 \operatorname{Diag}(y) - L$ pozitif tanımlı olmadığı sürece bütün $y_i$'lere aynı adımı ekleyin. $\frac1q$ adımıyla başlayın ve adımı her seferinde iki katına çıkarın. Testi kesin kesirlerle yapın.
6. $N$ rastgele düzlemle kesin. En iyi kesimi ve $\sum_i y_i$ sayısını döndürün.
:::

Programda 2 numaralı adım budur. `near[i]` listesinde `i` köşesindeki ayrıtlar vardır.

```go file=examples/C7/maxcut/vectors.go region=row-steps
for i := range v {
    s := make([]float64, r)
    for _, e := range near[i] {
        for k := range s {
            s[k] += float64(e.Cost) * v[e.V][k]
        }
    }
    if length := math.Sqrt(Dot(s, s)); length > 0 {
        v[i] = scale(s, -1/length)
    }
}
```

Burada kesin olan nedir?

- *Kesin:* bir satır adımı değeri hiçbir zaman düşürmez. Ona $\frac12 (\lVert s_i \rVert + v_i \cdot s_i) \ge 0$ ekler. Değer en çok $W$'dir, dolayısıyla en çok $1 + \frac W\tau$ tur vardır.
- *Kesin:* döndürülen sayı her kesim için bir üst sınırdır. $y_i$ sayıları kesin bir testi geçmiştir, dolayısıyla @eq:sdpr-cut-dual için olurludur. Simetrik bir matrisin bütün pivotları ancak ve ancak matris pozitif tanımlıysa pozitiftir (@thm:positive-definite-tests). Döngü sona erer, çünkü büyük $y$ için matris pozitif tanımlıdır.
- *Bir umut:* vektörler neredeyse optimaldir. Bu, burada genel olarak ispatlanmadı. Değer ile sınır birbirine yakınsa bunu bu çalıştırma için sınırın kendisi ispatlar.

Kötü başlangıçlarda bu umut boşa çıkabilir. $C_{12}$ döngüsü için düzleme 12 vektör koyun ve her adımda 150 derece dönün. Bir vektörün iki komşusunun toplamı $-\sqrt3 \, v_i$'dir, dolayısıyla hiçbir satır adımı bir şey değiştirmez. Değer $12 \cdot \frac12 (1 - \cos 150^\circ) = 11.196\ldots$'dır, oysa en iyi değer 12'dir. Düşük ranklı bir çarpanla hesap yapma fikri Burer ve Monteiro'dandır [@burermonteiro2003]. Boumal, Voroninski ve Bandeira, $\frac{r(r+1)}{2} > n$ için, hemen hemen bütün maliyet matrislerinde birinci ve ikinci türev testlerini geçen her noktanın optimal olduğunu ispatlar [@boumal2020]. Programımız bu koşulu sağlayan en küçük $r$'yi alır.

## Sekiz kasaba

Bölüm 1, sekiz kasabanın bir bölmesini sormuştu (@sec:gopt-opening). On iki yolla arama, 57 km'nin 48 km'sini bulmuştu. Burada program, değeri $48.7810\ldots$ olan vektörlerle biter ve kesin test, toplamı $48.79$'un altında olan $y_i$ sayılarını kabul eder. Bir bölmenin kilometre sayısı bir tam sayıdır. Demek ki bu, hiçbir arama yapmadan, hiçbir bölmenin 48'den çoğuna ulaşmadığını ispatlar.

Şimdi kasabaların 28 çiftinin hepsini uzaklıklarıyla birlikte alın; uzaklıkların toplamı 226 km'dir. Satır adımları bir doğru üzerindeki vektörlerle biter: yuvarlama hataları dışında hepsi $e$ ya da $-e$'dir. Gruplar A, B, E, H ile C, D, F, G'dir ve aralarındaki uzaklıkların toplamı 156'dır. En iyi bölme bu mudur? Sınır evet der. 4 numaralı adımdaki sayılar yarımlara yakındır:

| | A | B | C | D | E | F | G | H |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| $d_i$ | 62 | 48 | 48 | 50 | 52 | 70 | 66 | 56 |
| $\lVert s_i \rVert$ | 24 | 22 | 10 | 12 | 18 | 28 | 28 | 30 |
| $y_i$ | $21\frac12$ | $17\frac12$ | $14\frac12$ | $15\frac12$ | $17\frac12$ | $24\frac12$ | $23\frac12$ | $21\frac12$ |

$y_i$'lerin toplamı tam olarak 156'dır. $4 \operatorname{Diag}(y) - L$ matrisinin 0 özdeğeri vardır ve bölmenin işaretleri bunun özvektörüdür. Demek ki matris pozitif tanımlı olamaz. Her $y_i$'ye $10^{-6}$ ekleriz ve o zaman bütün pivotlar pozitif kesirlerdir. Buna göre her bölme en çok $156 + 8 \cdot 10^{-6}$ km'dir. Uzaklıklar tam sayıdır, dolayısıyla en büyük değer 156'dır.

## Bin düzlem

Daha büyük bir deneme için, derecesi 3 olan 100 köşeli rastgele bir çizge aldık. 150 ayrıtı vardır ve $2^{99}$ bölme bir arama için çok fazladır. Vektörlerin değeri 143.694'tür ve sertifika hiçbir kesimin 143'ten çok ayrıtı olmadığını söyler. Açılar, rastgele bir düzlem için 132.4 ayrıtlık bir ortalama öngörür. @fig:sdpr-rounds 1000 düzlemin sonucunu gösterir.

::: figure fig:sdpr-rounds {fig=c7-sdpr-rounds width=0.9}
Derecesi 3 olan 100 köşeli bir çizge için 1000 rastgele düzlemin kesimleri. $c$ sayısındaki çubuk, kaç düzlemin tam olarak $c$ ayrıt kestiğini gösterir. 126.2'deki noktalı çizgi teoremin ortalama için vaadi olan $\alpha_{\mathrm{GW}} \cdot 143.69$'dur. 132.4'teki düz çizgi 1000 kesimin ortalaması, 143.7'deki kesikli çizgi ise sertifikadan gelen sınırdır.
:::

En iyi düzlem 137 ayrıt keser. Demek ki en büyük kesimin 137 ile 143 arasında ayrıtı vardır ve bizim kesimimiz optimumun en az $\%95$'idir. Teorem $\%88$'den azını vaat etmişti.

## Daha iyi bir algoritma olabilir mi?

İki teorem yalnızca bu programı değil, bütün polinom zamanlı algoritmaları sınırlar. Bunları ispatsız ifade ediyoruz.

*Bir sanı altında, hayır.* Khot, Kindler, Mossel ve O'Donnell, tek çözümlü oyunlar sanısını kullanan bir sınır ispatladı. Sanı doğruysa her $\varepsilon > 0$ için, ağırlığı en az $(\alpha_{\mathrm{GW}} + \varepsilon) \operatorname{opt}$ olan bir kesim bulmak NP-zordur [@khotkindlermosselodonnell2007]. Sanı Khot'undur [@khot2002]. İki bilinmeyenli denklemler hakkındaki belirli bir problemin, denklemlerin neredeyse hepsi birlikte sağlanabildiğinde bile NP-zor olduğunu söyler.

*Bir sanı olmadan daha zayıf bir sınır vardır.* Håstad şunu ispatladı: P $\neq$ NP ise her $\varepsilon > 0$ için, ağırlığı en az $(\frac{16}{17} + \varepsilon) \operatorname{opt}$ olan bir kesimi her zaman bulan hiçbir polinom zamanlı algoritma yoktur [@hastad2001]. $\frac{16}{17} = 0.941\ldots$ sayısı, onun üç bilinmeyenli denklemler üzerine teoremi ile böyle bir denklemi bir kesime çeviren küçük bir çizgeden birlikte gelir. Bu çizge Trevisan, Sorkin, Sudan ve Williamson'dandır [@trevisanetal2000].

Hakemli literatür $0.8785\ldots$ ile $\frac{16}{17}$ arasını açık bırakır. Notlar, daha fazlasını iddia eden 2026 tarihli metinleri anar. En çok iki literalli tümceler için bu bölümün oranı en iyisi değildir: $0.940$ bilinmektedir [@lewinlivnatzwick2002].

::: check chk:sdpr-computing
1. Ağırlıkları 1 olan bir çizge için bir çalıştırma, değeri 31.2 olan vektörlerle ve 34.9'luk bir sertifikayla bitiyor. En büyük kesim ve vektörler hakkında ne bilirsiniz?
2. $v_1 = (1, 0)$, $v_2 = (0, 1)$, $v_3 = (0, 1)$ ile üçgen için düzlemde bir tur satır adımı yapın. Değer birinci adımda nasıl değişir?
3. Bir arkadaşınız bütün çizgeler için oranı 0.95 olan polinom zamanlı bir algoritma buluyor. Bundan ne çıkar?
:::
