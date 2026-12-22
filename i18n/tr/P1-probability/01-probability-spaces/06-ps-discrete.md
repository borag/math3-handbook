---
title: Kesikli olasılık uzayları
source: content/P1-probability/01-probability-spaces/06-ps-discrete.md
source_hash: "81174b61"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İlk turaya kadar atılan madenî para, $\Omega = \{1, 2, 3, \ldots\}$ üzerinde $2^{-n}$ ağırlıklarını verdi ve çift numaralı atışın olasılığını ağırlıkların toplamı olarak hesapladık. Sonsuz sayıda atış ve dart oyunu bu tarife uymadı, çünkü örnek uzayları sayılamazdır. Sayılabilir bir örnek uzayda tarif işe yarar ve bu kısım bunu ispatlar. Ayrık matematik dersinin çoğunun içinde geçtiği çerçeve budur, yalnızca “sonlu” yerine “sayılabilir” denir.

## Sayılabilir kümeler üzerinde toplamlar

Sayılabilir bir kümenin genel olarak doğal bir sıralaması yoktur, bu yüzden üzerindeki bir toplam, sırası verilmiş bir seri değildir. $A$ sonsuz olduğunda $\sum_{\omega \in A} p(\omega)$ ifadesinin ne anlama geldiğini önce söylemeliyiz. Negatif olmayan terimlerde sıra önemli değildir ve sonlu toplamları kullanabiliriz.

$p : \Omega \to [0, \infty)$ ve $A \subseteq \Omega$ için şu tanımı yaparız:
$$ \sum_{\omega \in A} p(\omega) = \sup \left\{ \sum_{\omega \in E} p(\omega) : E \subseteq A, \ E \text{ sonlu} \right\} , $$
ve bu, $[0, \infty]$ içinde bir sayıdır. $A = \{a_1, a_2, a_3, \ldots\}$ tekrarsız listelenmişse bu sayı, $\sum_k p(a_k)$ [[series|serisinin]] toplamıdır. Gerçekten de her kısmi toplam, sonlu bir $E$ kümesi üzerindeki bir toplamdır, bu yüzden seri en çok supremum kadardır. Ayrıca sonlu her $E \subseteq A$ kümesi, bir $K$ için $\{a_1, \ldots, a_K\}$ içinde yer alır, bu yüzden onun toplamı en çok bir kısmi toplam kadardır. Özellikle, @prop:ser-rearrange-absolute önermesinin söylediği gibi, seri her listeleme sırası için aynı toplama sahiptir.

::: definition def:discrete-probability-space (Kesikli olasılık uzayı)
$\Omega$ sayılabilir bir küme olsun ve $p : \Omega \to [0, \infty)$, $\sum_{\omega \in \Omega} p(\omega) = 1$ olan ağırlıklar olsun. Her $A \subseteq \Omega$ için şunu alalım:
$$ \mathbb{P}(A) = \sum_{\omega \in A} p(\omega) . $$
$(\Omega, \mathcal{P}(\Omega), \mathbb{P})$ üçlüsüne bir **kesikli olasılık uzayı** (discrete probability space), $p$'ye de bu uzayın ağırlık fonksiyonu denir.
:::

::: lean def:discrete-probability-space
:::

Tanım bu üçlüye olasılık uzayı der. Sonraki önerme, üçlünün bu adı hak ettiğini gösterir.

::: proposition prop:ps-discrete-is-space (Ağırlıklar bir olasılık verir)
@def:discrete-probability-space içindeki üçlü bir olasılık uzayıdır ve her $\omega \in \Omega$ için $\mathbb{P}(\{\omega\}) = p(\omega)$ olur.
:::

::: proof
$\mathcal{P}(\Omega)$ bir σ-cebirdir. Her $A$ için, $E \subseteq A$ üzerindeki her sonlu toplam aynı zamanda $\Omega$'nın bir alt kümesi üzerinde sonlu bir toplamdır, bu yüzden $0 \le \mathbb{P}(A) \le \mathbb{P}(\Omega) = 1$ olur. Tek bir sonuç için sonlu alt kümeler yalnızca $\varnothing$ ve $\{\omega\}$ olduğundan $\mathbb{P}(\{\omega\}) = p(\omega)$ bulunur.

$A_1, A_2, \ldots$ ikişerli ayrık olsun ve birleşimleri $A$ olsun. İki eşitsizlik ispatlarız.

Birincisi, $\mathbb{P}(A) \le \sum_n \mathbb{P}(A_n)$. $E \subseteq A$ sonlu olsun. $A_n$ kümeleri ayrık olduğundan $E$, ayrık ve sonlu $E \cap A_n$ kümelerine bölünür ve bunlardan yalnızca sonlu sayıda olanı, diyelim $n \le N$ için olanlar, boş değildir. Böylece
$$ \sum_{\omega \in E} p(\omega) = \sum_{n=1}^{N} \sum_{\omega \in E \cap A_n} p(\omega) \le \sum_{n=1}^{N} \mathbb{P}(A_n) \le \sum_{n=1}^{\infty} \mathbb{P}(A_n) . $$
Bu, sonlu her $E \subseteq A$ için geçerlidir, bu yüzden $\mathbb{P}(A)$ supremumu için de geçerlidir.

