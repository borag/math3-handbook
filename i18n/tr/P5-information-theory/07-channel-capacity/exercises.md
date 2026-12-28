---
title: Alıştırmalar
source: content/P5-information-theory/07-channel-capacity/exercises.md
source_hash: "3c9c8197"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:cpty-random-bit {level=1}
Bir kanal, hilesiz rastgele bir bit ekliyor. Girdi $x \in \{0, 1, 2\}$'dir ve çıktı, her biri $\frac12$ olasılıkla $Z = 0$ ya da $Z = 1$ olmak üzere, $x + Z$'dir.

1. Matrisi yazın.
2. $C = 1$ olduğunu gösterin ve bütün en iyi girdi dağılımlarını bulun.
:::

::: exercise exr:cpty-row-distance {level=1}
Her kanal için $C \le \max_{x, x'} D(W_x \,\Vert\, W_{x'})$ olduğunu gösterin. Bütün satırlar eşitse bu ne söyler? Sağ tarafın $\infty$ olduğu, $C$'nin ise olmadığı bir kanal verin.
:::

::: exercise exr:cpty-erasure {level=1}
$m \ge 2$ girdi harfli bir silinti kanalı her harfi $1 - \alpha$ olasılıkla değiştirmeden gönderir ve $\alpha$ olasılıkla ? işaretine dönüştürür; burada $0 \le \alpha < 1$'dir. Düzgün dağılım için @eq:cpty-kkt koşulunu kontrol edin ve $C$'yi bulun. Başka bir en iyi dağılım var mıdır?
:::

::: exercise exr:cpty-27-keys {level=1}
Daktilonun şimdi 27 tuşu var. Her tuş, eşit olasılıkla, kendi harfini ya da çember üzerindeki bir sonraki harfi basar.

1. $C$'yi bulun.
2. Hiçbir ikisi karıştırılamayacak biçimde kaç tuş seçebilirsiniz?
3. Tuşları birer atlayarak kullanmak hâlâ en iyi bir dağılım mıdır?
:::

::: exercise exr:cpty-z-channel {level=2}
Z kanalının hatası $\alpha$ ve $0 < \alpha < 1$ olsun.

1. $C = \log \big( 1 + 2^{-h(\alpha)/(1 - \alpha)} \big) = \log \big( 1 + (1 - \alpha) \alpha^{\alpha/(1 - \alpha)} \big)$ olduğunu gösterin ve gürültülü harfin en iyi $s$ olasılığını bulun.
2. $\alpha \to 1$ için $s$'nin limiti nedir?
:::

::: exercise exr:cpty-in-a-row {level=2}
Bir bit, gürültüsü $\varepsilon$ olan $k$ ikili simetrik kanaldan art arda geçiyor. Bütün hattın kapasitesini bulun. Bunun en çok $(1 - 2 \varepsilon)^{2k}$ olduğunu gösterin.
:::

::: exercise exr:cpty-processing {level=2}
$W$, $\mathcal{X}$'ten $\mathcal{Y}$'ye ve $V$, $\mathcal{Y}$'den $\mathcal{Z}$'ye bir kanal olsun. $WV$, $(WV)(z \mid x) = \sum_y W(y \mid x) V(z \mid y)$ olan kanal olsun.

1. $C(WV) \le \min(C(W), C(V))$ olduğunu gösterin.
2. $C(W) = C(V) = 1$ ve $C(WV) = 0$ olan $W$ ve $V$ bulun.
:::

::: exercise exr:cpty-mean-row {level=2}
$z$, $W$ kanalının, satırı başka satırların bir ortalaması olan bir girdi harfi olsun: $\mathcal{X}$ üzerinde $a(z) = 0$ olan bir $a$ dağılımı için $W_z = \sum_x a(x) W_x$.

1. $p$, $p(z) > 0$ olan bir dağılım olsun. $z$'nin ağırlığını öteki harflere kaydırın: $x \ne z$ için $p'(x) = p(x) + p(z) \, a(x)$ ve $p'(z) = 0$. $I(p', W) = I(p, W) + p(z) \, I(a, W)$ olduğunu gösterin. Demek ki $z$ harfi çıkarılırsa kapasite aynı kalır.
2. $a$, satırları farklı olan iki harfe pozitif ağırlık versin. Hiçbir en iyi dağılımın $z$'yi kullanmadığını gösterin.
3. @ex:cpty-three-rows içindeki ikinci kanalda üçüncü satırın yerine $(0.4, 0.49, 0.11)$ koyun. Bu satırın öteki ikisinin bir ortalaması olmadığını ve hiçbir en iyi dağılımın onun harfini kullanmadığını gösterin.
:::

