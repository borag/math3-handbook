---
title: Diskriminant
source: content/A5-galois-theory/10-computing-galois-groups/01-cgal-discriminant.md
source_hash: "2aa19453"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$ax^2 + bx + c$ ikinci dereceden polinomunun diskriminantı, S15'teki $b^2 - 4ac$ ifadesidir (@def:qf-discriminant). $\alpha_1, \alpha_2$ bu polinomun kökleriyse $\alpha_1 + \alpha_2 = -b/a$ ve $\alpha_1\alpha_2 = c/a$ olur, dolayısıyla
$$ a^2(\alpha_1 - \alpha_2)^2 = a^2\big((\alpha_1 + \alpha_2)^2 - 4\alpha_1\alpha_2\big) = b^2 - 4ac . $$
Diskriminant, köklerin farkının karesinin, paydaları yok etmek için bir sabitle çarpılmış hâlidir. Aynı fikir her derecede işler.

::: definition def:cgal-discriminant (Polinomun diskriminantı)
$K$ bir cisim olsun ve $f = a\prod_{i=1}^n (x - \alpha_i) \in K[x]$, $n \geq 1$ dereceli bir polinom olsun. Kökleri $\alpha_i$ bir parçalanma cismindedir. Şunu tanımlayalım:
$$ \delta = \prod_{1 \leq i < j \leq n} (\alpha_i - \alpha_j) . $$
$\Delta(f) = a^{2n-2}\delta^2$ ifadesine bu **polinomun diskriminantı** (discriminant of a polynomial) denir. Hangi $f$ olduğu belli ise $\Delta$ yazarız.
:::

::: lean def:cgal-discriminant
:::

Diskriminant ancak ve ancak iki kök çakışıyorsa, yani $f$ ayrılabilir değilse 0 olur. Köklerin bir permütasyonu $\delta$'nın olsa olsa işaretini değiştirir, bu yüzden $\delta^2$ köklerin simetrik bir polinomudur. @cor:splf-symmetric-roots gereğince $\delta^2$, $f/a$ polinomunun katsayılarının bir polinomudur ve böylece $\Delta(f)$, $K$ içindedir. $a^{2n-2}$ çarpanı, $\Delta(f)$ ifadesini, $f$'nin katsayılarının tam sayı katsayılı bir polinomu yapar. $n = 2$ için, yukarıdaki hesaba göre bu ifade $b^2 - 4ac$'dir.

## Diskriminantı hesaplamak

Kökler nadiren bilinir, bu yüzden katsayılarla yazılmış bir formüle ihtiyacımız var. Türev böyle bir formül verir.

::: proposition prop:cgal-cubic-formula (Türevden diskriminant)
$f = a\prod_{i=1}^n (x - \alpha_i)$ ve $n \geq 2$ olsun. O zaman
$$ \Delta(f) = (-1)^{n(n-1)/2}\, a^{n-2} \prod_{i=1}^n f'(\alpha_i) = (-1)^{n(n-1)/2}\, \frac{\operatorname{Res}(f, f')}{a} . $$
$x^3 + px + q$ kübik polinomu için bu $\Delta = -4p^3 - 27q^2$ verir. $ax^3 + bx^2 + cx + d$ için verdiği sonuç şudur:
$$ \Delta = b^2c^2 - 4ac^3 - 4b^3d - 27a^2d^2 + 18abcd . $$
:::

