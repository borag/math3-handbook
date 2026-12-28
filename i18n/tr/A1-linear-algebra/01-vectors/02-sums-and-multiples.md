---
title: Toplamlar ve katlar
source: content/A1-linear-algebra/01-vectors/02-sums-and-multiples.md
source_hash: "c88486b3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbf{u} = (2, 1)$ hareketini yapın, sonra $\mathbf{v} = (1, 3)$ hareketini yapın. Başlangıç noktasının $2 + 1 = 3$ birim doğusunda ve $1 + 3 = 4$ birim kuzeyinde, yani $(3, 4)$ noktasında bitirirsiniz. Önce $\mathbf{v}$'yi, sonra $\mathbf{u}$'yu yaparsanız aynı yerde bitirirsiniz. @fig:vector-sum-parallelogram iki yolu da çiziyor. İki yol birlikte bir paralelkenarın kenarlarıdır ve sonuç onun köşegenidir.

::: figure fig:vector-sum-parallelogram {fig=a1-parallelogram width=0.6}
$\mathbf{u} = (2, 1)$ ve $\mathbf{v} = (1, 3)$ için paralelkenar kuralı. (a)'da $\mathbf{v}$'nin kuyruğu $\mathbf{u}$'nun ucundadır. (b)'de sıra tersinedir. İki yol da $(3, 4)$ noktasında biter. (c)'de iki yol bir paralelkenarın kenarlarıdır ve köşegeni $\mathbf{u} + \mathbf{v}$'dir.
:::

Şimdi $\mathbf{v}$ hareketini iki kez yapın. $2 \cdot 1 = 2$ doğuya ve $2 \cdot 3 = 6$ kuzeye gidersiniz: ok yönünü korur ve uzunluğu iki katına çıkar. $\mathbf{v}$ hareketini geriye doğru yapmak $(-1, -3)$ verir. İki hareket de her elemanı aynı sayıyla çarpar.

::: definition def:sum-and-multiple (Toplam ve skaler kat)
$\mathbf{u} = (u_1, \dots, u_n)$ ve $\mathbf{v} = (v_1, \dots, v_n)$, $\mathbb{R}^n$ içinde iki vektör ve $c$ bir gerçek sayı olsun. $\mathbf{u}$ ile $\mathbf{v}$'nin toplamı ve $\mathbf{v}$'nin $c$ ile **skaler kat**ı (scalar multiple) şu vektörlerdir:
$$ \mathbf{u} + \mathbf{v} = (u_1 + v_1, \dots, u_n + v_n), \qquad c\mathbf{v} = (c v_1, \dots, c v_n). $$
:::

::: lean def:sum-and-multiple
:::

Doğrusal cebirde bir vektörü çarpan gerçek sayıya [skaler]{.idx} denir. Bütün elemanları 0 olan vektör **sıfır vektörü** (zero vector) $\mathbf{0}$'dır. Okunun uzunluğu ve yönü yoktur. $\mathbf{v}$'nin negatifi $-\mathbf{v} = (-1)\mathbf{v}$'dir ve fark $\mathbf{u} - \mathbf{v} = \mathbf{u} + (-\mathbf{v})$'dir.

Farkın da bir resmi vardır. $\mathbf{v} + (\mathbf{u} - \mathbf{v}) = \mathbf{u}$ olduğundan, $\mathbf{u} - \mathbf{v}$ vektörü $\mathbf{v}$'nin ucundan $\mathbf{u}$'nun ucuna giden harekettir. Bu yine @sec:arrows-and-lists kısmındaki kuraldır: $P$'den $Q$'ya giden ok $Q - P$'yi gösterir.

::: example ex:sums-and-multiples (Toplamlar ve katlar)
$\mathbf{u} = (2, 1)$ ve $\mathbf{v} = (1, 3)$ için:
$$ \mathbf{u} + \mathbf{v} = (3, 4), \quad \mathbf{u} - \mathbf{v} = (1, -2), \quad 2\mathbf{u} = (4, 2), \quad -\tfrac12 \mathbf{v} = (-\tfrac12, -\tfrac32). $$
$\mathbb{R}^3$ içinde, $(1, 0, 2) + 3(0, 1, -1) = (1, 3, -1)$.
:::

@fig:scalar-multiples bir vektörün katlarını gösteriyor. Pozitif katlar aynı yöne bakar, negatif katlar ters yöne bakar ve $0\mathbf{v} = \mathbf{0}$'dır. Katlar birlikte, orijinden geçen ve $\mathbf{v}$ yönündeki doğruyu doldurur.

::: figure fig:scalar-multiples {fig=a1-scalar-multiples width=0.75}
$\mathbf{v} = (2, 1)$ vektörünün $c = -2, -1, 0, \tfrac12, 1, 2, \tfrac52$ için $c\mathbf{v}$ katları. Bütün uçlar orijinden geçen aynı doğru üzerindedir. Negatif bir $c$ oku ters yöne çevirir.
:::

