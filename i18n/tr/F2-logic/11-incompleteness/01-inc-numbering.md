---
title: Gödel numaralaması
source: content/F2-logic/11-incompleteness/01-inc-numbering.md
source_hash: "01102df7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathcal{L}_A$ dilindeki bir formül sembollerden oluşan sonlu bir dizgidir, bir türetim ise formüllerden oluşan sonlu bir ağaçtır. Aritmetiğin bunlardan söz edebilmesi için her birine, kendisinin geri okunabileceği bir sayı veririz. Bu özelliği taşıyan her kodlama işe yarardı. Biz asal kuvvetlerle kodlamayı kullanırız, çünkü F1 asal çarpanlara ayırmanın tek olduğunu ispatladı (@thm:fundamental-theorem-arithmetic).

## Dizilerin kodları

$p_1 = 2$, $p_2 = 3$, $p_3 = 5$ olsun ve genel olarak $p_i$, $i$-inci asal olsun.

::: definition def:inc-godel-number (Gödel numarası)
1. Doğal sayılardan oluşan sonlu bir $(a_1, \dots, a_k)$ dizisinin *kodu*
$$ \langle a_1, \dots, a_k \rangle = p_1^{a_1 + 1} \, p_2^{a_2 + 1} \cdots p_k^{a_k + 1} , $$
sayısıdır ve boş dizinin kodu $\langle \rangle = 1$'dir.
2. $\mathcal{L}_A$ dilinin resmî dizgilerindeki her $s$ sembolü, aşağıdaki tablodaki $\# s$ sayısını alır. $v_i$ değişkeni $\# v_i = 17 + i$ sayısını alır.
3. $s_1 s_2 \cdots s_k$ sembol dizgisinin *Gödel numarası*, $\ulcorner s_1 \cdots s_k \urcorner = \langle \# s_1, \dots, \# s_k \rangle$ sayısıdır. Özel olarak her terim ve her formülün bir Gödel numarası vardır.
:::

::: lean def:inc-godel-number
:::

| Sembol | Sayı | Sembol | Sayı | Sembol | Sayı |
|---|---|---|---|---|---|
| $\bot$ | $1$ | $\forall$ | $7$ | $0$ | $12$ |
| $\neg$ | $2$ | $\exists$ | $8$ | $S$ | $13$ |
| $\wedge$ | $3$ | $=$ | $9$ | $+$ | $14$ |
| $\vee$ | $4$ | $($ | $10$ | $\cdot$ | $15$ |
| $\to$ | $5$ | $)$ | $11$ | $<$ | $16$ |
| $\leftrightarrow$ | $6$ | | | $v_i$ | $17 + i$ |

Sembollere ve onlar aracılığıyla formüllere sayı atamasına **Gödel numaralaması** (Gödel numbering) denir. Üs, $a_i$ değil $a_i + 1$'dir; böylece $0$ olan bir girdi de asalını kodda bırakır. O zaman dizinin uzunluğu koddan okunabilir.

::: example ex:inc-codes (Bazı Gödel numaraları)
1. $\bot$ formülünün numarası $\langle 1 \rangle = 2^2 = 4$'tür ve $\neg \bot$ formülünün numarası $\langle 2, 1 \rangle = 2^3 \cdot 3^2 = 72$'dir.
2. $0 = 0$ formülü, $= 0 \, 0$ resmî dizgisidir. Numarası $\langle 9, 12, 12 \rangle = 2^{10} \cdot 3^{13} \cdot 5^{13} = 1\,992\,903\,750\,000\,000\,000$'dır.
3. $v_0$ yerine $x$ yazın. $\neg (S(x) = 0)$ formülü, $\neg = S v_0 \, 0$ resmî dizgisidir, bu yüzden numarası $\langle 2, 9, 13, 17, 12 \rangle = 2^3 \cdot 3^{10} \cdot 5^{14} \cdot 7^{18} \cdot 11^{13}$'tür ve $45$ basamaklı bir sayıdır. @fig:inc-coding hesabı gösteriyor.
:::

::: figure fig:inc-coding {fig=f2-inc-coding width=0.95}
$\neg (S(x) = 0)$ formülünün Gödel numarası. Resmî dizgi beş sembolden oluşur. Her sembol sayı tablosunda aranır, $i$-inci sayı $a_i$, $i$-inci asalın $a_i + 1$ üssü olur ve çarpım Gödel numarasıdır.
:::

