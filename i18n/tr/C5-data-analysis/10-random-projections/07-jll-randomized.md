---
title: "Rastgele tekil değer ayrışımı ve en yakın komşular"
source: content/C5-data-analysis/10-random-projections/07-jll-randomized.md
source_hash: "44dd0e4c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Rastgele izdüşümler, C3'ün rastgele tekil değer ayrışımının ve en yakın komşular için hızlı aramaların içindedir. Kısım, martingaller üzerine bir Bağlantı kısmıyla biter.

## Bir rastgele izdüşüm olarak görüntü kümesi bulucu

Bu kısımda, C3'teki gibi, $A$ matrisi $m \times n$ boyutludur, $k$ hedef rank, $p$ ise fazla örneklemedir. @alg:svdc-randomized algoritmasının 1. ve 2. satırları, $\ell = k + p$ olmak üzere, elemanları bağımsız standart normal olan $n \times \ell$ boyutlu bir $\Omega$ matrisi çeker ve $A \Omega$'nın sütunlarının bir ortonormal tabanı olan $Q$'yu alır. $A\Omega$'nın $i$ numaralı satırı $a_i^{\mathsf T} \Omega = (\Omega^{\mathsf T} a_i)^{\mathsf T}$'dir; burada $a_i^{\mathsf T}$, $A$'nın $i$ numaralı satırıdır. Demek ki $A \Omega$'nın satırları, $A$'nın satırlarının, $\mathbb{R}^\ell$'ye Gauss türünde bir rastgele izdüşümden sonraki hâlidir; yalnızca $1/\sqrt{\ell}$ çarpanı yoktur.

İzdüşürülmüş veri $A$'nın baştaki kısmını neden korur? $A = U \Sigma V^{\mathsf T}$ bir tekil değer ayrışımı olsun; $V_1$ ilk $k$ sağ tekil vektörü, $V_2$ ötekileri içersin. O zaman şu geçerlidir:
$$ A \Omega = U_1 \Sigma_1 \Omega_1 + U_2 \Sigma_2 \Omega_2 , \qquad \Omega_1 = V_1^{\mathsf T} \Omega , \quad \Omega_2 = V_2^{\mathsf T} \Omega . $$
$k \times \ell$ boyutlu $\Omega_1$ matrisi, @sec:jll-subspace kısmındaki $GU$ gibi, Gauss türündedir. Birinci terim baştaki $k$ sol tekil vektörü gerer; $\Omega_1$'in en küçük tekil değeri küçük olmadığında ikinci terim onu az bozar. Gordon teoremi gereğince bu tekil değerin beklenen değeri en az $\sqrt{\ell} - \sqrt{k}$'dir ve bu, $p > 0$ olduğunda pozitiftir. N. Halko, P. Martinsson ve J. Tropp bunu @prop:svdc-randomized önermesinin @eq:svdc-hmt sınırına dönüştürür [@halko2011].

@fig:jll-randomized içindeki resim sınırı, $1797 \times 1024$ boyutlu bir matris olan merkezlenmiş bit eşlemler üzerinde, $k = 10$ ile test eder. @thm:eym-mirsky-approximation gereğince 10 ranklı en küçük hata $343.4$'tür.

::: figure fig:jll-randomized {fig=c5-jll-randomized width=1}
C3'ün rastgele görüntü kümesi bulucusu, merkezlenmiş bit eşlemler üzerinde, $k = 10$ ve 0'dan 20'ye kadar $p$ için, 20 Gauss matrisi $\Omega$ ile (tohum 15). Bir nokta, $\lVert A - QQ^{\mathsf T} A \rVert_F$ hatasının 343.4 olan en küçük hataya oranıdır; sürekli çizgi 20 oranın ortalamasıdır. Kesikli eğri @prop:svdc-randomized önermesinin $(1 + k/(p - 1))^{1/2}$ sınırıdır.
:::

$p = 10$ için ortalama oran 1.109'dur, sınır ise 1.453'tür. 20 çekilişin noktaları ortalamalarına yakındır.

## En yakın komşular

