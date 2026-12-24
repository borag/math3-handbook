---
title: Bağımsız denemeler
source: content/P1-probability/02-conditional-probability/04-cp-trials.md
source_hash: "1a9b3adc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kumarbaz, rulet çarkının art arda on kez kırmızı verdiğini izliyor ve “sıra siyaha geldi” diye siyaha oynuyor. Çarkın modelimiz, dönüşlerin bağımsız olduğunu söyler. O zaman on kırmızı hiçbir şeyi değiştirmez ve siyahın olasılığı ilk dönüştekiyle aynıdır. Bunu kesin hâle getirmek için, sonsuz sayıda dönüşün hepsinin bağımsız olduğu bir modele ihtiyacımız var. Bölüm 1 yazı tura atma için böyle bir modelle tanışmıştı. Bu kısım, bu modelde bağımsızlığın ne demek olduğunu söyler ve onunla hesap yapar.

## Model {#sec:cp-coin-model}

$0 < p < 1$ olacak şekilde bir $p$ sayısı seçin. Bu, tura gelme olasılığıdır. Bir sonuç, sıfırlardan ve birlerden oluşan sonsuz bir $\omega = (\omega_1, \omega_2, \dots)$ dizisidir. Burada $\omega_n = 1$, $n$'inci atışta tura gelmesi demektir. Yani $\Omega = \{0, 1\}^{\mathbb{N}_{\ge 1}}$, bu tür bütün dizilerin kümesidir. Sıfırlardan ve birlerden oluşan sonlu bir $a_1 a_2 \dots a_n$ kelimesi için
$$[a_1 \dots a_n] = \{\omega \in \Omega : \omega_1 = a_1, \dots, \omega_n = a_n\}$$
kümesi, bu kelimeyle başlayan sonuçları içerir. İlk $n$ atış kelimeyi verir, gerisi serbesttir. Atışlar bağımsızsa bu kümenin olasılığı şu olmalıdır:
$$\mathbb{P}([a_1 \dots a_n]) = p^{k} (1 - p)^{n - k}, \quad \text{burada } k = a_1 + \dots + a_n \text{ tura sayısıdır.}$$

::: theorem thm:cp-coin-tossing (Sonsuz yazı tura atma modeli)
$\mathcal{F}$, bütün $[a_1 \dots a_n]$ kümelerini içeren, $\Omega = \{0, 1\}^{\mathbb{N}_{\ge 1}}$ üzerindeki en küçük σ-cebir olsun. $(\Omega, \mathcal{F})$ üzerinde öyle tek bir $\mathbb{P}$ olasılık ölçüsü vardır ki her sonlu kelime için $\mathbb{P}([a_1 \dots a_n]) = p^k (1 - p)^{n - k}$ olur. Bu uzayda $n = 1, 2, \dots$ için $H_n = \{\omega : \omega_n = 1\}$ olayları karşılıklı bağımsızdır ve $\mathbb{P}(H_n) = p$ olur.
:::

::: lean thm:cp-coin-tossing
:::

$\mathbb{P}$'nin varlığı ve tekliği, Bölüm 1'deki $[0, 1]$ üzerindeki düzgün olasılığın varlığıyla aynı türden bir önermedir ve N6'da aynı yolla ispatlanır. Teoremin ikinci iddiasını birincisinden ispatlayalım.

::: proof
$\mathbb{P}$'nin varlığını ve tekliğini N6'dan alırız. $H_n$ olayı, $2^{n-1}$ tane $[a_1 \dots a_{n-1} 1]$ kümesinin ayrık birleşimidir. $a_1, \dots, a_{n-1}$ arasında $k$ tura bulunan kümenin olasılığı $p^{k+1} (1-p)^{n-1-k}$'dir ve böyle $\binom{n-1}{k}$ kelime vardır. Bu yüzden binom teoremi şunu verir:
$$\mathbb{P}(H_n) = p \sum_{k=0}^{n-1} \binom{n-1}{k} p^k (1-p)^{n-1-k} = p \, (p + 1 - p)^{n-1} = p.$$
Şimdi $n_1 < n_2 < \dots < n_m$ sonlu sayıda atış olsun. $H_{n_1} \cap \dots \cap H_{n_m}$ olayı, ilk $n_m$ harfin $m$ yerini 1'e sabitler ve diğer $n_m - m$ yeri serbest bırakır. İçindeki $n_m$ uzunluklu kelimelerin olasılıklarını aynı biçimde toplayın: her serbest yer $p + (1 - p) = 1$ çarpanı, her sabit yer $p$ çarpanı getirir. Böylece $\mathbb{P}(H_{n_1} \cap \dots \cap H_{n_m}) = p^m = \mathbb{P}(H_{n_1}) \cdots \mathbb{P}(H_{n_m})$ olur.
:::

