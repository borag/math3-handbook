---
title: Toplam olasılık ve Bayes kuralı
source: content/P1-probability/02-conditional-probability/02-cp-total-bayes.md
source_hash: "9c5f501b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@ex:cp-urn örneğinde $\mathbb{P}(R_2 \mid R_1) = 1/2$ değerini ikilileri sayarak bulduk. Ama bunu saymadan önce de biliyorduk: bir kırmızı top çekildikten sonra topların yarısı kırmızıdır. Bir deneyin tanımı çoğu zaman koşullu olasılıkları doğrudan verir ve biz sade olasılıkları isteriz. Bunun için tanım tersine çevrilir:
$$\mathbb{P}(A \cap B) = \mathbb{P}(B) \, \mathbb{P}(A \mid B) \quad \text{şu koşulla: } \mathbb{P}(B) > 0.$$
Böylece $\mathbb{P}(R_1 \cap R_2) = \frac{3}{5} \cdot \frac{1}{2} = \frac{3}{10}$ olur ve bu, sayımdaki $6/20$ değeridir. Bu, çarpma kuralıdır. İkiden fazla olay için kuralı tekrar tekrar uygularız.

::: proposition prop:cp-multiplication-rule (Çarpma kuralı)
$\mathbb{P}(A_1 \cap \dots \cap A_{n-1}) > 0$ olan $A_1, \dots, A_n$ olayları verilsin. O zaman şu eşitlik geçerlidir:
$$\mathbb{P}(A_1 \cap \dots \cap A_n) = \mathbb{P}(A_1) \, \mathbb{P}(A_2 \mid A_1) \, \mathbb{P}(A_3 \mid A_1 \cap A_2) \cdots \mathbb{P}(A_n \mid A_1 \cap \dots \cap A_{n-1}).$$
:::

::: proof
$k \le n - 1$ olmak üzere her $A_1 \cap \dots \cap A_k$ kesişimi $A_1 \cap \dots \cap A_{n-1}$ kümesini içerir. Bu yüzden monotonluk gereği olasılığı pozitiftir ve formüldeki her koşullu olasılık tanımlıdır. $n$ üzerinden tümevarım kullanırız. $n = 1$ için formül $\mathbb{P}(A_1) = \mathbb{P}(A_1)$ der. Formülün $n - 1$ olay için geçerli olduğunu varsayalım ve $C = A_1 \cap \dots \cap A_{n-1}$ diyelim. $\mathbb{P}(A_n \mid C)$ tanımı gereği $\mathbb{P}(C \cap A_n) = \mathbb{P}(C) \, \mathbb{P}(A_n \mid C)$ olur. $\mathbb{P}(C)$ yerine, $n - 1$ olay için formülün verdiği çarpımı yazın.
:::

::: lean prop:cp-multiplication-rule
:::

::: example ex:cp-three-hearts (Üç kupa)
Karıştırılmış bir desteden üç kart dağıtın. $H_k$, “$k$'inci kart kupadır” olayı olsun. İlk karttan önce 52 kart arasında 13 kupa vardır. $H_1$ verildiğinde 51 kart arasında 12 kupa, $H_1 \cap H_2$ verildiğinde 50 kart arasında 11 kupa vardır. Böylece şunu buluruz:
$$\mathbb{P}(H_1 \cap H_2 \cap H_3) = \frac{13}{52} \cdot \frac{12}{51} \cdot \frac{11}{50} = \frac{1716}{132600} \approx 0.0129.$$
:::

## Toplam olasılık kuralı {#sec:cp-total-probability}

Çoğu zaman $\mathbb{P}(A)$ değerini hemen hesaplayamayız ama birkaç durumun her birinde hesaplayabiliriz. $\Omega$'nın olaylara bir [[partition|bölüntüsü]], birleşimi $\Omega$ olan, ikişerli ayrık olaylardan oluşan sonlu ya da sayılabilir bir $B_1, B_2, \dots$ ailesidir. $B_i$ durumlarından yalnızca biri gerçekleşir. @fig:cp-total-probability, bir bölüntünün $A$ olayını $A \cap B_i$ parçalarına kestiğini gösterir.

::: figure fig:cp-total-probability {fig=p1-total-probability width=0.8}
Örnek uzayın bir $B_1, \dots, B_4$ bölüntüsü ve bir $A$ olayı (vurgu renginde). $A \cap B_i$ parçaları ayrıktır, bu yüzden $\mathbb{P}(A)$ onların olasılıklarının toplamıdır ve her parçanın olasılığı $\mathbb{P}(A \mid B_i) \, \mathbb{P}(B_i)$ değeridir.
:::

