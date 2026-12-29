---
title: "Alıştırmalar"
source: content/F8-model-theory/06-real-closed-fields/exercises.md
source_hash: "3b98d537"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:rcfm-cubic-chain {level=1}
$x^3 + x + 1$'in Sturm zincirini hesaplayın. $V(-\infty)$ ve $V(+\infty)$'u bulun ve bunları kullanarak gerçek köklerin sayısını bulun. $b = a + 1$ olmak üzere kökün $(a, b)$ içinde olduğu iki $a < b$ tam sayısı bulun.
:::

::: exercise exr:rcfm-finite-fields {level=1}
$\mathbb{F}_q$ sonlu bir cisim olsun.

1. $q$ tek sayı ise $\mathbb{F}_q$ içindeki karelerin sayısının $q / 2$'den büyük olduğunu gösterin.
2. $-1$'in $\mathbb{F}_q$ içinde iki karenin toplamı olduğunu gösterin. İpucu: $\{a^2\}$ ve $\{-1 - b^2\}$ kümelerini karşılaştırın.
:::

::: exercise exr:rcfm-orders-q {level=1}
$\mathbb{Q}$ cisminin tam olarak bir sıralaması olduğunu gösterin. İpucu: her sıralamada her $n \geq 1$ tam sayısı için $n \cdot 1 > 0$'dır.
:::

::: exercise exr:rcfm-disc-square {level=1}
$r$ ve $s$ parametre olsun. “$x^2 + y^2 \leq r^2$ diski, $-s \leq x \leq s$, $-s \leq y \leq s$ karesinin içindedir” ifadesini $\mathcal{L}_{\mathrm{or}}$'nin bir formülü olarak yazın. Ona her gerçek kapalı cisimde denk olan niceleyicisiz bir formül bulun ve denkliği ispatlayın.
:::

::: exercise exr:rcfm-fourth-root {level=2}
$x^4 - 2$, $\mathbb{Q}$ üzerinde indirgenemez olmak üzere $\alpha^4 = 2$ ile $K = \mathbb{Q}(\alpha)$ olsun.

1. $<$, $K$'nin bir sıralaması olsun. Sıralamayı koruyan bir $K \to \mathbb{R}$ cisim gömmesi olduğunu gösterin. İpucu: $(K, <)$'nin bir gerçek kapanışı ve @cor:rcfm-algebraic-part.
2. $K$'nin tam olarak iki sıralaması olduğunu ve bunların birinde $\alpha > 0$, ötekinde $\alpha < 0$ olduğunu gösterin.
:::

::: exercise exr:rcfm-infinite-element {level=2}
Her $n$ tam sayısı için $t > n$ olan bir $t$ elemanı bulunan gerçek kapalı bir $R$ cismi bulun. Sonra kompaktlık teoremiyle ikinci bir ispat verin.
:::

::: exercise exr:rcfm-rolle {level=2}
$R$ gerçek kapalı bir cisim, $p \in R[x]$ ve $R$ içinde $a < b$ olsun.

1. (Rolle) $p(a) = p(b)$ ise bir $t \in (a, b)$ için $p'(t) = 0$ olur. İpucu: $p$ sabit değilse $p - p(a)$'nın $[a, b]$ içindeki iki komşu kökünü alın ve çarpanlara ayırın.
2. (Ortalama değer) $p(b) - p(a) = p'(t) (b - a)$ olan bir $t \in (a, b)$ vardır.
3. Bütün $t \in (a, b)$ için $p'(t) > 0$ ise $[a, b]$ içindeki bütün $u < v$ için $p(u) < p(v)$ olur.

Limitleri ya da $\mathbb{R}$'nin tamlığını kullanmayın.
:::

::: exercise exr:rcfm-two-roots {level=2}
Gerçek kapalı bir cisim üzerinde, $p$ ve $q$ değişkenli “$x^2 + px + q$'nun $(0, 1)$ aralığında iki farklı kökü vardır” formülünden niceleyicileri eleyin. Önce formülü niceleyicilerle yazın.
:::

