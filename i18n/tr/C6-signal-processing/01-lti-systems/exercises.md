---
title: "Alıştırmalar"
source: content/C6-signal-processing/01-lti-systems/exercises.md
source_hash: "206384f9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:ltis-convolve {level=1}
İkisi de $0$ zamanından başlayan $x = (1, 2, 3)$ ve $h = (1, -1)$ verilsin. $x * h$'yi $h$'nin kaydırılmış kopyalarının toplamı olarak ve ters çevrilmiş yanıtla hesaplayın. Çıktı örneklerinin toplamı neden $0$'dır?
:::

::: exercise exr:ltis-six-systems {level=1}
Bu sistemlerden hangileri doğrusaldır, hangileri zamanla değişmez? İlk beşi bütün sinyaller üzerinde, sonuncusu $\ell^1$'deki sinyaller üzerinde etki eder.

1. $y[n] = x[n-2] - 3x[n]$
2. $y[n] = x[-n]$
3. $y[n] = x[n] + 1$
4. $y[n] = \lvert x[n] \rvert$
5. $y[n] = \cos\big(\frac{\pi n}{4}\big)\, x[n]$
6. $y[n] = \sum_{k \le n} x[k]$
:::

::: exercise exr:ltis-average-response {level=1}
Nedensel $y[n] = \frac13(x[n] + x[n-1] + x[n-2])$ ortalamasının frekans yanıtını hesaplayın. $[-\pi, \pi]$ içindeki sıfırlarını bulun. Bu filtre bir kayıttan hangi periyotları giderir? On iki aylık değerin ortalaması hangi periyotları giderir?
:::

::: exercise exr:ltis-chain {level=1}
$0$ zamanından başlayan $h = \frac{1}{16}(1, 4, 6, 4, 1)$ verilsin. Polinomunu bir çarpım olarak yazın. Filtrenin kazancını bulun; $\omega = \frac{\pi}{2}$'de desibel cinsinden de bulun.
:::

::: exercise exr:ltis-eigenvectors {level=2}
@prop:ltis-eigenvectors önermesinin (b) ve (c) maddelerini ispatlayın.
:::

::: exercise exr:ltis-step-response {level=2}
$x = u$ birim basamağı ve $0 < a < 1$ için, durgun hâlden başlatılan $y[n] = a\, y[n-1] + (1-a)\, x[n]$'nin $y$ çıktısını bulun. $a = 0.9$ için $y$, $0.95$'e ilk kez kaç örnek sonra ulaşır? Kararlı ve nedensel her filtrenin basamak yanıtının $\hat h(0)$'a yakınsadığını gösterin.
:::

::: exercise exr:ltis-autocorrelation {level=2}
@prop:ltis-autocorrelation önermesini ispatlayın. (b) için $r_x[k] = \langle S^k x, x \rangle$ eşitliğini ve @prop:ltwo-polarized önermesini kullanın. (c)'deki kesin eşitsizlik için Cauchy-Schwarz eşitsizliğindeki eşitlik durumuna bakın.
:::

::: exercise exr:ltis-remove-constant {level=2}
(a) Her sabiti $0$'a gönderen ve $(-1)^n$ tonunu değiştirmeden geçiren, katsayıları $h[0], h[1]$ olan iki katsayılı filtreyi bulun. Kazancı nedir?

(b) $0 < a < 1$ olsun. $y[n] = a\, y[n-1] + \frac{1+a}{2}\,(x[n] - x[n-1])$ özyinelemesinin aynı iki özelliği taşıdığını gösterin. $a = 0.9$ için iki filtrenin $\omega = 0.5$'teki kazançlarını karşılaştırın.
:::

::: exercise exr:ltis-delay-at-zero {level=2}
$-1 < a < 1$ olsun. Frekans yanıtı $\frac{1}{1 - a e^{-i\omega}}$ olan filtrenin $\omega = 0$'daki grup gecikmesinin $\frac{a}{1-a}$ olduğunu gösterin. $\omega = \pi$'deki gecikmeyi bulun.
:::

::: exercise exr:ltis-noise-gain {level=2}
Bir yumuşatıcı sabitleri korumalıdır, dolayısıyla $\sum_n h[n] = 1$'dir. Girdisi, bir sabit ile varyansı $\sigma^2$ olan beyaz gürültünün toplamı olsun.

(a) $L$ katsayılı bir filtrenin, gürültünün varyansını $\sigma^2/L$'den küçük yapamayacağını ve bu değere yalnızca yalın ortalamanın ulaştığını gösterin.

(b) $0 < a < 1$ olsun. $n \ge 0$ için $h[n] = (1-a)\, a^n$ olan özyinelemenin çıktı varyansının $\frac{1-a}{1+a} \sigma^2$ olduğunu gösterin. Hangi $L$ için $L$ örneğin ortalaması aynı varyansı verir? İki filtrenin $\omega = 0$'daki gecikmelerini karşılaştırın.
:::

