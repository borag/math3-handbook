---
title: Sonlu model neden yetmez
source: content/P1-probability/01-probability-spaces/02-ps-beyond-finite.md
source_hash: "d67716ac"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Üç deney, sonlu modelin nerede durduğunu gösterir. Her birini anlatmak kolaydır ve her biri yeni bir kural ister.

## İlk turaya kadar atış

Hilesiz bir madenî parayı ilk tura gelene kadar atın. Sonuç, ilk turanın geldiği atışın $n$ numarasıdır, yani $\Omega = \{1, 2, 3, \ldots\}$. İlk tura, ilk $n - 1$ atış yazı ve $n$'inci atış tura geldiğinde $n$'inci atışta gelir. $n$ atışlık sonlu modelde bu sonuç, $n - 1$ tane $T$ harfi taşıyan $T \cdots T H$ kelimesidir ve olasılığı $2^{-n}$'dir. O hâlde şunu isteriz:
$$ \mathbb{P}(\{n\}) = 2^{-n} \quad \text{şu değerler için: } n = 1, 2, 3, \ldots $$
Bu sayıların toplamı, analiz dersindeki geometrik seriden 1'dir: $\frac12 + \frac14 + \frac18 + \cdots = 1$.

Şimdi şunu sorun: ilk turanın çift numaralı bir atışta gelme olasılığı nedir? Olay $E = \{2, 4, 6, \ldots\}$'dir ve bu olay, ayrık $\{2\}, \{4\}, \{6\}, \ldots$ olaylarının sonsuz bir birleşimidir. Doğal cevap toplamdır:
$$ \mathbb{P}(E) = \frac14 + \frac{1}{16} + \frac{1}{64} + \cdots = \frac{1/4}{1 - 1/4} = \frac13 . $$
İki küme için “ayrık bir birleşimin olasılığı toplamdır” kuralı, tümevarımla sonlu sayıda küme için de geçerlidir. Sonsuz sayıda küme hakkında ise hiçbir şey söylemez. Bu yüzden modelin, sayılabilir çoklukta ayrık olay için kuralı bir aksiyom olarak alması gerekir. Bu, @sec:ps-axioms kısmındaki sayılabilir toplamsallık aksiyomudur.

## Sonsuz sayıda atış

Hilesiz bir madenî parayı sonsuz kez atın. Bir sonuç, $HTTHHTH\ldots$ gibi harflerden oluşan sonsuz bir dizidir, yani $\Omega = \{H, T\}^{\mathbb{N}}$. @fig:ps-coin-tree, $\Omega$'yı sonsuz bir ikili ağaç olarak çiziyor: her atış her dalı ikiye ayırır ve bir sonuç, sonsuza kadar inen bir yoldur.

::: figure fig:ps-coin-tree {fig=p1-coin-tree-infinite width=0.85}
Sonsuz bir yazı tura dizisinin ilk dört atışı, ikili bir ağaç olarak. Her düzey bir atıştır ve her dal $H$ ile $T$ olarak ayrılır. $TTHT$ yolu vurgu renginde çizilmiştir. Uzunluğu 4 olan 16 yolun her birinin olasılığı $\frac{1}{16}$'dır ve sonsuz bir yol, her uzunluktaki yolların içinde yer alır.
:::

Bu $\Omega$ sayılamazdır. İspat, $\mathbb{R}$'nin sayılamaz olduğunu gösteren köşegen yöntemidir (@thm:reals-uncountable). $\omega^{(1)}, \omega^{(2)}, \ldots$ dizilerden oluşan bir liste olsun. $k$'inci harfi $\omega^{(k)}$'nın $k$'inci harfinden farklı olan $\eta$ dizisini kurun. O zaman $\eta$, her $\omega^{(k)}$'dan $k$'inci yerde ayrılır, dolayısıyla $\eta$ listede yoktur.

Verilen tek bir $\omega$ sonucunun olasılığı nedir? $\omega$ sonucu, “ilk $n$ atış $\omega$ ile aynıdır” olayının içindedir ve bu olayın olasılığı $2^{-n}$'dir. Yani her $n$ için $\mathbb{P}(\{\omega\}) \le 2^{-n}$ olur ve bu yüzden $\mathbb{P}(\{\omega\}) = 0$'dır. Her sonucun olasılığı 0'dır ama yine de bir sonuç gerçekleşir. Demek ki bir olayın olasılığı, sonuçlarının olasılıklarının toplamı olamaz. Ağırlıkları toplayan sonlu tarif burada tamamen çöker.

