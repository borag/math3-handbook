---
title: Bir involüsyon olarak içerme ve dışlama
source: content/D2-combinatorics/01-involutions/03-invol-inclusion-exclusion.md
source_hash: "1a792257"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1, içerme ve dışlama ilkesini formülün her elemanı kaç kez saydığını sayarak ispatladı ve sadeleşmeyi binom teoremi yaptı (@thm:inclusion-exclusion). D1, ispatın sonunda kümeleri ikişer ikişer eşlemenin binom teoreminin yerini alabileceğini belirtti. Bu kısım o notu, tek bir işaretli küme üzerinde tek bir işaret değiştiren involüsyona dönüştürür. Aynı involüsyon sonra düzensiz sıralamaları ve örten fonksiyonları sayar, binom ters çevirmesinin arkasındaki özdeşliği de ispatlar.

## Bütün formül için tek bir işaretli küme

$U$ sonlu bir küme olsun ve $A_1, \dots, A_n \subseteq U$ olsun. D1'deki gibi $A_J = \bigcap_{i \in J} A_i$ ve $A_\varnothing = U$ alın. $x \in U$ için $P(x) = \{ i : x \in A_i \}$, $x$'in özelliklerinin kümesi olsun.

::: proposition prop:invol-inclusion-exclusion (Bir involüsyonla içerme ve dışlama) {lean="none: this library has only the value of the signed sum, not the involution"}
$\Omega$, $x \in U$ ve $T \subseteq P(x)$ olan $(x, T)$ ikililerinin kümesi olsun ve işaret $(-1)^{\lvert T \rvert}$ olsun. Şu dönüşüm
$$ \iota(x, T) = \begin{cases} (x, T \triangle \{\min P(x)\}) & \text{eğer } P(x) \neq \varnothing , \\ (x, T) & \text{eğer } P(x) = \varnothing \end{cases} $$
$\Omega$ üzerinde işaret değiştiren bir involüsyondur. Sabit noktaları, $x$'in hiçbir $A_i$ içinde olmadığı $(x, \varnothing)$ ikilileridir ve
$$ \Bigl\lvert U \setminus \bigcup_{i=1}^n A_i \Bigr\rvert = \sum_{J \subseteq [n]} (-1)^{\lvert J \rvert} \lvert A_J \rvert . $$
:::

::: proof
$(x, T)$ ikilisi, ancak ve ancak $x \in A_T$ olduğunda $\Omega$ içindedir. Bu yüzden her $J \subseteq [n]$ için $T = J$ olan ikililer $A_J$ kümesinin elemanlarıdır ve $\Omega$ kümesinin işaretli toplamı sağ taraftır. Dönüşüm $x$'i korur, dolayısıyla $P(x)$'i ve onun en küçük elemanı $i_0$'ı da korur. $T \triangle \{i_0\}$ kümesi yine $P(x)$ kümesinin bir alt kümesidir. $i_0$'ı iki kez ekleyip çıkarmak $T$'yi geri verir, bu yüzden $\iota$ bir involüsyondur ve sabit noktaların dışında $\lvert T \rvert$ değerini bir değiştirir. $P(x) \neq \varnothing$ ise $(x, T)$ sabit değildir. $P(x) = \varnothing$ ise tek seçenek $T = \varnothing$ olur. Dolayısıyla sabit noktalar, $P(x) = \varnothing$ olan $(x, \varnothing)$ ikilileridir, hepsi pozitiftir ve @thm:invol-signed-sum formülü verir.
:::

İspat, @sec:invol-signed-sets kısmındaki örüntüyü kullanır. $x$ elemanı bir yer, yani en küçük özelliğini belirler ve involüsyon $T$'yi o yerde değiştirir. Yer yalnızca $x$'e bağlı olduğundan, $T$'yi değiştirmek yeri oynatmaz. @fig:invol-toggle içindeki resim üç eleman için ikilileri gösterir.

::: figure fig:invol-toggle {fig=d2-invol-toggle width=0.95}
Bir $x$ elemanı için $(x, T)$ ikilileri, $P(x)$ kümesinin içerme ile sıralanmış $T$ alt kümeleri olarak çizilmiştir. Solda: $x$'in hiçbir özelliği yoktur ve $(x, \varnothing)$ bir sabit noktadır. Ortada: $P(x) = \{2, 3\}$ ve 2'nin ekle-çıkar dönüşümü dört kümeyi renkli ayrıtlar boyunca eşler. Sağda: $P(x) = \{1, 2, 3\}$ ve 1'in ekle-çıkar dönüşümü sekiz kümeyi küpün dört renkli ayrıtı boyunca eşler.
:::

