---
title: Katılaştırma
source: content/F14-monoidal-categories/02-coherence/04-mlch-strictification.md
source_hash: "a2789650"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Elimizde katı bir $\mathcal{E}(\mathcal{C})$ kategorisi ve onun içine giden bir funktör için bir aday var: $A \mapsto A \otimes -$. Bir $M$ monoidi için $a \mapsto L_a$ dönüşümü bir izomorfizmaydı. Burada ne elde ederiz?

## Teorem

::: theorem thm:mlch-strictification (Katılaştırma)
$\mathcal{C}$ bir monoidal kategori olsun. Bir $A$ nesnesi ve bir $f \colon A \to B$ morfizması için şöyle tanımlayalım:
$$ \Lambda(A) = (A \otimes - , \, \alpha_{A, -, -}) , \qquad \Lambda(f)_X = f \otimes 1_X . $$
$\varphi_{A, B} \colon \Lambda(A) \otimes \Lambda(B) \to \Lambda(A \otimes B)$ ve $\varphi_0 \colon 1 \to \Lambda(I)$ dönüşümleri $X$'te şöyle verilsin:
$$ (\varphi_{A, B})_X = \alpha_{A, B, X}^{-1} , \qquad (\varphi_0)_X = \lambda_X^{-1} , $$ {#eq:mlch-lambda-structure}
Bu dönüşümlerle $\Lambda \colon \mathcal{C} \to \mathcal{E}(\mathcal{C})$ bir monoidal denkliktir. Özel olarak, her monoidal kategori katı bir monoidal kategoriye monoidal denktir.
:::

İspatın planı dört adımdan oluşur:

1. $\Lambda(A)$, beşgen ve Kelly teoremi gereğince bir modül endofunktörüdür.
2. $\varphi$ ve $\varphi_0$, $\mathcal{E}(\mathcal{C})$'nin morfizmalarıdır ve bir monoidal funktörün kurallarını sağlar.
3. $\Lambda$ tam ve sadıktır, çünkü $\mathcal{E}(\mathcal{C})$'nin bir morfizması $I$'daki değeriyle belirlenir.
4. Her $(F, \gamma)$, $\Lambda(F(I))$'ya izomorftur.

@fig:mlch-strictify, Adım 3 ve 4'ün fikrini gösterir: $I$'daki değer $\mathcal{C}$'ye geri götürür.

::: figure fig:mlch-strictify {fig=f14-mlch-strictify width=0.95}
Funktörlerin bir karesi olarak ispat ve aynı karenin bir $A$ nesnesi için hâli. Üstteki $\Lambda$ funktörü $A$'yı, soldan $A$ ile çarpmaya gönderir. Soldaki ok birimdir, sağdaki ok ise $I$'daki değeri alır. Kare, $\rho_A \colon A \otimes I \to A$ izomorfizması farkıyla değişmelidir.
:::

::: proof
*Adım 1.* $F = A \otimes -$ ve $\gamma_{X, Y} = \alpha_{A, X, Y}$ için @eq:mlch-module-pentagon kuralı şudur:
$$ (1_A \otimes \alpha_{X, Y, Z}) \circ \alpha_{A, X \otimes Y, Z} \circ (\alpha_{A, X, Y} \otimes 1_Z) = \alpha_{A, X, Y \otimes Z} \circ \alpha_{A \otimes X, Y, Z} , $$
yani $A$, $X$, $Y$, $Z$ için beşgen. @eq:mlch-module-unit kuralı $(1_A \otimes \rho_X) \circ \alpha_{A, X, I} = \rho_{A \otimes X}$ eşitliğidir, yani @thm:mnct-kelly içindeki ikinci denklemdir. $f \colon A \to B$ için @eq:mlch-module-morphism kuralı $(f \otimes 1_{X \otimes Y}) \circ \alpha_{A, X, Y} = \alpha_{B, X, Y} \circ ((f \otimes 1_X) \otimes 1_Y)$ eşitliğidir, yani $\alpha$'nın doğallığıdır. Demek ki $\Lambda$, $\mathcal{E}(\mathcal{C})$'ye giden bir funktördür.

*Adım 2.* $\psi_{A, B} = \varphi_{A, B}^{-1}$ ve $\psi_0 = \varphi_0^{-1}$ ters dönüşümleriyle çalışırız. Böylece şunlar geçerlidir:
$$ (\psi_{A, B})_X = \alpha_{A, B, X} \colon (A \otimes B) \otimes X \to A \otimes (B \otimes X) , \qquad (\psi_0)_X = \lambda_X \colon I \otimes X \to X . $$
Bunlar $X$'e göre doğaldır ve $\psi_{A, B}$, $A$ ile $B$'ye göre doğaldır. Bunlar $\mathcal{E}(\mathcal{C})$'nin morfizmaları mıdır? @eq:mlch-module-product gereğince $\Lambda(A) \otimes \Lambda(B)$ nesnesinin yapı dönüşümü $(1_A \otimes \alpha_{B, X, Y}) \circ \alpha_{A, B \otimes X, Y}$'dir. Buna göre $\psi_{A, B}$ için @eq:mlch-module-morphism kuralı şudur:
$$ \alpha_{A, B, X \otimes Y} \circ \alpha_{A \otimes B, X, Y} = (1_A \otimes \alpha_{B, X, Y}) \circ \alpha_{A, B \otimes X, Y} \circ (\alpha_{A, B, X} \otimes 1_Y) , $$
yani $A$, $B$, $X$, $Y$ için beşgen. $\psi_0$ için kural $\lambda_{X \otimes Y} \circ \alpha_{I, X, Y} = \lambda_X \otimes 1_Y$ eşitliğidir, yani @thm:mnct-kelly içindeki birinci denklemdir.

Şimdi @def:mcc-monoidal-functor içindeki denklemleri kontrol edelim. Bu denklemlerdeki bütün dönüşümler izomorfizmadır ve $\mathcal{E}(\mathcal{C})$ katıdır, bu yüzden her iki tarafın tersini alabiliriz. Birinci denklem şu hâle gelir:
$$ (\psi_{A, B} \otimes 1) \circ \psi_{A \otimes B, C} = (1 \otimes \psi_{B, C}) \circ \psi_{A, B \otimes C} \circ \Lambda(\alpha_{A, B, C}) . $$
@prop:mlch-endofunctors-strict içindeki $\theta \otimes \kappa$ formülü gereğince, $X$'te $\psi_{A, B} \otimes 1$ çarpanı $\alpha_{A, B, C \otimes X}$, $1 \otimes \psi_{B, C}$ ise $1_A \otimes \alpha_{B, C, X}$ olur. Buna göre denklem $X$'te şudur:
$$ \alpha_{A, B, C \otimes X} \circ \alpha_{A \otimes B, C, X} = (1_A \otimes \alpha_{B, C, X}) \circ \alpha_{A, B \otimes C, X} \circ (\alpha_{A, B, C} \otimes 1_X) , $$
yani $A$, $B$, $C$, $X$ için beşgen. Birim için olan iki denklem $(\psi_0 \otimes 1) \circ \psi_{I, A} = \Lambda(\lambda_A)$ ve $(1 \otimes \psi_0) \circ \psi_{A, I} = \Lambda(\rho_A)$ hâline gelir. $X$'te bunlar şunlardır:
$$ \lambda_{A \otimes X} \circ \alpha_{I, A, X} = \lambda_A \otimes 1_X , \qquad (1_A \otimes \lambda_X) \circ \alpha_{A, I, X} = \rho_A \otimes 1_X . $$
Birincisi @thm:mnct-kelly içindeki bir denklemdir, ikincisi ise üçgendir. Demek ki $(\Lambda, \varphi, \varphi_0)$ bir güçlü monoidal funktördür.

*Adım 3.* $f, g \colon A \to B$ için $\Lambda(f) = \Lambda(g)$ olsun. O zaman $f \otimes 1_I = g \otimes 1_I$ olur. $\rho$'nun doğallığı $f \circ \rho_A = \rho_B \circ (f \otimes 1_I)$ olduğunu söyler ve $\rho_A$ bir izomorfizmadır. Demek ki $f = g$ olur ve $\Lambda$ sadıktır. Şimdi $\theta \colon \Lambda(A) \to \Lambda(B)$, $\mathcal{E}(\mathcal{C})$'nin bir morfizması olsun. $f = \rho_B \circ \theta_I \circ \rho_A^{-1}$ diyelim. Yine $\rho$'nun doğallığı gereğince $\rho_B \circ (f \otimes 1_I) = f \circ \rho_A = \rho_B \circ \theta_I$ olur. Demek ki $\Lambda(f)$ ile $\theta$, $I$'da aynı değeri alır. @lem:mlch-value gereğince bunlar eşittir ve $\Lambda$ tamdır.

*Adım 4.* $(F, \gamma)$ bir modül endofunktörü olsun. İddiamız şudur:
$$ \tau_Y = F(\lambda_Y) \circ \gamma_{I, Y} \colon F(I) \otimes Y \to F(I \otimes Y) \to F(Y) $$
bir $\Lambda(F(I)) \to (F, \gamma)$ izomorfizmasıdır. Bu bir doğal izomorfizmadır ve @eq:mlch-module-morphism şu nedenle geçerlidir:
$$ \begin{aligned} \tau_{X \otimes Y} \circ \alpha_{F(I), X, Y} &= F(\lambda_{X \otimes Y}) \circ \gamma_{I, X \otimes Y} \circ \alpha_{F(I), X, Y} \\ &= F(\lambda_{X \otimes Y} \circ \alpha_{I, X, Y}) \circ \gamma_{I \otimes X, Y} \circ (\gamma_{I, X} \otimes 1_Y) \\ &= F(\lambda_X \otimes 1_Y) \circ \gamma_{I \otimes X, Y} \circ (\gamma_{I, X} \otimes 1_Y) \\ &= \gamma_{X, Y} \circ ((F(\lambda_X) \circ \gamma_{I, X}) \otimes 1_Y) = \gamma_{X, Y} \circ (\tau_X \otimes 1_Y) . \end{aligned} $$
Adımlar sırasıyla $I$, $X$, $Y$ için @eq:mlch-module-pentagon, sonra @thm:mnct-kelly içindeki birinci denklem ve sonra $\gamma$'nın $\lambda_X$ için doğallığıdır.

Adım 3 ve 4 ile @thm:eqv-criterion gereğince $\Lambda$ bir kategori denkliğidir.
:::

Katı bir monoidal kategoriye, $\mathcal{C}$'den ona giden bir monoidal denklikle birlikte, $\mathcal{C}$'nin bir **katılaştırma**sı (strictification) denir. @thm:mnct-equivalence gereğince $\mathcal{C}$'ye geri dönen bir monoidal denklik de vardır.

*Büyüklük.* $\mathcal{C}$ büyükse funktörleri bir sınıfın elemanları değildir. O zaman yalnızca $n \ge 0$ olmak üzere $\Lambda(A_1) \otimes \dots \otimes \Lambda(A_n)$ çarpımlarını tutarız, nesnelerin her sonlu dizisi için bir tane. Bunlar $\otimes$ altında kapalıdır, birimi içerir ve Adım 1-4 bunlar için geçerlidir. @sec:mlch-coherence kısmında teoremi yalnızca küçük $\mathcal{F}(S)$ kategorisine uygularız.

## İki katılaştırma

Uzaylar için çok daha küçük bir katı model vardır.

::: example ex:mlch-matrices (Katı bir model olarak matrisler)
$K$ bir cisim olsun. $\mathrm{Mat}_K$ kategorisinin nesneleri $0, 1, 2, \dots$'dir ve bir $m \to n$ morfizması bir $n \times m$ matristir. $n \mapsto K^n$ funktörü, sonlu boyutlu uzaylara giden bir denkliktir (@thm:eqv-mat-vect). Kronecker çarpımıyla $\mathrm{Mat}_K$ katı monoidaldir. Şu dönüşümler
$$ K^m \otimes K^n \to K^{mn} , \qquad e_i \otimes e_k \mapsto e_{in + k} \qquad (0 \le i < m, \; 0 \le k < n) $$
funktörü güçlü monoidal yapar. Üç çarpan için, $K^m \otimes K^n \otimes K^p$'nin $e_i \otimes e_k \otimes e_l$ taban vektörünü numaralamanın iki yolu $(in + k)p + l$ ve $i(np) + (kp + l)$ verir, yani aynı sayıyı.
:::

Bu modelde izomorf uzayların her sınıfının tek bir nesnesi vardır: $n$ sayısı. Sonraki örnekte katılaştırma, birbirinden farklı izomorf nesneleri tutmak zorundadır.

::: example ex:mlch-graded-strict (Bir koçevrimli dereceli uzayların katılaştırması)
$\omega$, $G$'nin normalleştirilmiş bir 3-koçevrimi ve $\mathcal{C} = \mathsf{Vect}_K(G, \omega)$ olsun. $K_a$ nesnelerine, yani $K$'nin $a$ derecesindeki bir kopyasına bakarız. $\Lambda(K_a) = K_a \otimes -$ funktörü dereceleri $a$ kadar kaydırır ve bu funktörün $\gamma$'sı, dereceleri $x$ ve $y$ olan vektörler üzerinde $\omega(a, x, y)$ ile çarpmadır. @eq:mlch-module-product gereğince $\Lambda(K_a) \otimes \Lambda(K_b)$ çarpımı $ab$ kadar kaydırır ve $\gamma$'sı şununla çarpmadır:
$$ \omega(b, x, y) \, \omega(a, bx, y) . $$
$\Lambda(K_{ab})$ nesnesi de $ab$ kadar kaydırır, ama $\omega(ab, x, y)$ ile. Bu ikisi, $x$ derecesindeki $\omega(a, b, x)$ skalerleriyle izomorftur ve genel olarak eşit değildir.

$G = \mathbb{Z}/2$ grubunu ve @prop:mnct-z2 içindeki işareti alalım, yani $\omega(a, b, c) = (-1)^{abc}$ olsun. $K_1 \otimes (K_1 \otimes V)$'yi uzay olarak $V$ ile özdeşleştiririz. O zaman $\Lambda(K_1) \otimes \Lambda(K_1)$, $\gamma = (-1)^{xy + (1 + x)y} = (-1)^y$ ile birlikte birim funktördür. Birim nesne, $\gamma = 1$ ile birlikte birim funktördür. $\theta_x = \omega(1, 1, x) = (-1)^x$ skalerleri bu ikisi arasında bir $\theta$ izomorfizması verir, çünkü $\theta_{x + y} = (-1)^y \, \theta_x$ olur. Katı kategorinin birleştiricisi bir birimdir. İşaret nereye gitti? $T = \Lambda(K_1)$ olmak üzere $T \otimes T \otimes T$'ye bakın. $\theta$'yı ilk iki çarpana ya da son iki çarpana uygulayabiliriz. Morfizmaların çarpımı için olan formül gereğince, $T$'ye giden bu iki dönüşüm $x$ derecesinde $\theta_{1 + x} = (-1)^{1 + x}$ ve $\theta_x = (-1)^x$ olur. Aralarındaki fark $-1$ çarpanıdır.
:::

Katılaştırma, işareti birleştiriciden izomorfizmanın seçimine taşıdı. @prop:mlch-skeletal bu işaretin yok edilemeyeceğini gösterir.

::: check chk:mlch-strictification
1. İspat üçgeni nerede kullanır?
2. $\mathcal{C}$ katı olsun. $\Lambda \colon \mathcal{C} \to \mathcal{E}(\mathcal{C})$ katı bir funktör müdür? Kategorilerin bir izomorfizması mıdır?
3. @thm:mlch-strictification, yalnızca birim morfizmaları olan bir monoidal kategori olarak görülen bir $M$ monoidi için ne söyler?
:::
