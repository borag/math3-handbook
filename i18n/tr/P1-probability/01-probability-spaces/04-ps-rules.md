---
title: Aksiyomların sonuçları
source: content/P1-probability/01-probability-spaces/04-ps-rules.md
source_hash: "1dc5df47"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir makinenin 50 parçası var. Her parça bir yıl içinde $0.001$ olasılıkla bozuluyor ve bozulmaların birbirine nasıl bağlı olduğunu bilmiyoruz. En az bir parçanın bozulma olasılığı hakkında bir şey söyleyebilir miyiz? Evet: bağımlılık ne olursa olsun bu olasılık en çok $50 \cdot 0.001 = 0.05$'tir. Bu kısım, bu sınırı ve zarlarla kullandığınız öbür kuralları aksiyomlardan başka hiçbir şeye dayanmadan ispatlar.

## Temel kurallar

::: theorem thm:probability-properties (Olasılık kuralları)
$(\Omega, \mathcal{F}, \mathbb{P})$ bir olasılık uzayı ve $A, B \in \mathcal{F}$ olsun.

1. (Tümleyen) $\mathbb{P}(A^c) = 1 - \mathbb{P}(A)$.
2. (Fark) $A \subseteq B$ ise $\mathbb{P}(B \setminus A) = \mathbb{P}(B) - \mathbb{P}(A)$.
3. (Monotonluk) $A \subseteq B$ ise $\mathbb{P}(A) \le \mathbb{P}(B)$.
4. (İçerme ve dışlama) $\mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B) - \mathbb{P}(A \cap B)$.
:::

::: proof
1. $A$ ve $A^c$ kümeleri ayrıktır ve $A \cup A^c = \Omega$ olur. Sonlu toplamsallıkla (@prop:ps-finite-additivity), $\mathbb{P}(A) + \mathbb{P}(A^c) = \mathbb{P}(\Omega) = 1$.
2. $A \subseteq B$ olduğundan $B$ kümesi, $A$ ile $B \setminus A$ kümelerinin ayrık birleşimidir. Böylece $\mathbb{P}(B) = \mathbb{P}(A) + \mathbb{P}(B \setminus A)$ olur ve sonlu bir sayı olan $\mathbb{P}(A)$'yı çıkarırız.
3. Madde 2 gereğince $\mathbb{P}(B) - \mathbb{P}(A) = \mathbb{P}(B \setminus A) \ge 0$.
4. $A \cup B$ kümesi, $A$ ile $B \setminus A$ kümelerinin ayrık birleşimidir ve $B \setminus A = B \setminus (A \cap B)$ olup $A \cap B \subseteq B$ sağlanır. Sonlu toplamsallık ve 2. madde şunu verir:
$$ \mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B \setminus (A \cap B)) = \mathbb{P}(A) + \mathbb{P}(B) - \mathbb{P}(A \cap B) . $$
:::

::: lean thm:probability-properties
:::

$\mathbb{P}$'nin değerleri, tanım gereği $[0, 1]$ aralığındadır. Monotonluk, $\mathbb{P}(A) \le \mathbb{P}(\Omega) = 1$ olduğunu bir kez daha gösterir. Bu yüzden tanımın bu kısmı çıkarılabilirdi: $\mathbb{P}(A) \ge 0$ bilindikten sonra diğer kısımlardan elde edilir.

::: example ex:ps-at-least-one-six (En az bir altı)
Bir zarı dört kez atın. Uzunluğu 4 olan, eş olasılıklı 1296 kelime vardır. $A$, “en az bir altı” olayı olsun. Tümleyeni olan “hiç altı yok” olayında $5^4 = 625$ kelime vardır. Böylece $\mathbb{P}(A) = 1 - \frac{625}{1296} = \frac{671}{1296} \approx 0.518$ olur. Tümleyen kuralı, bir, iki, üç ya da dört altılı kelimeleri saymak gibi zor bir sayımı kolay bir sayıma çevirir.
:::

