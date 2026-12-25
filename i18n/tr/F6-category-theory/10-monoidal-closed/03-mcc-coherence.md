---
title: "Tutarlılık ve monoidal funktörler"
source: content/F6-category-theory/10-monoidal-closed/03-mcc-coherence.md
source_hash: "d0b1b8ae"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım Mac Lane'in tutarlılık teoremini ifade eder: monoidal bir kategoride, birleştiricilerden ve birimleyicilerden kurulan bütün diyagramlar değişmelidir. Sonra monoidal bir yapıyı koruyan funktörleri tanımlar.

## Tutarlılık teoremi

Dört nesnenin beş parantezlemesi vardır; bunlar beşgenin beş köşesidir. $n + 1$ nesnenin parantezlemelerinin sayısı $\frac{1}{n + 1} \binom{2n}{n}$ Catalan sayısıdır. İki parantezleme arasında, birleştiricilerin ve birimleyicilerin birçok bileşkesi vardır. Tutarlılık teoremi, beşgenin ve üçgenin bunların hepsini uyuşturduğunu söyler.

Bunu ifade etmek için $x_1, x_2, \dots$ değişkenlerini sabitleyelim. Bir kelime, değişkenlerden ve bir $I$ sabitinden $\otimes$ ile kurulan bir ifadedir; örneğin $(x_1 \otimes I) \otimes (x_2 \otimes x_3)$. İki kelime arasındaki bir biçimsel morfizma, birim morfizmalardan ve $\alpha$, $\lambda$, $\rho$ ile bunların terslerinin bileşenlerinden $\otimes$ ile kurulan morfizmaların bir bileşkesidir. Monoidal bir $\mathcal{C}$ kategorisinde, değişkenler için bir nesne seçimi her kelimeyi bir nesneye ve her biçimsel morfizmayı $\mathcal{C}$'nin bir morfizmasına çevirir.

::: theorem thm:mcc-coherence (Tutarlılık teoremi)
$\mathcal{C}$ monoidal bir kategori olsun. İki $W$ ve $W'$ kelimesi ve değişkenler için $\mathcal{C}$'nin nesnelerinden yapılan her seçim için, $W$'den $W'$'ye herhangi iki biçimsel morfizma $\mathcal{C}$'nin aynı morfizmasını verir. Ayrıca $\mathcal{C}$, güçlü bir monoidal funktörle (@def:mcc-monoidal-functor) katı bir monoidal kategoriye denktir.
:::

::: lean thm:mcc-coherence
:::

Bu teoreme **tutarlılık teoremi** (coherence theorem) denir. Mac Lane onu 1963'te, bir simetri için olan bir biçimiyle birlikte ispatladı [@maclane1963natural] ve Kelly daha sonra Mac Lane'in aksiyomlarından bazılarının ötekilerden çıktığını gösterdi. $I$ içermeyen kelimeler için fikri verelim. $x_1 \otimes (x_2 \otimes (x_3 \otimes \cdots))$ biçiminde olan bir kelimeye sağdan parantezli diyelim. Tersini değil de bir $\alpha$ birleştiricisini uygulayan bir adım, parantezleri sağa taşır ve sonlu sayıda böyle adım her kelimeyi sağdan parantezli kelimeye götürür. İki farklı ilk adım kelimenin ayrı parçaları üzerinde etki edebilir; o zaman, $\otimes$ bir funktör ve $\alpha$ doğal olduğundan, yer değiştirirler. Aksi durumda dört çarpan üzerinde örtüşürler ve beşgen aradaki boşluğu kapatır. En uzun yolun uzunluğu üzerinde tümevarımla, $W$'den sağdan parantezli kelimeye böyle adımlardan oluşan herhangi iki yol uyuşur. O zaman bir $W \to W'$ biçimsel morfizması, $W$'den sağdan parantezli kelimeye giden yolun ardından $W'$'den gelen yolun tersine eşittir. Birimler için üçgen, bir de beşgen ile üçgenden çıkan iki eşitlik gerekir: $\lambda_{A \otimes B} \circ \alpha_{I, A, B} = \lambda_A \otimes 1_B$ ve $\lambda_I = \rho_I$. @exr:mcc-coherence alıştırması birinci parçanın ayrıntılarını ister.

