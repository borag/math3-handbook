---
title: "Alıştırmalar"
source: content/A8-representations-of-finite-groups/09-young-tableaux/exercises.md
source_hash: "39383806"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:ytab-small-shapes {level=1}
Şekilleri $(2, 2)$ ve $(3, 1, 1)$ olan standart tabloları listeleyin. Sayılarını @thm:ytab-hook-length ile karşılaştırın.
:::

::: exercise exr:ytab-hook-lengths {level=1}
$(3, 3)$'ün ve $(4, 2, 1)$'in kanca uzunluklarını bulun ve $f^{(3, 3)}$ ile $f^{(4, 2, 1)}$'i hesaplayın.
:::

::: exercise exr:ytab-polytabloid-21 {level=1}
$t = 31|2$ olsun. $e_t$'yi önce tabloitlerin bir bileşimi olarak, sonra $e_{12|3}, e_{13|2}$ tabanında yazın.
:::

::: exercise exr:ytab-kostka-four {level=1}
$4$'ün bütün $\lambda$ ve $\mu$ bölüntüleri için $K_{\lambda\mu}$'yü hesaplayın. Young kuralını kullanarak her $\xi^\mu$'yü ayrıştırın ve @sec:symr-tables kısmıyla karşılaştırın.
:::

::: exercise exr:ytab-lean-transpose {level=1 lean=true}
Mathlib'de Young diyagramları `YoungDiagram`, eşlenik `μ.transpose` olarak vardır; `YoungDiagram.transpose_transpose` lemması `μ.transpose.transpose = μ` olduğunu söyler. Bunu kullanarak, eşlenikleri aynı olan iki diyagramın eşit olduğunu gösterin.

```lean
import Mathlib.Combinatorics.Young.YoungDiagram

example (μ ν : YoungDiagram) (h : μ.transpose = ν.transpose) : μ = ν := by
  sorry
```
:::

::: lean exr:ytab-lean-transpose
:::

::: exercise exr:ytab-n-cycle-mn {level=2}
@prop:ytab-n-cycle önermesini @thm:ytab-murnaghan-nakayama ile yeniden ispatlayın. $\lambda$'nın büyüklüğü $n$ olan bir sınır şeridinin ancak $\lambda$ bir $(n - k, 1^k)$ kancası ise var olduğunu gösterin ve şeridin yüksekliğini bulun.
:::

::: exercise exr:ytab-sum-squares-lattice {level=2}
$\mu \vdash n$ olsun. @thm:ytab-branching ve @thm:indr-frobenius-reciprocity ile, toplam $\mu$'yü örten $\lambda \vdash n + 1$'ler üzerinden olmak üzere, $\operatorname{Ind}_{S_n}^{S_{n + 1}}\chi^\mu = \sum_\lambda \chi^\lambda$ olduğunu gösterin. Buradan $\sum_\lambda f^\lambda = (n + 1)f^\mu$ sonucunu, sonra da @sec:symr-lattice kısmındaki indirgeme bağıntısından, $n$ üzerinde tümevarımla @prop:ytab-sum-squares önermesini çıkarın.
:::

::: exercise exr:ytab-standard-rep {level=2}
$S^{(n - 1, 1)}$'in standart politabloitlerinin, @sec:ytab-specht kısmındaki gösterimle, $k = 2, \dots, n$ için $b_k = v_k - v_1$ olduğunu gösterin. $(1\ 2\ \cdots\ n)$ $n$-devrinin bu tabandaki matrisini bulun ve izinin $\chi^{(n - 1, 1)}$'in bir $n$-devirdeki değeri olduğunu kontrol edin.
:::

::: exercise exr:ytab-straighten {level=2}
$e_{123|54}$'ü Garnir bağıntılarıyla düzleştirin. $e_{123|54} = e_{123|45} - e_{134|25} + e_{135|24}$ olduğunu gösterin.
:::

