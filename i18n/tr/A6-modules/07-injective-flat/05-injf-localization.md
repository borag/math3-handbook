---
title: Modüllerin yerelleştirilmesi
source: content/A6-modules/07-injective-flat/05-injf-localization.md
source_hash: "9c566958"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Üstünde modül olan kesirler

Bu kısımda ve bir sonrakinde $R$ bir değişmeli halkadır. A4, bir tamlık bölgesinin $S^{-1}R$ kesirler halkasını kurdu. Şimdi kesirlerin üstüne bir modül koymaya izin veriyoruz. $M = \mathbb{Z}/12$ alın ve paydalar tek sayılar olsun. Bir kesir, $m \in \mathbb{Z}/12$ ve $s$ tek sayı olmak üzere $m/s$ biçimindedir. $3$ bir payda olduğu için tersinir eleman olmalıdır. Ama $\mathbb{Z}/12$ içinde $3 \cdot 4 = 0$ olduğundan $4/1$ sıfır olmalıdır. A4'ün kuralı, yani $s'm = sm'$ iken $m/s = m'/s'$ kuralı, $4/1$'i $0/1$'e eşit yapmaz ve burada geçişken bile değildir. Gerçekten $\mathbb{Z}/12$ içinde $3 \cdot 4 = 0 = 1 \cdot 0$ olduğundan $4/1 \sim 0/3$ ve $0/3 \sim 0/1$ olur. Ama $1 \cdot 4 \neq 1 \cdot 0$. Paydalardan gelen fazladan bir $u$ çarpanı bunu düzeltir.

