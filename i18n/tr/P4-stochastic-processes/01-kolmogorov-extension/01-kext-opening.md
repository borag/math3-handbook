---
title: "Sonsuz sayıda madenî para"
source: content/P4-stochastic-processes/01-kolmogorov-extension/01-kext-opening.md
source_hash: "ed2020cf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Madenî para için bir model vardır. P3, $\{0, 1\}^{\mathbb{N}}$ dizileri üzerine çarpım σ-cebiriyle birlikte düzgün dağılımı koydu ve $[0, 1)$'in düzgün dağılımlı bir noktasının ikili basamaklarının bu dağılıma sahip olduğunu gösterdi (@prop:pspace-three-models). N6, $[0, 1)$ üzerinde, dağılımları verilmiş olan bağımsız $X_1, X_2, \ldots$ değişkenlerini, bu dağılımlar ne olursa olsun, kurdu (@prop:fub-independent-sequences). Demek ki atışlar ve yürüyüşün adımları vardır; burada $S_n = X_1 + \cdots + X_n$'dir.

Bu kuruluşlar bağımsızlığı kullanır. Birçok dizi bu biçimde verilmez. Bir Markov zinciri çekirdeğiyle, Pólya torbası ise çekiliş kuralıyla verilir. İki durumda da her $n$ için ilk $n$ terimin dağılımını biliriz. P3, böyle dağılımların, birbirleriyle uyuştuklarında, $\mathbb{R}^{\mathbb{N}}$ üzerindeki ortak bir dağılımdan geldiğini ispatladı (@thm:indep-kolmogorov-extension) ve P3 bunu sayılabilir bir küme üzerindeki zincirler için kullandı.

## Sıralanamayan anlar

Gauss yürüyüşü aynı zamanda bir Gauss vektörleri ailesidir. $m \le n$ için $S_n - S_m$ adım toplamı $S_m$'den bağımsızdır, dolayısıyla
$$ \operatorname{Cov}(S_m, S_n) = \operatorname{Var}(S_m) = m = \min(m, n) . $$ {#eq:kext-min-cov}
Demek ki $t_1, \ldots, t_k$ anları için $(S_{t_1}, \ldots, S_{t_k})$ vektörünün dağılımı, $K_{ij} = \min(t_i, t_j)$ olmak üzere, $\mathcal{N}(0, K)$'dir. Formül, gerçek $s, t \ge 0$ anları için de anlamlıdır. Sonlu sayıda andaki değerleri bu dağılımlara sahip olan rastgele bir $(B_t)_{t \ge 0}$ fonksiyonu, yolları üzerindeki koşul olmadan Brown hareketidir.

P3, Brown hareketini Lévy kuruluşuyla, ona özgü bir seriyle kurdu (@thm:brown-levy-construction). P3, genel bir kovaryans için böyle bir kuruluş vermez. $[0, \infty)$ anları $t_1, t_2, \ldots$ biçiminde sıralanamaz, bu yüzden @thm:indep-kolmogorov-extension uygulanamaz.

## Bölüm ne yapar

Bir $T$ zaman kümesinden, bir $E$ durum uzayından ve her sonlu $J \subseteq T$ kümesi için $E^J$ üzerindeki bir $\mu_J$ dağılımından başlarız. Bu dağılımlar birbirleriyle uyuşuyorsa, $T$'den $E$'ye bütün fonksiyonların $E^T$ kümesi üzerinde, $E^J$'ler üzerindeki görüntüleri $\mu_J$'ler olan tek bir dağılım var mıdır? Kolmogorov 1933'te, $E$ gerçek sayı doğrusu olduğunda yanıtın evet olduğunu ispatladı [@kolmogorov1933]. Biz bunu her $E$ Polonya uzayı ve her $T$ kümesi için ispatlıyoruz. Böylece P3, Kısım 3.2'nin verdiği söz tutulmuş olur.

$E^T$ üzerindeki dağılım, aynı anda sayılabilir sayıda anı gören ve daha fazlasını görmeyen bir σ-cebir üzerinde yaşar. Bu yüzden “yol süreklidir” ifadesi bu dağılım için bir olay değildir. @fig:kext-map içindeki resim bölümün planını gösterir.

::: figure fig:kext-map {fig=p4-kext-map width=1.0}
Her adımın kısmıyla birlikte bölümün planı. Tutarlı sonlu boyutlu dağılımlar, yollar üzerinde tek bir dağılım ve kanonik süreci verir. Alttaki kutular bu dağılımın neyi göremediğini ve hangi dizileri kurduğunu gösterir.
:::

::: check chk:kext-opening
1. Gauss yürüyüşü için $(S_1, S_2, S_3)$'ün kovaryans matrisini ve $S_3 - S_1$'in dağılımını bulun.
2. $(S_1, S_2, S_3)$'ün $\mathcal{N}(0, K)$ dağılımı verildiğinde $(S_1, S_3)$'ün dağılımını nasıl elde edersiniz? Bunu $2 \times 3$ bir matrisle yazın.
3. $S_1, S_2, \ldots$ değişkenlerinin tek tek dağılımları neden dizinin dağılımını belirlemez? Tek terimlerinin dağılımları aynı olan iki dizi verin.
:::
