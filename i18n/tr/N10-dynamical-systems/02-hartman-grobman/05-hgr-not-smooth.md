---
title: Eşleniklik ne kadar pürüzsüz?
source: content/N10-dynamical-systems/02-hartman-grobman/05-hgr-not-smooth.md
source_hash: "39cdce14"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hartman-Grobman teoremi bir homeomorfizma verir, daha fazlasını vermez. Bu kısım, daha pürüzsüz bir eşlenikliğin iki nedenle bulunmayabileceğini gösterir. Homeomorfizma özdeğerleri unutur, difeomorfizma ise unutamaz. Özdeğerler aynı olsa bile, aralarındaki bir rezonans $C^2$ sınıfında bir eşlenikliği engelleyebilir.

## Bir eşleniklik özdeğerleri unutur

$\mathbb{R}$ üzerindeki $f(x) = x/2$ ve $g(x) = x/4$ dönüşümleri topolojik olarak eşleniktir. $h(x) = x |x|$ homeomorfizması şunu sağlar:
$$ h(f(x)) = \frac{x}{2} \cdot \frac{|x|}{2} = \frac{h(x)}{4} = g(h(x)) . $$
Bu dönüşüm $C^1$ sınıfındadır ama $h'(0) = 0$ olur ve tersi $\operatorname{sign}(y) \sqrt{|y|}$, $0$'da türevlenebilir değildir. Hiçbir difeomorfizma bundan daha iyisini yapamaz. $k$, $0$ yakınında $k(0) = 0$ olan ve $k \circ f = g \circ k$ eşitliğini sağlayan bir difeomorfizma ise zincir kuralı $0$'da $k'(0)/2 = k'(0)/4$ verir, yani $k'(0) = 0$ olur.

Aynı akıl yürütme her boyutta işler. $k$, $k(p) = q$ ve $k \circ f = g \circ k$ koşullarını sağlayan bir $C^1$ difeomorfizması ise $Dk(p) \, Df(p) = Dg(q) \, Dk(p)$ olur. Bu nedenle $Df(p)$ ve $Dg(q)$ benzer matrislerdir. Bir homeomorfizma yalnızca kararlı ve kararsız alt uzayların boyutlarını ve dönüşümler için $A$'nın bunların her birinde yönlendirmeyi koruyup korumadığını saklar. @exr:hgr-classify bunu doğrusal dönüşümler için işler.

Bu durumda soru, $f$'nin $Df(p)$'nin kendisine pürüzsüz bir dönüşümle eşlenik olup olmadığıdır. Burada yeni bir engel ortaya çıkar.

## Rezonans

