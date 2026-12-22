---
title: Eğrileri kesen doğrular
source: content/T4-elliptic-curves/01-plane-cubics/03-cubc-intersection.md
source_hash: "530af5e3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda, cebirsel kapalı bir cisim üzerinde tek değişkenli $d$ dereceli bir polinomun $d$ tane doğrusal çarpanın çarpımı olduğunu kullanarak bir eğri üzerindeki bir doğrunun noktalarını sayarız.

## Bir eğriyi doğruya kısıtlamak

$C : F = 0$, $K$ üzerinde $d$ dereceli bir eğri olsun ve $L$, $\mathbb{P}^2(K)$ içindeki birbirinden farklı $[p]$ ve $[q]$ noktalarından geçen doğru olsun. $L$ doğrusunun noktaları, $[s : t] \in \mathbb{P}^1(K)$ için $[sp + tq]$ biçimindedir. $G(s, t) = F(sp + tq)$ olsun. O zaman $G$ ya 0'dır ya da $d$ dereceli homojen bir polinomdur. $G = 0$ ise $L$ doğrusunun her noktası, $K$'nin bir genişlemesi üzerinde bile, $C$ üzerindedir: $L$ doğrusu $C$ içinde yer alır. $R = [s_0p + t_0q]$ noktası ancak ve ancak $G(s_0, t_0) = 0$ ise, yani çarpan teoremi gereğince ancak ve ancak $t_0s - s_0t$ doğrusal formu $G$'yi bölüyorsa $C$ üzerindedir.

::: definition def:cubc-multiplicity (Bir doğrunun kesişim katlılığı)
$L$, $C : F = 0$ eğrisi içinde yer almayan ve noktaları $[sp + tq]$ olan bir doğru olsun ve $G(s, t) = F(sp + tq)$ olsun. $C$ ile $L$ doğrusunun $R = [s_0p + t_0q]$ noktasındaki **kesişim katlılığı** (intersection multiplicity) $I_R(C, L)$, $t_0s - s_0t$ ifadesinin $G$'yi bölen en yüksek kuvvetinin üssüdür. $I_R(C, L) \geq 2$ ise $L$ doğrusu $C$'ye $R$ noktasında teğettir.
:::

Böylece ancak ve ancak $R$ noktası $C$ üzerindeyse $I_R(C, L) \geq 1$ olur. Başka bir $p' = \alpha p + \beta q$, $q' = \gamma p + \delta q$ ikilisi $G(\alpha s + \gamma t, \beta s + \delta t)$ verir. Bu, tersinir bir doğrusal değişken değiştirmedir, dolayısıyla katlılık $p$ ve $q$'ya bağlı değildir.

$f(x, y) = 0$ eğrisi üzerindeki afin bir $y = mx + k$ doğrusu için $p = (0, k, 1)$ ve $q = (1, m, 0)$ alın. O zaman $G(1, t) = f(t, mt + k)$ olur. Dolayısıyla afin bir $(x_0, y_0)$ noktasında $I$, $f(x, mx + k)$ polinomunun $x_0$ kökünün katlılığıdır. Bu, @sec:cubc-examples kısmındaki sayımdır.

## Cebirsel kapalı bir cisim üzerinde sayım

::: theorem thm:cubc-line-cubic (Bir doğru, d dereceli bir eğriyi d noktada keser)
$C$, $K$ üzerinde $d$ dereceli bir eğri olsun ve $L$, $C$ içinde yer almayan bir doğru olsun. O zaman $\sum_{R} I_R(C, L) \leq d$ olur; toplam, $L$ üzerinde koordinatları $K$ içinde olan $R$ noktaları üzerinden alınır. $K$ cebirsel kapalı ise eşitlik sağlanır. Özellikle, cebirsel kapalı bir cisim üzerinde bir doğru, bir düzlem kübiğini katlılıklarıyla sayılmış üç noktada keser.
:::

::: proof
$G = t^e H$ yazın; burada $t$, $H$'yi bölmez. O zaman $g(s) = H(s, 1)$ polinomunun derecesi $d - e$'dir. $[1 : 0]$ noktası, yani $[p]$, toplama $e$ katar. Diğer her $[s_0 : 1]$ noktası, $g$'nin $s_0$ kökünün katlılığını katar ve bunların toplamı en çok $d - e$'dir. $K$ cebirsel kapalı ise $g = c\prod_{i = 1}^{d - e}(s - a_i)$ olur ve şu eşitlik elde edilir:
$$ G(s, t) = c\, t^e \prod_{i = 1}^{d - e} (s - a_i t) , $$
Böylece toplam $e + (d - e) = d$ olur.
:::

$\mathbb{Q}$ üzerinde toplam daha küçük olabilir: $y = 0$ doğrusu $y^2 = x^3 - 2$ eğrisini hiçbir rasyonel noktada kesmez.

