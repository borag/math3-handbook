---
title: Simetrileştirme
source: content/P8-high-dimensional-probability/09-vc-dimension/02-vcu-symmetrization.md
source_hash: "4fef975a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$P_N f - Pf$ hatası bilinmeyen $P$ dağılımını içerir. İlk adım $P$'nin yerine ikinci bir örneklem, iki örneklemin karşılaştırmasının yerine de rastgele işaretler koyar.

$\varepsilon_1, \ldots, \varepsilon_N$ bağımsız ve örneklemden bağımsız rastgele işaretler olsun. Hatayı $\sum_i \varepsilon_i f(X_i)$ işaretli toplamlarıyla sınırlayan bir eşitsizliğe **simetrileştirme eşitsizliği** (symmetrization inequality) denir.

::: definition def:vcu-rademacher (Rademacher karmaşıklığı) {lean="none: Mathlib has no Rademacher complexity"}
Boş olmayan sınırlı bir $T \subset \mathbb{R}^N$ kümesi için şöyle tanımlayalım:
$$ r(T) = \mathbb{E} \sup_{t \in T} \frac1N \sum_{i=1}^N \varepsilon_i t_i . $$ {#eq:vcu-average}
$\mathcal{F}$ sınıfının, $P$ dağılımlı $N$ noktalık örneklemler için **Rademacher karmaşıklığı** (Rademacher complexity) $R_N(\mathcal{F}) = \mathbb{E} \, r(\mathcal{F}(X))$ sayısıdır. Burada $\mathcal{F}(X)$, $(f(X_1), \ldots, f(X_N))$ vektörlerinin $f \in \mathcal{F}$ için oluşturduğu rastgele kümedir.
:::

Demek ki $R_N(\mathcal{F})$, $\sup_f \frac1N \sum_i \varepsilon_i f(X_i)$ ifadesinin ortalamasıdır. Bir $f \in \mathcal{F}$ işaretlerin örüntüsünü izleyebildiğinde büyüktür. Hiçbir zaman negatif değildir, çünkü sabit tutulan bir $f$ için ortalama $0$ olur.

::: theorem thm:vcu-symmetrization (Simetrileştirme) {lean="none: Mathlib has no symmetrization inequality for a class of functions"}
$\mathcal{F}$, supremumlar için verilen kurala uyan bir sınıf olsun. O zaman şunlar geçerlidir:
$$ \mathbb{E} \sup_{f \in \mathcal{F}} (P_N f - Pf) \le 2 R_N(\mathcal{F}) , \qquad \mathbb{E} \sup_{f \in \mathcal{F}} \lvert P_N f - Pf \rvert \le 2 \, \mathbb{E} \sup_{f \in \mathcal{F}} \Big\lvert \frac1N \sum_{i=1}^N \varepsilon_i f(X_i) \Big\rvert . $$ {#eq:vcu-symmetrization}
Öteki yönde, merkezlenmiş fonksiyonlar için şu geçerlidir:
$$ \frac12 \, \mathbb{E} \sup_{f \in \mathcal{F}} \Big\lvert \frac1N \sum_{i=1}^N \varepsilon_i \big( f(X_i) - Pf \big) \Big\rvert \le \mathbb{E} \sup_{f \in \mathcal{F}} \lvert P_N f - Pf \rvert . $$ {#eq:vcu-desymmetrization}
:::

İki örneklemin dağılımı aynı olduğunda, bir çiftin hangi noktasının birinci örneklemden geldiğini kimse söyleyemez. İspat bu noktaları değiş tokuş eder (@fig:vcu-symmetrization).

::: figure fig:vcu-symmetrization {fig=p8-vcu-symmetrization width=0.9 panels=2}
Sekiz $(X_i, X_i')$ çifti. (a) Birinci örneklem (dolu noktalar) üst satırda, ikincisi (içi boş noktalar) alt satırdadır. (b) İşareti $\varepsilon_i = -1$ olan çiftlerde yapılan değiş tokuştan sonra aynı noktalar. İşaretler çiftlerin altındadır ve değiş tokuş edilen bir çiftin noktalarını renkli bir çizgi birleştirir. İki resmin dağılımı aynıdır.
:::

::: proof
*Üst sınırlar.* $X_1', \ldots, X_N'$, $P$ dağılımlı, $X_i$'lerden ve $\varepsilon_i$'lerden bağımsız ikinci bir örneklem, $P_N'$ de onun ampirik ölçüsü olsun. $\mathbb{E}'$ yalnızca ikinci örneklem üzerinden alınan ortalama olsun. O zaman $Pf = \mathbb{E}' P_N' f$ olur, dolayısıyla $P_N f - Pf = \mathbb{E}'(P_N f - P_N' f) \le \mathbb{E}' \sup_g (P_N g - P_N' g)$. $f$ üzerinden supremum ve birinci örneklem üzerinden ortalama şunu verir:
$$ \mathbb{E} \sup_f (P_N f - Pf) \le \mathbb{E} \sup_f \frac1N \sum_{i=1}^N \big( f(X_i) - f(X_i') \big) . $$
$X_i$ ile $X_i'$ noktalarının değiş tokuşu $2N$ noktanın ortak dağılımını değiştirmez, $i$ teriminin ise işaretini değiştirir. Bu yüzden işaretlerin sabit tutulan her seçimi için sağ taraf, $\sup_f \frac1N \sum_i \varepsilon_i ( f(X_i) - f(X_i') )$ ifadesinin ortalamasına eşittir. Şimdi işaretler üzerinden ortalama alalım. Bir toplamın supremumu en çok supremumların toplamı kadardır, bu yüzden en çok şunu elde ederiz:
$$ \mathbb{E} \sup_f \frac1N \sum_{i=1}^N \varepsilon_i f(X_i) + \mathbb{E} \sup_f \frac1N \sum_{i=1}^N (-\varepsilon_i) f(X_i') = 2 R_N(\mathcal{F}) , $$
çünkü $-\varepsilon_i$ de rastgele bir işarettir. Aynı adımlar mutlak değerlerle ikinci sınırı ispatlar.

*Alt sınır.* $g = f - Pf$ koyalım, böylece $\mathbb{E} \, g(X_i) = 0$ olur. İndislerin bir $I$ kümesini sabit tutalım. $\sum_{i \le N} g(X_i)$ toplamının, $i \notin I$ olan $X_i$ noktaları üzerinden ortalaması $\sum_{i \in I} g(X_i)$ toplamıdır. Birinci kısımdaki gibi, $\mathbb{E} \sup_f \lvert \sum_{i \in I} g(X_i) \rvert \le \mathbb{E} \sup_f \lvert \sum_{i \le N} g(X_i) \rvert$ olur. Sabit tutulan işaretler için bunu $I = \{i : \varepsilon_i = 1\}$ kümesine ve tümleyenine uygulayalım, iki sınırı toplayalım ve $N$'ye bölelim. Sonra işaretler üzerinden ortalama alalım.
:::

Alt sınır için merkezlenmiş fonksiyonlar gerekir. Yalnızca $f = 1$ fonksiyonundan oluşan sınıf için $P_N f - Pf$ hatası $0$'dır, ama $\mathbb{E} \lvert \frac1N \sum_i \varepsilon_i \rvert > 0$ olur.

::: example ex:vcu-walk (Yarı doğrular)
$P$, $\mathbb{R}$ üzerinde yoğunluğu olan bir dağılım olsun ve $\mathcal{F}$, $(-\infty, t]$ yarı doğrularının göstergelerinden oluşsun. $1$ olasılıkla noktalar birbirinden farklıdır. Artan sırada işaretleri, adil bir $W_0 = 0, W_1, \ldots, W_N$ rastgele yürüyüşünün adımlarıdır ve $k$ nokta içeren bir yarı doğru $W_k$ toplamını verir. Dolayısıyla şu geçerlidir:
$$ R_N(\mathcal{F}) = \frac1N \, \mathbb{E} \max_{0 \le k \le N} W_k . $$
$N = 100$ için bu değer $0.0750$'dir ve @eq:vcu-symmetrization eşitsizliği $\mathbb{E} \sup_t ( F_N(t) - F(t) ) \le 0.150$ verir. Doob'un $L^2$ eşitsizliği (@thm:mart-doob-lp) gereğince her $N$ için $\mathbb{E} \max_k W_k \le 2 \sqrt N$ olur; bu, $W_k$ yerine $\lvert W_k \rvert$ konduğunda da geçerlidir. Bu yüzden $D_N$'nin ortalaması en çok $4/\sqrt N$ olur ve bu, @fig:vcu-opening ile uyumludur.
:::

En büyük hatanın ortalaması neredeyse her örneklemi betimler, çünkü bir nokta hatayı en çok $\frac1N$ kadar değiştirir.

::: proposition prop:vcu-tail (Hata ortalamasına yakındır) {lean="none: Mathlib has an inequality of Azuma and Hoeffding, but no bounded differences inequality"}
$\mathcal{F}$ supremumlar için verilen kurala uysun ve $f \in \mathcal{F}$ için $0 \le f \le 1$ olsun. $Z$, $\sup_f \lvert P_N f - Pf \rvert$ ya da $\sup_f (P_N f - Pf)$ olsun. O zaman $t > 0$ için şunlar geçerlidir:
$$ \mathbb{P}(Z \ge \mathbb{E}Z + t) \le e^{-Nt^2/2} , \qquad \mathbb{P}(Z \le \mathbb{E}Z - t) \le e^{-Nt^2/2} . $$ {#eq:vcu-tail}
:::

İspat, Azuma ve Hoeffding eşitsizliğiyle (@prop:mart-azuma) @exr:vcu-tail alıştırmasındadır. @thm:lsi-bounded-differences gereğince $-2Nt^2$ üssü de doğrudur; bir küme için @eq:vcu-one-set eşitsizliğinde de böyledir.

::: check chk:vcu-symmetrization
1. $f = 1$ ve $f = -1$ fonksiyonlarından oluşan iki elemanlı sınıf ve $N = 2$ için $R_N(\mathcal{F})$ değerini bulun.
2. $R_N(\mathcal{F} \cup \{0\})$ neden en çok $\mathbb{E} \sup_{f \in \mathcal{F}} \lvert \frac1N \sum_i \varepsilon_i f(X_i) \rvert$ kadardır?
3. $\mathcal{F}$, $[0, 1]$ aralığının bütün sonlu alt kümelerinin göstergelerinden oluşsun ve $P$ düzgün dağılım olsun. $\sup_f \frac1N \sum_i \varepsilon_i f(X_i)$ ifadesinin ortalamasını bulun.
:::
