---
title: Ağaçlar ve moleküller
source: content/D2-combinatorics/10-polya/06-pol-trees.md
source_hash: "ba4b0c03"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Pólya teoremini kimyasal bileşikleri saymak için yazdı ve başlıca örnekleri ağaçlardır. Bu kısım, Bölüm 7'deki çoklu küme yapısının, simetrik grubun devir indeksinin başka bir görünümü olduğunu gösterir. Sonra alkanları ve alkolleri sayar. Bunlar için sabit büyüklükte çoklu kümeler gerekir.

## Simetrik grubun devir indeksi

$Z(S_0) = 1$ olsun.

::: theorem thm:pol-symmetric-cycle-index (Simetrik gruplar birlikte) {lean="none: needs `exp` of power series over polynomials and the cycle type count"}
Katsayıları $p_1, p_2, \dots$ değişkenlerindeki polinomlar olan $t$ cinsinden kuvvet serilerinde şu eşitlik geçerlidir:
$$ \sum_{n \ge 0} Z(S_n) \, t^n = \exp \Bigl( \sum_{k \ge 1} \frac{p_k \, t^k}{k} \Bigr) . $$ {#eq:pol-symmetric-gf}
:::

::: proof
Bir toplamın üstel fonksiyonu, üstel fonksiyonların çarpımıdır. Bu yüzden sağ taraf şudur:
$$ \prod_{k \ge 1} \exp \Bigl( \frac{p_k t^k}{k} \Bigr) = \prod_{k \ge 1} \sum_{m_k \ge 0} \frac{p_k^{m_k} t^{k m_k}}{k^{m_k} \, m_k!} . $$
Açılmış çarpımın bir terimi, her $k$ için bir $m_k$ seçer ve yalnızca sonlu sayıda $m_k \ne 0$ olur. Bu terimin $t$ kuvveti $\sum_k k \, m_k$, katsayısı ise $p_1^{m_1} p_2^{m_2} \cdots / z_m$ olur. $\sum_k k \, m_k = n$ olan terimlerin toplamı, @eq:pol-symmetric gereğince $Z(S_n)$ olur.
:::

Bölüm 8'deki üstel formül aynı özdeşliği başka bir yönden verir. $[n]$ kümesinin bir permütasyonu, devirlerden oluşan bir kümedir. Uzunluğu $k$ olan bir devre $p_k$ ağırlığını verin. $k$ etiket üzerinde $(k - 1)!$ devir vardır. Bu yüzden devirlerin üstel üreteç fonksiyonu $\sum_k (k - 1)! \, p_k t^k / k! = \sum_k p_k t^k / k$ olur. @thm:lbl-exponential-formula gereğince bunun üstel fonksiyonu $\sum_n \bigl( \sum_{\sigma \in S_n} p^{m(\sigma)} \bigr) t^n / n!$ olur ve iç toplam $n!$'e bölününce $Z(S_n)$ elde edilir.

## Devir indeksinden çoklu kümeler

$\mathcal{B}$, Bölüm 7'deki gibi bir sınıf olsun; büyüklüğü $n$ olan $b_n$ nesnesi olsun ve serisi $B(x)$ olsun. $\mathcal{B}$'nin $j$ nesnesinden oluşan bir çoklu küme, $1, \dots, j$ yerlerinin, $\mathcal{B}$'nin nesneleri renk sayılarak, yerlerin permütasyonları farkıyla bir boyamasıdır. $\beta$ rengine $x^{\lvert \beta \rvert}$ ağırlığını verin. Sonsuz sayıda renk vardır ama her büyüklükte yalnızca sonlu sayıda renk vardır. Bu yüzden envanterin $x^N$'e kadar olan terimleri yalnızca büyüklüğü en çok $N$ olan sonlu sayıda rengi içerir ve @thm:pol-polya bunlara uygulanır. @eq:pol-power-sum içindeki kuvvet toplamı şu olur:
$$ p_k = \sum_{\beta \in \mathcal{B}} x^{k \lvert \beta \rvert} = B(x^k) . $$
Böylece $\mathcal{B}$'nin tam $j$ nesnesinden oluşan çoklu kümelerin büyüklüğe göre sayımı şu seriyi verir:
$$ \operatorname{MSET}_j(\mathcal{B})(x) = Z(S_j) \bigl( B(x), B(x^2), \dots, B(x^j) \bigr) . $$ {#eq:pol-mset-j}
@eq:pol-symmetric-gf içinde $t = 1$ alarak $j$ üzerinden toplayın. Sonuç $\exp \bigl( \sum_k B(x^k)/k \bigr)$ olur; bu, @thm:smb-multiset içindeki seridir. Aynı biçimde, $p_k = B(x^k)$ iken $Z(C_j)$, $j$ nesnenin devirlerini sayar ve $j$ üzerinden toplam @eq:smb-cycle eşitliğini verir. Bölüm 7'deki yapılar, Pólya teoreminin $G = S_j$ ve $G = C_j$ durumlarıdır.

$j = 2$ için @eq:pol-mset-j, $\frac{1}{2} \bigl( B(x)^2 + B(x^2) \bigr)$ verir. $B(x)^2$ terimi sıralı ikilileri sayar. $B(x^2)$ ise iki eşit nesneden oluşan ikilileri geri ekler, çünkü bunları $B(x)^2$ iki kez değil, bir kez sayar. Köklü ağaçlar için kök, herhangi sayıda alt ağaçtan oluşan bir çoklu küme taşır ve
$$ H(x) = x \sum_{j \ge 0} Z(S_j) \bigl( H(x), H(x^2), \dots \bigr) $$
yine @eq:smb-rooted-trees eşitliğidir.

## Alkanlar ve alkoller

Bir alkan $\mathrm{C}_n \mathrm{H}_{2n+2}$, Bölüm 7'deki gibi, her birinin en çok 4 komşusu olan $n$ karbon atomundan oluşan bir ağaçtır. Bir alkandan bir hidrojen atomunu çıkarın. Sonuç, bir karbon atomunda bir serbest bağ bulunan $\mathrm{C}_n \mathrm{H}_{2n+1}$ biçiminde bir [alkil radikali]{.idx} olur. Serbest bağa bir $\mathrm{OH}$ grubu koyarsanız sonuç bir [alkol]{.idx} $\mathrm{C}_n \mathrm{H}_{2n+1} \mathrm{OH}$ olur. Yani $n$ karbon atomlu alkoller, $n$ karbon atomlu radikallerdir.

Bir radikal köklü bir ağaçtır: kök, serbest bağı olan karbon atomudur. Kökün üç bağı daha vardır ve her biri bir hidrojen atomu ya da daha küçük bir radikal taşır. $\mathcal{R}$, radikallerin ve büyüklüğü 0 olan tek bir nesnenin, yani hidrojen atomunun oluşturduğu sınıf olsun. O zaman büyüklüğü $n \ge 1$ olan bir radikal, bir kök ile toplam büyüklüğü $n - 1$ olan, $\mathcal{R}$'nin tam 3 nesnesinden oluşan bir çoklu kümedir. $j = 3$ için @eq:pol-mset-j ve @eq:pol-s3-s4 gereğince şu eşitlik geçerlidir:
$$ R(x) = 1 + \frac{x}{6} \bigl( R(x)^3 + 3 R(x) R(x^2) + 2 R(x^3) \bigr) . $$ {#eq:pol-radicals}
Sağ taraftaki $x^n$ katsayısı yalnızca $r_0, \dots, r_{n-1}$ değerlerine bağlıdır, bu yüzden denklem $r_n$ değerlerini tek tek bulur:
$$ r_n = 1, 1, 1, 2, 4, 8, 17, 39, 89, 211, 507 \qquad (n = 0, \dots, 10) . $$
2 propanol, 4 bütanol ve 8 pentanol vardır.

Bir karbon atomu işaretlenmiş bir alkan, bir kök ile $\mathcal{R}$'nin tam 4 nesnesinden oluşan bir çoklu kümedir ve serisi $x \, Z(S_4) \bigl( R(x), \dots, R(x^4) \bigr)$ olur. İşareti kaldırmak için @eq:smb-otter içindeki Otter formülünün fikrini kullanırız. İki karbon atomu arasındaki her bağ ağacı iki radikale böler ve sırasız bir radikal çiftinin serisi $\frac{1}{2} \bigl( (R(x) - 1)^2 + (R(x^2) - 1) \bigr)$ olur. İki tarafı aynı radikal olan bağların serisi $R(x^2) - 1$ olur. Otter formülünde olduğu gibi, her ağaçta karbon atomu türlerinin sayısı, iki tarafı farklı olan bağ türlerinin sayısından tam 1 fazladır. Böylece alkanların serisi şöyle olur:
$$ A(x) = x \, Z(S_4) \bigl( R(x), \dots, R(x^4) \bigr) - \frac{1}{2} \Bigl( \bigl( R(x) - 1 \bigr)^2 - \bigl( R(x^2) - 1 \bigr) \Bigr) . $$ {#eq:pol-alkanes}
Katsayıları şunlardır:
$$ a_n = 1, 1, 1, 2, 3, 5, 9, 18, 35, 75, 159, 355, 802 \qquad (n = 1, \dots, 13) . $$
@fig:pol-alkanes içindeki resim en çok 6 karbon atomlu alkanları gösterir.

::: figure fig:pol-alkanes {fig=d2-pol-alkanes width=1.0}
1-6 karbon atomlu alkanların, hidrojen atomları çıkarılmış karbon ağaçları. Satırlarda 1, 1, 1, 2, 3 ve 5 ağaç vardır. 4 karbon komşusu olan her karbon atomu renklidir: birincisi neopentanda ($\mathrm{C}_5 \mathrm{H}_{12}$), ikincisi 2,2-dimetilbütanda ($\mathrm{C}_6 \mathrm{H}_{14}$) bulunur.
:::

`examples/D2/polya` içindeki `Alkyl` ve `Alkanes`, bu serileri @eq:pol-radicals ve @eq:pol-alkanes ile hesaplar ve testler bunları OEIS'in A000598 ve A000602 dizileriyle karşılaştırır. A. Cayley, alkanları 1875'te $n = 13$'e kadar başka bir yöntemle, ağaçların merkezleriyle saydı [@cayley1875]. $n = 12$ ve $n = 13$ için toplamları 357 ve 799 çıktı. Doğru değerler olan 355 ve 802 daha sonra bulundu [@rains1999]. G. Pólya, @eq:pol-radicals ve @eq:pol-alkanes gibi denklemleri 1937'de, teoreminin başlıca uygulaması olarak çıkardı [@polya1937].

::: check chk:pol-trees
1. @eq:pol-symmetric-gf eşitliğini $t^3$'e kadar açın ve $Z(S_3)$ ile karşılaştırın.
2. @eq:pol-radicals eşitliğini kullanarak $r_4 = 4$ değerini bulun ve 4 bütil radikalini çizin.
3. @eq:pol-alkanes eşitliğini kullanarak $a_4$ değerini bulun.
:::
