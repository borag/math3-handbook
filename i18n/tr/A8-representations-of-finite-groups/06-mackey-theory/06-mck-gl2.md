---
title: "Sonlu bir cisim üzerindeki GL2'nin karakterleri"
source: content/A8-representations-of-finite-groups/06-mackey-theory/06-mck-gl2.md
source_hash: "86249b7c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A4, Kısım 10.8, sonlu bir cisim üzerindeki $\mathrm{GL}_2$'nin eşlenik sınıflarını saydı. Bu kısım bütün indirgenemez karakterleri ve derecelerini bulur. Üçgensel matrislerden indüksiyon bunların çoğunu verir, Mackey formülü hangilerinin indirgenemez olduğuna karar verir ve afin grupla yapılan bir sayım geri kalanları bulur.

Kısım boyunca $F$, $q$ elemanlı sonlu bir cisim ve $G = \mathrm{GL}_2(F)$'dir; $G$'nin mertebesi $(q^2 - 1)(q^2 - q) = q(q - 1)^2(q + 1)$'dir.

## Sınıflar

A4, @prop:canf-classes-gl2 gereğince $G$'nin dört ailede $q^2 - 1$ sınıfı vardır. @fig:mck-gl2-classes bunları $q = 5$ için çizer.

| Aile | Temsilci | Sınıf sayısı | Bir sınıftaki eleman sayısı | Sabit kalan doğru sayısı |
| --- | --- | --- | --- | --- |
| skaler | $aI$ | $q - 1$ | $1$ | $q + 1$ |
| tek blok | $J(a) = \begin{pmatrix} a & 1 \\ 0 & a \end{pmatrix}$ | $q - 1$ | $q^2 - 1$ | $1$ |
| parçalanmış | $\operatorname{diag}(a, b)$, $a \ne b$ | $(q - 1)(q - 2)/2$ | $q(q + 1)$ | $2$ |
| eliptik | $F$'de özdeğeri yok | $q(q - 1)/2$ | $q(q - 1)$ | $0$ |

Son sütun, $F^2$'de $0$'dan geçen doğrulardan matrisin kendilerine götürdüklerini, yani matrisin özvektör doğrularını sayar. Eliptik bir $g$ matrisinin, derecesi $2$ olan indirgenemez bir $f$ karakteristik polinomu vardır. $F[g]$ halkası $F[x]/(f)$'ye izomorftur; A4, @prop:rquo-irreducible-maximal ve @thm:rquo-adjoin-root gereğince bu, $q^2$ elemanlı bir cisimdir. A4'teki ispat, $g$'nin merkezleyeninin, mertebesi $q^2 - 1$ olan $F[g]^{\times}$ olduğunu gösterir. Demek ki eliptik bir eleman, $q^2$ elemanlı bir $E$ cisminin, $E \cong F^2$ üzerinde çarpmayla etki eden, sıfırdan farklı bir elemanıdır.

::: figure fig:mck-gl2-classes {fig=a8-mck-gl2-classes width=0.95}
$5$ elemanlı cisim üzerindeki $\mathrm{GL}_2$'nin $480$ elemanı, her aile için bir tane olmak üzere dört bantta. Bir bandın genişliği eleman sayısıdır: $4 \cdot 1 = 4$ skaler, $4 \cdot 24 = 96$ tek bloklu, $6 \cdot 30 = 180$ parçalanmış ve $10 \cdot 20 = 200$ eliptik. Bir bandın içindeki çizgiler sınıflarını ayırır.
:::

## Üçgensel matrisler ve doğrular

$B$, $G$'deki üst üçgensel matrislerin, mertebesi $q(q - 1)^2$ olan alt grubu olsun. $T$ köşegen matrisler, $U$ ise $\begin{pmatrix} 1 & b \\ 0 & 1 \end{pmatrix}$ matrisleri olsun. Köşegeni koruyan $B \to T$ dönüşümü, çekirdeği $U$ olan bir homomorfizmadır, dolayısıyla $U$, $B$'de normaldir ve $B/U \cong T$ olur.

$G$ grubu $F^2$'de $0$'dan geçen $q + 1$ doğru üzerinde etki eder ve bunlar üzerinde geçişlidir. $L_0 = \langle e_1 \rangle$ doğrusunun sabitleyeni $B$'dir. Demek ki $xB$ sol yan kümeleri $xL_0$ doğrularına birebir karşılık gelir ve $\operatorname{Ind}_B^G 1$, doğrular üzerindeki $\pi$ permütasyon karakteridir (@prop:indr-induced-perm). $w = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ olsun.