Teorem, $A \otimes B \otimes C$'yi parantezsiz ve $I \otimes A$ yerine $A$ yazmamızı sağlar. Teorem yalnızca biçimsel morfizmalardan söz eder: iki farklı kelime aynı nesneyi verdiğinde, bir birleştiriciyi bir birim morfizmayla karıştıran bir diyagramın değişmeli olması gerekmez.

## Kümelerde beşgen ve üçgen

$(\mathsf{Set}, \times, 1)$'de beşgenin beş köşesi, iç içe ikililerden oluşan kümelerdir. $((A \times B) \times C) \times D$'nin bir $(((a, b), c), d)$ elemanını @eq:mcc-pentagon eşitliğinin iki yanı boyunca izleyin. Kısa yol önce $\alpha_{A \times B, C, D}$'yi, sonra $\alpha_{A, B, C \times D}$'yi uygular:
$$ (((a, b), c), d) \mapsto ((a, b), (c, d)) \mapsto (a, (b, (c, d))) . $$
Uzun yol önce $\alpha_{A, B, C} \times 1_D$'yi, sonra $\alpha_{A, B \times C, D}$'yi, sonra $1_A \times \alpha_{B, C, D}$'yi uygular:
$$ (((a, b), c), d) \mapsto ((a, (b, c)), d) \mapsto (a, ((b, c), d)) \mapsto (a, (b, (c, d))) . $$
İki yol da aynı elemanı verir, dolayısıyla beşgen değişmelidir. @fig:mcc-triangle içindeki resim üçgeni aynı biçimde izler.

::: figure fig:mcc-triangle {fig=f6-mcc-triangle width=0.9}
Monoidal bir kategorinin üçgeni ve $(\mathsf{Set}, \times, 1)$'deki üçgen. Solda: $\alpha_{A, I, B}$ birleştiricisi ve ardından $1_A \otimes \lambda_B$, $(A \otimes I) \otimes B \to A \otimes B$ morfizmaları olarak $\rho_A \otimes 1_B$'ye eşittir. Sağda: $\mathsf{Set}$'te, çarpım ve $1 = \{\ast\}$ noktası ile, iki yol da $((a, \ast), b)$'yi $(a, b)$'ye gönderir. Program üçgeni $A = \{0, 1\}$ ve $B = \{0, 1, 2\}$ için altı elemanın hepsinde kontrol eder. Ayrıca $((a, b), c) \mapsto (a, (b, c))$ birleştiricisi için beşgeni, eleman sayıları $2$, $1$, $3$ ve $2$ olan dört kümenin $12$ elemanının hepsinde kontrol eder.
:::

Vektör uzayları için paket, beşgeni matrislerle kontrol eder.

::: algorithm alg:mcc-pentagon (Dört uzay için beşgen)
1. $U$, $V$, $W$ ve $X$, boyutlarıyla verilen, tabanları seçilmiş uzaylar olsun
2. $P = \alpha_{U, V, W \otimes X} \, \alpha_{U \otimes V, W, X}$ olsun
3. $\otimes$, @alg:mcc-kronecker ile hesaplanmak üzere $Q = (1_U \otimes \alpha_{V, W, X}) \, \alpha_{U, V \otimes W, X} \, (\alpha_{U, V, W} \otimes 1_X)$ olsun
4. $P = Q$ olup olmadığını döndürün
:::

::: lean alg:mcc-pentagon
:::

