---
title: Bölme halkaları üzerinde matris halkaları
source: content/A6-modules/11-artin-wedderburn/01-artw-matrix-rings.md
source_hash: "47334876"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Bir matris halkasının sol idealleri

$M_2(\mathbb{F}_2)$ halkasının $16$ elemanı vardır ve alt kümeleri üzerinde yapılan bir arama tam olarak beş sol ideal bulur. Bunlar $0$, halkanın kendisi ve her biri $4$ elemanlı üç sol idealdir. Üçünün her biri, satırları $\mathbb{F}_2^2$ satır uzayındaki bir $W$ doğrusunda bulunan matrislerin kümesidir (@fig:artw-left-ideals). Örneğin, iki satırı da $W = \langle (1, 0) \rangle$ içinde olan matrisler, ikinci sütunu $0$ olan matrislerdir.

::: figure fig:artw-left-ideals {fig=a6-artw-left-ideals width=0.95}
$\mathbb{F}_2^2$ içinde $0$'dan geçen üç doğru ve $M_2(\mathbb{F}_2)$ halkasının $4$ elemanlı üç sol ideali. Bir matrisin her iki satırı da $W$ doğrusunda ise matris aynı renkteki sol idealde bulunur. Burada $a, b \in \mathbb{F}_2$.
:::

Bunun nedeni, soldan çarpmanın satırlar üzerinde etki etmesidir. $BA$ matrisinin $i$. satırı $\sum_k b_{ik} \cdot (A \text{ matrisinin } k \text{. satırı})$ olur; yani $A$'nın satırlarının, katsayıları solda olan bir bileşimidir. Aynısı her $D$ bölme halkası için de geçerlidir. $D$ üzerinde bir sol vektör uzayı olan satır uzayını $D^{1 \times n}$ ile yazalım ve $E_{ij}$ matris birimleri olsun.

::: proposition prop:artw-left-ideals (Sol idealler ve alt uzaylar) {lean="none: the bijection with subspaces needs a row by row argument with matrix units, a long argument that is not in Lean yet"}
$D$ bir bölme halkası ve $n \geq 1$ olsun. $D^{1 \times n}$ uzayının bir sol alt uzayı $W$ için, $L_W$ kümesi $M_n(D)$ içinde bütün satırları $W$'de bulunan matrislerin kümesi olsun. O zaman $W \mapsto L_W$, $D^{1 \times n}$ uzayının sol alt uzaylarından $M_n(D)$ halkasının sol ideallerine giden birebir ve örten bir fonksiyondur ve içermeleri korur.
:::

::: proof
$BA$ matrisinin satırları $A$'nın satırlarının bileşimleridir, bu yüzden $L_W$ bir sol idealdir. $L$ bir sol ideal olsun ve $W$, $L$'nin bütün elemanlarının bütün satırlarının kümesi olsun. $r$, $A \in L$ matrisinin $i$. satırı ise, $E_{1i} A \in L$ matrisinin ilk satırı $r$, öteki satırları $0$'dır. Böylece $E_{1i}A + E_{1j}A'$ matrisinin ilk satırı $r + r'$ olur ve $(d E_{11})E_{1i}A$ matrisinin ilk satırı $dr$ olur. Demek ki $W$ bir sol alt uzaydır ve $W$'nin seçiminden $L \subseteq L_W$ olur. Tersine, satırları $a_1, \dots, a_n$ olan $A \in L_W$ alalım. Her $a_i$, bir $A_i \in L$ matrisinin $j_i$. satırıdır; bu yüzden $E_{i j_i} A_i \in L$ matrisinin $i$. satırı $a_i$, öteki satırları $0$'dır. Bunların toplamı $A$ olduğundan $A \in L$ olur. Dolayısıyla $L = L_W$ olur. $W$ alt uzayı $L_W$'nin satırlarının kümesidir, bu yüzden $W \mapsto L_W$ birebirdir.
:::

Böylece $M_n(D)$ halkasının sol idealleri, satır vektörlerinden oluşan $D^{1 \times n}$ uzayının sol alt uzaylarıyla aynı kafesi oluşturur. $D = \mathbb{F}_2$ ve $n = 2$ için beş alt uzay vardır; bu da yukarıdaki beş sol ideali verir.

::: definition def:artw-minimal-left-ideal (Minimal sol ideal)
Bir $R$ halkasının **minimal sol ideal**i (minimal left ideal), $0$ ve $L$ dışında hiçbir sol ideal içermeyen $L \neq 0$ sol idealidir.
:::

::: lean def:artw-minimal-left-ideal
:::

