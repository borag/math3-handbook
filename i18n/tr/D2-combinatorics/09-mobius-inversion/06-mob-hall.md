---
title: Hall teoremi ve kolyeler
source: content/D2-combinatorics/09-mobius-inversion/06-mob-hall.md
source_hash: "32850f5d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İndirgeme bağıntısı $\mu(s, t)$ değerini $t$'nin altındaki değerlerden hesaplar. P. Hall, $[s, t]$ aralığına bir bütün olarak bakan bir formül buldu: $\mu(s, t)$, bu aralıktaki zincirlerin işaretleri sırayla değişen bir sayımıdır. Kısmın ikinci yarısı Bölüm 7'deki kolyelere döner. Bölenler üzerindeki Möbius ters çevirmesi, periyodik olmayan kolyeleri, Lyndon kelimelerini ve $\mathbb{F}_p$ üzerindeki indirgenemez polinomları sayar.

## Zincirler ve Möbius fonksiyonu

::: theorem thm:mob-hall (Hall teoremi) {lean="none: needs chains in the incidence algebra, long"}
Yerel sonlu bir kısmi sıralı kümede $s < t$ olsun ve $c_i$, $s = u_0 < u_1 < \dots < u_i = t$ biçimindeki $i$ uzunluklu zincirlerin sayısı olsun. O zaman şu eşitlik vardır:
$$ \mu(s, t) = -c_1 + c_2 - c_3 + \dots = \sum_{i \ge 1} (-1)^i c_i . $$ {#eq:mob-hall}
:::

::: proof
$\eta = \zeta - \delta$ olsun. @prop:mob-zeta-powers gereğince $\eta^i(s, t) = c_i$ olur. $\ell$, $s$'den $t$'ye en uzun zincirin uzunluğu olsun. O zaman $i > \ell$ ve $[s, t]$ içindeki her $u \le v$ için $\eta^i(u, v) = 0$ olur. $\nu = \sum_{i=0}^{\ell} (-1)^i \eta^i$ olsun; burada $\eta^0 = \delta$. Toplam teleskopik olarak sadeleşir:
$$ \zeta \nu = (\delta + \eta) \sum_{i=0}^{\ell} (-1)^i \eta^i = \delta + (-1)^{\ell} \eta^{\ell + 1} , $$
ve son terim $[s, t]$ içindeki her $u \le v$ çifti üzerinde 0'dır. Yani $\zeta \nu$, $[s, t]$ üzerinde $\delta$ ile aynıdır. $f = \zeta$ için @eq:mob-inverse gereğince bu denklemler, $\zeta$'nın tersinin $[s, t]$ üzerindeki değerlerini tek tek belirler. Bu yüzden $\nu$, $[s, t]$ üzerinde $\mu$ ile aynıdır ve $(s, t)$ çiftinde bu eşitlik @eq:mob-hall ile aynıdır.
:::

@fig:mob-hall-chains içindeki resim, teoremi @fig:mob-recursion içindeki kısmi sıralı küme üzerinde kontrol eder. $B_k$ Boole kafesinde, $\varnothing$'dan $[k]$'ya giden $i$ uzunluklu bir zincir, $[k]$'nın elemanlarını boş olmayan $i$ grup hâlinde, sırayla ekler. Böylece $c_i = i! \, S(k, i)$ olur ve teorem $\sum_i (-1)^i i! \, S(k, i) = (-1)^k$ der. $i$ uzunluklu zincirler, Bölüm 8'deki $i$ bloklu sıralı küme bölüntüleridir.

::: figure fig:mob-hall-chains {fig=d2-mob-hall-chains width=1.0}
@fig:mob-recursion içindeki kısmi sıralı kümede $\hat{0}$'dan $\hat{1}$'e giden 7 zincir; her biri renkli bir yol olarak çizilmiştir. 1 uzunluklu zincirin işareti $-1$, 2 uzunluklu 4 zincirin işareti $+1$, 3 uzunluklu 2 zincirin işareti $-1$'dir. $-1 + 4 - 2 = 1$ toplamı $\mu(\hat{0}, \hat{1})$ değeridir.
:::

Hall teoreminin topolojide bir anlamı vardır. $\{u : s < u < t\}$ açık aralığının zincirleri simplekslerden kurulmuş bir uzay oluşturur ve $\mu(s, t)$ bu uzayın indirgenmiş Euler karakteristiğidir. Kısmi sıralı kümeler ve kafesler üzerine sonraki bir cilt bu bakış açısını kullanır. Burada teoremi saymak ve sınırlamak için kullanırız: $\lvert \mu(s, t) \rvert$, $s$'den $t$'ye giden zincirlerin sayısından fazla değildir.

## İlkel kelimeler ve Lyndon kelimeleri

$0 < 1 < \dots < k - 1$ olacak biçimde $k$ harfli bir alfabe seçin. Bölüm 7'deki gibi, $w_1 w_2 \cdots w_n$ kelimesinin bir döndürmesi $w_{j+1} \cdots w_n w_1 \cdots w_j$ kelimesidir ve kolye, kelimelerin döndürme farkıyla bir sınıfıdır.

::: definition def:mob-lyndon (İlkel kelimeler ve Lyndon kelimeleri)
$n \ge 1$ uzunluklu bir $w$ kelimesi, daha kısa bir $u$ kelimesinin $m \ge 2$ için $u^m = u u \cdots u$ kuvveti değilse ilkeldir. Bir ilkel kelimenin döndürme farkıyla sınıfına **ilkel kolye** (primitive necklace) denir. Sözlük sırasında kendi diğer döndürmelerinin her birinden küçük olan ilkel kelimeye **Lyndon kelimesi** (Lyndon word) denir.
:::

::: lean def:mob-lyndon
:::

$0001$, $0011$ ve $0111$ kelimeleri Lyndon kelimeleridir. $0101 = (01)^2$ kelimesi ilkel değildir. $0010$ ilkeldir ama Lyndon kelimesi değildir, çünkü $0001$ döndürmesi ondan küçüktür. @fig:mob-lyndon içindeki resim, 4 uzunluklu ikili kolyeleri gösterir.

::: figure fig:mob-lyndon {fig=d2-mob-lyndon width=1.0}
4 uzunluklu 6 ikili kolye; her biri bir çember üzerinde dört boncuk olarak çizilmiş ve döndürmeleri altına yazılmıştır. 3 ilkel kolye renklidir ve Lyndon kelimeleri $0001$, $0011$ ve $0111$ en üsttedir. $0000$, $1111$ ve $0101$ kolyeleri daha kısa kelimelerin kuvvetleridir ve 4'ten az döndürmeleri vardır.
:::

::: lemma lem:mob-primitive (İlkel kökler) {lean="none: primitive roots of words, long"}
$n \ge 1$ uzunluklu her $w$ kelimesi, uzunluğu $n$'yi bölen bir $d$ sayısı olan tek bir $u$ ilkel kelimesi için $u^{n/d}$ biçimindedir. $n$ uzunluklu bir ilkel kelimenin $n$ farklı döndürmesi vardır ve bunların hepsi ilkeldir.
:::

::: proof
$\rho$, bir kelimeyi bir yer döndürsün. @thm:smb-cycle teoreminin ispatı, $\rho^j w = w$ olan $j$ değerlerinin bu özelliği sağlayan en küçük $d > 0$ sayısının katları olduğunu, $d \mid n$ olduğunu ve $w$'nin $d$ harfli bir $u$ bloğunun $n/d$ kez tekrarı olduğunu gösterir. $u = v^e$ ve $e \ge 2$ ise $\rho^{d/e} w = w$ olur; bu, $d$ seçimine aykırıdır. Demek ki $u$ ilkeldir. $w = (u')^{n/d'}$ ve $u'$ ilkel ise $\rho^{d'} w = w$ olur, bu yüzden $d \mid d'$ ve $u' = u^{d'/d}$ olur. $u'$ ilkel olduğundan $d' = d$ ve $u' = u$ bulunur.

Bir $w$ kelimesinin tam olarak $d$ farklı döndürmesi vardır, bu yüzden ilkel bir kelimenin $n$ döndürmesi vardır. $u^m$ kelimesinin bir döndürmesi, $u'$ kelimesi $u$'nun bir döndürmesi olmak üzere $(u')^m$ biçimindedir. Bu yüzden ilkel bir kelimenin döndürmeleri ilkeldir.
:::

::: theorem thm:mob-lyndon-count (Lyndon kelimelerini saymak) {lean="none: rests on lem:mob-primitive and Lyndon factorization"}
$k$ harf üzerinde $n$ uzunluklu Lyndon kelimelerinin sayısı şudur:
$$ M_k(n) = \frac{1}{n} \sum_{d \mid n} \mu(d) \, k^{n/d} . $$ {#eq:mob-lyndon}
Bu sayı aynı zamanda $k$ harf üzerinde $n$ uzunluklu ilkel kolyelerin sayısıdır.
:::

::: proof
$P(n)$, $n$ uzunluklu ilkel kelimelerin sayısı olsun. @lem:mob-primitive gereğince $k^n$ kelimenin her biri, uzunluğu $n$'yi bölen bir $d$ sayısı olan tek bir $u$ ilkel kelimesi için $u^{n/d}$ biçimindedir. Bu yüzden $k^n = \sum_{d \mid n} P(d)$ olur ve @eq:mob-classical, $P(n) = \sum_{d \mid n} \mu(n/d) \, k^d$ sonucunu verir. Lemma gereğince her ilkel kolye $n$ ilkel kelime içerir, dolayısıyla $P(n)/n$ ilkel kolye vardır. $n$ döndürme farklı olduğundan her birinin tek bir Lyndon kelimesi, yani en küçük üyesi vardır. $d \mapsto n/d$ değişikliği @eq:mob-lyndon sonucunu verir.
:::

$k = 2$ ve $n = 6$ için $M_2(6) = (64 - 8 - 4 + 2)/6 = 9$ olur. $n$ uzunluklu bir kolye, $u$'nun kolyesi ilkel ve uzunluğu $n$'yi bölen bir $d$ sayısı olmak üzere $u^{n/d}$ kelimesinin sınıfıdır. Bu yüzden bütün kolyelerin sayısı $\sum_{d \mid n} M_k(d)$ olur; $k = 2$ ve $n = 6$ için bu $2 + 1 + 2 + 9 = 14$ eder; bu, @eq:smb-necklaces formülünün Euler phi fonksiyonuyla bulduğu sonuçtur.

## Duval algoritması

Lyndon kelimeleri bütün kelimeleri kurar. K.-T. Chen, R. H. Fox ve R. C. Lyndon'un bir teoremine göre her kelime, sözlük sırasında $\ell_1 \ge \ell_2 \ge \dots \ge \ell_m$ olan Lyndon kelimelerinin $w = \ell_1 \ell_2 \cdots \ell_m$ çarpımıdır ve bu yazılış tek türlüdür. Bu yazılışa [Lyndon çarpanlarına ayırma]{.idx} denir; onu ispatsız kullanırız. J.-P. Duval 1983'te bunu doğrusal zamanda bulan bir algoritma verdi [@duval1983].

::: algorithm alg:mob-duval (Duval algoritması)
1. girdi: $w_0 w_1 \cdots w_{n-1}$ kelimesi
2. $i \gets 0$
3. $i < n$ olduğu sürece:
4. | $j \gets i + 1$, $k \gets i$
5. | $j < n$ ve $w_k \le w_j$ olduğu sürece:
6. | | $w_k < w_j$ ise $k \gets i$, değilse $k \gets k + 1$
7. | | $j \gets j + 1$
8. | $i \le k$ olduğu sürece:
9. | | $w_i \cdots w_{i + j - k - 1}$ çarpanını çıktı olarak verin ve $i \gets i + j - k$
10. çarpanları çıktı sırasıyla döndürün
:::

Döngüde, yani 5., 6. ve 7. satırlarda, $w_i \cdots w_{j-1}$ parçası, uzunluğu $j - k$ olan bir Lyndon kelimesinin kuvveti ve ardından o kelimenin bir önekidir. 8. satır Lyndon kelimesinin kopyalarını çıktı olarak verir, geri kalan yeniden okunur. Her harf sınırlı sayıda karşılaştırılır, bu yüzden algoritma $O(n)$ karşılaştırma kullanır. Bir kelime ancak ve ancak algoritma tek bir çarpan döndürüyorsa Lyndon kelimesidir. `examples/D2/poset` içindeki `LyndonWords` bu testle Lyndon kelimelerini listeler ve testi $k \le 3$ ve $n \le 10$ için @eq:mob-lyndon formülünü kontrol eder:

```go file=examples/D2/poset/poset.go region=duval
i := 0
for i < n {
    j, k := i+1, i
    for j < n && w[k] <= w[j] {
        if w[k] < w[j] {
            k = i
        } else {
            k++
        }
        j++
    }
    for i <= k {
        out = append(out, w[i:i+j-k])
        i += j - k
    }
}
```

## İndirgenemez polinomlar

Aynı sayım cebirde de karşımıza çıkar. $\mathbb{F}_p$ üzerindeki bir polinomun baş katsayısı 1 ise polinom monik, derecesi en az 1 ise ve daha küçük dereceli iki polinomun çarpımı değilse indirgenemezdir. Cebirden şu bilgiyi alırız: her monik polinom, çarpanların sırası farkıyla tek türlü olarak monik indirgenemez polinomların çarpımıdır.

::: corollary cor:mob-irreducible-count (İndirgenemez polinomlar) {lean="none: the count of irreducible polynomials over `F_p` is not in Mathlib; long"}
$I_n$, $\mathbb{F}_p$ üzerinde $n$ dereceli monik indirgenemez polinomların sayısı olsun. O zaman şu eşitlikler vardır:
$$ p^n = \sum_{d \mid n} d \, I_d \quad \text{ve} \quad I_n = \frac{1}{n} \sum_{d \mid n} \mu(d) \, p^{n/d} = M_p(n) . $$
Özel olarak her $n \ge 1$ için $I_n \ge 1$ olur.
:::

::: proof
$\mathcal{I}$, büyüklük olarak derecenin alındığı monik indirgenemez polinomlar sınıfı olsun. Tek türlü çarpanlara ayırma gereğince monik polinomlar, $\mathcal{I}$ elemanlarının çoklu kümeleridir ve $n$ dereceli $p^n$ tane vardır. @thm:smb-multiset gereğince şu eşitlik vardır:
$$ \frac{1}{1 - p x} = \exp \Bigl( \sum_{m \ge 1} \frac{I(x^m)}{m} \Bigr) . $$
@lem:smb-exp-log ile iki tarafın logaritmasını alın. Sol taraf $\sum_n p^n x^n / n$ verir ve sağ tarafta $x^n$'nin katsayısı $\sum_{d \mid n} I_d / (n/d)$ olur. $n$ ile çarparak $p^n = \sum_{d \mid n} d \, I_d$ bulunur. Sonra @eq:mob-classical, $n I_n = \sum_{d \mid n} \mu(n/d) \, p^d$ verir; bu da $n M_p(n)$'dir.

$n \ge 2$ için $d = n$ terimi $p^n$'dir ve diğer terimlerde $d \le n/2$ olur. Bunların mutlak değerlerinin toplamı en çok $p + p^2 + \dots + p^{\lfloor n/2 \rfloor} < p^{\lfloor n/2 \rfloor + 1} \le p^n$ kadardır. Bu yüzden $n I_n > 0$ olur. $n = 1$ için $I_1 = p$ bulunur.
:::

$p = 2$ için $I_1, \dots, I_6$ sayıları $2, 1, 2, 3, 6, 9$'dur ve ikili Lyndon kelimeleriyle aynıdır. $\mathbb{F}_2$ üzerinde 2 dereceli tek indirgenemez polinom $x^2 + x + 1$'dir. Cebir üzerine sonraki bir cilt, $n$ dereceli bir indirgenemez polinomdan $p^n$ elemanlı bir cisim kurar ve bu sonuç her $n$ için böyle bir polinomun var olduğunu gösterir.

::: check chk:mob-hall
1. $\Pi_3$ içinde $\hat{0}$'dan $\hat{1}$'e giden zincirleri sayın ve @eq:mob-hall formülünü kontrol edin.
2. 5 uzunluklu ikili Lyndon kelimelerini listeleyin ve sayılarını @eq:mob-lyndon ile karşılaştırın.
3. $p = 3$ için $I_4$ değerini bulun.
:::
