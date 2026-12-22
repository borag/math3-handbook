---
title: "Tam kapanışın sonluluğu"
source: content/A7-commutative-algebra/05-integral-extensions/07-intx-finite.md
source_hash: "6ded7144"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Z}$'nin $\mathbb{Q}(\sqrt d)$ içindeki tam kapanışının, @prop:intx-quadratic gereğince, iki elemanlı bir $\mathbb{Z}$-tabanı vardır. Bu kısım, böyle sonlu bir tabanın her sayı cismi için var olduğunu ve daha genel olarak tam kapanışın sonlu bir modül olduğunu ispatlar (@thm:intx-finite-closure). Araç, A5'in cisim izidir (A5, @def:fext-norm-trace); cismin bir tabanını, tam kapanışı sınırlayan bir dual tabana dönüştürür. İspatın, her biri bir lemma olan üç adımı vardır. Bu kısım boyunca $K$ bir kesirler cismidir, $L/K$ sonludur, $n = [L : K]$'dir ve $\operatorname{Tr}$, $L$'den $K$'ye izdir.

::: lemma lem:intx-denominators (Paydaları temizlemek)
$A$, kesirler cismi $K$ olan bir tamlık bölgesi ve $L/K$ cebirsel olsun. Her $y \in L$ için, $ay$'si $A$ üzerinde tam olan sıfırdan farklı bir $a \in A$ vardır. Demek ki $L$'nin, $A$'nın $L$ içindeki tam kapanışının içinde bulunan bir $K$-tabanı vardır.
:::

::: proof
$c_i \in K$ olmak üzere $y^m + c_1 y^{m-1} + \dots + c_m = 0$ olsun ve $a \ne 0$ ortak bir payda, dolayısıyla bütün $ac_i \in A$ olsun. $a^m$ ile çarpmak
$$ (ay)^m + (ac_1)(ay)^{m-1} + (a^2 c_2)(ay)^{m-2} + \dots + a^m c_m = 0 , $$
verir; bu, $A$ üzerinde monik bir denklemdir. Taban için, $L$'nin herhangi bir $K$-tabanının her vektörünü böyle bir $a$ ile çarpın.
:::

::: lean lem:intx-denominators
:::

::: lemma lem:intx-trace-integral (Tam elemanların izleri)
$A$, kesirler cismi $K$ olan tam kapalı bir bölge ve $L/K$ sonlu olsun. $y \in L$, $A$ üzerinde tam ise $\operatorname{Tr}(y) \in A$ olur.
:::

::: proof
$m_y$, $y$'nin $K$ üzerindeki, derecesi $r$ olan minimal polinomu olsun ve $s = [L : K(y)]$ olsun. $L$'nin bir $e_1, \dots, e_s$ $K(y)$-tabanını seçin. O zaman $L$, $K(y)e_j$ alt uzaylarının direkt toplamıdır ve $y$ ile çarpma her birini kendisine götürür. Her biri üzerinde, $e_j, ye_j, \dots, y^{r-1}e_j$ tabanındaki matrisi, A5, @prop:fext-operator-minpoly gereğince $m_y$'nin eşlik matrisidir. Demek ki $\mu_y$'nin $L$ üzerindeki karakteristik polinomu $m_y^s$'dir ve $u_1$, $m_y$'deki $x^{r-1}$'in katsayısı olmak üzere $\operatorname{Tr}(y) = -s u_1$ olur. @lem:intx-minpoly gereğince $m_y \in A[x]$, dolayısıyla $\operatorname{Tr}(y) \in A$ olur.
:::

::: lean lem:intx-trace-integral
:::

$\mathbb{Q}(\sqrt{-3})$ içindeki $y = \omega$ için $m_\omega = x^2 - x + 1$, $\operatorname{Tr}(\omega) = 1$ verir. Tam olmayan $y = 1/2$ için de $\operatorname{Tr}(1/2) = 1 \in \mathbb{Z}$ olur, dolayısıyla lemmanın karşıtı geçersizdir.

## İz formu

