---
title: Ne değişmeli ne kodeğişmeli
source: content/F14-monoidal-categories/04-hopf-algebras/07-hpfm-taft.md
source_hash: "c301c13a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Grup cebirleri kodeğişmelidir, bir grup üzerindeki fonksiyonlar ise değişmelidir. Her iki durumda da @thm:hpfm-antipode gereğince $S \circ S = 1$'dir. $S \circ S \neq 1$ olan bir Hopf cebiri var mıdır? Böyle bir cebir ne değişmeli ne de kodeğişmeli olmalıdır.

## Taft cebiri

$n \ge 2$ olsun ve $K$ cismi ilkel bir $n$. dereceden birim kök $q$ içersin. Yani $q^n = 1$ ve $0 < k < n$ için $q^k \neq 1$ olsun. Mertebesi $n$ olan grup benzeri bir $g$ elemanı ve bir $x$ elemanı bulunan, şu bağıntıları sağlayan bir cebir arıyoruz:
$$ g^n = 1 , \qquad x^n = 0 , \qquad g x = q \, x g . $$ {#eq:hpfm-taft-relations}
Üçüncü bağıntı her $g$'yi sağa taşır. Dolayısıyla $g$ ve $x$ ile yazılan her sözcük bir $x^i g^j$'nin katıdır ve
$$ (x^i g^j)(x^k g^l) = q^{jk} \, x^{i + k} g^{j + l} . $$ {#eq:hpfm-taft-product}

::: definition def:hpfm-taft (Taft cebiri)
$H_{n, q}$ **Taft cebiri** (Taft algebra), $0 \le i < n$ ve $j \in \mathbb{Z}/n$ için $x^i g^j$ tabanına ve @eq:hpfm-taft-product çarpımına sahip vektör uzayıdır; burada $i + k \ge n$ için $x^{i + k} = 0$'dır. $n = 2$ ve $q = -1$ için bu, *Sweedler cebiri*dir.
:::

$q^n = 1$ olduğundan $q^{jk}$ kuvveti $j \in \mathbb{Z}/n$ için tanımlıdır. Çarpım birleşmelidir: $x^i g^j$, $x^k g^l$ ve $x^r g^s$'yi çarpmanın her iki yolu da $q^{jk + jr + lr} x^{i + k + r} g^{j + l + s}$ verir. Boyut $n^2$'dir ve @eq:hpfm-taft-relations geçerlidir. Bir $A$ cebirindeki $a$ ve $b$, $g$ ve $x$'in yerinde bu bağıntıları sağlıyorsa $x^i g^j \mapsto b^i a^j$ bir $H_{n, q} \to A$ homomorfizmasıdır, çünkü @eq:hpfm-taft-product bağıntılardan çıkar.

## x için bir koçarpım

$g$ grup benzeri olsun. $x$ ilkel olsaydı $\Delta(x)^n$ içinde $n \, x^{n - 1} \otimes x$ terimi bulunurdu. Bu 0 değildir, çünkü ilkel bir $n$. dereceden birim kökü olan bir cisimde $n \neq 0$'dır. $g$'yi bir yere koyarız:
$$ \Delta(g) = g \otimes g , \qquad \Delta(x) = 1 \otimes x + x \otimes g . $$ {#eq:hpfm-taft-coproduct}
$\Delta(x)^n = 0$ mıdır? $A = 1 \otimes x$ ve $B = x \otimes g$ terimleri değişmeli değildir. $BA = x \otimes gx = q \, x \otimes xg = q AB$ eşitliğini sağlarlar. Karakteristik $p$'de $(A + B)^p$'nin ortasındaki binom katsayıları sıfır olur. Burada aynı işi bir birim kök yapar.

::: lemma lem:hpfm-q-binomial (Bir birim kökte binom teoremi)
$q$ ilkel bir $n$. dereceden birim kök, $A$ ve $B$ de $K$ üzerindeki bir cebirin $BA = q AB$ olan elemanları olsun. O zaman $(A + B)^n = A^n + B^n$ olur.
:::

::: proof
$(A + B)^m$'yi $2^m$ sözcüğe açın. Bir sözcüğü $A^k B^{m - k}$'nin bir katı olarak yazmak için her $A$'yı, önündeki $B$ harflerinin ötesine, sola taşıyın. Her yer değiştirme bir $q$ çarpanı verir. Demek ki
$$ (A + B)^m = \sum_{k = 0}^m c(m, k) \, A^k B^{m - k} , $$
olur; burada $c(m, k)$, $k$ tane $A$ harfi olan bütün sözcükler üzerinden $q^r$'nin toplamıdır ve $r$, bir $B$ ile ondan sonra gelen bir $A$'dan oluşan ikililerin sayısıdır.

$1 \le k \le n$ için, $n + 1$ harfli ve $k$ tane $A$ harfi olan sözcükleri iki yolla sayarız. Son harf $A$ ise önünde $n + 1 - k$ tane $B$ harfi vardır. Son harf $B$ ise hiçbir ikilide yer almaz. İlk harf $A$ ise hiçbir ikilide yer almaz; $B$ ise kendisinden sonra $k$ tane $A$ harfi vardır. Demek ki
$$ q^{n + 1 - k} c(n, k - 1) + c(n, k) = c(n + 1, k) = c(n, k - 1) + q^k c(n, k) . $$
Buna göre $(1 - q^k) \, c(n, k) = (1 - q^{n + 1 - k}) \, c(n, k - 1)$ olur. $k = 1$ için sağ yan 0'dır, çünkü $q^n = 1$'dir. Demek ki $c(n, 1) = 0$ olur. $k = 2, \dots, n - 1$ için $c(n, k - 1) = 0$'dan $c(n, k) = 0$ elde ederiz, çünkü $1 - q^k \neq 0$'dır. Yalnızca $c(n, 0) = c(n, n) = 1$ kalır.
:::

::: theorem thm:hpfm-taft (Taft cebiri)
$H_{n, q}$ cebiri üzerinde @eq:hpfm-taft-coproduct eşitliklerini sağlayan tam olarak bir Hopf cebiri yapısı vardır. Bu yapı için $\varepsilon(g) = 1$, $\varepsilon(x) = 0$, $S(g) = g^{-1}$ ve $S(x) = -x g^{-1}$'dir. Ne değişmeli ne kodeğişmelidir. Ayrıca $S^2(x) = q x$'tir ve $S$'nin mertebesi $2n$'dir.
:::

::: proof
Plan şudur: $\Delta$, $\varepsilon$ ve $S$'yi $g$ ve $x$ üzerinde tanımlarız, görüntüler için @eq:hpfm-taft-relations bağıntılarını ve üreteçler üzerinde aksiyomları kontrol ederiz.

*Koçarpım.* $\Delta(g)^n = 1$'dir ve @lem:hpfm-q-binomial gereğince $\Delta(x)^n = A^n + B^n = 1 \otimes x^n + x^n \otimes g^n = 0$ olur. Ayrıca
$$ \Delta(g) \Delta(x) = g \otimes gx + gx \otimes g^2 = q \, (g \otimes xg + xg \otimes g^2) = q \, \Delta(x) \Delta(g) . $$
Demek ki $\Delta$ bir $H_{n, q} \to H_{n, q} \otimes H_{n, q}$ homomorfizmasına genişler. $\varepsilon(g) = 1$ ve $\varepsilon(x) = 0$ sayıları da bağıntıları sağlar, dolayısıyla $\varepsilon$, $K$'ye giden bir homomorfizmadır.

*Bir kocebirin yasaları.* @eq:hpfm-comonoid içindeki bütün dönüşümler homomorfizmadır, dolayısıyla onları $g$ ve $x$ üzerinde karşılaştırırız. $g$ için @ex:hpfm-coalgebras örneğindeki gibi geçerlidirler. $x$ için kobirleşme yasasının her iki yanı şudur:
$$ 1 \otimes 1 \otimes x + 1 \otimes x \otimes g + x \otimes g \otimes g . $$
Kobirim yasaları $1 \cdot x + 0 \cdot g = x$ ve $1 \cdot 0 + x \cdot 1 = x$'tir. Demek ki $H_{n, q}$ bir bicebirdir.

*Antipot.* $a = g^{-1}$ ve $b = -x g^{-1}$ olsun. Çarpımları ters çeviren, $S(g) = a$ ve $S(x) = b$ olan bir $S$ doğrusal dönüşümü istiyoruz. Bunun için $a$ ve $b$, bağıntıları bütün çarpımların sırası ters çevrilmiş olarak sağlamalıdır. $a^n = 1$'dir. @eq:hpfm-taft-product gereğince $b^n$ kuvveti $x^n = 0$'ın bir katıdır. Üçüncü bağıntı $b a = q \, a b$ olur ve bu geçerlidir: $g^{-1} x = q^{-1} x g^{-1}$, $q \, a b = -q \, g^{-1} x g^{-1} = -x g^{-2} = b a$ verir. Demek ki $S$ vardır. @lem:hpfm-generators gereğince aksiyomu üreteçler üzerinde test ederiz. $g$ için bu, $g^{-1} g = 1 = g g^{-1}$'dir. $x$ için şunlar geçerlidir:
$$ S(1) x + S(x) g = x - x g^{-1} g = 0 , \qquad 1 \cdot S(x) + x S(g) = -x g^{-1} + x g^{-1} = 0 . $$

*Biriciklik.* Bir $\Delta$ homomorfizması üreteçler üzerindeki değerleriyle belirlenir. Kobirim $\Delta$ ile (@exr:hpfm-counit), $S$ ise @thm:hpfm-antipode gereğince belirlenir.

*Son iddialar.* $q \neq 1$ olduğundan $gx = q x g \neq xg$'dir. Tensör çarpımının tabanındaki $1 \otimes x$ ve $x \otimes 1$ elemanları, $1 \otimes x + x \otimes g$'nin simetrik olmadığını gösterir. Ayrıca şunlar geçerlidir:
$$ S^2(x) = -S(x g^{-1}) = -S(g^{-1}) S(x) = g x g^{-1} = q x , \qquad S^2(g) = g . $$
$S^2$ dönüşümü çarpımları korur, dolayısıyla $S^{2k}(x^i g^j) = q^{ki} x^i g^j$ olur. Bu, ancak ve ancak $n$, $k$'yi bölüyorsa birim dönüşümdür. $S$'nin üssü tek sayı olan bir kuvveti $x$'i $S(x) = -x g^{-1}$'in bir katına gönderir ve bu $x$ değildir. Demek ki $S$'nin mertebesi $2n$'dir.
:::

::: example ex:hpfm-sweedler (Sweedler cebiri)
Karakteristiği 2'den farklı bir cisimde $n = 2$ ve $q = -1$ olsun. Taban $1, g, x, gx$'tir; $g^2 = 1$, $x^2 = 0$ ve $xg = -gx$'tir. Örneğin $x \cdot gx = -g x^2 = 0$ ve $gx \cdot g = -g^2 x = -x$ olur. Bütün çarpımlar @fig:hpfm-sweedler içindedir. Koçarpımlar şunlardır:
$$ \Delta(x) = 1 \otimes x + x \otimes g , \qquad \Delta(gx) = \Delta(g) \Delta(x) = g \otimes gx + gx \otimes 1 . $$
Antipot $S(x) = -xg = gx$ ve $S(gx) = S(x) S(g) = gx \cdot g = -x$'tir. Demek ki $S$, uzunluğu 4 olan bir döngü olan $x \mapsto gx \mapsto -x \mapsto -gx \mapsto x$'ten geçer.
:::

::: figure fig:hpfm-sweedler {fig=f14-hpfm-sweedler width=0.95}
Sweedler cebiri. Solda: satır birinci çarpan olmak üzere çarpım tablosu. $gx = -xg$ olduğundan tablo simetrik değildir: renkli çarpımlar, iki çarpan yer değiştirirse değişir. Sağda: $x$ ve $gx$ düzleminde mertebesi 4 olan bir dönme olarak antipot.
:::

`examples/F14/hopf` içindeki Go programı böyle bir cebiri tablolarıyla saklar. Bütün aksiyomları taban üzerinde kontrol eder ve $S$'nin mertebesini sayar.

```go file=examples/F14/hopf/hopf.go region=taft
at := func(i, j int) int { return i*n + j%n } // the place of x^i g^j
h.One[at(0, 0)] = 1
for i := range n {
    for j := range n {
        for k := range n - i { // (x^i g^j)(x^k g^l) = q^(jk) x^(i+k) g^(j+l)
            for l := range n {
                h.Mul[at(i, j)][at(k, l)][at(i+k, j+l)] = power(q, j*k, p)
            }
        }
    }
}
g, x := h.basis(at(0, 1)), h.basis(at(1, 0))
h.extend(at, n,
    h.Tensor(g, g), h.sum(h.Tensor(h.One, x), h.Tensor(x, g)), // Δ(g), Δ(x)
    h.basis(at(0, n-1)), h.scale(p-1, h.basis(at(1, n-1)))) // S(g), S(x)
```

::: check chk:hpfm-taft
1. @lem:hpfm-q-binomial ispatındaki $c(2, 1)$ ve $c(3, 1)$'i genel bir $q$ için hesaplayın. Bunlar ne zaman 0'dır?
2. $H_{3, q}$ içinde $\Delta(x^2)$'yi bulun.
3. Karakteristik 2'de neden $H_{2, q}$ Taft cebiri yoktur?
:::
