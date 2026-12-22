---
title: "Alıştırmalar"
source: content/D4-probabilistic-method/01-first-moment/exercises.md
source_hash: "0c716118"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:fmm-triangles-k6 {level=1}
$K_6$'nın 15 ayrıtını hilesiz paralarla kırmızıya ya da maviye boyayın. Tek renkli üçgenlerin beklenen sayısını bulun. Beklenen değer, $K_6$'nın her boyamasında tek renkli bir üçgen olduğunu ispatlar mı?
:::

::: exercise exr:fmm-three-players {level=1}
$n$ oyunculu rastgele bir turnuvada, 3 oyunculu sabit bir kümenin ortak galibi olmaması olasılığını bulun. $n = 19$ için, ortak galibi olmayan 3-kümelerin beklenen sayısını bulun. $Q_{19}$ turnuvasının $S_3$ özelliği vardır. Bu, birleşim sınırı hakkında ne söyler?
:::

::: exercise exr:fmm-count-ksets {level=1}
$n$ elemanlı bir kümenin $k$ elemanlı $\binom{n}{k}$ alt kümesi olduğunu ve $\binom{n}{k} \le n^k/k! \le (en/k)^k$ eşitsizliklerini gösterin. İki sınırı da $n = 21$ ve $k = 2$ için hesaplayın.
:::

::: exercise exr:fmm-ramsey-ten {level=1}
@prop:fmm-ramsey-sharper önermesinin sınırını $k = 10$ için hesaplayın ve @thm:erdos-lower-bound teoreminin $2^{k/2}$ sınırıyla karşılaştırın.
:::

::: exercise exr:fmm-size-sk {level=2}
$T$, $S_k$ özelliğine sahip $n$ oyunculu bir turnuva olsun, $k \ge 2$. En çok $(n-1)/2$ oyuncuya yenilen bir $v$ oyuncusu seçin ve $W$, $v$'yi yenen oyuncuların kümesi olsun. $W$ üzerindeki turnuvanın $S_{k-1}$ özelliği olduğunu gösterin. $S_k$ özelliğine sahip bir turnuvanın en az $2^{k+1} - 1$ oyuncusu olduğu sonucuna varın.
:::

::: exercise exr:fmm-r-colors {level=2}
$r \ge 2$ olsun. Ayrıt sayısı $r^{k-1}$'den küçük olan her $k$-düzgün hiperçizgenin noktalarının, tek renkli ayrıtı olmayan $r$ renkli bir boyaması olduğunu gösterin. Bu, @thm:fmm-property-b-lower teoremini genişletir.
:::

::: exercise exr:fmm-m-k-strict {level=2}
$k \ge 2$ için $m(k) \ge 2^{k-1} + 1$ olduğunu gösterin. *İpucu:* $|E| = 2^{k-1}$ ise tek renkli ayrıtların beklenen sayısı 1'dir; bütün noktaları kırmızı olan boyamaya bakın.
:::

::: exercise exr:fmm-cyclic-triangles {level=2}
Bir turnuvanın döngüsel üçgeni, her birinin öteki ikisinden birini yendiği 3 oyunculu bir kümedir. En az $\binom{n}{3}/4$ döngüsel üçgeni olan $n$ oyunculu bir turnuva bulunduğunu @prop:fmm-szele önermesinin yöntemiyle gösterin.
:::

::: exercise exr:fmm-bipartite-half {level=2}
$m$ ayrıtlı her çizgenin en az $m/2$ ayrıtlı, iki parçalı bir alt çizgesi olduğunu gösterin. İspatınızı @prop:large-cut ile karşılaştırın.
:::

::: exercise exr:fmm-sum-free-real {level=2}
@thm:fmm-sum-free teoreminin bir biçimi için rastgele bir gerçek sayıyla ikinci bir ispat verin. $\alpha$'yı $[0, 1)$'de düzgün dağılımla seçin ve $\alpha b$'nin kesirli kısmı $(1/3, 2/3)$ açık aralığında olan $b \in B$'leri tutun. En az $n/3$ elemanlı bir toplamsız alt küme veren bir $\alpha$ bulunduğunu gösterin.
:::

