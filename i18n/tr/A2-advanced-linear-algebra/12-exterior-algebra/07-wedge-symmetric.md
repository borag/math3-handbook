---
title: Simetrik kuvvetler
source: content/A2-advanced-linear-algebra/12-exterior-algebra/07-wedge-symmetric.md
source_hash: "31df425e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$k$-doğrusal bir $f : V^k \to W$ dönüşümü, her $\sigma$ permütasyonu için $f(v_{\sigma(1)}, \dots, v_{\sigma(k)}) = f(v_1, \dots, v_k)$ ise simetriktir. $\mathbb{R}^n$ üzerindeki standart iç çarpım bir örnektir. Dış kuvvetin kuruluşu bu dönüşümler için de çalışır ve ortaya çıkan uzay bir polinomlar uzayıdır.

::: definition def:wedge-symmetric-power (Simetrik kuvvet)
$V$, $F$ üzerinde bir vektör uzayı ve $k \ge 1$ olsun. $(v_1, \dots, v_k) \mapsto v_1 v_2 \cdots v_k$ biçiminde yazılan simetrik $k$-doğrusal bir $V^k \to S^k V$ dönüşümüyle birlikte verilen ve şu evrensel özelliği taşıyan bir $S^k V$ vektör uzayına **simetrik kuvvet** (symmetric power) denir: her $W$ vektör uzayı ve her simetrik $k$-doğrusal $f : V^k \to W$ dönüşümü için, öyle tek bir $L : S^k V \to W$ doğrusal dönüşümü vardır ki her $v_1, \dots, v_k$ için $L(v_1 \cdots v_k) = f(v_1, \dots, v_k)$ olur. $S^0 V = F$ olarak tanımlarız.
:::

::: lean def:wedge-symmetric-power
:::

Kuruluş, @prop:wedge-construction önermesindekinin başka bir alt uzayla yapılanıdır: $S^k V$, $V^{\otimes k}$'nın $\cdots \otimes v_i \otimes \cdots \otimes v_j \otimes \cdots - \cdots \otimes v_j \otimes \cdots \otimes v_i \otimes \cdots$ farklarının gerdiği alt uzaya göre bölüm uzayıdır; burada noktalar iki tarafta da aynı vektörleri gösterir. İspat aynıdır; @exr:wedge-symmetric-construction alıştırması onu yazmanızı ister. $S^k V$ içinde çarpanlar değişmelidir, bu yüzden taban vektörlerinin bir çarpımı yalnızca her $e_i$'nin kaç kez geçtiğine bağlıdır. $a_i \ge 0$ olan $a = (a_1, \dots, a_n)$ için, $a_i$ tane $e_i$ çarpanı olan çarpımı $e^a = e_1^{a_1} \cdots e_n^{a_n}$ ile gösteririz.

::: theorem thm:wedge-symmetric-basis (Simetrik kuvvetin tabanı) {lean="none: Mathlib has the symmetric power, but not its basis of monomials or its dimension"}
$e_1, \dots, e_n$, $V$'nin bir tabanı ve $k \ge 0$ olsun. $a_1 + \dots + a_n = k$ olan $e^a$ elemanları $S^k V$'nin bir tabanını oluşturur ve şu geçerlidir:
$$ \dim S^k V = \binom{n + k - 1}{k} . $$
$e^a \mapsto x_1^{a_1} \cdots x_n^{a_n}$ ile verilen $S^k V \to F[x_1, \dots, x_n]$ doğrusal dönüşümü, $k$. dereceden homojen polinomların üzerine bir izomorfizmadır.
:::

::: proof
$v_1 \cdots v_k$'yı doğrusallıkla açın: her terim bir $e^a$'nın katıdır, bu yüzden $e^a$'lar $S^k V$'yi gerer. Bağımsızlık için $v \in V$'yi $\ell_v = \sum_i v_i x_i$ doğrusal polinomuna gönderin; burada $v_i$'ler $v$'nin koordinatlarıdır. $\ell_{v_1} \cdots \ell_{v_k}$ çarpımı $k$-doğrusal ve simetriktir, bu yüzden $S^k V$ üzerinde bir $L$ doğrusal dönüşümü verir. $L$, $e^a$'yı $x_1^{a_1} \cdots x_n^{a_n}$ tek terimlisine gönderir ve farklı tek terimliler polinom halkasında doğrusal bağımsızdır. Dolayısıyla $e^a$'lar bağımsızdır ve $L$, $k$. dereceden homojen polinomların üzerine bir izomorfizmadır. $a_1 + \dots + a_n = k$ olan bir $a$, $k$ top ve $n - 1$ duvardan oluşan bir sıradır, bu yüzden bunlardan $\binom{n + k - 1}{k}$ tane vardır.
:::

$\Lambda^k V$'den farklı olarak $S^k V$ hiçbir $k$ için 0 değildir, çünkü $e_1^k \ne 0$'dır. @fig:wedge-symmetric içindeki resim, $n = 3$ için iki kuvveti karşılaştırıyor.