Bu ispatı D1'in ispatıyla karşılaştırın. D1 önce $x$ üzerinden topladı ve her iç toplamı $\sum_{T \subseteq P(x)} (-1)^{\lvert T \rvert} = (1 - 1)^{\lvert P(x) \rvert}$ diye hesapladı. İnvolüsyon bütün $\Omega$ üzerinde bir anda çalışır ve hesap gerektirmez. [Ağırlıklı]{.idx} biçimi de bedavaya verir. Her $x$'e bir $w(x)$ ağırlığı ve her $(x, T)$ ikilisine $w(x)$ ağırlığını verin. İnvolüsyon $x$'i koruduğu için ağırlığı da korur ve
$$ \sum_{x \in U,\ P(x) = \varnothing} y^{w(x)} = \sum_{J \subseteq [n]} (-1)^{\lvert J \rvert} \sum_{x \in A_J} y^{w(x)} . $$ {#eq:invol-weighted-ie}

## Düzensiz sıralamalar ve örten fonksiyonlar yeniden

Çoğu kullanımda $x$ elemanlarının kendileri birer yapıdır ve $T$, yapının bozuk olduğu yerlerden seçilmiş bir kümedir. $[n]$ kümesinin bir [[derangement|düzensiz sıralama]]sı, sabit noktası olmayan bir permütasyondur. Sayıları $D_n$, @eq:ie-derangements ile verilir.

::: proposition prop:invol-derangement-involution (Bir involüsyonla düzensiz sıralamalar) {lean="none: this library has only the formula for the number of derangements, not the involution"}
$\Omega_n$, $\sigma$ bir $[n]$ permütasyonu ve $T$ de $\sigma$'nın sabit noktalarından oluşan bir küme olmak üzere $(\sigma, T)$ ikililerinin kümesi olsun ve işaret $(-1)^{\lvert T \rvert}$ olsun. $\sigma$'nın en küçük sabit noktasını $T$ içinde ekleyip çıkarmak işaret değiştiren bir involüsyondur ve bu involüsyonun sabit noktaları, $\sigma$ bir düzensiz sıralama olan $(\sigma, \varnothing)$ ikilileridir. Bu yüzden
$$ D_n = \sum_{k=0}^{n} (-1)^k \binom{n}{k} (n - k)! . $$
:::

::: proof
Bu, $U$ kümesi $[n]$ permütasyonları ve $A_i$ kümesi $i$'yi sabit bırakan permütasyonlar olarak alındığında @prop:invol-inclusion-exclusion önermesinin ta kendisidir. $\lvert T \rvert = k$ olan ikilileri saymak için $T$ kümesini $\binom{n}{k}$ yolla seçin, sonra $T$'nin her noktasını sabit bırakan bir permütasyon seçin; bu, diğer $n - k$ noktanın bir permütasyonudur.
:::

$n = 3$ için işaretli toplam $6 - 3 \cdot 2 + 3 \cdot 1 - 1 = 2$ olur ve iki düzensiz sıralama $231$ ve $312$'dir. $\Omega_3$ içindeki 16 ikiliden 14'ünü involüsyon yedi çift olarak eşler. Örneğin birim permütasyonun sabit noktaları $1, 2, 3$'tür ve involüsyon her $T$ için $(123, T)$ ile $(123, T \triangle \{1\})$ ikililerini eşler.

[[surjection-count|Örten fonksiyonlar]] da aynı biçimde sayılır. $\Omega$, $f: [n] \to [k]$ bir dönüşüm ve $T$ de $f$'nin almadığı değerlerin bir kümesi olmak üzere $(f, T)$ ikililerinin kümesi olsun. $f$'nin almadığı en küçük değeri ekleyip çıkarmak işaret değiştiren bir involüsyondur ve sabit noktaları örten fonksiyonlardır. $\lvert T \rvert = j$ olan $\binom{k}{j}(k - j)^n$ ikili vardır ve bu @eq:ie-surjections formülünü verir.

## Binom ters çevirmesinin arkasındaki özdeşlik

Tek bir involüsyon, matrisler için bir özdeşliği de ispatlayabilir.

::: example
$0 \le m \le n$ için
$$ \sum_{k=m}^{n} (-1)^{k - m} \binom{n}{k} \binom{k}{m} = [m = n] , $$ {#eq:invol-binomial-inverse}
burada $[m = n]$, $m = n$ ise 1, değilse 0'dır. Sol taraf, $M \subseteq K \subseteq [n]$ ve $\lvert M \rvert = m$ olan $(K, M)$ ikililerinin $(-1)^{\lvert K \rvert - m}$ işaretiyle işaretli toplamıdır. $M \neq [n]$ ise $i$, $[n] \setminus M$ kümesinin en küçük elemanı olsun ve $i$'yi $K$ içinde ekleyip çıkarın. $M$ kümesi değişmez, dolayısıyla $i$ de değişmez ve işaret tersine döner. Olası tek sabit nokta $K = M = [n]$ ikilisidir ve bu ikili ancak ve ancak $m = n$ ise vardır.
:::

Matris biçiminde @eq:invol-binomial-inverse, satırları ve sütunları $0, 1, \dots, N$ olan $\bigl(\binom{n}{k}\bigr)$ ve $\bigl((-1)^{n-k}\binom{n}{k}\bigr)$ alt üçgen matrislerinin birbirinin tersi olduğunu söyler. Yani her $n$ için $b_n = \sum_k \binom{n}{k} a_k$ ise $a_n = \sum_k (-1)^{n-k} \binom{n}{k} b_k$ olur. Buna [binom ters çevirmesi]{.idx} denir. Örneğin $n! = \sum_k \binom{n}{k} D_k$ olur, çünkü bir permütasyon, bir sabit noktalar kümesiyle geri kalan noktaların bir düzensiz sıralamasından oluşur. Binom ters çevirmesi bunu yeniden @prop:invol-derangement-involution önermesinin formülüne çevirir. Bölüm 9, bu ters çevirmeyi $[n]$ kümesinin alt kümelerinden herhangi bir sonlu kısmi sıralı kümeye genişletir.

::: check chk:invol-inclusion-exclusion
1. $\Omega_3$ içinde $\sigma = 132$ olan $(\sigma, T)$ ikililerini sıralayın ve @prop:invol-derangement-involution içindeki involüsyonla her birinin eşini bulun.
2. @eq:invol-binomial-inverse özdeşliğini $n = 3$ ve $m = 1$ için toplamı hesaplayarak kontrol edin.
:::
