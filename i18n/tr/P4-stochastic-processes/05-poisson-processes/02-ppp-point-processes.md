---
title: "Nokta süreçleri"
source: content/P4-stochastic-processes/05-poisson-processes/02-ppp-point-processes.md
source_hash: "0c3809d3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Noktaların bir listesinin bir sırası vardır ve bu sıranın burada anlamı yoktur. $A$ kümelerindeki noktaların $N(A)$ sayıları önemli olanı korur. Aynı yerdeki iki noktayla da başa çıkarlar.

::: definition def:ppp-point-process (Nokta süreci)
$S$, Borel kümeleri $\mathcal{B}(S)$ olan, boş olmayan bir Polonya uzayı olsun. $\kappa$, değerleri $\{0, 1, 2, \ldots\} \cup \{\infty\}$ içinde olan bir rastgele değişken ve $X_1, X_2, \ldots$ aynı olasılık uzayında, $S$'nin rastgele elemanları olsun. Şunu koyun:
$$ N(A) = \sum_{i=1}^{\kappa} \mathbf{1}_A(X_i) , \qquad A \in \mathcal{B}(S) . $$ {#eq:ppp-counts}
$\bigcup_n S_n = S$ olan ve her bir $n$ için hemen hemen kesin olarak $N(S_n) < \infty$ sağlayan $S_1 \subseteq S_2 \subseteq \cdots$ Borel kümelerinin bulunduğunu varsayın. O zaman $N = (N(A))_{A \in \mathcal{B}(S)}$ ailesi $S$ üzerinde bir **nokta süreci**dir (point process) ve $X_1, \ldots, X_\kappa$ onun noktalarıdır.
:::

::: lean def:ppp-point-process
:::

Her $\omega$ için $A \mapsto N(A)$ dönüşümü birim nokta kütlelerinin $\sum_{i \le \kappa} \delta_{X_i}$ toplamıdır, dolayısıyla bir ölçüdür. Bir nokta süreci, rastgele bir sayma ölçüsüdür. Ölçülebilir bir $f \colon S \to [0, \infty]$ için integral, noktalar üzerinden toplamdır,
$$ \int f \, dN = \sum_{i=1}^{\kappa} f(X_i) , $$ {#eq:ppp-integral}
ve değerleri $[0, \infty]$ içinde olan bir rastgele değişkendir. $S_n$ kümeleri toplamda, örneğin $\mathbb{R}$ üzerinde, sonsuz çok noktaya, ama her parçada sonlu sayıda noktaya izin verir.

## Sayılar dağılımı belirler

Bölüm 1'in diliyle $N$ bir stokastik süreçtir. İndis kümesi bir anlar kümesi değil, $\mathcal{B}(S)$ ailesidir ve durum uzayı $E = \{0, 1, 2, \ldots\} \cup \{\infty\}$'dur. Demek ki dağılımı $E^{\mathcal{B}(S)}$ üzerinde bir olasılıktır. $N$'nin Laplace fonksiyoneli şu dönüşümdür:
$$ L_N(f) = \mathbb{E}\Big[\exp\Big(-\int f \, dN\Big)\Big] , \qquad f \colon S \to [0, \infty] \text{ ölçülebilir} , $$ {#eq:ppp-laplace-functional}
burada $e^{-\infty} = 0$'dır.

::: proposition prop:ppp-law (Ayrık kümelerdeki sayılar dağılımı belirler) {lean="none: the proof that the counts on finitely many sets fix the law needs a pi-system argument on the space of measures, a long argument that is not in Lean yet"}
$N$ ve $N'$, belki farklı olasılık uzaylarında, $S$ üzerinde nokta süreçleri olsun. Aşağıdakiler denktir:

1. $N$ ile $N'$ aynı dağılımlıdır;
2. bütün $k$'ler ve bütün ayrık $A_1, \ldots, A_k$ Borel kümeleri için $(N(A_1), \ldots, N(A_k))$ ve $(N'(A_1), \ldots, N'(A_k))$ vektörleri aynı dağılımlıdır;
3. her ölçülebilir $f \ge 0$ için $L_N(f) = L_{N'}(f)$'dir.

Bu durumda, her ölçülebilir $f \ge 0$ için $\int f \, dN$ ile $\int f \, dN'$ aynı dağılımlıdır.
:::

::: proof
*1'den 3'e ve son iddia.* $f = \sum_j a_j \mathbf{1}_{A_j}$ basit ise $\int f \, dN = \sum_j a_j N(A_j)$, sonlu sayıda sayının bir fonksiyonudur, dolayısıyla dağılımı $N'$ için aynıdır. Genel bir $f$ için $f_n \uparrow f$ olan basit fonksiyonlar alın (@thm:mfn-simple-approx). Her $\omega$ için monoton yakınsaklık gereğince (@thm:mct-monotone) $\int f_n \, dN \uparrow \int f \, dN$'dir. Demek ki her gerçek $t$ için $\{\int f_n \, dN > t\}$ olayları $\{\int f \, dN > t\}$'ye artar ve $\mathbb{P}(\int f \, dN > t)$, $N'$ için aynıdır. İntegrallerin dağılımları aynıdır ve dolayısıyla $L_N$ ile $L_{N'}$'nin değerleri de aynıdır.

*3'ten 2'ye.* $A_1, \ldots, A_k$ ayrık, $s_1, \ldots, s_k \in (0, 1)$ olsun ve $f = \sum_j (-\ln s_j) \mathbf{1}_{A_j}$ alın. O zaman
$$ L_N(f) = \mathbb{E}\big[s_1^{N(A_1)} \cdots s_k^{N(A_k)}\big] = \sum_{n_1, \ldots, n_k} \mathbb{P}(N(A_1) = n_1, \ldots, N(A_k) = n_k) \, s_1^{n_1} \cdots s_k^{n_k} , $$
burada toplam sonlu $n_j$'ler üzerindendir, çünkü $s_j^\infty = 0$'dır. $(0, 1)$ üzerinde sıfır olan bir kuvvet serisinin katsayıları $0$'dır. Bunu her seferinde tek bir değişken için kullanın. Demek ki sonlu değerlerin olasılıkları $N$ ve $N'$ için aynıdır. Aynı şey $A_1, \ldots, A_k$ listesinin her parçası için geçerlidir. Bazı sayıların verilen sonlu değerlerde, ötekilerin sonsuz olması olasılığı böyle terimlerin bir birleşimidir. Örneğin $\mathbb{P}(N(A_1) = n, N(A_2) = \infty) = \mathbb{P}(N(A_1) = n) - \sum_m \mathbb{P}(N(A_1) = n, N(A_2) = m)$'dir.

*2'den 1'e.* $B_1, \ldots, B_m$ herhangi Borel kümeleri olsun. $S$'yi en çok $2^m$ ayrık parçaya, yani $B_i$ kümelerinin ya da tümleyenlerinin boş olmayan kesişimlerine bölerler. Her $N(B_i)$, $B_i$ içindeki parçaların sayılarının toplamıdır. Demek ki $(N(B_1), \ldots, N(B_m))$, ayrık kümelerdeki sayıların belirli bir fonksiyonudur ve dağılımı $N'$ için aynıdır. Sonlu boyutlu dağılımlar aynıdır ve @prop:kext-fdd-determine $\mu_N = \mu_{N'}$ verir.
:::

## Ortalama sayı

::: definition def:ppp-intensity (Yoğunluk ölçüsü)
$S$ üzerindeki bir $N$ nokta sürecinin **yoğunluk ölçüsü** (intensity measure), $A \in \mathcal{B}(S)$ için $\Lambda(A) = \mathbb{E}[N(A)] \in [0, \infty]$'dur.
:::

::: lean def:ppp-intensity
:::

Bu bir ölçüdür: ayrık $A_1, A_2, \ldots$ için her $\omega$'da $N(\bigcup_j A_j) = \sum_j N(A_j)$'dir ve negatif olmayan değişkenlerin bir toplamının beklenen değeri, beklenen değerlerin toplamıdır. $S = \mathbb{R}^d$ ve $\Lambda$'nın bir $\lambda(x)$ yoğunluk fonksiyonu olduğunda, $\lambda(x) \, dx$ değeri $x$'teki küçük bir $dx$ hücresindeki ortalama nokta sayısıdır. Clarke'ın kareleri, her kilometrekare için $537/144 \approx 3.73$ isabetlik sabit yoğunluk fonksiyonunu düşündürür.

::: example ex:ppp-binomial-process (Sabit sayıda nokta)
$X_1, \ldots, X_n$, $\mu$ dağılımlı ve bağımsız olsun ve $\kappa = n$ olsun. O zaman $N(A) \sim \operatorname{Bin}(n, \mu(A))$'dır, dolayısıyla $\Lambda = n \mu$'dür. $S$'yi örten ayrık $A_1, \ldots, A_k$ kümeleri için sayıların dağılımı şu multinom dağılımıdır:
$$ \mathbb{P}(N(A_1) = n_1, \ldots, N(A_k) = n_k) = \frac{n!}{n_1! \cdots n_k!} \, \mu(A_1)^{n_1} \cdots \mu(A_k)^{n_k} , \qquad n_1 + \cdots + n_k = n . $$ {#eq:ppp-multinomial}
:::

Yoğunluk dağılımı belirlemez. $n = 2$ ve nokta kütlesi olmayan bir $\mu$ dağılımı alın ve $X_1, X_2$ noktalarını $X_1, X_1$ noktalarıyla karşılaştırın. İki süreçte de $\Lambda = 2\mu$'dür. Birincisinde, $0 < \mu(A) < 1$ olduğunda $N(A) = 1$ olayının olasılığı pozitiftir. İkincisinde $N(A)$ her zaman $0$ ya da $2$'dir.

::: check chk:ppp-point-processes
1. $N$ bir nokta süreci olsun. Her $A$ Borel kümesi için $\mathbb{P}(N(A) = 0) = \lim_{t \to \infty} L_N(t \mathbf{1}_A)$ olduğunu gösterin.
2. @ex:ppp-binomial-process örneğindeki süreç için $L_N(f)$'yi bulun.
3. $U$, $[0, 1)$ üzerinde düzgün dağılımlı olsun ve $N$'nin noktaları $n \in \mathbb{Z}$ için $U + n$ olsun. Yoğunluğun Lebesgue ölçüsü olduğunu gösterin. $[0, \frac12)$ ve $[1, \frac32)$'deki sayılar bağımsız mıdır?
:::
