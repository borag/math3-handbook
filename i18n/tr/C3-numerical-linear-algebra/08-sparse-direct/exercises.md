---
title: Alıştırmalar
source: content/C3-numerical-linear-algebra/08-sparse-direct/exercises.md
source_hash: "8deed159"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:spm-csr-4x4 {level=1}
$A = \begin{pmatrix} 5 & 0 & 1 & 0 \\ 0 & 2 & 0 & 0 \\ 3 & 0 & 4 & 7 \\ 0 & 6 & 0 & 8 \end{pmatrix}$ olsun.

1. $A$'nın CSR dizilerini 0'dan saymaya başlayarak yazın.
2. $x = (1, 1, 1, 1)^{\mathsf T}$ için @alg:spm-csr-matvec algoritmasını izleyin ve sonucu $A$'nın satır toplamlarıyla karşılaştırın.
:::

::: exercise exr:spm-five-point-count {level=1}
1. $k \times k$ ızgaranın 5 noktalı matrisinin $k^{2} + 4k(k - 1)$ sıfırdan farklı elemanı olduğunu gösterin.
2. Köşegen dahil alt üçgeninin $3k^{2} - 2k$ sıfırdan farklı elemanı olduğunu gösterin: $k = 3$ için 21, $k = 30$ için 2640.
3. $A$'nın sıfırdan farklı eleman oranı hangi $k$ değerleri için $\%1$'in altındadır?
:::

::: exercise exr:spm-arrow-orders {level=1}
$A$, 4 mertebeli simetrik matris olsun: bütün $j$ için $a_{jj} = 4$, $j = 2, 3, 4$ için $a_{1j} = a_{j1} = 1$, diğer elemanlar sıfır.

1. $L$'nin yapısını bu sıralamada ve $2, 3, 4, 1$ sıralamasında bulun ve dolguyu sayın.
2. $L$'yi $2, 3, 4, 1$ sıralamasında hesaplayın.
:::

::: exercise exr:spm-etree-tridiagonal {level=2}
$A$, bütün $i$ için $a_{i,i+1} \ne 0$ olan, $n$ mertebeli üç köşegenli simetrik pozitif tanımlı bir matris olsun.

1. $L$'nin dolgusunun olmadığını ve yok etme ağacının $1, 2, \dots, n$ yolu olduğunu gösterin.
2. $n = 7$ için yolun noktalarını $1, 3, 5, 7, 2, 4, 6$ sırasıyla numaralandırın. Dolguyu, $L$'nin sıfırdan farklı eleman sayısını ve yok etme ağacını bulun. Ağacın kaç düzeyi vardır?
3. Bu sıralama daha fazla sıfırdan farklı eleman içermesine rağmen çok işlemcili çalışma için neden daha iyidir?
:::

::: exercise exr:spm-etree-arrow-star {level=2}
$A$, $n$ mertebeli ok matrisi olsun (@prop:spm-arrow).

1. Yoğun satır sonda olduğunda yok etme ağacının kökü $n$ olan bir yıldız olduğunu gösterin.
2. Yoğun satır başta olduğunda ağacın $1, 2, \dots, n$ yolu olduğunu gösterin.
3. @thm:spm-etree-rows teoremini her iki sıralamada $n$. satır için kontrol edin.
:::

::: exercise exr:spm-half-bandwidth {level=2}
1. $k \times k$ ızgaranın 5 noktalı matrisinin doğal sıralamada yarı bant genişliğinin $\beta = k$ olduğunu gösterin.
2. Izgarada çizgede aralarındaki uzaklık $2k - 2$ olan iki nokta vardır. Izgaranın her sıralamasında yarı bant genişliğinin $\beta \ge (k + 1)/2$ olduğunu gösterin.
3. Izgarayı köşegenlere göre numaralandırın: önce $i + j = 2$ olan noktalar, sonra $i + j = 3$ olanlar ve böyle devam edin. Yarı bant genişliği kaçtır?
:::

::: exercise exr:spm-rcm-hand {level=2}
@fig:spm-graph içindeki çizgeyi alın: $\{1, 5\}$ kirişli $1, 2, \dots, 8$ döngüsü.

1. Cuthill-McKee yöntemini elle çalıştırın ve eşitlikleri en küçük numarayla bozun. Aramanın düzeylerini yazın.
2. Sıralamayı ters çevirin. Yarı bant genişliğini, zarfı ve $\operatorname{nnz}(L)$ değerini bulun.
3. Doğal sıralamayla karşılaştırın ve @thm:spm-envelope-fill teoremini her iki sıralamada kontrol edin.
:::

::: exercise exr:spm-min-degree-grid {level=2}
@alg:spm-min-degree algoritmasını $3 \times 3$ ızgarada elle çalıştırın. Noktalar satır satır numaralanmış olsun ve eşitlikler en küçük numarayla bozulsun.

1. Sıralamayı ve dolgu elemanlarını yazın.
2. $\operatorname{nnz}(L)$ değerini @fig:spm-etree içindeki iki sıralamayla karşılaştırın.
:::

::: exercise exr:spm-transpose {level=2}
1. CSR biçiminden CSC biçimini $O(n + \operatorname{nnz}(A))$ işlemde hesaplayan bir algoritma yazın. Her sütundaki satır indislerinin artan sırada çıktığını gösterin.
2. Algoritmayı @exr:spm-csr-4x4 içindeki matrise uygulayın.
:::

::: exercise exr:spm-tree-order {level=2}
$G(A)$ bir $T$ ağacı olsun ve $T$'nin bir $r$ kökünü seçin.