## Teğet doğru ve gradyan

$F_X$, $F_Y$, $F_Z$ kısmi türevleri formal türevlerdir (@def:sepn-formal-derivative), dolayısıyla her cisim üzerinde anlamlıdır. $\nabla F = (F_X, F_Y, F_Z)$ yazın.

::: lemma lem:cubc-taylor (Bir noktadan geçen doğruya kısıtlama)
$F$, $d$ dereceli homojen olsun ve $p, q \in K^3$ olsun. O zaman bir $H$ polinomu için şu eşitlik sağlanır:
$$ F(sp + tq) = s^dF(p) + s^{d - 1}t\, \bigl(q \cdot \nabla F(p)\bigr) + t^2 H(s, t) $$
Ayrıca $p \cdot \nabla F(p) = d\, F(p)$ eşitliği geçerlidir.
:::

::: proof
İki taraf da $F$'ye göre toplamsaldır, bu yüzden $F$'yi tek terimli almak yeter. $(sp_1 + tq_1)^i(sp_2 + tq_2)^j(sp_3 + tq_3)^k$ çarpımını açtığımızda, $t$ içermeyen terimler $s^d$ ile tek terimlinin $p$'deki değerinin çarpımını verir. Bir tane $t$ içeren terimler, $s^{d - 1}t$ ile tek terimlinin $p$'deki $q$ yönündeki türevinin çarpımını verir. İkinci iddia için $q = p$ alın: o zaman $F(sp + tp) = (s + t)^dF(p)$ olur ve $s^{d - 1}t$'nin katsayısı $d\,F(p)$'dir. Bu, Euler özdeşliğidir.
:::

$R = [p]$, $C$ üzerinde bir nokta ve $L$, $[p]$ ile $[q]$ noktalarından geçen doğru olsun. Lemma gereğince $t^2$, ancak ve ancak $q \cdot \nabla F(p) = 0$ ise $G$'yi böler.

1. $\nabla F(p) \neq 0$ ise bu $q$'lar $p$'yi içeren bir düzlem oluşturur. Bu yüzden $R$'den geçen ve orada teğet olan tek bir doğru vardır: $F_X(p)X + F_Y(p)Y + F_Z(p)Z = 0$.
2. $\nabla F(p) = 0$ ise $R$'den geçen her doğru $C$'yi $R$'de en az iki kez keser.

@sec:cubc-singular kısmı ikinci türden noktaları adlandırır.

::: definition def:cubc-flex (Büküm)
$R$, $C : F = 0$ eğrisinin $\nabla F(R) \neq 0$ olan bir noktası olsun ve $T$, $C$'nin $R$'deki teğet doğrusu olsun. $T$ doğrusu $C$ içinde yer almıyorsa ve $I_R(C, T) \geq 3$ ise $R$ noktasına $C$'nin bir **büküm**ü (flex) denir.
:::

Büküm, analizdeki [[inflection-point|büküm noktası]] kavramının projektif biçimidir. Bir kübik üzerinde, bükümdeki teğet eğriyi başka hiçbir yerde kesmez.

::: example ex:cubc-tangent-e1 (Birinci eğrinin 3, 5 noktasındaki teğeti)
Birinci eğri için $F = Y^2Z - X^3 + 2Z^3$ ve $\nabla F = (-3X^2,\ 2YZ,\ Y^2 + 6Z^2)$ olur. $(3, 5, 1)$ noktasında bu $(-27, 10, 31)$'dir. Dolayısıyla teğet $-27X + 10Y + 31Z = 0$ doğrusudur; bu, @prop:cubc-fermat-tangent içindeki $y = (27x - 31)/10$ doğrusudur.
:::

::: example ex:cubc-o-flex (Sonsuzdaki nokta bir bükümdür)
$F = Y^2Z + a_1XYZ + a_3YZ^2 - X^3 - a_2X^2Z - a_4XZ^2 - a_6Z^3$ olsun; bu, bir Weierstrass denkleminin homojen biçimidir. $O = [0 : 1 : 0]$ noktasında gradyan $(0, 0, 1)$'dir, dolayısıyla teğet $Z = 0$ doğrusudur. $p = (0, 1, 0)$ ve $q = (1, 0, 0)$ ile $G(s, t) = F(t, s, 0) = -t^3$ olur. Bu yüzden $I_O(C, T) = 3$ ve $O$ bir bükümdür.
:::

@fig:cubc-multiplicity içindeki resim, üç durumu $y^2 = x^3 + 1$ eğrisi üzerinde gösterir. $y = x + 1$, $y = 2x - 1$ ve $y = 1$ doğruları sırasıyla $x(x + 1)(x - 2)$, $x(x - 2)^2$ ve $x^3$ verir. Dolayısıyla $(0, 1)$ bir bükümdür.

