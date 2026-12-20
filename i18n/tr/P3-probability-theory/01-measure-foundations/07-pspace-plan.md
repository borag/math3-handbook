---
title: Ne değişir, ne değişmez
source: content/P3-probability-theory/01-measure-foundations/07-pspace-plan.md
source_hash: "0ebddb68"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$X_1, X_2, \ldots$ bağımsız olsun ve her birinin yoğunluğu $[1, \infty)$ üzerinde $2 x^{-3}$ olsun. O zaman $\mathbb{E}[X_1] = \int_1^\infty 2 x^{-2} \, dx = 2$ olur, ama $\mathbb{E}[X_1^2] = \int_1^\infty 2 x^{-1} \, dx = \infty$ olur. Ardışık ortalamalar $(X_1 + \cdots + X_n)/n$, $2$'ye yakınsar mı? P1'deki güçlü yasa (@thm:strong-law-fourth-moment) sonlu bir dördüncü moment ister, P1'deki zayıf yasa ise sonlu bir varyans ister. Bu yüzden her $X_k$'nin ortalaması sonlu olduğu hâlde P1 bir cevap vermez. Bölüm 4, cevabın evet olduğunu, olasılık $1$ ile ispatlar. İspatı bu bölümün araçlarını gerektirir: tek bir olasılık uzayında bağımsız değişkenlerden oluşan sonsuz bir dizi ve bütün dizinin belirlediği olaylar.

Cildin düzeni budur. P1, birçok limit teoremini ek koşullar altında ispatladı, örneğin sonlu bir dördüncü moment ya da bir moment üreten fonksiyon varsayarak. Ya da bu teoremleri ispatsız verip ispatlarını sonraya bıraktı. P3 ek koşulları kaldırır ve eksik ispatları verir. P1'deki hesaplar aynı kalır. Bir ortalama bir toplam ya da bir integraldir, bağımsız değişkenlerin toplamının varyansı varyansların toplamıdır ve bir dağılım, dağılım fonksiyonuyla belirlenir. Değişen, bunların altındaki zemindir. Olaylar bir σ-cebirin kümeleridir, beklenen değerler N6'daki integrallerdir ve rastgele değişkenlerin limitleri de rastgele değişkenlerdir.

## Yol

@fig:pspace-road içindeki resim ve tablo, P1'deki önermeleri, bunları genel hâlde ispatlayan P3 bölümlerine bağlar.

::: figure fig:pspace-road {fig=p3-pspace-road width=1.0}
Cildin yolu. Her satır, P1'deki bir önermeyi, özel bir durumda ya da ispatsız hâliyle, onu genel hâlde ispatlayan P3 bölümüne bağlar.
:::

| P1'deki önerme | P1'in varsaydığı | P3'te genel hâlde ispatlandığı yer |
| --- | --- | --- |
| Bir σ-cebir üzerinde olasılık (@def:probability-space) | tablolarla ve yoğunluklarla verilen dağılımlar | Bölüm 1: rastgele elemanlar, σ(X), $\mathbb{R}$ üzerindeki bütün dağılımlar |
| Borel ve Cantelli'nin ikinci lemması (@thm:borel-cantelli-second) | bağımsız olaylar | Bölüm 3: Kolmogorov 0-1 yasası, Hewitt-Savage yasası |
| Güçlü yasa (@thm:strong-law-fourth-moment) | sonlu bir dördüncü moment | Bölüm 4: sonlu bir ortalama yeter |
| Süreklilik teoremi (@thm:mgf-continuity) | moment üreten fonksiyonlar, ispatsız | Bölüm 5: sıkılık, Helly seçim teoremi |
| Moment üreten fonksiyonun tekliği (@thm:mgf-uniqueness) | ispatsız verildi | Bölüm 6: karakteristik fonksiyonlar ve ters çevirme |
| Merkezî limit teoremi (@thm:clt) ve Berry-Esseen sınırı (@prop:berry-esseen) | aynı dağılımlar, sınır ispatsız | Bölüm 7: Lindeberg koşulu, hızın ispatı |
| Chernoff sınırı (@thm:chernoff-bound) | yalnızca bir üst sınır | Bölüm 8: Cramér teoremi, tam üstel hız |
| Koşullu beklenen değer (@thm:conditional-expectation-exists) | bir değişkene göre, N6 yoluyla | Bölüm 9: bir σ-cebire göre, düzenli koşullu dağılımlar |
| Wald özdeşliği (@thm:wald-identity) | toplananlardan bağımsız bir sayaç $N$ | Bölüm 10 ve 11: isteğe bağlı durdurma, martingal yakınsaklığı |
| Zincirlerin yakınsaması (@thm:markov-convergence) | kesikli zaman | Bölüm 12: çekirdekler, Poisson süreci, sürekli zamanlı zincirler |
| Brown hareketinin simülasyonu (P1, Bölüm 13) | küçük adımlı rastgele yürüyüşler | Bölüm 13: Lévy kuruluşu ve ilk özellikler |