::: figure fig:wedge-symmetric {fig=a2-wedge-symmetric width=1}
(a) $S^3 F^3$'ün tabanı: $a + b + c = 3$ olan on tane $x^a y^b z^c$ tek terimlisi, köşelerinde $x^3$, $y^3$ ve $z^3$ bulunan bir üçgene dizilmiş. (b) $k = 0, \dots, 5$ için $S^k F^3$ ve $\Lambda^k F^3$'ün boyutları. Birincilerin boyutları $\binom{k + 2}{2} = 1, 3, 6, 10, 15, 21$, ikincilerinki $\binom{3}{k} = 1, 3, 3, 1, 0, 0$'dır.
:::

## Kuadratik formlar

$V$ üzerindeki simetrik bir çift doğrusal $b$ formu, $S^2 V$ üzerindeki bir doğrusal formla aynı şeydir ve $b$'nin $q(v) = b(v, v)$ kuadratik formu, bu doğrusal formun $v^2 \in S^2 V$'deki değeridir. Koordinatlarla $B = [b(e_i, e_j)]$ simetrik matrisi için $q(x) = x^{\mathsf T} B x$ olur; bu, $F = \mathbb{R}$ ise A1'deki bir [[quadratic-form|kuadratik formdur]] (@def:quadratic-form).

$F$ içinde $1 + 1 \ne 0$ ise $q$, $b$'yi geri verir:
$$ b(u, v) = \tfrac{1}{2} \big( q(u + v) - q(u) - q(v) \big) . $$ {#eq:wedge-polarization}
Bu, $S^2 V$ içindeki $(u + v)^2 = u^2 + 2uv + v^2$ açılımıdır. $\mathbb{F}_2$ üzerinde bu bozulur: $\mathbb{F}_2^2$ üzerindeki $b(x, y) = x_1 y_2 + x_2 y_1$ ve $b = 0$ formlarının kuadratik formu aynıdır, $q(x) = 2 x_1 x_2 = 0$.

## Tensör karesinin iki yarısı

$k = 2$ için iki kuvvet de $V \otimes V$'nin bölüm uzaylarıdır ve $1 + 1 \ne 0$ ise $V \otimes V$'yi ikiye ayırırlar. $\tau$, @exr:tp-sym-alt alıştırmasındaki $u \otimes v \mapsto v \otimes u$ yer değiştirmesi; $\mathrm{Sym}$ ve $\mathrm{Alt}$ da sırasıyla $\tau t = t$ ve $\tau t = -t$ olan tensörlerin kümeleri olsun.

::: proposition prop:wedge-tensor-square (Tensör karesi ikiye ayrılır) {lean="none: Mathlib has no splitting of the tensor square into its symmetric and alternating parts"}
$F$ içinde $1 + 1 \ne 0$ ise $V \otimes V = \mathrm{Sym} \oplus \mathrm{Alt}$ olur. $V \otimes V \to \Lambda^2 V$ bölüm dönüşümü $\mathrm{Alt}$'ı $\Lambda^2 V$'nin üzerine izomorfik olarak götürür ve çekirdeği $\mathrm{Sym}$'dir; $V \otimes V \to S^2 V$ bölüm dönüşümü de $\mathrm{Sym}$'i $S^2 V$'nin üzerine izomorfik olarak götürür ve çekirdeği $\mathrm{Alt}$'tır. Boyutlarla: $n^2 = \binom{n + 1}{2} + \binom{n}{2}$.
:::

::: proof
Her tensör $t = \frac{1}{2}(t + \tau t) + \frac{1}{2}(t - \tau t)$ biçimindedir ve iki parçada da bulunan bir tensör için $t = -t$, yani $t = 0$ olur. @prop:wedge-construction gereğince $V \otimes V \to \Lambda^2 V$'nin çekirdeğini $v \otimes v$ tensörleri gerer. Bunlar $\mathrm{Sym}$ içindedir ve onu gerer, çünkü $u \otimes v + v \otimes u = (u + v) \otimes (u + v) - u \otimes u - v \otimes v$'dir. Dolayısıyla çekirdek $\mathrm{Sym}$'dir ve dönüşüm $\mathrm{Alt}$ üzerinde bir izomorfizmadır. $V \otimes V \to S^2 V$'nin çekirdeğini $u \otimes v - v \otimes u$ elemanları gerer; bunlar $\mathrm{Alt}$'ı gerer ve aynı akıl yürütme uygulanır.
:::

Matrislerle, Bölüm 11'deki gibi $u \otimes v$'yi $u v^{\mathsf T}$ olarak okursak, yer değiştirme devrik almadır ve önerme, bir kare matrisin bir simetrik ve bir çarpık simetrik parçaya ayrılmasıdır: $M = \frac{1}{2}(M + M^{\mathsf T}) + \frac{1}{2}(M - M^{\mathsf T})$. $k \ge 3$ için simetrik ve alterne tensörler artık $V^{\otimes k}$'yı doldurmaz.

::: check chk:wedge-symmetric
1. $\dim S^2 F^3$'ü ve $\dim S^3 F^2$'yi bulun ve $S^2 F^3$'ün $e^a$ taban elemanlarını listeleyin.
2. $q(x) = x_1^2 + 4 x_1 x_2 + 3 x_2^2$ kuadratik formuna hangi simetrik matris karşılık gelir?
3. $M = \begin{bmatrix} 1 & 2 \\ 0 & 3 \end{bmatrix}$ matrisini bir simetrik ve bir çarpık simetrik parçaya ayırın.
:::
