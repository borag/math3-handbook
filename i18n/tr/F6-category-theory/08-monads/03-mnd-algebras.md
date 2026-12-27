---
title: "Monadın cebirleri"
source: content/F6-category-theory/08-monads/03-mnd-algebras.md
source_hash: "b0f62857"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$T(X)$'in bir elemanı, $X$'in elemanlarıyla yazılmış biçimsel bir ifadedir: bir liste, bir alt küme, eksik olabilen bir değer. Bir cebir bu ifadelerin değerini $X$'te hesaplar. Bu kısım, liste monadının cebirlerinin monoidler olduğunu ve kuvvet kümesi monadının cebirlerinin tam kafesler olduğunu gösterir.

## Tanım

::: definition def:mnd-algebra (Monadın cebiri)
$(T, \eta, \mu)$, $\mathcal{C}$ üzerinde bir monad olsun. $T$'nin bir **cebir**i (algebra for a monad), bir $X$ nesnesi ile yapı dönüşümü denen bir $a \colon T(X) \to X$ morfizmasından oluşan ve şu eşitlikleri sağlayan bir $(X, a)$ çiftidir:
$$ a \circ \eta_X = 1_X , \qquad a \circ \mu_X = a \circ T(a) . $$
Bir $f \colon (X, a) \to (Y, b)$ cebir morfizması, $f \circ a = b \circ T(f)$ olan bir $f \colon X \to Y$ morfizmasıdır.
:::

::: lean def:mnd-algebra
:::

Birinci yasa, tek bir elemanın değerini hesaplamanın o elemanı geri verdiğini söyler. İkincisi, iç içe geçmiş bir ifadenin değerini iki yolla hesaplayabileceğimizi söyler: onu $\mu_X$ ile düzleştirip sonra değerini hesaplayabiliriz ya da önce iç ifadelerin, sonra dıştakinin değerini hesaplayabiliriz. @fig:mnd-algebra içindeki resim iki yasayı $\mathbb{Z}/3\mathbb{Z}$ üzerindeki toplam için izler.

::: figure fig:mnd-algebra {fig=f6-mnd-algebra width=0.95}
Liste monadının bir cebirinin iki yasası, yapı dönüşümü toplam olan $\mathbb{Z}/3\mathbb{Z}$ grubu için izlenmiştir. $a$ yapı dönüşümü, $\mathbb{Z}/3\mathbb{Z}$'nin elemanlarından oluşan bir listeyi elemanlarının toplamına gönderir. Solda: $\eta$'nın $[2]$ listesine gönderdiği $2$ elemanı üzerinde $a \circ \eta = 1$ birim yasası. Sağda: $[[1, 2], [\,], [2, 2]]$ liste listesi üzerinde $a \circ \mu = a \circ T(a)$ birleşme yasası. $T(a)$ boyunca üyelerin toplamları $[0, 0, 1]$ olur, $\mu$ boyunca ise düz $[1, 2, 2, 2]$ listesinin toplamı $\mathbb{Z}/3\mathbb{Z}$ içinde $7 = 1$ olur, yani iki yol da $1$ verir. Program, birim yasasını $3$ eleman üzerinde, birleşme yasasını da uzunluğu en çok $3$ olan en çok $3$ üyeli $65\,641$ liste listesi üzerinde kontrol eder.
:::

Dört örnek verelim. Son ikisi @exr:mnd-maybe-algebras ve @exr:mnd-action-algebras alıştırmalarında ispatlanır.

1. *Serbest cebirler.* Her $X$ nesnesi için $(T(X), \mu_X)$ çifti bir cebirdir. İki yasası, monadın sol birim yasası ve birleşme yasasıdır. $f \colon X \to Y$ için $T(f)$, $\mu$'nün doğallığı gereğince bir $(T(X), \mu_X) \to (T(Y), \mu_Y)$ cebir morfizmasıdır.
2. *Kapalı elemanlar.* Bir kısmi sıralı küme üzerindeki bir $c$ kapanış operatörü için bir cebir, $c(x) \le x$, dolayısıyla $c(x) = x$ olan bir $x$ elemanıdır. Cebirler kapalı elemanlardır. @fig:mnd-closure içinde bunlar $5$ kapalı kümedir.
3. *Noktalı kümeler.* Belki monadının bir cebiri, bir $a \colon X + 1 \to X$ fonksiyonudur. Birim yasası $x \in X$ için $a(x) = x$ olmasını zorunlu kılar, bu yüzden $a$, $a(\ast)$ noktasıyla verilir. Bir cebir morfizması, bu noktaları koruyan bir fonksiyondur.
4. *Etkili kümeler.* $G \times -$ monadının bir cebiri, $a(e, x) = x$ ve $a(gh, x) = a(g, a(h, x))$ olan bir $a \colon G \times X \to X$ fonksiyonudur. Bu, $G$'nin $X$ üzerindeki bir [[group-action|grup etkisidir]]. Bir cebir morfizması, $f(g x) = g f(x)$ olan bir $f$ fonksiyonudur.