Bölüm 1 ile 4 zemini kurar ve güçlü yasayı ispatlar. Bölüm 5 ile 8 dağılımdaki limitleri inceler: zayıf yakınsaklık, karakteristik fonksiyonlar, merkezî limit teoremi ve büyük sapmalar. Bölüm 9 ile 11 koşullamayı ve martingalleri inceler. Bölüm 12 ve 13, sürekli zamanlı süreçlere ilk bir bakış atar.

## Bu bölümün kazandırdıkları

Bu bölüm, P1'deki dört olguyu cildin geri kalanının ayrıca söz etmeden kullandığı araçlara dönüştürdü.

1. Rastgele bir deneyin modeli bir olasılık uzayıdır ve aynı deneyi birçok uzay modelleyebilir (@prop:pspace-three-models). Sorular dağılımlarla ilgilidir ve $\mathbb{R}$ üzerindeki bir dağılım yarı doğrular üzerinde belirlenir (@thm:pspace-law-unique).
2. Herhangi bir ölçülebilir uzayın rastgele elemanının bir dağılımı vardır, bu da onun görüntü ölçüsüdür (@def:pspace-law). Rastgele vektörler, diziler ve fonksiyonlar birer rastgele elemandır.
3. $\sigma(X)$ σ-cebiri, $X$'in belirlediği olayları tutar ve $\sigma(X)$-ölçülebilir bir değişken, $X$'in bir fonksiyonudur (@thm:pspace-doob-dynkin).
4. $\mathbb{R}$ üzerindeki her dağılım; kesikli, mutlak sürekli ve tekil sürekli kısımların toplamıdır (@thm:pspace-lebesgue-decomposition-law). Her dağılım ve bağımsız dağılımlardan oluşan her dizi, tek bir düzgün değişkenden elde edilebilir (@prop:pspace-quantile-sample).

::: pitfall pit:pspace-which-space (Uzaya bağlı kalmayın)
Uzayın seçimine bağlı olan bir önerme genellikle bir olasılık önermesi değildir. “$X$ değişkeni $[0, 1)$ üzerinde özdeşlik fonksiyonudur” uzaya bağlıdır. “$X$ değişkeni $[0, 1)$ üzerinde düzgündür” uzaya bağlı değildir. Farklı uzaylarda aynı dağılıma sahip iki değişkenin beklenen değerleri, kantilleri ve kuyruk olasılıkları aynıdır. Bir ispat, @prop:pspace-quantile-sample ispatında olduğu gibi uygun bir uzay kuruyorsa, sonuç dağılımlar cinsinden yazılmalıdır.
:::

::: check chk:pspace-plan
1. Açılıştaki örneğin değişkenleri için P1'in zayıf yasası uygulanabilir mi? Neden uygulanabilir ya da neden uygulanamaz?
2. Farklı dağılımlara sahip bağımsız değişkenlerin toplamı için merkezî limit teoremini P3'ün hangi bölümü ispatlar?
3. $X$, $[0, 1)$ üzerinde özdeşlik fonksiyonu olsun ve aynı uzayda $Y(\omega) = 1 - \omega$ olsun. $X$ ve $Y$ eşit mi? Dağılımca eşitler mi?
:::