::: proof
Çarpım kuralına göre $f'(\alpha_i) = a\prod_{j \neq i}(\alpha_i - \alpha_j)$ olur. Dolayısıyla $\prod_i f'(\alpha_i) = a^n \prod_{i \neq j}(\alpha_i - \alpha_j)$ olur; sağdaki çarpım sıralı ikililer üzerinden alınır. $i < j$ olan her sırasız $\{i, j\}$ çifti, çarpımı $(\alpha_i - \alpha_j)(\alpha_j - \alpha_i) = -(\alpha_i - \alpha_j)^2$ olan iki çarpan verir. $n(n-1)/2$ çift vardır, bu yüzden şunu buluruz:
$$ \prod_i f'(\alpha_i) = (-1)^{n(n-1)/2} a^n \delta^2 , $$
ve $a^{n-2}$ ile çarpmak birinci formülü verir. @def:splf-resultant gereğince $\operatorname{Res}(f, f') = a^{n-1}\prod_i f'(\alpha_i)$ olur, çünkü karakteristik 0'da $f'$ polinomunun derecesi $n - 1$'dir. Bu ikinci formülü verir.

$x^3 + px + q$ için @thm:kumm-cubic, 2. madde, $\delta^2 = -4p^3 - 27q^2$ değerini hesaplamıştı. Genel bir kübik için $a$'ya bölün ve $x = y - b/(3a)$ yazın. Bu kaydırma köklerin farklarını değiştirmez ve sonuç $p = (3ac - b^2)/(3a^2)$ ve $q = (2b^3 - 9abc + 27a^2d)/(27a^3)$ olmak üzere $y^3 + py + q$ olur. Bu durumda $\Delta = a^4(-4p^3 - 27q^2)$ olur ve açınca formül çıkar.
:::

::: lean prop:cgal-cubic-formula
:::

Resültant, Sylvester matrisinin determinantıdır (@exr:splf-sylvester), bu yüzden ikinci formül $\Delta$ değerini kökler olmadan, kesin aritmetikle hesaplar. `galoisgroup` paketi bunu böyle yapar ve Bölüm 2'deki `symmetric` paketinin `Resultant` fonksiyonunu kullanır.

::: algorithm alg:cgal-discriminant (Resültanttan diskriminant)
1. Girdi: $n \geq 2$ dereceli monik bir $f \in \mathbb{Z}[x]$
2. Sylvester matrisiyle $r \gets \operatorname{Res}(f, f')$ hesaplayın
3. $n(n-1)/2$ tek sayı ise $r \gets -r$ alın
4. $r$ değerini döndürün
:::

```go file=examples/A5/galoisgroup/galoisgroup.go region=discriminant
n := f.Deg()
r := symmetric.Resultant(toRat(f), toRat(Derivative(f))) // prod f'(a_i)
if (n*(n-1)/2)%2 == 1 {
    r.Neg(r) // the sign (-1)^(n(n-1)/2)
}
```

::: example ex:cgal-cubic-discriminants (Altı kübik)
$-4p^3 - 27q^2$ formülü şunları verir:

| $f$ | $p$ | $q$ | $\Delta(f)$ |
| --- | --- | --- | --- |
| $x^3 - 3x + 1$ | $-3$ | $1$ | $108 - 27 = 81 = 9^2$ |
| $x^3 - 2$ | $0$ | $-2$ | $-108$ |
| $x^3 - 7x + 7$ | $-7$ | $7$ | $1372 - 1323 = 49 = 7^2$ |
| $x^3 - x - 1$ | $-1$ | $-1$ | $4 - 27 = -23$ |
| $x^3 + x + 1$ | $1$ | $1$ | $-4 - 27 = -31$ |

$a = b = 1$, $c = -2$ ve $d = -1$ olan $x^3 + x^2 - 2x - 1$ için genel formül $4 + 32 + 4 - 27 + 36 = 49$ verir.
:::

## Diskriminantın işareti

$\mathbb{R}$ üzerinde $\Delta$'nın işareti gerçek köklerin sayısını verir. $f \in \mathbb{R}[x]$ polinomunun kökleri farklı olsun ve gerçek olmayan $s$ tane karmaşık eşlenik kök çifti bulunsun. $\delta^2$ içinde iki kökü de gerçek olan bir $(\alpha_i - \alpha_j)^2$ çarpanı pozitiftir. Bir $\beta, \overline\beta$ eşlenik çifti $(\beta - \overline\beta)^2 = (2i\operatorname{Im}\beta)^2 < 0$ verir. Kalan çarpanlar, gerçek bir $\gamma$ için $(\gamma - \beta)^2$ ve $(\gamma - \overline\beta)^2$ gibi eşlenik çiftler hâlinde gelir ve böyle her çiftin çarpımı pozitiftir. Böylece $\Delta$'nın işareti $(-1)^s$ olur.

Gerçek bir kübikte $s = 0$ ya da $s = 1$ olur. Dolayısıyla $x^3 + px + q$ polinomunun $-4p^3 - 27q^2 > 0$ ise üç gerçek kökü, bu sayı negatif ise bir gerçek kökü vardır. $(p, q)$ düzleminde $4p^3 + 27q^2 = 0$ eğrisi bir sivri uçtur ve iki durumu ayırır (@fig:cgal-discriminant).

::: figure fig:cgal-discriminant {fig=a5-cgal-discriminant width=0.8}
$x^3 + px + q$ kübikleri için $\Delta = -4p^3 - 27q^2$ ifadesinin işareti. Gölgeli sivri ucun içinde $\Delta > 0$ ve üç gerçek kök vardır; dışında $\Delta < 0$ ve bir gerçek kök vardır. Eğri üzerinde iki kök çakışır. Noktalar bölümdeki dört kübiktir. $q$ ekseni, $p$ ekseninin yarı ölçeğinde çizilmiştir.
:::

## Diskriminant ve alterne grup

$\delta$'nın işareti, gerçek köklerin sayısından fazlasını taşır. Ayrılabilir bir $f \in K[x]$ polinomunun köklerini $\alpha_1, \dots, \alpha_n$ diye numaralandırın; böylece $G = \operatorname{Gal}(f)$ içindeki her $\sigma$, $\sigma(\alpha_i) = \alpha_{\sigma(i)}$ olacak biçimde $\{1, \dots, n\}$ kümesinin bir permütasyonu olur.

::: theorem thm:cgal-discriminant-square (Diskriminant alterne grubu belirler)
$K$ cisminin karakteristiği 0 olsun ve $f \in K[x]$, parçalanma cismi $L$ ve grubu $G \leq S_n$ olan, $n \geq 2$ dereceli ayrılabilir bir polinom olsun. O zaman:

1. her $\sigma \in G$ için $\sigma(\delta) = \operatorname{sgn}(\sigma)\,\delta$;
2. ancak ve ancak $\Delta(f)$, $K$ içinde bir kare ise $G \subseteq A_n$ olur;
3. $G \cap A_n$ grubunun sabit cismi $K(\delta) = K(\sqrt{\Delta(f)})$ cismidir.
:::

::: proof
1. $\sigma$'yı çarpıma uygulayın: $\sigma(\delta) = \prod_{i < j}(\alpha_{\sigma(i)} - \alpha_{\sigma(j)})$. Her sırasız kök çifti bunun içinde bir kez geçer: $\sigma(i) < \sigma(j)$ ise $\delta$'daki sırayla, $\sigma(i) > \sigma(j)$ ise ters sırayla. İkinci durum $\sigma(1), \dots, \sigma(n)$ listesinin bir inversiyonudur ve bir $-1$ çarpanına mal olur. Böylece $\sigma(\delta) = (-1)^{N(\sigma)}\delta$ olur; burada $N(\sigma)$ inversiyon sayısıdır ve bu, @def:permutation-sign gereğince $\operatorname{sgn}(\sigma)\,\delta$'ya eşittir.
2. Kökler farklıdır, bu yüzden $\delta \neq 0$ olur ve karakteristik 0'da $\delta \neq -\delta$ olur. 1. madde gereğince $\sigma$, ancak ve ancak çift permütasyon ise $\delta$'yı sabit bırakır. $G$'nin sabit cismi $K$'dir (@thm:ftgt-galois-equiv), dolayısıyla ancak ve ancak $G \subseteq A_n$ ise $\delta \in K$ olur. $a \in K^\times$ olduğundan $\Delta = a^{2n-2}\delta^2$ ifadesi ancak ve ancak $\delta^2$ kare ise $K$ içinde bir karedir ve $\delta^2$'nin $L$ içindeki karekökleri $\pm\delta$'dır. Böylece $\Delta$, ancak ve ancak $\delta \in K$ ise $K$ içinde bir karedir.
3. 1\. madde gereğince $G$'nin $\delta$'yı sabit bırakan alt grubu $G \cap A_n$ olur. Temel teoreme (@thm:ftgt-fundamental) göre bunun sabit cismi $K(\delta)$ cismidir ve $K(\delta) = K(a^{n-1}\delta) = K(\sqrt\Delta)$ olur.
:::

::: lean thm:cgal-discriminant-square
:::

Böylece $G \cap A_n$ alt grubunun $G$ içindeki indeksi 1 ya da 2'dir ve sabit cismi $K$ ya da ikinci dereceden $K(\sqrt\Delta)$ cismidir. @ex:cgal-cubic-discriminants örneğindeki kübiklerden $x^3 - 3x + 1$ polinomunun grubu $A_3$ içindedir, $x^3 - 2$ polinomunun grubu ise değildir. @sec:cgal-cubics ikisini de tamamlar.

Teorem, aynı ispatla $p \neq 2$ karakteristiğinde de geçerlidir; $\delta = -\delta$ olan karakteristik 2'de ise bozulur.

::: check chk:cgal-discriminant
1. $x^3 - 4x + 1$ polinomunun diskriminantını hesaplayın ve kaç gerçek kökü olduğunu söyleyin.
2. $\Delta(x^2 + 1)$ değerini hem $\pm i$ köklerinden hem de $b^2 - 4ac$ ifadesinden hesaplayın.
3. $f = x^4 - 2$ olsun. Kökleri kullanmadan, @prop:cgal-cubic-formula ile $\Delta(f) = -2048$ olduğunu gösterin. ($f'(\alpha) = 4\alpha^3$ olduğundan $\prod f'(\alpha_i) = 4^4(\prod\alpha_i)^3$ olur.) $\operatorname{Gal}(f)$ grubu $A_4$ içinde midir?
:::