## Listeler ve monoidler

::: theorem thm:mnd-list-monoids (Liste cebirleri monoidlerdir)
$(X, a)$, liste monadının bir cebiri olsun. O zaman $X$, $e = a([\,])$ birimi ve $x y = a([x, y])$ çarpımıyla bir monoiddir ve $a([x_1, \dots, x_n]) = x_1 x_2 \cdots x_n$ olur. Her monoid bu yolla tek bir cebirden gelir. Cebir morfizmaları, monoid homomorfizmalarıdır.
:::

::: proof
İspat, $L$ liste listeleri için $a(\mu_X(L)) = a(T(a)(L))$ birleşme yasasını ve $a([x]) = x$ birim yasasını kullanır. $L = [[x, y], [z]]$ alın. O zaman $\mu_X(L) = [x, y, z]$ ve $T(a)(L) = [x y, z]$ olur, dolayısıyla $a([x, y, z]) = (x y) z$ bulunur. $L = [[x], [y, z]]$ için aynı adımlar $a([x, y, z]) = x (y z)$ verir. Demek ki çarpım birleşmelidir. $L = [[\,], [x]]$ için $a([x]) = a([e, x])$, yani $x = e x$ buluruz. Aynı biçimde $L = [[x], [\,]]$, $x = x e$ verir.

$n \ge 1$ için $L = [[x_1, \dots, x_{n-1}], [x_n]]$ alın. Yasa $a([x_1, \dots, x_n]) = a([x_1, \dots, x_{n-1}]) \, x_n$ verir. $n$ üzerinde tümevarımla $a$, her listeyi elemanlarının çarpımına, boş listeyi de $e$'ye gönderir. Demek ki cebir, monoidi tarafından belirlenir. @exr:mnd-list-monoids alıştırması, bir monoidin çarpım fonksiyonunun iki yasayı sağladığını gösterir.

$f \colon (X, a) \to (Y, b)$ bir cebir morfizması olsun. $f \circ a = b \circ T(f)$ eşitliği $[\,]$ ve $[x, y]$ üzerinde $f(e) = e$ ve $f(x y) = f(x) f(y)$ verir. Tersine, bir monoid homomorfizması $n$ elemanın çarpımlarını korur, bu yüzden her $w$ listesi için $f(a(w)) = b(T(f)(w))$ olur.
:::

::: lean thm:mnd-list-monoids
:::

Böylece liste monadının cebirleri kategorisi, kategorilerin bir izomorfizması farkıyla, monoidlerin $\mathsf{Mon}$ kategorisidir. Üç örnek verelim.

1. Toplamaya göre $\mathbb{Z}/3\mathbb{Z}$, @fig:mnd-algebra içindeki yapı dönüşümünü verir.
2. Çarpmaya göre $\{0, 1\}$ kümesi, bir listeyi bütün elemanları $1$ olduğunda $1$'e gönderen fonksiyonu verir. Boş liste $1$'e gider.
3. Bir $S$ kümesi için $(S^\ast, \mu_S)$ serbest cebiri, çarpımı art arda yazma olan serbest monoiddir.

## Alt kümeler ve tam kafesler

Kuvvet kümesi monadı için bir $a \colon \mathcal{P}(X) \to X$ cebirinin birleşme yasası, $X$'in alt kümelerinden oluşan her $\mathcal{A}$ kümesi için şudur:
$$ a\Bigl(\bigcup \mathcal{A}\Bigr) = a(\{a(A) : A \in \mathcal{A}\}) $$
Birim yasası $a(\{x\}) = x$'tir.

::: proposition prop:mnd-power-set-algebras (Kuvvet kümesi cebirleri tam kafeslerdir) {lean="none: the order from the algebra map, the least upper bounds, the converse and the morphisms each need a separate argument with the associative law on families of sets, over 150 lines in all"}
$(X, a)$, kuvvet kümesi monadının bir cebiri olsun. $a(\{x, y\}) = y$ olduğunda $x \le y$ yazalım. O zaman $\le$, $X$ üzerinde bir kısmi sıralamadır ve $a(A)$, $A$'nın en küçük üst sınırıdır, dolayısıyla $X$ bir tam kafestir. Tersine, $a(A) = \sup A$ ile her tam kafes bir cebirdir. Cebir morfizmaları, bütün en küçük üst sınırları koruyan fonksiyonlardır.
:::

::: proof
Birinci kısmı ispatlayalım. Bağıntı yansıyandır, çünkü $a(\{x, x\}) = a(\{x\}) = x$. Ters simetriktir, çünkü $x \le y$ ve $y \le x$, $y = a(\{x, y\}) = x$ verir. Geçişkenlik için $x \le y$ ve $y \le z$ olsun. Birleşme yasasını, ikisinin de birleşimi $\{x, y, z\}$ olan $\{\{x, y\}, \{z\}\}$ ve $\{\{x\}, \{y, z\}\}$ kümelerine uygulayın:
$$ a(\{a(\{x, y\}), z\}) = a(\{x, y, z\}) = a(\{x, a(\{y, z\})\}) . $$
Sol taraf $a(\{y, z\}) = z$, sağ taraf $a(\{x, z\})$'dir. Demek ki $x \le z$ olur.

