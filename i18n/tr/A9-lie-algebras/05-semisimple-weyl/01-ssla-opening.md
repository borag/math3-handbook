---
title: "Köşegen ve nilpotent parçalar"
source: content/A9-lie-algebras/05-semisimple-weyl/01-ssla-opening.md
source_hash: "68519b1c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Küçük modüller hakkındaki iki gözlem, bu bölümün iki teoremine götürür.

## $\mathfrak{sl}_2$'deki iki tür eleman

@eq:ssla-vm gereğince $h$'nin $V(m)$ üzerindeki özdeğerleri $m, m - 2, \dots, -m$'dir ve $e$ her $v_i$'yi $v_{i-1}$'in bir katına götürür. Demek ki her $V(m)$ üzerinde $h$ köşegendir ve $e^{m+1} = 0$'dır. Öteki elemanlar da aynı biçimde davranır.

::: example ex:ssla-sl2-types ($\mathfrak{sl}_2$'nin her elemanı bir türdendir)
$x \in \mathfrak{sl}_2(\mathbb{C})$ olsun. Karakteristik polinomu $t^2 + \det x$'tir, dolayısıyla $x^2 = -(\det x) I$'dır.

1. $\det x \neq 0$ ise $x$'in birbirinden farklı iki özdeğeri, $\pm\lambda$, vardır. Demek ki tersinir bir $g$ matrisi için $x = g(\lambda h)g^{-1}$'dir ve $x$ köşegenleştirilebilirdir. Örneğin $e + f$'nin özdeğerleri $\pm 1$'dir.
2. $\det x = 0$ ise $x^2 = 0$'dır ve $x$ nilpotenttir.

Demek ki $\mathfrak{sl}_2$'nin bir elemanı köşegenleştirilebilirdir ya da nilpotenttir ve yalnızca $0$ ikisi birdendir. Şimdi $V(2)$ üzerinde $x = e + h$ alın. @eq:ssla-vm gereğince matrisi şudur:
$$ \begin{bmatrix} 2 & 2 & 0 \\ 0 & 0 & 1 \\ 0 & 0 & -2 \end{bmatrix} . $$
Birbirinden farklı üç özdeğeri, $2, 0, -2$, vardır, dolayısıyla o da köşegenleştirilebilirdir. Tür $V(1)$'den $V(2)$'ye değişmedi.
:::

$\mathfrak{sl}_3$'te bir eleman iki türden hiçbirinden olmayabilir. O zaman iki parçası vardır.

::: example ex:ssla-sl3-parts ($\mathfrak{sl}_3$'teki bir matrisin iki parçası)
Şu matrisi alın:
$$ x = \begin{bmatrix} 1 & 1 & 1 \\ 0 & 1 & 0 \\ 0 & 0 & -2 \end{bmatrix} \in \mathfrak{sl}_3(\mathbb{C}) . $$
Karakteristik polinomu $(t - 1)^2(t + 2)$'dir. [[jordan-chevalley-decomposition|Jordan-Chevalley ayrışımı]] (A2, @thm:minp-jordan-chevalley), $s$ köşegenleştirilebilir, $n$ nilpotent ve $sn = ns$ olmak üzere $x = s + n$ yazar. $s$ parçası $x$'in bir polinomudur. $p(t) - 1$'i $(t - 1)^2$'ye bölünen ve $p(-2) = -2$ olan bir $p$ polinomu gerekir. $1 - \tfrac13 \cdot 9 = -2$ olduğundan $p(t) = 1 - \tfrac13(t - 1)^2$ seçimi işe yarar. Demek ki
$$ s = I - \tfrac13(x - I)^2 = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 0 \\ 0 & 0 & -2 \end{bmatrix}, \qquad n = x - s = \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix} . $$
İddiaları kontrol edelim. $(s - I)(s + 2I)$ çarpımı $0$'dır, dolayısıyla $s$ köşegenleştirilebilirdir ve özdeğerleri $1, 1, -2$'dir. Ayrıca $n^2 = 0$ ve $sn = E_{12} = ns$'dir. $s$ matrisi $x$'in köşegeni değildir; A2 bu hataya karşı uyarır (@pit:minp-diagonal-part).
:::

İki parçanın da izi $0$'dır, dolayısıyla ikisi de $\mathfrak{sl}_3$'ün içindedir (@fig:ssla-jordan). Bu, her $x \in \mathfrak{sl}_n(\mathbb{C})$ için geçerlidir: $n$ nilpotenttir, dolayısıyla $\operatorname{tr} n = 0$'dır ve o zaman $\operatorname{tr} s = \operatorname{tr} x = 0$'dır.

::: figure fig:ssla-jordan {fig=a9-ssla-jordan width=0.9}
@ex:ssla-sl3-parts örneğindeki $x$ matrisi, köşegenleştirilebilir $s$ parçası ile nilpotent $n$ parçasının toplamı olarak. Sıfırdan farklı elemanlar gölgelidir. Üç matrisin de izi $0$'dır, dolayısıyla toplam $\mathfrak{sl}_3$'ün içinde kalır.
:::

## Parçalar modüle bağlı olabilir

Yarı basit olmayan bir Lie cebiri için bir elemanın türü, elemanın değil modülün bir özelliğidir.

::: example ex:ssla-line-types (Bir doğru ve üç modül)
$L = \mathbb{C}x$, $1$ boyutlu Lie cebiri olsun. Bir $V$ uzayı üzerindeki her operatör $V$'yi bir $L$-modülü yapar: $x$ bu operatörle etki etsin. $V = \mathbb{C}^2$ üzerinde sırayla şunları alın:
$$ \begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}, \qquad \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}, \qquad \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix} . $$
Aynı $x$ önce köşegenleştirilebilir bir operatörle, sonra nilpotent bir operatörle etki eder. Üçüncü modülde operatörün parçaları $I$ ve $E_{12}$'dir. Hiçbiri operatörün bir katı değildir, dolayısıyla $L$'nin görüntüsü onları içermez.
:::