Bölüm 5'teki en yakın komşularla sınıflandırma, bir noktayı saklanan bütün noktalarla karşılaştırır. Bir rastgele izdüşüm her karşılaştırmanın maliyetini $d$'den $k$'ye indirir ve bulduğu komşu neredeyse en yakın komşudur. $x_j$, $x_i$'ye en yakın nokta ve $x_{j'}$, görüntüsü $f(x_i)$'ye en yakın olan nokta olsun. O zaman şu geçerlidir:
$$ (1 - \varepsilon) \lVert x_i - x_{j'} \rVert^2 \le \lVert f(x_i) - f(x_{j'}) \rVert^2 \le \lVert f(x_i) - f(x_j) \rVert^2 \le (1 + \varepsilon) \lVert x_i - x_j \rVert^2 . $$
Demek ki $\lVert x_i - x_{j'} \rVert^2 \le \frac{1 + \varepsilon}{1 - \varepsilon} \lVert x_i - x_j \rVert^2$'dir. Bu, yine @thm:jll-sketch teoreminin eşitsizlik zinciridir. P. Indyk ve R. Motwani, yaklaşık en yakın komşu aramalarını bu fikir üzerine kurdu [@indyk1998].

Sınır, sıralamalar hakkında değil, uzaklıklar hakkındadır. @alg:jll-knn-recall, izdüşümdeki en yakın 10 komşudan gerçek en yakın 10 komşu arasında olanların payını ölçer; eşitliklere gerçek uzaklık karesi karar verir.

::: algorithm alg:jll-knn-recall (En yakın komşuların geri getirme oranı)
1. $i = 1, \dots, n$ için: $\tau_i \leftarrow$ $j \ne i$ üzerinde $\lVert x_i - x_j \rVert^2$ değerlerinin 10. en küçüğü
2. noktaları $z_1, \dots, z_n$ noktalarına izdüşürün
3. $h \leftarrow 0$
4. $i = 1, \dots, n$ için:
5. | $N_i \leftarrow$ $j \ne i$ indislerinden, $\lVert z_i - z_j \rVert^2$ değeri en küçük olan 10 tanesi
6. | $h \leftarrow h +$ $\lVert x_i - x_j \rVert^2 \le \tau_i$ olan $j \in N_i$'lerin sayısı
7. $h / (10 n)$ geri getirme oranını döndürün
:::

`examples/C5/sketch/pairs.go` içindeki `Recall` fonksiyonu bu adımları izler. @fig:jll-neighbours içindeki resim, bit eşlemler üzerindeki geri getirme oranını gösterir.

::: figure fig:jll-neighbours {fig=c5-jll-neighbours width=1}
Bit eşlemlerin en yakın 10 komşusunun geri getirme oranı, $k$'ye karşı. Sürekli çizgi ilk $k$ temel doğrultu üzerindeki skorları, kesikli çizgi @fig:jll-distortion içindeki Gauss matrisinin ilk $k$ satırını kullanır.
:::

Gauss dönüşümü $k = 40$, 160 ve 400 için komşuların 0.504, 0.732 ve 0.827'lik paylarını bulur; temel bileşen skorları 0.859, 0.941 ve 0.988'ini bulur. $k = 400$ için bile bozulma 0.347'dir ve bu, çoğu kez en yakın 10 komşunun uzaklıkları arasındaki bağıl boşluklardan büyüktür.

## Bağlantı: adımları sınırlı martingaller {#sec:jll-link-p3 link=P3}

Bu bölümün her kuyruk sınırı bağımsızlığa dayanır. P3 Olasılık Teorisi, terimlerin bağımsız olmasının gerekmediği bir sınır ispatlar. Bu cildin sonraki kısımları bu kısma dayanmaz.

$M_0, M_1, \dots, M_n$ bir martingal olsun: her $D_i = M_i - M_{i-1}$ adımının, $M_0, \dots, M_{i-1}$ verildiğinde koşullu beklenen değeri 0'dır. $\lvert D_i \rvert \le c_i$ olsun. Azuma ve Hoeffding'in eşitsizliği şunu söyler:
$$ P(\lvert M_n - M_0 \rvert \ge s) \le 2 \exp\Big( -\frac{s^2}{2 \sum_i c_i^2} \Big) . $$
İspat, @thm:jll-subgaussian-sum teoreminin her seferinde bir adım ilerleyen ispatıdır. Geçmiş verildiğinde Hoeffding lemması $D_i$'nin koşullu moment üreten fonksiyonunu $e^{c_i^2 t^2/2}$ ile sınırlar ve çarpım kuralının yerini koşullu beklenen değerler alır.

::: check chk:jll-randomized
1. $A\Omega$'nın satırları neden $A$'nın satırlarının bir rastgele izdüşümüdür?
2. En yakın komşular için sınırda hangi adım, $x_{j'}$'nün izdüşürülmüş uzayda en yakın nokta olduğunu kullanır?
3. @alg:jll-knn-recall neden bir komşuyu indisine göre değil, gerçek uzaklık karesine göre sayar?
:::
