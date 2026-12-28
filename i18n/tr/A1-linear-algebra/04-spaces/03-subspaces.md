---
title: Alt uzaylar
source: content/A1-linear-algebra/04-spaces/03-subspaces.md
source_hash: "069b775c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Fibonacci kuralına uyan diziler, bütün dizilerin uzayının içinde yaşar. $A\mathbf{x} = \mathbf{0}$ denkleminin çözümleri $\mathbb{R}^n$ içinde, polinomlar ise $\mathbb{R}$ üzerindeki fonksiyonların içinde yaşar. Her durumda daha küçük bir vektör uzayı daha büyük bir vektör uzayının içinde durur ve onun işlemlerini kullanır. Bu kısım böyle kümelere ad verir ve onlar için kısa bir test verir.

::: definition def:subspace (Alt uzay)
$V$ bir [[vector-space|vektör uzayı]] olsun. $V$'nin toplaması ve skaler çarpmasıyla birlikte bir vektör uzayı olan bir $S$ alt kümesine $V$'nin bir **alt uzay**ı (subspace) denir.
:::

::: lean def:subspace
:::

Tanımı olduğu gibi kontrol etmek için, $S$'nin vektörlerinin toplamlarının ve katlarının $S$ içinde kaldığını kontrol etmemiz, $S$ içinde bir sıfır ve negatifler bulmamız, sonra sekiz kuralı kontrol etmemiz gerekir. Bu işin çoğu zaten yapılmıştır, çünkü kurallar $V$'nin bütün vektörleri için geçerlidir ve $S$'nin vektörleri bunların arasındadır. Sıradaki teorem yalnızca geriye kalan kısmı tutar.

::: theorem thm:subspace-test (Alt uzay testi)
$V$ bir vektör uzayı olsun. $V$'nin bir $S$ alt kümesi ancak ve ancak şu üç koşul sağlanırsa bir alt uzaydır:

1. $S$, $V$'nin sıfır vektörü $\mathbf{0}$'ı içerir;
2. $S$ içindeki her $\mathbf{u}$ ve $\mathbf{v}$ için $\mathbf{u} + \mathbf{v}$ da $S$ içindedir;
3. $S$ içindeki her $\mathbf{v}$ ve her $c$ gerçek sayısı için $c\mathbf{v}$ de $S$ içindedir.
:::

::: proof
Önce $S$'nin bir alt uzay olduğunu varsayalım. $S$ bu işlemlerle bir vektör uzayı olduğundan $V$'nin işlemleri $S$'nin vektörlerini vermelidir, dolayısıyla 2. ve 3. koşullar sağlanır. 1. koşul için $\mathbf{z}$, $S$ vektör uzayının sıfırı olsun. $S$ içindeki 3. kural $\mathbf{z} + \mathbf{z} = \mathbf{z}$ verir. Bu, $V$ içinde bir denklemdir, bu yüzden @eq:self-sum gereğince $\mathbf{z} = \mathbf{0}$ olur. Demek ki $\mathbf{0}$, $S$ içindedir.

Şimdi üç koşulun sağlandığını varsayalım. 2. ve 3. koşullar uyarınca, $V$'nin işlemlerini $S$'nin vektörlerine uyguladığımızda $S$'nin vektörlerini elde ederiz. $\mathbf{0}$ sıfırı, 1. koşul uyarınca $S$ içindedir. $S$ içindeki bir $\mathbf{v}$ için $-\mathbf{v} = (-1)\mathbf{v}$ negatifi (@prop:scalar-rules), 3. koşul uyarınca $S$ içindedir. Sekiz kural $V$'nin bütün vektörleri için geçerlidir, bu yüzden $S$'nin vektörleri için de geçerlidir. Demek ki $S$, $V$'nin işlemleriyle bir vektör uzayıdır.
:::

1\. koşul, $S$'nin boş olmaması koşuluyla değiştirilebilir. $S$ bir $\mathbf{v}$ vektörünü içeriyorsa, $c = 0$ ile 3. koşul $0\mathbf{v} = \mathbf{0}$'ı $S$ içine koyar. Uygulamada 1. koşul daha hızlı bir kontroldür ve denenecek ilk koşuldur: $\mathbf{0}$'ı içermeyen bir küme alt uzay değildir ve başka bir şeyi kontrol etmeye gerek kalmaz.

