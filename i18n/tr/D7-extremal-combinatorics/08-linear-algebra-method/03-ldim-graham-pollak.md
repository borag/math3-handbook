---
title: Graham ve Pollak teoremi
source: content/D7-extremal-combinatorics/08-linear-algebra-method/03-ldim-graham-pollak.md
source_hash: "04449b7b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir tam çizgeyi iki parçalı parçalara ayırmak

$K_n$'nin 1 köşesindeki bütün ayrıtlarını alın. Bunlar, kenarları $\{1\}$ ve $\{2, \dots, n\}$ olan bir [[complete-bipartite-graph|tam iki parçalı çizge]] oluşturur. Bunları çıkarın ve 2 köşesinde kalan bütün ayrıtları alın. $n - 1$ adımdan sonra hiç ayrıt kalmaz. Demek ki $K_n$'nin ayrıtları $n - 1$ yıldıza ayrılır. Kenarlar daha büyük de olabilir. İlk parça her kenarda köşelerin yarısını kullanabilir ve o zaman bütün ayrıtların yaklaşık yarısını içerir. $n - 1$'den az parçayla bitirebilir miyiz?

Burada $K_n$'nin bir *bikliği*, köşelerden oluşan, ayrık ve boş olmayan iki $X$ ve $Y$ kümesiyle verilir ve bunların arasındaki $\lvert X \rvert \lvert Y \rvert$ ayrıtın hepsini içerir. $K_n$'nin bikliklere bir *ayrışımı*, $K_n$'nin her ayrıtı bunların tek birinde olacak şekilde bir $(X_1, Y_1), \dots, (X_m, Y_m)$ listesidir. @fig:ldim-graham-pollak, $K_5$'in iki ayrışımını gösteriyor.

::: figure fig:ldim-graham-pollak {fig=d7-ldim-graham-pollak width=1}
$K_5$'in dört bikliğe iki ayrışımı. Her resim bir bikliği renkli gösterir ve bir satırdaki dört resim birlikte her ayrıtı bir kez içerir. Üstte: $4, 3, 2, 1$ ayrıtlı dört yıldız. Altta: $\{1, 2\}$ ile $\{3, 4, 5\}$ arasındaki $K_{2,3}$, $12$ ayrıtı, 3'ten $\{4, 5\}$ kümesine giden yıldız ve $45$ ayrıtı. İkincisi daha büyük bir parçayla başlar ama parça sayısını azaltmaz.
:::

Demek ki bir tam çizgenin farklı ayrışımları vardır. $n \ge 2$ köşeli bir $V$ kümesi bir biklikle iki parçaya kesilebilir, sonra her parça yeniden kesilebilir. Bu her zaman $n - 1$ parça verir, çünkü her kesme $V$'nin parçalarının sayısını bir artırır ve bu sayı 1'den $n$'ye çıkar. Kesmelerden gelmeyen başka ayrışımlar da vardır.

::: example ex:ldim-k4 (Kesmelerden gelmeyen üç yıldız)
$1, 2, 3, 4$ köşelerini ve her biri iki ayrıtlı üç yıldızı alın: 1'den $\{2, 3\}$ kümesine, 2'den $\{3, 4\}$ kümesine ve 4'ten $\{1, 3\}$ kümesine. Bunların ayrıtları önce $12, 13$, sonra $23, 24$, sonra $14, 34$'tür. $K_4$'ün altı ayrıtının her biri bir kez geçer. Hiçbir yıldız, $\{1, 2, 3, 4\}$ kümesinin iki parçası arasındaki bütün ayrıtları içermez, bu yüzden bu ayrışım bir kesmeyle başlamaz. Onun da $3 = n - 1$ parçası vardır.
:::

::: theorem thm:ldim-graham-pollak (Graham-Pollak)
$n \ge 2$ olsun. $K_n$'nin bikliklere bir ayrışımının en az $n - 1$ üyesi vardır ve tam $n - 1$ üyeli bir ayrışım vardır.
:::

Bu teoreme **Graham-Pollak teoremi** (Graham-Pollak theorem) denir [@grahampollak1971]. Aşağıdaki ispat Tverberg'e aittir [@tverberg1982]. Bu ispat çizgeyi ikinci dereceden bir polinom olarak yazar.

::: proof
Yukarıdaki yıldızlar $n - 1$ üye verir. Alt sınır için $(X_1, Y_1), \dots, (X_m, Y_m)$, köşeleri $1, \dots, n$ olan $K_n$'nin bir ayrışımı olsun. Her $i$ köşesine bir $x_i$ gerçek sayısı verin. Her $i < j$ ikilisi tek bir bikliktedir, bu yüzden şu eşitlik geçerlidir:

