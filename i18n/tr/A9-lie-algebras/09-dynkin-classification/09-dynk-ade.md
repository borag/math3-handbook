---
title: "Başka yerlerde A, D ve E diyagramları"
source: content/A9-lie-algebras/09-dynkin-classification/09-dynk-ade.md
source_hash: "09b1fb65"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yalnızca tekli ayrıtları olan diyagramlar $A_n$, $D_n$, $E_6$, $E_7$ ve $E_8$'dir. Bunlar, hiçbir Lie cebiri olmadan başlayan başka birkaç sınıflandırmada da ortaya çıkar. Bu kısım bunlardan birini gösterir, sonra öteki diyagramları bunlardan geri elde eder.

## Sadaklar

Sadak yönlü bir çizgedir ve bir temsili her köşeye bir vektör uzayı, her oka bir doğrusal dönüşüm koyar (@def:lmod-quiver-representation). Temsiller, yol cebiri üzerindeki modüllerdir (@prop:lmod-quiver-modules). Demek ki direkt toplamları vardır ve sıfırdan farklı bir temsil, sıfırdan farklı iki temsilin direkt toplamı değilse ayrışmazdır. Cebirsel kapalı bir $k$ cismi üzerinde sonlu boyutlu uzaylar alırız. Bir temsilin $d$ boyut vektörünün $i$ yerinde, $i$ köşesindeki uzayın boyutu bulunur.

::: proposition prop:dynk-gabriel (Gabriel teoremi, ispatsız) {lean="none: Mathlib has no quiver representations of finite type, and the book gives no proof"}
$\Omega$ sonlu, bağlantılı bir sadak olsun. Bunun, izomorfizma farkıyla yalnızca sonlu sayıda ayrışmaz temsili ancak ve ancak çizgesi, yönler olmadan, $A_n$, $D_n$, $E_6$, $E_7$ ve $E_8$'den biri ise vardır. Bu durumda boyut vektörü, ayrışmaz temsillerin izomorfizma sınıflarından, basit köklere göre katsayıların vektörleri olarak yazılan pozitif köklere birebir örten bir dönüşüm verir.
:::

İspat [@gabriel1972] içindedir. Pozitif kökler okların yönlerine bağlı olmadığından, sınıfların sayısı da onlara bağlı değildir.

::: example ex:dynk-quiver-a3 ($A_3$ tipindeki sadak)
$1 \to 2 \to 3$ sadağını alın. Önerme gereğince, $A_3$'ün her pozitif kökü için yalnız bir tane olmak üzere, altı ayrışmaz temsil vardır. Bunların art arda gelen bazı köşelerinde $k$ uzayı, bunların arasında birim dönüşüm ve başka yerlerde $0$ vardır.

| Pozitif kök | Boyut vektörü | Temsil |
| --- | --- | --- |
| $\alpha_1$ | $(1, 0, 0)$ | $k \to 0 \to 0$ |
| $\alpha_2$ | $(0, 1, 0)$ | $0 \to k \to 0$ |
| $\alpha_3$ | $(0, 0, 1)$ | $0 \to 0 \to k$ |
| $\alpha_1 + \alpha_2$ | $(1, 1, 0)$ | $k \to k \to 0$ |
| $\alpha_2 + \alpha_3$ | $(0, 1, 1)$ | $0 \to k \to k$ |
| $\alpha_1 + \alpha_2 + \alpha_3$ | $(1, 1, 1)$ | $k \to k \to k$ |

Demek ki iki $V_1 \to V_2 \to V_3$ doğrusal dönüşümü, izomorfizma farkıyla altı sayıyla, yani bu temsillerin katlılıklarıyla betimlenir. @exr:dynk-gabriel bu durumu ispatlar.
:::

