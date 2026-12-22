---
title: "Alıştırmalar"
source: content/D5-coding-theory/09-reed-muller/exercises.md
source_hash: "042f554d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:rmc-dim-24 {level=1}
$\operatorname{RM}(2, 4)$'ün ve dual kodunun parametrelerini bulun. Bunların her biri kaç hatayı düzeltir?
:::

::: exercise exr:rmc-extended-743 {level=1}
$\operatorname{RM}(1, 3)$'ün bir üreteç matrisini yazın. Bu $[8, 4, 4]$ kodunun @ex:lcod-extended örneğindeki genişletilmiş koda denk olduğunu gösterin.
:::

::: exercise exr:rmc-transform-and {level=1}
$F(x) = (-1)^{x_1 x_2}$'nin $\mathbb{F}_2^2$ üzerindeki dönüşümünü @alg:rmc-fht ile hesaplayın. $\operatorname{RM}(1, 2)$'nin, $x_1 x_2$ kelimesine en yakın bütün kelimelerini bulun.
:::

::: exercise exr:rmc-hadamard-12 {level=1}
Mertebesi 12 olan ve ilk sütununun bütün elemanları 1 olan bir Hadamard matrisi alın. Satırları ve bunların ters işaretlileri, uzunluğu 12 olan 24 ikili kelime verir. Hangi uzaklıklar ortaya çıkar? Matrisin 12 satırını kullanın ve ilk harfi silin. İki kodun da, uzunlukları ve uzaklıkları için olabilecek en çok sayıda kelimesi olduğunu gösterin.
:::

::: exercise exr:rmc-dim-q {level=2}
$\mathbb{F}_q$ üzerinde $m$ değişkenli ve her değişkende derecesi en çok $q - 1$ olan iki farklı polinomun, $\mathbb{F}_q^m$ üzerinde farklı fonksiyonlar olduğunu ispatlayın. Buradan mertebesi $r$ olan genelleştirilmiş Reed-Muller kodunun boyutunu çıkarın ve onu $q = 3$, $m = 2$ ve $r = 2, 3$ için hesaplayın.
:::

::: exercise exr:rmc-uuv-dual {level=2}
$C_1$ ve $C_2$, $\mathbb{F}_q$ üzerinde uzunluğu $n$ olan doğrusal kodlar olsun. @eq:rmc-uuv kodunun dualinin $\{(a - b, b) : a \in C_1^{\perp}, \ b \in C_2^{\perp}\}$ olduğunu ispatlayın. Bunu ve @prop:rmc-recursion önermesini, @thm:rmc-dual teoreminin $m$ üzerinde tümevarımla ikinci bir ispatı için kullanın.
:::

::: exercise exr:rmc-flats {level=2}
$V$, $\mathbb{F}_2^m$'nin boyutu $m - r$ olan bir alt uzayı ve $b \in \mathbb{F}_2^m$ olsun. 1 harfi tam olarak $b + V$ üzerinde bulunan kelimenin, $\operatorname{RM}(r, m)$'nin en küçük ağırlıklı bir kelimesi olduğunu ispatlayın. Bu kelimeleri $\operatorname{RM}(2, 4)$ ve $\operatorname{RM}(2, 5)$ için sayın. $m \ge 2$ olmak üzere, $r = 1$ ve $r = m - 1$ için en küçük ağırlıklı başka kelime olmadığını gösterin.
:::

::: exercise exr:rmc-grid {level=2}
$A_1, \dots, A_m$ bir cismin sonlu ve boş olmayan alt kümeleri, $f \ne 0$ da her $i$ için $x_i$'deki derecesi en çok $d_i < |A_i|$ olan bir polinom olsun. $f$'nin, $A_1 \times \dots \times A_m$'nin $\prod_i (|A_i| - d_i)$ ya da daha çok noktasında sıfırdan farklı olduğunu ispatlayın. Bunu $\mathbb{F}_5$ üzerindeki $x_1^2 x_2^2$ için @prop:rmc-zeros-q ile karşılaştırın.
:::

::: exercise exr:rmc-bent {level=2}
Uzunluğu $2^m$ olan her ikili kelimenin $\operatorname{RM}(1, m)$'ye uzaklığının en çok $2^{m-1} - 2^{m/2 - 1}$ olduğunu ispatlayın. $m = 4$ için $x_1 x_2 + x_3 x_4$'ün eşitliği sağladığını gösterin.
:::

