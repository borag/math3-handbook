---
title: "Örnekler"
source: content/A8-representations-of-finite-groups/01-representations-modules/02-rgal-examples.md
source_hash: "51dcc0a9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, kitabın tekrar tekrar kullandığı temsilleri bir araya getirir. Kitabın her grubu bunlardan bir ya da ikisiyle ortaya çıkar.

## Aşikâr temsil ve işaret temsili

Her grubun, $V = k$ üzerinde bütün $g$ için $\rho(g) = 1$ ile verilen **aşikâr temsil**i (trivial representation) vardır. $S_n$ simetrik grubunun ayrıca, $V = k$ üzerinde $\rho(\sigma) = \operatorname{sgn}(\sigma)$ ile verilen **işaret temsili** (sign representation) vardır; bu, A3, @prop:alt-sign-hom gereğince bir homomorfizmadır. İkisinin de derecesi $1$'dir ve derecesi $1$ olan bir temsil, bir $G \to k^{\times} = \mathrm{GL}_1(k)$ homomorfizmasıdır.

## Permütasyon temsilleri

::: definition def:rgal-permutation (Permütasyon temsili)
$G$ sonlu bir $X$ kümesi üzerinde etki etsin. $e_x$, $x \in X$ tabanlı $k^X$ uzayına, $\rho(g)e_x = e_{gx}$ ile birlikte, bu etkinin **permütasyon temsili** (permutation representation) denir.
:::

::: lean def:rgal-permutation
:::

Bu bir temsildir, çünkü $\rho(g)\rho(h)e_x = e_{g(hx)} = e_{(gh)x} = \rho(gh)e_x$. Her $\rho(g)$ tabanı permüte eder, bu yüzden matrisi bir permütasyon matrisidir. $x$'teki köşegen elemanı $gx = x$ ise $1$, değilse $0$'dır; dolayısıyla $\operatorname{tr}\rho(g)$, $X$'in $g$'nin sabit bıraktığı noktalarının sayısıdır. Derece $|X|$'tir. Etki geçişli ise, sabitleyeni $G_x$ olan bir $x$ noktası için A3, @thm:act-orbit-stabilizer gereğince $|X| = [G : G_x]$ olur. Üçgenin köşeleri @sec:rgal-opening kısmındaki $P(g)$ matrislerini verir.

::: definition def:rgal-regular (Düzenli temsil)
Sonlu bir $G$ grubunun kendi üzerinde soldan çarpma ile etkisinin permütasyon temsiline $G$'nin **düzenli temsil**i (regular representation) denir. Uzayı, tabanı $G$ olan $k[G]$'dir ve $\rho_{\mathrm{reg}}(g)$, soldan $g$ ile çarpmadır.
:::

::: lean def:rgal-regular
:::

Derece $|G|$'dir. $gx = x$ ancak $g = 1$ iken olabileceğinden $\rho_{\mathrm{reg}}(g)$'nin izi $g = 1$'de $|G|$, öteki her elemanda $0$'dır. $k[G]$, bir vektör uzayı olarak, A6, @def:lmod-group-algebra tanımındaki grup cebiridir. @fig:rgal-regular, $S_3$ için altı matrisi gösterir.

::: figure fig:rgal-regular {fig=a8-rgal-regular width=0.95}
$S_3$'ün düzenli temsili. Altı $6 \times 6$ ızgaranın her biri bir $\rho_{\mathrm{reg}}(g)$ permütasyon matrisidir ve $gx$ satırı ile $x$ sütununda renkli bir karesi vardır. Büyük ızgara altısını bir araya getirir: $y$ satırı ile $x$ sütunundaki kare, $g = yx^{-1}$ elemanının rengindedir; bu, $S_3$'ün çarpım tablosunun yeni bir biçimde okunmasıdır.
:::

::: algorithm alg:rgal-regular (Düzenli temsilin matrisleri)
Girdi: çarpım tablosuyla birlikte sonlu bir $G$ grubu. Çıktı: $x \in G$ için $\rho_{\mathrm{reg}}(x)$ matrisleri.

1. Her $x$ için $|G|$ boyutlu sıfır matrisiyle başlayın.
2. Her $y$ için $xy$ satırı ile $y$ sütununa $1$ koyun.
:::

```go file=examples/A8/fingroup/fingroup.go region=regular
for i := range G.Elems {
    R := make(Mat, m)
    for r := range R {
        R[r] = make([]int, m)
    }
    for j := range G.Elems {
        R[G.Table[i][j]][j] = 1
    }
    out[i] = R
}
```

