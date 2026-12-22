---
title: Sonlu olasılık uzayları
source: content/D1-discrete-mathematics/15-probability/01-finite-spaces.md
source_hash: "69d09954"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Rastgele bir deneyin olası sonuçlardan oluşan bir kümesi vardır ve bir olasılık, her sonucun ne kadar olası olduğunu söyler. Bu bölümde sonuçlar kümesi sonludur. O zaman bir olasılık, toplamı 1 olan ağırlıkların bir listesidir ve onunla ilgili her soru sonlu bir toplama dönüşür.

## Sonuçlar ve olaylar

Biri kırmızı, biri mavi iki zar atıyoruz. Deneyin bir sonucu, $r, b \in \{1, \dots, 6\}$ olmak üzere bir $(r, b)$ ikilisidir; bu yüzden @fig:sample-space-dice içindeki resmin gösterdiği gibi 36 olası sonuç vardır. Hilesiz zarlarda her ikilinin olasılığı $1/36$'dır.

::: definition def:finite-probability-space (Sonlu olasılık uzayı)
Sonlu ve boş olmayan bir $\Omega$ kümesi ile, her $\omega \in \Omega$ için $p(\omega) \ge 0$ olan ve aşağıdaki eşitliği sağlayan bir $p \colon \Omega \to \mathbb{R}$ fonksiyonunun oluşturduğu ikiliye **sonlu olasılık uzayı** (finite probability space) denir:

$$ \sum_{\omega \in \Omega} p(\omega) = 1 . $$

$\Omega$'nın elemanlarına sonuç, $\Omega$'ya örnek uzay, $p(\omega)$ sayısına da $\omega$ sonucunun ağırlığı denir.
:::

::: lean def:finite-probability-space
:::

::: definition def:event (Olay)
Bir $A \subseteq \Omega$ alt kümesine **olay** (event) denir. Bir olayın olasılığı, sonuçlarının ağırlıklarının toplamıdır:

$$ \mathbb{P}(A) = \sum_{\omega \in A} p(\omega) . $$
:::

::: lean def:event
:::

Deneyin sonucu $A$ içinde olduğunda $A$ olayı gerçekleşir. @fig:sample-space-dice içindeki resimde “toplam 7'dir” olayı, altı sonuçtan oluşan $\{(1, 6), (2, 5), \dots, (6, 1)\}$ kümesidir; bu yüzden olasılığı $6/36 = 1/6$'dır. Tek bir $\omega$ sonucu, $\mathbb{P}(\{\omega\}) = p(\omega)$ olan $\{\omega\}$ olayını verir.

Olayların dili kümelerin dilidir. “$A$ ya da $B$” $A \cup B$ birleşimidir, “$A$ ve $B$” $A \cap B$ kesişimidir, “$A$ değil” ise $A^c = \Omega \setminus A$ tümleyenidir. $A \cap B = \emptyset$ olduğunda, yani iki olay birlikte gerçekleşemediğinde, bu olaylara ayrık ya da bağdaşmaz olaylar denir.

## Düzgün uzay

Bütün sonuçların ağırlığı aynı olduğunda bu ağırlık $1/\lvert \Omega \rvert$'dır ve bir olayın olasılığı iki büyüklüğün oranıdır:

