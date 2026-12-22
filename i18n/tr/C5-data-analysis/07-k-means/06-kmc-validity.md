---
title: "Kaç küme, ne kadar iyi"
source: content/C5-data-analysis/07-k-means/06-kmc-validity.md
source_hash: "fe6a3132"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümün her yöntemi, hiç grup içermeyen veriler için bile, herhangi bir $k$ için kümeler döndürür.

## Dirsek

En küçük küme içi kareler toplamı $W_k$, $k$ büyüdükçe, $W_n = 0$'a kadar düşer. Demek ki en küçük $W_k$, $k$'yi seçemez. Dirsek yöntemi $W_k$'yi $k$'ye karşı çizer ve kıvrımı, yani yeni bir kümenin ondan sonra az kazandırdığı $k$ değerini arar. Standartlaştırılmış penguenler için, aşağıdaki boşluk istatistiğinin çalıştırmaları, her biri k-ortalamalar++'nın 20 çalıştırmasının en iyisi olmak üzere, tablodaki değerleri verir. Siluetler başka çalıştırmalardan gelir; onların $W_k$'leri $k \ge 6$ için biraz farklıdır ve $W_6 = 203.96$'dır.

| $k$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $W_k$ | 1364 | 564.05 | 378.28 | 299.52 | 231.92 | 203.80 | 186.49 | 170.98 |

İkinci küme 1364'ün 800'ünü, üçüncüsü 186'sını, dördüncüsü 79'unu giderir. @fig:kmc-elbow içindeki sol panel $k = 2$'de ya da $k = 3$'te bir kıvrım gösterir. İki okur kıvrımı farklı yerlerde görebilir ve çoğu zaman hiç belirgin bir kıvrım yoktur.

## Siluetler

Rousseeuw her noktaya, kümesinde ne kadar iyi durduğunu sormayı önerdi [@rousseeuw1987]. $e_{il}$, @def:kmc-linkage içindeki gibi, $x_i$ ile $x_l$'nin uzaklığı olsun.