## Kare bir tahtaya dart

Birim kare $\Omega = [0, 1] \times [0, 1]$ üzerine, hiçbir bölge tercih edilmeyecek biçimde bir dart atın. Adil bir model, bir $D$ bölgesinin olasılığının onun alanı olduğunu söyler. @fig:ps-dart içinde bölge yarıçapı $0.3$ olan bir disktir ve alanı $\pi \cdot 0.09 \approx 0.28$'dir. Resimdeki, simülasyonla atılmış 400 dartın 105'i bu diske düşer, yani oran yaklaşık $0.26$'dır.

::: figure fig:ps-dart {fig=p1-dart-board width=0.9}
Birim karede düzgün dağılmış bir nokta. (a) 400 rastgele dart; $D$ diskinin olasılığı onun alanıdır, yaklaşık $0.28$, ve dartların yaklaşık o kadarı $D$ içine düşer. (b) Tek bir $\omega$ noktası, kenarı $\varepsilon$ olan küçük bir karenin içindedir, bu yüzden her $\varepsilon > 0$ için olasılığı en çok $\varepsilon^2$'dir ve bu olasılık 0'dır.
:::

Yine her bir noktanın olasılığı 0'dır: bir $\omega$ noktası, kenarı $\varepsilon$, alanı $\varepsilon^2$ olan bir karenin içindedir ve $\varepsilon$ istediğimiz kadar küçük olabilir. Ama bir diskin alanı pozitiftir. Olasılık noktalar üzerinde değil, bölgeler üzerinde yaşar.

## Örneklerin öğrettikleri

Üç örnek üç ders verir.

1. Yalnızca iki olay için değil, sayılabilir çoklukta ayrık olay için toplamsallığa ihtiyacımız var.
2. Sayılamaz bir $\Omega$ üzerinde bir olayın olasılığı, sonuçları üzerinden alınan bir toplam değildir. Doğrudan, kümeler üzerinde tanımlı bir fonksiyon olarak verilmelidir.
3. “Alan” gibi bir fonksiyon, diskler, dikdörtgenler ve bunlardan kurduğumuz kümeler üzerinde iyi çalışır. @sec:ps-vitali, böyle bir fonksiyonun, $[0, 1)$ üzerindeki uzunluk için bile, bütün alt kümeler üzerinde çalışamayacağını gösterir.

Bu yüzden model, $\Omega$'nın alt kümelerinden oluşan bir aileye olasılık verir ve bu ailenin kullandığımız işlemler altında, yani tümleyen ve sayılabilir birleşim altında kapalı olması gerekir. Sonraki kısım bunu kesinleştirir.

::: example ex:ps-never-head (Hiç tura gelmeme olasılığı)
Sonsuz atışta $N$, “hiçbir atışta tura gelmez” olayı olsun. Bu olay, olasılığı $2^{-n}$ olan “ilk $n$ atışın hepsi yazıdır” olayının içindedir. Yani her $n$ için $\mathbb{P}(N) \le 2^{-n}$ ve $\mathbb{P}(N) = 0$'dır. $N$ olayı boş değildir: $TTT\ldots$ dizisi onun içindedir. Demek ki olasılığı 0 olan bir olay, ilke olarak gerçekleşebilir.
:::

::: pitfall pit:ps-zero-impossible (Olasılık 0, imkânsız demek değildir)
Pozitif ağırlıklı sonlu bir modelde $\mathbb{P}(A) = 0$, $A = \varnothing$ demektir. Dart modelinde her noktanın olasılığı 0'dır ve dart yine de bir noktaya düşer. Yani $\Omega$ sonsuz olduğunda “olasılık 0” ile “imkânsız” farklı şeylerdir. Aynı biçimde, olasılık 1 “kesin” demek değildir: “hemen hemen kesin” deriz.
:::

::: check chk:ps-beyond-finite
1. $2^{-n}$ ağırlıklarıyla, ilk turanın 3'üncü atıştan sonra gelme olasılığı nedir?
2. Dart modelinde $\mathbb{P}(A)$ neden $\sum_{\omega \in A} \mathbb{P}(\{\omega\})$ olarak tanımlanamaz?
3. Dart modelinde dartın $\{(x, x) : 0 \le x \le 1\}$ köşegenine düşme olasılığı nedir? Küçük dikdörtgenlerle bir gerekçe verin.
:::
