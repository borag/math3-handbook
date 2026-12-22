---
title: Peano aritmetiğinin ispatladıkları
source: content/F2-logic/10-peano-arithmetic/03-pa-proves.md
source_hash: "7f2a78a6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tümevarım şemasıyla, F1'de tümevarımla ispatlanan aritmetik yasaları $\mathsf{PA}$'nın teoremleri olur. Bunları $\mathsf{PA}$'nın keyfî bir $\mathfrak{M}$ modelinde ispatlarız, sonra @sec:pa-axioms içindeki gibi tamlık teoremini kullanırız. $\mathrm{I}_\varphi$ aksiyomunu uygulamak için, parametrelerin sabit değerleri için $\varphi(0)$'ı ve $\varphi(x)$'ten $\varphi(S(x))$'e geçiş adımını kontrol ederiz. Bir $\varphi$ formülü için, $\mathsf{PA}$ onun evrensel kapanışını türetiyorsa $\mathsf{PA} \vdash \varphi$ yazarız.

## Toplama ve çarpma yasaları

::: proposition prop:pa-add-commutative (PA'da aritmetik yasaları)
$\mathsf{PA}$ aşağıdaki formülleri ispatlar:

1. $0 + x = x$ ve $S(x) + y = S(x + y)$;
2. $x + y = y + x$ ve $(x + y) + z = x + (y + z)$;
3. $x + z = y + z \to x = y$;
4. $x \cdot y = y \cdot x$, $(x \cdot y) \cdot z = x \cdot (y \cdot z)$ ve $x \cdot (y + z) = x \cdot y + x \cdot z$.
:::

::: proof
Madde 1 ve 2'yi ispatlarız. Madde 3 ve 4 için @exr:pa-arith-laws alıştırmasına bakın.

1. $\varphi(x)$, $0 + x = x$ olsun. O zaman $\varphi(0)$, Q4 ile doğrudur ve $0 + x = x$ ise Q5 ile $0 + S(x) = S(0 + x) = S(x)$ olur. Böylece $\mathrm{I}_\varphi$, $\forall x \, \varphi(x)$ verir. İkinci yasa için $x$'i sabitleyin ve $x$ parametresiyle $y$ üzerinde tümevarım kullanın. $y = 0$ için Q4 ile $S(x) + 0 = S(x) = S(x + 0)$ olur. $S(x) + y = S(x + y)$ ise Q5'i iki kez kullanarak $S(x) + S(y) = S(S(x) + y) = S(S(x + y)) = S(x + S(y))$ buluruz.
2. $x$'i sabitleyin ve $y$ üzerinde tümevarım kullanın. $y = 0$ için Q4 ve madde 1 ile $x + 0 = x = 0 + x$ olur. $x + y = y + x$ ise Q5 ve madde 1 ile $x + S(y) = S(x + y) = S(y + x) = S(y) + x$ olur. Birleşme özelliği için $x$ ve $y$'yi sabitleyin ve $z$ üzerinde tümevarım kullanın. $z = 0$ için iki taraf da $x + y$'ye eşittir. Adım şudur: Q5'i üç kez kullanarak $(x + y) + S(z) = S((x + y) + z) = S(x + (y + z)) = x + S(y + z) = x + (y + S(z))$.
:::

Değişme özelliğinin ispatı, $x$ parametresiyle $x + y = y + x$ formülü için tümevarım kullanır. @prop:pa-q-not-commutative içindeki model $\mathsf{Q}$'yu sağlar ama bu tümevarım aksiyomunu sağlamaz.

## Sıralama

::: proposition prop:pa-order (PA'da sıralama yasaları)
$\mathsf{PA}$ aşağıdaki formülleri ispatlar:

1. $\neg (x < x)$ ve $(x < y \wedge y < z) \to x < z$;
2. $x < y \vee x = y \vee y < x$;
3. $x < S(y) \leftrightarrow x \leq y$;
4. $0 \leq x$;
5. $x < y \to x + z < y + z$ ve $(x < y \wedge z \neq 0) \to x \cdot z < y \cdot z$.
:::

::: proof
Madde 3, @prop:pa-numerals içinde $\mathsf{Q}$'dan ispatlanmıştı. Madde 4, Q3'ten çıkar, çünkü @prop:pa-add-commutative ile $0 + S(y) = S(y)$ olur.

Madde 1 için: Q8 ile $x < x$, bir $z$ için $x + S(z) = x$ demektir. $\forall z \, (x + S(z) \neq x)$ önermesini $x$ üzerinde tümevarımla gösteririz. $x = 0$ için Q1 ile $0 + S(z) = S(z) \neq 0$ olur. $S(x) + S(z) = S(x)$ ise @prop:pa-add-commutative içindeki madde 1 ile $S(x + S(z)) = S(x)$ olur, dolayısıyla Q2 ile $x + S(z) = x$ olur. Geçişkenlik için, $x + S(u) = y$ ve $y + S(v) = z$ ise $z = x + (S(u) + S(v)) = x + S(S(u) + v)$ olur, yani $x < z$.

Madde 2 için $\forall y \, (x < y \vee x = y \vee y < x)$ formülüne $x$ üzerinde tümevarım uygularız. $x = 0$ için madde 4, $0 = y$ ya da $0 < y$ verir. Önermenin $x$ için doğru olduğunu varsayın ve $y$ verilsin. $y \leq x$ ise madde 3 ile $y < S(x)$ olur. $x < y$ ise bir $z$ için $x + S(z) = y$ olur. $z = 0$ ise $y = S(x)$ olur. $z = S(w)$ ise $y = S(x + S(w)) = S(x) + S(w)$ olur, yani $S(x) < y$.

Madde 5, @exr:pa-arith-laws alıştırmasıdır.
:::

Demek ki $\mathsf{PA}$'nın her modelinde $<$ bağıntısı, en küçük elemanı $0$ olan bir doğrusal sıralamadır. Madde 3 gereğince $x$ ile $S(x)$ arasında kesin olarak hiçbir eleman yoktur, bu yüzden sıralama *ayrıktır*.

## En küçük sayı ilkesi

F1'deki iyi sıralama ilkesi, doğal sayıların boş olmayan her kümesinin bir en küçük elemanı olduğunu söyler. $\mathsf{PA}$'da bu ilke bir şemaya dönüşür: her formül için bir cümle.

::: proposition prop:pa-least-number (En küçük sayı ilkesi)
$\mathcal{L}_A$'nın her $\varphi(x, \bar{y})$ formülü için,
$$ \mathsf{PA} \vdash \exists x \, \varphi(x, \bar{y}) \to \exists x \, \bigl( \varphi(x, \bar{y}) \wedge \forall z \, (z < x \to \neg \varphi(z, \bar{y})) \bigr) . $$
:::

::: proof
$\mathsf{PA}$'nın bir $\mathfrak{M}$ modelinde $\bar{y}$'nin değerlerini sabitleyin ve $\varphi$'yi sağlayan hiçbir $x$ elemanının en küçük olmadığını varsayın. $\psi(x)$, $\bar{y}$ parametreleriyle $\forall z \, (z < x \to \neg \varphi(z))$ olsun. O zaman @prop:pa-numerals içindeki madde 3 gereğince $\psi(0)$ doğrudur. $\psi(x)$'i varsayın. $z < S(x)$ ise @prop:pa-order içindeki madde 3 ile $z < x$ ya da $z = x$ olur. İlk durumda $\psi(x)$ ile $\neg \varphi(z)$ olur. İkinci durumda $\varphi(x)$ doğru olsaydı $x$, $\varphi$'yi sağlayan en küçük eleman olurdu, bu yüzden $\neg \varphi(x)$ olur. Böylece $\psi(S(x))$ doğrudur ve $\mathrm{I}_\psi$, $\forall x \, \psi(x)$ verir. Şimdi her $x$ için $x < S(x)$ ve $\psi(S(x))$ olduğundan $\neg \varphi(x)$ olur. Dolayısıyla $\neg \exists x \, \varphi(x)$.
:::

## Kalanlı bölme

::: proposition prop:pa-division (PA'da kalanlı bölme)
$\mathsf{PA} \vdash y \neq 0 \to \exists q \, \exists r \, (r < y \wedge x = y \cdot q + r)$ ve $q, r$ ikilisi tektir. Özel olarak $\mathsf{PA}$, her $x$'in çift sayı ya da tek sayı olduğunu, ikisinin birden olmadığını ispatlar:
$$ \mathsf{PA} \vdash \exists q \, (x = q + q \vee x = S(q + q)) . $$
:::

::: proof
$y \neq 0$'ı sabitleyin ve $x$ üzerinde tümevarım kullanın. $x = 0$ için $q = 0$ ve $r = 0$ alın: @prop:pa-order içindeki madde 4 ile $0 < y$ olur ve $y \cdot 0 + 0 = 0$ olur. $r < y$ olmak üzere $x = y \cdot q + r$ olduğunu varsayın. O zaman Q5 ile $S(x) = y \cdot q + S(r)$ olur. $r < y$ olduğundan $S(r) \leq y$ elde ederiz: aksi hâlde @prop:pa-order içindeki madde 2 ile $y < S(r)$ olurdu, madde 3 ile $y \leq r$ çıkardı ve bu, $r < y$ ile madde 1'e aykırıdır. $S(r) < y$ ise $q, S(r)$ ikilisi işe yarar. $S(r) = y$ ise Q7 ve Q4 ile $S(x) = y \cdot q + y = y \cdot S(q) + 0$ olur ve $S(q), 0$ ikilisi işe yarar.

Teklik için, $r, r' < y$ olmak üzere $y \cdot q + r = y \cdot q' + r'$ olsun ve $q < q'$ varsayalım, yani bir $k$ için $q' = q + S(k)$ olsun. O zaman $y \cdot q' + r' = y \cdot q + y \cdot S(k) + r'$ olur ve $y \cdot S(k) \geq y > r$ olur. @prop:pa-order içindeki madde 5 ile bu, $y \cdot q' + r' > y \cdot q + r$ verir ve bu bir çelişkidir. Demek ki $q = q'$ olur, sonra @prop:pa-add-commutative içindeki madde 3 ile $r = r'$ olur. Son iddia $y = \bar{2}$ durumudur, çünkü $\bar{2} \cdot q = q + q$.
:::

## Sınırlı niceleyiciler

Bazı formüller sonlu bir aramayla kontrol edilebilir. $x$ değişkeni $t$ teriminde geçmiyorsa şu kısaltmaları kullanırız:
$$ \forall x < t \; \varphi \quad \text{şunun yerine:} \quad \forall x \, (x < t \to \varphi), \qquad \exists x < t \; \varphi \quad \text{şunun yerine:} \quad \exists x \, (x < t \wedge \varphi) . $$
Bunlara *sınırlı niceleyiciler* denir.

::: definition def:pa-delta-zero (Sınırlı formül)
$\mathcal{L}_A$'nın **sınırlı formül**leri (bounded formulas), yani $\Delta_0$ formülleri, atomik formülleri içeren ve bağlaçlar ile $\forall x < t$ ve $\exists x < t$ sınırlı niceleyicileri altında kapalı olan en küçük formül kümesidir.
:::

::: lean def:pa-delta-zero
:::

$\exists z < S(y) \; (x \cdot z = y)$ formülü, $x$'in $y$'yi böldüğünü söyler. Şu formül
$$ \bar{1} < x \wedge \forall y < x \; \forall z < x \; \neg (y \cdot z = x) $$
$x$'in asal olduğunu söyler. $\exists y \, (y + y = x)$ formülü sınırlı değildir ama $\mathfrak{N}$ içinde sınırlı $\exists y < S(x) \; (y + y = x)$ formülüne denktir.

::: proposition prop:pa-delta-zero-absolute (Sınırlı formüllere Q karar verir)
$\varphi(x_1, \dots, x_k)$ sınırlı bir formül ve $n_1, \dots, n_k \in \mathbb{N}$ olsun. $\mathfrak{N} \models \varphi[n_1, \dots, n_k]$ ise $\mathsf{Q} \vdash \varphi(\bar{n}_1, \dots, \bar{n}_k)$ olur. Aksi hâlde $\mathsf{Q} \vdash \neg \varphi(\bar{n}_1, \dots, \bar{n}_k)$ olur.
:::

::: proof
$\mathfrak{M} \models \mathsf{Q}$ olsun. $\varphi$ üzerinde tümevarımla, ancak ve ancak $\mathfrak{N} \models \varphi[n_1, \dots, n_k]$ ise $\mathfrak{M} \models \varphi(\bar{n}_1, \dots, \bar{n}_k)$ olduğunu gösteririz. Sonra tamlık teoremi iddiayı verir. $t$, değişkenleri $x_1, \dots, x_k$ arasında olan bir terim olsun ve $m$ onun $\mathfrak{N}$ içinde $n_1, \dots, n_k$ noktasındaki değeri olsun. @prop:pa-numerals içindeki madde 1 ve $t$ üzerinde tümevarımla $\mathsf{Q} \vdash t(\bar{n}_1, \dots, \bar{n}_k) = \bar{m}$ olur. Dolayısıyla $t = u$ ya da $t < u$ atomik formülü, $\mathfrak{M}$ içinde iki sayı terimini karşılaştırır ve @prop:pa-numerals içindeki madde 2 ve 4 $\mathfrak{M}$'nin $\mathfrak{N}$ ile aynı cevabı verdiğini gösterir. Bağlaçlar için adımlar doğrudandır.

$\varphi$, $\forall x < t \; \psi$ olsun ve $m$ yukarıdaki gibi $t$'nin değeri olsun. @prop:pa-numerals içindeki madde 3 gereğince, $\mathfrak{M}$'nin $\bar{m}$'den küçük elemanları tam olarak $\bar{0}, \dots, \overline{m - 1}$ terimlerinin değerleridir. Böylece ancak ve ancak her $j < m$ için $\mathfrak{M} \models \psi(\bar{j}, \bar{n}_1, \dots, \bar{n}_k)$ ise $\mathfrak{M} \models \varphi(\bar{n}_1, \dots, \bar{n}_k)$ olur. Tümevarım hipoteziyle bu koşul, ancak ve ancak her $j < m$ için $\mathfrak{N} \models \psi[j, n_1, \dots, n_k]$ ise, yani ancak ve ancak $\mathfrak{N} \models \varphi[n_1, \dots, n_k]$ ise sağlanır. $\exists x < t \; \psi$ durumu, “her $j < m$” yerine “bir $j < m$” denerek aynı biçimde yapılır.
:::

$\varphi$ sınırlı olmak üzere $\exists x \, \varphi$ biçimindeki formüle $\Sigma_1$ formülü denir. Bir $\Sigma_1$ cümlesi olan $\exists x \, \varphi(x)$, $\mathfrak{N}$ içinde doğruysa, bir $n$ için $\mathfrak{N} \models \varphi[n]$ olur. Bu durumda @prop:pa-delta-zero-absolute ile $\mathsf{Q} \vdash \varphi(\bar{n})$ ve $\mathsf{Q} \vdash \exists x \, \varphi(x)$ olur. Doğru olan her $\Sigma_1$ cümlesi $\mathsf{Q}$'nun bir teoremidir. Bölüm 11 bu olguyu kullanır.

İspat bir algoritma verir. Her sınırlı niceleyici sonlu sayıda sayı üzerinde dolaşır, bu yüzden doğruluk değeri bu sayıları deneyerek bulunur.

::: algorithm alg:pa-delta-zero (Sınırlı bir formülün doğruluğu)
Girdi: sınırlı bir $\varphi$ formülü ve serbest değişkenleri için sayılar. Çıktı: bu sayılarda $\mathfrak{N} \models \varphi$ olup olmadığı.

1. $\varphi$ atomik ise iki teriminin değerini $\mathbb{N}$ içinde hesaplayın ve karşılaştırın
2. $\varphi$, $\neg \varphi_1$ ya da $(\varphi_1 \circ \varphi_2)$ ise parçalara karar verin ve cevapları birleştirin
3. $\varphi$, $\forall x < t \; \psi$ ya da $\exists x < t \; \psi$ ise $t$'nin $m$ değerini hesaplayın ve $\psi$'ye sırayla $x = 0, 1, \dots, m - 1$ için karar verin; cevabı belirleyen ilk $x$'te durun
:::

examples/F2/arith içindeki `Sat` fonksiyonu algoritmayı uygular. 3. adımı şöyledir:

```go file=examples/F2/arith/delta0.go region=bounded
t, body, ok := bound(f)
if !ok {
    return false, fmt.Errorf("arith: the quantifier %s%s is not bounded", map[fol.Kind]string{fol.All: "∀", fol.Ex: "∃"}[f.Kind], f.Var)
}
n := Value(t, s) // the bound, computed before x changes
old, had := s[f.Var]
defer func() {
    if had {
        s[f.Var] = old
    } else {
        delete(s, f.Var)
    }
}()
for a := uint64(0); a < n; a++ {
    s[f.Var] = a
    v, err := Sat(body, s)
    if err != nil {
        return false, err
    }
    if v == (f.Kind == fol.Ex) { // a witness for ∃, or a counterexample for ∀
        return v, nil
    }
}
return f.Kind == fol.All, nil
```

Testler `Sat` fonksiyonunu doğrudan hesapla karşılaştırır: “çift”, “asal” ve “bir kare” formülleri için ve iç içe dört sınırlı niceleyicili bir formül için. Sınırsız niceleyicili bir formül reddedilir, çünkü hiçbir sonlu arama genel olarak ona karar veremez.

::: check chk:pa-proves
1. @prop:pa-add-commutative içindeki madde 1'de $0 + x = x$'i hangi tümevarım aksiyomu ispatlar? Formülünü ve parametrelerini söyleyin.
2. “$x$, $2$'nin bir kuvvetidir” diyen sınırlı bir formül yazın; yani $x$'in $1$ dışındaki her böleni çifttir ve $x \neq 0$'dır.
3. $\forall x \, \exists y < S(x) \; (x = y + y \vee x = S(y + y))$ sınırlı bir formül müdür? $\mathfrak{N}$ içinde doğru mudur? $\mathsf{PA}$ onu ispatlar mı?
:::