$N$ dört boyutun çarpımı olmak üzere, üç matris çarpımı $O(N^3)$ işlem tutar. @sec:mcc-monoidal gereğince cevap bütün boyutlar için “evet”tir ve `Pentagon` fonksiyonu bunu @fig:mcc-pentagon için ve @sec:mcc-braided kısmındaki dereceli uzaylar için doğrular.

```go file=examples/F6/monoidal/monoidal.go region=pentagon
uv, vw, wx := Tensor(u, v), Tensor(v, w), Tensor(w, x)
top := Mul(Assoc(u, v, wx), Assoc(uv, w, x))
bottom := Mul(Kron(Identity(u.Dim()), Assoc(v, w, x)),
    Mul(Assoc(u, vw, x), Kron(Assoc(u, v, w), Identity(x.Dim()))))
```

## Monoidal funktörler

Monoidal kategoriler arasındaki bir funktör çarpımı bir morfizma farkıyla, bir izomorfizma farkıyla ya da tam olarak koruyabilir.

::: definition def:mcc-monoidal-functor (Monoidal funktör)
$\mathcal{C}$ ve $\mathcal{D}$ monoidal kategoriler olsun. Bir $(F, \varphi, \varphi_0) \colon \mathcal{C} \to \mathcal{D}$ **gevşek monoidal funktör**ü (lax monoidal functor), bir $F \colon \mathcal{C} \to \mathcal{D}$ funktöründen, bir $\varphi_0 \colon I \to F(I)$ morfizmasından ve bir $\varphi_{A, B} \colon F(A) \otimes F(B) \to F(A \otimes B)$ doğal dönüşümünden oluşur; öyle ki bütün $A$, $B$ ve $C$ nesneleri için şunlar geçerlidir:
$$ F(\alpha_{A, B, C}) \circ \varphi_{A \otimes B, C} \circ (\varphi_{A, B} \otimes 1_{F(C)}) = \varphi_{A, B \otimes C} \circ (1_{F(A)} \otimes \varphi_{B, C}) \circ \alpha_{F(A), F(B), F(C)} , $$
$$ F(\lambda_A) \circ \varphi_{I, A} \circ (\varphi_0 \otimes 1_{F(A)}) = \lambda_{F(A)} , \qquad F(\rho_A) \circ \varphi_{A, I} \circ (1_{F(A)} \otimes \varphi_0) = \rho_{F(A)} $$
$\varphi_0$ ve her $\varphi_{A, B}$ bir izomorfizma olduğunda buna **güçlü monoidal funktör** (strong monoidal functor), bunlar birim morfizmalar olduğunda katı denir. Mathlib ve birçok metin güçlü bir monoidal funktöre **monoidal funktör** (monoidal functor) der ve biz de onlara uyarız.
:::

::: lean def:mcc-monoidal-functor
:::

Üç örnek aşağıdadır.

1. *Unutkan funktör.* $U \colon \mathsf{Vect}_K \to \mathsf{Set}$ doğrusal yapıyı unutsun. $\varphi(v, w) = v \otimes w$ ve $\varphi_0(\ast) = 1$ ile bu, $(\mathsf{Vect}_K, \otimes, K)$'den $(\mathsf{Set}, \times, 1)$'e gevşek monoidaldir: birinci eşitliğin iki tarafı da $((u, v), w)$'yi $u \otimes (v \otimes w)$'ye gönderir. Güçlü değildir: $K^2 \otimes K^2$'nin $e_1 \otimes e_1 + e_2 \otimes e_2$ tensörü saf bir tensör değildir, dolayısıyla $\varphi$'nin bir değeri değildir.
2. *Serbest vektör uzayları.* Serbest vektör uzayı funktörü, aşağıdaki @prop:mcc-free-strong gereğince güçlü monoidaldir.
3. *Bir kümeyle çarpımlar.* $(\mathsf{Set}, \times, 1)$'den $([\mathsf{Set}, \mathsf{Set}], \circ, 1_{\mathsf{Set}})$ endofunktörlerine giden $M \mapsto M \times -$ funktörü güçlü monoidaldir. $\varphi_{L, M}$ dönüşümü bir $X$ kümesinde $(l, (m, x)) \mapsto ((l, m), x)$, $\varphi_0$ ise $X$'te $x \mapsto (\ast, x)$ fonksiyonudur. Birinci eşitliğin iki tarafı da $(l, (m, (n, x)))$'i $((l, (m, n)), x)$'e gönderir.