$(1, 2)$ ile $(1, 2, 3)$'ü toplayamazsınız: tanım, eleman sayısı aynı olan iki vektör ister ve $(1, 2)$'nin 3 ile toplanacak üçüncü bir elemanı yoktur.

## Vektör aritmetiğinin kuralları

Toplamlar ve katlar eleman eleman işler, bu yüzden sayıların aritmetiğinin kurallarına uyar. Sekiz kuralı bir araya getiriyoruz. Bölüm 4 bu sekiz kuralı vektör uzayının tanımı olarak alır, bu yüzden onları adlarıyla bilmekte yarar vardır.

::: proposition prop:vector-arithmetic (Vektör aritmetiğinin kuralları)
$\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$, $\mathbb{R}^n$ içinde vektörler ve $c$, $d$ gerçek sayılar olsun. O zaman:

1. $\mathbf{u} + \mathbf{v} = \mathbf{v} + \mathbf{u}$;
2. $(\mathbf{u} + \mathbf{v}) + \mathbf{w} = \mathbf{u} + (\mathbf{v} + \mathbf{w})$;
3. $\mathbf{v} + \mathbf{0} = \mathbf{v}$;
4. $\mathbf{v} + (-\mathbf{v}) = \mathbf{0}$;
5. $1\mathbf{v} = \mathbf{v}$;
6. $(cd)\mathbf{v} = c(d\mathbf{v})$;
7. $c(\mathbf{u} + \mathbf{v}) = c\mathbf{u} + c\mathbf{v}$;
8. $(c + d)\mathbf{v} = c\mathbf{v} + d\mathbf{v}$.
:::

::: proof
İki vektör, elemanları her konumda eşit olduğunda eşittir (@def:vector). Bu yüzden 1'den $n$'ye kadar her $i$ için iki tarafın $i$. elemanını karşılaştırırız. 1. kural için, $\mathbf{u} + \mathbf{v}$'nin $i$. elemanı $u_i + v_i$'dir ve $\mathbf{v} + \mathbf{u}$'nun $i$. elemanı $v_i + u_i$'dir. Gerçek sayılarda toplama değişmeli olduğundan bunlar eşittir. 7. kural için, $c(\mathbf{u} + \mathbf{v})$'nin $i$. elemanı $c(u_i + v_i)$'dir ve $c\mathbf{u} + c\mathbf{v}$'nin $i$. elemanı $c u_i + c v_i$'dir. Gerçek sayıların dağılma özelliğiyle bunlar eşittir. Diğer altı kural da aynı biçimde işler ve her elemanda gerçek sayıların bir kuralı kullanılır. 2. kural toplamanın birleşme özelliğini, 3. kural $v_i + 0 = v_i$'yi, 4. kural $v_i + (-v_i) = 0$'ı kullanır. 5. kural $1 \cdot v_i = v_i$'yi, 6. kural çarpmanın birleşme özelliğini, 8. kural $(c + d)v_i = c v_i + d v_i$ dağılma özelliğini kullanır.
:::

Lean sekiz kuralı, “ve” için $\land$ işaretiyle bağlanmış tek bir önermede kontrol eder:

::: lean prop:vector-arithmetic
:::

1\. kural, @fig:vector-sum-parallelogram içindeki paralelkenardır: çevresindeki iki yol aynı noktada biter. 7. kural, bir paralelkenarı $c$ katına uzatırsanız köşegeninin de $c$ katına uzadığını söyler.

::: pitfall
Burada iki vektörün çarpımı için bir kural yoktur. $(u_1 v_1, \dots, u_n v_n)$ sütunu vardır ama oklar için bir anlamı yoktur ve bu bölümde kullanılmaz. Vektörlerin önemli olan çarpımı @sec:dot-length-angle kısmındaki iç çarpımdır ve değeri bir vektör değil, bir sayıdır.
:::

::: pitfall
İki okun toplamı, uç uca yolun okudur. $\mathbf{v}$'yi $\mathbf{u}$'nun ucundan çizin, sonra orijini yeni uçla birleştirin. İki oku da orijinden çizerseniz, $\mathbf{u}$'nun ucundan $\mathbf{v}$'nin ucuna giden ok $\mathbf{v} - \mathbf{u}$'dur, $\mathbf{u} + \mathbf{v}$ değil.
:::

::: check chk:sums-and-multiples
1. $3(1, -1, 2) - 2(0, 1, 1)$ vektörünü hesaplayın.
2. $2\mathbf{x} + (1, 4) = (5, 0)$ eşitliğini sağlayan $\mathbf{x}$ vektörünü bulun.
3. $(2, 1)$ vektörünün hangi katının ucu $(-3, -\tfrac32)$ noktasındadır?
:::
