---
title: Kompakt bir uzay
source: content/D7-extremal-combinatorics/11-graph-limits/04-glim-compactness.md
source_hash: "66009cae"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir bölüntü üzerinde ortalamalar

$\mathcal{P}$, $[0, 1]$ aralığının $S_1, \dots, S_k$ Borel kümelerine sonlu bir bölüntüsü, $W$ da bir grafon olsun. $W_{\mathcal{P}}$, $S_i \times S_j$ üzerindeki değeri $W$'nin bu küme üzerindeki ortalaması olan, $\lvert S_i \rvert \lvert S_j \rvert = 0$ ise 0 olan fonksiyon olsun. Bu da bir grafondur. Bu fonksiyon, karenin $S_i \times S_j$ kümelerine bölüntüsü için $W$'nin koşullu beklenen değeridir (@prop:cexp-partition). @fig:glim-martingale bunu aralıklara bölüntüler için gösteriyor.

::: figure fig:glim-martingale {fig=d7-glim-martingale width=1}
$W(x, y) = \min(x, y) / \max(x, y)$ grafonunun, kenarları $\frac{1}{2}$, $\frac{1}{4}$ ve $\frac{1}{8}$ olan kareler üzerindeki ortalamaları ve $W$'nin kendisi. Bir karenin grisi, bir sonraki resimdeki dört dörtte birinin grilerinin ortalamasıdır. Bu yüzden resimler bir martingal oluşturur.
:::

Bölüm 4'teki zayıf düzenlilik lemmasının grafonlar için, aynı ispatla elde edilen bir biçimi vardır. @exr:glim-weak bunu ister.

::: lemma lem:glim-weak (Grafonlar için zayıf düzenlilik lemması)
$W$ bir grafon, $0 < \varepsilon \le 1$ ve $\mathcal{P}_0$, $[0, 1]$ aralığının $m_0$ Borel kümesine bir bölüntüsü olsun. O zaman $\mathcal{P}_0$ bölüntüsünün, en çok $m_0 \, 4^{1/\varepsilon^2}$ parçalı ve $\lVert W - W_{\mathcal{P}} \rVert_\square \le \varepsilon$ koşulunu sağlayan bir $\mathcal{P}$ inceltmesi vardır.
:::

Parça sayısı $W$'ye bağlı değildir. Bir grafon dizisinin limitinin olmasının nedeni budur: bir $\varepsilon$ hatası farkıyla her terim sınırlı sayıda gerçek sayıyla betimlenir ve gerçek sayıların sınırlı dizilerinin yakınsak alt dizileri vardır.

## Teorem

::: theorem thm:glim-compactness (Lovász ve Szegedy)
Grafonların her $W_1, W_2, \dots$ dizisi için, $\delta_\square(W_{n_j}, U) \to 0$ olacak şekilde bir $(W_{n_j})$ alt dizisi ve bir $U$ grafonu vardır.
:::

Demek ki denk grafonların sınıflarının metrik uzayı kompakttır.

::: proof
Plan: her $W_n$'ye, $k$ adımındaki hata $\frac{1}{k}$ olacak şekilde, iç içe bölüntüler üzerindeki ortalamalarla yaklaşın. $[0, 1]$ aralığını, parçalar aralık olacak şekilde yeniden düzenleyin. Ortalamaların her $k$ için yakınsadığı bir alt dizi seçin. Ortalamaların limitleri bir martingal oluşturur ve bu martingalin limiti $U$'dur.

