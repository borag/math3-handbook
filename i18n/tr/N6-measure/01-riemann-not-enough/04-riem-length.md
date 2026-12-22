---
title: Bir uzunluk ne yapmalı
source: content/N6-measure/01-riemann-not-enough/04-riem-length.md
source_hash: "704f03cc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:riem-slicing bir istekle bitmişti: $f$ bir limit olduğunda $\{f > t\}$ gibi kümeler için bir uzunluk. Bu kısım isteği üç kural olarak yazar.

## Çözümlü bir örnek

$n = 1, 2, 3, \dots$ için $I_n = \left(\frac{1}{n+1}, \frac{1}{n}\right)$ açık aralıklarını alın. Yani $I_1 = (\frac12, 1)$, $I_2 = (\frac13, \frac12)$, $I_3 = (\frac14, \frac13)$ olur. Bunların birleşimine $U$ deyin. $U$, $(0, 1)$ aralığından $\frac12, \frac13, \dots$ noktaları çıkarılmış kümedir, bu yüzden uzunluğu $1$ olmalıdır. Ayrık parçaların uzunluklarının toplamı da aynı sayıyı verir:
$$ \sum_{n=1}^{N} \left( \frac{1}{n} - \frac{1}{n+1} \right) = 1 - \frac{1}{N+1} \longrightarrow 1 . $$
Kısmi toplamlar, $I_1 \cup \dots \cup I_N$ sonlu birleşimlerinin uzunluklarıdır. $U$'nun uzunluğunu bulmak için sonsuz sayıda parçayı bir arada ele alan bir kurala ihtiyacımız var.

## Üç kural

Her $A \subseteq \mathbb{R}$ alt kümesine $m(A) \in [0, \infty]$ sayısını veren ve üç özelliği olan bir $m$ fonksiyonu arıyoruz.

1. (L1) Uzunluğu genişletir: uçları $a \le b$ olan her $I$ aralığı için $m(I) = b - a$.
2. (L2) Konuma bağlı değildir: her $A$ ve her $x \in \mathbb{R}$ için $m(A + x) = m(A)$. Burada $A + x = \{a + x : a \in A\}$.
3. (L3) Dizilerde toplanır: ayrık $A_1, A_2, \dots$ kümelerinin her dizisi için $m\left(\bigcup_n A_n\right) = \sum_n m(A_n)$.

L2 ve L3 kurallarının, bu kitabın her ölçü için kullandığı adları vardır.

::: definition def:riem-translation-invariant (Öteleme altında değişmezlik ve sayılabilir toplamsallık)
$\mathcal{A}$, $\mathbb{R}$'nin alt kümelerinden oluşan bir topluluk olsun ve $m \colon \mathcal{A} \to [0, \infty]$ olsun.

1. Her $A \in \mathcal{A}$ ve $x \in \mathbb{R}$ için $A + x \in \mathcal{A}$ ve $m(A + x) = m(A)$ ise $m$ fonksiyonu **öteleme altında değişmez** (translation invariant) olur.
2. $\mathcal{A}$ içindeki ayrık $A_1, A_2, \dots$ kümelerinin birleşimi de $\mathcal{A}$ içinde olduğunda her zaman $m\left(\bigcup_{n=1}^\infty A_n\right) = \sum_{n=1}^\infty m(A_n)$ ise $m$ fonksiyonu **sayılabilir toplamsal** (countably additive) olur.
:::

Sonlu sayıda ayrık küme için kurala sonlu toplamsallık denir. $m(\emptyset) = 0$ olduğunda bu kural L3'ten çıkar: son kümeden sonraki her $n$ için $A_n = \emptyset$ alın. $m(\emptyset) = 0$ ise L1'den çıkar, çünkü $\emptyset = (0, 0)$ uçları eşit olan bir aralıktır.

## Kuralların verdikleri

Kuralların tutup tutamayacağını bilmeden önce bile, kurallar birçok uzunluğu belirler.

::: proposition prop:riem-wish-consequences (Üç kuralın sonuçları)
$m$, $\mathbb{R}$'nin bütün alt kümeleri üzerinde tanımlı olsun ve L1 ile L3'ü sağlasın. O zaman:

1. $A \subseteq B$ ise $m(A) \le m(B)$;
2. her sayılabilir $A$ kümesi için $m(A) = 0$;
3. $A_1 \subseteq A_2 \subseteq \dots$ ise $m\left(\bigcup_n A_n\right) = \lim_{n \to \infty} m(A_n)$.
:::

::: proof
1 için: $B$, $A$ ile $B \setminus A$ kümelerinin ayrık birleşimidir. Sonlu toplamsallıkla $m(B) = m(A) + m(B \setminus A) \ge m(A)$ olur. 2 için: bir $\{x\} = [x, x]$ noktası uzunluğu $0$ olan bir aralıktır ve sayılabilir bir küme, sayılabilir çoklukta noktanın ayrık birleşimidir. Bu yüzden L3, $m(A) = 0$ verir. 3 için: $B_1 = A_1$ ve $n \ge 2$ için $B_n = A_n \setminus A_{n-1}$ alın. $B_n$ kümeleri ayrıktır, $B_1 \cup \dots \cup B_n = A_n$ olur ve birleşimleri $\bigcup_n A_n$'dir. L3 ve sonlu toplamsallıkla,
$$ m\left(\bigcup_n A_n\right) = \sum_{n=1}^\infty m(B_n) = \lim_{N \to \infty} \sum_{n=1}^{N} m(B_n) = \lim_{N \to \infty} m(A_N) . $$
:::

Önermenin 2. maddesi, @prop:riem-rationals-null ile aynı biçimde $m(\mathbb{Q} \cap [0, 1]) = 0$ verir. 3. madde, çözümlü örneğin genel hâlidir. Bu madde sayesinde bir limitin dilimleri iyi davranır: $f_n$ artarak $f$'ye yakınsarsa @eq:riem-union-of-slices eşitliğinden dolayı $\{f_n > t\}$ kümeleri artarak $\{f > t\}$ kümesine yakınsar. Böylece şu eşitlik geçerlidir:
$$ m(\{ f > t \}) = \lim_{n \to \infty} m(\{ f_n > t \}) \qquad \text{şu değerlerin her biri için: } t . $$
$f_n$ için @eq:riem-layer-cake içindeki her dilim de $f$ için olan dilime yakınsar. Bu, Bölüm 6'nın ispatladığı monoton yakınsaklık teoreminin işleyiş biçimidir.

Yalnızca sonlu toplamsallık, $\mathbb{Q} \cap [0, 1]$ için sadece $0$ ve $1$ sınırlarını, bir limitin dilimleri için de yalnızca $m(\{f > t\}) \ge \lim_n m(\{f_n > t\})$ eşitsizliğini verirdi.

::: check chk:riem-length
1. Üç kuralı kullanarak $m([0, 1] \setminus \mathbb{Q})$ ve $m(\mathbb{Q})$ değerlerini bulun.
2. $A_n = [0, 1 - \frac{1}{n}]$ olsun. Bu kümeler için @prop:riem-wish-consequences önermesinin 3. maddesini kontrol edin.
3. L1 ve L3'ten, $\bigcup_{n \ge 1} (n, n + 2^{-n})$ açık kümesinin $m$ değerinin $1$ olduğunu gösterin.
:::
