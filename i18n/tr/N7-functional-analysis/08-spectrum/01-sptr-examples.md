---
title: "Özdeğerler yetmez"
source: content/N7-functional-analysis/08-spectrum/01-sptr-examples.md
source_hash: "76cc16fb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $A$ matrisi için $z - A$'nın tersinir olmadığı $z$ sayıları özdeğerlerdir. Operatörlerde özdeğerler bu sayıları kaçırabilir, dolayısıyla daha büyük bir küme gerekir.

## Matrisler

$A$, karmaşık bir $n \times n$ matris olsun. Tersinir matris teoremi (@thm:invertible-matrix) gereğince $z - A$, ancak ve ancak $(z - A) x = 0$ yalnızca $x = 0$ için sağlanıyorsa, yani $z$, $A$'nın bir [[eigenvalue|özdeğeri]] değilse tersinirdir. Demek ki $z - A$ yalnızca özdeğerlerde, yani sonlu bir kümede tersinir olmaz. Bunların dışında $(z - A)^{-1}$'in elemanları $z$'nin rasyonel fonksiyonlarıdır ve $(z - A)^{-1}$'in normu her özdeğerin yakınında sınırsız büyür.

@fig:sptr-matrix içindeki resim bunu şu matris için gösteriyor:
$$ A = \begin{pmatrix} 0 & 1 & 0 \\ -1 & 0 & 1 \\ 0 & 0 & -1 \end{pmatrix} . $$
Matris blok üst üçgendir, dolayısıyla özdeğerleri, $\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ bloğunun özdeğerleri olan $\pm i$ ile son köşegen eleman olan $-1$'dir.

::: figure fig:sptr-matrix {fig=n7-sptr-matrix width=0.6}
$A$ matrisinin $i$, $-i$ ve $-1$ özdeğerleri (noktalar) ve $\lVert (z - A)^{-1} \rVert$ normunun $1$, $2$, $4$ ve $8$ düzeylerindeki düzey eğrileri. Her eğri, normun daha büyük olduğu noktaları çevreler ve düzey büyüdükçe bu bölgeler özdeğerlere büzülür.
:::

Resimdeki norm, $\mathbb{C}^3$ üzerindeki Öklid normuna göre operatör normu, yani en büyük tekil değerdir. Aşağıdaki algoritma onu $z$ noktalarından oluşan bir ızgara üzerinde hesaplar.

::: algorithm alg:sptr-resolvent (Bir matrisin rezolventinin normu)
1. girdi: karmaşık bir $n \times n$ $A$ matrisi ve $z_1, \dots, z_m$ noktaları
2. $k = 1, \dots, m$ için: $z_k - A$'nın tersini kısmi pivotlamalı Gauss-Jordan yok etmesiyle alın
3. bir pivotun modülü $10^{-14}$'ün altındaysa $r_k = \infty$ döndürün
4. değilse $r_k = \lVert (z_k - A)^{-1} \rVert$ değerini, yani en büyük tekil değeri döndürün; bu değer $B^* B$ üzerinde kuvvet yöntemiyle bulunur; burada $B$, $(z_k - A)^{-1}$'in, elemanlarının en büyük modülüne bölümüdür ve bu modülle sonda yeniden çarpılır
:::

```go file=examples/N7/spectrum/spectrum.go region=resolvent
r := make([]float64, len(zs))
for k, z := range zs {
    inv, ok := Inverse(shift(a, z))
    if !ok {
        r[k] = math.Inf(1)
        continue
    }
    r[k] = Norm(inv)
}
```

## Özdeğeri olmayan operatörler

Bölüm 3'ün dört operatöründen üçünün hiç özdeğeri yoktur. Yine de bazı $z$'ler için $z - T$ operatörünün sınırlı bir tersi yoktur.

::: example ex:sptr-volterra-no-eigenvalue (Volterra operatörü)
$f \in L^2[0, 1]$ için $V f = \lambda f$ olsun. $\lambda = 0$ ise $V f = 0$'dır ve $V$ birebir olduğundan (@prop:bop-volterra-range) $f = 0$ olur. $\lambda \ne 0$ ise $f = V f / \lambda$ süreklidir, dolayısıyla $V f$'nin türevi $f$, $f$'nin türevi $f/\lambda$'dır. Ayrıca $f(0) = V f(0)/\lambda = 0$'dır. Demek ki $(e^{-x/\lambda} f)' = 0$ ve $f = 0$ olur. Böylece $V$'nin özdeğeri yoktur.