::: exercise exr:rcfm-integers {level=2}
$\mathbb{Z}$, $\mathbb{N}$ ve $\mathbb{Q}$ kümelerinin sıralı $\mathbb{R}$ cisminde parametrelerle tanımlanabilir olmadığını gösterin.
:::

::: exercise exr:rcfm-components {level=2}
$S \subseteq \mathbb{R}$ yarı cebirsel bir küme olsun. $S$'nin sonlu sayıda bağlantılı bileşeni olduğunu ve bunların her birinin bir nokta ya da bir aralık olduğunu gösterin.
:::

::: exercise exr:rcfm-distance {level=2}
$R$ gerçek kapalı bir cisim olsun.

1. $R$'nin boş olmayan ve bir alt sınırı olan her tanımlanabilir alt kümesinin $R$ içinde bir en büyük alt sınırı olduğunu gösterin.
2. $S \subseteq R^n$ yarı cebirsel ve boş olmayan bir küme olsun. $x \in R^n$ için $d(x)$, $y \in S$ olmak üzere $\sqrt{(x_1 - y_1)^2 + \dots + (x_n - y_n)^2}$ sayılarının en büyük alt sınırı olsun. $d(x)$'in var olduğunu ve $d$ fonksiyonunun yarı cebirsel olduğunu, yani grafiğinin yarı cebirsel olduğunu gösterin.
:::

::: exercise exr:rcfm-one-variable {level=2}
$R$ gerçek kapalı ve $p \in R[x]$, bütün $a \in R$ için $p(a) \geq 0$ koşulunu sağlayan bir polinom olsun. $g, h \in R[x]$ olmak üzere $p = g^2 + h^2$ olduğunu gösterin. İpucu: @chk:rcfm-closed, 3. madde ve $(a^2 + b^2)(c^2 + d^2) = (ac - bd)^2 + (ad + bc)^2$ özdeşliği.
:::

::: exercise exr:rcfm-real-algebraic {level=2}
$A$, $\mathbb{Q}$ üzerinde cebirsel olan gerçek sayıların kümesi olsun.

1. $A$'nın gerçek kapalı bir cisim olduğunu doğrudan @thm:rcfm-equivalents teoreminin 2. koşulundan gösterin.
2. $A$'nın sayılabilir olduğunu ve sıralı cisim olarak $A \preccurlyeq \mathbb{R}$ olduğunu gösterin.
3. $\mathcal{L}_{\mathrm{or}}$'nin, parametreleri $A$ içinde olan ve $\mathbb{R}$ içinde doğru olan her cümlesi $A$ içinde de doğru mudur?
:::

::: exercise exr:rcfm-nullstellensatz {level=3}
$R$ gerçek kapalı, $x = (x_1, \dots, x_n)$ ve $f, g \in R[x]$ olsun. $f(a) = 0$ olan her $a \in R^n$ için $g(a) = 0$ olduğunu varsayın. Bir $m \geq 0$ tam sayısı, $R[x]$ içindeki polinomların karelerinin bir $\sigma$ toplamı ve bir $h \in R[x]$ için şunun geçerli olduğunu ispatlayın:
$$ g^{2m} + \sigma = h f . $$
Şu adımları izleyin. Böyle $m$, $\sigma$, $h$ bulunmadığını varsayın.

