---
title: "Simetrik bir tablo"
source: content/G14-cohomology-of-schemes/03-projective-space/01-cpsp-opening.md
source_hash: "a733c40a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Projektif doğru

$k$ bir cisim olsun. Bölüm 2, her $H^i(\mathbb{P}^1_k, \mathcal{O}(m))$ grubu için tek terimlilerden oluşan bir taban buldu (@ex:cech-line). $k$ üzerindeki bir $X$ şeması üzerindeki bir $\mathcal{F}$ demeti için $h^i(\mathcal{F}) = \dim_k H^i(X, \mathcal{F})$ olmak üzere boyutlar şunlardır:

| $m$ | $-5$ | $-4$ | $-3$ | $-2$ | $-1$ | $0$ | $1$ | $2$ | $3$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $h^0(\mathcal{O}(m))$ | $0$ | $0$ | $0$ | $0$ | $0$ | $1$ | $2$ | $3$ | $4$ |
| $h^1(\mathcal{O}(m))$ | $4$ | $3$ | $2$ | $1$ | $0$ | $0$ | $0$ | $0$ | $0$ |

Birinci satırı soldan sağa, ikinci satırı sağdan sola okuyun: ikisi aynı listedir. Simetri noktası, iki sayının da $0$ olduğu $m = -1$'dir (@fig:cpsp-line). Demek ki
$$ h^1(\mathcal{O}(m)) = h^0(\mathcal{O}(-2 - m)) \qquad \text{bütün değerler için: } m \in \mathbb{Z} . $$ {#eq:cpsp-line-symmetry}

::: figure fig:cpsp-line {fig=g14-cpsp-line width=0.9}
$\mathbb{P}^1$ için tablo. Dolu noktalar $h^0(\mathcal{O}(m))$, halkalar $h^1(\mathcal{O}(m))$'dir. $m \mapsto -2 - m$ dönüşümü, $m = -1$'deki kesikli doğruya göre yansımadır. Dolu noktalar ile halkaların yerini değiştirir.
:::

Nedenini tek terimliler gösterir. $H^0(\mathcal{O}(m))$ uzayının tabanı, $a, b \geq 0$ ve $a + b = m$ olan $x_0^ax_1^b$'lerdir. $H^1(\mathcal{O}(m'))$ uzayının tabanı, $a', b' \leq -1$ ve $a' + b' = m'$ olan $x_0^{a'}x_1^{b'}$'lerdir. Şu dönüşüm,
$$ x_0^ax_1^b \mapsto x_0^{-1-a}x_1^{-1-b} $$ {#eq:cpsp-flip}
$m' = -2 - m$ için birinci tabandan ikincisine gider ve iki kez uygulanınca başlangıcı geri verir. $m = 2$ için $x_0^2, x_0x_1, x_1^2$'yi sırasıyla şunlara gönderir:
$$ \frac{1}{x_0^3x_1} , \qquad \frac{1}{x_0^2x_1^2} , \qquad \frac{1}{x_0x_1^3} , $$
Bunlar $H^1(\mathcal{O}(-4))$'ün tabanıdır. Bir tek terimlinin görüntüsüyle çarpımı her zaman $\frac{1}{x_0x_1}$, yani $H^1(\mathcal{O}(-2))$'nin biricik taban elemanıdır. Bu, @ex:cech-pairing örneğinin çarpımıdır.

## Projektif düzlem

$\mathbb{P}^2$ için tablo nedir? Üç $U_i = \{x_i \neq 0\}$ kümesi düzlemi örter. Demek ki bir, iki ve üç küme için kozincirler vardır ve $H^0$, $H^1$ ve $H^2$ grupları bulunabilir, ama daha yüksek dereceli gruplar bulunamaz (@cor:cech-bound).

Derecesi $2$ olan bir kozincir, $U_0 \cap U_1 \cap U_2$ üzerinde bir kesittir; bu, herhangi üsleri olan ve $a + b + c = m$'yi sağlayan $x_0^ax_1^bx_2^c$ tek terimlilerinin bir toplamıdır. Bir kosınır, her $U_i \cap U_j$ üzerinde bir tane olmak üzere, üç kesitin toplamıdır. Orada bir tek terimlide yalnızca $x_i$ ve $x_j$'nin üsleri negatif olabilir. Demek ki üç üssü de negatif olan tek terimliler, hiçbir kosınırda bulunmayanlardır ve $H^2(\mathcal{O}(m))$'nin tabanı şudur:
$$ x_0^ax_1^bx_2^c , \qquad a, b, c \leq -1 , \quad a + b + c = m . $$
$m = -3$ için böyle $1$ tek terimli vardır. $m = -4$ için $3$, $m = -5$ için $6$ tane vardır. Her değişkende $x^a \mapsto x^{-1-a}$ dönüşümü, derecesi $m$ olan formları $-3 - m$'nin bu tabanına gönderir. Demek ki $m \mapsto -3 - m$ simetrisi $h^0$ ile $h^2$'nin yerini değiştirir.

Geriye $H^1$ kalır. Karışık bir tek terimliye, $m = -1$ derecesindeki $\frac{x_0x_1}{x_2^3}$'e bakın. Yalnızca $x_2$'nin üssü negatiftir. Demek ki bu tek terimli $U_2$ üzerinde, $U_0 \cap U_2$ üzerinde, $U_1 \cap U_2$ üzerinde ve $U_0 \cap U_1 \cap U_2$ üzerinde bir kesittir, başka hiçbir küme üzerinde değildir. Onun katlarından oluşan bir $1$-kozincir $(c_{01}, c_{02}, c_{12}) = (0, c_{02}, c_{12})$'dir. $c_{12} - c_{02} + c_{01} = 0$ ise, yani $c_{12} = c_{02}$ ise bir koçevrimdir. O zaman $(0, 0, c_{02})$ $0$-kozincirinin kosınırıdır. Demek ki bu tek terimli $H^1$'de hiçbir şey vermez.

Geriye bunu bütün tek terimliler için, bütün $n$'ler için ve bütün halkalar için yapmak kalır. O zaman tablonun hangi kısmının projektif doğruya özgü bir rastlantı, hangi kısmının bir yasa olduğunu biliriz: her formun dual bir eşi vardır.

::: check chk:cpsp-opening

1. @eq:cpsp-flip altında $H^1(\mathbb{P}^1, \mathcal{O}(-5))$'in hangi tek terimlisi $x_0^3$'e aittir? $x_0x_1^2$'nin eşi nedir?
2. $H^1 = 0$'ın her zaman geçerli olduğuna inanırsak, hangi $m$'ler için bütün $H^i(\mathbb{P}^2, \mathcal{O}(m))$ grupları $0$'a eşittir?
3. $\frac{x_1^2}{x_0x_2}$, $\mathbb{P}^2$'nin yedi $U_i$, $U_i \cap U_j$ ve $U_0 \cap U_1 \cap U_2$ kümesinden hangileri üzerinde $\mathcal{O}$'nun bir kesitidir? Onun katlarıyla hangi $1$-kozincirleri ve hangi $2$-kozincirleri kurabilirsiniz? Bu $2$-kozincirlerin her biri bir kosınır mıdır?
:::
