---
title: "Ext"
source: content/A10-homological-algebra/05-ext-tor/03-exto-ext.md
source_hash: "0b9dc5cc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Hom'un türetilmiş funktörleri

$\mathcal{A}$, yeterince injektif nesnesi olan bir Abel kategorisi olsun, örneğin bir $R$ halkası üzerindeki sol modüller. Bir $M$ nesnesi için $\operatorname{Hom}(M, -)$ funktörü soldan tamdır (@thm:abc-hom-left-exact).

::: definition def:exto-ext (Ext funktörü)
$i$ dereceli **Ext funktörü** (Ext functor), $\operatorname{Hom}(M, -)$'nin sağ türetilmiş funktörüdür:
$$ \operatorname{Ext}_{\mathcal{A}}^i(M, N) = R^i\operatorname{Hom}(M, -)(N) = H^i(\operatorname{Hom}(M, I)) , $$ {#eq:exto-ext}
burada $N \to I$ bir injektif çözülümdür. $R$-modülleri için $\operatorname{Ext}_R^i(M, N)$ yazarız.
:::

::: lean def:exto-ext
:::

Demek ki $\operatorname{Ext}^0(M, N) = \operatorname{Hom}(M, N)$'dir. @thm:drvf-long-exact gereğince bir $0 \to N' \to N \to N'' \to 0$ kısa tam dizisi şunu verir:
$$ 0 \to \operatorname{Hom}(M, N') \to \operatorname{Hom}(M, N) \to \operatorname{Hom}(M, N'') \xrightarrow{\ \delta\ } \operatorname{Ext}^1(M, N') \to \operatorname{Ext}^1(M, N) \to \cdots . $$ {#eq:exto-ext-long}
Bir $M' \to M$ morfizması $\operatorname{Hom}(M, I) \to \operatorname{Hom}(M', I)$ verir, dolayısıyla $\operatorname{Ext}^i$, $M$'nin kontravaryant bir funktörüdür. $0 \to M' \to M \to M'' \to 0$ tam olsun. Her $\operatorname{Hom}(-, I^n)$ iki yandan tamdır, dolayısıyla $0 \to \operatorname{Hom}(M'', I) \to \operatorname{Hom}(M, I) \to \operatorname{Hom}(M', I) \to 0$, komplekslerin bir tam dizisidir. Bu, ikinci uzun tam diziyi verir:
$$ 0 \to \operatorname{Hom}(M'', N) \to \operatorname{Hom}(M, N) \to \operatorname{Hom}(M', N) \xrightarrow{\ \delta\ } \operatorname{Ext}^1(M'', N) \to \operatorname{Ext}^1(M, N) \to \cdots . $$ {#eq:exto-ext-long-first}

## Denge ve işaret

::: theorem thm:exto-ext-balance (Ext'in dengesi) {lean="none: the proof is long and is left to a later pass"}
$N \to I$ bir injektif çözülüm, $P \to M$ de bir projektif çözülüm olsun. O zaman
$$ \operatorname{Hom}(M, I) \to \operatorname{Hom}^\bullet(P, I) \leftarrow \operatorname{Hom}^\bullet(P, N) $$ {#eq:exto-ext-balance}
kuazi izomorfizmalardır. Demek ki bütün $i$ için $\operatorname{Ext}^i(M, N) \cong H^i(\operatorname{Hom}^\bullet(P, N)) = \operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(P, N[i])$'dir; bu, $M$ ve $N$'de doğaldır ve izomorfizmalar iki $\delta$ morfizmasıyla da değişmelidir.
:::

::: proof
@thm:chcx-hom-cohomology gereğince $i$ derecesindeki kohomoloji grupları şu homotopi sınıfı gruplarıdır:
$$ \operatorname{Hom}_{\mathsf{K}}(M, I[i]) \to \operatorname{Hom}_{\mathsf{K}}(P, I[i]) \leftarrow \operatorname{Hom}_{\mathsf{K}}(P, N[i]) . $$
$I[i]$ kompleksi injektif nesnelerden oluşur ve alttan sınırlıdır, $P \to M$ de bir kuazi izomorfizmadır. Demek ki birinci dönüşüm birebir örtendir (@prop:resl-qis-hom). $N[i] \to I[i]$ morfizması bir kuazi izomorfizmadır, $P$ de projektif nesnelerden oluşur ve üstten sınırlıdır. Demek ki ikinci dönüşüm birebir örtendir (@cor:resl-complex-projective).

$M$ ve $N$'nin morfizmalarının kaldırmaları üç kompleksin hepsi üzerinde etki eder, dolayısıyla dönüşümler doğaldır. Birinci $\delta$ için $N'$, $N$, $N''$'nin, komplekslerin bir tam dizisini oluşturan injektif çözülümlerini seçin (@thm:resl-horseshoe). İkincisi için projektif çözülümleri bu biçimde seçin. O zaman @eq:exto-ext-balance, komplekslerin kısa tam dizilerinin bir morfizma çifti olur ve @prop:lexh-natural uygulanır.
:::

$\operatorname{Hom}^\bullet(P, N)$ kompleksinin terimleri $\operatorname{Hom}(P_n, N)$'dir ve @eq:chcx-hom-complex gereğince diferansiyeli şudur:
$$ d(f) = (-1)^{n+1} f d \qquad \text{burada } f \in \operatorname{Hom}(P_n, N) . $$ {#eq:exto-ext-sign}
Birçok kitap işareti atar ve $f \mapsto fd$ kullanır. Koçevrimler ve kosınırlar aynıdır, dolayısıyla gruplar da aynıdır. Ama $\delta$ morfizmaları değişir. İşaretsiz kompleksten işaretli olana giden bir izomorfizma şudur:
$$ f \mapsto \varepsilon_n f, \qquad \varepsilon_n = (-1)^{n(n+1)/2} , $$ {#eq:exto-epsilon}
çünkü $\varepsilon_{n+1} = (-1)^{n+1}\varepsilon_n$'dir. $\varepsilon_0, \varepsilon_1, \dots$ işaretleri $+, -, -, +, +, -, -, \dots$'dir.

$\mathcal{A}$'nın yeterince projektif nesnesi varsa, ama yeterince injektif nesnesi yoksa $\operatorname{Ext}^i(M, N)$'yi $H^i(\operatorname{Hom}^\bullet(P, N))$ olarak tanımlarız. İkisi de varsa teorem iki tanımın uyuştuğunu söyler.

::: example ex:exto-opening (Açılıştaki soru)
$\mathbb{Z}/n$'nin $\mathbb{Z} \xrightarrow{n} \mathbb{Z}$ çözülümü, her $B$ değişmeli grubu için şunu verir:
$$ \operatorname{Hom}(\mathbb{Z}/n, B) = {}_nB, \qquad \operatorname{Ext}^1(\mathbb{Z}/n, B) = B/nB, \qquad \operatorname{Ext}^i(\mathbb{Z}/n, B) = 0 \ \text{ şu değerlerin her biri için: } i \geq 2 . $$ {#eq:exto-ext-cyclic}
Demek ki $\operatorname{Ext}^1(\mathbb{Z}/4, \mathbb{Z}) = \mathbb{Z}/4$'tür. $M = \mathbb{Z}/4$ ve @eq:exto-opening dizisi için @eq:exto-ext-long içinde, $\operatorname{Hom}(\mathbb{Z}/4, \mathbb{Z}) \to \operatorname{Hom}(\mathbb{Z}/4, \mathbb{Z}/6)$'nın koçekirdeği, $6$'nın $\operatorname{Ext}^1(\mathbb{Z}/4, \mathbb{Z})$ üzerindeki çekirdeğidir. Bu, $\mathbb{Z}/4$ içindeki $\{0, 2\}$ kümesidir.
:::

$m, n \geq 1$ için $d = \gcd(m, n)$ koyun. @prop:exto-tor-z ve @eq:exto-ext-cyclic gereğince $\mathbb{Z}/m$ ve $\mathbb{Z}/n$'nin dört grubunun hepsi $\mathbb{Z}/d$'ye izomorftur: tensör çarpımı, $\operatorname{Tor}_1$, $\operatorname{Hom}$ ve $\operatorname{Ext}^1$. Aynı şey bütün sonlu değişmeli gruplar için de doğrudur, çünkü dört funktörün hepsi sonlu direkt toplamlarla değişmelidir. $\mathbb{Z}$ için ise geçerli değildir.

::: algorithm alg:exto-abelian (Sonlu üreteçli değişmeli grupların Tor ve Ext'i)
Girdi: sütunları $A$'nın ve $B$'nin bağıntıları olan tam sayı matrisleri. Çıktı: $A \otimes B$, $\operatorname{Tor}_1(A, B)$, $\operatorname{Hom}(A, B)$ ve $\operatorname{Ext}^1(A, B)$.

1. Smith normal biçimlerinden $a$, $b$ serbest ranklarını, $A$'nın $m_i$ ve $B$'nin $n_j$ değişmez çarpanlarını bulun.
2. $T$ bütün $\gcd(m_i, n_j)$'lerin listesi, $S_A$ her $m_i$'nin $b$ kopyasının listesi, $S_B$ de her $n_j$'nin $a$ kopyasının listesi olsun.
3. Bir rank ile bir listeden oluşan şu çiftleri döndürün: $(ab,\ T \cup S_A \cup S_B)$, $(0, T)$, $(ab,\ T \cup S_B)$ ve $(0,\ T \cup S_A)$.
:::

```go file=examples/A10/exto/abelian.go region=abelian
// Functors returns A tensor B, Tor_1(A, B), Hom(A, B) and Ext^1(A, B).
func Functors(a, b Group) (tensor, tor, hom, ext Group) {
    var t []int64
    for _, m := range a.Torsion {
        for _, n := range b.Torsion {
            if d := gcd(m, n); d > 1 {
                t = append(t, d)
            }
        }
    }
    sa := slices.Repeat(a.Torsion, b.Rank)
    sb := slices.Repeat(b.Torsion, a.Rank)
    free := a.Rank * b.Rank
    return Group{free, slices.Concat(t, sa, sb)}, Group{0, t},
        Group{free, slices.Concat(t, sb)}, Group{0, slices.Concat(t, sa)}
}
```

Dört funktörün hepsi iki değişkende de toplamsaldır, dolayısıyla devirli gruplar algoritmayı ispatlar.

## Ext ve projektif boyut

::: proposition prop:exto-dimension (Boyut ve Ext'in 0 olması) {lean="none: this library has not stated the test with one degree yet"}
$M$ ve $N$ modüller, $n \geq 0$ olsun.

1. Ancak ve ancak bütün $X$ modülleri için $\operatorname{Ext}_R^{n+1}(M, X) = 0$ ise $\operatorname{pd} M \leq n$'dir. O zaman bütün $i > n$ için $\operatorname{Ext}_R^i(M, X) = 0$'dır.
2. Ancak ve ancak bütün $X$ modülleri için $\operatorname{Ext}_R^{n+1}(X, N) = 0$ ise $\operatorname{id} N \leq n$'dir. O zaman bütün $i > n$ için $\operatorname{Ext}_R^i(X, N) = 0$'dır.
:::

::: proof
$M$'nin, uzunluğu en çok $n$ olan bir projektif çözülümü, @thm:exto-ext-balance gereğince $i > n$ için $\operatorname{Ext}_R^i(M, X) = 0$ verir. Tersine, bütün $X$ için $\operatorname{Ext}_R^{n+1}(M, X) = 0$ olsun ve $\Omega_n$ ile $\Omega_{n+1}$, $M$'nin bir $P$ projektif çözülümündeki syzygy modülleri olsun. $\operatorname{Hom}(-, X)$ funktörü için boyut kaydırma (@prop:drvf-shifting) $\operatorname{Ext}_R^1(\Omega_n, X) \cong \operatorname{Ext}_R^{n+1}(M, X) = 0$ verir. $X = \Omega_{n+1}$ alın. @eq:exto-ext-long-first gereğince $\operatorname{Hom}(P_n, \Omega_{n+1}) \to \operatorname{Hom}(\Omega_{n+1}, \Omega_{n+1})$ dönüşümü örtendir. Demek ki $\Omega_{n+1}$'in birim dönüşümü $P_n$'ye genişler ve $0 \to \Omega_{n+1} \to P_n \to \Omega_n \to 0$ parçalanır. Dolayısıyla $\Omega_n$ projektiftir ve @thm:resl-syzygy gereğince $\operatorname{pd} M \leq n$'dir.

Madde 2, $N$'nin bir injektif çözülümüyle dual önermedir.
:::

::: corollary cor:exto-pid (Bir esas ideal bölgesi üzerinde Ext) {lean="none: the proof is long and is left to a later pass"}
$R$ bir esas ideal bölgesi olsun. O zaman bütün $i \geq 2$ ve bütün modüller için $\operatorname{Ext}_R^i(M, N) = 0$'dır ve bir projektif modülün her alt modülü projektiftir.
:::

::: proof
$N$'yi injektif bir $I^0$ modülünün içine gömün. Bu modül bölünebilirdir, dolayısıyla $I^0/N$ bölüm modülü de bölünebilirdir ve @thm:injf-pid-divisible gereğince injektiftir. Demek ki $\operatorname{id} N \leq 1$'dir; bu, birinci iddiayı verir. $K$, bir $P$ projektif modülünün bir alt modülü olsun. @eq:exto-ext-long-first gereğince bütün $X$ için $\operatorname{Ext}_R^1(K, X) \cong \operatorname{Ext}_R^2(P/K, X) = 0$'dır. Demek ki $\operatorname{pd} K \leq 0$'dır.
:::

## Büyük bir Ext grubu

Sonlu üreteçli bir $A$ grubu için $\operatorname{Ext}^1(A, \mathbb{Z})$ grubu sonludur. $\mathbb{Q}$ için ise devasadır.

::: proposition prop:exto-ext-q-z (Rasyonel sayıların tam sayılarla Ext'i) {lean="none: the proof is long and is left to a later pass"}
Bir $0 \to \mathbb{Q} \to \operatorname{Hom}(\mathbb{Q}, \mathbb{Q}/\mathbb{Z}) \to \operatorname{Ext}_{\mathbb{Z}}^1(\mathbb{Q}, \mathbb{Z}) \to 0$ tam dizisi vardır. $\operatorname{Ext}_{\mathbb{Z}}^1(\mathbb{Q}, \mathbb{Z})$ grubu, kardinalitesi sürekliliğin kardinalitesi olan, $\mathbb{Q}$ üzerinde bir vektör uzayıdır. Demek ki $\mathbb{R}$ grubuna izomorftur.
:::

::: proof
Dizi, $\mathbb{Z}$'nin $\mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$ injektif çözülümü için @eq:exto-ext-long dizisidir, çünkü $\operatorname{Hom}(\mathbb{Q}, \mathbb{Z}) = 0$ ve $\operatorname{Hom}(\mathbb{Q}, \mathbb{Q}) = \mathbb{Q}$'dur. Sıfırdan farklı her tam sayı $\mathbb{Q}$ üzerinde bir izomorfizma olarak etki eder, dolayısıyla üç grubun hepsi üzerinde bir izomorfizma olarak etki eder ve bunlar $\mathbb{Q}$ üzerinde vektör uzaylarıdır.

$\mathbb{Q}$ grubu, $\frac{1}{n!}\mathbb{Z}$ gruplarının birleşimidir. Demek ki bir $f\colon \mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$ homomorfizması, $(n+1)x_{n+1} = x_n$ olan bir $x_n = f(1/n!)$ dizisidir. Verilen bir $x_n$ için $x_{n+1}$'in $n + 1$ seçimi vardır. Demek ki $x_1 = 0$ olan diziler, sürekliliğin kardinalitesine sahip bir küme oluşturur; $\mathbb{Q}/\mathbb{Z}$ sayılabilir olduğundan bütün diziler de öyledir. Sayılabilir $\mathbb{Q}$ grubuna göre bölüm grubu da aynı kardinaliteye sahiptir.

$\mathbb{Q}$ üzerinde, tabanının kardinalitesi sonsuz bir $\kappa$ olan bir vektör uzayının $\kappa$ elemanı vardır. Demek ki $\operatorname{Ext}_{\mathbb{Z}}^1(\mathbb{Q}, \mathbb{Z})$ ve $\mathbb{R}$'nin tabanları aynı kardinalitededir.
:::

::: check chk:exto-ext
1. $\operatorname{Ext}_{\mathbb{Z}}^1(\mathbb{Z}/12 \oplus \mathbb{Z}, \mathbb{Z}/18)$ ve $\operatorname{Ext}_{\mathbb{Z}}^1(\mathbb{Z}/18, \mathbb{Z}/12 \oplus \mathbb{Z})$'yi bulun.
2. Bütün $i$ için $\operatorname{Ext}_{\mathbb{Z}/4}^i(\mathbb{Z}/2, \mathbb{Z}/2)$ ve $\operatorname{Ext}_{\mathbb{Z}/4}^i(\mathbb{Z}/2, \mathbb{Z}/4)$'ü bulun.
3. Bölünebilir bir $D$ grubu için $\operatorname{Ext}_{\mathbb{Z}}^1(A, D) = 0$ olması neden doğrudur?
:::