::: theorem thm:total-probability (Toplam olasılık kuralı)
$B_1, B_2, \dots$, her $i$ için $\mathbb{P}(B_i) > 0$ olan, $\Omega$'nın olaylara sonlu ya da sayılabilir bir bölüntüsü olsun. O zaman her $A$ olayı için şu eşitlik geçerlidir:
$$\mathbb{P}(A) = \sum_{i} \mathbb{P}(A \mid B_i) \, \mathbb{P}(B_i).$$
:::

::: proof
$A \cap B_i$ kümeleri ikişerli ayrıktır, çünkü $B_i$ kümeleri ayrıktır. Birleşimleri $A \cap \bigcup_i B_i = A \cap \Omega = A$ olur. Sayılabilir toplamsallık (sonlu bir bölüntü için sonlu toplamsallık) $\mathbb{P}(A) = \sum_i \mathbb{P}(A \cap B_i)$ verir ve çarpma kuralı gereği $\mathbb{P}(A \cap B_i) = \mathbb{P}(A \mid B_i) \, \mathbb{P}(B_i)$ olur.
:::

::: lean thm:total-probability
:::

Teoremdeki serinin terimleri negatif değildir, bu yüzden toplamı terimlerin sırasına bağlı değildir (N1, Bölüm 4). Bir bölüntü olasılığı $0$ olan olayları da içerebilir. Onları toplamdan çıkarırız, çünkü onlar için $\mathbb{P}(A \cap B_i) \le \mathbb{P}(B_i) = 0$ olur.

::: example ex:cp-random-number-of-rolls (Rastgele sayıda zar atışı)
İlk tura gelene kadar hilesiz bir madenî parayı atın ve atış sayısına $N$ deyin. Sonra hilesiz bir zarı $N$ kez atın. Hiç altı gelmeme olasılığı nedir?

$n = 1, 2, \dots$ için $B_n = \{N = n\}$ olsun. İlk tura, ilk $n - 1$ atış yazı ve $n$'inci atış tura geldiğinde $n$'inci atışta gelir, bu yüzden $\mathbb{P}(B_n) = 2^{-n}$ olur (@sec:cp-trials bunu kesin hâle getirir). Bu olaylar ayrıktır ve olasılıkları $\sum_{n \ge 1} 2^{-n} = 1$ olarak toplanır. Bu yüzden hiç tura gelmeme olayının olasılığı $0$'dır ve onu atabiliriz. $B_n$ verildiğinde zar $n$ kez atılır ve hiç altı gelmeme olasılığı $(5/6)^n$ olur. Toplam olasılık kuralı ve geometrik seri şunu verir:
$$\mathbb{P}(\text{hiç altı gelmemesi}) = \sum_{n=1}^{\infty} \Big(\frac{5}{6}\Big)^n \Big(\frac{1}{2}\Big)^n = \sum_{n=1}^{\infty} \Big(\frac{5}{12}\Big)^n = \frac{5/12}{1 - 5/12} = \frac{5}{7}.$$
Burada bölüntü sonsuzdur ve hesabı geçerli kılan şey sayılabilir toplamsallıktır.
:::

## Bayes kuralı {#sec:cp-bayes-rule}

Toplam olasılık kuralı $B_i$ nedenlerinden $A$ sonucuna gider. Bayes kuralı ise gözlenen bir sonuçtan geri dönerek her nedenin olasılığını verir.

::: theorem thm:bayes (Bayes kuralı)
$B_1, B_2, \dots$, olasılıkları pozitif olan olaylardan oluşan, $\Omega$'nın sonlu ya da sayılabilir bir bölüntüsü olsun ve $A$, $\mathbb{P}(A) > 0$ olan bir olay olsun. O zaman her $j$ için
$$\mathbb{P}(B_j \mid A) = \frac{\mathbb{P}(A \mid B_j) \, \mathbb{P}(B_j)}{\sum_i \mathbb{P}(A \mid B_i) \, \mathbb{P}(B_i)}.$$
:::

::: proof
Tanım ve çarpma kuralı gereği $\mathbb{P}(B_j \mid A) = \mathbb{P}(A \cap B_j)/\mathbb{P}(A) = \mathbb{P}(A \mid B_j) \, \mathbb{P}(B_j)/\mathbb{P}(A)$ olur. Toplam olasılık kuralı, paydadaki $\mathbb{P}(A)$ değerini toplam olarak yazar.
:::

::: lean thm:bayes
:::

$B$ ve $B^c$ olmak üzere iki durumda kural şöyle yazılır:
$$\mathbb{P}(B \mid A) = \frac{\mathbb{P}(A \mid B) \, \mathbb{P}(B)}{\mathbb{P}(A \mid B) \, \mathbb{P}(B) + \mathbb{P}(A \mid B^c) \, \mathbb{P}(B^c)}.$$
$\mathbb{P}(B)$ sayısı, $A$'yı görmeden önce nedenin olasılığıdır; $\mathbb{P}(B \mid A)$ ise $A$'yı gördükten sonraki olasılığıdır. İstatistikçiler bunlara önsel ve sonsal olasılık der.

