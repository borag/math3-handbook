---
title: Denklikler
source: content/F14-monoidal-categories/01-monoidal-categories/06-mnct-equivalence.md
source_hash: "96f1cbd0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Matrislerden sonlu boyutlu uzaylara giden $n \mapsto K^n$ funktörü bir denkliktir (@thm:eqv-mat-vect) ve çarpımlara saygı gösterir. Her uzayın bir tabanını gerektiren tersi de çarpımlara saygı gösterir mi? Önce eşlenik funktörler hakkında daha genel bir soruyu yanıtlıyoruz.

## Eşlenik çiftler

$L \colon \mathcal{C} \to \mathcal{D}$, $R \colon \mathcal{D} \to \mathcal{C}$ funktörünün sol eşleniği olsun; birim $\eta \colon 1 \Rightarrow R \circ L$ ve kobirim $\varepsilon \colon L \circ R \Rightarrow 1$ olsun. Bir $h \colon L(A) \to X$ morfizmasının devriği $R(h) \circ \eta_A \colon A \to R(X)$, bir $f \colon A \to R(X)$ morfizmasının devriği ise $\varepsilon_X \circ L(f) \colon L(A) \to X$ olur. Bunlar birbirinin tersi olan birebir örten fonksiyonlardır (@thm:adj-unit-counit).

::: theorem thm:mnct-adjoint (Eşlenik funktörler üzerinde monoidal yapılar)
$\mathcal{C}$ ve $\mathcal{D}$ monoidal kategoriler, $L \dashv R$ de yukarıdaki gibi olsun.