Üç olay için 4. maddeyi iki kez uygulayın. $A \cup B \cup C = (A \cup B) \cup C$ ve $(A \cup B) \cap C = (A \cap C) \cup (B \cap C)$ yazın. O zaman şu eşitlik elde edilir:
$$ \mathbb{P}(A \cup B \cup C) = \mathbb{P}(A) + \mathbb{P}(B) + \mathbb{P}(C) - \mathbb{P}(A \cap B) - \mathbb{P}(A \cap C) - \mathbb{P}(B \cap C) + \mathbb{P}(A \cap B \cap C) . $$
Adımları doldurmayı @exr:ps-inclusion-exclusion-three ister. Örüntü, işaretleri dönüşümlü değişerek $n$ olay için de sürer. Bu, saymadaki içerme ve dışlama ilkesindeki gibidir.

## Birleşim sınırı

İçerme ve dışlama, bütün kesişimlerin olasılıklarını ister. Çoğu zaman bunları bilmeyiz. O zaman bir sınır işe yarar: bütün düzeltmeleri bırakırsanız olasılıkların toplamı fazla büyük olur, hiçbir zaman fazla küçük olmaz. @fig:ps-union-bound nedenini gösterir: toplamda olayların örtüştüğü kısımlar iki ya da üç kez sayılır.

::: figure fig:ps-union-bound {fig=p1-union-bound width=1.0}
Birleşim sınırı. (a) Alanları yaklaşık $0.18$, $0.15$ ve $0.13$ olan, birbiriyle örtüşen üç olay $A_1$, $A_2$ ve $A_3$. Birleşimleri boyalıdır ve alanı $0.35$'tir. (b) Üç olasılığın üst üste konması $0.46$ verir. Bu, birleşimin $0.35$ olan olasılığından büyüktür, çünkü örtüşen kısımlar birden fazla kez sayılır.
:::

::: theorem thm:union-bound (Birleşim sınırı)
$(\Omega, \mathcal{F}, \mathbb{P})$ bir olasılık uzayı ve $A_1, A_2, A_3, \ldots \in \mathcal{F}$ olsun. O zaman
$$ \mathbb{P}\left(\bigcup_{n=1}^{\infty} A_n\right) \le \sum_{n=1}^{\infty} \mathbb{P}(A_n) . $$
Sonlu sayıda olay için de aynısı geçerlidir: $\mathbb{P}(A_1 \cup \cdots \cup A_n) \le \mathbb{P}(A_1) + \cdots + \mathbb{P}(A_n)$.
:::

::: proof
Olayları birleşimlerini değiştirmeden ayrık hâle getiririz. $B_1 = A_1$ ve şu kümeleri alalım:
$$ B_n = A_n \setminus (A_1 \cup \cdots \cup A_{n-1}) \quad \text{şu değerler için: } n \ge 2 . $$
Böylece $B_n$, $A_n$'nin kendinden önceki hiçbir olayda bulunmayan kısmıdır. Her $B_n$, @prop:ps-sigma-closed gereğince $\mathcal{F}$ içindedir.

$B_n$ kümeleri ikişerli ayrıktır. $m < n$ olsun. O zaman $B_m \subseteq A_m$ olur ve $B_n$'nin $A_m$'den hiçbir noktası yoktur, dolayısıyla $B_m \cap B_n = \varnothing$.

$B_n$ kümelerinin birleşimi, $A_n$ kümelerinin birleşimiyle aynıdır. Her $B_n \subseteq A_n$ olduğundan $\bigcup_n B_n \subseteq \bigcup_n A_n$ olur. Tersine, $\omega \in \bigcup_n A_n$ olsun ve $n$, $\omega \in A_n$ olan en küçük indis olsun. O zaman $\omega$ daha önceki hiçbir $A_m$ içinde değildir, dolayısıyla $\omega \in B_n$.