Testler, $S_3$ için izlerin $6, 0, 0, 0, 0, 0$ olduğunu ve matrislerin @alg:rgal-check-rep kontrolünden geçtiğini doğrular.

## Devirli gruplar

$C_n = \langle g \rangle$ ve $\zeta = e^{2\pi i/n}$ olsun. Her $m = 0, 1, \dots, n - 1$ için $g^j \mapsto \zeta^{mj}$ dönüşümü, $\mathbb{C}$ üzerinde derecesi $1$ olan bir temsildir. İyi tanımlıdır, çünkü $g^j = g^{j'}$ eşitliği $n$'nin $j - j'$'yü böldüğü anlamına gelir ve o zaman $\zeta^{mj} = \zeta^{mj'}$ olur. $\mathbb{R}$ üzerinde aynı kural, $\zeta^{m}$ yerine düzlemin $2\pi m/n$ açılı dönmesi konarak, derecesi $2$ olan bir temsil verir. @fig:rgal-cyclic, $C_6$ için altı durumu gösterir.

::: figure fig:rgal-cyclic {fig=a8-rgal-cyclic width=0.95}
$C_6$'nın $\mathbb{C}$ üzerinde derecesi $1$ olan altı temsili. $m = 0, \dots, 5$ için çember, $j = 0, \dots, 5$ olmak üzere $\zeta^{mj}$ noktalarını $j$ sırasıyla birleştirilmiş olarak gösterir. $m = 1$ ve $m = 5$ için altı nokta birbirinden farklıdır ve üreteç çemberi bir adım ileri ya da geri döndürür. $m = 0$ için altı noktanın hepsi $1$'dedir.
:::

## Kare ve $D_4$

Bir karenin $(1, 0)$, $(0, 1)$, $(-1, 0)$ ve $(0, -1)$'deki köşelerini $0, 1, 2, 3$ diye etiketleyin. Karenin sekiz simetrisinin $D_4$ grubu (A3, @def:grp-dihedral), $90^\circ$'lik $r$ dönmesi ve yatay eksene göre $s$ yansıması tarafından üretilir. Her simetri düzlemin bir doğrusal dönüşümüdür, bu yüzden
$$ r = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}, \qquad s = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix} $$
matrisleri $D_4$'ün derecesi $2$ olan bir temsilini üretir. $r^4 = s^2 = I$ ve $srs^{-1} = r^{-1}$ eşitliklerini sağlarlar. İz $1$'de $2$, $r^2$'de $-2$, öteki altı elemanda $0$'dır. @fig:rgal-d4-square sekiz matrisi gösterir.

::: figure fig:rgal-d4-square {fig=a8-rgal-d4-square width=0.95}
$D_4$ grubunun kare üzerindeki etkisi. Sol panel kareyi $0, 1, 2, 3$ köşeleriyle ve dört yansıma ekseniyle gösterir. Sağ panel sekiz matrisi listeler: üstte $1, r, r^2, r^3$ dönmeleri, altta $s, rs, r^2s, r^3s$ yansımaları.
:::

Köşeler üzerinde $r$, $(0\ 1\ 2\ 3)$ permütasyonu, $s$ ise $(1\ 3)$ permütasyonudur. Testler bu iki permütasyonu yukarıdaki iki matrisle birlikte @alg:rgal-check-rep algoritmasına verir ve kontrol geçer. $s$ için yanlış $\begin{pmatrix} 1 & 1 \\ 0 & -1 \end{pmatrix}$ matrisi verilirse kontrol geçmez, oysa bu matrisin karesi de $I$'dır: bu matris $srs^{-1} = r^{-1}$ eşitliğini sağlamaz.

## Kuaterniyon grubu

A3, @def:cos-quaternion tanımındaki $Q_8 = \{\pm 1, \pm i, \pm j, \pm k\}$ kuaterniyon grubunda $i^2 = j^2 = k^2 = -1$ ve $ij = k = -ji$ olur. Bu grubun $\mathbb{C}$ üzerinde derecesi $2$ olan bir temsili vardır:
$$ i \mapsto \begin{pmatrix} i & 0 \\ 0 & -i \end{pmatrix}, \qquad j \mapsto \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}, \qquad k \mapsto \begin{pmatrix} 0 & i \\ i & 0 \end{pmatrix}, $$
burada $\pm 1 \mapsto \pm I$ olur ve $-x$, $x$'in matrisinin negatifine gider. @exr:rgal-q8-check bunun bir homomorfizma olduğunu kontrol eder. $k$'nin matrisi, olması gerektiği gibi, $i$ ve $j$'nin matrislerinin çarpımıdır.

## $S_n$'nin standart temsili