$A \subseteq X$ olsun. $x \in A$ için $\{\{x\}, A\}$ kümesinin birleşimi $A$'dır, bu yüzden $a(A) = a(\{x, a(A)\})$ ve $x \le a(A)$ olur. $u$, $A$'nın bir üst sınırı olsun. $\{\{x, u\} : x \in A\} \cup \{\{u\}\}$ kümesi ile $\{A, \{u\}\}$ kümesinin ikisinin de birleşimi $A \cup \{u\}$'dur. $a(\{x, u\}) = u$ olduğundan birincisi $a(A \cup \{u\}) = a(\{u\}) = u$ verir. İkincisi $a(A \cup \{u\}) = a(\{a(A), u\})$ verir. Demek ki $a(\{a(A), u\}) = u$ olur ve bu $a(A) \le u$ demektir. Böylece $a(A)$, $A$'nın en küçük üst sınırıdır. Her alt kümesinin bir en küçük üst sınırı olan bir kısmi sıralı küme bir tam kafestir (@prop:lim-complete-lattice). Ters yön ve morfizmalar @exr:mnd-power-set-algebras alıştırmasındadır.
:::

@fig:mnd-power-set, $\{a, b\}$ üzerindeki serbest cebiri gösterir: en küçük üst sınırı birleşim olan $(\mathcal{P}(X), \subseteq)$ kafesi. Üç örnek verelim.

1. $a(A) = \max A$ ve $a(\varnothing) = 0$ ile $\{0 < 1 < 2\}$ zinciri bir cebirdir.
2. $\mathbb{R}$'nin içerme ile sıralanmış kapalı alt kümeleri bir $X$ tam kafesi oluşturur. En küçük üst sınır, birleşimin kapanışıdır, dolayısıyla kapalı kümelerden oluşan bir $\mathcal{A}$ kümesi için $a(\mathcal{A}) = \overline{\bigcup \mathcal{A}}$ olur.
3. $a(A) = \sup A$ ve $a(\varnothing) = -\infty$ ile genişletilmiş $[-\infty, \infty]$ doğrusu bir cebirdir.

## Sonlu bir küme üzerindeki cebirleri saymak

`monad` paketi, sonlu kümeler üzerindeki bir monad için $\{0, \dots, n - 1\}$ üzerindeki cebirleri listeler. Birim yasası $a$'yı $\eta_X$'in görüntüsü üzerinde belirler, bu yüzden yalnızca $a$'nın öbür değerleri serbesttir.

::: algorithm alg:mnd-algebras (Bir monadın sonlu bir küme üzerindeki cebirleri)
1. $t = |T(X)|$ olsun ve her $x \in X$ için $a(\eta_X(x)) = x$ alın
2. $a \colon T(X) \to X$ fonksiyonunun öbür değerlerinin her seçimi için:
3. | $T(a) \colon T(T(X)) \to T(X)$ tablosunu hesaplayın
4. | her $s \in T(T(X))$ için $a(\mu_X(s)) = a(T(a)(s))$ ise $a$'yı kaydedin
5. kaydedilen fonksiyonları döndürün
:::

::: lean alg:mnd-algebras
:::

Adım 2'de en çok $n^{t - n}$ seçim vardır ve her biri $O(|T(T(X))|)$ adım alır. $3$ nokta üzerindeki belki monadı için bu, taban noktasının $3$ seçimini bulur. $2$ nokta üzerindeki kuvvet kümesi monadı için, kümenin zincir olarak $2$ sıralamasını bulur. $3$ nokta üzerindeki $\mathbb{Z}/2 \times -$ için, $\mathbb{Z}/2$'nin $3$ elemanlı bir küme üzerindeki $4$ etkisini bulur. Liste monadı sonsuzdur, bu yüzden `ListAlgebras` fonksiyonu uzunluğu en çok $3$ olan listeleri kullanır ve $2$ nokta üzerinde $4$ monoidi bulur. Adım 4'ün testi şudur.

```go file=examples/F6/monad/monad.go region=algebras
Ta := T.Map(a, n) // T(a): T(T(X)) → T(X)
for s := range mu {
    if a[mu[s]] != a[Ta[s]] { // a ∘ μ = a ∘ T(a)
        return
    }
}
out = append(out, append([]int{}, a...))
```

::: check chk:mnd-algebras
1. $\{0, 1, 2\}$ üzerindeki hangi monoid yapısı, $a(w) = \max w$ ve $a([\,]) = 0$ olan liste cebirini verir?
2. Kuvvet kümesi monadı için, $a(\varnothing) = 0$ ile $(\mathbb{N}, \max)$ bir cebir midir? Neden?
3. Bir kapanış operatörünün kapalı elemanlarının, kısmi sıralı kümede var olan en büyük alt sınırlar altında kapalı olduğunu gösterin.
:::
