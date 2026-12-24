---
title: Yöntemin yapamadıkları
source: content/D7-extremal-combinatorics/09-polynomial-method/08-capm-limits.md
source_hash: "5955a56d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Üç farklı küme

$\gamma$ limiti için $2.7552$ üst sınırı ile $2.2202$ alt sınırı birbirinden uzaktır. Dilim rankının daha dikkatli bir kullanımı üst sınırı aşağı çekebilir mi? Bundan kuşku duymak için bir neden var. İspat, bir doğrunun üç noktasının aynı kümeden geldiğini kullanmaz.

::: definition def:capm-three-colors (Üç renkli toplamsız küme)
$n \ge 1$ olsun. $\mathbb{F}_3^n$ içinde büyüklüğü $N$ olan bir [üç renkli toplamsız küme]{.idx}, $\mathbb{F}_3^n$ noktalarından oluşan $N$ tane $(x_i, y_i, z_i)$ üçlüsünün öyle bir listesidir ki bütün $i, j, k \in \{1, \dots, N\}$ için şu sağlanır:
$$ x_i + y_j + z_k = 0 \iff i = j = k . $$
:::

Bir $A$ cap kümesi, @eq:capm-all-equal gereğince, $a \in A$ için $(a, a, a)$ üçlüleriyle böyle bir liste verir. Demek ki böyle bir listenin en büyük büyüklüğü en az $c(n)$ olur. Üst sınır ise aynıdır.

::: proposition prop:capm-three-colors (Üç renkle aynı sınır)
$\mathbb{F}_3^n$ içindeki bir üç renkli toplamsız kümenin büyüklüğü en çok $3 M(n) \le 3 \cdot 2.7552^n$ olur.
:::

::: proof
@eq:capm-line-polynomial ile verilen $T$ için $\{1, \dots, N\}^3$ üzerinde $S(i, j, k) = T(x_i, y_j, z_k)$ olsun. Bu fonksiyon $i = j = k$ için 1, diğer durumlarda 0 değerini alır. @lem:capm-diagonal gereğince dilim rankı $N$ olur. @lem:capm-low-degree gereğince $T$ polinomu, $\mathbb{F}_3^n \times \mathbb{F}_3^n \times \mathbb{F}_3^n$ üzerinde en çok $3M(n)$ dilimin toplamıdır. $x_i$, $y_j$ ve $z_k$ noktalarını yerine koyarız ve her dilim $i, j, k$ değişkenlerinde bir dilime dönüşür. Demek ki $N \le 3 M(n)$ olur.
:::

::: remark rem:capm-sharp (Üç renk için taban doğrudur)
R. Kleinberg, W. Sawin ve D. Speyer böyle listelerin ne kadar büyük olabileceğini inceledi [@kleinberg2018]. Çalışmaları, L. Pebody'nin bir sonucuyla [@pebody2018] birlikte, tabanın iyileştirilemeyeceğini gösterir. $\theta = 2.75510\ldots$ sayısı, $u^{-2/3}(1 + u + u^2)$ ifadesinin $0 < u \le 1$ için minimumu olsun. Her $\delta > 0$ ve bütün büyük $n$ değerleri için $\mathbb{F}_3^n$ içinde büyüklüğü en az $(\theta - \delta)^n$ olan bir üç renkli toplamsız küme vardır. Bunu ispatsız ifade ediyoruz.
:::

Demek ki cap kümeleri için daha küçük bir taban veren bir ispat, üç kümenin eşit olduğunu kullanmak zorundadır. $T$ fonksiyonunun bir cap kümesi üzerindeki dilim rankı tam olarak $\lvert A \rvert$ sayısına eşittir, ama onu üstten sınırlama yolu yalnızca polinomu görür.

## Aritmetik dizi oluşturan dört nokta

Yöntem daha uzun örüntüler için de başarısız olur. $p \ge 5$ bir asal sayı olsun. Aritmetik dizi oluşturan dört $x, y, z, w \in \mathbb{F}_p^n$ noktası $x - 2y + z = 0$ ve $y - 2z + w = 0$ denklemlerinin ikisini de sağlar. @eq:capm-line-polynomial içindeki gibi bir çarpım, her koordinatta her iki denklemi de denetlemelidir. Bir koordinat için çarpan şudur:
$$ \big( 1 - (x_i - 2y_i + z_i)^{p-1} \big) \big( 1 - (y_i - 2z_i + w_i)^{p-1} \big) , $$
bu yüzden toplam derece $2(p-1)n$ olur. Dört grup içinde derecesi en çok $\frac{(p-1)n}{2}$ olan bir grup vardır. Ama bu, üsleri en çok $p - 1$ olan tek terimlilerin ortalama derecesidir. $\alpha_i \mapsto p - 1 - \alpha_i$ simetrisi gereğince, bütün $p^n$ tek terimlinin en az yarısının derecesi en çok bu kadardır. O zaman sınır en az $4 \cdot \frac{p^n}{2}$ olur ve bu, bütün noktaların sayısından fazladır. Bu, @sec:capm-sunflowers kısmında dört taç yapraklı ayçiçekleri için karşılaşılan sorunun aynısıdır.