$S_n$ grubu $\{1, \dots, n\}$ üzerinde etki eder, bu yüzden $k^n$ üzerinde koordinatları permüte ederek etki eder. Bu permütasyon temsili $V_0 = \{x : x_1 + \dots + x_n = 0\}$ alt uzayını korur, çünkü bir permütasyon koordinatların toplamını değiştirmez. Bu etkiyle birlikte $V_0$'a $S_n$'nin **standart temsil**i (standard representation) denir ve derecesi $n - 1$'dir.

$n = 3$ için ve $\mathbb{R}$ üzerinde $V_0$ uzayı $x + y + z = 0$ düzlemidir. $v_i = e_i - \tfrac{1}{3}(1, 1, 1)$ vektörleri bu düzlemdedir, toplamları $0$'dır ve eşkenar bir üçgen oluştururlar; $S_3$ bu üçgeni $e_1, e_2, e_3$'ü permüte ettiği gibi permüte eder (@fig:rgal-sum-zero). $v_1, v_2$ tabanında matrisler, @sec:rgal-opening kısmındaki tam sayılı matrislerdir. Demek ki $S_3$'ün standart temsili üçgenin düzlemidir.

::: figure fig:rgal-sum-zero {fig=a8-rgal-sum-zero width=0.95}
$\mathbb{R}^3$ içinde $x + y + z = 0$ düzlemi. $e_1, e_2, e_3$ noktaları $x + y + z = 1$ düzleminde bir üçgen oluşturur ve $(1, 1, 1)$ vektörü iki düzleme de diktir. Üçgeni $(1, 1, 1)$ boyunca $-\tfrac{1}{3}(1, 1, 1)$ kadar kaydırmak, merkezi $0$ olan $v_1, v_2, v_3$ üçgenini verir. Eksenlerin bir permütasyonu bunun üzerinde üçgenin bir simetrisi olarak etki eder.
:::

## Dörtyüzlü ve küp

$A_4$ grubu düzgün bir dörtyüzlünün dönmelerinin grubu, $S_4$ ise bir küpün dönmelerinin grubudur (@sec:a8-groups). İkisi de $\mathbb{R}$ üzerinde derecesi $3$ olan temsiller verir. Köşeleri $(1, 1, 1)$, $(1, -1, -1)$, $(-1, 1, -1)$ ve $(-1, -1, 1)$ olan dörtyüzlüyü alın. Bunun $12$ dönmesi, koordinatları permüte eden ve çift sayıda işaret değiştiren, determinantı $1$ olan matrislerdir.

$[-1, 1]^3$ küpünün $24$ dönmesi vardır. Bunlar küpün dört köşegenini, yani $d_1 = (1, 1, 1)$, $d_2 = (-1, 1, 1)$, $d_3 = (1, -1, 1)$ ve $d_4 = (1, 1, -1)$ olmak üzere $\pm d_1, \dots, \pm d_4$'ten geçen doğruları permüte eder. Her köşegeni kendisine götüren bir dönme, her $d_i$'yi $\pm d_i$'ye gönderir. $d_4 = d_1 - d_2 - d_3$ olduğundan $d_1, d_2, d_3$ tabanındaki üç işaret eşit olmalıdır; dolayısıyla dönme $\pm I$'dır ve $\det(-I) = -1$ olduğundan $I$'dır. Demek ki köşegenler üzerindeki etki, mertebesi $24$ olan bir gruptan $S_4$'e birebir bir dönüşümdür ve bir izomorfizmadır. @fig:rgal-permutation bir çeyrek dönüşü köşegenlerin bir $4$-devri olarak gösterir.

::: figure fig:rgal-permutation {fig=a8-rgal-permutation width=0.95}
Bir küpün dört köşegeni, her biri kendi renginde. Düşey eksen etrafındaki çeyrek dönüş $d_1$ köşegenini $d_2$'ye, $d_2$'yi $d_4$'e, $d_4$'ü $d_3$'e ve $d_3$'ü $d_1$'e götürür; bu, $S_4$'te bir $4$-devirdir. $d_1$ etrafındaki üçte birlik dönüş $d_1$'i sabit bırakır ve öteki üçünü bir $3$-devirle permüte eder.
:::

::: check chk:rgal-examples
1. $C_4$'ün düzenli temsilinde $g \ne 1$ için $\rho_{\mathrm{reg}}(g)$'nin izini bulun.
2. $D_4$'ün yukarıdaki temsilinde $r^2 s$'nin matrisi hangisidir ve bu matris hangi doğruyu korur?
3. $S_5$'in standart temsilinin derecesini ve bir tabanını bulun.
:::