1. $T$, $\sigma$ bir kareler toplamı ve $h \in R[x]$ olmak üzere bütün $\sigma + hf$'lerin kümesi olsun. $T + T \subseteq T$, $T T \subseteq T$ olduğunu ve bütün $m \geq 0$ için $-g^{2m} \notin T$ olduğunu gösterin.
2. $P + P \subseteq P$, $P P \subseteq P$ ve bütün $m$ için $-g^{2m} \notin P$ olan $P \supseteq T$ kümeleri arasından maksimal bir $P$ alın. $P \cup (-P) = R[x]$ olduğunu gösterin.
3. $\mathfrak{p} = P \cap (-P)$'nin, $f \in \mathfrak{p}$ ve $g \notin \mathfrak{p}$ olan bir asal ideal olduğunu gösterin.
4. $R[x] / \mathfrak{p}$ tamlık bölgesini ve kesirler cismini $P$ ile sıralayın. Bir gerçek kapanış ve @cor:rcfm-decidable kullanarak $f(a) = 0$ ve $g(a) \neq 0$ olan bir $a \in R^n$ bulun.
:::

::: exercise exr:rcfm-field-language {level=3}
$T$, $\mathbb{R}$ cisminin, $<$ içermeyen $\{0, 1, +, -, \cdot\}$ dilindeki teorisi olsun.

1. $\mathcal{L}_{\mathrm{or}}$'nin her formülünün $\mathbb{R}$ içinde cisimler dilinin varlıksal bir formülüne denk olduğunu gösterin. $T$'nin model tam olduğu sonucunu çıkarın.
2. $T$'nin, biçimsel olarak gerçek cisimler teorisinin model eşlikçisi olduğunu gösterin.
3. Cisimler dilinde, $T$'ye göre $x \geq 0$'a denk olan evrensel bir formül bulun.
4. Cisimler dilinin hiçbir niceleyicisiz formülünün, parametrelerle bile, $\mathbb{R}$ içinde $[0, \infty)$ kümesini tanımlamadığını gösterin. Demek ki $T$'de niceleyici eleme yoktur.
:::

::: exercise exr:rcfm-root-size {level=3}
$K$ sıralı bir cisim ve $n \geq 1$ olmak üzere $p = x^n + c_{n-1} x^{n-1} + \dots + c_0$ olsun. $A = \max \{ \lvert c_0 \rvert, \dots, \lvert c_{n-1} \rvert \}$ diyelim.

1. $p$'nin $K$ içindeki her $x$ kökünün $\lvert x \rvert < 1 + A$ koşulunu sağladığını gösterin. Bu, @lem:rcfm-root-bound lemmasından daha keskindir.
2. $c_0 \neq 0$ olsun. $B = \max \{1, \lvert c_1 \rvert, \dots, \lvert c_{n-1} \rvert\}$ olmak üzere her $x$ kökünün $\lvert x \rvert > \lvert c_0 \rvert / (\lvert c_0 \rvert + B)$ koşulunu sağladığını gösterin.
3. $q \in \mathbb{Z}[x]$'in derecesi $n$ olsun ve bütün katsayılarının mutlak değeri en çok $H$ olsun. $q$'nun gerçek kapalı bir cisimdeki köklerinin mutlak değerleri için üstten, $\neq 0$ olan kökler için alttan, yalnızca $H$'ye bağlı sınırlar bulun.
4. Sabit $n$ için 1. maddenin ifadesi $\mathcal{L}_{\mathrm{or}}$'nin bir cümlesidir. Onu yazın. 1. maddenin yalnızca $K = \mathbb{R}$ için bir ispatı, bütün $K$ gerçek kapalı cisimleri için neden yeterli olurdu?
:::

::: exercise exr:rcfm-artin-schreier {level=4}
$C$ cebirsel kapalı bir cisim ve $K \subseteq C$, $2 \leq [C : K] < \infty$ olan bir alt cisim olsun. $K$'nin gerçek kapalı olduğunu ve $x^2 + 1$'in bir $i$ kökü için $C = K(i)$ olduğunu ispatlıyoruz. Özel olarak karakteristik $0$'dır.