$$ \mathbb{P}(A) = \frac{\lvert A \rvert}{\lvert \Omega \rvert} . $$ {#eq:dp-uniform}

Bu, $\Omega$ üzerindeki düzgün uzaydır. Burada bir olasılık bir sayımdır ve Bölüm 1-5'teki araçlar onu hesaplar.

::: example ex:dp-counting (Sayarak olasılık bulmak)
1. Hilesiz bir para 10 kez atılıyor. Sonuçlar, $\{H, T\}$ üzerindeki 10 uzunluğundaki $2^{10}$ kelimedir (H tura, T yazıdır) ve hepsinin ağırlığı aynıdır. @thm:count-subsets gereğince bunların $\binom{10}{5} = 252$ tanesinde tam 5 tura gelir; bu yüzden olasılık $252/1024 \approx 0.246$'dır.
2. 52 kartlık bir desteden 5 kartlık bir el dağıtılıyor. Sonuçlar $\binom{52}{5} = 2\,598\,960$ eldir. Aynı türden beş karttan oluşan bir floş $4 \binom{13}{5} = 5148$ yolla seçilebilir; bu yüzden olasılığı yaklaşık $0.00198$'dir.
3. Bir kulübün 8 üyesi bir sıraya rastgele oturuyor. Belirli iki kişinin yan yana oturma olasılığı $2 \cdot 7! / 8! = 1/4$'tür: bu ikisini tek bir blok yapın; bu, 7 bloğun $7!$ sıralamasını verir ve ikilinin kendi içinde 2 sıralaması vardır.
:::

::: pitfall pit:dp-not-uniform (Eş olasılıklı olmayan sonuçlar)
İki zarın toplamı $2, \dots, 12$ olmak üzere 11 değer alır, ama bu değerler eş olasılıklı değildir: 2 toplamı tek bir sonuçtan, 7 toplamı altı sonuçtan gelir. İki sayımın oranını almadan önce, bir düzgün uzayın sonuçlarını saydığınızı kontrol edin. Burada düzgün uzay 11 toplam değil, @fig:sample-space-dice içindeki resimde görülen 36 ikilidir.
:::

## Olasılık kuralları

Sonlu bir uzayda olasılıkların bütün kuralları, ayrık iki kümenin birleşimi üzerindeki bir toplamın iki toplama ayrılmasından çıkar.

::: proposition prop:dp-rules (Olaylar için kurallar)
$A$ ve $B$, sonlu bir olasılık uzayında iki olay olsun.

1. $\mathbb{P}(\emptyset) = 0$, $\mathbb{P}(\Omega) = 1$ ve $0 \le \mathbb{P}(A) \le 1$.
2. $A$ ve $B$ ayrıksa $\mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B)$.
3. $\mathbb{P}(A^c) = 1 - \mathbb{P}(A)$.
4. $A \subseteq B$ ise $\mathbb{P}(A) \le \mathbb{P}(B)$.
5. $\mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B) - \mathbb{P}(A \cap B)$.
6. Birleşim sınırı: bütün $A_1, \dots, A_k$ olayları için $\mathbb{P}(A_1 \cup \dots \cup A_k) \le \mathbb{P}(A_1) + \dots + \mathbb{P}(A_k)$.
:::

::: proof
Madde 1: boş toplam 0'dır, $\Omega$ üzerindeki toplam @def:finite-probability-space gereğince 1'dir ve $A \subseteq \Omega$ üzerindeki negatif olmayan ağırlıkların toplamı 0 ile $\Omega$ üzerindeki toplam arasındadır. Madde 2: $A \cap B = \emptyset$ olduğunda $A \cup B$'nin her sonucu $A$ ile $B$'den tek birinde bulunur; bu yüzden $A \cup B$ üzerindeki toplam, $A$ üzerindeki toplam ile $B$ üzerindeki toplama ayrılır. Madde 3, birleşimi $\Omega$ olan $A$ ve $A^c$ için madde 2'dir. Madde 4: $B$, $A$ ile $B \setminus A$'nın ayrık birleşimidir ve $\mathbb{P}(B \setminus A) \ge 0$'dır.

Madde 5: $A \cup B$, $A$ ile $B \setminus A$'nın ayrık birleşimidir; $B$ de $A \cap B$ ile $B \setminus A$'nın ayrık birleşimidir. Madde 2'den $\mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B \setminus A)$ ve $\mathbb{P}(B) = \mathbb{P}(A \cap B) + \mathbb{P}(B \setminus A)$ bulunur. İkinci eşitliği birinciden çıkarın. Madde 6, $\mathbb{P}(A \cap B) \ge 0$ olduğundan $k$ üzerinde tümevarımla madde 5'ten çıkar.
:::

::: lean prop:dp-rules
:::

Madde 5, @prop:ie-two-sets önermesinin olasılık biçimidir ve @thm:inclusion-exclusion teoremindeki tam içerme ve dışlama formülü aynı ispatla olasılıklar için de geçerlidir. Birleşim sınırı zayıf görünür, ama Kısım 7 onunla bir nesnenin var olduğunun ispatlanabildiğini gösterir.

::: example ex:dp-complement (Tümleyen)
Bir zarın dört atışında en az bir kez 6 gelme olasılığı nedir? Tümleyen olay, yani hiç 6 gelmemesi, $6^4$ eş olasılıklı sonucun $5^4$ tanesinden oluşur. Bu yüzden cevap $1 - (5/6)^4 \approx 0.518$'dir. En az bir 6 içeren sonuçları saymak içerme ve dışlama gerektirirdi; tümleyen buna gerek bırakmaz.
:::

::: check chk:dp-spaces
1. İki zar atılıyor. İki sayının farklı olma olasılığını ve toplamın en çok 4 olma olasılığını bulun.
2. Bir uzayda $\Omega = \{a, b, c\}$, $p(a) = 1/2$ ve $p(b) = 1/3$ olsun. $p(c)$ kaçtır, $\mathbb{P}(\{a, c\})$ kaçtır?
3. $A$ ve $B$ olayları için $\mathbb{P}(A) = 0.6$ ve $\mathbb{P}(B) = 0.7$ olsun. $\mathbb{P}(A \cap B) \ge 0.3$ olduğunu gösterin.
:::
