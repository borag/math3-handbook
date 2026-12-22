---
title: "Alıştırmalar"
source: content/D4-probabilistic-method/05-local-lemma/exercises.md
source_hash: "ed9befb7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:lll-symmetric-numbers {level=1}
10-düzgün bir hiperçizgenin her ayrıtı en çok 100 başka ayrıtla kesişir. @eq:lll-property-b koşulunu kontrol edin. @thm:lll-property-b teoreminin $k = 10$ ve $k = 11$ için izin verdiği en büyük $d$ kaçtır?
:::

::: exercise exr:lll-3sat-dependencies {level=1}
@thm:lll-ksat, bir 3-SAT formülüne hangi $d$'ler için uygulanır? Her tümcesinin en çok bir başka tümceyle ortak değişkeni olan bir 3-SAT formülünün sağlanabilir olduğunu doğrudan gösterin.
:::

::: exercise exr:lll-union-fails {level=1}
$k \ge 5$ olsun ve $H$, her ayrıtı en çok $2^{k - 3}$ başka ayrıtla kesişen, $m \ge 2^{k - 1}$ ayrıtlı bir $k$-düzgün hiperçizge olsun. @thm:fmm-property-b-lower teoreminin birleşim sınırının $H$ için hiçbir şey ispatlamadığını, ama @thm:lll-property-b teoreminin B özelliğini verdiğini gösterin. $d = 2^{k - 2}$ için @eq:lll-property-b koşulunun hiçbir $k$ için sağlanmadığını gösterin.
:::

::: exercise exr:lll-ramsey-numbers {level=1}
@eq:lll-ramsey koşulunu sağlayan en büyük $n$'yi $k = 10$ ve $k = 20$ için bulun. @ex:lll-ramsey-twenty örneğindeki değerlerle karşılaştırın ve farkı açıklayın.
:::

::: exercise exr:lll-even-cycle-regular {level=1}
Yönlü bir çizgede her köşenin çıkış derecesi $\delta$ ve giriş derecesi $\delta$'dır. $\Delta = \delta$ ile @eq:lll-even-cycle koşulunun sağlandığı en küçük $\delta$'yı bulun.
:::

::: exercise exr:lll-erdos-lovasz-condition {level=2}
$d \ge 1$ olsun. $A_1, \dots, A_n$ olaylarının, en büyük derecesi en çok $d$ olan bir bağımlılık çizgesi olsun ve $4 p d \le 1$ olmak üzere her $i$ için $\mathbb{P}(A_i) \le p$ olsun. $\mathbb{P}\big( \bigcap_i A_i^c \big) > 0$ olduğunu, $x_i = 2p$ ile @thm:lll-general teoreminden ispatlayın.
:::

::: exercise exr:lll-property-b-degree {level=2}
$H$, her köşesi en çok $\Delta \ge 1$ ayrıtta olan bir $k$-düzgün hiperçizge olsun. $e \, (k (\Delta - 1) + 1) \le 2^{k - 1}$ olduğunda $H$'nin B özelliği olduğunu gösterin. $k = 10$ için böyle en büyük $\Delta$'yı bulun.
:::

::: exercise exr:lll-ksat-variable-degree {level=2}
$k \ge 2$ olsun. Her değişkeni en çok $2^k/(ek)$ tümcede geçen bir $k$-SAT formülünün sağlanabilir olduğunu gösterin.
:::

::: exercise exr:lll-vdw-colors {level=2}
$W(r, k)$, $[n]$'nin $r$ renkli her boyamasında tek renkli $k$ terimli bir aritmetik dizi bulunmasını sağlayan en küçük $n$ olsun (@thm:van-der-waerden). @prop:lll-van-der-waerden önermesinin ispatını uyarlayarak $r \ge 2$ ve $k \ge 2$ için $W(r, k) > \lfloor r^{k - 1} (k - 1)/(e k^2) \rfloor$ olduğunu gösterin.
:::