::: exercise exr:fmm-property-b-best-v {level=3}
@thm:fmm-property-b-upper teoreminin ispatını, çift ya da tek, keyfî bir $v \ge 2k$ nokta sayısıyla yeniden yapın. $m(k) \le \lfloor v \ln 2/p_v \rfloor + 1$ olduğunu gösterin; burada $p_v$, $\big(\binom{a}{k} + \binom{v-a}{k}\big)/\binom{v}{k}$ ifadesinin $0 \le a \le v$ üzerindeki en küçük değeridir. $k = 3$ için en iyi sınırı veren $v \le 12$ sayısını bulun.
:::

::: exercise exr:fmm-critical-graphs {level=3}
Bir çizgenin köşe örtüsü, her ayrıtla kesişen bir köşe kümesidir. $G$, en küçük köşe örtüsünün $b + 1$ köşesi olan bir çizge olsun; hangi ayrıtı çıkarılırsa çıkarılsın, geriye $b$ köşeli bir köşe örtüsü olan bir çizge kalsın. $G$'nin en çok $\binom{b+2}{2}$ ayrıtı olduğunu @thm:fmm-set-pairs ile gösterin ve bunun keskin olduğu bir çizge bulun.
:::

::: exercise exr:fmm-multipartite {level=3}
$r \ge 2$ olsun ve $K_{r \times n}$, her parçasında $n$ köşe olan tam $r$-parçalı çizge olsun. $r n (1 - 1/r)^k < 1$ olduğunda $K_{r \times n}$'nin $k$-seçilebilir olduğunu gösterin. Bu, $r = 2$ için ne verir?
:::

::: exercise exr:fmm-transitive {level=3}
Her $n \ge 2$ için, $2 \log_2 n + 1$'den çok oyunculu hiçbir geçişli alt turnuvası olmayan $n$ oyunculu bir turnuva bulunduğunu gösterin. Bunu, $n$ oyunculu her turnuvanın $\lfloor \log_2 n \rfloor + 1$ oyunculu bir geçişli alt turnuvası olması olgusuyla karşılaştırın.
:::

::: exercise exr:fmm-tournament-constant {level=4}
@thm:fmm-erdos-tournament teoreminin ikinci iddiasını keskinleştirin. Her $\varepsilon > 0$ için şu koşulu sağlayan bir $k_0$ olduğunu gösterin: $k \ge k_0$ için her $n \ge (1 + \varepsilon) (\ln 2) k^2 2^k$, @eq:fmm-tournament-bound eşitsizliğini sağlar. (Kaynak: [@erdos1963].)
:::

::: exercise exr:fmm-local-coloring {level=4}
$H$, her ayrıtı en çok $d$ başka ayrıtla kesişen $k$-düzgün bir hiperçizge olsun ve $e (d + 1) 2^{1-k} \le 1$ olsun. $H$'nin ayrıt sayısı $2^{k-1}$'den çok daha büyük olabildiği hâlde $H$'nin B özelliği olduğunu gösterin. (Kaynak: [@erdoslovasz1975].)
:::

::: exercise exr:fmm-compute-s2 {level=2 compute=true}
6 oyunculu $2^{15}$ turnuvanın hiçbirinin $S_2$ özelliği olmadığını @alg:fmm-tournament-search ile kontrol edin. Sonra $Q_7$ karesel kalan turnuvasının $S_2$ özelliğine sahip olduğunu, $S_3$ özelliğine sahip olmadığını ve oyuncularının her ikilisinin tek bir ortak galibi olduğunu @alg:fmm-property-sk ile kontrol edin.
:::

::: exercise exr:fmm-lean-union {level=2 lean=true}
Mathlib'de `MeasureTheory.measure_biUnion_finset_le`, sonlu bir birleşimin ölçüsünün en çok ölçülerin toplamı olduğunu söyler. Bunu kullanarak birleşim sınırını bu bölümün kullandığı biçimde ispatlayın. $i \in s$ için $A_i$ olaylarının her birinin ölçüsü en çok $q$ ise birleşimlerinin ölçüsü en çok $|s| \, q$'dur.

```lean
open MeasureTheory

example {Ω ι : Type*} [MeasurableSpace Ω] (μ : Measure Ω) (s : Finset ι) (A : ι → Set Ω)
    (q : ENNReal) (h : ∀ i ∈ s, μ (A i) ≤ q) :
    μ (⋃ i ∈ s, A i) ≤ s.card * q := by
  sorry
```
:::
