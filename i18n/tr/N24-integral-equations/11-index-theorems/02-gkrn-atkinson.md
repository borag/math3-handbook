---
title: Kompakt operatörler farkıyla tersinirlik
source: content/N24-integral-equations/11-index-theorems/02-gkrn-atkinson.md
source_hash: "126d2ecb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir operatörün indeksini tanımdan bulmak için sıfır uzayını ve görüntüsünü bilmemiz gerekir. Bu kısım, ikisine de ihtiyaç duymayan bir test verir. Bir operatör, ancak ve ancak kompakt operatörler farkıyla bir tersi varsa bir Fredholm operatörüdür.

## Atkinson teoremi

::: theorem thm:gkrn-atkinson (Atkinson teoremi) {lean="none: Mathlib has the version with an inverse modulo operators of finite rank, but not the one with compact operators"}
$X$ ve $Y$ Banach uzayları ve $A \in B(X, Y)$ olsun. Aşağıdakiler denktir.

1. $A$ bir Fredholm operatörüdür.
2. $I - BA$ ve $I - AB$'nin rankları sonlu olan bir $B \in B(Y, X)$ operatörü vardır.
3. $I - B_1 A$ ve $I - A B_2$ kompakt olan $B_1, B_2 \in B(Y, X)$ operatörleri vardır.
:::

::: proof
İki yarı, @thm:fred-index-stable teoreminin ispatının içindedir. Onları hatırlatıyoruz.