::: exercise exr:ltis-banach-limit {level=3}
@prop:ltis-banach-limit önermesini ispatlayın. Karmaşık sinyallerle olan sınır için $\alpha$'yı, $e^{i\alpha} L(x)$ gerçek ve negatif olmayan bir sayı olacak biçimde seçin.
:::

::: exercise exr:ltis-hilbert {level=3}
@prop:ltis-hilbert-filter önermesini ispatlayın. $(0, \pi)$ üzerinde $m(\omega) = -i$ ve $(-\pi, 0)$ üzerinde $m(\omega) = i$ olan fonksiyondan başlayın, dönüşümü bu olan sinyali hesaplayın ve @thm:ltis-multiplier teoremini kullanın.
:::

::: exercise exr:ltis-unbounded {level=3}
$x \mapsto x * h$'nin $\ell^2$'yi $\ell^2$'ye sınırlı biçimde götürmediği bir $h \in \ell^2$ bulun. Önce her $x \in \ell^2$ için $x * h$'nin var ve sınırlı olduğunu gösterin. Hangi $\hat h$ fonksiyonları örnek verir?
:::

::: exercise exr:ltis-colored-noise {level=3}
Bir kayıtta $N$ örnek vardır: $y = A s + w \in \mathbb{C}^N$; burada $s \ne 0$ bilinmektedir. $w$ gürültüsünün beklenen değeri $0$'dır. Kovaryanslarının $K_{jk} = \mathbb{E}\, w_j \overline{w_k}$ olan $K$ matrisi pozitif tanımlıdır. $g \in \mathbb{C}^N$ için $g^* y$ sayısını ele alın; burada $g^*$ eşlenik devriktir. $\lvert g^* s \rvert^2 / \mathbb{E}\, \lvert g^* w \rvert^2 \le s^* K^{-1} s$ olduğunu gösterin ve eşitliği sağlayan bütün $g \ne 0$'ları bulun. $w$'nun elemanları, varyansları $\sigma_1^2, \dots, \sigma_N^2$ olan korelasyonsuz değişkenler olduğunda hangi $g$ en iyisidir?
:::

::: exercise exr:ltis-barker-report {level=4 source=barker1953}
Hangi $N$ işaretlik dizilerin otokorelasyonunun büyüklüğü bütün $k \ne 0$'lar için en çok $1$'dir? Bir rapor yazın. 2, 3, 4, 5, 7 ve 11 uzunluklarının her biri için böyle bir dizi bulun. Sırayı ters çevirmenin, bütün işaretleri değiştirmenin ve her iki işaretten birini değiştirmenin özelliği koruduğunu gösterin. Tek sayı olan uzunluklar [@turyn1961] ve uzun kodlar [@borwein2014] hakkında neyin ispatlandığını belirtin.
:::

::: exercise exr:ltis-radar-report {level=4 source=turin1960}
Bir radar alıcısı, uyumlu bir filtrenin çıktısından bir yankı olup olmadığına ve ne zaman ulaştığına karar verir. Bir rapor yazın. Yankıyı görme şansını neden atımın biçiminin değil enerjisinin belirlediğini ve zamanın ne kadar kesin okunabileceğini neden biçimin belirlediğini açıklayın. Hedef hareket ederse ve bu yüzden yankının frekansı başka olursa ne değişir?
:::

::: exercise exr:ltis-barker-search {level=2 compute=true}
13 işaretlik $2^{13}$ dizinin hepsinin otokorelasyonlarını hesaplayın ve $1 \le k \le 12$ için $\lvert r[k] \rvert \le 1$ olanları sayın. Sonra aynısını 2'den 16'ya kadar her uzunluk için yapın.
:::

::: exercise exr:ltis-lean-energy {level=2 lean=true}
$n \ge 0$ için $h[n] = 2^{-n}$ sinyalinin enerjisi $\frac43$'tür. Bunu Lean'de `tsum_geometric_of_norm_lt_one` ile ispatlayın.

```lean
import Mathlib

theorem ltis_energy_half : ∑' n : ℕ, ((1 / 2 : ℝ) ^ n) ^ 2 = 4 / 3 := by
  sorry
```
:::

::: lean exr:ltis-lean-energy
:::

## Konuşalım

- Tek bir vuruşa verilen yanıtın neden her kayda verilen yanıtı verdiğini bir arkadaşınıza açıklayın. Sistemin bütün zamanlara aynı biçimde davrandığını nerede kullanıyorsunuz?
- Uyumlu filtreyi, örnek olarak bir el çırpma ve yankısıyla, kendi sözlerinizle anlatın.
- Proje: günlük adımlar gibi kendinize ait bir kaydı üç yumuşatıcıyla yumuşatın. Dört grafiği gösterin.
