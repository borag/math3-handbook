---
title: Jacobson radikali
source: content/A6-modules/12-jacobson-radical/01-jrad-radical.md
source_hash: "ddc6787e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Maksimal sol idealler

$R = \mathbb{Z}/72$ ile başlayalım. İdealleri $d \mid 72$ olmak üzere $d\mathbb{Z}/72$ idealleridir ve $\mathbb{Z}/d$ bölüm halkası bir cisim olduğunda ideal maksimaldir. $72 = 2^3 \cdot 3^2$ olduğundan iki maksimal ideal vardır: $(2)$ ve $(3)$. Kesişimleri $(6)$'dır, yani $6$'nın $12$ tane katıdır (@fig:jrad-maximal). Bu elemanların her biri nilpotenttir: $6^3 = 216 = 3 \cdot 72$. Aşağıdaki tanım bu kesişimi herhangi bir halkada alır.

::: figure fig:jrad-maximal {fig=a6-jrad-maximal width=0.9}
$\mathbb{Z}/72$'nin $72$ elemanı, her biri $12$ elemanlı altı satırda gösterilmiştir. Böylece $n = 12q + c$ elemanı $c$ sütununa düşer. $(2)$ maksimal ideali çift numaralı altı sütundur, $(3)$ ise $0$, $3$, $6$ ve $9$ sütunlarıdır. Kesişimleri olan $(6)$ radikali, vurgu renginde gösterilen $0$ ve $6$ sütunlarıdır: $12$ eleman.
:::

::: definition def:jrad-jacobson-radical (Jacobson radikali)
Bir $R$ halkasının **Jacobson radikali** (Jacobson radical) $J(R)$, $R$'nin bütün maksimal sol ideallerinin kesişimidir.
:::

::: lean def:jrad-jacobson-radical
:::

$R \neq 0$ ise $R$, basit bölüm modülü $R/\mathfrak{m}$ olan devirli bir modüldür (@cor:ssm-simple-quotient). Dolayısıyla $R$'nin bir $\mathfrak{m}$ maksimal sol ideali vardır ve $J(R) \neq R$ olur. Tanım sol idealleri kullanır. Aşağıda maksimal sağ ideallerin aynı kümeyi verdiğini ve $J(R)$'nin iki yanlı bir ideal olduğunu göstereceğiz.

## Radikalin betimlemeleri

Bir $S$ sol modülü için $\operatorname{Ann}(S) = \{ r \in R : rS = 0 \}$ sıfırlayanı iki yanlı bir idealdir: $rS = 0$ ise $(ar)S = 0$ ve $(ra)S \subseteq rS = 0$ olur.

::: theorem thm:jrad-characterizations (Radikalin karakterizasyonları) {lean="none: this library has only the equivalence of conditions 1 and 3"}
Bir $R$ halkasındaki $x$ için aşağıdakiler denktir.

1. $x \in J(R)$.
2. Her basit sol $R$-modülü $S$ için $xS = 0$.
3. Her $r \in R$ için $1 - rx$ elemanının bir sol tersi vardır.
4. Her $r \in R$ için $1 - rx$ tersinir elemandır.
5. Her $r \in R$ için $1 - xr$ tersinir elemandır.

Dolayısıyla $J(R) = \bigcap_S \operatorname{Ann}(S)$ iki yanlı bir idealdir ve aynı zamanda $R$'nin maksimal sağ ideallerinin kesişimidir.
:::

::: proof
1 ⇔ 2. @prop:ssm-simple-cyclic gereğince her basit modül, $\mathfrak{m}$ maksimal bir sol ideal olmak üzere $S \cong R/\mathfrak{m}$ biçimindedir. $S$ içindeki her $s \neq 0$ için $\operatorname{Ann}(s)$ maksimal bir sol idealdir. Bu yüzden $\operatorname{Ann}(S) = \bigcap_{s \neq 0} \operatorname{Ann}(s)$ kümesi $J(R)$'yi içerir. Tersine, $R/\mathfrak{m}$ içinde $\mathfrak{m} = \operatorname{Ann}(1 + \mathfrak{m})$ olduğundan $\bigcap_S \operatorname{Ann}(S) \subseteq \bigcap_{\mathfrak{m}} \mathfrak{m} = J(R)$ olur.

1 ⇒ 3. $1 - rx$ elemanının sol tersi olmasın. O zaman $R(1 - rx) \neq R$ olur ve $R/R(1 - rx)$ devirli modülünün basit bir bölüm modülü $R/\mathfrak{m}$ vardır; burada $\mathfrak{m} \supseteq R(1 - rx)$ maksimaldir. $x \in \mathfrak{m}$ olduğundan $rx \in \mathfrak{m}$ ve $1 = (1 - rx) + rx \in \mathfrak{m}$ olur. Bu yanlıştır.

3 ⇒ 1. Maksimal bir $\mathfrak{m}$ sol ideali için $x \notin \mathfrak{m}$ olsun. O zaman $\mathfrak{m} + Rx = R$ olur, yani $m \in \mathfrak{m}$ olmak üzere $1 = m + rx$ yazılır. Şimdi $1 - rx = m$ elemanı $\mathfrak{m}$ içindedir. $y m = 1$ ise $1 \in \mathfrak{m}$ olur. Demek ki $1 - rx$ elemanının sol tersi yoktur.