Minimal sol ideal, ${}_R R$ modülünün bir basit alt modülü ile aynı şeydir. $M_n(D)$ içinde minimal sol idealler, $\dim W = 1$ olan $L_W$ idealleridir. $W = D e_1$ için bu, @prop:ssm-matrix-simple içindeki gibi, ilk sütunun dışında $0$ olan matrislerin $C_1$ kümesidir. $\mathbb{Z}$ halkasının minimal ideali yoktur, çünkü her $n \geq 1$ için $n\mathbb{Z} \supsetneq 2n\mathbb{Z} \neq 0$ olur.

## Basit halkalar

$M_n(D)$ halkasının iki yanlı idealleri, sol ideallerinden çok daha azdır. A4'te bir $F$ cismi için $M_n(F)$ halkasının $0$ ve kendisi dışında iki yanlı ideali olmadığı gösterildi (@prop:rng-matrix-ideals). Aynı ispat bir bölme halkası üzerinde de işler.

::: definition def:artw-simple-ring (Basit halka)
$R \neq 0$ olan ve tek iki yanlı idealleri $0$ ile $R$ olan bir $R$ halkasına **basit halka** (simple ring) denir.
:::

::: lean def:artw-simple-ring
:::

Bir bölme halkası basittir, çünkü sıfırdan farklı her eleman tersinirdir. Bir değişmeli halka ancak ve ancak cisim ise basittir (@thm:rng-field-ideals). Basit bir halka, kendi üzerinde basit bir modül olmak zorunda değildir: $M_2(\mathbb{F}_2)$ basit bir halkadır, ama $0$ ve $M_2(\mathbb{F}_2)$ dışında üç sol ideali vardır.

::: theorem thm:artw-matrix-simple (Bir bölme halkası üzerinde matris halkaları)
$D$ bir bölme halkası ve $n \geq 1$ olsun. O zaman $M_n(D)$ basit bir halkadır, sol ve sağ Artin halkasıdır ve yarı basittir. İzomorfizma farkıyla tek basit sol modülü $D^n$ sütun modülüdür ve $\operatorname{End}_{M_n(D)}(D^n) \cong D^{\mathrm{op}}$ olur.
:::

::: proof
$J \neq 0$ iki yanlı bir ideal olsun ve $a_{kl} \neq 0$ olacak biçimde $A \in J$ alalım. Her $i, j$ için
$$ (a_{kl}^{-1} I) \, E_{ik} \, A \, E_{lj} = a_{kl}^{-1} a_{kl} E_{ij} = E_{ij} , $$
ve bu eleman $J$ içindedir. Dolayısıyla $I = E_{11} + \dots + E_{nn} \in J$ ve $J = M_n(D)$ olur.

Her sol ideal, $dI$ skaler matrisleri için $M_n(D) \cong D^{n^2}$ uzayının bir sol alt uzayıdır; bu yüzden sol ideallerin kesin azalan bir zincirinin uzunluğu en çok $n^2$'dir. Aynısı sağ idealler için de geçerlidir. Demek ki $M_n(D)$ sol ve sağ Artin halkasıdır (bkz. @def:flen-left-artinian). Son ifadeler @prop:ssm-matrix-ring, @prop:ssm-matrix-simple ve @ex:ssm-end-column ile gösterilir.
:::

::: lean thm:artw-matrix-simple
:::

Bu bölümün geri kalanı karşıtını ispatlar. Sol Artin halkası olan basit bir halka bir $M_n(D)$ halkasıdır (@thm:artw-wedderburn) ve yarı basit bir halka bu tür halkaların çarpımıdır (@thm:artw-artin-wedderburn).

::: pitfall pit:artw-end-op
$\operatorname{End}_{M_n(D)}(D^n)$ halkası $D^{\mathrm{op}}$'dir, $D$ değil. $\rho_d(v) = vd$ dönüşümü doğrusaldır ve $\rho_d \rho_{d'}(v) = v d' d$ olduğundan $\rho_d \rho_{d'} = \rho_{d'd}$ olur. Bir cisimde ya da $q \mapsto \bar q$ ile kendi karşıt halkasına izomorf olan $\mathbb{H}$ kuaterniyonlarında bu fark görünmez. Genelde görünür, bu yüzden tarafı takip edin.
:::

::: check chk:artw-matrix-rings
1. $M_2(\mathbb{F}_3)$ halkasının kaç sol ideali vardır?
2. $M_3(\mathbb{Q})$ halkasının hangi sol ideali, satır vektörlerinin $x_3 = 0$ düzlemine karşılık gelir?
3. $\mathbb{Z}/6$ basit bir halka mıdır? $\mathbb{Z}/7$ basit midir?
:::
