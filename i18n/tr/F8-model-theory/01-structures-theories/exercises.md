---
title: Alıştırmalar
source: content/F8-model-theory/01-structures-theories/exercises.md
source_hash: "dfa9cccf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:mstr-named-successor {level=1}
$(\mathbb{Z}, <)$'yi $S(x) = x + 1$ fonksiyonuyla zenginleştirin. $(\mathbb{Z}, <, S)$'nin tanımlanabilir kümelerinin, parametreli ve parametresiz, $(\mathbb{Z}, <)$'ninkilerle aynı olduğunu gösterin.
:::

::: exercise exr:mstr-even-group {level=1}
$(2\mathbb{Z}, +)$'nın, $(\mathbb{Z}, +)$'nın ona elemanter denk olan bir alt yapısı olduğunu ve bir elemanter alt yapısı olmadığını gösterin.
:::

::: exercise exr:mstr-additive-reduct {level=1}
$V \neq 0$, $K$ üzerinde bir vektör uzayı olsun. $(V, +)$ indirgemesi skalerlerle çarpmayı unutur.

1. $K = \mathbb{Q}$ olsun. Her $\lambda \in \mathbb{Q}$ için $v \mapsto \lambda v$ dönüşümünün $(V, +)$ içinde parametresiz tanımlanabilir olduğunu gösterin.
2. $K = V = \mathbb{C}$ olsun. $v \mapsto iv$ dönüşümünün $(\mathbb{C}, +)$ içinde parametresiz tanımlanabilir olmadığını gösterin.
:::

::: exercise exr:mstr-closure-of-one {level=1}
$S(n) = n + 1$ olmak üzere $(\mathbb{N}, S)$ içinde ve $(\mathbb{Q}, <)$ içinde $\operatorname{dcl}(\{1\})$ ve $\operatorname{acl}(\{1\})$'i hesaplayın.
:::

::: exercise exr:mstr-uncountable-language {level=2}
Bir $\mathcal{L}$ dili ve sonsuz modelleri olan, sayılabilir modeli olmayan bir $\mathcal{L}$-cümleleri kümesi bulun. Bu neden @cor:mstr-each-size ile çelişmez?
:::

::: exercise exr:mstr-union-groups {level=2}
1. $\cdot$ sembolünün bulunduğu dilde, gruplardan oluşan bir zincirin birleşiminin bir grup olduğunu gösterin.
2. Birleşimi sonsuz olan bir sonlu gruplar zinciri bulun. Böyle bir zincir hiç elemanter olabilir mi?
:::

::: exercise exr:mstr-sum-of-orders {level=2}
$N$, $\mathbb{Q}$'nun bir kopyasından ve bunun bütün noktalarının üstünde $\mathbb{R}$'nin bir kopyasından oluşan sıralama olsun. İki kopyanın da $N$'nin elemanter alt yapıları olduğunu gösterin. Demek ki $(\mathbb{Q}, <)$ ve $(\mathbb{R}, <)$'nin ikisinden de büyük olan ortak bir elemanter genişlemesi vardır.
:::

::: exercise exr:mstr-same-size {level=2}
$\mathfrak{M}$ sayılabilir bir dilde sonsuz bir yapı olsun. $\mathfrak{M}$'nin, $\lvert N \rvert = \lvert M \rvert$ olan bir $\mathfrak{N} \neq \mathfrak{M}$ elemanter genişlemesi olduğunu gösterin. Sonlu bir yapının kendisinden başka elemanter genişlemesi olmadığını da gösterin.
:::

::: exercise exr:mstr-one-bijection {level=2}
$T$, tekli bir $f$ fonksiyonu hakkında, onun birebir örten olduğunu ve her $x$ ile $f$ harflerinin her $n \geq 1$ sayısı için $f(f(\cdots f(x) \cdots)) \neq x$ olduğunu söylesin. Her sonsuz $\kappa$ için $I(T, \kappa)$'yı bulun. $T$ tam mıdır?
:::

