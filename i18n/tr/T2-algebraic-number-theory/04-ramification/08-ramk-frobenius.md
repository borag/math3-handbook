---
title: "Frobenius elemanı"
source: content/T2-algebraic-number-theory/04-ramification/08-ramk-frobenius.md
source_hash: "05812499"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathfrak{p}$ dallanmamış ise eylemsizlik grubu $1$'dir ve ayrışma grubu, kalan sınıfı cisimlerinin Galois grubudur. O grubun yeğlenen bir üreteci vardır: kuvvet alma dönüşümü. Demek ki dallanmamış bir asal, Galois grubunun bir elemanını verir. Bu kısımda onu hesaplıyoruz ve o, $20$ modülündeki örüntüyü açıklıyor.

## Tanım

$L/K$ bir Galois genişlemesi olsun ve $\mathfrak{P}$, $L$'nin, $K$'nin dallanmamış bir $\mathfrak{p}$ asalının üstündeki bir asalı olsun. $k$ ve $\ell$ kalan sınıfı cisimleri olsun. $\operatorname{Gal}(\ell/k)$ grubu devirlidir ve onu $x \mapsto x^{\operatorname{N}\mathfrak{p}}$ dönüşümü üretir (A5, @thm:ffld-galois-cyclic). $e = 1$ ile @prop:ramk-decomposition gereğince $D(\mathfrak{P}) \to \operatorname{Gal}(\ell/k)$ bir izomorfizmadır.