::: exercise exr:lll-sharpness {level=2}
$d \ge 1$ olsun. Her birinin olasılığı $1/(d + 1)$ olan ve her zaman biri gerçekleşen $d + 1$ olay bulun; bu olayların, en büyük derecesi $d$ olan bir bağımlılık çizgesi bulunsun. @eq:lll-symmetric koşulundaki $e$ çarpanının yerine 1 konamayacağı sonucuna varın.
:::

::: exercise exr:lll-resample-compute {level=2 compute=true}
@alg:lll-hypergraph-coloring algoritmasını, $2m$ köşe üzerinde $m = 100, 200, 400, 800, 1600$ ayrıtlı ve her köşesi en çok 6 ayrıtta olan rastgele 8-düzgün hiperçizgelerde 100 kez çalıştırın. Olayların bağımlılık çizgesinin en büyük derecesi $d$'yi bulun, @eq:lll-property-b koşulunu kontrol edin ve yeniden örneklemelerin ortalama sayısını $m/d$ ile ve $m \cdot 2^{-7}$ ile karşılaştırın.
:::

::: exercise exr:lll-lean-exp {level=2 lean=true}
Mathlib'li Lean'de, gerçek $x$ için $1 - x \le e^{-x}$ olduğunu ispatlayın ve her $d \ge 1$ doğal sayısı için $(1 + 1/d)^d \le e$ sonucunu çıkarın. @cor:lll-symmetric sonucunun ispatının arkasındaki eşitsizlik budur.
:::

::: exercise exr:lll-conditional {level=3}
$A_1, \dots, A_n$ ve $x_1, \dots, x_n$, @thm:lll-general teoreminin varsayımlarını sağlasın. $B$ bir olay ve $T \subseteq [n]$ olsun; $B$, $\{A_j : j \notin T\}$ ailesinden karşılıklı bağımsız olsun. Şunu ispatlayın:
$$ \mathbb{P}\Big( B \;\Big|\; \bigcap_{i=1}^{n} A_i^c \Big) \le \mathbb{P}(B) \prod_{j \in T} (1 - x_j)^{-1} . $$
:::

::: exercise exr:lll-list-coloring-resampling {level=3}
@thm:lll-list-coloring teoreminin varsayımları altında, $n$ köşeli bir çizgede yeniden örnekleme algoritmasının bir $L$-boyaması bulduğunu ve yaptığı yeniden örneklemelerin beklenen sayısının en çok $n/2$ olduğunu gösterin.
:::

::: exercise exr:lll-even-cycle-mod-k {level=3}
$k \ge 2$ olsun ve $D$, en küçük çıkış derecesi $\delta \ge 1$ ve en büyük giriş derecesi $\Delta$ olan sonlu bir yönlü çizge olsun. $e \, (\Delta \delta + 1) (1 - 1/k)^{\delta} \le 1$ ise $D$'nin, uzunluğu $k$'nin bir katı olan yönlü bir döngüsü olduğunu ispatlayın.
:::

::: exercise exr:lll-witness-path {level=3}
$\mathbb{P}(A) = p < 1$ olan tek bir $A$ olayı alın. Tanık ağaçlarını betimleyin, yeniden örneklemelerin sayısının dağılımını bulun ve $x = p$ ile @thm:lll-moser-tardos teoreminin sınırının kesin olduğunu gösterin. Ayrık değişken kümeleri üzerindeki iki olay için ne değişir?
:::

::: exercise exr:lll-erdos-lovasz-paper {level=4 source=erdoslovasz1975}
Erdős ve Lovász'ın makalesini okuyun. Yerel lemmanın oradaki biçimini ve bu biçimin, B özelliği için hiperçizge üzerinde verdiği koşulu bulun. Koşulu @thm:lll-property-b ile karşılaştırın.
:::

::: exercise exr:lll-moser-tardos-paper {level=4 source=mosertardos2010}
Moser ve Tardos'un makalesini okuyun. Olayı seçme kuralının sınırı neden değiştirmediğini ve makalenin, algoritmanın paralel biçiminin tur sayısını nasıl sınırladığını açıklayın.
:::
