---
title: "Lifler"
source: content/A7-commutative-algebra/07-principal-ideal-theorem/08-kpit-fibres.md
source_hash: "88ab8352"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\varphi : (A, \mathfrak{m}, k) \to (B, \mathfrak{n}, l)$ yerel halkaların bir yerel homomorfizması, yani $\varphi(\mathfrak{m}) \subseteq \mathfrak{n}$ olan bir homomorfizma olsun. @thm:lclz-fibre gereğince $B$'nin $\mathfrak{m}$'nin üstünde bulunan asalları, $B \otimes_A k = B/\mathfrak{m}B$'nin asallarıyla eşleşir. $B$'nin boyutu, en çok $A$'nın boyutu ile kapalı nokta üzerindeki lifin boyutunun toplamıdır.

::: proposition prop:kpit-fibre-dimension (Boyut ve lifler)
$\varphi : (A, \mathfrak{m}, k) \to (B, \mathfrak{n}, l)$, yerel Noether halkalarının bir yerel homomorfizması olsun. O zaman
$$ \dim B \le \dim A + \dim B/\mathfrak{m}B . $$ {#eq:kpit-fibre}
:::

::: proof
$d = \dim A$ ve $e = \dim B/\mathfrak{m}B$ olsun; @cor:kpit-local-finite gereğince ikisi de sonludur. @thm:kpit-converse teoreminin 2. maddesi gereğince $\operatorname{rad}(x_1, \dots, x_d) = \mathfrak{m}$ olan $x_1, \dots, x_d \in \mathfrak{m}$ vardır. @prop:nart-radical-power gereğince bir $r$ için $\mathfrak{m}^r \subseteq (x_1, \dots, x_d)$ olur. Aynı biçimde, $B/\mathfrak{m}B$ yerel halkasına uygulandığında, $\mathfrak{n}^t \subseteq \mathfrak{m}B + (y_1, \dots, y_e)$ olan $y_1, \dots, y_e \in \mathfrak{n}$ ve $t \ge 1$ vardır. $K$, $B$'nin $\varphi(x_i)$'ler ve $y_j$'ler tarafından üretilen ideali olsun. O zaman
$$ \mathfrak{n}^{tr} \subseteq (\mathfrak{m}B + (y_1, \dots, y_e))^r \subseteq \mathfrak{m}^r B + (y_1, \dots, y_e) \subseteq K . $$
Demek ki $\mathfrak{n}$, $K$'yi içeren biricik asaldır ve $K$'nin $d + e$ üreteci vardır. @thm:kpit-height gereğince $\dim B = \operatorname{ht}(\mathfrak{n}) \le d + e$ olur.
:::

::: lean prop:kpit-fibre-dimension
:::

::: example ex:kpit-blow-up (Fazla büyük bir lif)
$A$, $(x, y)$'de yerelleştirilmiş $k[x, y]$, $B$ ise $(x, u)$'da yerelleştirilmiş $k[x, u]$ olsun. $\varphi$, $x$'i $x$'e ve $y$'yi $xu$'ya göndersin. O zaman $\mathfrak{m}B = (x, xu) = (x)$ olur ve $B/\mathfrak{m}B$, $(u)$'da yerelleştirilmiş $k[u]$'dur; boyutu $1$'dir. Demek ki @eq:kpit-fibre, $2 \le 2 + 1$ olarak okunur ve bu kesin bir eşitsizliktir. $(x, u) \mapsto (x, xu)$ dönüşümü, bütün $x = 0$ doğrusunu orijine sıkıştırır (@fig:kpit-fibre).
:::

::: figure fig:kpit-fibre {fig=a7-kpit-fibre width=0.85}
@ex:kpit-blow-up örneğindeki $(x, u) \mapsto (x, xu)$ dönüşümü. (a)'daki düzlemin $u = c$ yatay doğruları, (b)'de orijinden geçen $y = cx$ doğrularına gider. Kalın çizilen $x = 0$ doğrusu orijine gider. Bu doğru, orijin üzerindeki, boyutu $1$ olan liftir.
:::

$\varphi$, $B$'nin asalları ve bunların $A$'ya daraltılmışları için aşağı inme özelliğine sahip olduğunda @eq:kpit-fibre içinde eşitlik geçerlidir. Bölüm 12 düz homomorfizmalar için eşitliği ispatlar; bunların aşağı inme özelliği vardır. @ex:kpit-blow-up örneğindeki dönüşüm için eşitlik geçerli değildir, dolayısıyla bu dönüşümün aşağı inme özelliği yoktur, dolayısıyla düz de değildir.

@fig:kpit-map bölümün sonuçlarını bir araya toplar.

::: figure fig:kpit-map {fig=a7-kpit-map width=0.95}
Tek bir resimde bölüm. Esas ideal teoremi, tek türlü çarpanlama testini ve yükseklik teoremini verir; yükseklik teoremi, yerel halkalar için boyutun sonlu olduğunu verir. Asaldan kaçınma ile yükseklik teoremi karşıtı verir. Karşıttan $A[x]$'in boyutu ve, yerel sonuçla birlikte, lifler için sınır çıkar.
:::

::: check chk:kpit-fibres
1. $A = B = k[t]_{(t)}$ olsun ve $\varphi$, $t$'yi $t^2$'ye göndersin. $B/\mathfrak{m}B$'yi bulun ve @eq:kpit-fibre eşitsizliğini kontrol edin.
2. @ex:kpit-blow-up örneğinde $B$'nin $\mathfrak{m}$'nin üstünde bulunan asallarını listeleyin.
:::
