---
title: "Kolmogorov otomorfizmaları"
source: content/N16-ergodic-theory/09-ornstein-theorem/08-orn-k.md
source_hash: "3e331d73"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Bernoulli kaydırmasında $n$ anından sonraki semboller, $n$ büyükse, sabit tutulan bir olay hakkında hemen hemen hiçbir şey bilmez. Bu özellik, Bernoulli kaydırmaları ile karıştırıcı sistemler arasında bir sınıf tanımlar.

::: definition def:orn-k (Kolmogorov otomorfizması)
Tersinir bir $(X, \mathcal{B}, \mu, T)$ sistemi için üç özelliği olan bir $\mathcal{K} \subseteq \mathcal{B}$ σ-cebiri varsa bu sisteme **Kolmogorov otomorfizması** (Kolmogorov automorphism) ya da K-otomorfizma denir.

1. $T^{-1}\mathcal{K} \subseteq \mathcal{K}$.
2. $n \ge 0$ olmak üzere $T^n\mathcal{K}$ σ-cebirleri, sıfır ölçülü kümeler farkıyla, birlikte $\mathcal{B}$'yi üretir.
3. $\bigcap_{n \ge 0} T^{-n}\mathcal{K}$ içindeki her kümenin ölçüsü $0$ ya da $1$'dir.
:::

İki yönlü bir kaydırma için model $\mathcal{K} = \sigma(x_0, x_1, x_2, \dots)$'dir. $(\sigma x)_i = x_{i+1}$ olduğundan $\sigma^{-n}\mathcal{K} = \sigma(x_n, x_{n+1}, \dots)$ ve $\sigma^n\mathcal{K} = \sigma(x_{-n}, x_{-n+1}, \dots)$'dir. Demek ki 1. ve 2. özellik sağlanır. Bölüm 8'de $\sigma^{-1}\mathcal{K}$, $x_0$'a göre bölüntünün $\xi_1^\infty$ geçmişiydi. Üçüncü özellik, dizinin uzak ucunun hiçbir şeye karar vermediğini söyler (@fig:orn-k).

::: figure fig:orn-k {fig=n16-orn-k width=0.95}
İki yönlü bir kaydırmanın $\sigma^n\mathcal{K}$ σ-cebirleri. Bir çubuk, sembollerini σ-cebirin bildiği yerleri örter. $n$ azaldıkça çubuk sağa kayar.
:::

::: theorem thm:orn-k-mixing (Bernoulli, Kolmogorov, karıştırıcı)
1. İki yönlü her Bernoulli kaydırması bir K-otomorfizmadır.
2. Her K-otomorfizma karıştırıcıdır.
:::

::: proof
*1. madde.* $\mathcal{K} = \sigma(x_0, x_1, \dots)$ için 3. özellikteki kesişim, bağımsız $x_0, x_1, \dots$ sembollerinin kuyruk σ-cebiridir. @thm:indep-kolmogorov-01 gereğince bu σ-cebirde yalnızca ölçüsü $0$ ya da $1$ olan kümeler vardır.

*2. madde.* $j \ge 0$ için $\mathcal{G}_j = T^{-j}\mathcal{K}$ olsun. Bu σ-cebirler azalır ve 3. özellik gereğince kesişimleri aşikârdır. $A \in \mathcal{B}$ olsun. $\mathbb{E}[1_A \mid \mathcal{G}_j]$ fonksiyonları [[backward-martingale|geriye doğru bir martingal]] oluşturur. @thm:mconv-backward gereğince bunlar $L^1$'de $\mu(A)$'ya yakınsar.

Önce bir $m \ge 0$ için $B \in T^m\mathcal{K}$ olsun. $n \ge m$ için $T^{-n}B$ kümesi $\mathcal{G}_{n-m}$'dedir, dolayısıyla
$$ \lvert \mu(A \cap T^{-n}B) - \mu(A)\mu(B) \rvert = \Big\lvert \int_{T^{-n}B} \big( \mathbb{E}[1_A \mid \mathcal{G}_{n-m}] - \mu(A) \big) d\mu \Big\rvert \le \lVert \mathbb{E}[1_A \mid \mathcal{G}_{n-m}] - \mu(A) \rVert_1 . $$ {#eq:orn-k-bound}
Bu $0$'a yakınsar. Şimdi $B \in \mathcal{B}$ herhangi bir küme ve $\varepsilon > 0$ olsun. $T^m\mathcal{K}$ σ-cebirleri $m$ ile artar. Demek ki @lem:indep-approximation gereğince $\mu(B \mathbin{\triangle} B') < \varepsilon$ olan bir $m$ ve bir $B' \in T^m\mathcal{K}$ vardır. $B$'nin yerine $B'$ koyarsak soldaki iki terimin her biri $\varepsilon$'dan az değişir. Demek ki sol tarafın üst limiti en çok $2\varepsilon$'dur.
:::

@eq:orn-k-bound içindeki sınır bütün $B \in T^m\mathcal{K}$ için aynıdır. Karıştırma bir seferde tek bir $B$'den söz eder.

## Entropisi olmayan parça

::: definition def:orn-pinsker (Pinsker cebiri)
$(X, \mathcal{B}, \mu, T)$ tersinir bir sistem olsun. $h_\mu(T, \{ B, B^c \}) = 0$ olan $B \in \mathcal{B}$ kümelerinin $\mathcal{P}(T)$ ailesine sistemin **Pinsker cebiri** (Pinsker algebra) denir.
:::