::: exercise exr:ytab-conjugate {level=2}
$f^{\lambda'} = f^\lambda$ olduğunu iki yolla ispatlayın: standart tabloları köşegene göre yansıtarak ve @thm:ytab-hook-length ile. Bunun @prop:symr-conjugate önermesindeki $\chi^{\lambda'} = \varepsilon\chi^\lambda$ eşitliğiyle neden uyuştuğunu açıklayın.
:::

::: exercise exr:ytab-dominance-tabloids {level=2}
1. $t$, satırları $1\ 3$ ve $2$ olan, $(2, 1)$ şeklindeki tablo olsun. @lem:ytab-dominance-tabloids lemmasının 1. maddesini $k = 2$ ve $l = 3$ ile uygulayın ve $m_{ir}$ sayıları hakkındaki iddiayı kontrol edin.
2. @lem:ytab-dominance-tabloids lemmasının 2. maddesinde $t$'nin standart olması koşulunun gerekli olduğunu gösterin. $\{qt\} \triangleright \{t\}$ olan, $(2, 1)$ şeklinde bir $t$ tablosu ve bir $q \in C_t$ bulun.
:::

::: exercise exr:ytab-hooks-ten {level=2 compute=true}
@alg:ytab-hook ile, $10$'un $42$ tane $\lambda$ bölüntüsü için $f^\lambda$'yı hesaplayın. $\sum_\lambda (f^\lambda)^2 = 10!$ olduğunu kontrol edin ve en büyük $f^\lambda$'yı bulun.
:::

::: exercise exr:ytab-submodule-field {level=3}
İki elemanlı $\mathbb{F}_2$ cismi üzerinde $M^\lambda$, $e_t$ ve $S^\lambda$'yı bölümdeki gibi, tabloitlerin ortonormal olduğu çift doğrusal formla birlikte tanımlayın. $n = 2$ ve $\lambda = (1, 1)$ alın.

1. $S^{(1, 1)} \subseteq (S^{(1, 1)})^\perp$ olduğunu gösterin.
2. $S^{(1, 1)}$'in $M^{(1, 1)}$'de alt modül olan bir tümleyeni olmadığını gösterin.
3. @thm:ytab-irreducible teoreminin ispatının hangi adımı geçersiz olur?
:::

::: exercise exr:ytab-branching-young {level=3}
Dallanma kuralını Young kuralından ispatlayın. $\mu \vdash n - 1$ olsun ve $(\mu, 1)$, $\mu$'ye bir $1$ parçası eklenerek elde edilen bölüntü olsun.

1. Toplam $\lambda$'nın örttüğü $\nu$'ler üzerinden olmak üzere $K_{\lambda(\mu, 1)} = \sum_\nu K_{\nu\mu}$ olduğunu gösterin. İpucu: en büyük eleman nerededir?
2. @prop:indr-transitivity ile $\xi^{(\mu, 1)} = \operatorname{Ind}_{S_{n - 1}}^{S_n}\xi^\mu$ olduğunu gösterin.
3. Buradan, toplam $\nu$'yü örten $\lambda$'lar üzerinden olmak üzere, $\operatorname{Ind}\chi^\nu = \sum_\lambda \chi^\lambda$ sonucunu, sonra da @thm:ytab-branching teoremini çıkarın.
:::

::: exercise exr:ytab-hook-frobenius {level=3}
$\lambda$'nın $k$ parçası olsun ve $l_i = \lambda_i + k - i$ alın. $i$ satırındaki kanca uzunluklarının, $1, \dots, l_i$ sayılarından $j > i$ için $l_i - l_j$'ler çıkarılınca kalan sayılar olduğunu gösterin. Buradan şunu çıkarın:
$$ f^\lambda = \frac{n!}{l_1! \cdots l_k!}\prod_{i < j}(l_i - l_j) . $$
:::

