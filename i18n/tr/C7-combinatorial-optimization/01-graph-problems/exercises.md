---
title: Alıştırmalar
source: content/C7-combinatorial-optimization/01-graph-problems/exercises.md
source_hash: "c0a4b478"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:gopt-k8 {level=1}
8 köşeli tam çizgenin mükemmel eşlemelerini sayın. Sonra $2k$ köşe için bir formül verin.
:::

::: exercise exr:gopt-independent {level=1}
“Bir çizgede en büyük bir bağımsız küme bulun” problemini bir örnek olarak yazın: temel küme, olurlu kümeler, maliyetler, amaç. Örneğin büyüklüğü nedir? Aile boş olabilir mi?
:::

::: exercise exr:gopt-half-matching {level=1}
Maksimal bir eşlemesinin ayrıt sayısı, en büyük bir eşlemesininkinin yarısı olan bir çizge bulun. Maksimal bir eşlemenin ayrıt sayısının hiçbir zaman yarıdan az olmadığını gösterin.
:::

::: exercise exr:gopt-path-closure {level=1}
Bir $a, b, c, d$ yolunun maliyetleri $ab = 2$, $bc = 3$ ve $cd = 1$'dir. Metrik kapanışını çizin ve en kısa turu ve ona karşılık gelen kapalı yürüyüşü bulun.
:::

::: exercise exr:gopt-add-constant {level=2}
Her elemanın maliyetine bir sabit ekleyin. Bütün olurlu kümelerin eleman sayısı aynıysa optimal çözümlerin aynı kaldığını gösterin. Optimal çözümlerin değiştiği bir örnek verin. @sec:gopt-opening kısmındaki beş sorudan hangileri güvendedir?
:::

::: exercise exr:gopt-rational-costs {level=2}
Optimal değer için bir yordam yalnızca tam sayı maliyetler kabul ediyor. Örneğinizin maliyetleri rasyonel. $\lvert E \rvert + 1$ çağrıyla bir optimal çözüm bulun ve çağrılardaki maliyetlerin büyüklüğünü sınırlayın.
:::

::: exercise exr:gopt-cover-tight {level=2}
Her $k \ge 1$ için, @thm:gopt-vertex-cover-two teoreminin algoritmasının, hangi maksimal eşlemeyi alırsa alsın, büyüklüğü $2 \beta(G)$ olan bir örtü döndürdüğü $2k$ köşeli bağlantılı bir çizge bulun.
:::

::: exercise exr:gopt-greedy-cover {level=2}
Köşe örtüleri için açgözlü algoritma, en çok ayrıtı olan bir köşeyi alır, ayrıtlarını siler ve bunu yineler. $L$, $k$ köşeli bir küme olsun. Her $i = 2, \dots, k$ için $\lfloor k / i \rfloor$ yeni köşe ekleyin ve bunların her birini $L$'nin $i$ köşesiyle birleştirin; öyle ki aynı $i$ için eklenen bu yeni köşelerin hiçbir ikisinin ortak komşusu olmasın. Açgözlü algoritmanın yeni köşelerin hepsini alıp $L$'nin hiçbir köşesini almayabileceğini gösterin. Algoritmanın sabit bir oranı olmadığı sonucunu çıkarın.
:::

::: exercise exr:gopt-integer-np {level=2}
Girdi, rasyonel bir $A$ matrisi, rasyonel bir $b$ vektörü ve bir $U \ge 0$ tam sayısıdır. “$Ax \le b$ ve bütün $j$'ler için $\lvert x_j \rvert \le U$ koşullarını sağlayan bir tam sayı vektörü $x$ var mıdır?” sorusunun NP'de olduğunu gösterin. Gerekçeniz neden sorunun coNP'de olduğunu göstermez?
:::

::: exercise exr:gopt-fractions {level=2}
Elemanları en çok $\ell$ bitlik tam sayılar olan bir $n \times n$ matrisinin yok etmesi, her elemanı bir (pay, payda) ikilisi olarak tutuyor ve hiç sadeleştirmiyor. Uzunluk için elde ettiğiniz sınırın her pivotta yaklaşık 4 katına çıktığını gösterin. @fig:gopt-squaring içindeki sayılarla ve @thm:gopt-gauss teoreminin sınırıyla karşılaştırın.
:::

::: exercise exr:gopt-value-table {level=2}
@sec:gopt-knapsack kısmındaki $L(i, p)$ tablosunu, değerleri 3, 2, 4 ve ağırlıkları 4, 3, 6 olan üç öğe için doldurun. 9 sınırı için hangi küme en iyisidir?
:::

::: exercise exr:gopt-greedy-knapsack {level=2}
Bütün ağırlıklar pozitiftir ve en çok $W$'dir. Öğeleri azalan $v_i / w_i$'ye göre sıralayın ve biri, $j$ öğesi, sığmayana kadar bu sırayla alın. Şu iki kümenin daha iyisini döndürün: $j$'den önceki öğeler ve $\{j\}$. Oranın $\frac12$ olduğunu gösterin. @sec:gopt-knapsack kısmındaki beş öğe için ne elde edersiniz?
:::

