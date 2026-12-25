---
title: "Monoidal kategoriler"
source: content/F6-category-theory/10-monoidal-closed/02-mcc-monoidal.md
source_hash: "b7e897a7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım monoidal kategoriyi tanımlar, yedi örnek verir ve vektör uzaylarının birleştiricilerini koordinatlarda hesaplar.

## Tanım

Çarpım kategorisinden (@def:cat-product-category) çıkan bir $\otimes \colon \mathcal{C} \times \mathcal{C} \to \mathcal{C}$ funktörü, iki değişkenli bir funktördür (@thm:fnt-bifunctor). $A$ ve $B$ nesnelerini bir $A \otimes B$ nesnesine, $f \colon A \to A'$ ve $g \colon B \to B'$ morfizmalarını bir $f \otimes g \colon A \otimes B \to A' \otimes B'$ morfizmasına gönderir ve şunlar geçerlidir:
$$ (f' \circ f) \otimes (g' \circ g) = (f' \otimes g') \circ (f \otimes g) , \qquad 1_A \otimes 1_B = 1_{A \otimes B} . $$

::: definition def:mcc-monoidal (Monoidal kategori)
Bir $(\mathcal{C}, \otimes, I, \alpha, \lambda, \rho)$ **monoidal kategori**si (monoidal category), bir $\mathcal{C}$ kategorisinden, bir $\otimes \colon \mathcal{C} \times \mathcal{C} \to \mathcal{C}$ funktöründen, bir $I$ nesnesinden ve şu doğal izomorfizmalardan oluşur:
$$ \alpha_{A, B, C} \colon (A \otimes B) \otimes C \to A \otimes (B \otimes C) , \qquad \lambda_A \colon I \otimes A \to A , \qquad \rho_A \colon A \otimes I \to A , $$
öyle ki bütün $A$, $B$, $C$ ve $D$ nesneleri için beşgen ve üçgen değişmelidir:
$$ (1_A \otimes \alpha_{B, C, D}) \circ \alpha_{A, B \otimes C, D} \circ (\alpha_{A, B, C} \otimes 1_D) = \alpha_{A, B, C \otimes D} \circ \alpha_{A \otimes B, C, D} , $$ {#eq:mcc-pentagon}
$$ (1_A \otimes \lambda_B) \circ \alpha_{A, I, B} = \rho_A \otimes 1_B . $$ {#eq:mcc-triangle}
$\otimes$ funktörü monoidal çarpımdır, $I$ nesnesine **birim nesne** (unit object) denir, $\alpha$ birleştiricidir, $\lambda$ ve $\rho$ ise sol ve sağ birimleyicidir. $\alpha$, $\lambda$ ve $\rho$ birim morfizmalar olduğunda monoidal kategori katıdır.
:::

::: lean def:mcc-monoidal
:::

Birleştirici, @sec:mcc-opening kısmındaki gibi, üç değişkeninde aynı anda doğaldır. Beşgen, @fig:mcc-pentagon içindeki gibi, $((A \otimes B) \otimes C) \otimes D$ nesnesinin parantezlerini sağa taşımanın iki yolunu karşılaştırır. Üçgen, birleştiriciyi birimleyicilere bağlar.

::: figure fig:mcc-pentagon {fig=f6-mcc-pentagon width=0.95}
Monoidal bir kategorinin beşgeni ve $\mathsf{Vect}_\mathbb{Q}$'da $1$, $2$, $2$ ve $3$ boyutları üzerindeki beşgen. Solda: $A \otimes B \otimes C \otimes D$'yi parantezlemenin beş yolu, $A \otimes B$ yerine $A B$ yazılarak ve birleştiricilerle bağlanarak. $((A \otimes B) \otimes C) \otimes D$'den $A \otimes (B \otimes (C \otimes D))$'ye giden iki yol eşittir. Sağda: boyutları $1$, $2$, $2$ ve $3$ olan $U$, $V$, $W$ ve $X$ için, indisleri $(i, k, l, m)$ olan taban vektörü, her parantezlemenin Kronecker sırasında aynı yerdedir. Bu yüzden her birleştiricinin matrisi $12$ boyutlu birim matristir. Program $12$ taban vektörünü iki yol boyunca iç içe ikililer olarak izler ve yolların uyuştuğunu ve beş sıranın uyuştuğunu kontrol eder.
:::

## Örnekler

Yedi örnek aşağıdadır.

1. *Çarpımlar.* $\mathcal{C}$, bir $1$ son nesnesi olan ve her nesne çifti için bir $A \times B$ çarpımının seçildiği bir kategori olsun (@def:lim-terminal, @def:lim-product). $(A \times B) \times C \to A \times (B \times C)$ birleştiricisi, bileşenleri $A$, $B$ ve $C$ üzerine üç izdüşüm olan morfizmadır. $1 \times A \to A$ birimleyicisi izdüşümdür. @eq:mcc-pentagon eşitliğinin iki tarafının da bileşenleri dört izdüşümdür, dolayısıyla iki taraf eşittir. Üçgen de aynı biçimde elde edilir. Bu, Kartezyen monoidal yapıdır. $(\mathsf{Set}, \times, 1)$, $(\mathsf{Top}, \times, 1)$, $(\mathsf{Cat}, \times, 1)$ ve $(\mathsf{Vect}_K, \oplus, 0)$ kategorilerini verir.
2. *Koçarpımlar.* Dual olarak, bir $0$ başlangıç nesnesi ve $A + B$ koçarpımları olan bir kategori monoidaldir; $\alpha$, koçarpımların içermeleriyle verilir. $\mathsf{Set}$'te bu, $A + B$ ayrık birleşimidir ve birim nesne boş kümedir (@exr:mcc-set-sum).
3. *Vektör uzayları.* $(\mathsf{Vect}_K, \otimes, K)$, @sec:mcc-opening kısmındaki izomorfizmalarla ve $\rho(v \otimes c) = c v$ ile monoidaldir. @eq:mcc-pentagon eşitliğinin iki tarafı da $((a \otimes b) \otimes c) \otimes d$'yi $a \otimes (b \otimes (c \otimes d))$'ye gönderir. @eq:mcc-triangle eşitliğinde iki taraf da $c \in K$ için $(a \otimes c) \otimes b$'yi $c (a \otimes b)$'ye gönderir. Saf tensörler uzayları gerer, dolayısıyla iki eşitlik de geçerlidir.
4. *Değişmeli gruplar ve modüller.* $(\mathsf{Ab}, \otimes, \mathbb{Z})$, değişmeli grupların tensör çarpımıyla, aynı formüllerle monoidaldir. Değişmeli bir $R$ halkası için $R$-modüller, $\otimes_R$ ve $R$ birim nesnesiyle, aynı biçimde monoidal bir kategori oluşturur. Modüllerin tensör çarpımını A6 kurar.
5. *Endofunktörler.* Bir $\mathcal{C}$ kategorisi için, $[\mathcal{C}, \mathcal{C}]$'nin nesneleri üzerinde $F \otimes G = F \circ G$ olsun. $\theta \colon F \Rightarrow F'$ ve $\psi \colon G \Rightarrow G'$ doğal dönüşümleri için $\theta \otimes \psi = \theta \ast \psi \colon F \circ G \Rightarrow F' \circ G'$ yatay bileşke olsun (@def:fnt-horizontal). Değiş tokuş kuralı (@thm:fnt-interchange) $\otimes$'in bir funktör olduğunu söyler. $I = 1_{\mathcal{C}}$ ile bu, katı bir monoidal kategoridir.
6. *Bir monoid.* $(M, \cdot, e)$ bir monoid olsun. $M$ kümesi üzerindeki ayrık kategorinin (@def:cat-discrete) yalnızca birim morfizmaları vardır. $m \otimes n = m \cdot n$, $1_m \otimes 1_n = 1_{m \cdot n}$ ve $I = e$ ile bu, katı bir monoidal kategoridir (@exr:mcc-discrete).
7. *Matrisler.* Matrislerin $\mathrm{Mat}_K$ kategorisinde (@def:cat-matrices) $m \otimes n = m n$ olsun ve $A \otimes B$ Kronecker çarpımı olsun. @prop:tp-kronecker-rules önermesindeki $(A \otimes B)(C \otimes D) = A C \otimes B D$ kuralı $\otimes$'in bir funktör olduğunu söyler. $I = 1$ ile bu, katı bir monoidal kategoridir, çünkü $(A \otimes B) \otimes C = A \otimes (B \otimes C)$ ve $(1) \otimes A = A = A \otimes (1)$.

İlk dört örnekte birleştirici bir birim morfizma değildir. Çarpımı kategorik çarpım olan monoidal bir kategoriye Kartezyen denir ve $(\mathsf{Vect}_K, \otimes, K)$ Kartezyen değildir (@sec:mcc-opening).

## Koordinatlarda beşgen

Son örnek, vektör uzaylarının birleştiricilerini koordinatlarda açıklar. $U$, $V$ ve $W$'nin tabanları $0 \le i < m$, $0 \le k < n$ ve $0 \le l < p$ için $e_i$, $f_k$ ve $g_l$ olsun. $U \otimes V$'nin tabanını Kronecker çarpımının yaptığı gibi, $e_i \otimes f_k$ vektörü $i n + k$ yerinde olacak biçimde sıralayın. O zaman $(e_i \otimes f_k) \otimes g_l$, $(U \otimes V) \otimes W$'nin $(i n + k) p + l$ yerindedir ve $e_i \otimes (f_k \otimes g_l)$, $U \otimes (V \otimes W)$'nin $i (n p) + (k p + l)$ yerindedir. Bu sayılar eşittir. Demek ki $\alpha_{U, V, W}$'nin matrisi $m n p$ boyutlu birim matristir. $n$'yi $K^n$'ye gönderen $\mathrm{Mat}_K \to \mathsf{Vect}_K$ funktörü, sonlu boyutlu uzaylar üzerine bir denkliktir (@thm:eqv-mat-vect) ve $\mathrm{Mat}_K$'nin katı yapısını $\mathsf{Vect}_K$'nin yapısına çevirir. @fig:mcc-pentagon içindeki resim bunu dört uzay için kontrol eder.

`monoidal` paketi iki matrisin tensör çarpımını şu algoritmayla hesaplar.

::: algorithm alg:mcc-kronecker (İki matrisin tensör çarpımı)
1. $A$, $n \times m$ boyutlu ve $B$, $p \times q$ boyutlu olsun; $C$ de $n p \times m q$ boyutlu sıfır matrisi olsun
2. $0 \le i < n$, $0 \le j < m$, $0 \le k < p$ ve $0 \le l < q$ için:
3. | $c_{i p + k, j q + l} = a_{ij} b_{kl}$ yazın
4. $C$'yi döndürün
:::

::: lean alg:mcc-kronecker
:::

Algoritma $n m p q$ çarpma kullanır. $e_i$ ve $f_k$, $A$ ve $B$'nin hedeflerinin tabanları, $e'_j$ ve $f'_l$ de kaynaklarının tabanları olsun. $C$'nin $i p + k$ satırı $e_i \otimes f_k$'ye, $j q + l$ sütunu da $e'_j \otimes f'_l$'ye aittir. Demek ki $C$, $A \otimes B$'nin Kronecker sırasındaki matrisidir.

```go file=examples/F6/monoidal/monoidal.go region=kronecker
n, m, p, q := a.Rows(), a.Cols(), b.Rows(), b.Cols()
c := Zero(n*p, m*q)
for i := 0; i < n; i++ {
    for j := 0; j < m; j++ {
        for k := 0; k < p; k++ {
            for l := 0; l < q; l++ { // (e_i ⊗ f_k)-th row, (e'_j ⊗ f'_l)-th column
                c[i*p+k][j*q+l].Mul(a[i][j], b[k][l])
            }
        }
    }
}
```

`Assoc` fonksiyonu, $\alpha_{U, V, W}$'nin matrisini taban vektörlerinin yerlerinden kurar. Testler bunun birim matris olduğunu kontrol eder; ayrıca @prop:tp-kronecker-rules önermesindeki kuralları rastgele rasyonel matrisler üzerinde kontrol eder.

::: check chk:mcc-monoidal
1. $(\mathsf{Set}, \times, 1)$'de $\alpha$, $\lambda$ ve $\rho$'yu elemanlar üzerinde yazın ve üçgeni $((a, \ast), b)$ elemanı üzerinde kontrol edin.
2. $A = \begin{pmatrix} 1 & 2 \end{pmatrix}$ ve $B = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ için $A \otimes B$'yi @alg:mcc-kronecker algoritmasıyla hesaplayın. Kaynağı ve hedefi $\mathrm{Mat}_K$'nin hangi nesneleridir?
3. Bir $M$ monoidinin monoidal kategorisinde $\alpha_{a, b, c}$, $\lambda_a$ ve $\rho_a$ nedir?
:::
