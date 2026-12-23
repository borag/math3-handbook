---
title: "Sugiyama'nın Öklid algoritması"
source: content/D5-coding-theory/08-berlekamp-welch/05-bwd-sugiyama.md
source_hash: "3ff0ad81"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$a$ ve $b$ üzerinde Öklid algoritması, $r_i \equiv t_i b \pmod a$ olan küçük $r_i$ ve $t_i$ polinomları üretir (@prop:ffc-euclid-degrees). $a = x^{2t}$ ve $b = S$ için bu, dereceler yeterince küçük olunca, anahtar denklemin bir çözümüdür.

::: proposition prop:bwd-sugiyama-unique (Anahtar denklemin bütün çözümleri) {lean="none: rests on thm:bwd-key-equation"}
$w \le t$ olsun. @eq:bwd-key anahtar denkleminin çözümleri şu ikililerdir:
$$ (A, B) = (h\Lambda, h\Omega) , \qquad h \in \mathbb{F}_q[x] , \quad h \ne 0 , \quad \deg h \le t - w . $$
Demek ki $\deg A$'sı en küçük olan çözümler, $(\Lambda, \Omega)$'nın sabit katlarıdır.
:::

::: proof
$\deg(h\Lambda) \le t$ ve $\deg(h\Omega) < t$ olduğu için bu ikililer çözümdür. Tersine, $(A, B)$ bir çözüm olsun. O zaman $A\Omega \equiv A \Lambda S \equiv \Lambda B \pmod{x^{2t}}$'dir. $A\Omega$'nın da $\Lambda B$'nin de derecesi $t + w \le 2t$'den küçüktür, dolayısıyla $A\Omega = \Lambda B$'dir. @thm:bwd-key-equation gereğince $\Lambda$ ile $\Omega$ aralarında asaldır, dolayısıyla $\Lambda$, $A$'yı böler. $A = h\Lambda$ yazın. O zaman $B = h\Omega$ ve $\deg h = \deg A - w \le t - w$'dir.
:::

::: theorem thm:bwd-sugiyama (Sugiyama, Kasahara, Hirasawa ve Namekawa) {lean="none: rests on prop:ffc-euclid-degrees"}
$w \le t$ ve $S \ne 0$ olsun. @eq:ffc-euclid Öklid algoritmasını $r_0 = x^{2t}$ ve $r_1 = S$ üzerinde çalıştırın ve $\deg r_i < t$ olan ilk $i$ indisinde durun. O zaman bir $h \ne 0$ sabiti için $t_i = h\Lambda$ ve $r_i = h\Omega$'dır.
:::

::: proof
Dereceler $2t$'den başlayarak düşer ve son kalan 0'dır, dolayısıyla $i$ indisi vardır ve $i \ge 1$'dir. $i$'nin seçimi gereğince $\deg r_{i-1} \ge t$'dir. $\deg S < 2t$ olduğu için @prop:ffc-euclid-degrees $\deg t_i = 2t - \deg r_{i-1} \le t$ ve $t_i \ne 0$ verir. $r_i = s_i x^{2t} + t_i S$'den $t_i S \equiv r_i \pmod{x^{2t}}$ elde ederiz. Demek ki $(t_i, r_i)$ anahtar denklemin bir çözümüdür ve @prop:bwd-sugiyama-unique gereğince bir $h \ne 0$ için $t_i = h\Lambda$ ve $r_i = h\Omega$'dır.

Geriye $h$'nin sabit olduğunu göstermek kalır. $s_i x^{2t} = r_i - t_i S = h(\Omega - \Lambda S)$'dir. $\Omega - \Lambda S$ polinomu $x^{2t}$ ile bölünebilir, dolayısıyla $h$, $s_i$'yi böler. $t_i$'yi de böler. @eq:ffc-euclid gereğince $s_i t_{i-1} - s_{i-1} t_i$ polinomu bir adımdan ötekine yalnızca işaret değiştirir. $i = 1$ için $-1$'dir. Demek ki $s_i$ ile $t_i$'nin pozitif dereceli bir ortak çarpanı yoktur ve $h$ sabittir.
:::

$S = 0$ ve $w \le t$ ise @thm:bwd-pgz gereğince $w = 0$'dır ve program $(1, 0)$'ı döndürür. @fig:bwd-euclid bir çalışmayı gösterir.

::: figure fig:bwd-euclid {fig=d5-bwd-euclid width=0.95}
$t = 8$ olan $\operatorname{RS}_{32}[31, 15]$'in 6 hatalı bir kelimesi için Öklid algoritması. Koyu sütunlar $r_i$ kalanlarının dereceleri, açık renkli sütunlar $t_i$'nin dereceleridir. Algoritma, 8'deki çizginin altındaki ilk kalanda durur. Orada $\deg t_i = 6$, hataların sayısıdır.
:::

::: algorithm alg:bwd-sugiyama (Öklid algoritmasıyla yer ve değer polinomları)
1. girdi: $\deg S < 2t$ olan $S \ne 0$
2. $(r, u) \leftarrow (x^{2t}, 0)$ ve $(r', u') \leftarrow (S, 1)$
3. $\deg r' \ge t$ olduğu sürece: $r = Q r' + \rho$ bölmesini yapın ve $(r, u), (r', u')$ yerine $(r', u'), (\rho, u - Q u')$ koyun
4. ortak bir sabit çarpan farkıyla doğru olan $\Lambda = u'$ ve $\Omega = r'$ çıktısını verin
:::

Programda bir polinom, katsayılarının listesidir ve `t0`, `t1` ise $u$, $u'$ polinomlarını gösterir.

```go file=examples/D5/rsdecode/rsdecode.go region=sugiyama
r0, r1 := append(make([]int, 2*t), 1), trim(s) // x^(2t) and S(x)
t0, t1 := []int(nil), []int{1}
for len(r1) > t { // the degree of r1 is at least t
    quo, rem := c.divMod(r0, r1)
    r0, r1 = r1, rem
    t0, t1 = t1, c.subMul(t0, quo, t1)
}
```

::: example ex:bwd-sugiyama (Süregelen örnek)
$\mathbb{F}_7$ üzerinde $S = 1 + x + 2x^2 + 2x^3$ ve $t = 2$ için satırlar şunlardır:

| $i$ | $r_i$ | $t_i$ |
| --- | --- | --- |
| 0 | $x^4$ | $0$ |
| 1 | $2x^3 + 2x^2 + x + 1$ | $1$ |
| 2 | $4x^2 + 4$ | $3x + 4$ |
| 3 | $6x + 6$ | $2x^2 + 6$ |

Algoritma $i = 3$'te durur. $t_3 = 6(1 + 5x^2) = 6\Lambda$ ve $r_3 = 6(1 + x) = 6\Omega$'dır.
:::

Bölme sonucu $Q$ olan bir adım $O(t (1 + \deg Q))$ işlem gerektirir. @prop:ffc-euclid-degrees ispatı gereğince, bölme adımlarındaki $Q$'ların derecelerinin toplamı $\deg t_i \le t$'dir. Demek ki algoritma $O(t^2)$ işlem alır.

::: check chk:bwd-sugiyama
1. $w \le t$ olsun. $t = 5$ olan bir çalışmada $r_0, r_1, \dots$'in dereceleri $10, 9, 8, 7, 2$'dir. Kaç hata vardır?
2. Derecesi $t$'den küçük olan ilk kalanda durulur. Bir adım daha atarsak ne bozulur?
:::