::: proposition prop:orn-pinsker (Değişmez bir σ-cebir)
$\mathcal{P}(T)$, sıfır ölçülü kümeleri içeren bir σ-cebirdir ve $T^{-1}\mathcal{P}(T) = \mathcal{P}(T)$'dir.
:::

::: proof
Tanım, sıfır ölçülü kümeleri ve tümleyenleri verir. $B_1, \dots, B_n \in \mathcal{P}(T)$ olsun ve $\eta$, $\{ B_i, B_i^c \}$ bölüntülerinin ortak incelmesi olsun. Her uzunluktaki bloklara uygulanan @eq:kse-subadditive gereğince $h_\mu(T, \eta) \le \sum_i h_\mu(T, \{ B_i, B_i^c \}) = 0$'dır. $B_1 \cup \dots \cup B_n$'ye göre bölüntü $\eta$'dan kabadır, dolayısıyla onun entropisi de $0$'dır.

Şimdi $B = \bigcup_{i \ge 1} B_i$ ve $D_n = B_1 \cup \dots \cup B_n$ olsun. @prop:kse-rate önermesinin 3. maddesi gereğince $B$'ye göre bölüntünün entropisi en çok $0 + H(\{ B, B^c \} \mid \{ D_n, D_n^c \})$'dir. Bu sayı $B \cap D_n$, $B \setminus D_n$ ve $B^c$'nin ölçülerinin sürekli bir fonksiyonudur. $n \to \infty$ iken $D_n = B$ için aldığı değere, yani $0$'a yakınsar. Son iddia için, $T$ ve $T^{-1}$, $\mu$'yü korur, dolayısıyla $B$, $T^{-1}B$ ve $TB$, $h_\mu(T, \cdot)$ değeri aynı olan bölüntüler verir.
:::

Bir K-otomorfizma için bu σ-cebir aşikârdır ve karşıtı da doğrudur. Bunu ispatsız ifade ediyoruz.

::: theorem thm:orn-rokhlin-sinai (Rokhlin ve Sinai; ifade edildi)
$T$, standart bir uzay üzerinde tersinir bir sistem olsun. O zaman $T$, ancak ve ancak $\mathcal{P}(T)$'de yalnızca ölçüsü $0$ ya da $1$ olan kümeler varsa bir K-otomorfizmadır. Başka bir deyişle, $H(\xi) > 0$ olan her sonlu $\xi$ bölüntüsü için $h_\mu(T, \xi) > 0$'dır [@rokhlinsinai1961].
:::

## Hangi sistemler Bernoulli'dir?

Aşağıdaki sonuçları ispatsız ifade ediyoruz.

- Sonlu sayıda durumu olan her karıştırıcı iki yönlü Markov kaydırması bir Bernoulli kaydırmasına izomorftur (Friedman ve Ornstein [@friedmanornstein1970]).
- $\mathbb{T}^d$ simidinin her ergodik otomorfizması bir Bernoulli kaydırmasına izomorftur (Katznelson [@katznelson1971]). Demek ki kedi dönüşümü ile, entropisi $\log \frac{3 + \sqrt 5}{2}$ olan herhangi bir dağılımın kaydırması aynı sistemdir.
- Sonlu sayıda sembolü ve aynı entropisi olan herhangi iki Bernoulli kaydırmasının iki yönde de finiter olan bir izomorfizması vardır (Keane ve Smorodinsky [@keanesmorodinsky1979]). Bu kelimeyi @exr:orn-finitary tanımlar.
- Bir K-otomorfizma Bernoulli olmayabilir. Hilesiz bir $x$ parası ve ondan bağımsız, sembolleri işaretler olan hilesiz bir $z$ parası alın ve $R(z, x) = (\sigma z, \sigma^{z_0}x)$ olsun. Demek ki adımları $z_i$ olan bir yürüyen $x$ manzarasını okur. Bu çarpık çarpım bir K-otomorfizmadır [@denhollandersteif2006, Teorem 2.1] ve bir Bernoulli kaydırmasına izomorf değildir (Kalikow [@kalikow1982]).

@fig:orn-hierarchy sınıfları, her aralıkta bir sistemle, gösterir.

::: figure fig:orn-hierarchy {fig=n16-orn-hierarchy width=0.95}
Her biri bir sonrakinin içinde olan tersinir sistem sınıfları. En içteki kutunun dışında, sağdaki sistem kendi sınıfındadır, ama daha küçük olanda değildir.
:::

Resimde dönme @thm:wmx-eigenfunctions gereğince zayıf karıştırıcı değildir, Chacon dönüşümü de @thm:wmx-chacon gereğince karıştırıcı değildir. Sabit negatif eğrilikli kompakt bir yüzey üzerindeki horosikl akışının $1$ anındaki dönüşümü karıştırıcıdır [@marcus1978] ve entropisi $0$'dır [@paternain2006, Kısım 1]. Demek ki @thm:orn-rokhlin-sinai gereğince bir K-otomorfizma değildir.

::: check chk:orn-k
1. İrrasyonel bir dönme bir K-otomorfizma mıdır?
2. $T$, bir Bernoulli kaydırması ile irrasyonel bir dönmenin çarpımı olsun. $\mathcal{P}(T)$ içinde ölçüsü $\frac12$ olan bir küme söyleyin.
3. $\mathcal{B}$'de ölçüsü $\frac12$ olan bir küme bulunsun. $\mathcal{K} = \mathcal{B}$ için üç özellikten hangisi sağlanmaz?
:::