::: exercise exr:mstr-two-classes {level=2}
$T$, $E$'nin tam olarak iki sınıfı olan bir denklik bağıntısı olduğunu ve iki sınıfın da sonsuz olduğunu söylesin. Her $\alpha$ ordinali için $I(T, \aleph_\alpha)$'yı bulun ve $T$'nin tam olduğunu gösterin.
:::

::: exercise exr:mstr-finite-dcl {level=2}
$\mathfrak{M}$ sonlu bir yapı, $A \subseteq M$ ve $b \in M$ olsun. Ancak ve ancak $\mathfrak{M}$'nin, $A$'nın her elemanını sabit bırakan her otomorfizması $b$'yi sabit bırakıyorsa $b \in \operatorname{dcl}(A)$ olduğunu gösterin. Bir yön için @thm:mstr-extend-map teoremini kullanın.
:::

::: exercise exr:mstr-order-acl {level=2}
1. $M$ üzerinde bir doğrusal sıralama $\mathfrak{M}$ içinde parametresiz tanımlanabilir olsun. Her $A \subseteq M$ için $\operatorname{acl}(A) = \operatorname{dcl}(A)$ olduğunu gösterin.
2. $\mathbb{C}$ üzerinde hiçbir doğrusal sıralamanın $(\mathbb{C}, +, \cdot)$ cisminde parametresiz tanımlanabilir olmadığı sonucunu çıkarın.
:::

::: exercise exr:mstr-finite-models {level=3}
1. Sembolsüz dilde, sonsuz bir modeli olan, her sonsuz $\kappa$ için $\kappa$-kategorik olan ve tam olmayan bir $T$ cümle kümesi bulun.
2. $T$, bir $\kappa \geq \lvert \mathcal{L} \rvert$ için $\kappa$-kategorik olsun. Her $\sigma$ cümlesi için, $\sigma$'nın doğruluk değeri $T$'nin en az $n$ elemanlı bütün modellerinde aynı olacak biçimde bir $n$ bulunduğunu gösterin.
:::

::: exercise exr:mstr-automorphisms-eq {level=3}
$\mathfrak{M}$'nin her otomorfizmasının tam olarak bir yolla $\mathfrak{M}^{\mathrm{eq}}$'nun bir otomorfizmasına genişlediğini gösterin. $\mathfrak{M}$ ve $\mathfrak{M}^{\mathrm{eq}}$'nun otomorfizma gruplarının izomorf olduğu sonucunu çıkarın.
:::