::: exercise exr:gopt-bareiss {level=3 source=bareiss1968}
$A$, sol üst köşesindeki $d_1, \dots, d_{n-1}$ alt determinantları 0'dan farklı olan $n \times n$ tam sayılı bir matris olsun ve $d_0 = 1$ olsun. $a^{(0)} = A$ ve $i, j > k$ için şunu alın:
$$
a^{(k)}_{ij} = \frac{a^{(k-1)}_{kk} a^{(k-1)}_{ij} - a^{(k-1)}_{ik} a^{(k-1)}_{kj}}{d_{k-1}} .
$$
Bütün bu sayıların tam sayı olduğunu, $a^{(k-1)}_{kk} = d_k$ olduğunu ve $a^{(n-1)}_{nn} = \det A$ olduğunu gösterin. Bunu @ex:gopt-elimination matrisi üzerinde çalıştırın.
:::

::: exercise exr:gopt-some-towns {level=3}
$G$, $n$ köşeli, maliyetleri negatif olmayan bağlantılı bir çizge ve $T$, $k \ge 2$ köşeli bir küme olsun. $T$'nin bütün köşelerini ziyaret eden en kısa bir kapalı yürüyüşü $O(n^3 + 2^k k^2)$ adımda bulun ve bunun doğru olduğunu ispatlayın. Haritadaki A, F ve H kasabaları için cevap nedir?
:::

::: exercise exr:gopt-small-values {level=3}
Bir en büyükleme probleminde bütün maliyetler negatif olmayan tam sayılardır, her örneğin bir olurlu kümesi vardır ve $\operatorname{opt}$, bir $q$ polinomu ve örneğin $L$ büyüklüğü için en çok $q(L)$'dir. Tam polinom zamanlı bir yaklaşım şemasının, problemi kesin olarak çözen polinom zamanlı bir algoritma vereceğini gösterin. Bunu en büyük bağımsız kümeye uygulayın.
:::

::: exercise exr:gopt-three-families {level=4 source=garey1979}
$n$ köşeli bir $D = (V, A)$ yönlü çizgesinde üç yay kümesi ailesi düşünün. Bir küme, her köşe*den çıkan* en çok bir yayı varsa $\mathcal{F}_1$'dedir. Her köşe*ye giren* en çok bir yayı varsa $\mathcal{F}_2$'dedir. Döngüsü yoksa $\mathcal{F}_3$'tedir; burada yönler sayılmaz ve aynı iki köşe arasındaki iki yay bir döngü oluşturur.

1. Üç ailenin her biri için testin kolay olduğunu ve her ailenin, üyelerinin bütün alt kümelerini içerdiğini gösterin.
2. Ailelerden biri için, en çok yayı olan bir üyeyi açgözlü bir algoritmayla bulun.
3. $\mathcal{F}_1 \cap \mathcal{F}_2 \cap \mathcal{F}_3$'teki bir kümenin, ortak köşesi olmayan yönlü yolların bir birleşimi olduğunu gösterin. Ne zaman $n - 1$ yayı olur?
4. Yönlü Hamilton döngüsünü (@thm:ckl-hamiltonian) “$n - 1$ yaylı ortak bir üye var mıdır?” sorusuna indirgeyin. Bir köşeyi ikiye ayırın.
5. Böyle üç ailenin en büyük bir ortak üyesini bulmanın NP-zor olduğu sonucunu çıkarın. Bölüm 8 iki aile hakkında ne söyler?
:::

::: exercise exr:gopt-own-map {level=2 compute=true}
Altı ile dokuz arasında kasabası olan bir harita çizin ve yollarının uzunluklarını seçin. @sec:gopt-opening kısmındaki beş soruyu elinizden geldiğince elle cevaplayın. Sonra kesin cevaplar için `examples/C7/bruteforce` paketini kullanın. En iyiden ne kadar uzaktaydınız ve hangi soruda?
:::

::: exercise exr:gopt-lean-cover {level=2 lean=true}
Lean ile ispatlayın: $M$ sonlu basit bir çizgenin bir eşlemesi ve $C$ bir köşe örtüsüyse, $M$'nin köşelerinin sayısı en çok $2 \lvert C \rvert$'dir. Bunu @thm:gopt-vertex-cover-two teoreminin öbür yarısıyla birleştirin: $M$'ye hiçbir ayrıt eklenemiyorsa köşeleri bir örtüdür.
:::

## Konuşalım

- Günlük hayatınızdaki hangi sorunun eksiksiz arama için fazla çok adayı vardır ve ona nasıl karar verirsiniz?
- Bir arkadaşınız şöyle diyor: “Bilgisayarlar her yıl hızlanıyor, dolayısıyla üstel algoritmalar sorun değil.” Ne cevap verirsiniz?
- *Anlatın.* “Hayır”ın neden “evet”ten başka türden bir sertifikaya ihtiyaç duyduğunu, @fig:gopt-certificates içindeki iki çizgeyle açıklayın.
- Proje: Evinizin çevresindeki kasabaları alın, uzaklıkları bulun ve en kısa turu hesaplayın. Bunu ailenizin izleyeceği turla karşılaştırın.