::: definition def:kmc-silhouette (Siluet)
$\mathcal{C}$, boş olmayan en az iki kümesi olan bir bölüntü olsun ve $x_i$, $C$ kümesinde bulunsun. $|C| = 1$ ise $s(i) = 0$'dır. Değilse
$$ a(i) = \frac{1}{|C| - 1} \sum_{l \in C, \, l \ne i} e_{il} , \qquad b(i) = \min_{C' \ne C} \frac{1}{|C'|} \sum_{l \in C'} e_{il} , $$
olsun; burada minimum, boş olmayan öteki kümeler üzerindendir ve
$$ s(i) = \frac{b(i) - a(i)}{\max(a(i), b(i))} . $$
$s(i)$ sayısı $x_i$'nin siluetidir. Bütün noktaların siluetlerinin ortalamasına $\mathcal{C}$'nin **siluet katsayısı** (silhouette coefficient) denir.
:::

::: lean def:kmc-silhouette
:::

Demek ki $a(i)$, $x_i$'nin kümesinin geri kalanına ortalama uzaklığı, $b(i)$ ise en yakın öteki kümeye ortalama uzaklığıdır. Her zaman $-1 \le s(i) \le 1$'dir. 1'e yakın bir siluet, noktanın kümesinin iyice içinde olduğu anlamına gelir. 0'a yakın bir değer noktanın iki küme arasında olduğunu, negatif bir değer ise noktanın ortalamada kendi kümesinden çok başka bir kümeye yakın olduğunu gösterir. Siluet bütün uzaklıkları ister, dolayısıyla maliyeti $O(n^2 p)$ işlemdir.

::: algorithm alg:kmc-silhouette (Siluetler)
1. $i = 1, \dots, n$ için:
2. | her $C$ kümesi için: $\sigma_C \leftarrow \sum_{l \in C} e_{il}$
3. | $C$, $x_i$'nin kümesi olsun; $|C| = 1$ ise: $s(i) \leftarrow 0$ alın ve sonraki $i$ ile devam edin
4. | $a \leftarrow \sigma_C / (|C| - 1)$ ve $b \leftarrow \min \{ \sigma_{C'} / |C'| : C' \ne C \text{ boş değil} \}$
5. | $s(i) \leftarrow (b - a) / \max(a, b)$
6. $s(1), \dots, s(n)$'yi döndürün
:::

`cluster` paketinin `Silhouette` fonksiyonu bu satırları izler. 2. satırda $\sigma_C$ toplamı $e_{ii} = 0$'ı da içerir, bu yüzden 4. satır $|C| - 1$'e böler.

Bir kural, siluet katsayısı en büyük olan $k$'yi seçer. Penguenler için, $k = 2, \dots, 8$ ile k-ortalamalar bölüntülerinin katsayıları 0.5315, 0.4472, 0.3996, 0.3789, 0.3693, 0.3309 ve 0.2855'tir. Demek ki kural $k = 2$'yi seçer; Gentoo kuşları bir kümede, geri kalanlar ötekindedir. $k = 3$ için beş kuşun silueti negatiftir.

## Boşluk istatistiği

Tibshirani, Walther ve Hastie, $\log W_k$'yi kümesiz veriler üzerindeki değeriyle karşılaştırır [@tibshirani2001]. Her değişkenin en küçük ve en büyük değerinin gerdiği kutuda düzgün dağılmış, her biri $n$ noktalı $B$ referans kümesi çekerler. $W^{*b}_k$, $b$ referans kümesinin en küçük küme içi kareler toplamı olsun. **Boşluk istatistiği** (gap statistic) şudur:
$$ \operatorname{Gap}(k) = \frac{1}{B} \sum_{b=1}^{B} \log W^{*b}_k - \log W_k . $$ {#eq:kmc-gap}
$\mathrm{sd}_k$, $B$ tane $\log W^{*b}_k$ değerinin, böleni $B$ olan standart sapması ve $s_k = \mathrm{sd}_k \sqrt{1 + 1/B}$ olsun. Kural, $\operatorname{Gap}(k) \ge \operatorname{Gap}(k + 1) - s_{k+1}$ olan en küçük $k$'yi seçer.

Penguenler için, $B = 20$ ile, boşluk $k = 1$'deki 0.52'den $k = 3$'te 1.36'ya ve $k = 5$'te 1.58'e yükselir, sonra düz kalır. Kural $k = 5$'i seçer. Seçim kırılgandır. $k = 5, \dots, 8$ için değerler birbirine 0.02, yani yaklaşık bir standart hata uzaklık içindedir. Her uyum için k-ortalamaların 20 yerine 10 çalıştırmasıyla kural 6'yı seçer.

::: figure fig:kmc-elbow {fig=c5-kmc-elbow width=0.95}
Standartlaştırılmış 342 penguen için $k$'yi seçmenin üç yolu. Solda: en küçük küme içi kareler toplamı $W_k$. Ortada: siluet katsayısı, $k = 2$'de en büyük (halkalı). Sağda: $B = 20$ düzgün dağılımlı referans kümesi için, bir standart hatalık $s_k$ çubuklarıyla boşluk istatistiği. Tibshirani, Walther ve Hastie'nin kuralı $k = 5$'i seçer (halkalı).
:::

Demek ki penguenler için üç kural 2 ya da 3, 2 ve 5 der, türler ise 3 der. Her kural kümelerin farklı bir özelliğini ölçer.

## İki bölüntüyü karşılaştırmak

Noktaların bilinen sınıfları olduğunda bir bölüntüyü onlarla karşılaştırabiliriz. Etiketler yalnızca bir permütasyon farkıyla bellidir, bu yüzden nokta çiftlerini karşılaştırırız. İki bölüntü bir çifti ikisi de bir kümeye koyuyorsa ya da ikisi de iki kümeye koyuyorsa, o çift üzerinde uyuşur. Rand indeksi, $\binom{n}{2}$ çiftten üzerinde uyuştuklarının payıdır. Çok sayıda kümeye rastgele bölüntüler için bile 1'e yakındır, çünkü çiftlerin çoğu ikisinde de ayrıdır. Hubert ve Arabie onu rastlantıya göre düzeltti [@hubert1985].

::: definition def:kmc-ari (Düzeltilmiş Rand indeksi)
$\mathcal{U} = \{U_1, \dots, U_r\}$ ve $\mathcal{V} = \{V_1, \dots, V_s\}$ aynı $n$ noktanın bölüntüleri olsun ve $n_{ab} = |U_a \cap V_b|$, $u_a = |U_a|$ ve $v_b = |V_b|$ olsun. Ayrıca
$$ I = \sum_{a, b} \binom{n_{ab}}{2} , \qquad R = \sum_{a} \binom{u_a}{2} , \qquad K = \sum_{b} \binom{v_b}{2} , \qquad E = \frac{R K}{\binom{n}{2}} . $$
**Düzeltilmiş Rand indeksi** (adjusted Rand index) şudur:
$$ \operatorname{ARI}(\mathcal{U}, \mathcal{V}) = \frac{I - E}{\frac12 (R + K) - E} , $$ {#eq:kmc-ari}
payda 0 olduğunda $\operatorname{ARI} = 1$ alınır.
:::

::: lean def:kmc-ari
:::

Burada $I$ iki bölüntüde de birlikte olan çiftleri, $R$ ve $K$ ise bölüntülerin her birinde birlikte olan çiftleri sayar. $\mathcal{V}$'nin noktaları, küme büyüklükleri korunarak, düzgün dağılımla rastgele permüte edilsin. O zaman $\mathcal{U}$'da birlikte olan bir çift, $\mathcal{V}$'de $K / \binom{n}{2}$ olasılığıyla birliktedir. Demek ki $E$, $I$'nın beklenen değeridir ve düzeltilmiş Rand indeksinin [[expected-value|beklenen değeri]] 0'dır. $I \le \min(R, K) \le \frac12 (R + K)$ olduğundan indeks en çok 1'dir. Eşit iki bölüntü için 1'dir (@exr:kmc-ari-self) ve negatif olabilir.

::: algorithm alg:kmc-ari (Düzeltilmiş Rand indeksi)
1. bütün $a$ ve $b$ için, noktaların üzerinden bir geçişle, $n_{ab} \leftarrow |U_a \cap V_b|$
2. $u_a = \sum_b n_{ab}$ ve $v_b = \sum_a n_{ab}$ ile $I \leftarrow \sum_{a, b} \binom{n_{ab}}{2}$, $R \leftarrow \sum_a \binom{u_a}{2}$ ve $K \leftarrow \sum_b \binom{v_b}{2}$
3. $E \leftarrow R K / \binom{n}{2}$
4. $\frac12 (R + K) = E$ ise: 1 döndürün
5. $(I - E) / \bigl( \frac12 (R + K) - E \bigr)$ değerini döndürün
:::

`cluster` paketinin `ARI` fonksiyonu, 1. satırdaki $n_{ab}$ tablosuyla, bu satırları $O(n + rs)$ işlemde izler.

## Yeniden bulunan türler

$k = 3$ ile k-ortalamalar, yanlış yerleştirilen 29 kuş dışında, üç penguen türünü $\operatorname{ARI} = 0.7928$ ile bulur. $k = 2$ ile indeks 0.6551'dir, çünkü Adelie ve Chinstrap kuşları aynı kümeyi paylaşır. İris çiçekleri için üç kümedeki kesimlerin indeksleri tek bağlantıda 0.5638, tam bağlantıda 0.6423'tür. Ortalama bağlantınınki 0.7592, Ward bağlantısınınki 0.7312, k-ortalamalarınki 0.7302'dir.

İndeks, tek bir sınıflar kümesiyle uyuşmayı ölçer. İndeksi düşük olan bir kümeleme yine de, sınıfların kaydetmediği gerçek bir yapıyı, örneğin kuşların cinsiyetini, bulabilir.

::: check chk:kmc-validity
1. Bir noktanın kümesinin öteki noktalarına ortalama uzaklığı 2, en yakın öteki kümeye ortalama uzaklığı 3'tür. Siluetini bulun.
2. Dört noktanın iki bölüntüsü $\{1, 2\}, \{3, 4\}$ ve $\{1, 3\}, \{2, 4\}$'tür. $I$, $R$, $K$, $E$'yi ve düzeltilmiş Rand indeksini bulun.
3. Boşluk istatistiği neden $W_k$'yi sabit bir formülle karşılaştırmak yerine referans kümeleri çeker?
:::