1. Köşeleri, her köşe $T$'de ebeveyninden önce gelecek biçimde numaralandırın. $L$'nin dolgusunun olmadığını ve yok etme ağacının $T$ olduğunu gösterin.
2. Tek döngülü bir çizge için dolgusuz bir sıralama her zaman var mıdır?
:::

::: exercise exr:spm-prove-fill-path {level=3}
@thm:spm-fill-path teoremini yok etme çizgeleri kullanmadan ikinci bir yolla ispatlayın. Şu formülü

$$l_{ij} = \frac{1}{l_{jj}} \Big( a_{ij} - \sum_{t < j} l_{it} l_{jt} \Big), \quad i > j,$$

ve $j$ üzerinde tümevarımı kullanın. Bölümdeki gibi sadeleşme olmadığını varsayın.
:::

::: exercise exr:spm-prove-etree-rows {level=3}
$S$, $k$. satır için @alg:spm-sparse-cholesky algoritmasının 2. satırındaki küme olsun.

1. $S$'nin, $l_{kj} \ne 0$ olan $j < k$ sütunlarının kümesi olduğunu gösterin.
2. $j \in S$ ve $j < i < k$ için $l_{ij} \ne 0$ olsun. $i \in S$ olduğunu gösterin. 7. satırın ihtiyaç duyduğu olgu budur.
3. 2\. satırın süresinin $O(\lvert S \rvert)$ olduğunu gösterin.
:::

::: exercise exr:spm-prove-envelope {level=3}
@thm:spm-envelope-fill teoremini, yukarı bakan ayrışımda $L$'nin $i$. satırı için $L_{11} \ell_{12} = a_{12}$ sisteminden yola çıkarak ikinci bir yolla ispatlayın.
:::

::: exercise exr:spm-prove-nd-grid {level=3}
$A$, $k \times k \times k$ ızgaranın 7 noktalı matrisi olsun; $k = 2^{p} - 1$ ve $n = k^{3}$. İç içe bölme her kutuyu en uzun kenarının ortasından geçen düzlemle keser.

1. Kenarı yaklaşık $m$ olan bir kutunun ayırıcısının yaklaşık $m^{2}$ noktası ve en çok $6m^{2}$ noktalı bir sınırı olduğunu gösterin.
2. $\operatorname{nnz}(L) = O(n^{4/3})$ ve $W = O(n^{2})$ olduğunu gösterin.
3. İlk ayırıcının $k^{2}$ mertebesinde yoğun bir blok verdiğini ve bu yüzden bu sınırların bu sıralama için keskin olduğunu gösterin.
:::

::: exercise exr:spm-hmr {level=4 source=hoffmanmartinrose1973}
@thm:spm-hmr-lower teoremini ispatlayın. Izgaranın bir satırının ya da sütununun tamamen yok edildiği ilk adımı ele alın. Yok edilen kümeye bağlı yaklaşık $k$ kalan noktanın bir klik oluşturduğunu gösterin. İşin en az $c k^{3}$ olduğu sonucuna varın.
:::

::: exercise exr:spm-planar {level=4 source=lipton1979}
@prop:spm-planar-separator önermesini daha zayıf bir sabitle ispatlayın. Bağlantılı bir düzlemsel çizgenin genişlik öncelikli arama ağacının düzeylerini alın. Ortaya yakın, boyutu en çok $\sqrt{n}$ olan iki düzey bulun. Aralarındaki kısmı bir üçgenlemenin temel döngüsüyle bölün.
:::

::: exercise exr:spm-compute-orders {level=2 compute=true}
`examples/C3/sparse` paketini ya da kendi programınızı kullanın.

1. $k = 10, 30, 50, 100$ için $k \times k$ ızgarada bölümdeki dört sıralamada $\operatorname{nnz}(L)$ ve $W$ değerlerini hesaplayın.
2. $k = 50$ ve $100$ üzerinde $\operatorname{nnz}(L) \approx c k^{\alpha}$ eğrisini uydurun ve $\alpha$ değerini teoriyle karşılaştırın.
3. Hangi $k$ için hangi sıralama en iyidir? Cevap iş için değişir mi?
:::

::: exercise exr:spm-lean-count {level=2 lean=true}
Mathlib ile Lean'de $3 \times 3$ ızgaranın 5 noktalı matrisini `gridA : Matrix (Fin 9) (Fin 9) ℤ` olarak tanımlayın; noktalar satır satır 0'dan başlayarak numaralansın. Tam olarak 33 sıfırdan farklı elemanı olduğunu ve simetrik olduğunu ispatlayın.
:::

::: lean exr:spm-lean-count
:::

## Konuşalım

- Bir meslektaşınız, satır başına 5 sıfırdan farklı elemanı olan $10^{6}$ mertebeli bir matrisi “kod basit kalsın diye” yoğun bir dizi olarak saklıyor. Ne derdiniz?
- En küçük derece sıralaması genellikle daha az sıfırdan farklı eleman verir, ama iç içe bölmenin ispatlanmış bir sınırı ve kısa bir ağacı vardır. Bir kütüphane için hangisini seçerdiniz?
- Dolgu yolu teoremi sadeleşmeyi yok sayar. Sadeleşmenin, öngörülen bir dolgu elemanını sıfır yaptığı küçük bir matris bulun. Bir program bu sıfırı kullanmalı mı?
- Küçük proje: Matrix Market biçiminde bir matris okuyun, onu ters Cuthill-McKee ve en küçük derece ile yeniden sıralayın ve $A$ ile $L$'nin spy grafiklerini çizin.