Sayılar büyüktür ama büyüklükleri önemli değildir. Küçük örneklerin ötesinde onlarla elle hesap yapmayız. Önemli olan, sayıların kodladıkları şeyi belirlemesidir.

::: proposition prop:inc-coding-injective (Kodlama birebirdir)
1. $\langle a_1, \dots, a_k \rangle = \langle b_1, \dots, b_m \rangle$ ise $k = m$ ve her $i$ için $a_i = b_i$'dir.
2. $n$'yi bölen en büyük asal $p_k$ olmak üzere, bir $n$ sayısı ancak ve ancak $n \geq 1$ ise ve $p_1, \dots, p_k$'nin her biri $n$'yi bölüyorsa bir dizinin kodudur.
3. Farklı dizgilerin Gödel numaraları farklıdır. Özel olarak farklı formüllerin Gödel numaraları farklıdır.
:::

::: proof
1. $p_i$ asalı, $i \leq k$ için $\langle a_1, \dots, a_k \rangle$ sayısını tam $a_i + 1$ kez böler, $i > k$ için hiç bölmez. Çarpanlara ayırmanın tekliği gereğince iki kodda aynı asallar aynı üslerle bulunur. Bu yüzden kodu bölen asalların sayısı olan $k$, $m$'ye eşittir ve $a_i + 1 = b_i + 1$ olur.
2. Bir kod belirtilen biçimdedir ve $p_1, \dots, p_k$ onu böler. Tersine, $n$ bu biçimdeyse $e_i \geq 1$, $p_i$'nin $n$'yi kaç kez böldüğü olsun. O zaman $n = \langle e_1 - 1, \dots, e_k - 1 \rangle$ olur. $n = 1$ için asal listesi boştur ve $n$ boş diziyi kodlar.
3. Farklı sembollerin tabloda farklı sayıları vardır. Aynı Gödel numarasına sahip iki dizgi, madde 1 gereğince aynı sembol sayıları dizisine sahiptir, bu yüzden aynı dizgidir. Formüller dizgilerdir (@def:fol-formula).
:::

::: lean prop:inc-coding-injective
:::

Madde 2 bir yöntem verir: $n$'yi sırayla $2, 3, 5, \dots$ asallarına bölün, her asalın kaç kez böldüğünü sayın ve bölüm $1$ olunca durun. $100 = 2^2 \cdot 5^2$ sayısı bir kod değildir, çünkü $5$ onu böler ama $3$ bölmez. $108 = 2^2 \cdot 3^3$ sayısı $(1, 2)$ dizisini, yani $\bot \neg$ dizgisini kodlar. Bu dizgi bir formül değildir, bu yüzden $108$ bir formülün Gödel numarası değildir.

## Kodlama ve kod çözme

examples/F2/godel paketi, Bölüm 5'teki examples/F2/fol paketinin formüllerini kodlar. $v_0, \dots, v_4$ yerine $x, y, z, u, w$ yazar, diğer değişkenler için v5, v6 gibi adlar kullanır.

::: algorithm alg:inc-encode (Bir formülün Gödel numarası)
Girdi: $\mathcal{L}_A$ dilinde bir $\varphi$ formülü. Çıktı: $\ulcorner \varphi \urcorner$.

1. $\varphi$ formülünü resmî dizgisi olarak yazın: terimler ve atomik formüller Polonya biçiminde, parantezler yalnızca ikili bağlacın çevresinde
2. her $s$ sembolünü $\# s$ sayısıyla değiştirin ve $a_1, \dots, a_k$ elde edin
3. $p_1^{a_1 + 1} \cdots p_k^{a_k + 1}$ sayısını, her büyüklükteki sayılarla hesaplayarak döndürün
:::

```go file=examples/F2/godel/godel.go region=encode

// Encode is the Gödel number of f: the code of the sequence of the codes of the symbols of its official string.
func Encode(f *fol.Formula) (*big.Int, error) {
    syms, err := Symbols(f)
    if err != nil {
        return nil, err
    }
    codes := make([]int64, len(syms))
    for i, s := range syms {
        if c, ok := Code[s]; ok {
            codes[i] = c
        } else {
            v, _ := strconv.ParseInt(s[1:], 10, 64) // s is v0, v1, ...
            codes[i] = VarBase + v
        }
    }
    return Seq(codes), nil
}
```