$L/K$'nin *iz formu*, $L$ üzerindeki $(x, y) \mapsto \operatorname{Tr}(xy)$ $K$-çift doğrusal formudur. $L$'nin bir $w_1, \dots, w_n$ $K$-tabanı için matrisi $G = (\operatorname{Tr}(w_i w_j))$'dir ve tabanın *diskriminant*ı şudur:
$$ \operatorname{disc}(w_1, \dots, w_n) = \det\bigl( \operatorname{Tr}(w_i w_j) \bigr)_{i, j} . $$ {#eq:intx-discriminant}
$w'_i = \sum_j p_{ij} w_j$ başka bir taban ise formun matrisi $PGP^{\mathsf T}$ olur, dolayısıyla
$$ \operatorname{disc}(w'_1, \dots, w'_n) = \det(P)^2 \operatorname{disc}(w_1, \dots, w_n) . $$ {#eq:intx-disc-change}

::: lemma lem:intx-trace-form (İz formu dejenere değildir)
$L/K$ sonlu ayrılabilir olsun. O zaman $L$'nin her $K$-tabanının diskriminantı sıfırdan farklıdır.
:::

::: proof
@eq:intx-disc-change gereğince bunu tek bir taban için göstermek yeter. İlkel eleman teoremi (A5, @thm:sepn-primitive-element) gereğince bir $\alpha$ için $L = K(\alpha)$ olur. $1, \alpha, \dots, \alpha^{n-1}$ tabanını alın. $\alpha_1, \dots, \alpha_n$, $m_\alpha$'nın bir $M$ parçalanma cismindeki kökleri olsun. $L/K$ ayrılabilir olduğundan birbirinden farklıdırlar. A5, @prop:fext-operator-minpoly gereğince $\mu_\alpha$'nın karakteristik polinomu $m_\alpha$'dır. $M$ üzerinde $\mu_\alpha$ operatörünün birbirinden farklı $n$ özdeğeri, $\alpha_i$'ler vardır, dolayısıyla köşegenleştirilebilir ve $\mu_\alpha^h = \mu_{\alpha^h}$'nin özdeğerleri $\alpha_i^h$'lerdir. Demek ki
$$ \operatorname{Tr}(\alpha^h) = \alpha_1^h + \dots + \alpha_n^h . $$
$V$, $1 \le i \le n$ ve $0 \le j \le n - 1$ için elemanları $V_{ij} = \alpha_i^{j}$ olan Vandermonde matrisi olsun. O zaman $\operatorname{Tr}(\alpha^{j}\alpha^{l}) = \sum_i \alpha_i^{j}\alpha_i^{l}$, $V^{\mathsf T}V$'nin $(j, l)$ elemanıdır. Demek ki diskriminant $\det(V)^2 = \prod_{i < j} (\alpha_j - \alpha_i)^2$'dir ve bu sıfırdan farklıdır.
:::

::: lean lem:intx-trace-form
:::

Burada ayrılabilirlik gerekir. $K = \mathbb{F}_p(t)$ ve $L = K(t^{1/p})$ için $L$'nin her elemanının izi $0$'dır. $\alpha = t^{1/p}$'nin her kuvveti ya $K$'nin içindedir ve izi $p\,\alpha^h = 0$'dır ya da minimal polinomu $x^p - t^h$'dir ve izi $0$'dır.

## Teorem

::: theorem thm:intx-finite-closure (Tam kapanış sonludur)
$A$, kesirler cismi $K$ olan tam kapalı bir Noether bölgesi ve $L/K$ sonlu ayrılabilir bir genişleme olsun. O zaman $A$'nın $L$ içindeki $B$ tam kapanışı sonlu bir $A$-modülüdür. Özel olarak $B$ bir Noether halkasıdır.
:::

::: proof
@lem:intx-denominators gereğince $L$'nin, $B$'nin içinde bir $w_1, \dots, w_n$ $K$-tabanı vardır. @lem:intx-trace-form gereğince, $y$'yi $x \mapsto \operatorname{Tr}(xy)$'ye gönderen $L \to \operatorname{Hom}_K(L, K)$ dönüşümü birebirdir. İki uzayın da boyutu $n$'dir, dolayısıyla dönüşüm birebir ve örtendir. Demek ki $L$'nin, $i = j$ için $\operatorname{Tr}(w_i w_j^*) = 1$ ve aksi hâlde $0$ olan bir $w_1^*, \dots, w_n^*$ [[dual-basis|dual tabanı]] vardır.

$b \in B$ olsun ve $c_j \in K$ olmak üzere $b = \sum_j c_j w_j^*$ yazın. O zaman $\operatorname{Tr}(b w_i) = c_i$ olur. $b w_i \in B$, $A$ üzerinde tam olduğundan @lem:intx-trace-integral $c_i \in A$ verir. Demek ki
$$ B \subseteq A w_1^* + \dots + A w_n^* , $$
sağ taraf ise sonlu üreteçli bir $A$-modülüdür. $A$ Noether halkası olduğundan onun $B$ alt modülü sonlu üreteçlidir (A4, @prop:noeth-fg-module). $B$'nin her ideali $B$'nin bir $A$-alt modülüdür, dolayısıyla o da sonlu üreteçlidir ve $B$ bir Noether halkasıdır.
:::

::: lean thm:intx-finite-closure
:::

$A = \mathbb{Z}$ ve $L$ bir sayı cismi için $B$, $\mathcal{O}_L$ *tam sayılar halkası*dır. Rankı $n$ olan serbest bir $\mathbb{Z}$-modülünün bir alt modülüdür ve $w_i$ tabanını içerir, dolayısıyla rankı $n$ olan serbest bir modüldür (A4, @thm:snf-submodule-free). Bölüm 10, $\mathcal{O}_L$'nin bir Dedekind bölgesi olduğunu gösterir ve bu teorem ona sonlu bir taban veren adımdır.

## Kuadratik bir halkanın diskriminantı

Bir $R \subseteq L$ halkasının bir $\mathbb{Z}$-tabanı için diskriminant tabana bağlı değildir. İki taban, tersi tam sayı elemanlı olan tam sayı elemanlı bir $P$ matrisi kadar farklıdır, dolayısıyla $\det P = \pm 1$ olur ve @eq:intx-disc-change aynı değeri verir. $\operatorname{disc} R$ yazarız.

::: proposition prop:intx-discriminant (Kuadratik halkaların diskriminantları)
$d \ne 0, 1$ karesiz bir tam sayı olsun.

1. $\operatorname{disc}\mathbb{Z}[\sqrt d] = 4d$.
2. $d \equiv 1 \pmod 4$ için $\operatorname{disc}\mathbb{Z}\bigl[\tfrac{1 + \sqrt d}{2}\bigr] = d$.
3. $R' \subseteq R$'nin ikisinin de $n$ elemanlı $\mathbb{Z}$-tabanları varsa ve $R'$'nün $R$ içindeki indeksi $m$ ise $\operatorname{disc} R' = m^2 \operatorname{disc} R$ olur.
:::

::: proof
1. $\operatorname{Tr}(1) = 2$, $\operatorname{Tr}(\sqrt d) = 0$ ve $\operatorname{Tr}(d) = 2d$ olur, dolayısıyla matris, determinantı $4d$ olan $\begin{pmatrix} 2 & 0 \\ 0 & 2d \end{pmatrix}$'dir.
2. $\omega = (1 + \sqrt d)/2$ için $\operatorname{Tr}(\omega) = 1$ olur ve $\omega^2 = (1 + d + 2\sqrt d)/4$'ün izi $(1 + d)/2$'dir. $\begin{pmatrix} 2 & 1 \\ 1 & (1 + d)/2 \end{pmatrix}$'nin determinantı $1 + d - 1 = d$'dir.
3. $R'$'nün bir tabanı, $|\det P| = m$ olan tam sayı elemanlı bir $P$ matrisi için, $R$'nin bir tabanının $P$ katıdır. Bunu görmek için $P$'yi Smith normal biçimine getirin (A4, @thm:snf-smith): $m$ indeksi köşegen elemanlarının çarpımıdır. @eq:intx-disc-change eşitliğini uygulayın.
:::

::: lean prop:intx-discriminant
:::

Demek ki $\mathbb{Z}$'nin $\mathbb{Q}(\sqrt d)$ içindeki tam kapanışının diskriminantı, $d \equiv 1 \pmod 4$ olduğunda $d$, aksi hâlde $4d$'dir. $\mathbb{Z}[\sqrt{-3}]$ halkası için $\operatorname{disc} = -12 = 2^2 \cdot (-3)$ olur ve 3. madde onun $\mathbb{Z}[\omega]$ içindeki indeksinin 2 olduğunu doğrular. Diskriminant bir test verir. $\operatorname{disc} R$ karesiz ise $R$ tam sayılar halkasının tamamıdır, çünkü indeksi $m > 1$ olan daha büyük bir halka $m^2$ çarpanını verirdi. Karşıtı geçersizdir: $\mathbb{Z}[i]$ tam kapalıdır ve $\operatorname{disc}\mathbb{Z}[i] = -4$ olur.

Dual taban bir kafes resmidir (@fig:intx-trace). $\mathbb{Z}[i]$ ve $x = a + bi$, $y = c + ei$ için iz formu $\operatorname{Tr}(xy) = 2(ac - be)$'dir. $1, i$'nin dual tabanı $1/2, -i/2$'dir ve $\tfrac12\mathbb{Z}[i]$ dual kafesi $\mathbb{Z}[i]$'yi indeksi $4 = |\operatorname{disc}\mathbb{Z}[i]|$ olacak biçimde içerir. Bu genel olarak geçerlidir: $w_i = \sum_j \operatorname{Tr}(w_i w_j) w_j^*$ olduğundan dual tabandan tabana giden matris $G$'dir ve indeks $|\det G|$'dir.

::: figure fig:intx-trace {fig=a7-intx-trace width=0.6}
$\mathbb{Z}[i]$'nin iz formu. Dolu noktalar $\mathbb{Z}[i]$'dir. Dolu ve içi boş noktalar birlikte, bütün $x \in \mathbb{Z}[i]$'ler için $\operatorname{Tr}(xy) \in \mathbb{Z}$ olan $y$'lerin $\tfrac12\mathbb{Z}[i]$ dual kafesidir. Oklar $1/2$ ve $-i/2$ dual tabanını gösterir. Üst ve sağ kenarları olmadan boyalı birim kare, $\mathbb{Z}[i]$'nin her yan kümesi için bir tane olmak üzere dual kafesin 4 noktasını içerir.
:::

Aşağıdaki program kuadratik bir halkanın bir tabanının diskriminantını, kesin rasyonel aritmetikle iz formundan hesaplar. Testler $\mathbb{Z}[i]$ için $-4$, $\mathbb{Z}[\sqrt{-5}]$ için $-20$, $\mathbb{Z}[\sqrt{-3}]$ için $-12$, $\mathbb{Z}[\omega]$ için $-3$, $\mathbb{Z}[\sqrt 2]$ için $8$ ve $\mathbb{Z}[(1 + \sqrt 5)/2]$ için $5$ bulunduğunu kontrol eder.

::: algorithm alg:intx-discriminant (Kuadratik bir halkanın diskriminantı)
Girdi: $\mathbb{Q}(\sqrt d)$'nin, bir halkanın $\mathbb{Z}$-tabanı olan iki $w_0, w_1$ sayısı. Çıktı: $\det(\operatorname{Tr}(w_i w_j))$.

```go file=examples/A7/integral/integral.go region=discriminant
var m [2][2]*big.Rat
for i := range 2 {
    for j := range 2 {
        m[i][j] = Trace(Mul(w[i], w[j])) // the trace form on the basis
    }
}
det := new(big.Rat).Mul(m[0][0], m[1][1])
return det.Sub(det, new(big.Rat).Mul(m[0][1], m[1][0]))
```
:::

::: check chk:intx-finite
1. $\operatorname{disc}\mathbb{Z}[2i]$'yi bulun ve $\operatorname{disc}\mathbb{Z}[i]$ ile karşılaştırın.
2. $\mathbb{Q}(\sqrt 2)$ içinde $1, \sqrt 2$'nin iz formuna göre dual tabanını bulun.
3. @lem:intx-trace-integral için $A$'nın tam kapalı olması neden gerekir? $A = \mathbb{Z}[\sqrt{-3}]$, $L = \mathbb{Q}(\sqrt{-3})$ ve $y = \omega$'yı deneyin.
:::