::: example ex:cp-screening (Tarama testi)
Şimdi baştaki örneği kuralla yeniden yapalım. $D$, “kişide hastalık var” ve $T$, “test pozitif” olayı olsun. Veriler $\mathbb{P}(D) = 0.02$, $\mathbb{P}(T \mid D) = 0.95$ ve $\mathbb{P}(T \mid D^c) = 0.05$ der. @fig:cp-bayes-tree bunları bir ağaç olarak çizer: ilk düzey $D$'ye, ikinci düzey $T$'ye göre ayrılır ve her yaprak, yolu boyunca olasılıkların çarpımını taşır. Buradan şu bulunur:
$$\mathbb{P}(D \mid T) = \frac{0.95 \cdot 0.02}{0.95 \cdot 0.02 + 0.05 \cdot 0.98} = \frac{0.019}{0.019 + 0.049} = \frac{19}{68} \approx 0.279.$$
@fig:cp-natural-frequencies içindeki sayılar, bu sayıların 1000 katıdır. Önsel olasılık olan $0.02$ küçüktür ve büyük sağlıklı grubun yanlış alarmları, küçük hasta grubunun doğru alarmlarından sayıca fazladır.
:::

::: figure fig:cp-bayes-tree {fig=p1-bayes-tree width=0.85}
Tarama testi bir ağaç olarak. Her ayrıt bir koşullu olasılık taşır, her yaprak ise çarpma kuralı gereği yolunun olasılığını taşır. Testin pozitif çıktığı iki yaprağın (vurgu renginde) olasılıkları $0.019$ ve $0.049$'dur. Bayes kuralı birincisini bu ikisinin toplamına böler.
:::

::: example ex:cp-three-coins (Hangi madenî paraydı?)
Bir torbada üç madenî para var: hilesiz bir para, iki yüzü de tura olan bir para ve tura gelme olasılığı $3/4$ olan bir para. Rastgele bir para alıp bir kez atıyorsunuz. Tura geliyor. Elinizdeki paranın iki yüzü de tura olan para olma olasılığı nedir?

$C_1, C_2, C_3$ üç seçim olsun ve her birinin olasılığı $1/3$ olsun. $H$ da “atış tura gösterir” olayı olsun. O zaman $\mathbb{P}(H \mid C_1) = 1/2$, $\mathbb{P}(H \mid C_2) = 1$ ve $\mathbb{P}(H \mid C_3) = 3/4$ olur. Bayes kuralı şunu verir:
$$\mathbb{P}(C_2 \mid H) = \frac{1 \cdot \frac{1}{3}}{\frac{1}{2} \cdot \frac{1}{3} + 1 \cdot \frac{1}{3} + \frac{3}{4} \cdot \frac{1}{3}} = \frac{1}{\frac{1}{2} + 1 + \frac{3}{4}} = \frac{4}{9}.$$
Gelen tura, iki yüzü de tura olan paranın olasılığını $1/3$'ten $4/9$'a çıkardı, hilesiz paranın olasılığını ise $1/3$'ten $2/9$'a indirdi.
:::

::: pitfall
Önsel olasılığı unutmayın. $\mathbb{P}(T \mid D) = 0.95$ olan bir test hastalığı bulmakta iyidir, ama $\mathbb{P}(D \mid T)$ değeri $\mathbb{P}(D)$'ye de bağlıdır. $\mathbb{P}(D)$ değerini hesaba katmazsanız $\mathbb{P}(D \mid T)$ değerini hiç hesaplayamazsınız. Hızlı bir kontrol: ağacı çizin ya da 1000 ya da 100 000 kişi için sayıları yazın ve cevabı bir grubun payı olarak okuyun.
:::

::: check chk:cp-total-bayes
1. Birinci torbada 2 kırmızı ve 3 mavi, ikinci torbada 4 kırmızı ve 1 mavi top var. Hilesiz bir madenî parayla bir torba seçin, sonra bir top çekin. Topun kırmızı olma olasılığını bulun.
2. Birinci soruda top kırmızı çıkıyor. Topun ikinci torbadan gelmiş olma olasılığını bulun.
3. Belirtileri olan bir hasta grubunda hastalık için $\mathbb{P}(D) = 0.5$ ve @ex:cp-screening içindeki test kullanılıyor. $\mathbb{P}(D \mid T)$ değerini bulun ve $0.279$ ile karşılaştırın.
:::