::: exercise exr:cpty-modulo {level=2}
$m \ge 3$ olsun ve kanal, $m$ modülünde gürültü eklesin: çıktı $X + Z \bmod m$'dir; burada $Z$, $X$'ten bağımsızdır ve $\{0, \ldots, m - 1\}$ üzerinde sabit bir dağılımı vardır.

1. $C = \log m - H(Z)$ olduğunu gösterin.
2. $Z$ eşit olasılıkla 0 ya da 1 olsun. $m$'nin tek sayı ve çift sayı olduğu durumlar için bütün en iyi girdi dağılımlarını bulun.
:::

::: exercise exr:cpty-errors-erasures {level=2}
Bir kanal bir biti $\alpha$ olasılıkla kaybeder, $\varepsilon$ olasılıkla ters çevirir ve $1 - \alpha - \varepsilon$ olasılıkla değiştirmeden gönderir. Okuyucu kaybolan bir biti ? olarak görür. $\alpha < 1$ ve $\alpha + \varepsilon \le 1$ olsun. Şunu gösterin:
$$ C = (1 - \alpha) \Big( 1 - h\Big( \frac{\varepsilon}{1 - \alpha} \Big) \Big) . $$
:::

::: exercise exr:cpty-all-best {level=2}
$q^*$, $W$ kanalının en iyi dağılımlarının çıktı dağılımı olsun.

1. Bir $p$ dağılımının ancak ve ancak $pW = q^*$ ise ve $D(W_x \,\Vert\, q^*) < C$ olan her $x$ için $p(x) = 0$ ise en iyi olduğunu gösterin.
2. Satırları $(0.9, 0.1)$, $(0.9, 0.1)$ ve $(0.1, 0.9)$ olan kanalın bütün en iyi dağılımlarını bulun.
:::

::: exercise exr:cpty-cost {level=2}
$x$ harfinin her kullanımının maliyeti $b(x) \ge 0$'dır. Bir $p$ dağılımının ortalama maliyeti $\sum_x p(x) b(x)$'tir.

1. $p$, çıktı dağılımı $q$ olan bir dağılım olsun; $s \ge 0$ ve $K$, her $x$ için $D(W_x \,\Vert\, q) - s \, b(x) \le K$ olan, $p(x) > 0$ ise de eşitliğin geçerli olduğu sayılar olsun. Ortalama maliyeti en çok $p$'ninki kadar olan hiçbir dağılımın bilgisinin $p$'ninkinden büyük olmadığını gösterin.
2. Gürültüsüz bir telgraf bir noktayı 1 saniyede, bir çizgiyi 2 saniyede gönderir. $I(p, W)$'nin ortalama süreye bölümünün en büyük değerini bulun.
:::

::: exercise exr:cpty-two-typewriters {level=2}
Bir masada @sec:cpty-opening kısmındakine benzer iki daktilo vardır; birinin 26 tuşu, ötekinin 10 tuşu ve başka harfleri vardır. Yazan kişi her saniyede bunlardan birinde bir tuşa basar.

1. Kapasiteyi ve en iyi bir dağılım altında büyük daktilonun olasılığını bulun.
2. Yazan kişi hiçbir şeye basmayabilir de ve okuyucu bunu görür. Şimdi kapasiteyi bulun.
:::

::: exercise exr:cpty-fixed-factor {level=3}
$W$'nin satırları doğrusal bağımsız olsun ve en iyi bir $p^*$ dağılımı için her $x$'te $p^*(x) > 0$ olsun. $p^*$'ın tek en iyi dağılım olduğunu ve @sec:cpty-blahut kısmındaki algoritmanın dağılımlarının, $t$'ye bağlı olmayan $c$ ve $\varrho < 1$ sabitleriyle, bütün $t \ge 1$ için $C - I(p_t, W) \le c \, \varrho^t$ sağladığını gösterin. Pinsker eşitsizliğini (@thm:mutu-pinsker) kullanabilirsiniz.
:::

::: exercise exr:cpty-convex {level=3}
$W$ ve $V$, $\mathcal{X}$'ten $\mathcal{Y}$'ye kanallar ve $0 \le \lambda \le 1$ olsun. Her kullanımda doğa, başka her şeyden bağımsız olarak, $\lambda$ olasılıkla $W$'yi, $1 - \lambda$ olasılıkla $V$'yi seçer. $C_1$ bu seçimi kimse görmezse kapasite, $C_2$ ise okuyucu seçimi çıktıyla birlikte görürse kapasite olsun.