::: definition def:ramk-frobenius (Frobenius elemanı)
$\operatorname{Frob}_{\mathfrak{P}}$ **Frobenius elemanı** (Frobenius element), $D(\mathfrak{P})$'nin şunu sağlayan biricik $\sigma$ elemanıdır:
$$ \sigma(x) \equiv x^{\operatorname{N}\mathfrak{p}} \pmod{\mathfrak{P}} \quad \text{şunların her biri için: } x \in \mathcal{O}_L . $$ {#eq:ramk-frobenius}
:::

::: lean def:ramk-frobenius
:::

$G$'nin @eq:ramk-frobenius koşulunu sağlayan bir $\sigma$ elemanı $D(\mathfrak{P})$'dedir, çünkü $x \in \mathfrak{P}$, $\sigma(x) \in \mathfrak{P}$ verir. Demek ki denkliği kontrol etmek yeter. Hemen üç olgu çıkar.

- *$\operatorname{Frob}_{\mathfrak{P}}$'nin mertebesi $f$'dir.* Demek ki $\mathfrak{p}$ ancak ve ancak $\operatorname{Frob}_{\mathfrak{P}} = 1$ ise $L$'de tam parçalanır.
- *$\tau \in G$ için $\operatorname{Frob}_{\tau\mathfrak{P}} = \tau\operatorname{Frob}_{\mathfrak{P}}\tau^{-1}$'dir.* Demek ki $\mathfrak{p}$, bir elemanı değil, $G$'nin bir eşlenik sınıfını, $\mathfrak{p}$'nin Frobenius sınıfını belirler. $G$ değişmeli ise sınıfın yalnız bir elemanı vardır ve $\operatorname{Frob}_{\mathfrak{p}}$ yazıyoruz.
- *$E$, $K$ üzerinde Galois ve $K \subseteq E \subseteq L$ ise $\operatorname{Frob}_{\mathfrak{P}}$'nin $E$'ye kısıtlaması, $\mathfrak{P} \cap E$'nin Frobenius elemanıdır.* $x \in \mathcal{O}_E$ için denklik $\mathfrak{P} \cap E$ modülünde geçerlidir.

## Yeniden Dedekind teoremi

A5, $p$'nin Frobenius sınıfını bir polinom için, @thm:cgal-dedekind ile tanımladı. Oradaki sınıf, aşağıdaki argüman gereğince, bu kısımdaki Frobenius sınıfıdır. O ispat, $\bar f$'nin $\beta_i$ köklerini herhangi bir sırayla alır. $\beta_i$'nin yerine $\beta_{\rho(i)}$ konursa $T$, $\rho^{-1}T$ olur ve $\pi$, $\rho^{-1}\pi\rho$ olur. Demek ki $\tau_0^{-1}\pi\tau_0$ aynı kalır ve sıra önemli değildir. $a_1, \dots, a_n$, $f(x)$'in kökleri olsun. $p$'nin üstünde bir $\mathfrak{P}$ asalı alın ve $\beta_i$, $a_i$'nin $\mathfrak{P}$ modülündeki sınıfı olsun. O zaman o ispattaki, $G$ üzerinden çarpım, $\mathfrak{P}$ modülünde, aynı $G$ kümesi üzerinden çarpıma indirgenir. Demek ki orada $T = G$'dir ve $\tau_0 = 1$ alabiliriz. O zaman $p$'nin sınıfı, $\beta_i^p = \beta_{\pi(i)}$ olan $\pi$ permütasyonunun sınıfıdır ve @eq:ramk-frobenius gereğince bu, köklerin bir permütasyonu olarak $\operatorname{Frob}_{\mathfrak{P}}$'dir. Teorem, bu bölümün diliyle şöyledir.

::: proposition prop:ramk-cycles (Devirler ve çarpanlar) {lean="none: the cycle type of the Frobenius on the roots needs the link between the factors of the polynomial modulo p and its splitting field, which Mathlib does not have"}
$f(x) \in \mathbb{Z}[x]$ monik ve kökleri birbirinden farklı olsun, $L$ onun parçalanma cismi olsun ve $p$, $\operatorname{disc} f$'yi bölmeyen bir asal olsun. O zaman $p$, $L$'de dallanmamıştır. $L$'nin $p$'nin üstündeki her $\mathfrak{P}$ asalı için $\operatorname{Frob}_{\mathfrak{P}}$ elemanı $f$'nin köklerini devirler hâlinde permüte eder. Devirlerin uzunlukları, $f$'nin $p$ modülündeki indirgenemez çarpanlarının dereceleridir.
:::

::: proof
$a_1, \dots, a_n$ kökler olsun. Diskriminant, $i < j$ için $(a_i - a_j)^2$'lerin çarpımıdır. $\mathfrak{P} \cap \mathbb{Z} = p\mathbb{Z}$ olduğundan $\mathfrak{P}$'de değildir. Demek ki $\ell = \mathcal{O}_L/\mathfrak{P}$ içindeki $\bar a_i$ sınıfları birbirinden farklıdır ve $\bar f$'nin kökleridir. $\sigma \in I(\mathfrak{P})$ olsun. O zaman $\mathfrak{P}$ modülünde $\sigma(a_i) \equiv a_i$'dir ve $\sigma(a_i)$ bir köktür, dolayısıyla bütün $i$'ler için $\sigma(a_i) = a_i$ olur. O hâlde $\sigma = 1$ ve $e = \lvert I(\mathfrak{P}) \rvert = 1$ olur.

@eq:ramk-frobenius gereğince ancak ve ancak $\bar a_i^{\,p} = \bar a_j$ ise $\operatorname{Frob}_{\mathfrak{P}}(a_i) = a_j$ olur. Demek ki devirler, $x \mapsto x^p$ dönüşümünün $\bar f$'nin kökleri üzerindeki yörüngeleridir. A5, @prop:ffld-conjugates gereğince her yörünge, tek bir indirgenemez çarpanın köklerinin kümesidir ve uzunluğu çarpanın derecesidir.
:::

$f(x)$ indirgenemez ve $a$ bir kökü ise $p$, $a$'nın indeksini bölmez. Demek ki @thm:ramk-kummer-dedekind gereğince devir uzunlukları, $\mathbb{Q}(a)$'da $p$'nin üstündeki asalların kalan sınıfı dereceleridir de. Kübik bir polinom için bu, çarpanlara ayırma gerektirmeyen bir algoritma verir. Bir Frobenius elemanı, $f$'nin $\mathbb{F}_p$'deki her kökü için bir kökü sabit bırakır ve bunlar $\gcd(x^p - x, f)$'nin kökleridir.

::: algorithm alg:ramk-frobenius (Bir kübik için Frobenius devirleri) {lean="none: the algorithm reads the cycles of the Frobenius from the factors modulo p, a link that Mathlib does not have"}
Girdi: $\mathbb{Z}$ üzerinde monik bir kübik $f$ polinomu ve $\operatorname{disc} f$'yi bölmeyen bir $p$ asalı. Çıktı: $p$'nin bir Frobenius elemanının $f$'nin kökleri üzerindeki devirlerinin uzunlukları.

```go file=examples/T2/splitting/splitting.go region=frobenius
// Frobenius returns the lengths of the cycles in which a Frobenius element
// of p permutes the roots of the monic cubic f. The prime p must not divide
// the discriminant of f.
func Frobenius(f Poly, p int64) []int {
    pow, sq := Poly{1}, Poly{0, 1}
    for n := p; n > 0; n /= 2 { // pow = x^p mod f
        if n%2 == 1 {
            _, pow = pow.Mul(sq).DivMod(f, p)
        }
        _, sq = sq.Mul(sq).DivMod(f, p)
    }
    a, b := f.Mod(p), pow.Sub(Poly{0, 1}).Mod(p)
    for len(b) > 0 { // a becomes the gcd, with the roots of f in F_p
        _, r := a.DivMod(b, p)
        a, b = b, r
    }
    switch a.Deg() {
    case 3:
        return []int{1, 1, 1}
    case 1:
        return []int{1, 2}
    default:
        return []int{3}
    }
}
```
:::

$x$'in $f$ modülündeki kuvvetleri yaklaşık $\log_2 p$ kare alma gerektirir, dolayısıyla $p$ büyük olabilir. $f$'nin grubu $S_3$ olduğunda devir uzunlukları sınıfı belirler. $A_3$ olduğunda, mertebesi $3$ olan ve iki ayrı sınıf olan iki elemanı birbirinden ayırmazlar.

## Birim kökler

$\mathbb{Q}(\zeta_n)$'de Frobenius elemanının bir formülü vardır. Bu cismin grubu, $(\mathbb{Z}/n\mathbb{Z})^\times$'teki $a$ sınıfları için $\sigma_a \colon \zeta_n \mapsto \zeta_n^a$ otomorfizmalarından oluşur (A5, @thm:cycl-galois-group).

::: theorem thm:ramk-cyclotomic (Siklotomik bir cisimde asallar)
$p$, $n$'yi bölmeyen bir asal olsun. O zaman $p$, $\mathbb{Q}(\zeta_n)$'de dallanmamıştır ve $\operatorname{Frob}_p = \sigma_p$'dir. $f$ kalan sınıfı derecesi, $p$'nin $n$ modülündeki mertebesidir ve $p$'nin üstünde $g = \varphi(n)/f$ asal vardır. Özel olarak $p$ ancak ve ancak $p \equiv 1 \pmod n$ ise tam parçalanır.
:::

::: proof
$\zeta = \zeta_n$ ve $\mathfrak{P}$, $p$'nin üstündeki bir asal olsun. $x^n - 1$ polinomunun türevi $nx^{n-1}$'dir ve $\zeta^n = 1$'dir. Kökleri $\zeta^i$'lerdir, dolayısıyla $\prod_{i \neq j}(\zeta^i - \zeta^j) = \prod_i n\zeta^{i(n-1)}$, $\pm n^n$'dir. Demek ki $p$, $\operatorname{disc}(x^n - 1)$'i bölmez. @prop:ramk-cycles gereğince $p$ dallanmamıştır ve $\zeta$'nın kuvvetlerinin $\mathfrak{P}$ modülündeki sınıfları birbirinden farklıdır. $\operatorname{Frob}_{\mathfrak{P}}$ elemanı $\zeta$'yı, $\zeta$'nın $\zeta^p$'ye denk olan bir kuvvetine gönderir. Demek ki $\zeta$'yı $\zeta^p$'ye gönderir ve $\sigma_p$'dir. $\sigma_p$'nin mertebesi, $p$'nin $(\mathbb{Z}/n\mathbb{Z})^\times$'teki mertebesidir. Gerisi @eq:ramk-efg eşitliğidir.
:::

::: lean thm:ramk-cyclotomic
:::

Bu, yine A5'in $p$ modülünde $\Phi_n$ üzerine teoremidir (@thm:cycl-mod-q). @ex:ramk-zeta5 örneğinde gördüğümüzü ispatlar. $\mathbb{Q}(\zeta_n)$'nin tam sayılar halkasını gerektirmedi. Bölüm 9, bu halkanın her $n$ için $\mathbb{Z}[\zeta_n]$ olduğunu gösterir.

::: example ex:ramk-zeta23 (İki siklotomik cisim)
$\mathbb{Q}(\zeta_7)$'de $p$'nin Frobenius elemanı, $\zeta_7$'nin üslerini $p$ ile çarpar (@fig:ramk-frobenius). Demek ki $2$ için $f = 3$ ve $g = 2$'dir, $3$ atıldır, $13 \equiv -1$ için $f = 2$ ve $g = 3$'tür, $29 \equiv 1$ ise tam parçalanır.

$\mathbb{Q}(\zeta_{23})$'te $2^{11} - 1 = 23 \cdot 89$ olduğundan $2$ asalının $23$ modülündeki mertebesi $11$'dir. Demek ki normu $2^{11} = 2048$ olan iki asalla $(2) = \mathfrak{p}\mathfrak{q}$ olur. Bu, $\mathbb{Q}(\zeta_p)$'ler arasında tek türlü çarpanlamanın ilk kez bozulduğu cisimdir ve Bölüm 9 bu iki asala geri döner.
:::

::: figure fig:ramk-frobenius {fig=t2-ramk-frobenius width=0.95}
$p = 2, 3, 13, 29$ için, $p$'nin yedinci birim kökler üzerindeki Frobenius elemanı, $\zeta \mapsto \zeta^p$. $k$ sayısı $\zeta^k$'nin yerini tutar. Elemanın mertebesi, devirlerin uzunluğudur: $3$, $6$, $2$ ve $1$; ve bu, $p$'nin $\mathbb{Q}(\zeta_7)$'deki kalan sınıfı derecesidir.
:::

Şimdi $E$, $\mathbb{Q}(\zeta_n)$'nin herhangi bir alt cismi olsun. $p$'nin $E$'deki Frobenius elemanı $\sigma_p$'nin kısıtlamasıdır. Demek ki *$p \nmid n$ için $p$'nin $E$'deki biçimi yalnızca $n$ modülünde $p$'ye bağlıdır*. Asal, ancak ve ancak sınıfı, $\sigma_a$'nın $E$ üzerinde birim dönüşüm olduğu $a$'ların alt grubundaysa tam parçalanır. $E = \mathbb{Q}(\sqrt{-5})$ için $n = 20$ alıyoruz, çünkü $i$ ve $\sqrt5$, $\mathbb{Q}(\zeta_{20})$'dedir. $\sigma_a(i) = i^a$'dır. A5, @prop:cycl-quadratic-subfield gereğince ancak ve ancak $a \equiv \pm 1 \pmod 5$ ise $\sigma_a(\sqrt5) = \sqrt5$ olur. Demek ki $\sigma_a$, tam olarak $a = 1, 3, 7, 9$ için $\sqrt{-5}$'i sabit bırakır. Bu, Kısım 1'in aradığı homomorfizmadır ve $20$ sayısı, $\sqrt{-5}$, $20$-nci birim köklerin bir toplamı olduğu için oradadır. Bu kez karşılıklılık yasasını kullanmadık.

## Karesel karşılıklılık

::: theorem thm:ramk-reciprocity (Frobenius elemanından karesel karşılıklılık)
$q$ tek sayı olan bir asal, $q^* = (-1)^{(q-1)/2}q$ ve $p \neq q$ bir asal olsun. $p$ tek sayı ise şu geçerlidir:
$$ \left(\frac{p}{q}\right) = \left(\frac{q^*}{p}\right) , \quad \text{yani} \quad \left(\frac{p}{q}\right)\left(\frac{q}{p}\right) = (-1)^{\frac{p-1}{2}\cdot\frac{q-1}{2}} . $$ {#eq:ramk-reciprocity}
Ayrıca $2$, ancak ve ancak $q \equiv \pm 1 \pmod 8$ ise $q$ modülünde bir karedir.
:::

::: proof
$\zeta = \zeta_q$ olsun. A5, @prop:cycl-quadratic-subfield gereğince $s = \sum_{a=1}^{q-1}\left(\frac aq\right)\zeta^a$ toplamı $s^2 = q^*$'ı sağlar. Demek ki $E = \mathbb{Q}(\sqrt{q^*})$, $\mathbb{Q}(\zeta)$'nın bir alt cismidir. $\sigma_p$'nin $E$'ye kısıtlamasına iki yoldan bakıyoruz.

Birincisi, $\sigma_p(s) = \sum_a \left(\frac aq\right)\zeta^{pa}$'dır. $b = pa$ ile $\left(\frac aq\right) = \left(\frac pq\right)\left(\frac bq\right)$, dolayısıyla $\sigma_p(s) = \left(\frac pq\right)s$ olur. Demek ki $\sigma_p$, ancak ve ancak $p$, $q$ modülünde bir kare ise $E$ üzerinde birim dönüşümdür.

İkincisi, $\sigma_p$, $p$'nin $\mathbb{Q}(\zeta)$'daki Frobenius elemanıdır, dolayısıyla kısıtlaması $p$'nin $E$'deki Frobenius elemanıdır. Ancak ve ancak $p$, $E$'de tam parçalanırsa birim dönüşümdür. $q^* \equiv 1 \pmod 4$'tür, dolayısıyla $p$, $d_E = q^*$'ı bölmez ve @prop:ramk-quadratic uygulanır. Tek sayı olan bir $p$ ancak ve ancak $\left(\frac{q^*}{p}\right) = 1$ ise tam parçalanır. $2$ asalı ancak ve ancak $q^* \equiv 1 \pmod 8$ ise, yani $q \equiv \pm 1 \pmod 8$ ise tam parçalanır.

İki cevap uyuşur. Tek sayı olan $p$ için bu, birinci eşitliktir. İkincisi $\left(\frac{-1}{p}\right) = (-1)^{(p-1)/2}$ ile çıkar (T1, @thm:qres-supplements).
:::

::: lean thm:ramk-reciprocity
:::

T1 yasanın iki ispatını verdi: @thm:rcp-reciprocity ile ve Gauss toplamlarıyla @sec:rcp-gauss-proof kısmında. $q$-uncu kuvveti almanın birim köklerin cismi üzerinde iki yoldan etki ettiğini belirtmişti. Bu artık kesin bir ifadedir. Yollardan biri $\sigma_p$'nin $\zeta$ üzerindeki etkisi, öteki $p$'nin kuadratik cisimdeki parçalanmasıdır. “$q^*$, $p$ modülünde bir kare midir?” sorusu sonsuz sayıda $p$ asalı hakkındadır ve cevabın $p$'ye göre bir periyodu vardır, çünkü $E$ bir siklotomik cismin içindedir.

::: check chk:ramk-frobenius
1. $\mathbb{Q}(\zeta_{15})$'te $p = 2$ için ve $\mathbb{Q}(\zeta_{20})$'de $p = 7$ için $f$ ve $g$'yi bulun.
2. $\mathbb{Q}(\zeta_8)$'in bir alt cismi olarak $\mathbb{Q}(\sqrt2)$'de hangi asallar tam parçalanır?
3. $L$, $x^3 - 2$'nin parçalanma cismi olsun. $5$, $7$ ve $31$'in Frobenius elemanlarının mertebesi nedir ve her Frobenius sınıfının kaç elemanı vardır?
:::