$$ \sum_{i < j} x_i x_j = \sum_{k=1}^{m} \Bigl( \sum_{i \in X_k} x_i \Bigr) \Bigl( \sum_{j \in Y_k} x_j \Bigr) \quad \text{her vektör için: } x \in \mathbb{R}^n . $$ {#eq:ldim-tverberg}

$m \le n - 2$ olduğunu varsayalım. Şu doğrusal denklemlere bakın:

$$ \sum_{i \in X_k} x_i = 0 \quad (k = 1, \dots, m), \qquad x_1 + \dots + x_n = 0 . $$

Bunlar $n$ bilinmeyenli $m + 1 \le n - 1$ denklemdir ve sağ tarafları 0'dır. @cor:more-unknowns gereğince bir $x \ne 0$ gerçek çözümü vardır. Bu $x$ için @eq:ldim-tverberg eşitliğinin sağ tarafı 0'dır. Buradan şunu elde ederiz:

$$ 0 = \Bigl( \sum_i x_i \Bigr)^2 = \sum_i x_i^2 + 2 \sum_{i < j} x_i x_j = \sum_i x_i^2 . $$

Gerçek sayıların karelerinin bir toplamı 0 ise bu sayıların hepsi 0'dır. Bu, $x \ne 0$ ile çelişir. Demek ki $m \ge n - 1$.
:::

İspat denklemleri sayar, bu yüzden her biklik için bir denklem yeterlidir. Yalnızca $X_k$ kenarını kullanır. Son adım sıralı bir cisim gerektirir: $\mathbb{F}_2$ üzerinde sıfırdan farklı bir vektör için $\sum x_i^2 = 0$ olabilir.

::: pitfall pit:ldim-odd-cover (Tek bir kez olması gerekir)
Her ayrıtın tek bir biklikte değil, tek sayıda biklikte olması gerektiğini varsayalım. O zaman @eq:ldim-tverberg yalnızca modulo 2 geçerlidir ve $n - 1$ sınırı geçerli olmaz. @exr:ldim-odd-cover alıştırmasının gösterdiği gibi, $K_8$'in sekiz köşesi bu şekilde 4 biklikle örtülebilir. Her ayrıtın en az bir biklikte olması gerekiyorsa, $\lceil \log_2 n \rceil$ biklik yeterlidir. Köşeleri 0 ve 1'lerden oluşan kelimeler olarak yazın ve $k$ bikliği, $k$ konumunda farklı olan kelimeleri birleştirsin.
:::

Teoremin ifadesinde yalnızca doğal sayılar vardır, ama en iyi bilinen kısa ispatlar doğrusal cebir kullanır. Graham ve Pollak bu soruya telefon ağlarından ulaştı. Bir çizgenin her köşesine, iki köşenin uzaklığı iki adresten okunabilecek şekilde bir adres vermek istiyorlardı. $K_n$ için $m$ harfli böyle adresler, $m$ biklik ile aynı şeydir.

İspatın matris biçimi de yararlıdır. $A$, her $i \ne j$ ikilisi için 1 ve köşegende 0 olan matris olsun, yani $A = J - I$. Her $k$ bikliği, $i \in X_k$ ve $j \in Y_k$ ise $(i, j)$ konumunda 1 olan bir $B_k$ matrisi verir. Bu matrisin rankı 1'dir. $A = \sum_k (B_k + B_k^{\mathsf T})$ olur ve bu, rankı 1 olan $2m$ matrisin toplamıdır. Bu yalnızca $2m \ge \operatorname{rank} A = n$, yani $m \ge n/2$ verir. Eksik olan 2 çarpanı karelerden gelir. Özdeğerler cinsinden, $A$'nın katlılığı $n - 1$ olan $-1$ özdeğeri vardır ve her $B_k + B_k^{\mathsf T}$ matrisinin yalnızca bir negatif özdeğeri vardır. Başka çizgelere genişleyen biçim, özdeğer biçimidir.

::: check chk:ldim-graham-pollak
1. İspatta $x_1 + \dots + x_n = 0$ denklemini neden ekliyoruz?
2. $K_{10}$'un bir ayrışımı, her kenarında 5 köşe olan bir biklikle başlıyor. Bu ayrışımın toplamda en az kaç parçası olmalıdır?
3. $\sum_i x_i = 0$ ve $\sum_i x_i^2 = 0$ koşullarını sağlayan, sıfırdan farklı bir $x \in \mathbb{F}_2^3$ vektörü verin.
:::
