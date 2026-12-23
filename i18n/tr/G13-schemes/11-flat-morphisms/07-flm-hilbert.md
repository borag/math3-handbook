---
title: "Değişmeyen sayılar"
source: content/G13-schemes/11-flat-morphisms/07-flm-hilbert.md
source_hash: "e1488afd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir lifin Hilbert polinomu

$K$ bir cisim ve $Z \subseteq \mathbb{P}^n_K$, bir homojen $I$ idealiyle tanımlanan bir kapalı alt şema olsun. Büyük $m$ için $\dim_K(K[x_0, \dots, x_n]/I)_m$ sayısı bir $P_Z(m)$ polinomunun değeridir (@thm:hsam-hilbert). $I$'nın seçimine bağlı değildir (@thm:prj-saturation). Bu, $Z$'nin [[hilbert-polynomial|Hilbert polinomudur]]. Derecesi $Z$'nin boyutudur ve baş katsayısı $Z$'nin derecesini verir (@sec:bzt-degree).

Bir $Z \subseteq \mathbb{P}^n_S$ ailesi için $s$ üzerindeki lif $\mathbb{P}^n_{\kappa(s)}$'nin bir kapalı alt şemasıdır ve boyutları $K = \kappa(s)$ üzerinde sayarız.

::: proposition prop:flm-limit-hilbert (Limitin Hilbert polinomu aynıdır) {lean="none: the proof is long and is left to a later pass"}
$A$, kesirler cismi $K$ olan bir ayrık değerleme halkası olsun ve $J$ ile $J_o$, @cor:flm-limit-ideal içindeki gibi olsun. O zaman her $m \ge 0$ için şu geçerlidir:
$$ \dim_K\bigl(K[x_0, \dots, x_n]/JK[x_0, \dots, x_n]\bigr)_m = \dim_{\kappa(o)}\bigl(\kappa(o)[x_0, \dots, x_n]/J_o\bigr)_m . $$ {#eq:flm-limit-hilbert}
Demek ki $Z^\ast$'ın ve düz limitinin Hilbert polinomları aynıdır.
:::

::: proof
@eq:flm-saturation gereğince, $\pi F \in J$ ise $F \in J$'dir. Demek ki $A[x_0, \dots, x_n]/J$ burulmasızdır ve $A$ üzerinde düzdür (@prop:flt-pid). Şimdi @prop:flt-hilbert uygulanır.
:::

Herhangi bir $C$ eğrisi için bunu $A = \mathcal{O}_{C,o}$ ile kullanırız: bir yerelleştirme ne jenerik lifi ne de limiti değiştirir.

@ex:flm-cubic örneğinin burulmuş kübiği için iki taraf da $3m + 1$'dir. Düzlemdeki düğümlü kübiğin Hilbert polinomu $3m$'dir (@fig:flm-hilbert). Demek ki gömülü nokta gereklidir: eksik olan $1$'i ekler.

::: figure fig:flm-hilbert {fig=g13-flm-hilbert width=0.95}
$m$ dereceli standart tek terimlilerin, bir programla sayılan sayısı. Solda: burulmuş kübiğin ve düz limitinin değerleri aynıdır, $3m + 1$'dir; düzlem kübiğininki daha azdır. Sağda: iki aykırı doğrunun ve düz limitlerinin değerleri $m \ge 1$ için aynıdır; bir düzlemde kesişen iki doğrununki daha azdır.
:::

Genel ifadenin bir eğriye ihtiyacı yoktur.

::: theorem thm:flm-hilbert (Düz ailelerde Hilbert polinomları) {lean="none: stated here, not proved"}
$S$ bağlantılı bir yerel Noether şeması ve $Z$, $\mathbb{P}^n_S$'nin, $S$ üzerinde düz olan bir kapalı alt şeması olsun. O zaman bütün $Z_s \subseteq \mathbb{P}^n_{\kappa(s)}$ liflerinin Hilbert polinomları eşittir.
:::

Bir $A$ Noether tamlık bölgesiyle $S = \operatorname{Spec} A$ için bu, A7'nin ispatsız ifade ettiği @thm:flt-hilbert-polynomial teoreminin bir yarısıdır [@hartshorne1977, Teorem III.9.9]. Orada karşıtı da geçerlidir: Hilbert polinomları eşitse aile düzdür. Genel durum, tamlık bölgesi durumundan çıkar. $s'$, $s$'nin kapanışında ise aileyi, $s'$'nün yakınında, indirgenmiş yapısıyla bu kapanışa kısıtlarız. Demek ki polinom $S$'nin her indirgenemez bileşeni üzerinde sabittir. Bir Noether açık kümesinin sonlu sayıda bileşeni vardır, dolayısıyla polinom $S$ üzerinde yerel sabittir.

Demek ki bağlantılı bir taban üzerindeki düz bir projektif ailede liflerin boyutu ve derecesi sabittir. Eğriler için $P_Z$'nin sabit terimi de sabittir ve bu sayı cinsle ilişkilidir.

## Kesişen iki aykırı doğru

::: example ex:flm-lines (İki doğru ve bir gömülü nokta)
Uzayda $L$, $x = z = 0$ doğrusu, yani $y$-ekseni olsun. $L_t$, $x$-eksenine paralel ve $t$ yüksekliğinde olan $y = z - t = 0$ doğrusu olsun. $t \neq 0$ için kesişmezler. $t = 0$ için orijinde kesişirler. Bir $k$ cismi üzerinde, $\mathbb{P}^3$'te $w, x, y, z$ koordinatlarıyla çalışıyoruz; orada $L$, $x = z = 0$ ve $L_t$, $y = z - tw = 0$'dır. Denklemlerin çarpımları şunlardır:
$$ xy, \quad x(z - tw), \quad yz, \quad z(z - tw) . $$ {#eq:flm-lines}
$J$, bu formların $k[t][w, x, y, z]$'deki ideali olsun. @ex:flm-cubic içindeki gibi $xy$, $xz$, $yz$ ve $z^2$ için kurallar, $T$ bölüm halkasının $m \ge 1$ derecesinde $k[t]$ üzerinde şunlarla gerildiğini gösterir:
$$ w^{m - j}x^j \ (0 \le j \le m), \quad w^{m - j}y^j \ (1 \le j \le m), \quad w^{m - 1}z . $$
Bunlar $2m + 2$ tek terimlidir. $a_j, b_j, c \in k[t]$ olmak üzere $F = \sum a_jw^{m - j}x^j + \sum b_jw^{m - j}y^j + cw^{m - 1}z$'nin iki doğru üzerinde de $0$ olduğunu varsayalım. $L$ üzerinde $a_0w^m + \sum b_jw^{m - j}y^j = 0$ elde ederiz, dolayısıyla $a_0 = 0$'dır ve bütün $b_j = 0$'dır. $L_t$ üzerinde $a_0 + ct = 0$ ve $j \ge 1$ için $a_j = 0$ elde ederiz. Demek ki $F = 0$'dır. Bu yüzden $T$, $k[t]$ üzerinde serbesttir ve $J$, iki doğru üzerinde de sıfır olan bütün formların idealidir. Düz limiti şu tanımlar:
$$ J_0 = (xy,\ xz,\ yz,\ z^2) . $$ {#eq:flm-lines-limit}
İki Hilbert polinomu da $2m + 2$'dir, yani tek bir doğrunun $m + 1$ polinomunun iki katıdır.
:::

Limit, $z = 0$ düzlemindeki kesişen iki doğrudan ve orijindeki bir gömülü noktadan oluşur (@fig:flm-lines). $xy = 0$ düzlem eğrisinin polinomu $2m + 1$'dir. Limitin orijindeki bir teğet vektörü, $\operatorname{Spec} k[\varepsilon]$'dan giden, $\alpha, \beta, \gamma \in k$ olmak üzere $x = \alpha\varepsilon$, $y = \beta\varepsilon$, $z = \gamma\varepsilon$ ile verilen bir morfizmadır (@def:aff-thickening). Denklemlerin doğrusal kısmı yoktur, dolayısıyla üç sayının üçü de serbesttir. Doğruların boyunca bir araya geldiği $z$ yönü de teğettir.

::: figure fig:flm-lines {fig=g13-flm-lines width=0.95}
Solda: $L$ doğrusu ve $t$ yüksekliğindeki $L_t$ doğrusu. Sağda: $t \to 0$ için düz limit. Doğrular kesişir ve kesişim noktasındaki ok, doğruların düzleminin dışını gösteren bir teğet yöndür.
:::

## Yine patlatma

$\mathbb{A}^2_k$'nin orijinde patlatması, $u, v$, $\mathbb{P}^1$ üzerindeki koordinatlar olmak üzere, $\mathbb{A}^2_k \times \mathbb{P}^1_k$'nin $xv = yu$ kapalı alt şemasıdır. Demek ki bağlantılı $\mathbb{A}^2_k$ şeması üzerinde projektif bir ailedir. Bir $(a, b) \neq (0, 0)$ noktası üzerindeki lif tek bir $av - bu \ne 0$ doğrusal formuyla verilir ve Hilbert polinomu $1$'dir. Orijin üzerindeki lif, polinomu $m + 1$ olan $\mathbb{P}^1$'dir. Demek ki aile düz değildir.

::: check chk:flm-hilbert
1. $\mathbb{A}^1_k$ üzerindeki düz bir ailenin genel üyesi $\mathbb{P}^3$'te pürüzsüz bir koniktir. $0$ üzerindeki lif iki aykırı doğrunun birleşimi olabilir mi? $z = x^2 = 0$ çift katlı doğrusu olabilir mi?
2. $\mathbb{P}^n(k)$'nin $r$ farklı noktasının Hilbert polinomu nedir? @thm:flm-hilbert düz bir nokta ailesi için ne söyler?
3. $Z^\ast$, $t \neq 0$ olmak üzere $\mathbb{P}^2$'nin şu üç noktasından oluşsun: $(1 : 0 : 0)$, $(0 : 1 : 0)$ ve $(1 : 1 : t)$. $t \neq 0$ için üç nokta üzerinde kaç bağımsız doğrusal form sıfır olur ve düz limit üzerinde kaç tanesi sıfır olur? Bu, @eq:flm-limit-hilbert ile çelişir mi?
4. $\{(x : y), t : tx = 0\} \subseteq \mathbb{P}^1_k \times \mathbb{A}^1_k$, $t$-doğrusu üzerinde düz müdür? Liflerin Hilbert polinomlarını verin.
:::
