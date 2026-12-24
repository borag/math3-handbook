---
title: Düzgün yasa
source: content/P8-high-dimensional-probability/09-vc-dimension/05-vcu-uniform.md
source_hash: "76b4c80f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Simetrileştirme, hatanın yerine örneklem üzerindeki işaretli toplamları koyar. Büyüme fonksiyonu, farklı toplamların az sayıda olduğunu söyler ve az sayıda alt Gauss değişkenin maksimumu küçüktür.

::: theorem thm:vcu-uniform (Bir küme sınıfı için düzgün yasa) {lean="none: Mathlib has no symmetrization and no bound for the mean of a maximum"}
$\mathcal{A}$, supremum kuralına uyan ve büyüme fonksiyonu $\Pi$ olan bir küme sınıfı olsun. O zaman her $P$ dağılımı ve her $N \ge 1$ için şu geçerlidir:
$$ \mathbb{E} \sup_{A \in \mathcal{A}} \lvert P_N(A) - P(A) \rvert \le 2 \sqrt{\frac{2 \log(2 \Pi(N))}{N}} . $$ {#eq:vcu-uniform}
$\mathcal{A}$ sınıfının VC boyutu $d$ ise ve $N \ge d \ge 1$ ise, $\log(2 \Pi(N)) \le \log 2 + d \log(eN/d)$ olur.
:::

::: proof
@thm:vcu-symmetrization gereğince şunu göstermek yeterlidir:
$$ \mathbb{E} \sup_{A \in \mathcal{A}} \Big\lvert \frac1N \sum_{i=1}^N \varepsilon_i \mathbf{1}_A(X_i) \Big\rvert \le \sqrt{\frac{2 \log(2\Pi(N))}{N}} . $$
İşaretler örneklemden bağımsızdır, bu yüzden örneklemi sabit tutup önce işaretler üzerinden ortalama alabiliriz. Sabit tutulan bir örneklem için $t = (\mathbf{1}_A(X_1), \ldots, \mathbf{1}_A(X_N))$ vektörlerinin $T$ kümesi sonludur ve en çok $\Pi(N)$ elemanı vardır. $V_t = \frac1N \sum_i \varepsilon_i t_i$ diyelim. $\cosh u \le e^{u^2/2}$ ve $t_i \in \{0, 1\}$ olduğundan şunu buluruz:
$$ \mathbb{E} e^{\lambda V_t} = \prod_{i=1}^N \cosh\Big( \frac{\lambda t_i}{N} \Big) \le e^{\lambda^2/(2N)} \qquad (\lambda \in \mathbb{R}) . $$
Böylece @prop:sgv-maximum önermesinin ikinci maddesi, $\sigma = 1/\sqrt N$ ile, $\mathbb{E} \max_{t \in T} \lvert V_t \rvert \le \sqrt{2 \log(2\Pi(N))/N}$ verir. Bu her örneklem için geçerlidir ve örneklem üzerinden ortalama almak @eq:vcu-uniform eşitsizliğini ispatlar. Son iddia @eq:vcu-sauer eşitsizliğidir.
:::

Logaritmanın içindeki $2$ çarpanı mutlak değerden gelir. Mutlak değer olmadan, @prop:sgv-maximum önermesinin birinci maddesi şunu verir:
$$ R_N(\mathcal{A}) \le \sqrt{\frac{2 \log \Pi(N)}{N}} , $$ {#eq:vcu-one-sided}
burada $R_N(\mathcal{A})$, göstergelerin Rademacher karmaşıklığıdır.

::: example ex:vcu-ten-thousand (Yarı düzlemler ve 10 000 nokta)
$P$, $\mathbb{R}^2$ üzerinde yoğunluğu olan bir dağılım ve $N = 10\,000$ olsun. @eq:vcu-sauer içindeki toplam $d = 3$ için $1.67 \cdot 10^{11}$ olur ve @eq:vcu-uniform $0.146$ verir. Örneklem $1$ olasılıkla genel konumdadır. Bu yüzden ispatta $\Pi(N)$ yerine @eq:vcu-count ile bulunan $c(N) = 99\,990\,002$ sayısını kullanabiliriz ve sınır $0.124$ olur. Standart Gauss dağılımı ve $N = 1000$ için $c(N)$ ile elde edilen sınır $0.341$ olur. Simülasyonla üretilen $20$ örneklem üzerinden ortalama $0.0425$ olur, yani sekiz kat daha azdır.
:::

$\sqrt{d/N}$ çarpanı kaldırılamaz: $N \ge d \ge 2$ için öyle bir $P$ dağılımı vardır ki en büyük hatanın ortalaması en az $\frac{1}{2\sqrt{10}} \sqrt{d/N}$ olur (@exr:vcu-lower).

@prop:vcu-tail gereğince, aynı sınırın $\sqrt{2 \log(1/\delta)/N}$ fazlası, en az $1 - \delta$ olasılıkla hatanın kendisi için geçerlidir. $\delta = N^{-2}$ alınırsa, Borel ile Cantelli'nin birinci lemması (@thm:borel-cantelli-first), supremum kuralına uyan ve VC boyutu sonlu olan her sınıf için hatanın hemen hemen kesin olarak $0$'a yakınsadığını gösterir. Yarı doğrular için bu, yine Glivenko ile Cantelli'nin teoremidir.

## Hangi sınıfların düzgün yasası vardır?

@eq:vcu-uniform sınırı $P$ dağılımını içermez. Bunu tanım olarak alıyoruz. Bir $\mathcal{A}$ sınıfı aşağıdaki koşulu sağlıyorsa, bu sınıf bir **düzgün büyük sayılar yasası** (uniform law of large numbers) sağlar denir:
$$ \sup_P \, \mathbb{E} \sup_{A \in \mathcal{A}} \lvert P_N(A) - P(A) \rvert \to 0 \qquad (N \to \infty) , $$ {#eq:vcu-uniform-law}
burada birinci supremum, $S$ üzerindeki bütün olasılık ölçüleri üzerinden alınır. Yani aynı hız bütün $P$'ler için geçerlidir.

::: theorem thm:vcu-characterization (Sonlu boyut ve düzgün yasalar) {lean="none: Mathlib has no uniform law for a class of sets"}
$\mathcal{A}$, supremum kuralına uyan bir küme sınıfı olsun. Bu sınıf, ancak ve ancak VC boyutu sonlu ise bir düzgün büyük sayılar yasası sağlar. Boyut sonsuzsa, @eq:vcu-uniform-law içindeki $P$ üzerinden supremum her $N$ için $1$'e eşittir.
:::

::: proof
$d$ boyutu sonlu olsun. $d \ge 1$ ise, @eq:vcu-uniform sınırı $N \ge d$ için, her $P$ için, en çok $2 \sqrt{2(\log 2 + d \log(eN/d))/N}$ olur ve bu $0$'a yakınsar. $d = 0$ ise $\Pi(N) = 1$ olur ve @eq:vcu-uniform sınırı yine $0$'a yakınsar.

Boyut sonsuz olsun. $N$'yi ve bir $M > N$ sayısını sabit tutalım. Parçalanan, $M$ noktalı bir $F$ kümesi vardır. $P$, $F$ üzerindeki düzgün dağılım olsun. $P$'den alınan bir örneklem için $D \subset F$, $X_1, \ldots, X_N$ değerlerinin kümesi olsun. Sınıf $D$'yi kesip çıkarır, bu yüzden $A \cap F = D$ olan bir $A \in \mathcal{A}$ vardır. O zaman $P_N(A) = 1$ ve $P(A) = \lvert D \rvert / M \le N/M$ olur. Demek ki en büyük hata her örneklem için en az $1 - N/M$ olur ve $M$ keyfîdir.
:::

Tek bir $P$ dağılımı için sınıf daha büyük olabilir. $\mathcal{A}$, $S = \{1, 2, \ldots\}$ kümesinin bütün alt kümelerini içersin. Boyutu sonsuzdur ve sayılabilir alt sınıf olarak sonlu kümeler alındığında supremum kuralına uyar. Kütleleri $p_k$ olan bir $P$ dağılımı için en büyük hata $\frac12 \sum_k \lvert P_N(\{k\}) - p_k \rvert$ olur ve $k$ teriminin ortalaması en çok $\min(2p_k, \sqrt{p_k/N})$ olur. Böylece, $k$ üzerinden toplam için baskın yakınsaklık gereğince, en büyük hatanın ortalaması her $P$ için $0$'a yakınsar. Ama hız $P$'ye bağlıdır ve hiçbir hız bütün dağılımlar için geçerli değildir.

::: check chk:vcu-uniform
1. @thm:vcu-uniform ispatının hangi adımlarında $\Pi(N)$'nin $\mathcal{A}$ içindeki kümeleri değil, $N$ noktadaki vektörleri sayması önemlidir?
2. Bir sınıfın VC boyutu $10$'dur. $N = 10^6$ için en büyük hatanın ortalamasına bir sınır bulun.
3. $\mathcal{A}$, @ex:vcu-sine örneğindeki sınıf olsun. Yoğunluğu olan, sabit tutulan bir $P$ için düzgün yasanın geçerli olduğu ya da olmadığı @thm:vcu-characterization teoreminden çıkar mı?
:::
