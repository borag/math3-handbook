---
title: Projektif çatılar ve temel teorem
source: content/G2-classical-geometry/09-projective-maps/02-pmap-frames.md
source_hash: "5e76a91c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$F^{n+1}$ üzerindeki bir doğrusal dönüşüm, $n + 1$ taban vektörünün görüntüleriyle belirlenir. Bir projektif dönüşüm ise vektörleri değil, yalnızca $[v_i]$ noktalarını görür. Bu yüzden bir nokta daha ister.

::: definition def:pmap-frame (Projektif çatı)
Herhangi $n + 1$ tanesi doğrusal bağımsız vektörlerce gerilen $n + 2$ noktalık bir listeye $\mathbf{P}^n(F)$'nin bir **projektif çatı**sı (projective frame) denir. $\mathbf{P}^2(F)$ içinde bir çatı, hiçbir üçü bir doğru üzerinde olmayan dört noktalık bir listedir. Standart çatı $[e_1], \dots, [e_{n+1}], [e_1 + \dots + e_{n+1}]$ listesidir.
:::

::: lean def:pmap-frame
:::

::: theorem thm:pmap-frame (Çatılar projektif dönüşümleri belirler) {lean="none: the proof is long and is left to a later pass"}
$P_1, \dots, P_{n+2}$ ve $Q_1, \dots, Q_{n+2}$, $\mathbf{P}^n(F)$'nin iki projektif çatısı olsun. Öyle tek bir $f$ projektif dönüşümü vardır ki her $i$ için $f(P_i) = Q_i$ olur.
:::

::: proof
$P_i = [v_i]$ olacak şekilde $v_i$ vektörlerini seçin. $v_1, \dots, v_{n+1}$ vektörleri bir taban oluşturur, bu yüzden $v_{n+2} = a_1 v_1 + \dots + a_{n+1} v_{n+1}$ yazılır. Her $a_i$ sıfırdan farklıdır: $a_j = 0$ olsaydı, $v_{n+2}$ ile $i \ne j, n + 2$ olan $v_i$ vektörleri, çatının $n + 1$ tane bağımlı vektörü olurdu. $v_i$ yerine $a_i v_i$ alın. Bu, noktaları değiştirmez ve artık şu eşitlik sağlanır:
$$v_{n+2} = v_1 + \dots + v_{n+1}.$$
Aynı biçimde $Q_i = [w_i]$ ve $w_{n+2} = w_1 + \dots + w_{n+1}$ olacak şekilde $w_i$ vektörlerini seçin. $A$, $i \le n + 1$ için $Av_i = w_i$ olan doğrusal dönüşüm olsun. O zaman $Av_{n+2} = w_{n+2}$ olur, yani $f_A$ her $P_i$ noktasını $Q_i$ noktasına götürür.

$f_B$ böyle ikinci bir dönüşüm olsun. O zaman $i \le n + 1$ için $Bv_i = c_i w_i$ ve $Bv_{n+2} = c\, w_{n+2}$ olur; burada $c_i$ ve $c$ sıfırdan farklıdır. $B$'yi $v_{n+2} = \sum v_i$ eşitliğine uygulayın:
$$c_1 w_1 + \dots + c_{n+1} w_{n+1} = c\, w_1 + \dots + c\, w_{n+1}.$$
$w_i$ vektörleri bağımsızdır, bu yüzden her $i$ için $c_i = c$ olur ve $B = cA$ bulunur. @prop:pmap-pgl-kernel gereğince $f_B = f_A$ olur.
:::

İspat aynı zamanda bir algoritmadır. $\mathbf{P}^2(F)$ içindeki standart çatıyı $Q_1, \dots, Q_4$ noktalarına götürmek için $w_4 = a_1 w_1 + a_2 w_2 + a_3 w_3$ denklemini çözün ve sütunları $a_1 w_1$, $a_2 w_2$, $a_3 w_3$ olan matrisi alın. Bir çatıyı başka bir çatıya götürmek için önce standart çatıya geri gidin, sonra ileri gidin. @sec:pmap-compute bunu bir programla yapar.

::: example ex:pmap-frame-matrix (Standart çatıdan bir dönüşüm)
Standart çatıyı $Q_1 = [1 : 0 : 1]$, $Q_2 = [0 : 1 : 1]$, $Q_3 = [0 : 0 : 1]$, $Q_4 = [1 : 1 : 3]$ noktalarına gönderin. $(1, 1, 3) = a_1(1, 0, 1) + a_2(0, 1, 1) + a_3(0, 0, 1)$ denklemini çözün: $a_1 = 1$, $a_2 = 1$ ve $a_3 = 1$ bulunur. Matris şudur:
$$\begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 1 & 1 & 1 \end{pmatrix}.$$
$z \ne 0$ haritasında bu dönüşüm $(x, y)$ noktasını $(x, y) / (x + y + 1)$ noktasına götürür. Birim kare, köşeleri $(0, 0)$, $(1/2, 0)$, $(1/3, 1/3)$ ve $(0, 1/2)$ olan dörtgene gider.
:::