1. $(L, \psi, \psi_0)$ oplax monoidal ise $R$ şu yapıyla gevşek monoidaldir:
$$ \varphi_{X, Y} = R\bigl( (\varepsilon_X \otimes \varepsilon_Y) \circ \psi_{R(X), R(Y)} \bigr) \circ \eta_{R(X) \otimes R(Y)} , \qquad \varphi_0 = R(\psi_0) \circ \eta_I . $$ {#eq:mnct-mate}
2. $(R, \varphi, \varphi_0)$ gevşek monoidal ise $L$ şu yapıyla oplax monoidaldir:
$$ \psi_{A, B} = \varepsilon_{L(A) \otimes L(B)} \circ L\bigl( \varphi_{L(A), L(B)} \circ (\eta_A \otimes \eta_B) \bigr) , \qquad \psi_0 = \varepsilon_I \circ L(\varphi_0) . $$ {#eq:mnct-mate-back}
3. Bu iki kural birbirinin tersidir. $L$ üzerindeki oplax yapılar ile $R$ üzerindeki gevşek yapılar arasında birebir örten bir eşleme verirler.
4. $\psi$ ile $\varphi$ birbirine karşılık gelsin, $\psi$ ve $\psi_0$ da izomorfizma olsun. O zaman $\eta$ ve $\varepsilon$, @prop:mnct-compose ile verilen $R \circ L$ ve $L \circ R$ bileşkeleri için monoidal doğal dönüşümlerdir.
:::

$\psi$ ve $\varphi$ morfizmalarına birbirinin *eşi* denir. @fig:mnct-mates birinin ötekine nasıl dönüştüğünü gösterir. İspatın planı şudur: @eq:mnct-mate formüllerini bileşkeler arasındaki iki eşitlik olarak, @eq:mnct-mate-counit ve @eq:mnct-mate-unit olarak yazarız. Sonra $\varphi$ için her aksiyomu, iki tarafın devriklerini alıp bütün $\varepsilon$ dönüşümlerini sola taşıyarak ispatlarız.

::: figure fig:mnct-mates {fig=f14-mnct-mates width=0.95}
Bir $L$ sol eşleniği üzerindeki oplax yapı, $R$ sağ eşleniği üzerinde gevşek bir yapıya dönüşür. Üstteki ve sağdaki üç ok sırasıyla birim $\eta$, sonra $R$'nin $\psi$'ye uygulanması, sonra $R$'nin iki kobirime uygulanmasıdır. Bileşkeleri $\varphi$'dir. Alttaki satır, serbest vektör uzayları ve unutkan funktör durumudur.
:::

::: proof
*Eşler için iki eşitlik.* @eq:mnct-mate içindeki ilk formül, $\varphi_{X, Y}$'nin $(\varepsilon_X \otimes \varepsilon_Y) \circ \psi_{R(X), R(Y)}$ morfizmasının devriği olduğunu söyler. Buna denk olarak
$$ \varepsilon_{X \otimes Y} \circ L(\varphi_{X, Y}) = (\varepsilon_X \otimes \varepsilon_Y) \circ \psi_{R(X), R(Y)} . $$ {#eq:mnct-mate-counit}
@eq:mnct-mate-back içindeki ilk formül, $\psi_{A, B}$'nin $\varphi_{L(A), L(B)} \circ (\eta_A \otimes \eta_B)$ morfizmasının devriği olduğunu söyler. Buna denk olarak
$$ R(\psi_{A, B}) \circ \eta_{A \otimes B} = \varphi_{L(A), L(B)} \circ (\eta_A \otimes \eta_B) . $$ {#eq:mnct-mate-unit}
$\varphi$ ve $\psi$ doğal olsun. Bütün $X, Y$ için @eq:mnct-mate-counit eşitliğinin, bütün $A, B$ için @eq:mnct-mate-unit eşitliğine denk olduğunu öne sürüyoruz. Birincinin sağlandığını varsayalım. @eq:mnct-mate-unit eşitliğinin sağ tarafının devriği şudur:
$$ \begin{aligned} \varepsilon_{L(A) \otimes L(B)} \circ L(\varphi_{L(A), L(B)}) \circ L(\eta_A \otimes \eta_B) &= (\varepsilon_{L(A)} \otimes \varepsilon_{L(B)}) \circ \psi_{RL(A), RL(B)} \circ L(\eta_A \otimes \eta_B) \\ &= (\varepsilon_{L(A)} \otimes \varepsilon_{L(B)}) \circ (L(\eta_A) \otimes L(\eta_B)) \circ \psi_{A, B} = \psi_{A, B} , \end{aligned} $$
Burada $\psi$'nin doğallığını ve üçgen özdeşliklerini kullandık (@def:adj-unit-counit). Sol tarafın devriği de $\psi_{A, B}$'dir, dolayısıyla @eq:mnct-mate-unit sağlanır. Öteki yön dualdir. İki formül doğal aileler verir, çünkü her biri doğal dönüşümlerin bir bileşkesidir. Demek ki @eq:mnct-mate ve @eq:mnct-mate-back doğal dönüşümler üzerinde birbirinin tersidir. Bu, $\varphi_0$ ve $\psi_0$ için de geçerlidir, çünkü bunlar birbirinin devriğidir.

*Üç çarpan.* $\psi$ oplax, $\varphi$ de onun eşi olsun. $R$ için @eq:mnct-lax-assoc eşitliğini gösteriyoruz. $\varepsilon \otimes \varepsilon \otimes \varepsilon$ ifadesini gereken parantezlerle yazıyor ve $\varepsilon$'un indislerini atlıyoruz. $R(\alpha) \circ \varphi_{X \otimes Y, Z} \circ (\varphi_{X, Y} \otimes 1)$ morfizmasının devriği şudur:
$$ \begin{aligned} \alpha \circ \varepsilon \circ L(\varphi_{X \otimes Y, Z}) \circ L(\varphi_{X, Y} \otimes 1) &= \alpha \circ (\varepsilon \otimes \varepsilon) \circ \psi_{R(X \otimes Y), R(Z)} \circ L(\varphi_{X, Y} \otimes 1) \\ &= \alpha \circ \bigl( (\varepsilon \circ L(\varphi_{X, Y})) \otimes \varepsilon \bigr) \circ \psi_{R(X) \otimes R(Y), R(Z)} \\ &= \alpha \circ ((\varepsilon \otimes \varepsilon) \otimes \varepsilon) \circ (\psi_{R(X), R(Y)} \otimes 1) \circ \psi_{R(X) \otimes R(Y), R(Z)} \\ &= (\varepsilon \otimes (\varepsilon \otimes \varepsilon)) \circ \alpha \circ (\psi_{R(X), R(Y)} \otimes 1) \circ \psi_{R(X) \otimes R(Y), R(Z)} . \end{aligned} $$
Adımlar sırasıyla @eq:mnct-mate-counit, $\psi$'nin doğallığı, yeniden @eq:mnct-mate-counit ve $\alpha$'nın doğallığıdır. Aynı şekilde, $\varphi_{X, Y \otimes Z} \circ (1 \otimes \varphi_{Y, Z}) \circ \alpha$ morfizmasının devriği şudur:
$$ (\varepsilon \otimes (\varepsilon \otimes \varepsilon)) \circ (1 \otimes \psi_{R(Y), R(Z)}) \circ \psi_{R(X), R(Y) \otimes R(Z)} \circ L(\alpha) . $$
Bu ikisi, $R(X)$, $R(Y)$ ve $R(Z)$ nesneleri için @eq:mnct-oplax-assoc gereğince eşittir. Dolayısıyla @eq:mnct-lax-assoc eşitliğinin iki tarafı eşittir.

*Birim.* $R(\lambda_X) \circ \varphi_{I, X} \circ (\varphi_0 \otimes 1)$ morfizmasının devriği şudur:
$$ \lambda_X \circ (\varepsilon_I \otimes \varepsilon_X) \circ \psi_{R(I), R(X)} \circ L(\varphi_0 \otimes 1) = \lambda_X \circ (\psi_0 \otimes \varepsilon_X) \circ \psi_{I, R(X)} = \varepsilon_X \circ \lambda_{LR(X)} \circ (\psi_0 \otimes 1) \circ \psi_{I, R(X)} . $$
Önce $\psi$'nin doğallığını $\varepsilon_I \circ L(\varphi_0) = \psi_0$ ile birlikte, sonra $\lambda$'nın doğallığını kullandık. @eq:mnct-oplax-unit gereğince son dönüşüm $\varepsilon_X \circ L(\lambda_{R(X)})$, yani $\lambda_{R(X)}$'in devriğidir. $\rho$ için eşitlik aynı şekilde ispatlanır. Bu, madde 1'i ispatlar. Madde 2, karşıt kategoriler için madde 1'dir; orada $R^{\mathrm{op}}$, $L^{\mathrm{op}}$ funktörünün sol eşleniğidir. Madde 3 de buradan çıkar.

*Madde 4.* $R \circ L$ bileşkesinin yapısı $\chi = R(\psi^{-1}) \circ \varphi_{L(A), L(B)}$'dir ve @eq:mnct-mate-unit, $\eta_{A \otimes B} = \chi_{A, B} \circ (\eta_A \otimes \eta_B)$ olduğunu söyler. Bu, $\eta$ için @eq:mnct-transformation içindeki ilk eşitliktir. $L \circ R$ bileşkesinin yapısı $L(\varphi_{X, Y}) \circ \psi_{R(X), R(Y)}^{-1}$'dir ve @eq:mnct-mate-counit, $\varepsilon$ için olan eşitliktir. @eq:mnct-transformation içindeki birim eşitlikleri $\eta_I = R(\psi_0^{-1}) \circ \varphi_0$ ve $\varepsilon_I \circ L(\varphi_0) \circ \psi_0^{-1} = 1_I$ olur. Bunlar, $\varphi_0$ için @eq:mnct-mate içindeki ve $\psi_0$ için @eq:mnct-mate-back içindeki formüllerden çıkar.
:::

Serbest vektör uzayı funktörü için $\psi(e_{(x, y)}) = e_x \otimes e_y$ olur. Teorem, unutkan funktöre $(v, w) \mapsto e_{(v, w)} \mapsto e_v \otimes e_w \mapsto v \otimes w$ gevşek yapısını verir. Demek ki güçlü bir sol eşlenik, gevşek olan ve sık sık güçlü olmayan bir sağ eşlenik verir.

## Monoidal kategorilerin denklikleri

::: definition def:mnct-monoidal-equivalence (Monoidal denklik)
$F$ bir kategori denkliği olacak şekildeki bir $(F, \varphi, \varphi_0) \colon \mathcal{C} \to \mathcal{D}$ güçlü monoidal funktörüne **monoidal denklik** (monoidal equivalence) denir. Böyle bir funktör varsa $\mathcal{C}$ ve $\mathcal{D}$ monoidal olarak denktir.
:::

Tanım, ters funktörden hiçbir şey istemez. @thm:adj-adjoint-equivalence gereğince her denkliğin eşlenik bir kuazi tersi vardır: üçgen özdeşliklerini sağlayan $\eta \colon 1 \Rightarrow G \circ F$ ve $\varepsilon \colon F \circ G \Rightarrow 1$ doğal izomorfizmalarıyla birlikte bir $G$ funktörü.

::: theorem thm:mnct-equivalence (Bir monoidal denkliğin tersi)
$(F, \varphi, \varphi_0) \colon \mathcal{C} \to \mathcal{D}$ bir monoidal denklik, $(G, \eta, \varepsilon)$ da $F$'nin eşlenik bir kuazi tersi olsun. O zaman $G$ üzerinde, $\eta$ ve $\varepsilon$'u monoidal doğal dönüşüm yapan yalnız bir $(\gamma, \gamma_0)$ güçlü monoidal yapısı vardır.
:::

::: proof
*Varlık.* $F$ funktörü $G$'nin sol eşleniğidir ve $(F, \varphi^{-1}, \varphi_0^{-1})$ oplax'tır. @thm:mnct-adjoint gereğince $G$, $\eta$ ve $\varepsilon$'u monoidal yapan bir $(\gamma, \gamma_0)$ gevşek yapısı kazanır. @eq:mnct-mate formülü, $\gamma$ ve $\gamma_0$'ın izomorfizmaların bileşkeleri olduğunu gösterir, dolayısıyla yapı güçlüdür.

*Biriciklik.* $\varepsilon$ monoidal ise şunlar sağlanır:
$$ \varepsilon_{X \otimes Y} \circ F(\gamma_{X, Y}) \circ \varphi_{G(X), G(Y)} = \varepsilon_X \otimes \varepsilon_Y , \qquad \varepsilon_I \circ F(\gamma_0) \circ \varphi_0 = 1_I . $$
Burada $F(\gamma_{X, Y})$ ve $F(\gamma_0)$ dışındaki bütün dönüşümler verilmiş izomorfizmalardır, dolayısıyla bu ikisi belirlenmiştir. $F$ sadık olduğundan (@thm:eqv-criterion) $\gamma$ ve $\gamma_0$ belirlenmiştir.
:::

Keyfî bir kuazi ters için önerme yanlıştır. $K$'nin bir $c \neq 0, 1$ elemanı olsun. $\mathsf{Vect}_K$ üzerinde $F = G = 1$ alın; burada $F$'nin yapısı birim dönüşümlerden oluşsun, $\varepsilon = 1$ ve $\eta = c$ olsun. $\varepsilon$ monoidal ise $\gamma = 1$ olur ve o zaman $\eta$ yalnızca $c = c^2$ için monoidaldir. Ama $c^2 \neq c$.

## Yapının taşınması

Bir çarpımı denk bir kategoriye, örneğin bir iskelete taşıyabilir miyiz?

::: proposition prop:mnct-transport (Bir monoidal yapının taşınması)
$\mathcal{D}$ bir monoidal kategori, $\mathcal{C}$ bir kategori ve $F \colon \mathcal{C} \to \mathcal{D}$ tam sadık bir funktör olsun. Şunları seçtiğimizi varsayalım:

- $\mathcal{C}$'nin bütün $A$ ve $B$ nesneleri için $\mathcal{C}$'nin bir $A \boxtimes B$ nesnesi ve bir $\varphi_{A, B} \colon F(A) \otimes F(B) \to F(A \boxtimes B)$ izomorfizması;
- $\mathcal{C}$'nin bir $J$ nesnesi ve bir $\varphi_0 \colon I \to F(J)$ izomorfizması.

O zaman $\mathcal{C}$ üzerinde, nesnelerdeki çarpımı $A \boxtimes B$ ve birimi $J$ olan ve $(F, \varphi, \varphi_0)$'ı güçlü monoidal funktör yapan yalnız bir monoidal yapı vardır.
:::

$F$, kuazi tersi $G$ olan bir denklik ise böyle seçimler vardır: $\varepsilon^{-1}$ dönüşümleriyle birlikte $A \boxtimes B = G(F(A) \otimes F(B))$ ve $J = G(I)$.

::: proof
$f \colon A \to A'$ ve $g \colon B \to B'$ için $\varphi$'nin doğallığı şunu gerektirir:
$$ F(f \boxtimes g) = \varphi_{A', B'} \circ (F(f) \otimes F(g)) \circ \varphi_{A, B}^{-1} . $$
$F$ tam sadık olduğundan bunu yalnız bir $f \boxtimes g$ morfizması sağlar ve $\otimes$ bir funktör olduğundan $\boxtimes$ de bir funktördür. @eq:mnct-lax-assoc ve @eq:mnct-lax-unit eşitlikleri de, sağ taraflarında izomorfizmalar olmak üzere, $F(\alpha) = \dots$, $F(\lambda) = \dots$ ve $F(\rho) = \dots$ biçimindedir. Dolayısıyla $\mathcal{C}$ üzerinde $\alpha$, $\lambda$ ve $\rho$'yu belirlerler. Bunlar doğaldır, çünkü sağdaki bütün dönüşümler doğaldır ve $F$ sadıktır; izomorfizmadırlar, çünkü $F$ tam sadıktır (@lem:eqv-reflect).

Beşgeni ve üçgeni kontrol etmemiz gerekir. $\mathcal{C}$'nin nesnelerinin her $P$ parantezlemesi için $\varphi$ ve $\varphi_0$ dönüşümleri, görüntülerin $\mathcal{D}$ içindeki aynı parantezlemesinden $F(P)$'ye bir $\varphi_P$ izomorfizması kurar. Örneğin $P = (A \boxtimes B) \boxtimes C$ için $\varphi_P = \varphi_{A \boxtimes B, C} \circ (\varphi_{A, B} \otimes 1)$ olur. $e \colon P \to Q$, $\mathcal{C}$ içindeki beşgenin bir ayrıtı, $e'$ de $\mathcal{D}$ içindeki aynı ayrıt olsun. O zaman
$$ F(e) \circ \varphi_P = \varphi_Q \circ e' . $$
$e = \alpha_{A, B, C}$ için bu, $\alpha$'nın tanımıdır. $e = \alpha_{A \boxtimes B, C, D}$ için ayrıca $\mathcal{D}$ içindeki $\alpha$'nın $\varphi_{A, B}$ dönüşümü için doğallığını kullanırız; indislerinden biri çarpım olan öteki iki ayrıt için de aynı şekilde yaparız. $e = \alpha_{A, B, C} \boxtimes 1$ ve $e = 1 \boxtimes \alpha_{B, C, D}$ için $\varphi$'nin doğallığını kullanırız. Demek ki $\mathcal{C}$ içindeki beşgenin iki yolu $r$ ve $s$, $F(r) \circ \varphi_P = \varphi_Q \circ r'$ ve $F(s) \circ \varphi_P = \varphi_Q \circ s'$ eşitliklerini sağlar. $\mathcal{D}$ içinde $r' = s'$ olur. $\varphi_P$ bir izomorfizma ve $F$ sadık olduğundan $r = s$ olur. Üçgen de aynı şekilde çıkar.
:::

::: example ex:mnct-transport (İki iskelet)
1. *Sıralı tabanlardan matrisler.* $F \colon \mathrm{Mat}_K \to \mathsf{Vect}_K$, $e_0, \dots, e_{n-1}$ tabanıyla birlikte $n \mapsto K^n$ funktörü olsun. $m \boxtimes n = mn$ ve şu dönüşümü seçin:
$$ \varphi_{m, n} \colon K^m \otimes K^n \to K^{mn} , \qquad e_i \otimes e_k \mapsto e_{in + k} . $$
Bu, Kronecker çarpımının sırasıdır. Dolayısıyla $A \boxtimes B$ matrislerin Kronecker çarpımıdır ve birleştirici $e_{(in + k)p + l}$ vektörünü $e_{i(np) + (kp + l)}$ vektörüne gönderir; bu da aynı vektördür. Taşınan yapı, @sec:mnct-examples kısmındaki tabloda yer alan katı yapıdır. İkilileri $e_i \otimes e_k \mapsto e_{i + km}$ ile sütunlara göre sıralarsak $A \boxtimes B$ yerine $B \boxtimes A$ elde ederiz ve bu da katıdır.
2. *Sonlu kümeler.* $[n] = \{0, \dots, n - 1\}$ kümeleri, sonlu kümeler kategorisinin bir iskeletini oluşturur. $[m] \boxtimes [n] = [mn]$ ve $(i, k) \mapsto in + k$ birebir örten fonksiyonlarıyla iskelet üzerinde bir monoidal yapı elde ederiz; bu yapıda $f \colon [m] \to [m']$ ve $g \colon [n] \to [n']$ için $(f \boxtimes g)(in + k) = f(i) n' + g(k)$ olur. Birleştirici yine birimdir.
:::

Her iki örnekte de iyi bir $\varphi$ seçimi katı bir yapı verir. Bir iskelet üzerinde bu her zaman mümkün değildir: sonraki kısımda öyle bir kategori vardır ki, Bölüm 2'nin ispatladığı gibi, $K$ içinde $1 \neq -1$ ise onun için hiçbir seçim katı değildir.

::: check chk:mnct-equivalence
1. @thm:mnct-adjoint içinde $L$ güçlü olsun. $R$ güçlü olmak zorunda mıdır? Bir örnek verin.
2. $F \colon \mathcal{C} \to \mathcal{D}$, kuazi tersi $G$ olan bir monoidal denklik olsun. $G$ funktörünün bir monoidal denklik olduğunu gösterin.
3. @ex:mnct-transport örneğinin 2 numaralı maddesinde, $0$ ile $1$'in yerlerini değiştiren $f \colon [2] \to [2]$ dönüşümü için $f \boxtimes 1_{[2]}$'yi hesaplayın.
:::
