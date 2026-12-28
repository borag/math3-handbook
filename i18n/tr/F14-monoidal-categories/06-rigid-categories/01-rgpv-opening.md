---
title: Bir ipi düzleştirmek
source: content/F14-monoidal-categories/06-rigid-categories/01-rgpv-opening.md
source_hash: "2ff0721f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$V$, $K$ üzerinde, tabanı $e_1, \dots, e_n$ olan bir vektör uzayı olsun ve $e^1, \dots, e^n$, $V^*$'ın [[dual-basis|dual tabanı]] olsun. Şu elemana bakarız:
$$ u = \sum_i e_i \otimes e^i \in V \otimes V^* . $$ {#eq:rgpv-element}
Bir taban gerektiriyor gibi görünür. $V = K^2$ ve yeni $e'_1 = e_1$, $e'_2 = e_1 + e_2$ tabanını alın. Bunun dual tabanı $e'^1 = e^1 - e^2$, $e'^2 = e^2$'dir ve
$$ e'_1 \otimes e'^1 + e'_2 \otimes e'^2 = e_1 \otimes e^1 - e_1 \otimes e^2 + e_1 \otimes e^2 + e_2 \otimes e^2 = u . $$
olur. Bu bir rastlantı değildir. @thm:tp-hom içindeki, $w \otimes f \mapsto (v \mapsto f(v) w)$ ile verilen $V \otimes V^* \cong \operatorname{Hom}(V, V)$ izomorfizması altında $u$ elemanı şu dönüşüm olur:
$$ v \mapsto \sum_i e^i(v) \, e_i = v . $$ {#eq:rgpv-expansion}
Demek ki $u$, bir tensör olarak yazılmış, $V$'nin birim dönüşümüdür ve işe hiçbir taban karışmaz.

## Resim olarak açılım

Taban gerektirmeyen iki doğrusal dönüşüm vardır:
$$ \operatorname{coev} \colon K \to V \otimes V^* , \quad 1 \mapsto u , \qquad\qquad \operatorname{ev} \colon V^* \otimes V \to K , \quad f \otimes v \mapsto f(v) . $$
$v$ ile başlayın, soluna $u$'yu koyun ve son iki çarpanı büzün:
$$ v \mapsto \sum_i e_i \otimes e^i \otimes v \mapsto \sum_i e_i \, e^i(v) = v . $$
Bir resimde $\operatorname{coev}$, alt ucu iki tane olan bir yay, $\operatorname{ev}$ ise üst ucu iki tane olan bir yaydır. Bileşke, @fig:rgpv-zigzag resminin solundaki bükülmüş iptir ve @eq:rgpv-expansion bunun düz ipe eşit olduğunu söyler. Resmin sağındaki $f \mapsto \sum_i f(e_i) \, e^i = f$, bir fonksiyonelin açılımıdır.

::: example ex:rgpv-matrices (Matrislerle zikzak)
$V = K^2$ olsun. Tabanları $e_1 \otimes e^1, e_1 \otimes e^2, e_2 \otimes e^1, e_2 \otimes e^2$ ve $e^1 \otimes e_1, e^1 \otimes e_2, e^2 \otimes e_1, e^2 \otimes e_2$ olarak sıralayın. O zaman
$$ \operatorname{coev} = \begin{pmatrix} 1 \\ 0 \\ 0 \\ 1 \end{pmatrix} , \qquad \operatorname{ev} = \begin{pmatrix} 1 & 0 & 0 & 1 \end{pmatrix} . $$
olur. $1_V \otimes \operatorname{ev}$ dönüşümünün boyutu $2 \times 8$, $\operatorname{coev} \otimes 1_V$'ninki $8 \times 2$'dir. Kronecker çarpımıyla
$$ (1_V \otimes \operatorname{ev}) (\operatorname{coev} \otimes 1_V) = \begin{pmatrix} 1 & 0 & 0 & 1 & 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 1 & 0 & 0 & 1 \end{pmatrix} \begin{pmatrix} 1 & 0 & 0 & 0 & 0 & 0 & 1 & 0 \\ 0 & 1 & 0 & 0 & 0 & 0 & 0 & 1 \end{pmatrix}^{\mathsf T} = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} . $$
:::

## Nerede işe yaramaz

$V = K[x]$ için @eq:rgpv-element içindeki toplam sonsuz olurdu ve $V \otimes V^*$'ın bir elemanı değildir. Başka hiçbir seçim de işe yaramaz. $u = \sum_{i=1}^n w_i \otimes f_i$ herhangi bir eleman ve $\varepsilon \colon V^* \otimes V \to K$ herhangi bir doğrusal dönüşüm ise bileşke $v$'yi $\sum_i \varepsilon(f_i \otimes v) \, w_i$'ye gönderir. Görüntüsünün boyutu en çok $n$'dir, dolayısıyla birim dönüşüm değildir.

Demek ki iki dönüşüm sonlu boyutlu uzayları seçer ve bunu “taban” sözcüğü olmadan yapar. Tanım, her monoidal kategorinin bir nesnesi için anlamlıdır. Orada hangi nesneleri seçer?

::: check chk:rgpv-opening
1. $\mathbb{Q}^2$ içinde $e'_1 = 2 e_1$ ve $e'_2 = e_2$ olsun. Dual tabanı bulun ve $\sum_i e'_i \otimes e'^i = u$ olduğunu kontrol edin.
2. $V \otimes V^* \cong \operatorname{Hom}(V, V)$ altında $u$ hangi matris olur? $e_1 \otimes e^2$'ye hangi matris karşılık gelir?
3. $\sum_i e^i(e_i)$ hangi sayıdır?
:::