2\. ve 3. koşullar birlikte $S$'nin doğrusal bileşimler altında kapalı olduğunu söyler. $\mathbf{v}_1, \dots, \mathbf{v}_k$ vektörleri $S$ içindeyse, her $c_i\mathbf{v}_i$ 3. koşul uyarınca $S$ içindedir ve bunların toplamı, 2. koşulun $k - 1$ kez kullanılmasıyla $S$ içindedir. Yani bir alt uzay, vektörlerinin her doğrusal bileşimini içerir.

## Örnekler

::: example ex:subspaces (Alt uzaylar)
1. Her $V$ vektör uzayında $\{\mathbf{0}\}$ kümesi ve $V$'nin kendisi alt uzaydır. $\{\mathbf{0}\}$'a sıfır alt uzayı diyoruz.
2. $\mathbf{v} \neq \mathbf{0}$ vektörü $\mathbb{R}^n$ içinde olsun. Orijinden geçen $\{t\mathbf{v} : t \in \mathbb{R}\}$ doğrusu bir alt uzaydır: $0\mathbf{v} = \mathbf{0}$'ı içerir ve $s\mathbf{v} + t\mathbf{v} = (s + t)\mathbf{v}$ ile $c(t\mathbf{v}) = (ct)\mathbf{v}$ de onun üzerindedir.
3. $A$, $m \times n$ boyutlu bir matris olsun. $A\mathbf{x} = \mathbf{0}$ denkleminin çözümleri $\mathbb{R}^n$'nin bir alt uzayını oluşturur. $\mathbf{0}$'ı içerir ve 2. ile 3. koşullar @prop:homogeneous-closed ile sağlanır. @sec:column-and-null-space bu alt uzaya $A$'nın sıfır uzayı der.
4. Simetrik $n \times n$ matrisler $\mathbb{R}^{n \times n}$'nin bir alt uzayını oluşturur. Sıfır matrisi simetriktir ve $A^{\mathsf T} = A$ ile $B^{\mathsf T} = B$ ise $(A + B)^{\mathsf T} = A^{\mathsf T} + B^{\mathsf T} = A + B$ ve $(cA)^{\mathsf T} = cA^{\mathsf T} = cA$ olur.
5. Her $\mathcal{P}_n$, $\mathcal{P}$'nin bir alt uzayıdır ve $\mathcal{P}$, değerlerle yapılan işlemlerle $\mathcal{F}(\mathbb{R})$'nin bir alt uzayıdır.
6. $\mathcal{P}_2$ içinde $p(1) = 0$ olan $p$ polinomları bir alt uzay oluşturur. Sıfır polinomunun 1'deki değeri 0'dır ve $p(1) = q(1) = 0$ ise $(p + q)(1) = 0 + 0 = 0$ ve $(cp)(1) = c \cdot 0 = 0$ olur.
7. Fibonacci kuralına @eq:fibonacci-rule uyan diziler, @ex:fibonacci-sum gereğince diziler uzayının bir alt uzayını oluşturur.
:::

6\. örnekte $p(1) = 0$ koşulu katsayılarda doğrusal bir denklemdir: $a_0 + a_1 + a_2 = 0$. 4. örnekte $A^{\mathsf T} = A$ koşulu, $a_{ij} - a_{ji} = 0$ biçimindeki doğrusal denklemlerin bir listesidir. Fibonacci kuralı, her $k$ için bir tane olmak üzere $a_{k+2} - a_{k+1} - a_k = 0$ doğrusal denklemlerinin bir listesidir. Bütün bu durumlarda alt uzay, homojen doğrusal denklemlerin çözüm kümesidir ve @prop:homogeneous-closed ispatı bunun için de geçerlidir. Bir denklemin sağ tarafı 0 değilse, küme 1. koşulu sağlamaz. $p(1) = 1$ olan polinomlar bir alt uzay oluşturmaz, çünkü sıfır polinomunda $p(1) = 0$'dır.

@fig:subspace-or-not düzlemin dört alt kümesini gösteriyor: bir alt uzay ve testi geçemeyen üç küme. Her küme testin farklı bir koşulunda takılır.

::: figure fig:subspace-or-not {fig=a1-subspace-or-not width=0.95}
$\mathbb{R}^2$'nin bir alt uzayı ve alt uzay olmayan üç alt küme. (a) Orijinden geçen $y = x/2$ doğrusu $\mathbf{u}$, $\mathbf{v}$ ve $\mathbf{u} + \mathbf{v}$'yi içerir. (b) $y = x/2 + 1$ doğrusu $\mathbf{0}$'ı içermez ve üzerindeki iki noktanın toplamı olan içi boş nokta doğrunun dışındadır. (c) İki eksenin birleşimi $\mathbf{u}$ ve $\mathbf{v}$'yi içerir ama $\mathbf{u} + \mathbf{v}$'yi içermez. (d) $x \ge 0$, $y \ge 0$ çeyrek düzlemi toplam altında kapalıdır ama $\mathbf{v}$'yi içerir, $-\mathbf{v}$'yi içermez.
:::