::: exercise exr:ytab-basis-count {level=3}
@prop:ytab-sum-squares önermesine kafesten ikinci bir ispat verin. $U$ ve $D$, tabanı bütün bölüntüler olan uzay üzerinde $U\mu = \sum_{\lambda \text{ örter } \mu}\lambda$ ve $D\lambda = \sum_{\lambda \text{ örter } \mu}\mu$ olan doğrusal dönüşümler olsun.

1. Her diyagramda, eklenebilen kutuların sayısının çıkarılabilen kutuların sayısından bir fazla olduğunu gösterin. Buradan $DU - UD = 1$ sonucunu çıkarın.
2. $U^n\emptyset = \sum_{\lambda \vdash n} f^\lambda\lambda$ ve $D^nU^n\emptyset = n!\,\emptyset$ olduğunu gösterin.
3. Buradan $\sum_\lambda (f^\lambda)^2 = n!$ sonucunu çıkarın. Sonra @thm:ytab-standard-basis teoreminin bağımsızlık iddiasının, @cor:chor-sum-squares ile birlikte, germe iddiasını gerektirdiğini gösterin.
:::

::: exercise exr:ytab-mn-proof {level=4 source=sagan2001}
@thm:ytab-murnaghan-nakayama teoremini ispatlayın. $\lambda$'nın en çok $k$ parçası olsun, $l_i = \lambda_i + k - i$ alın ve $L = \{l_1, \dots, l_k\}$ olsun.

1. $\lambda$'nın büyüklüğü $r$ olan sınır şeritlerinin, $l - r \ge 0$ ve $l - r \notin L$ olan $l \in L$'lere karşılık geldiğini gösterin. Şeridi çıkarmak $l$'nin yerine $l - r$ koyar ve yükseklik, $L$'nin $l - r$ ile $l$ arasındaki elemanlarının sayısıdır.
2. @exr:symr-frobenius-formula ile ve Frobenius'un $\omega_\lambda = \chi^\lambda$ olgusuyla, $\chi^\lambda$'nın $\rho$ devir tipindeki değerinin, $\prod_{i < j}(x_i - x_j)\prod_m (x_1^{\rho_m} + \dots + x_k^{\rho_m})$ içindeki $x_1^{l_1} \cdots x_k^{l_k}$ katsayısı olduğunu gösterin.
3. $x_1^{\rho_1} + \dots + x_k^{\rho_1}$ ile en son çarpın ve madde 1'i kullanarak kuralı çıkarın.
:::

::: exercise exr:ytab-jucys-murphy {level=4 source=okounkovvershik1996}
$k = 2, \dots, n$ için Jucys-Murphy elemanı, $\mathbb{C}[S_n]$'deki $X_k = \sum_{i < k}(i\ k)$'dir. $(i, j)$ kutusunun içeriği $j - i$'dir.

1. $X_k$'lerin birbiriyle değişmeli olduğunu ve $T_k = X_2 + \dots + X_k$'nin, $S_k$'nin transpozisyonlarının toplamı olduğunu, bunun da $\mathbb{C}[S_k]$'de merkezî olduğunu gösterin.
2. $t$ standart olsun. Bir $\tau$ transpozisyonu için $\{t\}$'nin $e_{\tau t}$'deki katsayısının, $\tau$ $t$'nin aynı satırındaki iki sayının yerlerini değiştiriyorsa $1$, bu sayılar aynı sütundaysa $-1$, öteki durumlarda $0$ olduğunu gösterin. Buradan, $T_n$'nin $S^\lambda$ üzerinde $\lambda$'nın kutularının içeriklerinin toplamı olarak etki ettiğini çıkarın.
3. Dallanma kuralı, $S_{n - 1}, S_{n - 2}, \dots, S_1$'e kısıtlama yoluyla $S^\lambda$'yı, her standart $t$ tablosu için bir tane olmak üzere, doğrulara ayırır. $X_k$'nin, $t$'nin doğrusu üzerinde $k$'nin kutusunun içeriği olarak etki ettiğini gösterin.
:::