Diyagramlar neden işin içine girer? Bir $d$ boyut vektörü için şunu koyalım:
$$ q(d) = \sum_i d_i^2 - \sum_{i \to j} d_id_j . $$ {#eq:dynk-quiver-form}
Birinci toplam, bütün taban değiştirmelerin grubunun boyutudur. İkincisi, boyut vektörü $d$ olan bütün temsillerin uzayının boyutudur. Bütün uzaylarda ortak bir skaler hiçbir şeyi değiştirmez. Demek ki sonlu sayıda sınıf olması ancak, elemanları $\geq 0$ olan bütün $d \neq 0$'lar için $q(d) \geq 1$ ise mümkündür. Ama bütün $\alpha_i$'lerin uzunluğunun karesi $2$ ise ve iç çarpımları çizge veriyorsa, $\beta = \sum d_i\alpha_i$ için $q(d) = \tfrac12(\beta, \beta)$'dır. Demek ki sadak üzerindeki koşul, Kısım 9.4'ün bir vektör kümesi üzerindeki koşuludur: uzunluklar pozitif olmalıdır. Pozitif kökler için $q(d) = 1$'dir.

## Katlama

Oklu diyagramlar, oksuz olanlardan elde edilebilir. A, D ve E tiplerinin bazı diyagramlarının bir simetrisi, yani köşelerin, ayrıtları koruyan bir $\sigma$ permütasyonu vardır. Basit köklerin her yörüngesinin ortalamasını alırız.

::: example ex:dynk-fold-d4 ($D_4$'ten $G_2$'ye)
$D_4$ diyagramının ortasında $2$ köşesi vardır ve $\sigma$, $1, 3, 4$ köşelerini bir devirle permüte eder. Şunları koyalım:
$$ \beta_1 = \tfrac13(\alpha_1 + \alpha_3 + \alpha_4), \qquad \beta_2 = \alpha_2 . $$
$\beta_1$'deki üç kök birbirine ortogonaldir, dolayısıyla $(\beta_1, \beta_1) = \tfrac19 \cdot 6 = \tfrac23$'tür. Ayrıca $(\beta_2, \beta_2) = 2$ ve $(\beta_1, \beta_2) = \tfrac13 \cdot (-3) = -1$'dir. Demek ki $\langle\beta_1, \beta_2\rangle = -1$ ve $\langle\beta_2, \beta_1\rangle = -2 : \tfrac23 = -3$'tür. Bu, $\beta_1$ kısa olmak üzere $G_2$'nin Cartan matrisidir.
:::

$\sigma$'nın mertebesi $2$ olduğunda ve hiçbir ayrıt aynı yörüngenin iki köşesini birleştirmediğinde aynı hesap işler. $\sigma$'nın sabit bıraktığı bir köşe, uzunluğunun karesi $2$ olan uzun bir kök verir. İki köşeli bir yörünge, uzunluğunun karesi $1$ olan kısa bir kök verir. Birleştirilmiş bir uzun ve bir kısa kökün iç çarpımı $-1$, iki kısa kökünki $-\tfrac12$'dir.

| Diyagram | Yörüngeler | Sonuç |
| --- | --- | --- |
| $A_{2n-1}$, $n \geq 2$ | $i < n$ için $\{i, 2n - i\}$, ve $\{n\}$ | $C_n$ |
| $D_{n+1}$, $n \geq 3$ | $i < n$ için $\{i\}$, ve $\{n, n + 1\}$ | $B_n$ |
| $E_6$ | $\{2\}, \{4\}, \{3, 5\}, \{1, 6\}$ | $F_4$ |
| $D_4$ | $\{2\}, \{1, 3, 4\}$ | $G_2$ |

$E_6$'da yörüngeler, iki uzun ve iki kısa kökü olan $\{2\}, \{4\}, \{3, 5\}, \{1, 6\}$ zincirini oluşturur, dolayısıyla bu, $F_4$'ün $1, 2, 3, 4$ zinciridir (@fig:dynk-folding). $A_{2n-1}$'de, $C_n$'deki gibi, yalnızca son kök uzundur. $D_{n+1}$'de, $B_n$'deki gibi, yalnızca son kök kısadır. Demek ki A, D ve E tipleri bütün sınıflandırmayı içerir: öteki dört tip, onların simetriler altındaki görüntüleridir.

::: figure fig:dynk-folding {fig=a9-dynk-folding width=0.95}
Bir simetri boyunca katlama: $E_6$, $F_4$'ü verir (solda) ve $D_4$, $G_2$'yi verir (sağda). Bir yörüngenin köşeleri üst üstedir ve aynı renktedir. Alttaki diyagramların numaraları $F_4$ ve $G_2$'nin numaralarıdır.
:::

::: check chk:dynk-ade
1. Çizgesi $D_4$ olan bir sadağın izomorfizma farkıyla kaç ayrışmaz temsili vardır?
2. Ortada bir köşesi ve öteki köşelerden ona giden dört oku olan sadak ve $d = (2; 1, 1, 1, 1)$ için $q(d)$'yi hesaplayın. Sonuç, sınıfların sayısı hakkında ne söyler?
3. $A_3$'ü simetrisi boyunca katlayın ve iki ortalamanın Cartan matrisini bulun.
:::
