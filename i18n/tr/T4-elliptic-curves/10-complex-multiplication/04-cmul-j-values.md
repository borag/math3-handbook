---
title: Kafesler, formlar ve j
source: content/T4-elliptic-curves/10-complex-multiplication/04-cmul-j-values.md
source_hash: "548df0bf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısım 10.3'teki bir $f$ formu $\Lambda_{\tau_f}$ kafesini verir ve böylece $\mathbb{C}$ üzerinde karmaşık çarpımlı bir eğri verir.

::: lemma lem:cmul-form-order (Bir formun düzeni)
$f = [a, b, c]$, diskriminantı $D$ olan ilkel bir pozitif tanımlı form olsun. O zaman $R(\Lambda_{\tau_f}) = \mathbb{Z} + \mathbb{Z}a\tau_f = \mathcal{O}_D$ olur.
:::

::: proof
$\tau = \tau_f$ yazalım. $a\tau = (-b + \sqrt{D})/2 = \beta_D - (b + D)/2$ ve $b \equiv D \pmod 2$ olduğundan $\mathbb{Z} + \mathbb{Z}a\tau = \mathcal{O}_D$ olur. Bu halka, @lem:cmul-quadratic-tau gereğince $R(\Lambda_\tau)$ içindedir. Şimdi tersini gösterelim. $\alpha \in R(\Lambda_\tau)$ olsun. O zaman bazı $k, l, m, n$ tam sayıları için $\alpha = m + n\tau$ ve $\alpha\tau = k + l\tau$ olur. Buradan $n\tau^2 + (m - l)\tau - k = 0$ bulunur. Demek ki $(n, m - l, -k)$, minimal denklemin katsayılarının $(p/q)(a, b, c)$ biçiminde rasyonel bir katıdır ve $\gcd(p, q) = 1$ olur. O zaman $q$, $pa$, $pb$ ve $pc$'yi böler. Dolayısıyla $\gcd(a, b, c) = 1$'i böler. Böylece $a \mid n$ olur ve $\alpha = m + (n/a)a\tau \in \mathbb{Z} + \mathbb{Z}a\tau$ elde edilir.
:::

Demek ki $\Lambda_{\tau_f}$ kafesinin düzeni yalnızca $f$'nin diskriminantına bağlıdır.

::: proposition prop:cmul-forms-curves (Formlar ve CM eğrileri)
$D < 0$ ve $D \equiv 0, 1 \pmod 4$ olsun. $f$'yi $E_f = \mathbb{C}/\Lambda_{\tau_f}$ eğrisine gönderen dönüşüm, diskriminantı $D$ olan indirgenmiş formlardan, $\operatorname{End}(E) \cong \mathcal{O}_D$ olan $\mathbb{C}$ üzerindeki eliptik eğrilerin izomorfizma sınıflarına birebir örten bir dönüşümdür. Dolayısıyla tam $h(D)$ tane böyle sınıf vardır ve bunların j-değişmezleri $h(D)$ tane farklı $j(\tau_f)$ sayısıdır.
:::

::: proof
@lem:cmul-form-order ve @eq:cmul-end-lattice gereğince $\operatorname{End}(E_f) \cong \mathcal{O}_D$ olur. $E_f \cong E_{f'}$ ise kafesler, @prop:ctor-homothetic-iso gereğince homotetiktir. O zaman @prop:ell-similar-lattices gereğince bir $g \in \mathrm{SL}_2(\mathbb{Z})$ için $\tau_{f'} = g\tau_f$ olur. Böylece $f$ ve $f'$, @eq:cmul-tau-action gereğince denktir ve @thm:cmul-reduced-unique gereğince eşittir.

$E$ eğrisi için $\operatorname{End}(E) \cong \mathcal{O}_D$ olsun ve kafesi $\Lambda_\tau$'ya homotetik olsun. O zaman $R(\Lambda_\tau)$, $\mathbb{C}$ içinde $\mathcal{O}_D$'ye izomorf bir düzendir. Halka izomorfizması bir üretecin minimal polinomunu korur, bu yüzden diskriminant $D$'dir ve @thm:cmul-orders teoreminin 3. maddesi gereğince $R(\Lambda_\tau) = \mathcal{O}_D$ olur. $\tau$ sayısı, @lem:cmul-quadratic-tau gereğince sanal kuadratiktir. Dolayısıyla ilkel bir $g$ formu için $\tau = \tau_g$ olur. Bu formun diskriminantı @lem:cmul-form-order gereğince $D$'dir. $f$, $g$'ye denk olan indirgenmiş form ise $\Lambda_\tau$, $\Lambda_{\tau_f}$'ya homotetiktir ve $E \cong E_f$ olur. j-değişmezleri @thm:ctor-j-agree gereğince $j(E_f) = j(\tau_f)$'dir. $\tau_f$ sayıları denk olmadığından, bunlar @thm:ell-uniformization gereğince farklıdır.
:::