::: proposition prop:mcc-free-strong (Serbest vektör uzayları güçlü monoidaldir)
Bir $X$ kümesi için $K^{(X)}$, tabanı $x \in X$ için $e_x$ olan serbest vektör uzayı olsun (@ex:fnt-free). Şu doğrusal dönüşümler
$$ \varphi_{X, Y} \colon K^{(X)} \otimes K^{(Y)} \to K^{(X \times Y)} , \quad e_x \otimes e_y \mapsto e_{(x, y)} , \qquad \varphi_0 \colon K \to K^{(1)} , \quad c \mapsto c e_\ast , $$
$X \mapsto K^{(X)}$ funktörünü $(\mathsf{Set}, \times, 1)$'den $(\mathsf{Vect}_K, \otimes, K)$'ye giden güçlü bir monoidal funktör yapar.
:::

::: proof
$(u, v) \mapsto \sum_{x, y} u_x v_y e_{(x, y)}$ dönüşümü çift doğrusaldır, dolayısıyla @thm:tp-universal gereğince $\varphi(e_x \otimes e_y) = e_{(x, y)}$ olan bir $\varphi_{X, Y}$ doğrusal dönüşümü verir. $\psi(e_{(x, y)}) = e_x \otimes e_y$ olan $\psi$ doğrusal dönüşümü bir taban üzerinde tanımlanmıştır. O zaman $\varphi \psi$ her $e_{(x, y)}$'yi, $\psi \varphi$ de her $e_x \otimes e_y$'yi sabit bırakır ve $u \otimes v = \sum_{x, y} u_x v_y \, e_x \otimes e_y$ olduğundan bu tensörler $K^{(X)} \otimes K^{(Y)}$'yi gerer. Demek ki $\varphi$ bir izomorfizmadır, $\varphi_0$ da öyledir.

$f \colon X \to X'$ ve $g \colon Y \to Y'$ fonksiyonları için hem $\varphi \circ (K^{(f)} \otimes K^{(g)})$ hem $K^{(f \times g)} \circ \varphi$, $e_x \otimes e_y$'yi $e_{(f(x), g(y))}$'ye gönderir, dolayısıyla $\varphi$ doğaldır. @def:mcc-monoidal-functor tanımının birinci eşitliğinde iki taraf da $(e_x \otimes e_y) \otimes e_z$'yi $e_{(x, (y, z))}$'ye gönderir. İkincisinde iki taraf da $c \otimes e_x$'i $c e_x$'e gönderir ve üçüncüsü de aynıdır. Bu vektörler kaynakları gerer, dolayısıyla eşitlikler geçerlidir.
:::

::: lean prop:mcc-free-strong
:::

Sonlu kümeler için önerme $|X \times Y| = |X| \cdot |Y|$'yi bir boyut eşitliği olarak verir.

::: check chk:mcc-coherence
1. Beş nesnenin kaç parantezlemesi vardır? $W \otimes X \otimes Y \otimes Z$'nin beşgeninin, uzun yolun geçtiği dört köşesini yazın.
2. $(\mathsf{Vect}_K, \otimes, K)$'deki üçgeni, $c \in K$ olmak üzere $(a \otimes c) \otimes b$ vektörü üzerinde kontrol edin.
3. İki gevşek monoidal funktörün bileşkesinin, $\varphi$'si iki $\varphi$ dönüşümünün bileşkesi olmak üzere, gevşek monoidal olduğunu gösterin.
:::