*Adım 1: iç içe bölüntüler.* $n$'ye bağlı olmayan $1 = m_0 \le m_1 \le m_2 \le \dots$ doğal sayıları ve her $n$ için $[0, 1]$ aralığının $\mathcal{P}_{n,0}, \mathcal{P}_{n,1}, \dots$ bölüntüleri vardır. $\mathcal{P}_{n,0}$ bölüntüsünün tek bir parçası vardır. $k \ge 1$ için $\mathcal{P}_{n,k}$ bölüntüsü $\mathcal{P}_{n,k-1}$ bölüntüsünü inceltir, $m_k$ parçası vardır ve şunu sağlar:
$$ \lVert W_n - (W_n)_{\mathcal{P}_{n,k}} \rVert_\square \le \frac{1}{k} \qquad (k \ge 1) . $$ {#eq:glim-nested}
Bu, $\varepsilon = \frac{1}{k}$ alınarak @lem:glim-weak ile elde edilir. Boş parçalara izin veririz ve $\mathcal{P}_{n,k-1}$ bölüntüsünün her parçası aynı $r_k$ sayıda parçaya bölünecek, yani $m_k = r_k m_{k-1}$ olacak şekilde boş parçalar ekleriz. $\mathcal{P}_{n,k}$ bölüntüsünün parçalarını $1, \dots, m_k$ ile öyle numaralarız ki ilk $r_k$ parça $\mathcal{P}_{n,k-1}$ bölüntüsünün 1 numaralı parçasında, sonraki $r_k$ parça 2 numaralı parçasında bulunur ve bu böyle sürer.

*Adım 2: aralıklar.* $n$'yi sabit tutalım ve @lem:glim-rearrange içindeki 3 numaralı maddeyi bu numaralamayla $\mathcal{P}_{n,n}$ bölüntüsüne uygulayalım. $k \le n$ olmak üzere $\mathcal{P}_{n,k}$ bölüntüsünün her parçası, $\mathcal{P}_{n,n}$ bölüntüsünün ardışık parçalarının bir birleşimidir. Bu yüzden $[0, 1]$ aralığının aynı yeniden düzenlemesi, $k \le n$ olan bütün $\mathcal{P}_{n,k}$ bölüntülerinin parçalarını, sıfır ölçülü kümeler farkıyla, numaralarının sırasında duran aralıklara dönüştürür. Bu düzenleme ne $W_n$'nin sınıfını ne de @eq:glim-nested eşitsizliğini değiştirir. Dolayısıyla bundan sonra bütün $k \le n$ için $\mathcal{P}_{n,k}$ bölüntüsünün bu sırada duran aralıklardan oluştuğunu varsayabiliriz. Bu aralıkları yarı açık, $[a, b)$ biçiminde alırız ve 1 noktasını dışarıda bırakırız.

*Adım 3: bir alt dizi.* $k \le n$ için $W_{n,k} = (W_n)_{\mathcal{P}_{n,k}}$ basamak fonksiyonu, hepsi $[0, 1]$ içinde olan $m_k - 1$ aralık uç noktası ve $m_k^2$ değerle verilir. $k = 1$ için, bu sayıların boyunca yakınsadığı bir alt dizi vardır. Ondan $k = 2$ için bir alt dizi alırız ve böyle devam ederiz. Köşegen dizisi her $k$ için yakınsar. Bir indisten tasarruf etmek için ona yine $W_1, W_2, \dots$ deriz. $k$ için bulunan sayıların limitleri, $[0, 1)$ aralığının, bazıları belki boş olan $m_k$ aralığa bir $\mathcal{Q}_k$ bölüntüsünü ve bir $U_k$ basamak fonksiyonunu tanımlar. Bütün $n$ için $\mathcal{P}_{n,k}$ aynı numaralamayla $\mathcal{P}_{n,k-1}$ bölüntüsünü incelttiğinden, $\mathcal{Q}_k$ da $\mathcal{Q}_{k-1}$ bölüntüsünü inceltir. $(x, y)$, $\mathcal{Q}_k$ bölüntüsünün bir bloğunun sınırında değilse, $n \to \infty$ için $W_{n,k}(x, y) \to U_k(x, y)$ olur. @cor:mct-bounded gereğince
$$ \lVert W_{n,k} - U_k \rVert_1 \to 0 \qquad (n \to \infty) \quad \text{her sayı için: } k . $$ {#eq:glim-step-limit}

*Adım 4: bir martingal.* $R$, $\mathcal{Q}_k$ bölüntüsünün pozitif alanlı bir bloğu, $R_n$ de $\mathcal{P}_{n,k}$ bölüntüsünün aynı numaralı bloğu olsun. $n > k$ için $W_{n,k}$ ve $W_{n,k+1}$ fonksiyonları $W_n$'nin bloklar üzerindeki ortalamalarıdır ve $R_n$ her ikisinin de bloklarının bir birleşimidir. Bu yüzden $\int_{R_n} W_{n,k+1} = \int_{R_n} W_n = \int_{R_n} W_{n,k}$ olur. $R_n \mathbin{\triangle} R$ kümesinin alanı 0'a gider ve @eq:glim-step-limit ile $\int_R U_{k+1} = \int_R U_k$ elde ederiz. $R$ üzerinde $U_k$ fonksiyonu sabittir. @prop:cexp-partition gereğince $U_1, U_2, \dots$ dizisi, Lebesgue ölçüsüyle birlikte kare üzerinde, $\mathcal{Q}_1, \mathcal{Q}_2, \dots$ bölüntülerinin pozitif alanlı bloklarının ürettiği sonlu σ-cebirler için bir martingaldir. (Her adımın sonlu sayıdaki sıfır ölçülü bloğunu göz ardı ederiz.) Değerleri $[0, 1]$ içindedir. $p = 2$ alınarak @prop:mconv-lp gereğince, hemen her yerde ve $L^2$ içinde, dolayısıyla $L^1$ içinde de $U_k \to U$ olan bir $U$ fonksiyonu vardır. $U_k$ fonksiyonları simetriktir ve değerleri $[0, 1]$ içindedir, bu yüzden sıfır ölçülü bir küme üzerinde yapılan bir değişiklikten sonra $U$ bir grafondur.

*Adım 5: uzaklık.* $k \le n$ için
$$ \delta_\square(W_n, U) \le \lVert W_n - W_{n,k} \rVert_\square + \lVert W_{n,k} - U_k \rVert_1 + \lVert U_k - U \rVert_1 . $$
Birinci terim en çok $\frac{1}{k}$ olur. $n \to \infty$ için ikinci terim 0'a gider. Bu yüzden her $k$ için $\limsup_n \delta_\square(W_n, U) \le \frac{1}{k} + \lVert U_k - U \rVert_1$ olur ve sağ taraf $k \to \infty$ için 0'a gider.
:::

İspat iki parçalı bir makinedir. Zayıf lemma her $k$ için sonlu sayıda sayı verir, martingal de farklı $k$ değerleri için bulunan limitleri bir araya getirir. Parça sayısı üzerindeki sınır ayrıntılı olarak kullanılmadı. Yalnızca bütün $n$ için aynı olması gerekiyordu.

Aynı önerme $L^1$ normu için, yeniden düzenlemelerden sonra bile yanlıştır (@exr:glim-not-l1-compact). Yeniden düzenlemeler dışarıda bırakılırsa da yanlıştır: aşağıdaki ikinci soruya bakın.

::: check chk:glim-compactness
1. $W(x, y) = xy$ olsun ve $\mathcal{P}$, $[0, 1]$ aralığının iki yarısından oluşsun. $W_{\mathcal{P}}$ fonksiyonunu bulun ve $W$ ile $W_{\mathcal{P}}$ grafonlarının ayrıt yoğunluğunun aynı olduğunu kontrol edin.
2. $x$ ve $y$'nin $n$'inci ikili basamakları eşitse $W_n(x, y) = 1$, değilse 0 olsun. $\delta_\square(W_n, W_1)$ uzaklığını bulun ve $n \ne m$ için $\lVert W_n - W_m \rVert_\square \ge \frac{1}{16}$ olduğunu gösterin.
3. İspat, grafonların değerlerinin sınırlı bir aralıkta olduğunu nerede kullanıyor?
:::