1. $C / K$'nin bir Galois genişlemesi olduğunu gösterin. İpucu: $p > 0$ karakteristiğinde, $C^p$ ve $K^p$, $p$. kuvvetlerin kümeleri olmak üzere, $[C : K]$ ile $[C^p : K^p]$'yi karşılaştırın.
2. $K' = K(i)$ olsun ve $K' \neq C$ olduğunu varsayın. $q$, $\operatorname{Gal}(C / K')$'nin mertebesini bölen bir asal olsun. $K' \subseteq F \subseteq C$ ve $[C : F] = q$ olan bir $F$ cismi bulun. $C / F$'nin devirli olduğunu, $q$'nun karakteristik olmadığını ve $F$'nin $q$. dereceden ilkel bir birim kök içerdiğini gösterin. İpucu: $q$ karakteristik ise @prop:kumm-artin-schreier önermesini kullanarak $a = \beta^q - \beta \in F$ ile $C = F(\beta)$ yazın ve $x^q - x - a \beta^{q-1}$'in bir $\gamma \in C$ köküne bakın.
3. @thm:kumm-hilbert90 teoremini kullanarak $a = \beta^q \in F$ ile $C = F(\beta)$ olduğunu gösterin. $N$, $C / F$'nin normu olsun (@def:fext-norm-trace). $\gamma^q = \beta$ olan bir $\gamma \in C$ seçin. $N(\beta) = \pm a$ olduğunu gösterin ve $a$'nın $F$ içinde bir $q$. kuvvet olduğunu çıkarın. Bu bir çelişkidir, dolayısıyla $C = K(i)$ ve $i \notin K$ olur.
4. $K$ içindeki iki karenin her toplamının $K$ içinde bir kare olduğunu ve $K$'nin biçimsel olarak gerçek olduğunu gösterin. Karakteristik neden $0$'dır?
5. @thm:rcfm-equivalents ile $K$'nin gerçek kapalı olduğu sonucunu çıkarın.

[@artinschreier1927b] kaynağının başlığı, gerçek kapalı cisimlerin bir karakterizasyonunu anar.
:::

::: exercise exr:rcfm-quintic {level=2 compute=true}
`rcf` paketini kullanın. $\lvert a \rvert \leq 10$ olan hangi $a$ tam sayıları için $x^5 - ax + 1$ polinomunun tam olarak üç gerçek kökü vardır? Sonra cevabı elle ispatlayın. İpucu: $a > 0$ iken $x^5 - ax + 1$'in $x \geq 0$ için en küçük değeri.
:::

::: exercise exr:rcfm-lean {level=2 lean=true}
$K$, sıralaması olan bir cisim olsun; Lean'de `[Field K] [LinearOrder K] [IsStrictOrderedRing K]`. Her `a : K` için `0 ≤ a * a` olduğunu ve `a * a ≠ -1` olduğunu Lean'de ispatlayın. `mul_self_nonneg` lemmasını kullanmayın.
:::

## Konuşalım

- Arkadaşınız şöyle diyor: “Tarski teoremi, bir bilgisayarın geometrinin her doğru teoremini ispatlayabileceği anlamına gelir.” Bunun neresi doğrudur ve eksik olan nedir? @thm:rcfm-doubly-exponential teoremini ve “elemanter geometri” sözcüklerini düşünün.
- *Öğretin.* @ex:rcfm-chain örneğindeki tabloyu alın ve bir arkadaşınıza $V$'nin, $p$'nin bir kökünde neden bir azaldığını, $p_1$'in bir kökünde ise neden değişmediğini açıklayın.
- Artin teoreminin (@thm:rcfm-hilbert) kareler için neden bir formül vermediğini ve Motzkin polinomu için olan özdeşliğin bir durumda bu boşluğu nasıl doldurduğunu açıklayın.
- Proje: `rcf` paketini kullanarak, bir ızgara üzerinde kökleri sayıp $x^3 + px + q$'nun üç gerçek kökü olduğu $(p, q)$ çiftlerinin bölgesini çizin. Sınırı $4p^3 + 27q^2 = 0$ eğrisiyle karşılaştırın.