$f$ ilkel bir pozitif tanımlı form olmak üzere $j(\tau_f)$ sayılarına **tekil modül**ler (singular moduli) denir. $D = -3$ ve $-4$ için $[1, 1, 1]$ ve $[1, 0, 1]$ indirgenmiş formlarının kökleri $\omega$ ve $i$'dir. Dolayısıyla $\operatorname{End}(E) \cong \mathbb{Z}[\omega]$ ya da $\mathbb{Z}[i]$ olan eğriler, izomorfizma farkıyla, $y^2 = x^3 + 1$ ve $y^2 = x^3 - x$ eğrileridir. Bunlar için $j(\omega) = 0$ ve $j(i) = 1728$ olur (@def:ell-j-invariant).

## j'yi hesaplamak

N5'teki kafes toplamları yavaş yakınsar. $q = e^{2\pi i\tau}$ ile daha hızlı bir formül elde edilir:
$$ j(\tau) = \frac{1}{q} + 744 + \sum_{n \ge 1} c_n q^n = \frac{1}{q} + 744 + 196884q + 21493760q^2 + 864299970q^3 + \cdots . $$ {#eq:cmul-q-expansion}
Bu formül, $E_4 = 1 + 240\sum_{n \ge 1} \sigma_3(n)q^n$ ve $\Delta = q\prod_{n \ge 1}(1 - q^n)^{24}$ olmak üzere $j = E_4^3/\Delta$ eşitliğinden gelir [@serre1973, Bölüm VII]. Burada $\sigma_3(n)$, $n$'nin bölenlerinin küplerinin toplamıdır. Bu formülleri ispatsız kabul ediyoruz. $E_4^3$ ve $\prod(1 - q^n)^{-24} = \prod(1 + q^n + q^{2n} + \cdots)^{24}$ ifadelerinin ikisinin de katsayıları pozitiftir, bu yüzden her $c_n$ pozitif bir tam sayıdır.

İndirgenmiş bir form için $\operatorname{Im}\tau_f = \sqrt{|D|}/(2a) \ge \sqrt3/2$ olur, dolayısıyla
$$ q = e^{2\pi i\tau_f} = e^{-\pi\sqrt{|D|}/a} \, e^{-\pi i b/a} , \qquad |q| \le e^{-\pi\sqrt3} \approx 0.00433 . $$ {#eq:cmul-q-tau}

::: algorithm alg:cmul-j (q-açılımıyla j)
Girdi: diskriminantı $D$ olan indirgenmiş bir $[a, b, c]$ formu; terim sayısı $N$; bit cinsinden bir duyarlık.
1. $q \gets e^{-\pi\sqrt{|D|}/a} \, e^{-\pi i b/a}$
2. $E_4^3$ ve $\Delta$ serilerinden $c_1, \dots, c_N$ değerlerini hesaplayın
3. $j \gets 1/q + 744$
4. $n = 1, \dots, N$ için: $j \gets j + c_nq^n$
5. $j$ değerini döndürün
:::

`J` fonksiyonu `math/big` kayan noktalı sayılarıyla çalışır. 90 terim kullanır. $n \ge 80$ için $c_n|q|^n < 2^{-400}$ olduğundan bu, 256 bit için yeterlidir.

```go file=examples/T4/cm/j.go region=j
// J returns j(tau_f) for a reduced form f by the q-expansion, with prec bits.
func J(f Form, prec uint) (Complex, error) {
    if f.A <= 0 || Reduce(f) != f {
        return Complex{}, ErrNotReduced
    }
    w := prec + 64 // guard bits
    p := pi(w)
    r := newF(w).Sqrt(newF(w).SetInt64(-f.Disc()))
    r.Quo(r.Mul(r, p), newF(w).SetInt64(f.A))
    r.Quo(newF(w).SetInt64(1), expPos(r, w)) // |q|
    theta := newF(w).Quo(newF(w).Mul(p, newF(w).SetInt64(-f.B)), newF(w).SetInt64(f.A))
    c, s := cosSin(theta, w)
    q := Complex{newF(w).Mul(r, c), newF(w).Mul(r, s)}
    coef := JCoefficients(nTerms)
    sum := cInv(q, w) // the term 1/q
    sum.Re.Add(sum.Re, newF(w).SetInt(coef[1]))
    qn := q
    for n := 2; n < nTerms; n++ {
        sum = cAdd(sum, cScale(qn, newF(w).SetInt(coef[n]), w), w)
        qn = cMul(qn, q, w)
    }
    return Complex{newF(prec).Set(sum.Re), newF(prec).Set(sum.Im)}, nil
}

```

256 bitte `J`, $j(\sqrt{-2}) \approx 8000$ ve $j((-1 + \sqrt{-7})/2) \approx -3375$ değerlerini verir. Sonraki sonuç bu değerleri ispatlar.

::: proposition prop:cmul-j-values (İki tekil modül)
$j(\sqrt{-2}) = 8000$ ve $j((1 + \sqrt{-7})/2) = -3375$.
:::

::: proof
Derecesi 2 olan endomorfizmalara sahip iki eğri bulacağız. $y^2 = x^3 + ax^2 + bx$ için Bölüm 2'ye göre $c_4 = 16(a^2 - 3b)$ ve $\Delta = 16b^2(a^2 - 4b)$ olur, dolayısıyla @eq:glaw-j gereğince $j = 256(a^2 - 3b)^3/(b^2(a^2 - 4b))$ bulunur.

$E_1$, $y^2 = x^3 + 4x^2 + 2x$ olsun. Bu eğri için $j(E_1) = 256 \cdot 1000/(4 \cdot 8) = 8000$ olur. @prop:isog-two-isogeny gereğince $E_1$'in $y^2 = x^3 - 8x^2 + 8x$ eğrisine bir 2-izojenisi vardır. $x = -2X$, $y = \sqrt{-8}\,Y$ değişken değiştirmesiyle bu denklem $-8Y^2 = -8(X^3 + 4X^2 + 2X)$ olur ve bu yine $E_1$'dir. Demek ki $E_1$'in derecesi 2 olan bir $\alpha$ endomorfizması vardır. $\deg[n] = n^2$ olduğundan $\alpha$, $\mathbb{Z}$ içinde değildir.

$E_2$, $y^2 = x^3 - 35x - 98 = (x - 7)(x^2 + 7x + 14)$ olsun. Burada $c_4 = 1680$ ve $\Delta = -1\,404\,928$ olur, dolayısıyla $j(E_2) = 1680^3/(-1\,404\,928) = -3375$ bulunur. $x_0 = (-7 + \sqrt{-7})/2$ olmak üzere $(x_0, 0)$ noktasının mertebesi 2'dir. $x \mapsto x + x_0$ kaydırması, $A = 3x_0$ ve $B = 3x_0^2 - 35$ ile $y^2 = x^3 + Ax^2 + Bx$ denklemini verir. Bunun 2-izojenisi, $j = -3375$ olan bir eğriye gider (@exr:cmul-seven-isogeny). Bu eğri, @thm:glaw-j-classifies gereğince $\mathbb{C}$ üzerinde $E_2$'ye izomorftur. Böylece $E_2$'nin de derecesi 2 olan ve $\mathbb{Z}$ içinde olmayan bir $\alpha$ endomorfizması vardır.

Her iki durumda da @thm:isog-endomorphism-classification teoreminin 1. maddesi, $t^2 < 8$ olmak üzere $\alpha^2 - t\alpha + 2 = 0$ verir. Dolayısıyla $\mathbb{Z}[\alpha] = \mathcal{O}_{t^2 - 8}$ olur ve diskriminantı $-8$, $-7$ ya da $-4$'tür. Bu üç düzenin kondüktörü 1'dir, bu yüzden @thm:cmul-orders teoreminin 2. maddesi gereğince $\operatorname{End}(E_k) = \mathbb{Z}[\alpha]$ olur. $h(-4) = 1$ olduğundan, endomorfizma halkası $\mathbb{Z}[i]$ olan tek eğrinin $j$ değeri @prop:cmul-forms-curves gereğince $1728$'dir. Demek ki her $E_k$'nin endomorfizma halkası $\mathcal{O}_{-8}$ ya da $\mathcal{O}_{-7}$'dir.

$h(-8) = h(-7) = 1$ olduğundan, bu halkalara sahip iki eğrinin j-değişmezleri $j(\sqrt{-2})$ ve $j((-1 + \sqrt{-7})/2)$ sayılarıdır; buradaki $\sqrt{-2}$ ve $(-1 + \sqrt{-7})/2$, $[1, 0, 2]$ ve $[1, 1, 2]$ formlarının kökleridir. $E_1$ ve $E_2$ izomorf olmadığından $\{8000, -3375\} = \{j(\sqrt{-2}), j((-1 + \sqrt{-7})/2)\}$ olur. $\tau = \sqrt{-2}$ için $q = e^{-2\pi\sqrt2}$ pozitiftir ve @eq:cmul-q-expansion içindeki her terim pozitiftir. Dolayısıyla $j(\sqrt{-2}) > 0$ olur ve bu da $j(\sqrt{-2}) = 8000$ sonucunu verir. Son olarak, $j(\tau + 1) = j(\tau)$ olduğundan $j((1 + \sqrt{-7})/2) = j((-1 + \sqrt{-7})/2)$ olur.
:::

## Sınıf sayısı bir

Gauss'un form tabloları, @eq:cmul-class-one-list listesinin tam olduğunu düşündürdü.

::: theorem thm:cmul-class-one (Sınıf sayısı bir)
$D < 0$ ve $D \equiv 0, 1 \pmod 4$ olsun. O zaman $D$ ancak ve ancak şu 13 diskriminanttan biri ise $h(D) = 1$ olur: $-3$, $-4$, $-7$, $-8$, $-11$, $-12$, $-16$, $-19$, $-27$, $-28$, $-43$, $-67$ ve $-163$.
:::

Bu teoremi ispatlamıyoruz. Bir yönü Kısım 10.3'teki sonlu bir kontroldür. Diğer yönü Heegner [@heegner1952], Baker [@baker1966] ve Stark [@stark1967] ispatlamıştır. Bunu Notlar anlatır.

| $D$ | $\tau_f$ | $j(\tau_f)$ |
| --- | --- | --- |
| $-3$ | $(-1 + \sqrt{-3})/2$ | $0$ |
| $-4$ | $i$ | $1728 = 12^3$ |
| $-7$ | $(-1 + \sqrt{-7})/2$ | $-3375 = -15^3$ |
| $-8$ | $\sqrt{-2}$ | $8000 = 20^3$ |
| $-11$ | $(-1 + \sqrt{-11})/2$ | $-32\,768 = -32^3$ |
| $-12$ | $\sqrt{-3}$ | $54\,000 = 2 \cdot 30^3$ |
| $-16$ | $2i$ | $287\,496 = 66^3$ |
| $-19$ | $(-1 + \sqrt{-19})/2$ | $-884\,736 = -96^3$ |
| $-27$ | $(-1 + \sqrt{-27})/2$ | $-12\,288\,000 = -3 \cdot 160^3$ |
| $-28$ | $\sqrt{-7}$ | $16\,581\,375 = 255^3$ |
| $-43$ | $(-1 + \sqrt{-43})/2$ | $-884\,736\,000 = -960^3$ |
| $-67$ | $(-1 + \sqrt{-67})/2$ | $-147\,197\,952\,000 = -5280^3$ |
| $-163$ | $(-1 + \sqrt{-163})/2$ | $-262\,537\,412\,640\,768\,000 = -640\,320^3$ |

Tablo, $h(D) = 1$ olan 13 tekil modülü listeler. Bunlar `J` ile 256 bitte hesaplanmıştır. Her birinin gösterilen tam sayıya uzaklığı $10^{-30}$'dan küçüktür. @fig:cmul-class-one köklerini $F$ içine yerleştirir, @fig:cmul-j-values ise onları $e^{\pi\sqrt{|D|}}$ ile karşılaştırır.

::: figure fig:cmul-class-one {fig=t4-cmul-class-one width=0.6}
$h(D) = 1$ olan 13 indirgenmiş formun $\tau_f$ kökleri, temel bölge $F$ içinde (boyalı). $D$'nin tek sayı olduğu sekiz kök, $D = -3$ için $\omega$'dan başlayarak $\sqrt{163}/2 \approx 6.38$ yüksekliğindeki $(-1 + \sqrt{-163})/2$'ye kadar, $\operatorname{Re}\tau = -1/2$ sol kenarı üzerinde durur. $D$'nin çift sayı olduğu beş kök, $i$'den $\sqrt{-7}$'ye kadar sanal eksen üzerinde durur.
:::

::: figure fig:cmul-j-values {fig=t4-cmul-j-values width=0.85}
$h(-d) = 1$ olan ve tek sayı olan yedi $d = 7, 11, 19, 27, 43, 67, 163$ değeri için $|j((1 + \sqrt{-d})/2)|$ değerleri (noktalar), $\sqrt d$'ye karşı logaritmik ölçekte ve $e^{\pi\sqrt d}$ eğrisi (düz çizgi) ile birlikte. Bu j-değerlerinin her biri negatiftir. $|j|/e^{\pi\sqrt d}$ oranı $d = 7$ için yaklaşık $0.83$'tür ve $d = 163$ için 1'den $10^{-14}$'ten az farklıdır. $j = 0$ olan $d = 3$ durumu dışarıda bırakılmıştır.
:::

::: check chk:cmul-j-values
1. Endomorfizma halkası $\mathbb{Z}[\sqrt{-3}]$ olan eğriyi hangi indirgenmiş form verir ve j-değişmezi nedir?
2. $b = 0$ ya da $b = a$ olduğunda $j(\tau_f)$ neden gerçektir?
3. $\mathbb{C}$ üzerinde endomorfizma halkası $\mathbb{Z}[\sqrt{-5}]$ olan eğrilerin kaç izomorfizma sınıfı vardır?
:::