::: example ex:not-subspaces (Testi geçemeyen alt kümeler)
1. $y = x/2 + 1$ doğrusu 1. koşulu sağlamaz. 2. koşulu da sağlamaz: $(-1.6, 0.2)$ ve $(0.8, 1.4)$ doğru üzerindedir ama toplamları $(-0.8, 1.6)$ için $x/2 + 1 = 0.6 \neq 1.6$'dır.
2. $x$ ekseni ile $y$ ekseninin birleşimi $\mathbf{0}$'ı içerir ve katlar altında kapalıdır, çünkü bir eksen üzerindeki bir noktanın katı o eksen üzerinde kalır. 2. koşulu sağlamaz: $(1, 0) + (0, 1) = (1, 1)$ iki eksenin de üzerinde değildir.
3. $x \ge 0$ ve $y \ge 0$ olan $(x, y)$ vektörlerinin çeyrek düzlemi $\mathbf{0}$'ı içerir ve toplam altında kapalıdır. 3. koşulu sağlamaz: $(-1)(1, 1) = (-1, -1)$ onun içinde değildir.
4. $\mathbb{R}^2$'nin tam sayı elemanlı vektörleri $\mathbf{0}$'ı içerir, toplam ve negatif altında kapalıdır ama $\tfrac12 (1, 0)$ bunların arasında değildir. 3. koşulu sağlamazlar.
:::

::: pitfall pit:sums-not-enough
Toplam altında kapalı olmak bir alt uzay yapmaz, katlar altında kapalı olmak da yapmaz. Yukarıdaki 3. ve 4. örnekler toplam altında kapalıdır ve 3. koşulu sağlamaz; 2. örnek katlar altında kapalıdır ve 2. koşulu sağlamaz. Üç koşulu da kontrol edin ve bunları seçilmiş birkaç vektörle değil, $S$'nin keyfî vektörleriyle ve keyfî $c$ sayılarıyla kontrol edin. Bir vektör çiftiyle yapılan test bir kümenin alt uzay olmadığını gösterebilir ama alt uzay olduğunu gösteremez.
:::

::: remark rem:subspaces-of-r3
$\mathbb{R}^2$'nin alt uzayları sıfır alt uzayı, orijinden geçen doğrular ve $\mathbb{R}^2$'nin kendisidir (@exr:subspaces-of-plane). $\mathbb{R}^3$'ün alt uzayları sıfır alt uzayı, orijinden geçen doğrular, orijinden geçen düzlemler ve $\mathbb{R}^3$'ün kendisidir. Orijinden geçmeyen bir doğru ya da düzlem hiçbir zaman alt uzay değildir, çünkü $\mathbf{0}$'ı içermez. $\mathbb{R}^3$'ün başka alt uzayı olmadığının ispatı Bölüm 5'teki boyut kavramını kullanır.
:::

Bu kitabın Lean kütüphanesi tanımı `V`'nin bir `S` alt kümesi için ifade eder. Küme, bir Mathlib `Submodule` nesnesinin vektörlerinin kümesi olduğunda bir alt uzaydır; `Submodule`, alt uzayın Mathlib'deki biçimidir. Kütüphane alt uzay testini metindeki üç koşulla ifade eder ve iki yönde de ispatlar. @sec:other-fields kısmındaki gibi, $\mathbb{R}$ yerine herhangi bir `K` cismi üzerinde çalışır.

::: lean thm:subspace-test
:::

::: check chk:subspaces
1. $\mathbb{R}^3$'ün $x + y + z = 0$ olan $(x, y, z)$ vektörlerinin kümesi bir alt uzay mıdır? $x + y + z = 1$ olanlarınki? $xyz = 0$ olanlarınki?
2. İzi $a_{11} + a_{22} = 0$ olan $2 \times 2$ matrislerin kümesi $\mathbb{R}^{2 \times 2}$'nin bir alt uzayı mıdır?
3. $\mathcal{P}_3$ içinde $p(0) = p(1)$ olan polinomların kümesi bir alt uzay mıdır? $p(0) = 1$ olanlarınki?
:::