$\mathrm{PGL}_3(F)$ grubu, $\mathbf{P}^2(F)$'nin sıralı çatıları üzerinde etki eder ve @thm:pmap-frame, her çatı için grubun standart çatıyı o çatıya götüren tek bir elemanı olduğunu söyler. Yani sıralı çatıların sayısı, $\mathrm{PGL}_3(F)$'nin eleman sayısına eşittir. $\mathbb{F}_q$ üzerinde iki sayı da $q^3(q^3 - 1)(q^2 - 1)$'dir (@exr:pmap-pgl-count).

## Temel teorem

Gerçek sayılar üzerinde doğruları korumak, projektif olmak için yeterlidir.

::: theorem thm:pmap-fundamental (Gerçek projektif geometrinin temel teoremi) {lean="none: the proof is long and is left to a later pass"}
$\mathbb{RP}^2$ uzayının her kolineasyonu bir projektif dönüşümdür.
:::

::: proof
$f$ bir kolineasyon olsun ve $\ell_\infty$, $z = 0$ doğrusu olsun. $f(\ell_\infty)$ doğrusu, $\ell_\infty$ doğrusunun bir $g$ projektif dönüşümü altındaki görüntüsüdür, çünkü $\mathrm{PGL}_3(\mathbb{R})$ herhangi bir doğruyu başka herhangi bir doğruya götürür (her birinden iki nokta içeren çatılar seçin). Bu yüzden $h = g^{-1} \circ f$, $\ell_\infty$ doğrusunu kendi üzerine götüren bir kolineasyondur.

O zaman $h$, $\ell_\infty$ doğrusunun tümleyenini, yani $\mathbb{R}^2$ haritasını, kendi üzerine götürür. $\mathbb{R}^2$ içindeki bir doğru, $\ell_\infty$ dışındaki bir projektif doğrudan sonsuzdaki noktasının çıkarılmasıyla elde edilir. Bu yüzden $h$, $\mathbb{R}^2$ doğrularını $\mathbb{R}^2$ doğrularının üzerine götürür. Afin geometrinin temel teoremi (@thm:afg-fundamental) gereğince $h$, $\mathbb{R}^2$ üzerinde bir $a$ afin dönüşümüyle çakışır. @prop:pmap-affine-maps gereğince $a$ bir projektif dönüşümdür.

$k = a^{-1} \circ h$ kolineasyonu $\mathbb{R}^2$'nin her noktasını sabit tutar ve $\ell_\infty$ doğrusunu kendi üzerine götürür. $P$, $\ell_\infty$ üzerinde bir nokta, $m$ de $P$'den geçen ve $\ell_\infty$'dan farklı bir doğru olsun. $m$ doğrusunun $\mathbb{R}^2$ içinde $X$ ve $Y$ gibi iki noktası vardır ve $k$ bunları sabit tutar; bu yüzden $k(m) = m$ olur. O zaman $k(P) = k(m \cap \ell_\infty) = m \cap \ell_\infty = P$. Demek ki $k$ birim dönüşümdür ve $f = g \circ a$ projektiftir.
:::

Teorem $\mathbb{C}$ üzerinde geçersizdir; @sec:pmap-transformations kısmındaki eşlenik alma dönüşümü bunu gösterir. Genel ifade için cismin otomorfizmaları gerekir: $\sigma(a + b) = \sigma(a) + \sigma(b)$ ve $\sigma(ab) = \sigma(a)\sigma(b)$ koşullarını sağlayan $\sigma \colon F \to F$ birebir örten dönüşümleri.

::: remark rem:pmap-semilinear (Başka cisimler üzerinde kolineasyonlar)
$F$ bir cisim olsun. $\mathbf{P}^2(F)$'nin her kolineasyonu $[v] \mapsto [A\sigma(v)]$ biçimindedir; burada $A$ tersinir bir matris, $\sigma$ ise $F$'nin her koordinata uygulanan bir otomorfizmasıdır [@artin1957]. $\mathbb{R}$ cisminin birim dönüşümden başka otomorfizması yoktur, $\mathbb{F}_p$ cisminin de yoktur. Bu yüzden bu cisimler üzerinde her kolineasyon projektiftir. $\mathbb{C}$ cisminde eşlenik alma vardır, $k \ge 2$ için $\mathbb{F}_{p^k}$ cisminde ise $x \mapsto x^p$ dönüşümü vardır.
:::

::: check chk:pmap-frames
1. $[1 : 0 : 0]$, $[0 : 1 : 0]$, $[1 : 1 : 0]$, $[0 : 0 : 1]$ listesi bir projektif çatı mıdır?
2. Standart çatıyı $[1 : 0 : 0]$, $[0 : 1 : 0]$, $[0 : 0 : 1]$, $[1 : 2 : 3]$ noktalarına gönderen matrisi bulun.
3. @thm:pmap-fundamental ispatında, $f(\ell_\infty)$ neden doğru olmayan bir nokta kümesi olamaz?
:::
