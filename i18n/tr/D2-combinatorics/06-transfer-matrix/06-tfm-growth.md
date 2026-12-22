---
title: Büyüme hızları
source: content/D2-combinatorics/06-transfer-matrix/06-tfm-growth.md
source_hash: "17c75c95"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Rasyonel bir üreteç fonksiyon kesin sayıları verir, ama çoğu zaman sayıların ne kadar hızlı büyüdüğünü bilmek istersiniz. Cevap, paydanın 0'a en yakın köküdür; bir transfer matrisi için bu, en büyük özdeğerdir. Bu kısım, bunu kesin hâle getiren Perron ve Frobenius teoremini verir ve bu bölümdeki sayıların büyüme hızlarını hesaplar.

## Baskın kök

$a_n$ dizisinin rasyonel üreteç fonksiyonu $P(x)/Q(x)$ olsun, $Q(0) = 1$ olsun ve birbirinden farklı $\lambda_i$ sayılarıyla $Q(x) = \prod_i (1 - \lambda_i x)^{e_i}$ yazın. D1'in basit kesirleri (@rem:gf-partial-fractions) gereğince, büyük $n$ için $a_n$ dizisi $p_i(n) \lambda_i^n$ biçimindeki terimlerin toplamıdır. Burada $p_i$, derecesi $e_i$'den küçük bir polinomdur. Bir $\lambda_i$, örneğin $\rho$, mutlak değerce diğerlerinin hepsinden büyükse ve $e_i = 1$ ise onun terimi baskın çıkar:
$$ a_n = C \rho^n + O(r^n) \quad \text{şu koşulu sağlayan her } r \text{ için: } \lvert \lambda_j \rvert < r < \rho \text{, her } j \ne i , $$ {#eq:tfm-dominant}
burada $C$ bir sabittir ve $P$ polinomunda $1 - \rho x$ çarpanı yoksa $C$ sıfır değildir. Bir çizgedeki yürüyüşler için @prop:tfm-cramer-entries gereğince $\lambda_i$ sayıları $A$ matrisinin özdeğerleridir, çünkü $x^m p_A(1/x) = \prod (1 - \lambda x)$ eşitliği, özdeğerler katlılıklarıyla alınarak geçerlidir. Negatif olmayan elemanlı bir matris için böyle bir $\rho$'nun ne zaman var olduğunu Perron ve Frobenius teoremi söyler.

::: theorem thm:tfm-growth (Perron ve Frobenius) {lean="none: Perron-Frobenius is not in Mathlib, and A2 is not importable from D2"}
$A$, negatif olmayan elemanlı bir kare matris olsun ve bir $A^N$ kuvvetinin bütün elemanları pozitif olsun. O zaman $A$ matrisinin cebirsel katlılığı 1 olan pozitif bir $\rho$ özdeğeri vardır, diğer her $\lambda$ özdeğeri için $\lvert \lambda \rvert < \rho$ olur ve $A \mathbf{v} = \rho \mathbf{v}$ ile $\mathbf{u}^{\mathsf T} A = \rho \mathbf{u}^{\mathsf T}$ eşitliklerini sağlayan, elemanları pozitif $\mathbf{v}$ ve $\mathbf{u}$ vektörleri vardır. Bütün $i$ ve $j$ için, bir $r < \rho$ ile şu eşitlik geçerlidir:
$$ (A^n)_{ij} = \frac{v_i u_j}{\mathbf{u}^{\mathsf T} \mathbf{v}} \, \rho^n + O(r^n) $$
:::

Teoremi ispatsız veriyoruz. Stokastik bir matris için bu ifade, $\rho = 1$ ve $\mathbf{u}$ birler vektörü olmak üzere @thm:perron-positive ile aynıdır; genel hâlini A2 cildi ispatlar. Varsayım, $A$ matrisinin çizgesinin güçlü bağlantılı olduğunu, yani her durumdan her duruma ulaşılabildiğini ve kapalı yürüyüşlerinin uzunluklarının 1'den büyük ortak bir çarpanı olmadığını söyler. Varsayım sağlandığında, herhangi iki durum arasındaki $n$ uzunluklu yürüyüşlerin sayısı $\rho^n$ gibi büyür ve $(\log a_n)/n$ limiti $\log \rho$'dur. Kısıtlı kodların incelenmesinde bu limite kısıtın [entropisi]{.idx} denir; logaritma 2 tabanında alındığında bu, her harfin taşıyabileceği bit sayısıdır.

## Bu bölümün büyüme hızları

Yan yana iki 1 içermeyen kelimeler için matrisin satırları $(1, 1)$ ve $(1, 0)$'dır, karesi pozitiftir ve $\rho$, $\lambda^2 - \lambda - 1$ polinomunun kökü, yani [[golden-ratio|altın oran]] $\varphi \approx 1.618$'dir. Böylece bu kısıt her harf için $\log_2 \varphi \approx 0.694$ bit taşır. Yan yana üç 1 içermeyen kelimelerin büyüme hızı $\lambda^3 - \lambda^2 - \lambda - 1$ polinomunun en büyük kökü, yaklaşık 1.839'dur; öbeklerinin uzunluğu tek sayı olan kelimelerinki ise, sayıları olan $2F_n$'nin de gösterdiği gibi, yine $\varphi$'dir.

4 uzunluklu bir örüntüden kaçınan kelimelerin paydası $x^4 + (1 - 2x) c_w(x)$'tir ve büyüme hızı, bu paydanın en küçük kökünün tersidir. Kendi üzerine daha çok binen örüntülerden daha fazla kelime kaçınır:

| örüntü $w$ | $c_w(x)$ | büyüme hızı | ortalama bekleme süresi |
|---|---|---|---|
| 0011 | $1$ | 1.839 | 16 |
| 0110 | $1 + x^3$ | 1.867 | 18 |
| 0101 | $1 + x^2$ | 1.883 | 20 |
| 0000 | $1 + x + x^2 + x^3$ | 1.928 | 30 |

$3 \times n$ şeridin domino döşemeleri, teoremin kapalı yürüyüşlerin uzunluklarının ortak bir çarpanı olmamasını neden istediğini gösterir. @fig:tfm-domino-states içindeki çizge güçlü bağlantılıdır, ama her kapalı yürüyüşün uzunluğu çifttir, çünkü her adım durumdaki satır sayısını çiftten teke ya da tekten çifte değiştirir. Bu yüzden matrisin hiçbir kuvveti pozitif değildir. Özdeğerleri $\pm \lambda$ çiftleri hâlinde gelir, $t_n$ sayıları tek $n$ için 0'dır ve çift $n$ için $(2 + \sqrt 3)^{n/2}$ gibi, yani yaklaşık $1.932^n$ gibi büyür. @fig:tfm-growth içindeki resim bu sayılardan üçünün logaritmalarını çiziyor.

::: figure fig:tfm-growth {fig=d2-tfm-growth width=0.85}
Yan yana iki 1 içermeyen kelimeler, yan yana üç 1 içermeyen kelimeler ve $3 \times n$ şeridin çift $n$ için domino döşemeleri için $\log_2 a_n$ sayılarının $n$'ye göre grafiği, her biri ayrı renkte. Noktalar, eğimleri $\log_2 \rho$ olan, yani yaklaşık 0.694, 0.879 ve 0.950 olan doğrulara yakın durur.
:::

Kare tahtalar için @eq:tfm-kasteleyn ifadesinin logaritması bir Riemann toplamıdır. Kasteleyn ile Temperley ve Fisher, $n \times n$ tahtanın döşeme sayısının $e^{G n^2/\pi}$ gibi büyüdüğünü buldu; burada $G = 1 - \tfrac{1}{9} + \tfrac{1}{25} - \tfrac{1}{49} + \dots \approx 0.916$ sayısı Catalan sabitidir. Böylece büyük bir tahtanın her karesi sayıya yaklaşık $e^{G/\pi} \approx 1.3385$ çarpanı katar. Genişliği $m$ olan bir transfer matrisi, sütun başına bir büyüme hızı verir ve $m$ büyüdükçe bunun $m$. dereceden kökü bu sayıya yaklaşır.

::: check chk:tfm-growth
1. 0, 1 ve 2 harflerinden oluşan ve yan yana iki harfi eşit olmayan kelimelerin sayısının büyüme hızını bulun.
2. Öbeklerinin uzunluğu tek sayı olan kelimelerin matrisinin bir kuvveti pozitif midir? Cevabı dört durumun çizgesinden açıklayın.
3. Tabloyu kullanarak, 0011 ile 0101 örüntülerinden hangisinden uzunluğu 20 olan daha çok kelimenin kaçındığına karar verin.
:::