::: proposition prop:mck-bruhat (İki çift yan küme) {lean="none: the statement is a computation in GL2 over a finite field, which is long and left to a later pass"}
$G = B \sqcup BwB$ ve $B \cap wBw^{-1} = T$ olur.
:::

::: proof
Kısım 6.1'e göre $B \backslash G/B$ çift yan kümeleri $B$'nin doğrular üzerindeki yörüngelerine birebir karşılık gelir. $B$ grubu $L_0$'ı sabit bırakır. Öteki doğrular $x \in F$ için $\langle (x, 1) \rangle$'dir ve $\begin{pmatrix} 1 & b \\ 0 & 1 \end{pmatrix}$, $\langle (x, 1) \rangle$'i $\langle (x + b, 1) \rangle$'e götürür. Demek ki $B$ bu $q$ doğru üzerinde geçişlidir ve iki yörünge vardır. $w$ matrisi $L_0$'ı $\langle e_2 \rangle \ne L_0$'a götürür, dolayısıyla $B$ ve $BwB$ iki çift yan kümedir. Son olarak $wBw^{-1}$, alt üçgensel matrislerin grubudur ve $B$ ile kesişimi $T$'dir.
:::

@prop:mck-double-coset-size büyüklükleri kontrol eder: $|BwB| = |B|^2/|T| = q^2(q - 1)^2$ ve $|B| + |BwB| = q(q - 1)^2(q + 1) = |G|$. @fig:mck-lines iki yörüngeyi $q = 5$ için gösterir.

::: figure fig:mck-lines {fig=a8-mck-lines width=0.8}
$\mathbb{Z}/5$ üzerindeki düzlemde $0$'dan geçen $6$ doğru, bir çember üzerinde noktalar olarak çizilmiş: üstte $L_0 = \langle (1, 0) \rangle$ doğrusu ve $x = 0, \dots, 4$ için $\langle (x, 1) \rangle$ doğruları. $B$ grubu $L_0$'ı sabit bırakır. $U$'nun $b = 1$ olan matrisi öteki beş doğruyu, okların gösterdiği gibi, devirli olarak yerinden oynatır. Demek ki $B$'nin iki yörüngesi vardır ve $G = B \sqcup BwB$ olur.
:::

## Steinberg karakteri

Doğrular üzerindeki etki iki kat geçişlidir, çünkü $G$, bağımsız vektörlerden oluşan her ikiliyi böyle başka her ikiliye götürür. @thm:indr-doubly-transitive gereğince, Bölüm 5'in bulduğu gibi, $\pi - 1$ indirgenemezdir.

::: definition def:mck-steinberg (Steinberg karakteri)
$\pi = \operatorname{Ind}_B^G 1$, $q + 1$ doğru üzerindeki permütasyon karakteri olsun. $G$'nin, karakteri $\mathrm{St} = \pi - 1$ olan indirgenemez temsiline **Steinberg temsili** (Steinberg representation) denir.
:::

::: lean def:mck-steinberg
:::

::: proposition prop:mck-steinberg (Steinberg karakterinin değerleri) {lean="none: the statement is a computation in GL2 over a finite field, which is long and left to a later pass"}
$\mathrm{St}$ karakteri indirgenemezdir ve derecesi $q$'dur. Skaler, tek bloklu, parçalanmış ve eliptik sınıflardaki değerleri $q$, $0$, $1$ ve $-1$'dir.
:::

::: proof
Yukarıdaki açıklama gereğince indirgenemezdir. $\pi(g)$ değeri, tablonun son sütunundan, $g$'nin sabit bıraktığı doğruların sayısıdır. $1$ çıkarın.
:::

## Esas seri

$\alpha$ ve $\beta$, $F^{\times}$'ın doğrusal karakterleri olsun. O zaman
$$ (\alpha \otimes \beta)\begin{pmatrix} a & b \\ 0 & d \end{pmatrix} = \alpha(a)\beta(d) $$
$B$'nin doğrusal bir karakteridir, çünkü üçgensel matrislerin çarpımının köşegeni köşegenlerin çarpımıdır. $U$ üzerinde $1$'dir.

::: definition def:mck-principal-series (Esas seri)
$W(\alpha, \beta)$ **esas seri temsili** (principal series representation), derecesi $[G : B] = q + 1$ olan $\operatorname{Ind}_B^G(\alpha \otimes \beta)$'dır. Karakteri için de $W(\alpha, \beta)$ yazarız.
:::

::: lean def:mck-principal-series
:::

