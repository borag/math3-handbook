---
title: "Kolmogorov genişleme teoremi"
source: content/P4-stochastic-processes/01-kolmogorov-extension/index.md
source_hash: "7cc86b1b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hilesiz bir madenî parayı tekrar tekrar atın ve tura için $1$ yazın. Go fonksiyonu `Tosses`, $1$ tohumuyla, ilk yirmi atış olarak $11111010110111110010$ verir. Sonra bağımsız standart normal adımlar toplayın. `GaussianWalk` fonksiyonu, $1$ tohumuyla, bir Gauss rastgele yürüyüşünün $S_n$ kısmi toplamlarını verir.

| $n$ | tura$/n$ | $S_n$ | $S_n / \sqrt{n}$ |
| --- | --- | --- | --- |
| $10$ | $0.8000$ | $0.8219$ | $0.2599$ |
| $100$ | $0.6100$ | $3.8759$ | $0.3876$ |
| $10^4$ | $0.5000$ | $51.0209$ | $0.5102$ |
| $10^6$ | $0.5010$ | $-116.0984$ | $-0.1161$ |

Turaların oranı, güçlü yasanın söylediği gibi, $\frac12$ yakınında oturur. $S_n / \sqrt{n}$ oranının dağılımı her $n$ için $\mathcal{N}(0, 1)$'dir ve bu oran, yinelenmiş logaritma yasası gereğince oturmaz (@prop:slaw-lil). @fig:kext-opening içindeki resim, atışları ve beş yürüyüşü aynı zaman ekseninde gösterir.

::: figure fig:kext-opening {fig=p4-kext-opening width=1.0 panels=2}
$1$'den $50$'ye kadar olan zamanlarda simüle edilmiş atışlar ve yürüyüşler, numpy tohumu $1$ ile. (a) $0$ ve $1$ yüksekliklerinde noktalar olarak atışlar ve turaların birikimli oranı. (b) Gauss rastgele yürüyüşünün beş yolu ve $\pm 2 \sqrt{n}$ eğrileri.
:::

Bir program sonlu sayıda atış yapar, ama güçlü yasa sonsuz dizinin tamamı hakkında bir ifadedir. Bu yüzden bütün atışları birden taşıyan tek bir olasılık uzayına ihtiyacımız var. Brown hareketi için $t \in [0, \infty)$ değişkeninin rastgele bir fonksiyonuna ihtiyacımız var ve başlangıçta onun yalnızca sonlu sayıda andaki dağılımlarını biliyoruz. Böyle dağılımlar ne zaman ortak bir rastgele yoldan gelir ve onun ne kadarını belirler? Bu bölüm iki soruyu da yanıtlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir stokastik süreci sonlu boyutlu dağılımlarıyla betimlemek ve bunların, sürecin çarpım σ-cebiri üzerindeki dağılımını belirlediğini göstermek;
- bir dağılım ailesinin tutarlı olup olmadığını test etmek ve çarpımların, Gauss ailelerinin ve Markov ailelerinin tutarlı olduğunu görmek;
- Kolmogorov genişleme teoremini bir Polonya durum uzayı ve herhangi bir indis kümesi için, Ulam lemması ve kompakt kümelerle ispatlamak;
- tutarlı bir ailenin kanonik sürecini kurmak ve onu bir sürecin standart modeli olarak kullanmak;
- çarpım σ-cebirindeki her olayın sayılabilir sayıda koordinata bağlı olduğunu, dolayısıyla yolların sürekliliğinin bir olay olmadığını göstermek;
- Ionescu-Tulcea teoremini Polonya uzaylarındaki çekirdekler için ispatlamak ve değiştirilebilir dizileri karışımlar olarak betimlemek.

## Ön koşullar

G1'den Polonya uzayları (Bölüm 11) gerekir. N3'ten kompakt metrik uzaylar ve tümüyle sınırlılık (Bölüm 4) gerekir. N6'dan π-λ teoremi (Bölüm 2), bir ön ölçünün genişletilmesi (Bölüm 3) ve çarpım σ-cebiri (Bölüm 7) gerekir. P3'ten dağılımlar ve π-sistemleri (Bölüm 1), Kolmogorov'un $\mathbb{R}^{\mathbb{N}}$ üzerindeki teoremi ve 0-1 yasaları (Bölüm 3), Gauss vektörleri (Bölüm 7) ve olasılık çekirdekleri (Bölüm 9) gerekir. Pólya torbası (Bölüm 11), kanonik zincir (Bölüm 12) ve Brown hareketi (Bölüm 13) de gerekir.