3 ⇒ 4. $u = 1 - rx$ olsun ve $yu = 1$ olsun. O zaman $y = 1 + yrx = 1 - (-yr)x$ olur. $-yr$ elemanı için 3 gereğince $y$ elemanının bir $z$ sol tersi vardır. O zaman $z = z(yu) = (zy)u = u$ olur, yani $uy = zy = 1$ bulunur. Demek ki $u$ tersinir elemandır ve tersi $y$'dir. 4. koşul 3. koşulu hemen gerektirir.

4 ⇔ 5. $1 - rx$ elemanının tersi $v$ ise $1 - xr$ elemanının tersi $1 + xvr$ olur:
$$ (1 - xr)(1 + xvr) = 1 - xr + x(1 - rx)vr = 1, \qquad (1 + xvr)(1 - xr) = 1 - xr + xv(1 - rx)r = 1 . $$
Aynı formülde $x$ ve $r$ harflerinin yerini değiştirmek öbür yönü verir.

İkinci koşul, iki yanlı ideallerin kesişimi olan $J(R) = \bigcap_S \operatorname{Ann}(S)$ eşitliğini verir. Beşinci koşul sol ideallerden söz etmez. 1 ⇔ 4 denkliğini, sol idealleri $R$'nin sağ idealleri olan $R^{\mathrm{op}}$ karşıt halkasına (@def:lmod-opposite-ring) uygulayın. Bu denklik, $x$ elemanının ancak ve ancak 5. koşul sağlanıyorsa her maksimal sağ idealin içinde olduğunu söyler.
:::

$\mathbb{Z}/72$ içinde basit modüller $\mathbb{Z}/2$ ve $\mathbb{Z}/3$'tür ve $x$ elemanı ikisini de ancak ve ancak $6 \mid x$ ise sıfırlar. 4. koşul, maksimal ideallerin listesini gerektirmeyen bir test verir. $\mathbb{Z}$ içinde $x = 2$ elemanı bu testi geçemez, çünkü $1 - 2 \cdot 2 = -3$ tersinir değildir.

## Tersinir elemanlar ve nilpotent elemanlar

::: proposition prop:jrad-unit-criterion (Radikal modülünde tersinir elemanlar) {lean="none: this library has not stated the test in the quotient by the radical yet"}
$R$ bir halka olsun.

1. $x \in R$ nilpotent ise $1 - x$ tersinir elemandır.
2. Bir $u \in R$ elemanı ancak ve ancak $R/J(R)$ içindeki $\bar u$ görüntüsü tersinir ise tersinirdir.
:::

::: proof
1. $x^m = 0$ ise $(1 - x)(1 + x + \dots + x^{m-1}) = 1 - x^m = 1$ olur ve çarpanlar ters sırada alınınca da aynısı geçerlidir.

2. Bir halka dönüşümü tersinir elemanları tersinir elemanlara götürür. Tersine, $\bar u \bar v = \bar v \bar u = 1$ olsun. O zaman $j, j' \in J(R)$ olmak üzere $uv = 1 - j$ ve $vu = 1 - j'$ olur. @thm:jrad-characterizations gereğince $uv$ ve $vu$ tersinirdir. Dolayısıyla $u$ elemanının bir sağ tersi $v(uv)^{-1}$ ve bir sol tersi $(vu)^{-1}v$ vardır; yani $u$ tersinirdir.
:::

$\mathbb{Z}/72$ içinde $6^3 = 0$ olduğundan $1 + 6$ elemanının tersi $1 - 6 + 36 = 31$'dir. Kontrol edin: $7 \cdot 31 = 217 = 3 \cdot 72 + 1$.

::: proposition prop:jrad-quotient (Bir bölüm halkasının radikali)
$f : R \to R'$ örten bir halka homomorfizması olsun. O zaman $f(J(R)) \subseteq J(R')$ olur. $I$, $I \subseteq J(R)$ olan iki yanlı bir ideal ise $J(R/I) = J(R)/I$ olur. Özel olarak $J(R/J(R)) = 0$'dır.
:::

::: proof
$\mathfrak{m}'$, $R'$'nün maksimal bir sol ideali ise $R/f^{-1}(\mathfrak{m}') \cong R'/\mathfrak{m}'$ basittir, dolayısıyla $f^{-1}(\mathfrak{m}')$ maksimal bir sol idealdir. Bu ideal $J(R)$'yi içerir, yani $f(J(R)) \subseteq \mathfrak{m}'$ olur. İkinci ifade için, $R/I$'nın maksimal sol idealleri, $R$ içinde maksimal olan $\mathfrak{m}$ sol idealleri için $\mathfrak{m}/I$ biçimindeki sol ideallerdir (@thm:modh-isomorphism-theorems). Her $\mathfrak{m}$ ideali $I$'yı içerir, dolayısıyla $\mathfrak{m}/I$ ideallerinin kesişimi $J(R)/I$ olur.
:::

::: lean prop:jrad-quotient
:::

::: check chk:jrad-radical
1. $\mathbb{Z}/12$'nin maksimal ideallerinden $J(\mathbb{Z}/12)$'yi bulun.
2. $\mathbb{Z}/72$ içinde $1 + 12$ elemanının tersini geometrik seriyle bulun.
3. $3 \notin J(\mathbb{Z})$ olduğunu göstermek için @thm:jrad-characterizations teoreminin 4. koşulunu kullanın.
:::
