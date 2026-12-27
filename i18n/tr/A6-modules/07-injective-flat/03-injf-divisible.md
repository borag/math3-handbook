---
title: Bölünebilir gruplar
source: content/A6-modules/07-injective-flat/03-injf-divisible.md
source_hash: "f8ac78fa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Prüfer grupları

$\mathbb{Q}/\mathbb{Z}$ grubunu $\mathbb{R}/\mathbb{Z}$ çemberinin rasyonel noktaları olarak düşünün. Böylece $x \mapsto e^{2\pi i x}$ dönüşümü onu $\mathbb{C}$ içindeki birim kökler grubunun üzerine gönderir. $a/b$ en sade biçimdeyken $a/b + \mathbb{Z}$ elemanının mertebesi $b$'dir. Karışıklık olmayacaksa $a/b + \mathbb{Z}$ yerine $a/b$ yazarız. Mertebesi $1$, $2$, $4$ ve $8$ olan elemanlar $0$, $1/2$, $1/4$, $3/4$, $1/8$, $3/8$, $5/8$ ve $7/8$'dir. İki katını almak $3/8$'i $3/4$'e, sonra $1/2$'ye, sonra $0$'a gönderir (@fig:injf-prufer).

::: definition def:injf-prufer-group (Prüfer grubu)
$p$ bir asal sayı olsun. **Prüfer grubu** (Prüfer group) $\mathbb{Z}(p^\infty)$, $\mathbb{Q}/\mathbb{Z}$ grubunun, mertebesi $p$'nin bir kuvveti olan elemanlardan oluşan alt grubudur:
$$ \mathbb{Z}(p^\infty) = \{ a/p^k + \mathbb{Z} : a \in \mathbb{Z},\ k \geq 0 \} . $$
$k \geq 0$ için $H_k$, $1/p^k$ tarafından üretilen alt grup olsun.
:::

::: lean def:injf-prufer-group
:::

::: proposition prop:injf-prufer (Prüfer grupları) {lean="none: this library has stated only that the group is divisible, not the list of its subgroups"}
$p$ bir asal sayı olsun.

1. $\mathbb{Z}(p^\infty)$ bölünebilirdir, dolayısıyla injektif bir $\mathbb{Z}$-modülüdür.
2. $H_k \cong \mathbb{Z}/p^k$ ve $\mathbb{Z}(p^\infty)$'nin, kendisinden başka alt grupları $H_k$'lerdir. Bunlar $0 = H_0 \subset H_1 \subset H_2 \subset \cdots$ zincirini oluşturur.
3. $\mathbb{Q}/\mathbb{Z} = \bigoplus_p \mathbb{Z}(p^\infty)$ olur; toplam bütün $p$ asallarının üzerindendir.
:::