::: definition def:injf-localized-module (Yerelleştirilmiş modül)
$R$ bir değişmeli halka, $S$ de $R$'nin bir çarpımsal kümesi ve $M$ bir $R$-modül olsun. $M \times S$ üzerinde, $S$'de bir $u$ için $u(s'm - sm') = 0$ iken $(m, s) \sim (m', s')$ yazın. **Yerelleştirilmiş modül** (localized module) $S^{-1}M$, çiftlerin $m/s$ sınıflarından oluşan kümedir ve işlemleri şöyledir:
$$ \frac{m}{s} + \frac{m'}{s'} = \frac{s'm + sm'}{ss'}, \qquad \frac{r}{t} \cdot \frac{m}{s} = \frac{rm}{ts} . $$ {#eq:injf-operations}
$R$'nin bir asal ideali $\mathfrak{p}$ için $M_{\mathfrak{p}}$, $S = R \setminus \mathfrak{p}$ olmak üzere $S^{-1}M$ demektir. $R = \mathbb{Z}$ ve bir $p$ asalı için $M_{p\mathbb{Z}}$ yerine $M_{(p)}$ yazarız.
:::

::: lean def:injf-localized-module
:::

Bu bağıntı geçişkendir. $u(s'm - sm') = 0$ ve $v(s''m' - s'm'') = 0$ ise şu eşitlik vardır:
$$ uvs'(s''m - sm'') = vs'' \cdot u(s'm - sm') + us \cdot v(s''m' - s'm'') = 0 , $$
Ayrıca $uvs' \in S$'dir. @eq:injf-operations işlemlerinin iyi tanımlı olduğunu ve bir modülün kurallarına uyduğunu gösteren kontroller de aynı türdendir. $M = R$ için bunlar $S^{-1}R$ halkasını verir ve $S^{-1}M$ bir $S^{-1}R$-modül olur. $R$ bir tamlık bölgesiyse ve $0 \notin S$ ise $u$ çarpanı sadeleştirilebilir ve $S^{-1}R$, @def:idom-ring-of-fractions içindeki kesirler halkası olur. Yani $\mathbb{Z}_{(p)}$, $p \nmid b$ olan $a/b$ kesirlerinin halkasıdır (@ex:idom-rings-of-fractions).

$\lambda: M \to S^{-1}M$, $\lambda(m) = m/1$ dönüşümü $R$-doğrusaldır. Çekirdeği, $S$'de bir $u$ için $um = 0$ olan $m$ elemanlarının kümesidir. $0 \in S$ ise $S^{-1}M = 0$ olur.

::: example ex:injf-z12 (12 modülünde tam sayıların yerelleştirmeleri)
$M = \mathbb{Z}/12$ olsun. $2$ asalında, $3$ tek sayısı $4$ ve $8$'i sıfırlar, hiçbir tek sayı da diğer elemanları sıfırlamaz. Bu yüzden $\ker \lambda = \{0, 4, 8\}$ olur. Tek sayı olan her $s$ için $st \equiv 1 \pmod 4$ olacak biçimde bir $t$ seçin. O zaman $\mathbb{Z}/12$ içinde $3(m - stm) = 3(1 - st)m = 0$ olduğundan $m/s = tm/1$ olur. Yani $\lambda$ örtendir ve $M_{(2)} \cong M/\{0, 4, 8\} \cong \mathbb{Z}/4$ olur (@fig:injf-localization). Aynı biçimde $4$, $\{0, 3, 6, 9\}$ kümesini sıfırlar ve $M_{(3)} \cong \mathbb{Z}/3$ olur. $p \geq 5$ asalı için $12$ sayısı $S = \mathbb{Z} \setminus p\mathbb{Z}$ içindedir ve $M$'yi sıfırlar, bu yüzden $M_{(p)} = 0$ olur.
:::

::: figure fig:injf-localization {fig=a6-injf-localization width=0.9}
$\mathbb{Z}/12$'den yerelleştirmelerine giden $\lambda$ dönüşümleri. (a) $\lambda: \mathbb{Z}/12 \to (\mathbb{Z}/12)_{(2)} \cong \mathbb{Z}/4$. (b) $\lambda: \mathbb{Z}/12 \to (\mathbb{Z}/12)_{(3)} \cong \mathbb{Z}/3$. Her eleman, $4$ ya da $3$ modülündeki kalanına gider. $\{0, 4, 8\}$ ve $\{0, 3, 6, 9\}$ çekirdekleri, sırasıyla $3$ ve $4$ ile sıfırlanan elemanlardır. Bu sayılar tersinir hâle gelir.
:::

## Tensör çarpımı olarak yerelleştirme

::: theorem thm:injf-localization-tensor (Yerelleştirme bir tensör çarpımıdır)
$R$ bir değişmeli halka, $S$ bir çarpımsal küme ve $M$ bir $R$-modül olsun. Bir $S^{-1}R$-modül izomorfizması vardır:
$$ S^{-1}R \otimes_R M \cong S^{-1}M, \qquad \frac{r}{s} \otimes m \mapsto \frac{rm}{s} , $$
Tersi $m/s \mapsto (1/s) \otimes m$ dönüşümüdür.
:::

::: proof
$\beta(r/s, m) = rm/s$ dönüşümü iyi tanımlıdır: $u(s'r - sr') = 0$ ise $u(s'rm - sr'm) = 0$ olur, dolayısıyla $rm/s = r'm/s'$ olur. Dönüşüm her değişkende toplamsaldır ve $a \in R$ için $\beta((r/s)a, m) = \beta(r/s, am)$ olur. @thm:tnsm-universal gereğince bu, $\varphi((r/s) \otimes m) = rm/s$ olan bir $\varphi$ homomorfizması verir.

$\psi(m/s) = (1/s) \otimes m$ olsun. $u(s'm - sm') = 0$ ise şu eşitlikler vardır:
$$ \frac1s \otimes m = \frac{us'}{uss'} \otimes m = \frac{1}{uss'} \otimes us'm = \frac{1}{uss'} \otimes usm' = \frac{1}{s'} \otimes m' , $$
Yani $\psi$ iyi tanımlıdır. $\psi$ toplamsaldır, çünkü $(1/ss') \otimes (s'm + sm') = (1/s) \otimes m + (1/s') \otimes m'$ olur. Şimdi $\varphi\psi(m/s) = m/s$ ve $\psi\varphi((r/s) \otimes m) = (1/s) \otimes rm = (r/s) \otimes m$ olur. Saf tensörler $S^{-1}R \otimes_R M$'yi üretir, bu yüzden $\psi\varphi$ birim dönüşümdür. @eq:injf-operations gereğince $\varphi$, $S^{-1}R$-doğrusaldır.
:::

::: lean thm:injf-localization-tensor
:::

Yani $S = \mathbb{Z} \setminus \{0\}$ için $\mathbb{Q} \otimes M \cong S^{-1}M$ olur ve bu, @prop:tnsm-q-torsion önermesinin bulduğu gibi $M$'nin burulmasını sıfırlar. $p \nmid m$ olmak üzere $n = p^e m$ olsun. @prop:snf-crt-split gereğince $\mathbb{Z}/n \cong \mathbb{Z}/p^e \oplus \mathbb{Z}/m$ olur. $m$ sayısı $S = \mathbb{Z} \setminus p\mathbb{Z}$ içindedir ve $\mathbb{Z}/m$'yi sıfırlar, bu yüzden $(\mathbb{Z}/m)_{(p)} = 0$ olur. Her $s \in S$, $p^e$ modülünde tersinirdir, bu yüzden $\lambda: \mathbb{Z}/p^e \to (\mathbb{Z}/p^e)_{(p)}$ birebirdir. $x/s = s^{-1}x/1$ olduğundan örtendir de. @prop:tnsm-direct-sums gereğince yerelleştirme direkt toplamları korur. Dolayısıyla şu izomorfizmalar vardır:
$$ \mathbb{Z}_{(p)} \otimes \mathbb{Z}/n \cong (\mathbb{Z}/n)_{(p)} \cong \mathbb{Z}/p^e . $$ {#eq:injf-zp-zn}
Bu, sonlu her değişmeli grubun yerelleştirmelerini değişmez çarpanlarından verir.

::: algorithm alg:injf-localize (Sonlu bir değişmeli grubu yerelleştirmek) {lean="none: the proof needs the localization of a finite cyclic group at a prime and the bookkeeping of invariant factors, which Mathlib does not have"}
Girdi: sonlu bir $A$ değişmeli grubunun $d_1 \mid d_2 \mid \dots \mid d_k$ değişmez çarpanları ve bir $p$ asalı. Çıktı: $A_{(p)}$'nin değişmez çarpanları.

1. her $i$ için: $e_i \gets$ $p$'nin $d_i$ içindeki üssü
2. $e_i > 0$ olan $p^{e_i}$ sayılarını sırayla döndürün
:::

$d_i$, $d_{i+1}$'i böldüğü için $e_i \leq e_{i+1}$ olur, dolayısıyla çıktı yine bir değişmez çarpanlar zinciridir. $A = \mathbb{Z}/6 \oplus \mathbb{Z}/60$ için yerelleştirmeler $2$'de $\mathbb{Z}/2 \oplus \mathbb{Z}/4$, $3$'te $\mathbb{Z}/3 \oplus \mathbb{Z}/3$ ve $5$'te $\mathbb{Z}/5$ olur. Mertebeleri $8$, $9$ ve $5$'tir ve çarpımları $360 = 6 \cdot 60$'tır. Genel olarak, her değişmez çarpana @prop:snf-crt-split uygulanırsa $A \cong \bigoplus_p A_{(p)}$ olur. `examples/A6/injflat` içindeki `Localize` fonksiyonu algoritmayı izler ve `TestLocalize` bu örneği test eder.

```go file=examples/A6/injflat/injflat.go region=localize
var out []int64
for _, di := range d {
    q := int64(1)
    for di%p == 0 {
        q, di = q*p, di/p
    }
    if q > 1 {
        out = append(out, q)
    }
}
```

## Yerelleştirme tamdır

::: proposition prop:injf-localization-exact (Yerelleştirme tamdır)
$R$ bir değişmeli halka ve $S$ bir çarpımsal küme olsun. Doğrusal bir $f: A \to B$ dönüşümü için $S^{-1}f(a/s) = f(a)/s$ yazın.

1. $A \xrightarrow{f} B \xrightarrow{g} C$ dizisi $B$'de tamsa $S^{-1}A \xrightarrow{S^{-1}f} S^{-1}B \xrightarrow{S^{-1}g} S^{-1}C$ dizisi $S^{-1}B$'de tamdır.
2. $S^{-1}R$ düz bir $R$-modüldür.
:::

::: proof
1. $gf = 0$ olduğundan $S^{-1}g\, S^{-1}f = 0$ olur. $S^{-1}C$ içinde $g(b)/s = 0$ olsun. O zaman $S$'de bir $u$ için $u\,g(b) = 0$ olur, yani $g(ub) = 0$ ve bir $a \in A$ için $ub = f(a)$ olur. Böylece $b/s = ub/(us) = S^{-1}f(a/(us))$ olur.

2. $f: A \to B$ birebir olsun. @thm:injf-localization-tensor ve $A \otimes S^{-1}R$'den $S^{-1}R \otimes A$'ya giden $a \otimes x \mapsto x \otimes a$ izomorfizması gereğince $f \otimes 1$ dönüşümü $S^{-1}f$ olur. 1. madde, $0 \to A \to B$ tam dizisiyle birlikte, $S^{-1}f$ dönüşümünün birebir olduğunu verir.
:::

::: lean prop:injf-localization-exact
:::

Yani $\mathbb{Z}_{(p)}$, $\mathbb{Z}[1/2]$ ve $\mathbb{Q}$ düz $\mathbb{Z}$-modüllerdir ve hiçbiri projektif değildir (@prop:injf-q-not-projective, @exr:injf-zp-not-projective). Bu, @lem:injf-finite kullanılmadan $\mathbb{Q}$'nun düz olduğunun ikinci bir ispatını verir.

::: check chk:injf-localization
1. $\lambda: \mathbb{Z}/18 \to (\mathbb{Z}/18)_{(3)}$ dönüşümünün çekirdeğini ve $(\mathbb{Z}/18)_{(3)}$ grubunu bulun.
2. $(\mathbb{Z}/2 \oplus \mathbb{Z}/36)_{(2)}$ ve $(\mathbb{Z}/2 \oplus \mathbb{Z}/36)_{(3)}$ gruplarını bulun.
3. $\mathbb{Z}[1/2] = S^{-1}\mathbb{Z}$, $S = \{1, 2, 4, 8, \dots\}$ olmak üzere $\mathbb{Z}[1/2] \otimes \mathbb{Z}/6 \cong \mathbb{Z}/3$ olduğunu gösterin.
:::