::: algorithm alg:inc-decode (Bir sayının formülü)
Girdi: bir $n$ sayısı. Çıktı: $\ulcorner \varphi \urcorner = n$ olan $\varphi$ formülü ya da böyle bir formül olmadığı cevabı.

1. $n$ sayısını @prop:inc-coding-injective içindeki madde 2'de olduğu gibi sırayla $p_1, p_2, \dots$ asallarına bölün. $n$ bir kod değilse “yok” diyerek durun
2. $e_1, \dots, e_k$ üslerini, numaraları $e_1 - 1, \dots, e_k - 1$ olan sembollere çevirin. Bir sayının sembolü yoksa “yok” diyerek durun
3. Dizgiden soldan sağa bir formül okuyun. İlk sembol biçimi belirler, tıpkı @prop:fol-formula-readability önermesinin ispatındaki gibi. Okuma başarısız olursa ya da semboller artarsa “yok” diyerek durun
:::

Adım 3 hiçbir zaman geri dönmek zorunda kalmaz. $=$ ya da $<$ ile başlayan bir formülü iki terim izler, $\neg$ sembolünü bir formül izler. Bir niceleyiciyi bir değişken ve bir formül izler, $($ sembolünü ise bir formül, bir bağlaç, bir formül ve $)$ izler. $S$ ile başlayan bir terimi bir terim izler, $+$ ya da $\cdot$ sembolünü iki terim izler. Aşağıdaki liste bu okuyucuyu verir.

```go file=examples/F2/godel/godel.go region=decode

// term reads a term in Polish form: a variable, 0, S t, + t u or · t u.
func (r *reader) term() (*fol.Term, error) {
    s, isVar, err := r.next()
    if err != nil {
        return nil, err
    }
    n, ok := Lang.Funcs[s]
    if isVar {
        return fol.V(s), nil
    } else if !ok {
        return nil, fmt.Errorf("godel: a term cannot start with %s", s)
    }
    args := make([]*fol.Term, n)
    for i := range args {
        if args[i], err = r.term(); err != nil {
            return nil, err
        }
    }
    return fol.F(s, args...), nil
}

// formula reads a formula: ⊥, = t u, < t u, ¬φ, (φ ∘ ψ), ∀v φ or ∃v φ. The first symbol fixes the form, so the
// reader never goes back.
func (r *reader) formula() (*fol.Formula, error) {
    s, isVar, err := r.next()
    if err != nil {
        return nil, err
    }
    switch {
    case isVar:
        return nil, fmt.Errorf("godel: a formula cannot start with the variable %s", s)
    case s == "⊥":
        return fol.Falsum(), nil
    case s == "=" || s == "<":
        t, err := r.term()
        if err != nil {
            return nil, err
        }
        u, err := r.term()
        if err != nil {
            return nil, err
        }
        if s == "=" {
            return fol.Equals(t, u), nil
        }
        return fol.R("<", t, u), nil
    case s == "¬":
        a, err := r.formula()
        if err != nil {
            return nil, err
        }
        return fol.Neg(a), nil
    case s == "∀" || s == "∃":
        x, isVar, err := r.next()
        if err != nil || !isVar {
            return nil, fmt.Errorf("godel: a quantifier must be followed by a variable")
        }
        a, err := r.formula()
        if err != nil {
            return nil, err
        }
        if s == "∀" {
            return fol.Forall(x, a), nil
        }
        return fol.Exists(x, a), nil
    case s == "(":
        a, err := r.formula()
        if err != nil {
            return nil, err
        }
        c, _, err := r.next()
        k, ok := map[string]fol.Kind{"∧": fol.And, "∨": fol.Or, "→": fol.Imp, "↔": fol.Iff}[c]
        if err != nil || !ok {
            return nil, fmt.Errorf("godel: a binary connective is missing")
        }
        b, err := r.formula()
        if err != nil {
            return nil, err
        }
        if c, _, err := r.next(); err != nil || c != ")" {
            return nil, fmt.Errorf("godel: a closing parenthesis is missing")
        }
        return fol.Binary(k, a, b), nil
    }
    return nil, fmt.Errorf("godel: a formula cannot start with %s", s)
}
```

Testler, Bölüm 5'teki aritmetiğin her formülünün ve $\mathsf{Q}$'nun her aksiyomunun numarasının kodunu çözer ve sonucun o formül olduğunu kontrol eder. Ayrıca @ex:inc-codes içindeki numaraları ve $100$ ile $108$'in reddedildiğini kontrol ederler.

