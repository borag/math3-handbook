---
title: Kapasite
source: content/P5-information-theory/07-channel-capacity/03-cpty-capacity.md
source_hash: "2643bcf5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kanalı doğa verir, girdinin dağılımını ise gönderici seçer. Bu yüzden bütün girdi dağılımları üzerinden en büyük bilgiyi alırız.

::: definition def:cpty-capacity (Kanal kapasitesi) {lean="none: not in Mathlib"}
$W$, $\mathcal{X}$'ten $\mathcal{Y}$'ye, alfabeleri sonlu olan bir kanal olsun. $W$'nin **kanal kapasitesi** (channel capacity) şudur:
$$ C(W) = \max_{p} I(p, W) , $$ {#eq:cpty-capacity}
burada maksimum, $\mathcal{X}$ üzerindeki bütün $p$ dağılımları üzerinden alınır. $I(p, W) = C(W)$ olan bir $p$ dağılımına *en iyi girdi dağılımı* denir.
:::

Birim, kanalın her kullanımı başına bittir. Kanalın hangisi olduğu açıksa $C$ yazarız. Tanım bir ispat gerektirir, çünkü bir sayı kümesinin en büyük elemanı olmadan da bir üst sınırı olabilir.

::: theorem thm:cpty-exists (Maksimum vardır) {lean="none: not in Mathlib"}
$W$, $\mathcal{X}$'ten $\mathcal{Y}$'ye, alfabeleri sonlu olan bir kanal olsun.

1. En iyi bir girdi dağılımı vardır. Bütün en iyi girdi dağılımlarının kümesi kapalı ve dışbükeydir.
2. $0 \le C \le \log \min(|\mathcal{X}|, |\mathcal{Y}|)$.
3. Ancak ve ancak $W$'nin bütün satırları eşitse $C = 0$'dır.
:::

::: proof
*Madde 1.* $\mathcal{X}$ üzerindeki dağılımlar, $\mathbb{R}^{|\mathcal{X}|}$ içinde bileşenleri en az 0 ve toplamı 1 olan bütün vektörlerin $\Delta$ kümesini oluşturur. Bu küme sınırlı ve kapalıdır, dolayısıyla @thm:cpt-heine-borel gereğince kompakttır. $p \mapsto I(p, W)$ fonksiyonu @prop:mutu-continuous gereğince $\Delta$ üzerinde süreklidir. Demek ki @thm:mcont-extreme-value gereğince bir en büyük değeri vardır.

$p_k$ en iyi dağılımlar ve $p_k \to p$ olsun. O zaman $p \in \Delta$ ve $I(p, W) = \lim I(p_k, W) = C$ olur. Demek ki en iyi dağılımların kümesi kapalıdır. $p$ ve $p'$ en iyi dağılımlar ve $0 \le \lambda \le 1$ olsun. Fonksiyon içbükeydir (@thm:mutu-concave-convex), bu yüzden
$$ I(\lambda p + (1 - \lambda) p', W) \ge \lambda C + (1 - \lambda) C = C . $$
Sol taraf en çok $C$'dir, dolayısıyla karışım da en iyi bir dağılımdır.

*Madde 2.* @prop:mutu-forms gereğince $I(X; Y) \le H(X)$ ve $I(X; Y) \le H(Y)$'dir. @thm:entr-bounds gereğince bunlar en çok $\log |\mathcal{X}|$ ve $\log |\mathcal{Y}|$'dir. Her $p$ için $I(p, W) \ge 0$'dır, çünkü ıraksamaların bir ortalamasıdır.

*Madde 3.* Bütün satırlar $r$'ye eşitse her $p$ için $pW = r$'dir ve @eq:cpty-mean içindeki bütün ıraksamalar 0'dır. Demek ki $C = 0$. Tersine, $C = 0$ olsun. $\mathcal{X}$ üzerindeki $u$ düzgün dağılımını alın. O zaman
$$ 0 = I(u, W) = \sum_{x} \frac1{|\mathcal{X}|} D(W_x \,\Vert\, uW) . $$
Hiçbir terim negatif değildir, bu yüzden her biri 0'dır. @thm:mutu-nonnegative gereğince her $x$ için $W_x = uW$ olur ve bütün satırlar eşittir.
:::

Tek bir girdi harfi olan bir kanal için, olması gerektiği gibi, madde 3 gereğince $C = 0$'dır. Seçilecek bir şey yoktur, bu yüzden söylenecek bir şey de yoktur.

En iyi dağılım tek olmayabilir. Daktilo için iki tane bulduk: bütün tuşlar üzerindeki düzgün dağılım ve birer atlayarak seçilen tuşlar üzerindeki düzgün dağılım. Madde 1 gereğince ikisinin her karışımı da en iyidir. Nedeni şudur: orada @eq:cpty-typewriter gereğince bilgi yalnızca çıktının dağılımına bağlıdır ve bütün bu dağılımlar düzgün bir çıktı verir.

@fig:cpty-mutual, maksimumunu aldığımız fonksiyonu üç kanal için gösteriyor. Her eğri içbükeydir, dolayısıyla bir aramayı yanıltabilecek ikinci bir tepesi yoktur. İlk iki kanal için en iyi dağılım hilesiz bittir. Z kanalı için değildir. 1 girdisi gürültüden zarar görür ve en iyi gönderici onu daha seyrek kullanır. @sec:cpty-examples kısmında hesaplayacağımız gibi, eğrinin tepesi 0.4'tedir.

::: figure fig:cpty-mutual {fig=p5-cpty-mutual width=1.0}
Girdileri 0 ve 1 olan üç kanal için, 1 girdisinin olasılığına göre $I(p, W)$ bilgisi. İkili simetrik kanalın gürültüsü 0.1'dir, silinti kanalı için $\alpha = 0.6$'dır ve Z kanalının hatası $\frac12$'dir. Noktalar en büyük değerleri işaretler.
:::

::: example ex:cpty-noiseless (Hiçbir şey kaybolmadığında)
$W$'nin hiçbir iki satırının aynı sütunda birlikte pozitif olmadığını varsayalım. O zaman çıktı girdiyi belirler, bu yüzden $H(X \mid Y) = 0$ ve $I(X; Y) = H(X)$'tir. En büyük değer $\log |\mathcal{X}|$'tir ve ona yalnızca düzgün dağılım ulaşır.

Karşıtı da doğrudur. $C = \log |\mathcal{X}|$ ise en iyi bir dağılım için $H(X) - H(X \mid Y) = \log |\mathcal{X}|$ olur. Demek ki $H(X) = \log |\mathcal{X}|$ ve $H(X \mid Y) = 0$'dır. Dağılım düzgündür, dolayısıyla her girdi harfi ortaya çıkar ve çıktı onu belirler. Bu yüzden farklı iki satırın, elemanları birlikte pozitif olan ortak bir sütunu yoktur.
:::

::: pitfall pit:cpty-largest-entropy (Amaç en büyük girdi entropisi değildir)
Düzgün dağılım kanala en çok bilgiyi koyar, ama en iyi dağılım kanaldan en çok bilgiyi çıkarır. Hatası $\frac12$ olan Z kanalı için düzgün dağılım 0.3113 bit, en iyi dağılım ise 0.3219 bit verir.
:::

::: check chk:cpty-capacity
1. Bir kanalın üç girdisi vardır ve satırları $(\frac12, \frac12, 0, 0)$, $(0, 0, 1, 0)$ ve $(0, 0, 0, 1)$'dir. $C$'yi hesap yapmadan bulun.
2. Bir kanalın 100 girdisi ve 2 çıktısı vardır. $C$ ne kadar büyük olabilir ve ne zaman o kadar büyüktür?
3. Tanımda yalnızca bileşenleri rasyonel olan dağılımlara izin verip maksimum yerine supremum yazarsak değer neden değişmez?
:::