::: figure fig:cubc-multiplicity {fig=t4-cubc-multiplicity width=1}
Üç doğru $y^2 = x^3 + 1$ eğrisini keser. Sol: $y = x + 1$ eğriyi $(-1, 0)$, $(0, 1)$ ve $(2, 3)$ noktalarında, her birinde bir kez keser. Orta: $y = 2x - 1$ teğeti eğriyi $(2, 3)$ noktasında iki kez, $(0, -1)$ noktasında bir kez keser. Sağ: $y = 1$ teğeti eğriyi $(0, 1)$ bükümünde üç kez keser.
:::

## Bir konik, d dereceli bir eğriyi 2d noktada keser

$K$ cebirsel kapalı ve $2 \neq 0$ olsun. $Q : G = 0$, simetrik ve tersinir bir $3 \times 3$ matris $S$ için $G(v) = v^{\mathsf T}Sv$ olsun. $Q$'nun bir $[p_0]$ noktasını ve $K^3$ içinde $p_0$'ı içermeyen, tabanı $w_1$, $w_2$ olan bir $W$ düzlemini seçin. $v = sw_1 + tw_2$ için şunu tanımlayın:
$$ \varphi(s, t) = G(v)\, p_0 - 2\,(p_0^{\mathsf T}Sv)\, v , $$
bu, $[p_0]$ ve $[v]$ noktalarından geçen doğrunun $Q$'yu kestiği ikinci noktadır. O zaman $[s : t] \mapsto [\varphi(s, t)]$, $\mathbb{P}^1(K)$ kümesinden $Q(K)$ üzerine giden, koordinatları 2 dereceli homojen olan birebir örten bir dönüşümdür (@exr:cubc-bezout-conic-param). $d$ dereceli bir $C : F = 0$ eğrisi için $I_R(C, Q)$, $R = [\varphi(s_0, t_0)]$ olmak üzere $F \circ \varphi$ polinomunun $[s_0 : t_0]$ kökünün katlılığı olarak tanımlanır.

::: proposition prop:cubc-bezout-conic (Bir konik, d dereceli bir eğriyi 2d noktada keser)
$K$ cebirsel kapalı ve $2 \neq 0$ olsun. $Q$, $S$ tersinir olmak üzere $v^{\mathsf T}Sv = 0$ koniği olsun ve $C$, $Q(K) \not\subseteq C(K)$ olan $d$ dereceli bir eğri olsun. O zaman $\sum_{R \in Q(K)} I_R(C, Q) = 2d$ olur.
:::

::: proof
$\varphi$, $Q(K)$ üzerine örten olduğundan $F \circ \varphi$ polinomu 0 değildir. Dolayısıyla $2d$ dereceli homojendir. @thm:cubc-line-cubic ispatındaki gibi, $2d$ tane doğrusal çarpanın çarpımıdır. $\varphi$ birebir örten olduğundan katlılıkların toplamı $2d$ eder.
:::

::: example ex:cubc-parabola-e2 (Bir parabol ve ikinci eğri)
$YZ = X^2$ parabolünün daha basit bir birebir örten dönüşümü vardır: $[s : t] \mapsto [st : s^2 : t^2]$. Bunu $F = Y^2Z - X^3 - Z^3$ içine koyun: $F(st, s^2, t^2) = t^2\,(s^4 - s^3t - t^4)$. $t^2$ çarpanı, ikisinin de $Z = 0$ teğetine sahip olduğu $O$ noktasında iki kez kesiştiklerini söyler. $s^4 - s^3t - t^4$ çarpanı, $x^4 - x^3 - 1 = 0$ olan dört afin $(x, x^2)$ noktasını verir.
:::

::: remark rem:cubc-bezout (Bézout teoremi)
Doğrular ve konikler, **eğriler için Bézout teoremi**nin (Bézout's theorem for curves) ilk iki durumudur. Cebirsel kapalı bir cisim üzerinde, ortak bileşeni olmayan, dereceleri $d$ ve $e$ olan iki projektif düzlem eğrisi, uygun bir katlılıkla sayıldığında tam olarak $de$ noktada kesişir. Genel katlılık ve ispat daha fazla cebir gerektirir; bkz. [@silvermantate2015, Ek A]. Bölüm 2, $d = e = 3$ durumunu kullanır: iki kübik dokuz noktada kesişir.
:::

::: check chk:cubc-intersection
1. $y = 0$ doğrusu ile $y^2 = x^3 - x$ eğrisinin kesiştiği her noktada kesişim katlılığını bulun.
2. $Y^2Z = X^3 + Z^3$ eğrisinin $[2 : 3 : 1]$ noktasındaki teğet doğrusunu gradyandan bulun.
3. $(0, 0)$, $y^2 + y = x^3 - x$ eğrisinin bir bükümü müdür? Oradaki teğeti ve onun eğriyi kestiği diğer noktayı bulun.
:::
