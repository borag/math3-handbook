---
title: Bir iz olarak indeks
source: content/N24-integral-equations/11-index-theorems/06-gkrn-trace.md
source_hash: "9522134f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir operatörün indeksi bir tam sayıdır; $I - BA$ ve $I - AB$ operatörleri ise $B$'nin, $A$'nın bir tersi olmaktan ne kadar uzak olduğunu ölçer. Bu iki hatanın izleri varsa izlerin farkı indekstir. Pürüzsüz sembollü bir Toeplitz operatörü için izler, Fourier katsayılarından oluşan toplamlardır. Böylece dolanım sayısı için integrali ikinci kez buluruz.

## Bütün operatörler için bir formül

$H$ bir Hilbert uzayı olsun. $X$ ve $Y$, $H$ üzerinde Hilbert-Schmidt operatörleriyse $XY$'nin izi tanımlıdır ve $\operatorname{tr} XY = \operatorname{tr} YX$'tir (@prop:fdet-trace). İz doğrusaldır: böyle çarpımların bir toplamı için bir tek ortonormal taban kullanır ve serileri toplarız.

::: theorem thm:gkrn-trace-formula (İndeks için iz formülü) {lean="none: the library has the trace only for operators of finite rank"}
$A, B \in B(H)$, $I - BA$ ve $I - AB$'nin her biri iki Hilbert-Schmidt operatörünün çarpımı olacak biçimde olsun. O zaman $A$ bir Fredholm operatörüdür ve
$$ \operatorname{ind} A = \operatorname{tr}(I - BA) - \operatorname{tr}(I - AB) . $$ {#eq:gkrn-trace-formula}
:::

::: proof
*Plan.* Sonlu rank farkıyla ters olan özel bir $G$ için iki iz, indeksteki iki boyuttur. Sonra izlerin farkının $B$ ve $G$ için aynı olduğunu gösteririz. Bu yalnızca $\operatorname{tr} XY = \operatorname{tr} YX$'i kullanır.

*Adım 1. Özel bir ters.* Hilbert-Schmidt operatörleri kompakttır, dolayısıyla @thm:gkrn-atkinson gereğince $A$ bir Fredholm operatörüdür. $G$, @eq:gkrn-generalized-inverse eşitliklerindeki operatör olsun. O zaman $I - GA = P_1$ ve $I - AG = P_2$, rankları $\dim \ker A$ ve $\operatorname{codim} \operatorname{ran} A$ olan sonlu ranklı izdüşümlerdir. $\ker A$'nın tümleyenini ve $\operatorname{ran} A$'nın tümleyenini ortogonal tümleyenler olarak seçebiliriz; o zaman $P_1$ ve $P_2$ ortogonal izdüşümdür. Görüntüsünün bir tabanını içeren bir ortonormal tabanda, sonlu ranklı bir ortogonal izdüşümün izi rankına eşittir. Demek ki
$$ \operatorname{tr}(I - GA) - \operatorname{tr}(I - AG) = \operatorname{ind} A . $$

*Adım 2. İki tersin farkı.* $D = B - G$ olsun. $B = B(AG + P_2) = (BA) G + B P_2$'den
$$ D = B P_2 - (I - BA) \, G . $$ {#eq:gkrn-difference}
elde ederiz. Varsayım gereğince Hilbert-Schmidt operatörleriyle $I - BA = X_1 Y_1$'dir. Sonlu ranklı bir operatör bir Hilbert-Schmidt operatörüdür, bir Hilbert-Schmidt operatörü ile sınırlı bir operatörün çarpımı da öyledir. Demek ki dört Hilbert-Schmidt operatörü $X_1$, $Y = -Y_1 G$, $X_2 = B P_2$ ve $Y_2 = P_2$ ile $D = X_1 Y + X_2 Y_2$'dir.

*Adım 3. İzlerin farkı.* $(I - BA) - (I - GA) = -DA$ ve $(I - AB) - (I - AG) = -AD$'dir. Hilbert-Schmidt operatörlerinin bir $XY$ çarpımı için, iz kuralını iki kez kullanmak şunu verir:
$$ \operatorname{tr}(XYA) = \operatorname{tr}\big( X \cdot YA \big) = \operatorname{tr}\big( YA \cdot X \big) = \operatorname{tr}\big( Y \cdot AX \big) = \operatorname{tr}\big( AX \cdot Y \big) = \operatorname{tr}(AXY) . $$ {#eq:gkrn-cycle}
Demek ki $\operatorname{tr} DA = \operatorname{tr} AD$'dir ve iki izin farkı $B$ ve $G$ için aynıdır.
:::

Bu, **indeks için iz formülü**dür (trace formula for the index). @eq:gkrn-trace-formula eşitliğinin sol tarafı bir tam sayıdır. Sağ taraf iki sonsuz toplamın farkıdır ve başka bir $B$ seçersek değişmez. Formülü $\operatorname{ind} A = \operatorname{tr}(AB - BA)$ olarak da okuyabiliriz, ama burada komütatörün izi 0 olmayabilir, çünkü $AB$ ve $BA$'nın kendi izleri yoktur.

::: pitfall pit:gkrn-finite-trace (Sonlu büyüklükte matrisler)
$n \times n$ boyutlu $A$ ve $B$ matrisleri için her zaman $\operatorname{tr}(I - BA) = \operatorname{tr}(I - AB)$'dir. Demek ki indeksi, köşelerin $T_n(c) \, T_n(a)$ ve $T_n(a) \, T_n(c)$ çarpımlarının izlerinden hesaplayamayız. İki iz her $n$ için eşittir. Böyle bir çarpım birim matristen hem birinci satırın yakınında *hem de* son satırın yakınında farklıdır. $n \to \infty$ limitinde yalnızca birinci satırın yakınındaki hata $H^2$ üzerindeki operatörlere aittir. Önce sonsuz matrislerin çarpımlarını hesaplamalı, izi ondan sonra almalıyız.
:::

## Pürüzsüz semboller

Sıfırı olmayan $a \in C(\mathbb{T})$ için $c = \frac1a$ olsun. $B = T(c)$ operatörü, @prop:tplz-product gereğince, şunları sağlar:
$$ I - T(c) T(a) = H(c) H(\tilde a) , \qquad I - T(a) T(c) = H(a) H(\tilde c) . $$ {#eq:gkrn-two-errors}
$a$ ve $c$'nin katsayıları genel bir sürekli fonksiyonunkinden biraz daha hızlı azalıyorsa dört Hankel operatörü de Hilbert-Schmidt operatörüdür.

::: lemma lem:gkrn-half-derivative (Bir sembolün tersi) {lean="none: the library does not have this space of functions on the circle"}
$a \in C(\mathbb{T})$'nin sıfırı olmasın ve $\sum_{k \in \mathbb{Z}} |k| \, |a_k|^2 < \infty$ olsun. O zaman $c = \frac1a$ için $\sum_{k \in \mathbb{Z}} |k| \, |c_k|^2 < \infty$'dur.
:::

::: proof
$f \in L^2(\mathbb{T})$ olsun. $z \mapsto f(e^{it} z) - f(z)$ fonksiyonunun katsayıları $(e^{ikt} - 1) f_k$'dir. $k \ge 1$ için $\frac{e^{ikt} - 1}{e^{it} - 1} = 1 + e^{it} + \dots + e^{i(k-1)t}$'dir ve Parseval özdeşliği gereğince modülünün karesinin $t$ üzerinden ortalaması $k$'dir. $k \le -1$ için, eşleniğini alarak, $|k|$'dir. Demek ki
$$ \frac{1}{2\pi} \int_0^{2\pi} \frac{1}{|e^{it} - 1|^2} \int_{\mathbb{T}} |f(e^{it} z) - f(z)|^2 \, dm(z) \, dt = \sum_{k \in \mathbb{Z}} |k| \, |f_k|^2 , $$ {#eq:gkrn-half-derivative}
olur; burada iki taraf da $\infty$ olabilir. Hiçbir terim negatif değildir, dolayısıyla toplam ile integralin sırasını değiştirebiliriz.

$\delta = \min |a| > 0$ olsun. O zaman $|c(x) - c(y)| = \frac{|a(y) - a(x)|}{|a(x) a(y)|} \le \delta^{-2} |a(x) - a(y)|$'dir. Demek ki @eq:gkrn-half-derivative eşitliğinin sol tarafı $f = c$ için, $f = a$ için olan sol tarafın en çok $\delta^{-4}$ katıdır ve bu sonludur.
:::

::: corollary cor:gkrn-trace-symbol (Bir Toeplitz operatörü için iz formülü) {lean="none: rests on thm:gkrn-trace-formula"}
$a \in C(\mathbb{T})$'nin sıfırı olmasın, $\sum_{k \in \mathbb{Z}} |k| \, |a_k|^2 < \infty$ ve $c = \frac1a$ olsun. O zaman
$$ \operatorname{ind} T(a) = \sum_{k \ge 1} k \, c_k \, a_{-k} - \sum_{k \ge 1} k \, a_k \, c_{-k} = - \sum_{k \in \mathbb{Z}} k \, a_k \, c_{-k} . $$ {#eq:gkrn-trace-sum}
$a$ çember üzerinde sürekli türevlenebilirse bu sayı şudur:
$$ - \frac{1}{2\pi i} \int_{\mathbb{T}} \frac{a'(z)}{a(z)} \, dz . $$ {#eq:gkrn-trace-integral}
:::

::: proof
@lem:gkrn-half-derivative lemması ve @cor:tplz-product-error sonucunun 2. maddesi gereğince @eq:gkrn-two-errors içindeki operatörler iki Hilbert-Schmidt operatörünün çarpımlarıdır. İzleri, @eq:tplz-product-trace gereğince $\sum_{k \ge 1} k \, c_k a_{-k}$ ve $\sum_{k \ge 1} k \, a_k c_{-k}$'dir. Şimdi $A = T(a)$ ve $B = T(c)$ ile @thm:gkrn-trace-formula birinci eşitliği verir. Birinci toplamda $k$ yerine $-k$ koyun. Bu, ikincisini verir.

$a$ sürekli türevlenebilir olsun; $z = e^{i\theta}$'da $a'(z) = \frac{1}{iz} \frac{d}{d\theta} a(e^{i\theta})$'dır. $z a'(z) = \frac1i \frac{d}{d\theta} a$ fonksiyonu süreklidir ve katsayıları $k a_k$'dir (@prop:fser-derivative). Demek ki $\sum k^2 |a_k|^2 < \infty$'dur ve $a$ üzerindeki varsayım geçerlidir. $dz = iz \, d\theta$ ve Parseval özdeşliği ile
$$ \frac{1}{2\pi i} \int_{\mathbb{T}} \frac{a'(z)}{a(z)} \, dz = \int_{\mathbb{T}} z a'(z) \, c(z) \, dm = \sum_{k \in \mathbb{Z}} k \, a_k \, c_{-k} . $$
:::

@eq:gkrn-trace-integral içindeki integral, işaretiyle birlikte, @eq:rhpr-index-integral gereğince $-\operatorname{wind} a$'dır. Demek ki pürüzsüz semboller için indeks teoreminin homotopi kullanmayan ikinci bir ispatı vardır. Birinci ispat yalnızca $a$'nın sürekli olmasını gerektirir. İkincisi daha fazlasını gösterir: sağdaki integral herhangi bir sayı olabilirmiş gibi görünür, ama bir tam sayıdır, çünkü iki boyutun farkıdır.

::: example ex:gkrn-trace (2z + 1 için integral)
$a(z) = 2z + 1$ olsun. $-\frac12$ sıfırı disktedir ve çember üzerinde
$$ c(z) = \frac{1}{2z + 1} = \frac{1}{2z} \cdot \frac{1}{1 + \frac{1}{2z}} = \sum_{k \ge 1} (-1)^{k-1} \, 2^{-k} \, z^{-k} . $$
Demek ki $c$'nin yalnızca negatif kuvvetleri vardır ve @prop:tplz-product gereğince tam olarak $T(c) T(a) = I$'dır. Birinci iz 0'dır. İkincisi için yalnızca $k = 1$ önemlidir: $\sum_{k \ge 1} k a_k c_{-k} = 1 \cdot 2 \cdot \frac12 = 1$. Demek ki $\operatorname{ind} T(a) = 0 - 1 = -1$'dir. İntegral de aynı sonucu verir:
$$ - \frac{1}{2\pi i} \int_{\mathbb{T}} \frac{2}{2z + 1} \, dz = -1 $$
Bu, $-\frac12$'deki rezidüden çıkar. $I - T(a) T(c)$ operatörü, $T(c)$'nin sıfır uzayı üzerine $T(a)$'nın görüntüsü boyunca izdüşümdür. Bu sıfır uzayı sabitlerden oluşur. Demek ki izdüşümün rankı 1, izi 1'dir.
:::

İki türden katsayıları da olan bir sembol için iki iz tam sayı değildir. Şöyle olsun:
$$ a(z) = z \, \exp\Big( \frac{4}{5z} - \frac{9z}{10} \Big) . $$ {#eq:gkrn-trace-symbol-example}
Dolanım sayısı 1'dir. Program $\operatorname{tr}(I - T(c)T(a)) = 0.0944274$ ve $\operatorname{tr}(I - T(a)T(c)) = 1.0944274$ bulur. Fark, yuvarlama hataları dışında, $-1$'dir. @fig:gkrn-trace toplamların terimlerini gösterir.

```go file=examples/N24/index/index.go region=traces
ak := toeplitz.Coefficients(a, points)
ck := toeplitz.Coefficients(func(z complex128) complex128 { return 1 / a(z) }, points)
for k := 1; k <= terms; k++ {
    left += complex(float64(k), 0) * ck(k) * ak(-k)
    right += complex(float64(k), 0) * ak(k) * ck(-k)
}
return left, right
```

::: figure fig:gkrn-trace {fig=n24-gkrn-trace width=0.8}
@eq:gkrn-trace-symbol-example sembolü ve $c = \frac1a$ için $k \, a_k \, c_{-k}$ terimleri. Resimdeki hiçbir çubuğun yüksekliği tam sayı değildir, ama bütün çubukların toplamı 1, yani $a$'nın dolanım sayısıdır. $k \ge 1$ olan çubukların toplamı $\operatorname{tr}(I - T(a)T(c))$, $k \le -1$ olan çubukların toplamı $-\operatorname{tr}(I - T(c)T(a))$'dır.
:::

Aynı hesap sürekli türevlenebilir iki $a$ ve $b$ sembolü için de işler. @eq:tplz-product-trace gereğince
$$ \operatorname{tr}\big( T(a) T(b) - T(b) T(a) \big) = \sum_{k \in \mathbb{Z}} k \, b_k \, a_{-k} = \frac{1}{2\pi i} \int_{\mathbb{T}} a(z) \, b'(z) \, dz . $$ {#eq:gkrn-commutator-trace}
$b = \frac1a$ için sol taraf $T(a)$'nın indeksidir. William Helton ve Roger Howe, daha genel operatörler için komütatörlerin izlerini inceledi [@heltonhowe1975].

::: check chk:gkrn-trace
1. $a(z) = z^3$ ve $c(z) = z^{-3}$ için iki izi hesaplayın.
2. @thm:gkrn-trace-formula teoreminin ispatı, hataların *iki* Hilbert-Schmidt operatörünün çarpımları olmasını nerede kullanır?
3. $a(z) = 1 - \frac z2$ için iki izi hesap yapmadan bulun.
:::