::: definition def:hgr-resonance (Rezonant özdeğerler)
$\lambda_1, \ldots, \lambda_n$, bir $A$ matrisinin katlılıklarıyla sıralanmış özdeğerleri olsun. *$m$ mertebeden bir rezonans* şu bağıntıdır:
$$ \lambda_i = \lambda_1^{m_1} \lambda_2^{m_2} \cdots \lambda_n^{m_n} , $$ {#eq:hgr-resonance}
burada $m_j \ge 0$ tam sayılardır ve $m_1 + \cdots + m_n = m \ge 2$ olur. Herhangi bir mertebeden bir rezonans varsa özdeğerlere **rezonant özdeğerler** (resonant eigenvalues) denir.
:::

$2$ ve $4$ özdeğerleri rezonanttır, çünkü $4 = 2^2$. $\frac12$ ve $3$ özdeğerleri hiçbir rezonansı sağlamaz: $m_1 + m_2 \ge 2$ olan her $2^{-m_1} 3^{m_2}$ çarpımı, asal çarpanlara ayırmanın tekliği nedeniyle $\frac12$'den ve $3$'ten farklıdır. Bir sonraki önermenin gösterdiği gibi, $f$ içindeki ikinci dereceden bir terimin her polinom koordinat değişiminden sağ çıkmasını sağlayan şey rezonanstır.

::: proposition prop:hgr-no-c2 ($C^2$ doğrusallaştırması olmayan rezonant bir dönüşüm)
$f(x, y) = (2x, \, 4y + x^2)$ ve $A = \operatorname{diag}(2, 4)$ olsun.

1. $g(x) = -\dfrac{x^2 \log|x|}{4 \log 2}$ ve $g(0) = 0$ olmak üzere $h(x, y) = (x, \, y + g(x))$ dönüşümü, $h \circ f = A \circ h$ olan, düzlemin bir $C^1$ difeomorfizmasıdır.
2. $0$ yakınında tanımlı, $k(0) = 0$ olan ve $0$ yakınında $k \circ f = A \circ k$ eşitliğini sağlayan hiçbir $C^2$ difeomorfizması $k$ yoktur.
:::

::: proof
1. $h \circ f = A \circ h$ denklemi $4y + x^2 + g(2x) = 4y + 4g(x)$ demektir, yani $g(2x) = 4g(x) - x^2$. $c = -1/(4 \log 2)$ ile şu eşitlik elde edilir:
$$ g(2x) = 4 c x^2 (\log 2 + \log|x|) = 4 g(x) + 4 c \log 2 \cdot x^2 = 4 g(x) - x^2 . $$
$x \ne 0$ için $g'(x) = c (2x \log|x| + x)$ olur ve bu, $x \to 0$ iken $0$'a yakınsar. Ayrıca $(g(x) - g(0))/x = c x \log|x| \to 0$ olduğundan $g'(0) = 0$ ve $g$ bir $C^1$ fonksiyonudur. $h$ dönüşümünün $C^1$ tersi $(x, y) \mapsto (x, y - g(x))$ dönüşümüdür.

2. $k$ böyle bir dönüşüm olsun. Taylor teoremi $k(z) = Lz + Q(z) + o(|z|^2)$ yazdırır; burada $L = Dk(0)$ tersinirdir ve $Q$ ikinci dereceden bir dönüşümdür. $k \circ f = A \circ k$ eşitliğindeki birinci dereceden terimler $LA = AL$ verir. $A$ köşegen ve köşegen elemanları farklı olduğundan $L = \operatorname{diag}(a, d)$ ve $a d \ne 0$ olur. İkinci dereceden terimler şunu verir:
$$ L \begin{pmatrix} 0 \\ x^2 \end{pmatrix} + Q(2x, 4y) = A \, Q(x, y) . $$
$Q$'nun ikinci bileşenini $\alpha x^2 + \beta x y + \gamma y^2$ diye yazın. Denklemin ikinci bileşeni $d x^2 + 4 \alpha x^2 + 8 \beta x y + 16 \gamma y^2 = 4 \alpha x^2 + 4 \beta x y + 4 \gamma y^2$ olur. $x^2$ katsayıları $d = 0$ verir ve bu bir çelişkidir.
:::

Madde 2, rezonansın nereye girdiğini gösterir. Koordinat değişiminin $\alpha$ katsayısı solda $Q(Ax)$'ten gelen $2^2$ ile, sağda $AQ$'dan gelen $4$ ile çarpılır. Bu iki sayı $4 = 2^2$ olduğu için eşittir, bu yüzden $\alpha$ sadeleşir ve $d x^2$ terimini yutamaz. Rezonans olmasaydı $\alpha$ için çözüm bulunabilirdi. @fig:hgr-resonance içindeki resim bu kısmın eşlenikliklerini çizer.

::: figure fig:hgr-resonance {fig=n10-hgr-resonance panels=2 width=1.0}
(a) $x/2$ dönüşümünü $x/4$ dönüşümüne götüren ve $0$'daki eğimi $0$ olan $h(x) = x|x|$ eşlenikliği. (b) Rezonant $f(x, y) = (2x, 4y + x^2)$ dönüşümü için, @prop:hgr-no-c2 içindeki $C^1$ eşlenikliğin $y = c$ doğrularına gönderdiği $y = c + x^2 \log_2|x| / 4$ eğrileri. Bu eğriler $0$'da $x^2 \log|x|$ gibi büküldüğü için orada ikinci türevleri yoktur.
:::

## Pürüzsüz doğrusallaştırma

Özdeğerler rezonant değilse her polinom terimi sırayla yok edilebilir. Sternberg, pürüzsüz dönüşümler için sonucun pürüzsüz bir eşlenikliğe yakınsadığını gösterdi [@sternberg1957].

::: theorem thm:hgr-sternberg (Büzülmeler için Sternberg teoremi)
$f$, bir $p$ sabit noktası yakınında bir $C^\infty$ dönüşümü olsun ve $A = Df(p)$ matrisinin özdeğerleri $0 < |\lambda_i| < 1$ koşulunu sağlasın ve rezonant olmasın. O zaman $p$ yakınında, $k(p) = 0$ ve $k \circ f = A \circ k$ olan bir $C^\infty$ difeomorfizması $k$ vardır.
:::

@thm:hgr-sternberg teoremini ispatlamıyoruz. Sternberg bunu sonradan her hiperbolik sabit noktaya genişletti. Bir boyutta rezonans, $m \ge 2$ için $\lambda = \lambda^m$ demek olurdu ve bu $0 < |\lambda| < 1$ için imkânsızdır. @sec:hgr-koenigs kısmı tek boyutlu durumu, eşleniklik için bir formülle birlikte tam olarak ispatlar.

::: check chk:hgr-not-smooth
1. $x \mapsto 2x$ dönüşümünü $x \mapsto 8x$ dönüşümüne eşleyen, $\mathbb{R}$'nin bir homeomorfizmasını bulun.
2. $\frac13$ ve $\frac19$ özdeğerleri rezonant mıdır? $\frac12$ ve $\frac13$ özdeğerleri rezonant mıdır?
3. $f(x, y) = (2x, 3y + x^2)$ dönüşümünün, bir $c$ için $h(x, y) = (x, y + c x^2)$ ile $\operatorname{diag}(2, 3)$ dönüşümüne eşlenik olduğunu gösterin.
:::