::: pitfall pit:capm-method-and-truth (Bir yöntemin sınırlılığı bir alt sınır değildir)
@rem:capm-sharp, $2.75^n$ noktalı cap kümelerinin var olduğunu söylemez. Bir ispat türünün daha küçük bir taban veremeyeceğini söyler. Bilinen cap kümeleri çok daha küçüktür ve gerçek $\gamma$ limiti $2.23$ yakınında, $2.7551$ yakınında ya da bunların arasında olabilir.
:::

## Sorunun durumu

@fig:capm-rates, $\gamma$ için sınırları yıllara göre gösterir. Üst sınırlar uzun süre Fourier analizinden geldi. R. Meshulam 1995'te, $C$ mutlak bir sabit olmak üzere, $c(n) \le \frac{C \cdot 3^n}{n}$ olduğunu ispatladı [@meshulam1995]. M. Bateman ve N. Katz 2012'de bunu, sabit bir $\varepsilon > 0$ ile, $\frac{C \cdot 3^n}{n^{1 + \varepsilon}}$ sınırına iyileştirdi [@batemankatz2012]. Her iki sınırın da limitteki oranı 3'tür, bu yüzden $\gamma < 3$ olduğunu göstermezler.

::: figure fig:capm-rates {fig=d7-capm-rates width=1}
Oranların $\gamma$ limiti için sınırlar, dergi makalesinin yılına göre. (a) Üst sınır $3$ değerinden 2017'de $2.7552$ değerine iner. Gri alan iki sınırın arasındadır. (b) 2004 tarihli $2.2173$, 2023 tarihli $2.2180$ ve 2024 tarihli $2.2202$ alt sınırları, daha ince bir ölçekte. İçi boş nokta, 2025 tarihli bir ön baskının $2.2203$ iddiasıdır. 2026 tarihli $2.2304$ iddiası (b) ölçeğinin üstünde kalır.
:::

Bu satırlar yazılırken hakemli bir makaledeki en iyi alt sınır $2.2202$ değeridir [@romeraparedes2024]. Y. Zhai ve başkalarının 11 Ağustos 2025 tarihli bir ön baskısı, yine bir dil modeliyle yapılan bir aramayla, $2.2203$ değerini iddia eder [@zhai2025]. P. Hametner ve F. Tyrrell'in 10 Haziran 2026 tarihli bir ön baskısı, tek başına bir cap kümesinin oranının hiçbir zaman $\gamma$ limitine eşit olmadığını iddia eder [@hametnertyrrell2026]. Nedeni, daha yüksek bir boyuttaki bir cap kümesinin her zaman daha iyi bir orana sahip olmasıdır. Z. Lu'nun 23 Kasım 2026 tarihli bir ön baskısı daha fazlasını iddia eder ve 16 Aralık 2026 tarihli ikinci sürümü $\gamma > 2.230431461$ verir [@lu2026]. Bu üç ön baskı, bu satırlar yazılırken hakem değerlendirmesinden geçmemiştir ve hiçbirini kullanmıyoruz. $\gamma$ limitinin $2.2202$ ile $2.7552$ arasındaki gerçek değeri bilinmemektedir.

$\{1, \dots, N\}$ kümesinin, aritmetik dizi oluşturan üç terim içermeyen alt kümeleri için durum farklıdır. $N^{1 - \delta}$ sınırının benzeri orada, Behrend'in kümeleri (@eq:rmvl-behrend) nedeniyle yanlıştır. D8 Toplamsal Kombinatorik bu soruyu ele alır. D23'te düşük dereceli polinomlar, düzlemdeki ve uzaydaki noktalar ve doğrular için yeniden ortaya çıkar.

::: check chk:capm-limits
1. @def:capm-three-colors içindeki koşulu $N = 2$ için 8 önermelik bir liste olarak yazın. $n = 1$ için 2 üçlüden oluşan böyle bir liste bulun.
2. Yalnızca tek terimlileri gruplama yolunu değiştirirsek, @thm:capm-ellenberg-gijswijt teoreminin ispatı bütün büyük $n$ değerleri için $2.7^n$ sınırını neden veremez?
3. $c(n) \le \frac{C \cdot 3^n}{n}$ eşitsizliğinden $c(n)^{1/n}$ için hangi sınır çıkar?
:::