İkincisi, $\sum_n \mathbb{P}(A_n) \le \mathbb{P}(A)$. $N$ ve $\varepsilon > 0$ sabitleyin. Her $n \le N$ için, supremumun tanımı gereği, $\sum_{E_n} p > \mathbb{P}(A_n) - \varepsilon / N$ olacak şekilde sonlu bir $E_n \subseteq A_n$ seçin. $E_1, \ldots, E_N$ kümeleri ayrıktır ve $A$ içinde yer alır, bu yüzden birleşimleri $E$, $A$'nın sonlu bir alt kümesidir ve şu eşitsizlik sağlanır:
$$ \sum_{n=1}^{N} \mathbb{P}(A_n) - \varepsilon < \sum_{n=1}^{N} \sum_{\omega \in E_n} p(\omega) = \sum_{\omega \in E} p(\omega) \le \mathbb{P}(A) . $$
$\varepsilon > 0$ keyfî olduğundan, her $\sum_{n \le N} \mathbb{P}(A_n)$ kısmi toplamı en çok $\mathbb{P}(A)$ kadardır ve limitleri de öyledir.
:::

::: lean prop:ps-discrete-is-space
:::

Demek ki sayılabilir bir küme üzerindeki bir olasılık, bir ağırlık fonksiyonuyla aynı şeydir. Tersine, $\Omega$ sayılabilir olmak üzere $(\Omega, \mathcal{P}(\Omega))$ üzerindeki her $\mathbb{P}$ olasılık ölçüsü, $p(\omega) = \mathbb{P}(\{\omega\})$ ağırlıklarından gelir: her $A$ kümesi, noktalarının sayılabilir ayrık birleşimidir, bu yüzden sayılabilir toplamsallık $\mathbb{P}(A) = \sum_{\omega \in A} p(\omega)$ verir.

## Örnekler

::: example ex:ps-discrete-examples (Kesikli olasılık uzayları)
1. @prop:finite-space-is-probability-space içindeki her sonlu uzay kesiklidir.
2. İlk tura: $\Omega = \{1, 2, \ldots\}$ ve $p(n) = 2^{-n}$. Daha genel olarak, tura olasılığı $q \in (0, 1]$ olan bir madenî para için $p(n) = (1 - q)^{n-1} q$ olur. Bu ağırlıkların toplamı, geometrik seriye göre $q \cdot \frac{1}{1 - (1 - q)} = 1$ eder.
3. Nadir olaylar: $\lambda > 0$ bir sayı olmak üzere $\Omega = \{0, 1, 2, \ldots\}$ ve $p(n) = e^{-\lambda} \lambda^n / n!$. Bu ağırlıkların toplamı, üstel fonksiyonun serisine göre $e^{-\lambda} e^{\lambda} = 1$ eder. Bunların nereden geldiğini Bölüm 5 gösterir.
4. Kesin bir sonuç: $a \in \Omega$ sabitleyin ve $p(a) = 1$, $\omega \ne a$ için $p(\omega) = 0$ alın. O zaman $a \in A$ ise $\mathbb{P}(A) = 1$, değilse $\mathbb{P}(A) = 0$ olur. Bu, $a$ noktasındaki nokta kütlesidir.
:::

::: example ex:ps-discrete-worked (Ağırlıklarla çözülmüş bir örnek)
$\Omega = \{1, 2, 3, \ldots\}$ üzerinde $p(n) = c / (n(n + 1))$ olsun. $c$ değerini ve $\{n \ge 10\}$ olayının olasılığını bulun.

Terimler teleskopik olarak sadeleşir: $\frac{1}{n(n + 1)} = \frac1n - \frac{1}{n + 1}$, bu yüzden kısmi toplamlar $1 - \frac{1}{N + 1}$ olur ve tam toplam 1 eder. Böylece $c = 1$ bulunur. Aynı yolla şunu buluruz:
$$ \mathbb{P}(\{n \ge 10\}) = \sum_{n=10}^{\infty} \left(\frac1n - \frac{1}{n + 1}\right) = \frac{1}{10} . $$
:::

Örnek olmayan bir durum: bir doğal sayıyı adil biçimde seçmenin yolu yoktur. $\mathbb{P}$, $\mathbb{N} = \{0, 1, 2, \ldots\}$ üzerinde her sayıya aynı $c$ ağırlığını veren bir olasılık olsun. $c = 0$ ise $\mathbb{P}(\mathbb{N}) = 0 + 0 + \cdots = 0$ olur. $c > 0$ ise büyük $n$ için $\mathbb{P}(\{0, \ldots, n\}) = (n + 1) c > 1$ olur. İki durum da $\mathbb{P}(\mathbb{N}) = 1$ ile çelişir. “Rastgele bir doğal sayı seçin” gibi bir ifade, biri ağırlıkları vermedikçe bir anlam taşımaz.

::: pitfall pit:ps-weights-not-density (Ağırlıkların eşit olması gerekmez)
Sonlu bir kümede çoğu zaman eşit ağırlıklar alırız. Sayılabilir sonsuz bir kümede eşit ağırlıklar, az önceki durumun gösterdiği gibi imkânsızdır. Bu yüzden sonsuz bir küme üzerindeki kesikli bir model her zaman bazı sonuçları öne çıkarır. Bir problem “rastgele bir tam sayı”dan söz ediyorsa, hangi ağırlıkları kastettiğini ya da $\{1, \ldots, n\}$ üzerindeki adil seçimlerin bir limitini mi kastettiğini sorun.
:::

::: check chk:ps-discrete
1. $\{1, 2, 3, \ldots\}$ üzerinde $p(n) = 2^{-n}$ iken, ilk turanın 3'e bölünen bir atışta gelme olasılığını bulun.
2. Hangi $c$ için $p(n) = c \cdot 3^{-n}$, $n = 0, 1, 2, \ldots$, bir ağırlık fonksiyonudur?
3. @def:discrete-probability-space, @sec:ps-beyond-finite içindeki sonsuz para atışları için neden işe yaramaz?
:::