@prop:cp-independent-complements gereğince $T_n = H_n^c$ yazıları da, farklı atışlardaki tura ve yazıların her karışımı da karşılıklı bağımsızdır. Yani bu modelde kumarbaz yanılıyor: her $a_1 \dots a_{10}$ kelimesi için
$$\mathbb{P}(H_{11} \mid [a_1 \dots a_{10}]) = \frac{p^{k+1} (1-p)^{10-k}}{p^k (1-p)^{10-k}} = p.$$
Geçmiş atışlar bir sonrakini değiştirmez.

## İlk tura için beklemek {#sec:cp-first-head}

$W_n$, “ilk tura $n$'inci atışta gelir” olayı olsun, yani $T_1 \cap \dots \cap T_{n-1} \cap H_n$. Bağımsızlıktan şu bulunur:
$$\mathbb{P}(W_n) = (1 - p)^{n-1} p.$$
$W_1, W_2, \dots$ olayları ayrıktır ve geometrik seriye göre $\sum_{n \ge 1} (1-p)^{n-1} p = p/(1 - (1 - p)) = 1$ olur. Yani 1 olasılıkla bir atışta tura gelir. Buna öbür taraftan da bakabiliriz. “Hiç tura gelmez” olayı, olasılıkları $(1 - p)^n$ olan küçülen $T_1 \cap \dots \cap T_n$ olaylarının kesişimidir. Olasılığın yukarıdan sürekliliği (Bölüm 1) şunu verir:
$$\mathbb{P}(\text{hiç tura gelmemesi}) = \lim_{n \to \infty} (1 - p)^n = 0.$$

::: example ex:cp-taking-turns (Sırayla atmak)
Ayşe ve Eren, $\mathbb{P}(\text{tura}) = p$ olan bir madenî parayı sırayla atıyor. Önce Ayşe atıyor ve ilk tura atan kazanıyor. Ayşe, ilk tura tek numaralı bir atışta gelirse kazanır. Bu yüzden şu eşitlik geçerlidir:
$$\mathbb{P}(\text{Ayşe kazanır}) = \sum_{j=0}^{\infty} \mathbb{P}(W_{2j+1}) = \sum_{j=0}^{\infty} (1-p)^{2j} p = \frac{p}{1 - (1 - p)^2} = \frac{1}{2 - p}.$$
Hilesiz bir madenî para için Ayşe $2/3$ olasılıkla kazanır. İlk atmak büyük bir avantajdır. $p$, $0$'a doğru azaldıkça oyun uzar, Ayşe'nin kazanma şansı $1/2$'ye doğru azalır ve ilk atmanın avantajı 0'a iner.
:::

## Başka denemeler {#sec:cp-other-trials}

Modelde iki sonuç olması gerekmez. Tekrar tekrar atılan bir zarı, rastgele yazılan harfleri ya da bir deneyde yer alan ve her birinin iyileşme şansı aynı olan hastaları düşünün. Bunların her biri, sonuçların sonsuz dizilerinin kümesi üzerinde aynı biçimde kurulan bağımsız denemeler dizisidir. Bundan sonra böyle modelleri kullanırız ve varlığı N6'dan alırız.

::: example ex:cp-first-double-six (İlk çift altı)
İki zarı tekrar tekrar atın. Çift altının olasılığı her atışta $1/36$'dır ve atışlar bağımsızdır. İlk $n$ atışta hiç çift altı gelmemesinin olasılığı $(35/36)^n$'dir. Bu olasılık ilk kez $n = 25$ için $1/2$'nin altına iner: $(35/36)^{24} \approx 0.509$ ve $(35/36)^{25} \approx 0.494$. Yani 25 atış, çift altı için yarıdan iyi bir şans verir. Pascal'ın çağındaki bir kumarbazın sorduğu bu soru, olasılık teorisinin doğmasına yardım etti.
:::

::: pitfall
“Sıra siyaha geldi” düşüncesi kumarbaz yanılgısıdır. Bağımsız denemeler modelinde geçmiş geleceği değiştirmez. Gerçek bir çarkın kırmızıyı yarıdan çok daha sık verdiğini varsayın. O zaman doğru sonuç, modelin yanlış olabileceğidir, örneğin çarkın yanlı olabileceğidir. Bu durumda kırmızı daha olasıdır, daha az olası değil.
:::

::: check chk:cp-trials
1. Hilesiz bir madenî para atılıyor. İlk turanın 4'üncü atışta gelme olasılığını bulun.
2. Hilesiz bir zar, ilk altı gelene kadar atılıyor. 6'dan fazla atış gerekmesinin olasılığını bulun.
3. @ex:cp-taking-turns içindeki oyunu para yerine hilesiz bir zarla oynayın (ilk altıyı atan kazanır). İlk oyuncunun kazanma olasılığını bulun.
:::