::: exercise exr:mstr-dense-codes {level=3}
1. $\mathfrak{M}$, $\operatorname{DLO}$'nun bir modeli olsun ve $E$, elemanlarının kümesi aynı olan iki sıralı $n$-liyi ilişkilendirsin. $E$'nin her sınıfının bir kodu olduğunu gösterin.
2. $X \subseteq \mathbb{Q}$, $x$ bir değişken olmak üzere sıralamanın bir $\varphi(x, w)$ formülü için $\varphi(\mathbb{Q}, b)$ kümesi olsun. $E$, $\varphi(\mathbb{Q}, w) = \varphi(\mathbb{Q}, w')$ ise $w$ ile $w'$'yü ilişkilendirsin. $b / E$'nin bir kodu olduğunu gösterin. @prop:dfn-dlo-definable önermesini ve $X$'in sınır noktalarını kullanın.
:::

::: exercise exr:mstr-sums-of-z {level=4 source=ehrenfeucht1961}
Boş olmayan bir $L$ doğrusal sıralaması için $L \times \mathbb{Z}$ sözlük sıralamasıyla alınsın: $L$'nin her noktasının yerine $\mathbb{Z}$'nin bir kopyası konur. $L$, $L'$'nün bir alt sıralaması olsun. $L \times \mathbb{Z} \preccurlyeq L' \times \mathbb{Z}$ olduğunu oyunlarla gösteririz. İki noktanın uzaklığı, aynı kopyadaysalar tam sayılarının farkı, değilseler $\infty$ olsun. $L \times \mathbb{Z}$ içinde $a$ ve $L' \times \mathbb{Z}$ içinde $b$, aynı uzunlukta artan sıralılar olsun. Bütün $i < j$ için $a_i, a_j$ ile $b_i, b_j$'nin uzaklıkları eşitse ya da ikisi de en az $2^n$ ise bunlara *$n$-yakın* deyin.

1. $a_i, a_{i+1}$ komşularının uzaklıklarını test etmenin yettiğini gösterin.
2. $a$ ve $b$ $(n + 1)$-yakın olsun. $c$ bir yanda bir nokta olsun. Öbür yanda, daha uzun iki sıralı $n$-yakın olacak biçimde bir $c'$ noktası bulunduğunu gösterin. Burada ikisi de artan sıraya konur; $c$ ve $c'$ aynı yerdedir.
3. @thm:dfn-ef teoreminin 1. maddesiyle $L \times \mathbb{Z} \preccurlyeq L' \times \mathbb{Z}$ sonucunu çıkarın.
4. $\mathbb{Z} + \mathbb{Z}$, $\mathbb{Z}$'nin bir kopyası ve onun üstünde ikinci bir kopyası olsun. Teorisinin $(\mathbb{Z}, <)$'ninkiyle aynı olduğunu ve iki kopyanın her birinin bir elemanter alt yapı olduğunu gösterin.
:::

::: exercise exr:mstr-many-orders {level=3}
Sayılabilir bir dilde, $\aleph_0$ büyüklüğünde tam olarak bir modeli ve $\aleph_1$ büyüklüğünde tam olarak $2^{\aleph_1}$ modeli olan bir teori bulun. Sayılabilir bir dildeki hiçbir teorinin $\aleph_1$ büyüklüğünde $2^{\aleph_1}$'den çok modeli olmadığını da gösterin.

*İpucu.* $W = \omega_1 \times \mathbb{Q}$ sözlük sıralamasıyla alınsın ve $W^*$ ters çevrilmiş sıralama olsun. $S \subseteq \omega_1$ ve $\alpha < \omega_1$ için $D_\alpha$; $W$, sonra bir $p_\alpha$ noktası, sonra da $\alpha \in S$ ise $W^*$, $\alpha \notin S$ ise $\mathbb{Q}$ olsun. Bütün $D_\alpha$'ları art arda koyun. Bu sıralamada $p_\alpha$ noktalarını nasıl bulabilirsiniz?
:::

::: exercise exr:mstr-lean-chain {level=2 lean=true}
$(\mathfrak{N}_i)_{i \in I}$, $\mathfrak{M}$'nin elemanter alt yapılarından oluşan, herhangi iki üyesi her zaman bir üçüncü üyenin içinde yer alan, boş olmayan bir aile olsun. Birleşimin bir elemanter alt yapı olduğunu Lean'de ispatlayın. Şu ifadeden başlayın.

```lean
theorem union_isElementary {L : Language} {M : Type*} [L.Structure M]
    {ι : Type*} [Nonempty ι] (S : ι → L.ElementarySubstructure M)
    (hS : Directed (· ≤ ·) fun i => (S i).toSubstructure) :
    (⨆ i, (S i).toSubstructure).IsElementary
```

*İpucu.* Önce kâğıt üzerinde, $\mathfrak{N}_i$ bütün parametreleri içerecek biçimde bir $i$ bulun. Mathlib'de Tarski-Vaught testi `Substructure.isElementary_of_exists`'tir; `Substructure.mem_iSup_of_directed` lemması birleşimin bir elemanının bir üyenin içinde olduğunu söyler, `Directed.finite_le` de sonlu sayıda üyenin üstünde bir üye bulur.
:::

## Konuşalım

- İki yapı aynı cümleleri sağlıyor. Neyin yine de farklı olabileceğini bir arkadaşınıza bir örnekle açıklayın.
- Bir elemana verilen ad ne zaman yapıyı değiştirir, ne zaman yalnızca ondan söz etme biçimimizi değiştirir?
- *Öğretin.* Bir birleşimin neden elemanter adımlara ihtiyaç duyduğunu, yarıya bölünen adımların resmiyle gösterin.
- Proje: Bildiğiniz beş yapı seçin ve her birinde boş kümenin tanımlanabilir kapanışını bulun.
