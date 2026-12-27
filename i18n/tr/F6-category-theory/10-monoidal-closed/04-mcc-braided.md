---
title: "Örgüler ve simetri"
source: content/F6-category-theory/10-monoidal-closed/04-mcc-braided.md
source_hash: "946651fc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım monoidal bir kategoriye bir $A \otimes B \to B \otimes A$ doğal izomorfizması ekler. Bu izomorfizma iki altıgeni sağlamalıdır. Dereceli vektör uzaylarının ikinci bir örgüsü vardır ve örgü grupları, karesi birim olmayan örgüler verir.

## Tanım

::: definition def:mcc-braided (Örgülü ve simetrik monoidal kategori)
Bir **örgülü monoidal kategori** (braided monoidal category), bir $\sigma_{A, B} \colon A \otimes B \to B \otimes A$ doğal izomorfizması, yani bir **örgü** (braiding) ile birlikte, monoidal bir $\mathcal{C}$ kategorisidir; öyle ki bütün $A$, $B$ ve $C$ nesneleri için şu iki altıgen değişmelidir:
$$ \alpha_{B, C, A} \circ \sigma_{A, B \otimes C} \circ \alpha_{A, B, C} = (1_B \otimes \sigma_{A, C}) \circ \alpha_{B, A, C} \circ (\sigma_{A, B} \otimes 1_C) , $$ {#eq:mcc-hexagon}
$$ \alpha^{-1}_{C, A, B} \circ \sigma_{A \otimes B, C} \circ \alpha^{-1}_{A, B, C} = (\sigma_{A, C} \otimes 1_B) \circ \alpha^{-1}_{A, C, B} \circ (1_A \otimes \sigma_{B, C}) . $$
Ayrıca bütün $A$ ve $B$ için $\sigma_{B, A} \circ \sigma_{A, B} = 1_{A \otimes B}$ olduğunda buna **simetrik monoidal kategori** (symmetric monoidal category) denir.
:::

::: lean def:mcc-braided
:::

Birinci altıgen, $A$'yı sağa taşımanın iki yolunu karşılaştırır: $B \otimes C$'nin ötesine tek adımda ya da önce $B$'nin, sonra $C$'nin ötesine (@fig:mcc-hexagon). İkincisi aynısını sola taşınan $C$ için yapar. Simetrik bir monoidal kategoride ikinci altıgen birinciden çıkar, çünkü $\sigma_{A, B}$, $\sigma_{B, A}$'nın tersidir. Tutarlılık teoreminin izin verdiği gibi birleştiricileri yazmazsak altıgenler şöyle okunur:
$$ \sigma_{A, B \otimes C} = (1_B \otimes \sigma_{A, C}) \circ (\sigma_{A, B} \otimes 1_C) , \qquad \sigma_{A \otimes B, C} = (\sigma_{A, C} \otimes 1_B) \circ (1_A \otimes \sigma_{B, C}) . $$

Dört örnek aşağıdadır.

1. *Çarpımlar.* Sonlu çarpımları olan bir kategoride $\sigma = \langle \pi_2, \pi_1 \rangle \colon A \times B \to B \times A$ takası bir simetridir. @eq:mcc-hexagon eşitliğinin iki tarafı da, bileşenleri $B$, $C$ ve $A$ üzerine izdüşümler olan $(A \times B) \times C \to B \times (C \times A)$ morfizmalarıdır, dolayısıyla eşittirler ve $\sigma \circ \sigma$'nın bileşenleri birim morfizmanın bileşenleridir. Demek ki $\mathsf{Set}$, $\mathsf{Top}$ ve $\mathsf{Cat}$ simetrik monoidaldir.
2. *Vektör uzayları.* $(\mathsf{Vect}_K, \otimes, K)$'de $v \otimes w \mapsto w \otimes v$ takası, saf tensörler üzerindeki bir kontrolle, bir simetridir.
3. *Değişmeli bir monoid.* Bir $M$ monoidinin ayrık monoidal kategorisinde bir örgü, bir $1_{m n} \colon m n \to n m$ birim morfizmasıdır. Bu yüzden ancak ve ancak $M$ değişmeli ise vardır ve o zaman bir simetridir.
4. *Dereceli vektör uzayları.* Aşağıdaki @prop:mcc-graded-symmetric önermesinin işaret kuralı, takas olmayan bir simetri verir.

$F \circ G$ ile $G \circ F$'nin izomorf olması gerekmediğinden (@sec:mcc-opening), $\mathsf{Set}$'in endofunktörlerinin örgüsü yoktur.

::: figure fig:mcc-hexagon {fig=f6-mcc-hexagon width=0.95}
Bir örgünün birinci altıgeni ve dereceli vektör uzaylarında işaret kuralının işaretleri. Solda: $A \otimes B$ yerine $A B$ yazılarak, $(A \otimes B) \otimes C$'den $B \otimes (C \otimes A)$'ya giden iki yol eşittir. Üst yol $A$'yı $B \otimes C$'nin ötesine tek adımda, alt yol $A$'yı önce $B$'nin, sonra $C$'nin ötesine taşır. Sağda: dereceleri $|a|$, $|b|$ ve $|c|$ olan homojen $a$, $b$ ve $c$ vektörleri için üst yol $a \otimes b \otimes c$'yi $(-1)^{|a| (|b| + |c|)}$ ile, alt yol $(-1)^{|a| |b|} (-1)^{|a| |c|}$ ile çarpar. Tablo, derecelerin sekiz seçimi için iki işareti de listeler. Program iki altıgeni ve $\sigma \circ \sigma = 1$ eşitliğini, boyutu en çok $2$ olan dereceli uzayların bütün üçlülerinde, işaretli permütasyon matrisleri olarak kontrol eder.
:::

## Dereceli vektör uzayları

Dereceli bir vektör uzayı, bir $V = V_0 \oplus V_1$ ayrışımı olan bir $V$ vektör uzayıdır. $V_0$'ın vektörleri çift, $V_1$'in vektörleri tektir. $V_0$'da ya da $V_1$'de olan bir vektör homojendir ve $|v|$ derecesi $0$ ya da $1$'dir. Dereceli uzayların bir morfizması, $f(V_0) \subseteq W_0$ ve $f(V_1) \subseteq W_1$ olan bir $f$ doğrusal dönüşümüdür. $V \otimes W$ tensör çarpımı şöyle derecelenir:
$$ (V \otimes W)_0 = (V_0 \otimes W_0) \oplus (V_1 \otimes W_1) , \qquad (V \otimes W)_1 = (V_0 \otimes W_1) \oplus (V_1 \otimes W_0) , $$
böylece $2$ modülünde $|v \otimes w| = |v| + |w|$ olur. $K$ cismi $K_1 = 0$ ile derecelenir. $\mathsf{Vect}_K$'nin birleştiricisi ve birimleyicileri dereceleri korur, dolayısıyla dereceli vektör uzayları monoidal bir kategori oluşturur.

::: proposition prop:mcc-graded-symmetric (İşaret kuralı) {lean="none: this library has not stated the hexagon identities yet"}
$K$ bir cisim olsun. $K$ üzerindeki dereceli vektör uzaylarında, homojen $v$ ve $w$ için
$$ \sigma_{V, W}(v \otimes w) = (-1)^{|v| |w|} \, w \otimes v $$
olan doğrusal dönüşümler bir simetri oluşturur. $K$'nin karakteristiği $2$ değilse bu simetri takas değildir.
:::

::: proof
$V_i \otimes W_j$ üzerinde $\sigma$, takasın $(-1)^{i j}$ katıdır, dolayısıyla doğrusaldır, dereceyi korur ve bir izomorfizmadır. $f$ ve $g$ morfizmaları için $\sigma((f \otimes g)(v \otimes w)) = (-1)^{|f(v)| |g(w)|} g(w) \otimes f(v)$ olur ve bu vektörler $0$ olmadığında $|f(v)| = |v|$ ve $|g(w)| = |w|$'dir. Demek ki $\sigma$ doğaldır. @eq:mcc-hexagon eşitliğinde birleştiriciler saf tensörleri aynı çarpanlı saf tensörlere gönderir. Çarpanları homojen olan $(a \otimes b) \otimes c$ üzerinde, $|b \otimes c| = |b| + |c|$ olduğundan, sol taraf $(-1)^{|a| (|b| + |c|)}$ işaretini verir. Sağ taraf $(-1)^{|a| |b|} (-1)^{|a| |c|}$ verir; bu aynı işarettir. İkinci altıgen de aynı biçimde iki tarafta $(-1)^{(|a| + |b|) |c|}$ verir. Son olarak $\sigma \circ \sigma$, $v \otimes w$'yi $(-1)^{2 |v| |w|} = 1$ ile çarpar. Derecesi tek sayı olan bir $v \ne 0$ vektörü için $\sigma(v \otimes v) = -v \otimes v$ olur ve $K$'de $2 \ne 0$ olduğunda bu, $v \otimes v$ değildir.
:::

Dereceli uzaylardan $\mathsf{Vect}_K$'ye giden unutkan funktör, $\varphi$ ve $\varphi_0$ birim morfizmalar olmak üzere güçlü monoidaldir. İşaret kuralını takasa göndermez. Takas da dereceli uzayların bir simetrisidir, dolayısıyla tek bir monoidal kategorinin iki farklı simetrisi vardır.

## Matris olarak örgüler

`monoidal` paketi dereceli bir uzayı, taban vektörlerinin derecelerinin listesiyle saklar. `Braid` fonksiyonu $\sigma_{U, V}$'nin matrisini kurar: $i n + k$ yerindeki $e_i \otimes f_k$'yi, $k m + i$ yerindeki $\pm f_k \otimes e_i$'ye gönderir; iki vektörün de derecesi tek sayı olduğunda işaret $-1$'dir.

```go file=examples/F6/monoidal/monoidal.go region=swap
m, n := u.Dim(), v.Dim()
perm := make([]int, m*n)
sign := make([]int64, m*n)
for i := 0; i < m; i++ {
    for k := 0; k < n; k++ {
        perm[i*n+k] = k*m + i // e_i ⊗ f_k goes to f_k ⊗ e_i
        sign[i*n+k] = 1
        if u[i] == 1 && v[k] == 1 { // two odd vectors pass each other
            sign[i*n+k] = -1
        }
    }
}
```

Birleştiriciler birim matrisler olduğundan `Hexagons` fonksiyonu, altıgenlerin yukarıdaki iki kısa biçimini @alg:mcc-kronecker ile, boyutu en çok $2$ olan dereceli uzayların bütün üçlülerinde kontrol eder.

## İp örgüleri

Bir örgünün simetri olması gerekmez. $n$ ip üzerindeki $B_n$ örgü grubunun üreteçleri $s_1, \dots, s_{n - 1}$'dir; burada $s_i$, $i$ numaralı ipi $i + 1$ numaralı ipin üzerinden geçirir. Bağıntıları $s_i s_{i + 1} s_i = s_{i + 1} s_i s_{i + 1}$ ve $|i - j| \ge 2$ için $s_i s_j = s_j s_i$'dir. İp örgüleri, nesneleri doğal sayılar, $n \to n$ morfizmaları $B_n$ grubu olan ve farklı sayılar arasında morfizması olmayan katı bir örgülü monoidal kategori oluşturur. Çarpım iki ip örgüsünü yan yana koyar ve $\sigma_{1, 1} = s_1$'dir. $B_2$ sonsuz devirli olduğundan burada $s_1 \circ s_1$ birim morfizma değildir. Herhangi bir örgülü monoidal kategoride $B_n$, $n$ çarpanlı $A \otimes \cdots \otimes A$ üzerinde etki eder; simetrik bir kategoride bu etki $S_n$ simetrik grubu üzerinden çarpanlara ayrılır.

::: check chk:mcc-braided
1. $(\mathsf{Set}, \times, 1)$'de birinci altıgeni $((a, b), c)$ elemanı üzerinde kontrol edin.
2. Dereceli uzaylarda $u$ çift, $v$ ve $w$ tek olsun. $\sigma(u \otimes v)$, $\sigma(v \otimes w)$ ve $\sigma(v \otimes (u \otimes w))$'yi hesaplayın.
3. $(\mathsf{Set}, \times, 1)$'de $\sigma_{1, A} = \rho_A^{-1} \circ \lambda_A$ olduğunu gösterin.
:::