::: theorem thm:mck-principal-series (Esas seri) {lean="none: the statement is a computation in GL2 over a finite field, which is long and left to a later pass"}
$\alpha, \beta, \alpha', \beta'$, $F^{\times}$'ın doğrusal karakterleri olsun.

1. $\langle W(\alpha, \beta), W(\alpha', \beta') \rangle = [\alpha = \alpha', \beta = \beta'] + [\alpha = \beta', \beta = \alpha']$ olur; burada $[\,\cdot\,]$, koşul geçerli ise $1$, değilse $0$'dır.
2. $\alpha \ne \beta$ ise $W(\alpha, \beta)$ indirgenemezdir ve $W(\alpha, \beta) = W(\beta, \alpha)$ olur. Farklı $\{\alpha, \beta\}$ kümeleri farklı karakterler verir.
3. $W(\alpha, \alpha) = \alpha(\det) + \alpha(\det)\,\mathrm{St}$ olur ve her iki terim de indirgenemezdir.
4. $g \in G$'de $W(\alpha, \beta)(g) = \sum_L \alpha(\lambda_L)\beta(\det g/\lambda_L)$ olur; toplam $g$'nin sabit bıraktığı $L$ doğruları üzerindendir ve $\lambda_L$, $g$'nin $L$ üzerindeki özdeğeridir.
:::

::: proof
Madde 1 için @cor:mck-intertwining sonucunu $H = K = B$ ve $1, w$ temsilcileriyle kullanın. $1$'e ait terim $\langle \alpha \otimes \beta, \alpha' \otimes \beta' \rangle_B$'dir. Farklı doğrusal karakterler ortogonaldir ve $\operatorname{diag}(a, 1)$ ile $\operatorname{diag}(1, d)$'deki değerler gereğince $\alpha \otimes \beta = \alpha' \otimes \beta'$ ancak ve ancak $\alpha = \alpha'$ ve $\beta = \beta'$ ise geçerlidir. $w$ için $K_w$ grubu $T$'dir ve $w^{-1}\operatorname{diag}(a, d)w = \operatorname{diag}(d, a)$ olur. Demek ki ${}^w(\alpha \otimes \beta)$, $T$ üzerinde $\beta \otimes \alpha$'dır ve $w$'ye ait terim $\langle \beta \otimes \alpha, \alpha' \otimes \beta' \rangle_T$'dir; bu, ancak ve ancak $\beta = \alpha'$ ve $\alpha = \beta'$ ise $1$'dir.

Madde 2, @thm:chor-irreducibility ile madde 1'den çıkar. İç çarpımı $1$ olan iki indirgenemez karakter eşittir.

Madde 3 için $\det$'in $B$'ye kısıtlaması $ad$'dir, dolayısıyla $\alpha \otimes \alpha = \operatorname{Res}_B(\alpha \circ \det)$ olur. @prop:indr-push-pull gereğince $W(\alpha, \alpha) = \alpha(\det) \cdot \operatorname{Ind}_B^G 1 = \alpha(\det)(1 + \mathrm{St})$'dir. Mutlak değeri $1$ olan $\alpha(\det)$ ile çarpmak normu korur, dolayısıyla $\alpha(\det)\mathrm{St}$ indirgenemezdir.

Madde 4 için, $xB$ yan kümesi $L = xL_0$ doğrusuna karşılık gelir ve $x^{-1}gx \in B$ ancak ve ancak $g$, $L$'yi sabit bırakıyorsa geçerlidir. O zaman $x^{-1}gx$ matrisi, köşegeni $\lambda_L$ ve $\det g/\lambda_L$ olan bir üçgensel matristir. Kısım 6.2'nin $(\ast)$ formülünü uygulayın.
:::

Buraya kadarki listede derecesi $1$ olan $q - 1$ tane $\alpha(\det)$ karakteri, derecesi $q$ olan $q - 1$ tane $\alpha(\det)\mathrm{St}$ karakteri ve derecesi $q + 1$ olan $(q - 1)(q - 2)/2$ tane $W(\alpha, \beta)$ karakteri vardır. Bunlar birbirinden farklıdır. $\det$ dönüşümü $F^{\times}$ üzerine örtendir, dolayısıyla $\alpha(\det)$'ler farklıdır; madde 1 gereğince farklı $\{\alpha, \beta\}$ kümelerine ait $W$ karakterlerinin ortak indirgenemez bileşeni yoktur. Toplam $(q - 1)(q + 2)/2$ karakter vardır. $q^2 - 1$ sınıf vardır, dolayısıyla $q(q - 1)/2$ indirgenemez karakter hâlâ eksiktir.

## Kuspidal karakterler