Şimdi sayılabilir toplamsallık ve monotonluk (@thm:probability-properties, 3. madde, $B_n \subseteq A_n$ ile) şunu verir:
$$ \mathbb{P}\left(\bigcup_{n} A_n\right) = \mathbb{P}\left(\bigcup_{n} B_n\right) = \sum_{n} \mathbb{P}(B_n) \le \sum_{n} \mathbb{P}(A_n) . $$
Sonlu sayıda olay için son olaydan sonraki indislerde $A_k = \varnothing$ alın.
:::

::: lean thm:union-bound
:::

İspatın yöntemi, yani olayları aynı birleşime sahip ayrık parçalarla değiştirmek, bu bölümün ana aracıdır. Süreklilik için onu @sec:ps-continuity kısmında yeniden kullanırız.

::: example ex:ps-machine (50 parçalı makine)
$A_k$, “$k$ numaralı parça bozulur” olayı olsun ve $k = 1, \ldots, 50$ için $\mathbb{P}(A_k) = 0.001$ olsun. “En az bir parça bozulur” olayı $A_1 \cup \cdots \cup A_{50}$'dir. Birleşim sınırına göre bu olayın olasılığı en çok $50 \cdot 0.001 = 0.05$'tir, yani makine en az $0.95$ olasılıkla çalışır. Parçalar bağımsız bozuluyorsa kesin değer $1 - 0.999^{50} \approx 0.0488$'dir ve sınıra yakındır. 1. parça, ancak ve ancak bütün diğerleri bozulduğunda bozuluyorsa değer $0.001$'dir. Sınır her durumda geçerlidir.
:::

::: example ex:ps-birthday-bound (Aynı doğum günü)
Bir odaya $n$ kişi koyun ve her doğum gününün 365 günden biri olduğunu, hepsinin eş olasılıklı ve bağımsız olduğunu varsayın. Bir çift kişinin aynı doğum gününe sahip olma olasılığı $\frac{1}{365}$'tir. $\binom{n}{2}$ çift vardır, dolayısıyla birleşim sınırıyla
$$ \mathbb{P}(\text{bir çift aynı doğum gününe sahip}) \le \binom{n}{2} \frac{1}{365} . $$
$n = 10$ için bu, en çok $\frac{45}{365} \approx 0.123$ verir. Kesin değer yaklaşık $0.117$'dir. Sınır küçük olduğunda iyidir. $n = 30$ için $\frac{435}{365} > 1$ verir, bu doğrudur ama işe yaramaz.
:::

::: pitfall pit:ps-union-bound-equality (Birleşim sınırı bir eşitlik değildir)
Birleşim sınırı yalnızca örtüşmelerin olasılığı 0 olduğunda eşitliğe dönüşür. Sık yapılan bir hata, ayrık olmayan olayların olasılıklarını toplamaktır; örneğin “6 atışta en az bir altı gelme olasılığı $6 \cdot \frac16 = 1$'dir” demek gibi. Doğru değer $1 - (5/6)^6 \approx 0.665$'tir. Olasılıkların toplamının 1'i aşması, olayların örtüştüğünün kesin işaretidir.
:::

::: check chk:ps-rules
1. $\mathbb{P}(A) = 0.6$, $\mathbb{P}(B) = 0.5$ ve $\mathbb{P}(A \cup B) = 0.8$ ise $\mathbb{P}(A \cap B)$ ve $\mathbb{P}(A \setminus B)$ değerlerini bulun.
2. $\mathbb{P}(A) = 0.7$, $\mathbb{P}(B) = 0.6$ ve $\mathbb{P}(A \cap B) = 0.2$ olan olaylar olabilir mi? Gerekçesini yazın.
3. Bütün $A$ ve $B$ olayları için $\mathbb{P}(A \cap B) \ge \mathbb{P}(A) + \mathbb{P}(B) - 1$ olduğunu gösterin.
:::
