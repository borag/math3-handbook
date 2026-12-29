---
title: Dört üstelin determinantı
source: content/N24-integral-equations/10-toeplitz-szego/07-tplz-exponentials.md
source_hash: "63115063"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, ayrılabilir bir karmaşık $H$ Hilbert uzayı üzerindeki sınırlı iki operatör, $X$ ve $Y$, ve $e^{-X} e^{Y} e^{X} e^{-Y}$ çarpımı hakkındadır. $X$ ile $Y$ değişmeliyse çarpım $I$'dır. Değişmeli değillerse çarpım bundan ne kadar uzak olduklarını ölçer. Çarpımın determinantını hesaplıyoruz. Sıradaki kısımda $X$ ve $Y$ Toeplitz operatörleridir ve determinant, güçlü limit teoremindeki sabittir.

@sec:fdet-trace-class kısmındaki gibi, iz sınıfı bir operatör iki Hilbert-Schmidt operatörünün $UV$ çarpımıdır; burada iki çarpanın arasındaki uzay başka bir uzay olabilir. Böyle çarpımların sonlu bir toplamı yine bir çarpımdır. $T$ iz sınıfı bir operatör ve $C$ sınırlıysa $CT$ ve $TC$ iz sınıfı operatörlerdir ve $\operatorname{tr} CT = \operatorname{tr} TC$'dir.

Matrisler için $e^{-X} e^{Y} e^{X} e^{-Y}$'nin determinantı 1'dir, çünkü $e^X$ ile $e^{-X}$'in determinantları birbirini götürür. $YX - XY$'nin izi 0'dır. Sonsuz boyutlu bir uzayda bu iz, $YX - XY$ sonlu ranklı olsa bile, 0'dan farklı olabilir (@pit:fdet-commutator).

