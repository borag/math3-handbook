---
title: Markov zincirleri
source: content/P1-probability/12-markov/index.md
source_hash: "20f71d70"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir masa oyununda bir pul, zarın atılmasıyla ilerler. Bir sonraki kare, şu anki kareye ve zarın sonucuna bağlıdır, ama pulun oraya hangi yoldan geldiğine bağlı değildir. Basit bir modelde hava durumu, bir kuyruğun uzunluğu, web okurunun açacağı bir sonraki sayfa ve bir gazdaki bir parçacığın konumu da bu özelliğe sahiptir. Markov zinciri, geleceğin geçmişe yalnızca şimdiki durum aracılığıyla bağlı olduğu rastgele bir dizidir. @fig:weather-chain içindeki resim, üç durumlu bir hava zincirini ve onun 60 gününü gösteriyor.

::: figure fig:weather-chain {fig=p1-weather-chain width=1}
(a) @ex:markov-weather örneğindeki hava zinciri. (b) Güneşli bir günden başlayan bir yolun $0, 1, \dots, 60$ günlerinden oluşan 61 günü. Yolda 28 güneşli, 21 bulutlu ve 12 yağmurlu gün var. @sec:markov-ergodic kısmı, uzun vadede günlerin oranlarının $\frac{21}{46}$, $\frac{13}{46}$ ve $\frac{12}{46}$ olduğunu gösterir. Bu oranlar 61 günde 27.8, 17.2 ve 15.9 gün eder.
:::

Bölüm 10 ve Bölüm 11 bağımsız değişkenlerin toplamlarını inceledi. Markov zinciri, bağımsızlıktan uzaklaşmanın en basit adımıdır. Adımları bağımlıdır, ama bu bağımlılığın belleği kısadır ve bu yüzden büyük sayılar yasaları yeni bir biçimde hâlâ geçerlidir. Zincir, tam sayılar gibi sayılabilir bir küme üzerinde de işleyebilir. O zaman yeni sorular ortaya çıkar: rastgele bir yürüyüş başladığı yere geri döner mi?

Bu bölüm, bir zincir hakkında dört soruyu yanıtlar. $n$ adım sonra nerededir? Hangi durumlara ulaşır ve belirli bir hedefe ulaşma olasılığı nedir? Başladığı yere geri döner mi ve bu ne kadar sürer? Uzun bir süre sonra nerededir? Son sorunun, indirgenemez ve aperiyodik sonlu bir zincir için tam bir yanıtı vardır. $X_n$'nin dağılımı, tek olan bir durağan dağılıma geometrik bir hızla yakınsar ve her durumda geçirilen sürenin oranı, o durumun durağan olasılığına yakınsar. Yakınsamanın ispatı, Wolfgang Doeblin'in 1938 tarihli bir fikri olan bağlaşım ile yapılır [@doeblin1938]. Bölüm, web üzerindeki rastgele bir yürüyüşün durağan dağılımı olan PageRank ile sona erer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir Markov zincirini tanımak, geçiş matrisini yazmak, geçiş çizgesini çizmek ve zinciri Go ile simüle etmek;
- $n$ adım sonraki dağılımı Chapman-Kolmogorov denklemleriyle, toplamlarla ya da matris kuvvetleriyle hesaplamak;
- haberleşen sınıfları, kapalı sınıfları ve her durumun periyodunu bulmak;
- ulaşma olasılıklarını ve ortalama ulaşma sürelerini birinci adım analiziyle hesaplamak ve kumarbazın iflasını çözmek;
- bir durumun kalıcı mı geçici mi olduğuna karar vermek ve bir, iki ve üç boyutlu rastgele yürüyüşler için Pólya teoremini ispatlamak;
- sonlu ve indirgenemez bir zincirin tek bir durağan dağılıma sahip olduğunu ispatlamak ve bu dağılımı denge denklemlerinden, ayrıntılı dengeden ya da kuvvet yinelemesiyle bulmak;
- yakınsama teoremini bağlaşım ile ispatlamak, uzaklığı toplam varyasyonla ölçmek ve zincirin uzun koşularını okumak için ergodik teoremi kullanmak.

## Ön koşullar

Bölüm 1'den olasılığın sürekliliğine ihtiyacınız var (@thm:continuity-of-probability). Bölüm 2'den koşullu olasılığa ve toplam olasılık kuralına ihtiyacınız var (@def:conditional-probability, @thm:total-probability). Bölüm 3'ten kantil dönüşümüne ihtiyacınız var (@thm:quantile-transform). Bölüm 4'ten beklenen değere, onun doğrusallığına ve ortalama için kuyruk formülüne ihtiyacınız var (@def:expectation-general, @thm:linearity-expectation, @prop:tail-formula). Bölüm 5'ten geometrik ve binom dağılımlarına ihtiyacınız var (@def:geometric, @def:binomial). @sec:markov-ergodic kısmı, Bölüm 10'daki güçlü büyük sayılar yasasını kullanır (@thm:strong-law).

D1'den yürüyüşlere ve bağlantılı çizgelere (@def:walk, @def:connected), derecelere ve el sıkışma lemmasına (@def:degree, @thm:handshake), iki parçalı çizgelere (@def:bipartite-graph) ve sabit katsayılı doğrusal indirgeme bağıntılarına (@def:linear-recurrence) ihtiyacınız var. F1'den denklik bağıntılarına (@def:equivalence-relation) ve Bézout teoremine (@thm:bezout) ihtiyacınız var. N1'den geometrik seriye (@prop:ser-geometric) ve Stirling formülüne (@thm:stirling) ihtiyacınız var. A1'deki matrisler bir bağlantı kısmında işe yarar, ama bölüm onlara ihtiyaç duymaz.