## Türetimlerin kodları

Bir türetim bir ağaçtır. Kökü sonucu taşır, yaprakları varsayımları taşır ve diğer her düğüm bir kuralın bir adımıdır. Bölüm 3 ve 6'daki kuralları sabit bir sırayla $1, 2, \dots, r$ diye numaralandırın ve varsayım yaprağına $0$ numarasını verin. Bir $D$ türetiminin kodu, ağaç üzerinde özyinelemeyle tanımlanır:

- $D$, $n$ etiketli bir $\varphi$ varsayımıysa $\ulcorner D \urcorner = \langle 0, n, \ulcorner \varphi \urcorner \rangle$ olur;
- $D$, $j$ numaralı bir kuralın, $n$ etiketli (kural hiçbir şeyi kapatmıyorsa $n = 0$), $\varphi$ sonuçlu ve $D_1, \dots, D_m$ öncüllü bir adımıyla bitiyorsa $\ulcorner D \urcorner = \langle j, n, \ulcorner \varphi \urcorner, \ulcorner D_1 \urcorner, \dots, \ulcorner D_m \urcorner \rangle$ olur.

Yani bir türetimin kodu kodların kodudur. @prop:inc-coding-injective içindeki madde 1 ve ağaç üzerinde tümevarım gereğince kod türetimi belirler. Bir kodun her girdisi koddan küçüktür, bu yüzden öncüllerin kodları $\ulcorner D \urcorner$ sayısından küçüktür.

::: proposition prop:inc-derivation-check (Türetimleri sayılarla kontrol etmek)
$T$, $\mathcal{L}_A$ dilinde bir cümle kümesi olsun ve bir program her sayı için onun $T$'nin bir cümlesinin Gödel numarası olup olmadığına karar versin. O zaman bir program her $(n, m)$ sayı çifti için, $n$'nin, sonucunun Gödel numarası $m$ olan ve açık varsayımlarının hepsi $T$ içinde bulunan bir türetimin kodu olup olmadığına karar verir. Bu programın her döngüsü, döngü başlamadan önce $n$ ve $m$'den hesaplanan bir sınırın altındaki sayılar üzerinde çalışır.
:::

::: proof
Program $n$'yi @alg:inc-decode içindeki gibi, $n$'ye kadar olan asallarla deneme bölmesi yaparak çarpanlara ayırır. Kural numarasını, etiketi ve sonucun numarasını okur ve sonucun kodunu çözer. Öncüllerin girdilerini aynı şekilde özyinelemeyle işler ve bu girdiler $n$'den küçüktür. Her adım başarılı olursa ağacı elde etmiş olur. Ağaç üzerinde Bölüm 6'nın denetleyicisini (@alg:fnd-eigenvariable) çalıştırır; bu denetleyici her düğümü sınırlı sayıda ziyaret eder. Son olarak her açık varsayımı $T$ için olan programla sınar ve sonucun numarasını $m$ ile karşılaştırır. Bu anlatımdaki her arama, $n$ ya da $m$'den küçük sayılar üzerinde ya da ağacın düğümleri üzerinde çalışır ve düğümler $n$'den azdır.
:::

Önermenin son cümlesi @sec:inc-representable içinde önem taşır. Bütün döngülerinin sınırları önceden belirlenmiş bir program sonsuza kadar çalışamaz. Önermenin yazıldığı gibi geçerli olması için $T$ için olan program da aynı özelliğe sahip olmalıdır. $T = \mathsf{Q}$ için sınama, sekiz sayıyla karşılaştırmadır. $T = \mathsf{PA}$ için sınama ayrıca bir cümlenin $\mathrm{I}_\varphi$ tümevarım aksiyomu olup olmadığına bakar ve bu, dizginin biçiminin kontrolüdür.

::: check chk:inc-numbering
1. $\neg \neg \bot$ ve $0 < 0$ formüllerinin Gödel numaralarını asal kuvvetlerin çarpımı olarak hesaplayın.
2. $2^3 \cdot 3^2 \cdot 7^2$ bir dizinin kodu mudur? $2 \cdot 3 \cdot 5$ bir dizinin kodu mudur?
3. @prop:inc-derivation-check önermesi, neden yalnızca $T$'yi listeleyen bir programa değil, $T$'ye üyeliğe karar veren bir programa ihtiyaç duyar?
:::