::: proof
1. $x = a/p^k$ ve $n = p^j m$ olsun, $p \nmid m$. $m$ ile $p^{k+j}$ aralarında asal olduğundan $mm' \equiv 1 \pmod{p^{k+j}}$ olacak bir $m'$ vardır. $y = m'a/p^{k+j}$ alalım. O zaman $ny = mm'a/p^k$ olur ve $p^{k+j}$, $mm' - 1$'i böldüğü için $ny - x = (mm' - 1)a/p^k$ bir tam sayıdır. Demek ki $\mathbb{Q}/\mathbb{Z}$ içinde $ny = x$ ve @thm:injf-pid-divisible injektifliği verir.

2. $1/p^k$ elemanının mertebesi $p^k$'dir, dolayısıyla $H_k \cong \mathbb{Z}/p^k$ olur. $H$ bir alt grup olsun ve $p \nmid a$ olacak biçimde $a/p^k \in H$ olsun. $ab \equiv 1 \pmod{p^k}$ olan bir $b$ seçin. O zaman $\mathbb{Q}/\mathbb{Z}$ içinde $b \cdot a/p^k = 1/p^k$ olur, yani $H_k \subseteq H$. $H$'nin sıfırdan farklı her elemanı bir $k$ için bu biçimdedir. Dolayısıyla $H$, içerdiği $H_k$'lerin birleşimidir. Bu $k$ değerlerinin bir en büyüğü $K$ varsa $H = H_K$ olur. Yoksa $H = \mathbb{Z}(p^\infty)$ olur.

3. $x = a/n$ ve $n = p_1^{e_1} \cdots p_s^{e_s}$ olsun. $n/p_i^{e_i}$ sayılarının en büyük ortak böleni $1$'dir, dolayısıyla bazı $c_i$ tam sayıları için $\sum_i c_i n/p_i^{e_i} = 1$ olur. O zaman $a/n = \sum_i c_i a/p_i^{e_i}$ olur; bu, $\mathbb{Z}(p_i^\infty)$ gruplarının elemanlarının bir toplamıdır. Yani bu gruplar $\mathbb{Q}/\mathbb{Z}$'yi üretir. Farklı $p_i$ asalları için, mertebesi $p_i^{f_i}$ olan $x_i \in \mathbb{Z}(p_i^\infty)$ elemanlarıyla $x_1 + \dots + x_s = 0$ olsun. $N = p_2^{f_2} \cdots p_s^{f_s}$ ile çarpın. Bu $N x_1 = 0$ verir. $x_1$'in mertebesi $N$'yi ve $p_1^{f_1}$'i böler, dolayısıyla $1$'dir ve $x_1 = 0$ olur. Aynı biçimde her $x_i = 0$ olur, yani toplam direkttir.
:::

::: figure fig:injf-prufer {fig=a6-injf-prufer width=0.75}
$\mathbb{R}/\mathbb{Z}$ çemberi üzerinde $\mathbb{Z}(2^\infty)$ Prüfer grubu. Mertebeleri sırasıyla $2$'yi, $4$'ü ve $8$'i bölen $H_1$, $H_2$ ve $H_3$ noktaları üç çember üzerinde çizilmiştir; dış çember $H_3$ içindir. İki katını almak $H_{k+1}$'i $H_k$ üzerine, iki noktayı bir noktaya gönderir. Oklar $3/8 \mapsto 3/4 \mapsto 1/2 \mapsto 0$ yolunu izler.
:::

Demek ki $\mathbb{Z}(p^\infty)$, @fig:injf-prufer içindeki $\mathbb{Z}/p \subset \mathbb{Z}/p^2 \subset \cdots$ devirli gruplar zincirinin birleşimidir. Sonlu üreteçli değildir, çünkü sonlu bir eleman kümesi bir $H_k$'nin içinde yer alır. 1. maddenin ispatı bir algoritmadır.

::: algorithm alg:injf-prufer (Prüfer grubunda bölme) {lean="none: the proof needs the subgroups of the Prüfer group, which are not in Lean yet"}
Girdi: bir $p$ asalı, $\mathbb{Z}(p^\infty)$ içinde bir $x = a/p^k$ elemanı ve $n \geq 1$. Çıktı: $ny = x$ olan bütün $y \in \mathbb{Z}(p^\infty)$ elemanları.

1. $p \nmid m$ olacak biçimde $n = p^j m$ yazın
2. $m' \gets$ $m$'nin $p^{k+j}$ modülünde tersi
3. $y_0 \gets m'a/p^{k+j}$
4. $i = 0, 1, \dots, p^j - 1$ için $y_0 + i/p^j$ değerlerini, her birini $1$ modülünde indirgeyerek döndürün
:::

Birinci maddenin ispatı $ny_0 = x$ olduğunu gösterir. Diğer çözümler $y_0$'dan, $\mathbb{Z}(p^\infty)$ içinde $ny = 0$ denkleminin çözümleri kadar farklıdır. Mertebesi $p^l$ olan bir elemanda $ny = 0$ ancak ve ancak $p^l$, $n$'yi bölüyorsa, yani $l \leq j$ ise sağlanır. Dolayısıyla bu çözümler $H_j$'nin $p^j$ elemanıdır. $\mathbb{Z}(2^\infty)$ içinde $4y = 1/2$ için $j = 2$ ve $m = 1$ olur, çözümler $1/8$, $3/8$, $5/8$ ve $7/8$'dir (@fig:injf-divisible). $6y = 1/4$ için $j = 1$, $m = 3$ ve $m' = 3$'tür, çünkü $9 \equiv 1 \pmod 8$. Çözümler $3/8$ ve $7/8$'dir. $\mathbb{Q}/\mathbb{Z}$ içinde aynı denklemin $(1 + 4t)/24$, $t = 0, \dots, 5$ biçiminde altı çözümü vardır ve bunlardan mertebesi $2$'nin bir kuvveti olan ikisi $3/8$ ve $7/8$'dir. `examples/A6/injflat` içindeki `Divide` fonksiyonu algoritmayı izler ve `TestDivide` testi bu çözümleri kontrol eder.

```go file=examples/A6/injflat/injflat.go region=divide
j, m := int64(0), n
for m%p == 0 {
    j, m = j+1, m/p
}
pk, pj := power(p, k), power(p, j)
mod := pk * pj
y0 := inverse(m, mod) * (a % mod) % mod
var ys []Frac
for i := int64(0); i < pj; i++ {
    ys = append(ys, NewFrac(y0+i*pk, mod))
}
```

::: figure fig:injf-divisible {fig=a6-injf-divisible width=0.6}
$\mathbb{Q}/\mathbb{Z}$ içinde $4$'e bölme. $4y = 1/2$ denkleminin dörtte bir tur arayla duran dört çözümü vardır: $1/8$, $3/8$, $5/8$ ve $7/8$. $4$ ile çarpmak her birini çember üzerinde dört kat uzağa götürür ve her biri $1/2$ üzerine düşer.
:::

Her bölünebilir grup, $\mathbb{Q}$'nun ve Prüfer gruplarının kopyalarının direkt toplamıdır ve her birinin kopya sayısı grup tarafından belirlenir [@rotman1995, Bölüm 10]. Bunu kullanmıyoruz ve @exr:injf-baer1940 bunu ispatlar.

## Her modül bir injektif modülün içinde yer alır

$\mathbb{Z}/n$ grubu, $1 \mapsto 1/n$ ile bölünebilir $\mathbb{Q}/\mathbb{Z}$ grubunun içinde yer alır ve $\mathbb{Z}$, $\mathbb{Q}$'nun içinde yer alır. Dolayısıyla her sonlu üreteçli değişmeli grup, bölünebilir ve bu yüzden injektif olan $\mathbb{Q}^r \oplus (\mathbb{Q}/\mathbb{Z})^s$ grubunun içinde yer alır. $\mathbb{Q}/\mathbb{Z}$'ye giden dönüşümler bunu her modül için yapar.

::: definition def:injf-character-module (Karakter modülü)
$R$ bir halka ve $M$ bir sol $R$-modül olsun. $M$'nin **karakter modülü** (character module) şu değişmeli gruptur:
$$ M^+ = \operatorname{Hom}_{\mathbb{Z}}(M, \mathbb{Q}/\mathbb{Z}) , $$
Bu grup, $(\varphi r)(m) = \varphi(rm)$ ile bir sağ $R$-modüldür. $u: M \to N$ doğrusal dönüşümü için $u^+: N^+ \to M^+$ dönüşümü $\varphi \mapsto \varphi u$'dur. Bir sağ $R$-modülünün karakter modülü de aynı biçimde bir sol $R$-modülüdür.
:::

::: lean def:injf-character-module
:::

Sonlu bir değişmeli $A$ grubu için $A^+ \cong A$ olur (@exr:hadj-pontryagin) ve $\varphi \mapsto \varphi(1)$ ile $\mathbb{Z}^+ \cong \mathbb{Q}/\mathbb{Z}$ olur.

::: proposition prop:injf-character (Karakterler elemanları ayırır)
$M$ bir sol $R$-modül olsun.

1. $M$'nin sıfırdan farklı her $m$ elemanı için $\varphi(m) \neq 0$ olan bir $\varphi \in M^+$ vardır.
2. $u: M \to N$ doğrusal dönüşümü ancak ve ancak $u^+: N^+ \to M^+$ örten ise birebirdir.
:::

::: proof
1. $\mathbb{Z}m$ alt grubu $\mathbb{Z}$'ye ya da $n \geq 2$ olmak üzere $\mathbb{Z}/n$'ye izomorftur. İlk durumda $\varphi_0(km) = k/2$, ikinci durumda $\varphi_0(km) = k/n$ olsun. Bu, $\varphi_0(m) \neq 0$ olan, iyi tanımlı bir $\mathbb{Z}m \to \mathbb{Q}/\mathbb{Z}$ homomorfizmasıdır. $\mathbb{Q}/\mathbb{Z}$ injektif olduğundan $\varphi_0$, bir $\varphi: M \to \mathbb{Q}/\mathbb{Z}$ dönüşümüne genişletilir.

2. $u$ birebir ise, $\mathbb{Q}/\mathbb{Z}$ injektif olduğu için her $\varphi: M \to \mathbb{Q}/\mathbb{Z}$ bir $\psi$ ile $\psi u$ biçimindedir. Yani $u^+$ örtendir. $m \neq 0$ için $u(m) = 0$ ise 1. maddedeki gibi bir $\varphi$ alın. Her $\psi u$ dönüşümü $m$'de $0$'dır, dolayısıyla $\varphi$, $\psi u$ biçiminde değildir.
:::

::: lean prop:injf-character
:::

::: theorem thm:injf-enough-injectives (Yeterince injektif modül)
$R$ bir halka olsun.

1. Her bölünebilir $D$ grubu için $\operatorname{Hom}_{\mathbb{Z}}(R, D)$ grubu, $(rg)(s) = g(sr)$ ile injektif bir sol $R$-modülüdür.
2. Her sol $R$-modül $M$, injektif bir sol $R$-modülünün alt modülüdür.
:::

::: proof
1. $i: A \to B$ birebir ve $f: A \to \operatorname{Hom}_{\mathbb{Z}}(R, D)$ doğrusal olsun. $f_0(a) = f(a)(1)$ dönüşümü bir $A \to D$ homomorfizmasıdır. $D$ injektif bir $\mathbb{Z}$-modülü olduğundan bir $g_0: B \to D$ homomorfizması için $f_0 = g_0 i$ olur. $g(b)(s) = g_0(sb)$ alın. O zaman $g(rb)(s) = g_0(srb) = g(b)(sr) = (r\,g(b))(s)$ olur, yani $g$ doğrusaldır. $a \in A$ için $g(i(a))(s) = g_0(i(sa)) = f(sa)(1) = (s f(a))(1) = f(a)(s)$ olur, dolayısıyla $gi = f$.

2. $D = \prod_{\varphi \in M^+} \mathbb{Q}/\mathbb{Z}$ olsun; bu, $M$'nin her karakteri için bir tane olmak üzere $\mathbb{Q}/\mathbb{Z}$ kopyalarının çarpımıdır. Her koordinatta bölebildiğimiz için bölünebilirdir. $j: M \to D$, $j(m) = (\varphi(m))_\varphi$ homomorfizması, @prop:injf-character önermesinin 1. maddesi gereğince birebirdir. $J(m)$, $\operatorname{Hom}_{\mathbb{Z}}(R, D)$ içinde $s \mapsto j(sm)$ dönüşümü olsun. O zaman $J(rm)(s) = j(srm) = (r J(m))(s)$ olur, yani $J$ doğrusaldır ve $J(m)(1) = j(m)$ olduğundan $J$ birebirdir. 1. madde gereğince $J$, $M$'yi injektif bir modülün içine yerleştirir.
:::

::: lean thm:injf-enough-injectives
:::

Birinci madde, $R$'nin bir $(\mathbb{Z}, R)$-çift modül olarak alındığı @thm:hadj-adjunction eşlenikliğidir: $A \to \operatorname{Hom}_{\mathbb{Z}}(R, D)$ dönüşümleri, $R \otimes_R A \cong A \to D$ dönüşümleriyle eşleşir ve ispat ikinci türü genişletir. $D = \mathbb{Q}/\mathbb{Z}$ için $\operatorname{Hom}_{\mathbb{Z}}(R, D)$ modülü, $R$'nin bir sağ $R$-modülü olarak karakter modülüdür. $R = \mathbb{Z}$ için $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}, D) \cong D$ olur ve ispat $M$'yi $\mathbb{Q}/\mathbb{Z}$ kopyalarının bir çarpımının içine yerleştirir. $M = \mathbb{Z}/n$ için bir karakter yeter: $1 \mapsto 1/n$ dönüşümü birebirdir.

::: check chk:injf-divisible
1. $\mathbb{Z}(3^\infty)$ içinde $H_2$'nin elemanlarını listeleyin ve $\mathbb{Z}(3^\infty)$ içinde $3y = 1/3$ denklemini çözün.
2. $1/12$'yi, $\mathbb{Z}(2^\infty)$'nin bir elemanı ile $\mathbb{Z}(3^\infty)$'nin bir elemanının toplamı olarak yazın.
3. $\mathbb{Z} \oplus \mathbb{Z}/6$ grubunun, $\varphi(0, 3) \neq 0$ olan bir $\varphi$ karakterini bulun.
:::
