---
title: "Yapı teoremi"
source: content/A7-commutative-algebra/03-noetherian-artinian/06-nart-structure.md
source_hash: "c7242f70"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Z}/12 \cong \mathbb{Z}/4 \times \mathbb{Z}/3$ olur ve her çarpanın yalnız bir asal ideali vardır. Her Artin halkası bu biçimde ayrılır. Çarpanlar, Bölüm 2'nin, spektrumun noktalarındaki yerel halkalarıdır.

::: theorem thm:nart-structure (Artin halkaları için yapı teoremi)
$A$, maksimal idealleri $\mathfrak{m}_1, \dots, \mathfrak{m}_r$ olan bir Artin halkası olsun. O zaman
$$ A \longrightarrow A_{\mathfrak{m}_1} \times A_{\mathfrak{m}_2} \times \dots \times A_{\mathfrak{m}_r} $$ {#eq:nart-structure}
doğal dönüşümü bir izomorfizmadır ve her $A_{\mathfrak{m}_i}$ bir yerel Artin halkasıdır. $B_j$'ler yerel Artin halkaları olmak üzere $A \cong B_1 \times \dots \times B_s$ ise $s = r$ olur ve yeniden numaralandırmadan sonra $B_i \cong A_{\mathfrak{m}_i}$ olur.
:::

::: lean thm:nart-structure
:::

Bu teoreme **Artin halkaları için yapı teoremi** (structure theorem for Artinian rings) denir. Burada birinci iddianın ispatını veriyoruz; teklik @exr:nart-structure-unique alıştırmasıdır.

::: proof
@cor:nart-artinian-radical gereğince bir $N$ için $(\mathfrak{m}_1 \cdots \mathfrak{m}_r)^N = 0$, dolayısıyla $\mathfrak{m}_1^N \mathfrak{m}_2^N \cdots \mathfrak{m}_r^N = 0$ olur. Farklı maksimal idealler aralarında asaldır, kuvvetleri de öyledir (A4, @lem:rcrt-coprime-product). Çin kalan teoremi (A4, @thm:rcrt-crt) şunu verir:
$$ A \cong A/\mathfrak{m}_1^N \times \dots \times A/\mathfrak{m}_r^N . $$
$A/\mathfrak{m}_i^N$'nin bir asalı, $A$'nın $\mathfrak{m}_i^N$'yi, dolayısıyla $\mathfrak{m}_i$'yi içeren bir asalından gelir. Demek ki $A/\mathfrak{m}_i^N$'nin yalnız bir asalı, $\mathfrak{m}_i/\mathfrak{m}_i^N$ vardır; bu halka yereldir ve $A$'nın bir bölüm halkası olarak Artin halkasıdır.

Geriye $A/\mathfrak{m}_i^N$'yi $A_{\mathfrak{m}_i}$ ile özdeşleştirmek kalır. $\mathfrak{m}_i$'de yerelleştirme sonlu çarpımlarla değişmelidir. $j \neq i$ için $s \notin \mathfrak{m}_i$ olan bir $s \in \mathfrak{m}_j^N$ seçin. Bu $s$, $A/\mathfrak{m}_j^N$ üzerinde $0$ olarak etki eder ve $\mathfrak{m}_i$'de tersinir hâle gelir, dolayısıyla $(A/\mathfrak{m}_j^N)_{\mathfrak{m}_i} = 0$ olur. $A/\mathfrak{m}_i^N$ yerel halkasında $\mathfrak{m}_i$'nin dışındaki her eleman zaten tersinirdir, dolayısıyla $(A/\mathfrak{m}_i^N)_{\mathfrak{m}_i} = A/\mathfrak{m}_i^N$ olur. Böylece $A_{\mathfrak{m}_i} \cong A/\mathfrak{m}_i^N$ olur. $A \to A_{\mathfrak{m}_i} \cong A/\mathfrak{m}_i^N$ bileşkesi $a$'yı sınıfına gönderir, dolayısıyla bölüm dönüşümüdür. Demek ki @eq:nart-structure dönüşümü yukarıdaki izomorfizmadır.
:::

Tersine, @prop:nart-stability önermesinin 4. maddesindeki argüman azalan zincirlerle uygulandığında, Artin halkalarının sonlu bir çarpımı Artin halkasıdır. Demek ki Artin halkaları tam olarak yerel Artin halkalarının sonlu çarpımlarıdır.

## İdempotentler

Bir yerel halkanın yalnızca $0$ ve $1$ idempotentleri vardır. $e^2 = e$ ise $e(1 - e) = 0$ olur ve $e$ ile $1 - e$ maksimal idealin içinde birlikte bulunmaz, çünkü toplamları $1$'dir. Bunlardan biri tersinirdir, dolayısıyla öteki $0$'dır. Demek ki $\prod_{i = 1}^r A_{\mathfrak{m}_i}$'nin idempotentleri, sıfırlardan ve birlerden oluşan $2^r$ sıralı $r$'lidir. Bu, @prop:prsp-idempotents ile uyuşur: spektrum $r$ noktalı ve ayrıktır, hepsi hem açık hem kapalı olan $2^r$ alt kümesi vardır.

::: example ex:nart-z360 ($\mathbb{Z}/360$'ın idempotentleri)
Burada $360 = 8 \cdot 9 \cdot 5$ ve $\mathbb{Z}/360 \cong \mathbb{Z}/8 \times \mathbb{Z}/9 \times \mathbb{Z}/5$ olur. $\mathbb{Z}/8$'de $1$, öteki çarpanlarda $0$ olan idempotent $225$'tir. Gerçekten $225 = 28 \cdot 8 + 1$ ve $225 = 45 \cdot 5 = 25 \cdot 9$ olur. Aynı şekilde $280$, $\mathbb{Z}/9$'a, $216$ ise $\mathbb{Z}/5$'e aittir. Bunların toplamları öteki beş idempotenti, yani $0$, $145$, $81$, $136$, $1$'i verir (@fig:nart-structure).
:::

::: figure fig:nart-structure {fig=a7-nart-structure width=0.7}
Bir küpün köşeleri olarak $\mathbb{Z}/360$'ın sekiz idempotenti. $0$'daki üç ayrıt; $\mathbb{Z}/8$, $\mathbb{Z}/9$ ve $\mathbb{Z}/5$ çarpanlarının idempotentleri olan $225$, $280$ ve $216$'ya gider. Her köşe, kendisinin $1$ olduğu çarpanların idempotentlerinin $360$ modülünde alınan toplamıdır.
:::

::: algorithm alg:nart-split-zn ($\mathbb{Z}/n$'nin yerel çarpanları)
Girdi: $n \ge 2$. Çıktı: her $p \mid n$ asalı için, $n$'yi tam olarak bölen $q = p^e$ asal kuvveti ve $\mathbb{Z}/q$ çarpanının idempotenti.

1. $n$'yi $q_1, \dots, q_r$ asal kuvvetlerine ayırın.
2. Her $q = q_i$ için $m = n/q$ alın ve $mu \equiv 1 \pmod q$ olan $u$'yu Öklid algoritmasıyla bulun.
3. İdempotent $e = mu \bmod n$'dir. Bu, $q$ modülünde $1$ ve $m$ modülünde $0$'dır.
4. $\mathbb{Z}/n$'nin $2^r$ idempotenti, $\{e_1, \dots, e_r\}$'nin alt kümelerinin toplamlarıdır.
:::

```go file=examples/A7/artinian/artinian.go region=split-zn
for i, q := range rings.PrimePowers(n) {
    e := 0
    for r := q; r > 1; r /= ps[i] {
        e++
    }
    m := n / q           // the product of the other prime powers
    u := inverse(m%q, q) // m u = 1 modulo q, by the Euclidean algorithm
    idem := m * u % n    // 1 modulo q and 0 modulo m
    fs = append(fs, Factor{P: ps[i], E: e, Q: q, Idem: idem})
}
```

## $f$ modülünde polinom halkaları

$k$ bir cisim ve $f \in k[x]$, derecesi $d \ge 1$ olan ve farklı monik indirgenemezlere $f = g_1^{e_1} \cdots g_r^{e_r}$ biçiminde ayrılan bir monik polinom olsun. $k[x]/(f)$'nin maksimal idealleri $(g_i)$'lerdir ve Çin kalan teoremi şunu verir:
$$ k[x]/(f) \cong k[x]/(g_1^{e_1}) \times \dots \times k[x]/(g_r^{e_r}) . $$ {#eq:nart-split-poly}
$k[x]/(g_i^{e_i})$ çarpanı yereldir ve kalan sınıfı cismi $k[x]/(g_i)$'dir. Demek ki $k[x]/(f)$'nin biçimi, $f$'nin $k$ üzerinde nasıl çarpanlara ayrıldığına bağlıdır.

::: example ex:nart-x4 (Üç cisim üzerinde $k[x]/(x^4 - 1)$ halkası)
$\mathbb{Q}$ üzerinde $x^4 - 1 = (x - 1)(x + 1)(x^2 + 1)$, dolayısıyla $\mathbb{Q}[x]/(x^4 - 1) \cong \mathbb{Q} \times \mathbb{Q} \times \mathbb{Q}(i)$ olur; bu, cisimlerin bir çarpımıdır. $\mathbb{F}_5$ üzerinde polinomun dört kökü $1, 2, 3, 4$'tür, dolayısıyla halka $\mathbb{F}_5^4$'tür. $\mathbb{F}_2$ üzerinde $x^4 - 1 = (x + 1)^4$ olur, dolayısıyla $\mathbb{F}_2[x]/(x^4 - 1)$ yereldir; maksimal ideali $(x + 1)$'dir ve yalnızca $0$ ve $1$ idempotentleri vardır.
:::

::: algorithm alg:nart-split-poly ($\mathbb{F}_p[x]/(f)$'nin yerel çarpanları)
Girdi: bir $p$ asalı ve derecesi en az $1$ olan monik bir $f \in \mathbb{F}_p[x]$. Çıktı: @eq:nart-split-poly içindeki $g^e$ çarpanları, her biri kendi idempotentiyle.

1. $2d$, $f$'den geriye kalanın derecesinden büyük olmadığı sürece $d = 1, 2, \dots$ için, derecesi $d$ olan her monik $g$'ye, $g$ böldüğü kadar kez bölün. Böyle bir $g$ indirgenemezdir, çünkü daha düşük dereceli çarpanları artık yoktur.
2. Derecesi en az $1$ olan bir parça kalırsa bu parça indirgenemezdir ve üssü $1$'dir.
3. Her $q = g^e$ çarpanı için $m = f/q$ alın. O zaman $e_q = m \cdot (m^{-1} \bmod q) \bmod f$, $q$ modülünde $1$ ve $m$ modülünde $0$'dır.
:::

```go file=examples/A7/artinian/artinian.go region=split-poly
rest := f
for d := 1; 2*d <= len(rest)-1; d++ {
    pd := 1
    for i := 0; i < d; i++ {
        pd *= p
    }
    for c := 0; c < pd; c++ { // every monic g of degree d; one that divides rest is irreducible
        g, e := monic(d, c, p), 0
        for {
            q, r := divmod(rest, g, p)
            if len(r) > 0 {
                break
            }
            rest, e = q, e+1
        }
        if e > 0 {
            fs = append(fs, PolyFactor{G: g, E: e})
        }
    }
}
if len(rest) > 1 { // what is left has no factor of degree at most half its own, so it is irreducible
    fs = append(fs, PolyFactor{G: rest, E: 1})
}
for i := range fs {
    q := Poly{1}
    for j := 0; j < fs[i].E; j++ {
        q = mul(q, fs[i].G, p)
    }
    m, _ := divmod(f, q, p)                                  // f = q m with q and m coprime
    _, fs[i].Idem = divmod(mul(m, invMod(m, q, p), p), f, p) // 1 modulo q and 0 modulo m
}
```

Testler, $\mathbb{F}_2[x]/(x^4 - 1)$'in yalnız bir çarpanı olduğunu, bunun da idempotenti $1$ olan $(x + 1)^4$ olduğunu kontrol eder. $\mathbb{F}_5$ üzerinde, idempotentlerinin toplamı $1$ olan dört doğrusal çarpan bulurlar. $\mathbb{F}_3$ üzerinde çarpanlar $x - 1$, $x + 1$ ve $x^2 + 1$'dir. Deneme bölmesi büyük dereceler için yavaştır. A4, Bölüm 6'daki Berlekamp yöntemi, $\mathbb{F}_p$ üzerinde doğrusal cebirle daha hızlı çarpanlara ayırır (A4, @ex:irrt-berlekamp).

::: check chk:nart-structure
1. $\mathbb{Z}/72$'yi yerel halkalara ayırın ve idempotentlerini listeleyin.
2. $\mathbb{R}[x]/(x^2 + 1)^2$ yerel midir? $\mathbb{C}[x]/(x^2 + 1)^2$ yerel midir?
3. $\mathbb{F}_5[x]/(x^4 - 1)$'in $\mathbb{F}_5[x]/(x - 1)$ çarpanının idempotentini bulun.
:::