::: definition def:mck-cuspidal (Kuspidal temsil)
$G$'nin indirgenemez bir $V$ temsilinde $V$'nin sıfırdan farklı hiçbir vektörünü $U$ sabit bırakmıyorsa $V$'ye **kuspidal temsil** (cuspidal representation) denir.
:::

::: lean def:mck-cuspidal
:::

::: theorem thm:mck-gl2-degrees (GL2'nin indirgenemez karakterleri) {lean="none: the statement is a computation in GL2 over a finite field, which is long and left to a later pass"}
$G$ grubunun $q^2 - 1$ indirgenemez karakteri şunlardır:

1. derecesi $1$ olan $q - 1$ tane $\alpha(\det)$ karakteri;
2. derecesi $q$ olan $q - 1$ tane $\alpha(\det)\mathrm{St}$ karakteri;
3. derecesi $q + 1$ olan, $\alpha \ne \beta$ olmak üzere $(q - 1)(q - 2)/2$ tane $W(\alpha, \beta)$ karakteri;
4. her birinin derecesi $q - 1$ olan $q(q - 1)/2$ kuspidal karakter.
:::

::: proof
İlk olarak, indirgenemez bir $V$ ancak ve ancak karakteri 1-3 listesinde değilse kuspidaldir. $U$'nun sabit bıraktığı vektörlerin $V^U$ uzayını $B$ kendisine götürür, çünkü $U$, $B$'de normaldir. $V^U \ne 0$ ise $B$ bu uzay üzerinde $B/U \cong T$ değişmeli grubu aracılığıyla etki eder, dolayısıyla $V^U$'daki en az bir doğru $B$ altında kararlıdır. $B$ grubu bu doğru üzerinde bir $\alpha \otimes \beta$ karakteriyle etki eder; dolayısıyla karşılıklılık gereğince $V$, $W(\alpha, \beta)$'nın bir indirgenemez bileşenidir ve listededir. Tersine, $V$, $W(\alpha, \beta)$'nın bir indirgenemez bileşeni ise karşılıklılık gereğince $\operatorname{Res}_B V$, $U$ üzerinde $1$ olan $\alpha \otimes \beta$'yı içerir. Demek ki $V^U \ne 0$ olur.

Demek ki eksik olan $q(q - 1)/2$ karakter kuspidal olanlardır. $P$, $\begin{pmatrix} a & b \\ 0 & 1 \end{pmatrix}$ matrislerinin grubu olsun. $P$, $(x, 1)$ vektörlerinin kümesini $x \mapsto ax + b$ ile kendisine götürür, dolayısıyla $P \cong \operatorname{Aff}(F)$ olur ve $U$ ötelemelerdir. $\chi$ kuspidal olsun. @prop:mck-affine-group gereğince $P$'nin indirgenemez karakterleri, $U$ üzerinde $1$ olan $q - 1$ doğrusal karakter ile $\psi_{q-1}$'dir. Bu $q - 1$ doğrusal karakterden biri $\operatorname{Res}_P\chi$'nin bir bileşeni olsaydı, $U$'nun sabit bıraktığı sıfırdan farklı bir vektör verirdi. Demek ki $m \ge 1$ olmak üzere $\operatorname{Res}_P\chi = m\,\psi_{q-1}$ ve $\chi(1) \ge q - 1$ olur.

Şimdi sayalım. @cor:chor-sum-squares gereğince kuspidal dereceler şu eşitliği sağlar:
$$ \sum_{\chi \text{ kuspidal}}\chi(1)^2 = |G| - (q - 1)(1 + q^2) - \frac{(q - 1)(q - 2)}{2}(q + 1)^2 = \frac{q(q - 1)}{2}(q - 1)^2. $$
Her biri en az $(q - 1)^2$ olan $q(q - 1)/2$ terim vardır. Demek ki her biri tam olarak $(q - 1)^2$'dir.
:::

$q = 3$ için dört ailenin $2 + 2 + 1 + 3 = 8$ karakteri vardır ve dereceleri, Bölüm 4'teki gibi, $1, 1, 3, 3, 4, 2, 2, 2$'dir. $q = 5$ için $4 + 4 + 6 + 10 = 24$, $q = 7$ için $6 + 6 + 15 + 21 = 48$ karakter vardır. @fig:mck-gl2-degrees derecelerin karelerinin $|G|$'yi nasıl doldurduğunu gösterir. $q = 7$ için $6 + 294 + 960 + 756 = 2016$ olur. $q = 2$ için teorem $G \cong S_3$ ile yine geçerlidir. Yalnızca bir kuspidal karakteri vardır ve bunun derecesi $1$'dir: bu, işarettir ve $\alpha(\det)$ biçiminde değildir.

::: figure fig:mck-gl2-degrees {fig=a8-mck-gl2-degrees width=0.95}
$3$, $5$ ve $7$ elemanlı cisimler üzerindeki $\mathrm{GL}_2$'nin derecelerinin karelerinin toplamı, uzunluğu $|G| = 48$, $480$ ve $2016$ olan ve her biri aynı genişliğe ölçeklenmiş şeritler olarak. Dört parça; doğrusal karakterler, burulmuş Steinberg karakterleri, esas seri ve kuspidal karakterlerdir. $q = 7$ için parçalar $6$, $294$, $960$ ve $756$'dır.
:::

## Dereceleri hesaplama

`examples/A8/mackey` paketi bir $q$ asalı için $G$'yi, sıfırdan farklı $q^2 - 1$ vektörün permütasyonları olarak kurar ve ispatı izler.

::: algorithm alg:mck-gl2 (Asal bir cisim üzerindeki GL2'nin dereceleri)
Girdi: bir $q \ge 3$ asalı. Çıktı: esas serinin karakterleri ve kuspidal karakterlerin sayısı ile derecesi.

1. $G$ ile $B$'yi ve sınıflarını kurun.
2. $F^{\times}$'ın doğrusal karakterlerinin indislerinden oluşan her $i \le j$ ikilisi için $\alpha_i \otimes \alpha_j$'yi $B$'den $G$'ye indükleyin. $i < j$ için $W(\alpha_i, \alpha_j)$'yi saklayın. $i = j$ için $\alpha_i(\det)$'i ve $W(\alpha_i, \alpha_i) - \alpha_i(\det)$'i saklayın.
3. Saklanan karakterlerin ortonormal olduğunu kontrol edin.
4. Derecelerinin karelerini $|G|$'den çıkarın. Kuspidal karakterlerin sayısı, sınıf sayısı eksi saklanan karakterlerin sayısıdır. $d^2$ ile bu sayının çarpımı kalana eşit olacak biçimdeki $d$ derecesini bulun.
:::

```go file=examples/A8/mackey/mackey.go region=gl2
var irr [][]characters.Cyc
for i := range m {
    for j := i; j < m; j++ {
        ab := characters.FromPerm(clB, m, func(b groups.Perm) characters.Cyc {
            e := Entries(p, b)
            return lin(i, e[0][0]).Mul(lin(j, e[1][1]))
        })
        w := induce.Induce(cl, clB, in, ab)
        if i < j {
            irr = append(irr, w)
            continue
        }
        det := characters.FromPerm(cl, m, func(g groups.Perm) characters.Cyc { return lin(i, Det(p, g)) })
        st := make([]characters.Cyc, len(w))
        for c := range w {
            st[c] = w[c].Sub(det[c])
        }
        irr = append(irr, det, st)
    }
}
rest := int64(len(cl.G.Elems))
for _, chi := range irr {
    d, _ := chi[0].Rational()
    rest -= d.Num().Int64() * d.Num().Int64()
}
cusp := len(cl.Rep) - len(irr)
deg := int64(0)
for deg*deg*int64(cusp) < rest {
    deg++
}
```

Burada `lin(i, a)`, $a = r^{\ell}$ için $\alpha_i(a) = \zeta^{i\ell}$'dir; $r$, $F^{\times}$'ın en küçük üreteci ve $\zeta = e^{2\pi i/(q - 1)}$'dir. `Entries` fonksiyonu matrisi permütasyondan geri okur. 3. adımın kontrolü, koddan sonra, `Principal` fonksiyonunda çalışır. Testler $q = 3$ için $1, 1, 2, 2, 2, 3, 3, 4$ derecelerini, $q = 5$ için $24$ dereceyi (dört tane $1$, on tane $4$, dört tane $5$, altı tane $6$) ve $q = 7$ için $48$ dereceyi doğrular.

::: check chk:mck-gl2
1. $q = 4$ için $|B|$, $|T|$ ve $|U|$'yu bulun ve $|B| = |T|\,|U|$ olduğunu kontrol edin.
2. $W(\alpha, \beta)$'nın $a \ne b$ olan $\operatorname{diag}(a, b)$'deki değerini @thm:mck-principal-series teoreminin 4\. maddesinden hesaplayın.
3. $4$ elemanlı cisim üzerindeki $\mathrm{GL}_2$'nin kaç kuspidal karakteri vardır ve dereceleri nedir?
:::