::: exercise exr:rmc-lean {level=2 lean=true}
Mathlib ile Lean 4'te $F$ sonlu bir cisim ve $f \ne 0$, `Fin m` değişkenlerinin bir polinomu olsun. $f$'nin sıfırlarının sayısı ile $|F|$'nin çarpımının, `f.totalDegree` ile $|F|^m$'nin çarpımından büyük olmadığını ispatlayın. `MvPolynomial.schwartz_zippel_totalDegree` kullanın. Bu biçim neden $m = 0$ için de iyidir?
:::

::: exercise exr:rmc-cyclic {level=3}
1. $M$, $\mathbb{F}_2$ üzerinde tersinir bir $m \times m$ matris ve $b \in \mathbb{F}_2^m$ olsun. $c \in \operatorname{RM}(r, m)$ ise $x \mapsto c(Mx + b)$ kelimesinin $\operatorname{RM}(r, m)$'de olduğunu ispatlayın.
2. $m \ge 2$ olsun ve $\alpha$, $\mathbb{F}_{2^m}^\times$'i üretsin. $\mathbb{F}_{2^m}$'yi bir tabanla $\mathbb{F}_2^m$ ile özdeşleştirin. $c \in \operatorname{RM}(r, m)$ olmak üzere $(c(1), c(\alpha), \dots, c(\alpha^{2^m - 2}))$ kelimelerinin bir devirli kod oluşturduğunu ispatlayın.
3. $r = m - 2$ için bu kodun sıfırlarını bulun.
:::

::: exercise exr:rmc-vote-erasures {level=3}
$0 \le r < m$ olsun. $\operatorname{RM}(r, m)$'nin bir kelimesi $e$ yanlış harfle ve $s$ silinmiş harfle ulaşır; burada $2e + s < 2^{m-r}$'dir. Silinmiş bir harfe ihtiyaç duyan bir oy kullanılmaz. Kullanılan oyların çoğunluğunun bütün katsayıları verdiğini ispatlayın.
:::

::: exercise exr:rmc-beyond {level=3}
$0 \le r < m$ olsun. Hiçbir çözücünün $\operatorname{RM}(r, m)$'de $2^{m-r-1}$ hatadan oluşan örüntülerin hepsini düzeltmediğini ispatlayın. Sonra bir $y$ kelimesi ve ona uzaklığı $2^{m-r-1}$ olan iki kod kelimesi bulun ve $r = 0$ olduğunda @alg:rmc-majority algoritmasının onun için ne döndürdüğünü söyleyin.
:::

::: exercise exr:rmc-local-r {level=3}
$r \ge 1$ ile $c \in \operatorname{RM}(r, m)$ olsun ve $y$, $c$'den en çok $\delta 2^m$ konumda farklı olsun. $y$'nin $2^r$ harfini okuyan ve $|S| = r$ olan verilmiş bir $S$ için $a_S$ katsayısını en az $1 - 2^r \delta$ olasılıkla döndüren rastgele bir yöntem verin. Bu, hangi $\delta$'lar için yazı tura atmaktan iyidir? @thm:rmc-majority teoremindeki hata sayısıyla karşılaştırın.
:::

::: exercise exr:rmc-compute {level=2 compute=true}
@alg:rmc-fht ile $\operatorname{RM}(1, 5)$ için bir çözücü yazın. Tohum 1 ile 10 000 rastgele kod kelimesi alın ve her birinde rastgele 7 konumu değiştirin. Çözücünün her kod kelimesini döndürdüğünü kontrol edin. Bu neden teoremin değil de programın bir testidir? Sonra 8, 9 ve 10 konumu değiştirin ve yanlış sonuçları ve eşitlik durumlarını sayın.
:::

::: exercise exr:rmc-paper {level=4 source=reed1954}
Reed çözücüsünü 1954'te, Muller'ın bulduğu kod sınıfı için verdi.

1. $r < m$ olsun, $y$ herhangi bir kelime ve $g$, @alg:rmc-majority algoritmasının döndürdüğü kelime olsun. Şunu ispatlayın: $d(y, g) \le 2^{m-r-1} - 1$ ise en yakın kod kelimesi yalnızca $g$'dir. Değilse $2^{m-r-1} - 1$'den çok hata olmuştur.
2. $\operatorname{RM}(2, 5)$'te derecesi 2 ve 1 olan katsayıların bütün oyları için toplamaları sayın.
3. Makalede konumların nasıl betimlendiğini, bir katsayı için hangi toplamların kullanıldığını ve çözücünün bir oy eşitliğinde ne yaptığını bulun.
:::