Ama $0 - V = -V$'nin sınırlı bir tersi yoktur. Her $V f$ süreklidir ve $V f(0) = 0$'dır; $1$ sabiti bu biçimde değildir.
:::

::: example ex:sptr-shift-no-eigenvalue (Sağa kaydırma)
$x \in \ell^2$ için $S x = z x$ olsun. İlk terimler $0 = z x_1$, sonraki terimler $k \ge 1$ için $x_k = z x_{k+1}$ verir. $z = 0$ ise $S x = 0$'dır ve $S$ normu koruduğundan $x = 0$ olur. $z \ne 0$ ise $x_1 = 0$, sonra $x_2 = x_1/z = 0$ olur ve bu böyle sürer, dolayısıyla $x = 0$'dır. Böylece $S$'nin özdeğeri yoktur. Ama her $S x$'in ilk terimi $0$ olduğundan (@prop:bop-shift-isometry) $S$ örten değildir. Demek ki $0 - S$'nin tersi yoktur.
:::

::: example ex:sptr-multiplication-no-eigenvalue ($x$ ile çarpma)
$M f = z f$ olsun, yani hemen her $x$ için $(x - z) f(x) = 0$ olsun. $x - z$ çarpanı en çok bir noktada $0$'dır, dolayısıyla hemen her yerde $f = 0$ olur ve $M$'nin özdeğeri yoktur. Şimdi $z \in [0, 1]$ olsun. $(z - M) f = 1$ ise hemen her $x$ için $f(x) = 1/(z - x)$ olur. Ama $\int_0^1 |z - x|^{-2} \, dx = \infty$'dur, dolayısıyla $f \notin L^2[0, 1]$'dir. Demek ki her $z \in [0, 1]$ için $z - M$ örten değildir.
:::

Üç operatör için burada bulunan $z$ sayıları @fig:sptr-opening içindeki resmin kümelerindedir. Kısım 8.3, bu kümelerin tam da $z - T$'nin sınırlı bir tersi olmayan $z$ sayılarından oluştuğunu ispatlar.

## Gerçek skalerler yetmez

$\mathbb{R}^2$'nin dik açıyla dönmesinin matrisi $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$'dır. Gerçek $t$ için, $t I$ matrisinden bu matris çıkarılınca determinantı $t^2 + 1 > 0$ olan, dolayısıyla tersinir bir matris elde edilir. Gerçek skalerlerle bu dönmenin spektrumunda hiçbir sayı olmazdı. $\mathbb{C}$ üzerinde ise $\pm i$ özdeğerleri vardır. Kısım 8.4, $\mathbb{C}$ üzerinde sınırlı bir operatörün spektrumunun hiçbir zaman boş olmadığını ispatlar. Demek ki bu bölümde skalerler karmaşıktır.

## Bölümün planı

Kısım 8.2, bir Hilbert uzayı üzerindeki sınırlı bir operatörün $T^*$ eşleniğini ve bir Banach uzayı üzerindeki $T'$ dual dönüşümünü kurar. Kısım 8.3, $\sigma(T)$ spektrumunu tanımlar, onu üç parçaya ayırır ve kaydırmalar ile $M$ için hesaplar. Kısım 8.4, $\sigma(T)$'nin boş olmadığını ispatlar ve Kısım 8.5 onun en büyük modülünü bulur. Kısım 8.6, öz-eşlenik bir operatörün spektrumunun yerini belirler. Kısım 8.7, kaydırmaya holomorf fonksiyonların bir uzayı üzerinde $z$ ile çarpma olarak bakar.

::: check chk:sptr-examples
1. Köşegen elemanları $1$ ve $-1$ olan $A$ köşegen matrisi için, $z = 0$ ve $z = 2i$ noktalarında $\lVert (z - A)^{-1} \rVert$ değerini bulun.
2. Her $z \in \mathbb{C}$ için $z - M$'nin birebir olduğunu gösterin. $2 - M$'nin tersini ve bu tersin normunu bulun.
3. $\ell^2$'nin, $S$'nin görüntü kümesinde olmayan bir vektörünü bulun ve bu görüntü kümesine uzaklığının $1$ olduğunu gösterin.
:::