::: theorem thm:tplz-exponentials (Dört üstelin determinantı) {lean="none: the library has no determinants of operators on spaces of infinite dimension"}
$X$ ve $Y$, $H$ üzerinde sınırlı operatörler olsun ve $YX - XY$, iki Hilbert-Schmidt operatörünün çarpımlarının sonlu bir toplamı olsun. O zaman $e^{-X} e^{Y} e^{X} e^{-Y} - I$ iki Hilbert-Schmidt operatörünün çarpımıdır ve
$$ \det \big( e^{-X} e^{Y} e^{X} e^{-Y} \big) = e^{\operatorname{tr} (YX - XY)} . $$ {#eq:tplz-exponentials}
:::

J. William Helton ve Roger Howe böyle determinantları ve izleri inceledi [@heltonhowe1973], Torsten Ehrhardt da formülü genişletti [@ehrhardt2003]. İspatın fikri, $X$'in önüne bir $t$ parametresi koymaktır. Determinantın logaritmasının $t$'ye göre doğrusal olduğu ortaya çıkar. Bir determinantın türevi için olan kuralı kullanmak için, $t$'ye türevlenebilir biçimde bağlı çarpanlar gerekir. Sıradaki lemmanın içeriği budur.

::: lemma lem:tplz-commutator (Bir üstelle komütatörler) {lean="none: the library has no ideal of trace class operators"}
$W$ ve $X$, $H$ üzerinde sınırlı operatörler olsun ve $V : H \to H'$ ile $U : H' \to H$ Hilbert-Schmidt operatörleriyle $WX - XW = UV$ olsun. O zaman öyle bir $K$ Hilbert uzayı, öyle bir $\mathcal{V} : H \to K$ Hilbert-Schmidt operatörü ve $t \in \mathbb{R}$ için öyle $\mathcal{U}(t) : K \to H$ Hilbert-Schmidt operatörleri vardır ki
$$ W e^{tX} - e^{tX} W = \mathcal{U}(t) \, \mathcal{V} , $$ {#eq:tplz-commutator}
ve $\mathcal{U}(t)$, Hilbert-Schmidt normunda türevlenebilirdir.
:::

::: proof
$n \ge 1$ için $W$'yi $X^n$'nin çarpanlarından birbiri ardına geçiririz:
$$ W X^n - X^n W = \sum_{i + j = n - 1} X^i (WX - XW) X^j = \sum_{i + j = n - 1} X^i \, U V X^j . $$
$\frac{t^n}{n!}$ ile çarpar ve $n$ üzerinden toplarız. Bu şunu verir:
$$ W e^{tX} - e^{tX} W = \sum_{i, j \ge 0} \frac{t^{i+j+1}}{(i+j+1)!} \, X^i \, U V X^j . $$ {#eq:tplz-commutator-series}
$K$, $H'$'nün sayılabilir çoklukta kopyasının, her $(i, j)$ çifti için bir tane olmak üzere, direkt toplamı olsun. $\frac{1}{(i+j+1)!}$ çarpanını iki operatör arasında böleriz:
$$ \mathcal{V} x = \Big( \frac{1}{\sqrt{i! \, j!}} \, V X^j x \Big)_{i, j} , \qquad \mathcal{U}(t) (y_{ij}) = \sum_{i, j} t^{i+j+1} \, \frac{\sqrt{i! \, j!}}{(i+j+1)!} \, X^i U y_{ij} . $$
Çarpımları @eq:tplz-commutator-series eşitliğinin sağ tarafıdır. Blokların Hilbert-Schmidt normlarının kareleri toplanır. $\mathcal{V}$ için en çok $\lVert V \rVert_{\mathrm{HS}}^2 \sum_{i, j} \frac{\lVert X \rVert^{2j}}{i! \, j!} < \infty$ elde ederiz.

$\mathcal{U}(t)$ için $i + j + 1 = n$ olan blokları bir araya toplarız. Bu, $\mathcal{U}(t) = \sum_{n \ge 1} t^n \, \mathcal{U}_n$ verir. $c = \max(1, \lVert X \rVert)$ olsun. $n$ tane blok vardır ve $i! \, j! \le (n-1)!$'dir. Demek ki
$$ \lVert \mathcal{U}_n \rVert_{\mathrm{HS}}^2 \le n \cdot \frac{(n-1)!}{(n!)^2} \, c^{2n} \, \lVert U \rVert_{\mathrm{HS}}^2 = \frac{c^{2n}}{n!} \, \lVert U \rVert_{\mathrm{HS}}^2 . $$
$\sum_n t^n \, \mathcal{U}_n$ kuvvet serisi ve türev serisi, her $t$ için Hilbert-Schmidt normunda yakınsar. $K$'den $H$'ye Hilbert-Schmidt operatörleri bu normla bir Hilbert uzayı oluşturur, dolayısıyla toplam vardır ve terim terim türevi alınabilir.
:::

::: proof (Proof of @thm:tplz-exponentials)
*Adım 1: $t$'nin bir fonksiyonu.* Lemmayı $X$'in yerinde $Y$ ve $W$'nin yerinde $X$ ile kullanırız. $XY - YX$ komütatörü iz sınıfı bir operatördür. Demek ki $s \in \mathbb{R}$ için, türevlenebilir bir $\mathcal{U}_1$ ile
$$ X e^{sY} - e^{sY} X = \mathcal{U}_1(s) \, \mathcal{V}_1 $$ {#eq:tplz-step-one}
olur. Özel olarak $R = e^Y X - X e^Y$ iz sınıfı bir operatördür. Şimdi lemmayı $W = e^Y$ ve $X$ için kullanırız. Bu, $e^Y e^{tX} - e^{tX} e^Y = \mathcal{U}(t) \mathcal{V}$ verir. Demek ki
$$ A(t) = e^{-tX} e^{Y} e^{tX} e^{-Y} = I + e^{-tX} \, \mathcal{U}(t) \cdot \mathcal{V} \, e^{-Y} . $$
$I$'dan sonraki iki çarpan da Hilbert-Schmidt operatörüdür. Birincisi $t$'ye göre türevlenebilirdir, ikincisi $t$'ye bağlı değildir. $t = 1$ için bu, birinci iddiadır.

*Adım 2: türev.* $f(t) = \det A(t)$ olsun; o zaman $f(0) = 1$'dir. $A(t)$ operatörü tersinirdir, dolayısıyla $f(t) \ne 0$'dır ve @thm:fdet-trace-class-determinant teoreminin 5. maddesi gereğince
$$ \frac{f'(t)}{f(t)} = \operatorname{tr} \big( A(t)^{-1} A'(t) \big) . $$
$X$, $e^{tX}$ ile değişmeli olduğundan çarpım kuralı şunu verir:
$$ A'(t) = e^{-tX} \big( e^Y X - X e^Y \big) e^{tX} e^{-Y} = e^{-tX} R \, e^{tX} e^{-Y} . $$
$A(t)^{-1} = e^{Y} e^{-tX} e^{-Y} e^{tX}$ ile şunu elde ederiz:
$$ A(t)^{-1} A'(t) = \big( e^{Y} e^{-tX} \big) \, e^{-Y} R \, \big( e^{tX} e^{-Y} \big) . $$
$e^{-Y} R$ iz sınıfı bir operatördür, iki parantez ise sınırlıdır ve birbirinin tersidir. Demek ki iz $\operatorname{tr}(e^{-Y} R)$'dir. Bu, $t$'ye bağlı değildir. Buradan $f(t) = e^{t \operatorname{tr}(e^{-Y} R)}$ ve
$$ \det \big( e^{-X} e^{Y} e^{X} e^{-Y} \big) = f(1) = e^{\operatorname{tr} (X - e^{-Y} X e^{Y})} . $$

*Adım 3: iz.* Geriye $\operatorname{tr} (X - e^{-Y} X e^{Y}) = \operatorname{tr}(YX - XY)$ olduğunu göstermek kalır. $g(s) = X - e^{-sY} X e^{sY}$ olsun. @eq:tplz-step-one gereğince $g(s) = - e^{-sY} \, \mathcal{U}_1(s) \cdot \mathcal{V}_1$'dir. Birinci çarpan Hilbert-Schmidt normunda türevlenebilirdir. @prop:fdet-trace içindeki iz sınırı gereğince $\operatorname{tr} g(s)$ türevlenebilirdir ve türevi $g'(s)$'nin izidir. Çarpım kuralı şunu verir:
$$ g'(s) = e^{-sY} (YX - XY) \, e^{sY} , \qquad \operatorname{tr} g'(s) = \operatorname{tr} (YX - XY) . $$
$g(0) = 0$ olduğundan $\operatorname{tr} g(1) = \operatorname{tr}(YX - XY)$'dir.
:::

Adım 2'de $\operatorname{tr} CT = \operatorname{tr} TC$ kuralı, iz sınıfı $e^{-Y} R$ operatörüne ve sınırlı operatörlere uygulanır. Kuralı $\operatorname{tr}(YX - XY)$'nin kendisi için kullanmak ve bunun 0 olduğu sonucunu çıkarmak olanaklı değildir, çünkü $X$ ve $Y$ yalnızca sınırlıdır.

::: example ex:tplz-four-shifts (İki kaydırmanın üstelleri)
$X = S$, $H^2$ üzerindeki sağa kaydırma ve $Y = S^*$ olsun. O zaman $YX - XY = S^* S - S S^*$, sabit fonksiyonlar üzerine izdüşümdür. Bu, izi 1 olan 1 ranklı bir operatördür. Teorem şunu verir:
$$ \det \big( e^{-S} e^{S^*} e^{S} e^{-S^*} \big) = e . $$
$S$ yerine onun $S_n = T_n(z)$ köşesini koyarsak determinant her $n$ için 1'dir. $S_n^* S_n - S_n S_n^*$ komütatörünün köşegen elemanları $1, 0, \dots, 0, -1$'dir. İlk eleman sonsuz operatörünkidir. Son eleman olan $-1$ kesmeden gelir ve izi 0 yapar. $n$ büyüyünce bu eleman uzaklaşır ve limitte kaybolur.
:::

Demek ki dört çarpanı tek tek kesmemeliyiz. Önce sonsuz dört operatörü çarpar, sonra kesersek @thm:fdet-trace-class-determinant teoreminin 1. maddesi gereğince determinantlar $e$'ye yakınsar. Sıradaki kısım, bu sayıların $e^{z + 1/z}$ sembolünün Toeplitz determinantları olduğunu gösterir.

::: check chk:tplz-exponentials
1. Teorem $e^{-Y} e^{X} e^{Y} e^{-X}$'in determinantı için ne söyler? Bunun @thm:fdet-trace-class-determinant teoreminin 2. ve 3. maddeleriyle uyuştuğunu kontrol edin.
2. $x$ ve $y$ karmaşık sayılarıyla $X = xS$ ve $Y = yS^*$ için determinantı hesaplayın.
3. $X$ ve $Y$ Hilbert-Schmidt operatörleri olsun. Determinantın 1 olduğunu gösterin.
:::
