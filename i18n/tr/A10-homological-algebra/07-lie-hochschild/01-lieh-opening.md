---
title: "Yerinden oynayan bir çarpım"
source: content/A10-homological-algebra/07-lie-hochschild/01-lieh-opening.md
source_hash: "5ea81807"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Küçük boyutlu iki cebir

$k$ bir cisim olsun. $k[x]/(x^2)$ cebirinin tabanı $1, x$'tir ve yalnız bir kuralı vardır: $x^2 = 0$. Bu kuralın yerine, bir $t \in k$ sayısı için $x^2 = t$ koyun. Bu cebire $A_t$ deyin. Tabanı yine $1, x$'tir. $k = \mathbb{C}$ ve $t \neq 0$ için bu cebir $\mathbb{C}[x]/((x - \sqrt{t})(x + \sqrt{t}))$'dir ve Çin kalan teoremi gereğince $\mathbb{C} \times \mathbb{C}$'dir. Demek ki $t$, $0$'dan ayrılır ayrılmaz cebir değişir (@fig:lieh-opening).

Aynısını $2 \times 2$ matrislerin $M_2(k)$ cebiriyle deneyin. Eskisine yakın yeni bir çarpım şu biçimdedir:
$$ a \ast b = ab + t\,m_1(a, b) + t^2m_2(a, b) + \cdots , $$ {#eq:lieh-opening}
burada $m_i$'ler çift doğrusal dönüşümlerdir. $m_1$ dönüşümünün $64$ katsayısı vardır. Ama bu biçimdeki her birleşmeli çarpım, başka koordinatlarla yazılmış eski çarpımdır.

$t^2$ modülünde çalışın; o zaman yalnızca $m_1$ önemlidir. $(a \ast b) \ast c$ ile $a \ast (b \ast c)$'deki $t$ katsayılarını karşılaştırın. Bunlar ancak ve ancak şu koşul sağlanıyorsa uyuşur:
$$ a\,m_1(b, c) - m_1(ab, c) + m_1(a, bc) - m_1(a, b)\,c = 0 \qquad \text{şunların her biri için: } a, b, c . $$ {#eq:lieh-opening-cocycle}
$\varphi$ doğrusal bir dönüşüm olmak üzere bir $a \mapsto a + t\varphi(a)$ koordinat değişikliği, $m_1$'e şu çift doğrusal dönüşümü ekler:
$$ (a, b) \mapsto a\,\varphi(b) - \varphi(ab) + \varphi(a)\,b . $$ {#eq:lieh-opening-coboundary}
Demek ki $t^2$ modülündeki çarpımlar, bir koordinat değişikliği farkıyla, @eq:lieh-opening-cocycle doğrusal denklemlerinin çözümlerinin @eq:lieh-opening-coboundary dönüşümlerine göre sınıflarıdır. Bu bir kohomoloji grubudur. $A = k[x]/(x^2)$ için $x \ast x = t$ çarpımında $m_1(x, x) = 1$'dir. Bir @eq:lieh-opening-coboundary dönüşümünün $(x, x)$'teki değeri $2x\varphi(x) - \varphi(0)$'dır ve bu, $x$'in bir katıdır. Demek ki $m_1$ bu biçimde değildir.

@eq:lieh-opening-cocycle formülü bir grubun koçevrimlerine benzer (Bölüm 6) ve Lie cebirlerinin üçüncü bir sürümü vardır. Üçü de uygun bir halka üzerindeki $\operatorname{Ext}$ gruplarıdır.

::: check chk:lieh-opening
1. @eq:lieh-opening-cocycle formülünü türetin.
2. Hangi $t \in \mathbb{R}$ için $\mathbb{R}$ üzerindeki $A_t$ cebiri bir cisimdir?
3. $A = k$ olsun. Her çift doğrusal $m_1$'in @eq:lieh-opening-coboundary biçiminde olduğunu gösterin.
:::