Bu, bölümün birinci sorusunu verir. $L$ yarı basit ve $x \in L$ olsun. $x$'in $L$'nin içinde, hiçbir modül kullanılmadan tanımlanan ve her modül üzerinde $x$'in iki parçasına dönüşen iki parçası var mıdır?

## Her modül ayrılır mı?

İkinci soru alt modüller hakkındadır.

::: example ex:ssla-v1-v1 (Ayrılan bir tensör çarpımı)
$\mathbb{C}$ üzerinde $V = V(1) \otimes V(1)$ olsun, etki $x(v \otimes w) = xv \otimes w + v \otimes xw$ olsun. Şunu koyun:
$$ w = v_0 \otimes v_1 - v_1 \otimes v_0 . $$
$ev_0 = 0$ ve $ev_1 = v_0$'dan $ew = v_0 \otimes v_0 - v_0 \otimes v_0 = 0$ ve $fw = v_1 \otimes v_1 - v_1 \otimes v_1 = 0$ elde ederiz. Demek ki $hw = [e, f]w = 0$ da geçerlidir ve $\mathbb{C}w$ doğrusu $V(0)$'a izomorf bir alt modüldür.

$v_0 \otimes v_0$, $v_0 \otimes v_1 + v_1 \otimes v_0$ ve $v_1 \otimes v_1$'in gerdiği $U$ uzayı da bir alt modüldür. $f$ operatörü birinci vektörü ikinciye, ikinciyi $2 v_1 \otimes v_1$'e gönderir. Üç vektör için $v_0, v_1, v_2$ adlarıyla bu, $m = 2$ için @eq:ssla-vm kuralıdır. Demek ki $U \cong V(2)$'dir ve
$$ V(1) \otimes V(1) \cong V(0) \oplus V(2) . $$
:::

Burada $\mathbb{C}w$ doğrusunun bir tümleyeni vardır. @ex:ssla-line-types örneğinin ikinci modülünde $\mathbb{C}e_1$ doğrusu, tümleyeni olmayan bir alt modüldür, çünkü $E_{12}$'nin yalnız bir özdoğrusu vardır, o da bu doğrudur. İkinci soru şudur: yarı basit bir cebirin bir modülünün her alt modülünün bir tümleyeni var mıdır?

İki sorunun da cevabı, $\mathbb{C}$ üzerinde ve sonlu boyutta, evettir. Birincisini $L$'nin kendisi için Kısım 5.2'de, modülleri için Kısım 5.6'da cevaplarız. Kısım 5.5 ikincisini cevaplar.

::: check chk:ssla-opening
1. $\begin{bmatrix} 2 & 0 & 0 \\ 0 & -1 & 5 \\ 0 & 0 & -1 \end{bmatrix}$ matrisinin köşegenleştirilebilir parçasını ve nilpotent parçasını bulun.
2. $e - f$, $\mathbb{C}$ üzerinde köşegenleştirilebilir midir? Nilpotent midir?
3. İki parçası da $\mathfrak{b}_2$'nin içinde olan ve ikisi de sıfırdan farklı olan bir $x \in \mathfrak{b}_2$ matrisi bulun.
:::