*1'den 2'ye.* $A$ bir Fredholm operatörü olsun. Görüntüsü @lem:fred-closed-range gereğince kapalıdır. Sıfır uzayının kapalı bir $X_1$ tümleyeni, görüntünün de sonlu boyutlu bir $Y_1$ tümleyeni vardır. O zaman $A$, $X_1$'i $\operatorname{ran} A$ üzerine birebir örten olarak gönderir. Bu dönüşümün tersi sınırlıdır (@thm:omap-bounded-inverse). $Q$, $Y$'nin $\operatorname{ran} A$ üzerine, $Y_1$ boyunca sınırlı izdüşümü olsun ve $B = (A|_{X_1})^{-1} Q$ olsun. O zaman
$$ BA = I - P_1 , \qquad AB = I - P_2 , $$ {#eq:gkrn-generalized-inverse}
Burada $P_1$, $\ker A$ üzerine $X_1$ boyunca izdüşüm, $P_2 = I - Q$ ise $Y_1$ üzerine $\operatorname{ran} A$ boyunca izdüşümdür. İkisinin de rankı sonludur: sırasıyla $\dim \ker A$ ve $\operatorname{codim} \operatorname{ran} A$.

*2'den 3'e.* Sonlu ranklı operatörler kompakttır.

*3'ten 1'e.* $K_1 = I - B_1 A$ ve $K_2 = I - A B_2$ olsun. $Ax = 0$ ise $K_1 x = x$'tir. Demek ki $\ker A \subseteq \ker(I - K_1)$'dir ve bu uzayın boyutu @thm:fred-riesz gereğince sonludur. Görüntü için $\operatorname{ran} A \supseteq \operatorname{ran} (A B_2) = \operatorname{ran} (I - K_2)$'dir ve bu görüntünün koboyutu @prop:fred-solvability gereğince sonludur.
:::

Bu denklik **Atkinson teoremi**dir (Atkinson's theorem). 3\. maddede $B_1$ ve $B_2$ operatörleri farklı olabilir, ama kompakt bir operatör farkıyla eşittirler (@exr:gkrn-two-inverses). Demek ki $B_1$ iki koşulu da sağlar, $B_2$ de öyle. @sec:siec-regularizer kısmında bu özelliği olan bir $B$ operatörünün adı [[regularizer|düzenlileştirici]]ydi. Orada teoremin yalnızca bir yarısı, düzenlileştiriciden Fredholm özelliğine giden yarısı gerekiyordu. Şimdi karşıtı da elimizde ve karşıtı gerekli koşullar verir. $A$ bir Fredholm operatörüyse $BA = I + \text{kompakt}$ olan bir $B$ *vardır* ve bu denklemi seçtiğimiz fonksiyonlarla test edebiliriz.

::: corollary cor:gkrn-adjoint (Eşlenik operatör) {lean="none: rests on thm:gkrn-atkinson"}
$H$ bir Hilbert uzayı ve $A \in B(H)$ olsun. $A$, ancak ve ancak $A^*$ bir Fredholm operatörüyse bir Fredholm operatörüdür. Bu durumda $\operatorname{codim} \operatorname{ran} A = \dim \ker A^*$ ve $\operatorname{ind} A^* = -\operatorname{ind} A$'dır.
:::

::: proof
$I - BA$ ve $I - AB$ kompaktsa eşlenikleri $I - A^* B^*$ ve $I - B^* A^*$ da kompakttır (@thm:fred-schauder). Demek ki $A^*$ bir Fredholm operatörüdür ve karşıtı $A^{**} = A$'dan çıkar. $A$'nın görüntüsü kapalıdır ve ortogonal tümleyeni $\ker A^*$'dır. Demek ki koboyut $\dim \ker A^*$'dır. $A$ ile $A^*$ yer değiştirince aynısı geçerlidir. Bu, işareti verir.
:::

## Calkin cebiri

$H$ sonsuz boyutlu bir Hilbert uzayı ve $\mathcal{K}$, $H$ üzerindeki kompakt operatörlerin kümesi olsun. Bu küme, $B(H)$'nin kapalı iki yanlı bir idealidir (@prop:fred-ideal). Demek ki tam sayılarla modulo $n$ hesap yaptığımız gibi, operatörlerle hesap yapıp kompakt farkları göz ardı edebiliriz.

::: definition def:gkrn-calkin (Calkin cebiri) {lean="none: Mathlib has the quotient of a normed ring by a closed ideal, but no name for this algebra"}
$B(H) / \mathcal{K}$ bölüm cebirine $H$'nin **Calkin cebiri** (Calkin algebra) denir. $A$'nın sınıfı için $[A] = A + \mathcal{K}$ yazarız. İşlemler $[A] + [B] = [A + B]$, $[A][B] = [AB]$ ve $[A]^* = [A^*]$'dır, norm ise bölüm normudur (@def:bsp-quotient-norm):
$$ \lVert [A] \rVert = \inf_{K \in \mathcal{K}} \lVert A + K \rVert . $$ {#eq:gkrn-calkin-norm}
:::

Çarpım operatörlerin seçimine bağlı değildir, çünkü $(A + K)(B + L) - AB = AL + KB + KL$ kompakttır. Aynı formül, bütün kompakt $K$ ve $L$'ler için $\lVert [A][B] \rVert \le \lVert A + K \rVert \, \lVert B + L \rVert$ verir. Demek ki $\lVert [A][B] \rVert \le \lVert [A] \rVert \, \lVert [B] \rVert$'dir. Bölüm uzayı @thm:bsp-quotient-banach gereğince tamdır. Birimi $[I]$ olan bir [[banach-algebra|Banach cebiri]]dir. Bu birim 0 değildir, çünkü sonsuz boyutta $I$ kompakt değildir.

::: corollary cor:gkrn-calkin (Fredholm operatörleri ve tersinir sınıflar) {lean="none: rests on thm:gkrn-atkinson"}
$A \in B(H)$ olsun.

1. $A$, ancak ve ancak $[A]$ Calkin cebirinde tersinirse bir Fredholm operatörüdür.
2. Bir Fredholm operatörünün indeksi yalnızca sınıfına bağlıdır. $[A]$ ve $[B]$ tersinirse $\operatorname{ind}(AB) = \operatorname{ind} A + \operatorname{ind} B$'dir.
3. $s \mapsto A_s$, $[0, 1]$'den $B(H)$'ye sürekliyse ve her $A_s$ bir Fredholm operatörüyse $\operatorname{ind} A_s$, $s$'ye bağlı değildir.
:::

::: proof
@thm:gkrn-atkinson teoreminin 3. koşulu, $[A]$'nın bir $[B_1]$ sol tersi ve bir $[B_2]$ sağ tersi olduğunu söyler. Bir cebirde bunlar o zaman eşittir ve $[A]$ tersinirdir. Bu, 1. maddedir. 2\. madde, @prop:fred-index-product ile birlikte @thm:fred-index-stable teoremidir. 3\. madde için, $\operatorname{ind} A_s$ @prop:fred-open gereğince yerel olarak sabittir ve $[0, 1]$ bağlantılıdır.
:::

3\. madde bu bölümün aracıdır. Bir indeksi bulmak için operatörü, Fredholm operatörlerinden oluşan bir yolla basit bir operatöre bağlarız. @fig:gkrn-quotient bunun neden işe yarayabildiğini gösterir: her şerit üzerinde indeks sabittir ve şeritler kesişmez.

::: figure fig:gkrn-quotient {fig=n24-gkrn-quotient width=0.85}
Üstte: sınırlı operatörler; bu resimde aynı düşey doğru üzerindeki iki operatörün farkı kompakt bir operatördür. Renkli şeritler, indeksi $-1$, 0 ve 1 olan Fredholm operatörleridir. Öteki indekslerin şeritleri çizilmemiştir ve beyaz kısımda Fredholm operatörü olmayan operatörler bulunur. Altta: her düşey doğrunun bir nokta olduğu Calkin cebiri. Tersinir operatörler indeksi 0 olan şeridin içindedir ve onu doldurmazlar.
:::

::: example ex:gkrn-quotient (Kaydırmanın sınıfı)
Sağa kaydırma $T(z)$ için $T(z^{-1}) T(z) = I$'dır ve $E_0 = I - T(z) T(z^{-1})$, sabit fonksiyonlar üzerine izdüşümdür. Rankı 1'dir. Demek ki $[T(z)]$, Calkin cebirinde $[T(z^{-1})]$ tersiyle tersinirdir. Operatörün indeksi $-1$'dir (@prop:fred-shift-index). Kompakt bir $K$ için $T(z) + K$'nin tersinir olduğunu varsayın. O zaman indeksi 0'dır ve bu, önceki sonucun 2. maddesiyle çelişir. Demek ki sınıfı tersinir olduğu hâlde, kompakt hiçbir değişiklik kaydırmayı tersinir yapmaz.

$D z^k = \frac{1}{k+1} z^k$ olan operatör birebirdir ve görüntüsü yoğundur. Ama kompakttır ve $[D] = 0$'dır. Demek ki $D$ bir Fredholm operatörü değildir. Görüntüsü kapalı değildir.
:::

::: pitfall pit:gkrn-index-zero (İndeksin 0 olması tersinirlik demek değildir)
$I - E_0$ operatörünün indeksi 0'dır, ama 1 onun bir sıfır uzayı vektörüdür. Genel olarak indeksi 0 olan bir operatör, tersinir bir operatör ile sonlu ranklı bir operatörün toplamıdır. Bunu görmek için $\ker A$'yı $\operatorname{ran} A$'nın bir tümleyeni üzerine birebir örten olarak gönderen ve $\ker A$'nın bir tümleyeni üzerinde 0 olan bir operatör ekleyin. İndeks yalnızca iki boyutun *farkını* verir. Boyutların kendilerini elde etmek için daha çok bilgi gerekir. Toeplitz operatörleri için bunu @sec:gkrn-spectrum kısmındaki Coburn lemması verir.
:::

## Esas spektrum

Bir operatörün spektrumu, $A - \lambda$'nın tersinir olmadığı bütün $\lambda$'ların kümesidir (@def:sptr-spectrum). Aynı biçimde, $[A] - \lambda$ sınıfının hangi $\lambda$ için tersinir olmadığını sorabiliriz. Bu bölümde $A \in B(H)$'nin *esas spektrumu* şu kümedir:
$$ \sigma_{\mathrm{ess}}(A) = \{ \lambda \in \mathbb{C} : [A - \lambda] \text{ tersinir değildir} \} = \{ \lambda \in \mathbb{C} : A - \lambda \text{ bir Fredholm operatörü değildir} \} . $$ {#eq:gkrn-essential}
Bu küme $\sigma(A)$'nın içindedir. @prop:fred-open gereğince kapalıdır ve $A$'ya kompakt bir operatör eklersek değişmez. N12 cildi onu öz-eşlenik operatörler için inceler.

::: remark rem:gkrn-essential (Birkaç anlam)
Literatürde bu ad birkaç küme için kullanılır. Bazı yazarlar, $A - \lambda$'nın indeksi 0'dan farklı bir Fredholm operatörü olduğu $\lambda$'ları da kümeye alır. Öz-eşlenik operatörler için fark ortadan kalkar. $A$ öz-eşlenik ve $A - \lambda$ bir Fredholm operatörüyse indeksi 0'dır. Gerçek $\lambda$ için bu @cor:gkrn-adjoint sonucundan çıkar, öteki $\lambda$'lar için operatör tersinirdir. Kaydırma için iki küme farklıdır. Her $|\lambda| < 1$ için $T(z) - \lambda$ bir Fredholm operatörüdür, ama indeksi $-1$'dir (@exr:gkrn-shift-spectrum).
:::

::: check chk:gkrn-atkinson
1. $P$, $H$'nin kapalı bir $M$ alt uzayı üzerine ortogonal izdüşümü olsun. $P$ ne zaman bir Fredholm operatörüdür ve indeksi nedir? O zaman $[P]$ sınıfı nedir?
2. $A^2$ bir Fredholm operatörü olsun. $A$ bir Fredholm operatörü müdür?
3. $A \in B(H)$ olsun ve kompakt bir $K$ operatörü için $\lVert I - A - K \rVert < 1$ olsun. $A$'nın, indeksi 0 olan bir Fredholm operatörü olduğunu gösterin.
:::