1. $C_1 \le C_2 \le \lambda C(W) + (1 - \lambda) C(V)$ olduğunu gösterin. Demek ki kapasite, kanalın dışbükey bir fonksiyonudur.
2. $W$, hatası $\frac12$ olan Z kanalı olsun; $V$ de hem girdide hem çıktıda 0 ile 1'in rolleri yer değiştirmiş olan aynı kanal olsun. $\lambda = \frac12$ için üç sayıyı hesaplayın.
:::

::: exercise exr:cpty-few-letters {level=3}
$\mathcal{X}$'ten $\mathcal{Y}$'ye her kanalın, en çok $|\mathcal{Y}|$ harfe pozitif ağırlık veren en iyi bir girdi dağılımı olduğunu gösterin.
:::

::: exercise exr:cpty-most-sources {level=4 source=merhavfeder1998}
@thm:cpty-redundancy içinde $R = R(\Theta)$ bedeli, en kötü kaynak için olan maliyettir. Bir kodlayıcı, çoğu kaynak için çok daha ucuz olan bir $r$ dağılımı bulmayı umabilir. $w$ kaynaklar üzerinde en iyi bir dağılım, $r$, $\mathcal{X}$ üzerinde herhangi bir dağılım ve $0 < \varepsilon \le 1$ olsun. $B$, $D(p_\theta \,\Vert\, r) \le (1 - \varepsilon) R$ olan bütün $\theta$'ların kümesi olsun. Şunu gösterin:
$$ w(B) \le e \cdot 2^{-\varepsilon R} . $$
$R$ bedeli büyük olan bir aile için bu ne söyler?
:::

::: exercise exr:cpty-random-channels {level=2 compute=true}
4 girdili ve 4 çıktılı 100 rastgele kanal üretin. Her eleman üstel dağılımlı rastgele bir sayıdır ve her satır kendi toplamına bölünür.

1. Her kanal için algoritmayı, @eq:cpty-stop içindeki iki sınırın farkı en çok $10^{-6}$ olana kadar çalıştırın. Kaç adıma ihtiyacınız var? En küçük, ortadaki ve en büyük sayıyı bildirin ve hangi üreteci ve tohumu kullandığınızı söyleyin.
2. Kanallardan kaçının, dört harfin hepsini kullanan en iyi bir dağılımı vardır? En çok adımı hangi kanallar gerektirir ve neden?
:::

::: exercise exr:cpty-lean-half {level=2 lean=true}
Mathlib'de doğal logaritmalı ikili entropi `Real.binEntropy` adıyla vardır. Demek ki gürültüsü $p$ olan ikili simetrik kanalın kapasitesi `1 - Real.binEntropy p / Real.log 2`'dir. Bunun yalnızca $\frac12$ gürültüsü için 0 olduğunu ve oraya kadar kesin azaldığını Lean'de ispatlayın.

```lean
import Mathlib.Analysis.SpecialFunctions.BinaryEntropy
import Mathlib.Tactic

theorem bsc_capacity_eq_zero (p : ℝ) :
    1 - Real.binEntropy p / Real.log 2 = 0 ↔ p = 1 / 2 := by
  sorry

theorem bsc_capacity_lt {p q : ℝ} (hp : 0 ≤ p) (hpq : p < q)
    (hq : q ≤ 1 / 2) :
    1 - Real.binEntropy q / Real.log 2 <
      1 - Real.binEntropy p / Real.log 2 := by
  sorry
```
:::

## Konuşalım

- **Bir sınıf arkadaşınıza öğretin.** 26 tuşun hepsine basmanın neden tuşları birer atlayarak kullanmaktan daha fazlasını getirmediğini kötü daktiloyla açıklayın. Sonra sınıf arkadaşınız 4 tuşlu bir daktilo için en iyi dağılımı bulsun.
- **Tartışın.** Kaybolan bir bit, ters çevrilen bir bitten daha ucuza gelir. Günlük yaşamdaki hangi gürültü türleri fark ettiğiniz kayıplardır ve hangileri fark etmediğiniz hatalardır? Bir türü ötekine dönüştürmek için ne yapardınız?
- **Proje.** Arkadaşlarınızdan, hızlıca yazdığınız harfleri okumalarını isteyin ve hangi harfi hangisi olarak okuduklarını sayın. Sayımlardan bir matris oluşturun ve kapasitesini hesaplayın. En iyi dağılım hangi harflerden kaçınır?
