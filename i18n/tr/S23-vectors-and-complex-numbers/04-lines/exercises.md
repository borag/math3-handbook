---
title: Alıştırmalar
source: content/S23-vectors-and-complex-numbers/04-lines/exercises.md
source_hash: "9f87997a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:line-points-on {level=1}
$\ell$ doğrusunun vektör denklemi $\mathbf{r} = (2, -1) + t(3, 2)$'dir.

(a) $\ell$ üzerinde $t = 0$, $t = 1$ ve $t = -2$ olan noktaları bulun.

(b) $(8, 3)$ noktası $\ell$ üzerinde mi? $(5, 2)$ noktası $\ell$ üzerinde mi?
:::

::: exercise exr:line-through-two {level=1}
$A = (1, 4)$ ve $B = (3, -2)$ olsun. $AB$ doğrusunun bir vektör denklemini ve parametrik denklemlerini yazın. $t$'nin hangi değeri $AB$'nin orta noktasını verir? $t = 2$ olan nokta hangisidir?
:::

::: exercise exr:line-normal-read {level=1}
$2x - 5y = 7$ doğrusu için bir normal vektör, bir doğrultu vektörü ve bir nokta verin. Sonra doğrunun bir vektör denklemini yazın.
:::

::: exercise exr:line-to-normal-form {level=1}
Her doğruyu $n_1 x + n_2 y = c$ denklemi olarak yazın.

(a) $\mathbf{r} = (1, 2) + t(3, -1)$

(b) $\mathbf{r} = (0, -2) + t(1, 4)$
:::

::: exercise exr:line-parallel-perp {level=1}
Dört doğru veriliyor: $\ell_1$ doğrusu $\mathbf{r} = (0, 1) + t(2, 3)$, $\ell_2$ doğrusu $3x - 2y = 5$, $\ell_3$ doğrusu $\mathbf{r} = (4, 0) + t(-3, 2)$ ve $\ell_4$ doğrusu $2x + 3y = 1$'dir. Hangi çiftler paralel, hangi çiftler dik?
:::

::: exercise exr:line-distance-compute {level=1}
(a) $(1, 2)$ noktasının $5x - 12y = 6$ doğrusuna uzaklığını bulun.

(b) Orijinin $x + y = 4$ doğrusuna uzaklığını bulun.
:::

::: exercise exr:line-meet-compute {level=2}
$\mathbf{r} = (1, 0) + t(1, 2)$ ve $\mathbf{r} = (0, 5) + s(1, -1)$ doğrularının kesişme noktasını bulun ve her iki doğru üzerinde kontrol edin.
:::

::: exercise exr:line-same-or-not {level=2}
$\ell$ doğrusu $\mathbf{r} = (1, 1) + t(2, -1)$ olsun. Her doğru için $\ell$ ile aynı mı, $\ell$'ye paralel ve farklı mı, yoksa $\ell$ ile tek bir noktada mı kesişiyor, karar verin.

(a) $\mathbf{r} = (5, -1) + s(-4, 2)$

(b) $\mathbf{r} = (3, 1) + s(-4, 2)$

(c) $\mathbf{r} = (3, 1) + s(1, 1)$
:::

::: exercise exr:line-angle-compute {level=2}
İki doğru arasındaki açının, normal vektörleri arasındaki açıya (en çok $90^\circ$ olacak biçimde alınan açıya) eşit olduğunu gösterin. Sonra $x - 2y = 3$ ve $3x + y = 1$ doğruları arasındaki açıyı bulun.
:::

::: exercise exr:line-ship-speed {level=2}
Bir gemi 12:00'de $(2, -1)$ noktasından ayrılıyor ve her saatte $(3, 4)$ vektörü kadar ilerliyor. Vektör km cinsindendir.

(a) Gemi 14:30'da nerededir?

(b) Geminin hızı km/sa cinsinden kaçtır?

(c) Kıyı $y = 11$ doğrusudur. Gemi kıyıya ne zaman ve nerede ulaşır?

(d) Geminin yolu için, parametresi km cinsinden gidilen mesafe olan bir vektör denklemi yazın.
:::

::: exercise exr:line-foot-compute {level=2}
$P = (5, 0)$ noktasından $\mathbf{r} = (0, 1) + t(1, 1)$ doğrusuna indirilen dikmenin ayağını bulun. $P$'nin doğruya uzaklığını iki yolla bulun: dikme ayağıyla ve @thm:distance-point-line teoremiyle.
:::

::: exercise exr:line-parallel-distance {level=2}
(a) $3x + 4y = 2$ ve $3x + 4y = 17$ paralel doğruları arasındaki uzaklığı bulun, yani bir doğrunun bir noktasının öbür doğruya uzaklığını.

(b) $n_1 x + n_2 y = c_1$ ve $n_1 x + n_2 y = c_2$ doğruları arasındaki uzaklığın $|c_1 - c_2| / \lVert \mathbf{n} \rVert$ olduğunu gösterin.
:::

::: exercise exr:line-reflect {level=2}
Bir $P$ noktasının bir doğruya göre yansıma görüntüsü $P'$, aynı $F$ dikme ayağına sahip ve $\overrightarrow{FP'} = -\overrightarrow{FP}$ olan noktadır. $P = (5, 0)$ noktasının $x - y = -1$ doğrusuna göre yansıma görüntüsünü bulun.
:::

::: exercise exr:line-two-ships {level=3}
İki gemi sabit hızlarla hareket ediyor. Öğlenden $t$ saat sonra 1. gemi $(0, 0) + t(3, 1)$ noktasında, 2. gemi $(6, -2) + t(1, 3)$ noktasındadır. Koordinatlar km cinsindendir.

(a) Yollar kesişiyor mu? Kesişiyorsa nerede?

(b) Gemiler buluşuyor mu?

(c) Gemiler birbirine ne zaman en yakındır ve ne kadar yaklaşırlar?
:::

::: exercise exr:line-bisectors {level=3}
$3x + 4y = 12$ doğrusuna ve $x$ eksenine eşit uzaklıkta olan bütün noktaları bulun. Bu noktaların iki doğru oluşturduğunu ve bu iki doğrunun dik olduğunu gösterin.
:::

::: exercise exr:line-triangle-area {level=3}
(a) Köşeleri $A = (1, 1)$, $B = (5, 2)$ ve $C = (2, 6)$ olan üçgenin alanını, $AB$ tabanı ile $C$'nin $AB$ doğrusuna uzaklığının çarpımının yarısı olarak bulun.

(b) $\overrightarrow{AB} = (u_1, u_2)$ ve $\overrightarrow{AC} = (v_1, v_2)$ olan bir üçgenin alanının $\tfrac{1}{2}|u_1 v_2 - u_2 v_1|$ olduğunu ispatlayın.
:::

::: exercise exr:line-sides {level=3}
$\ell$ doğrusu üzerinde olmayan iki nokta $P$ ve $Q$, $PQ$ doğru parçası $\ell$'yi kesmiyorsa $\ell$'nin aynı tarafındadır. $\ell$ doğrusu $\mathbf{n} \cdot \mathbf{r} = c$ olsun. $P$ ve $Q$'nun ancak ve ancak $\mathbf{n} \cdot \mathbf{p} - c$ ve $\mathbf{n} \cdot \mathbf{q} - c$ sayıları aynı işaretli ise $\ell$'nin aynı tarafında olduğunu ispatlayın.
:::

::: exercise exr:line-perp-bisector {level=3}
$A$ ve $B$ farklı noktalar olsun. $PA = PB$ olan $P$ noktalarının şu doğruyu oluşturduğunu ispatlayın:
$$ 2(\mathbf{b} - \mathbf{a}) \cdot \mathbf{r} = \lVert \mathbf{b} \rVert^2 - \lVert \mathbf{a} \rVert^2, $$
bu doğru $AB$'nin orta noktasından geçer ve $AB$'ye diktir. Bu doğruyu $A = (1, 2)$ ve $B = (5, 4)$ için bulun.
:::

::: exercise exr:bisectors-meet {level=4 source=coxeter1967}
$ABC$ üçgeninin üç kenarının orta dikmelerinin aynı $M$ noktasından geçtiğini ve merkezi $M$ olan, $A$'dan geçen çemberin $B$ ve $C$'den de geçtiğini ispatlayın. $A = (0, 0)$, $B = (4, 0)$ ve $C = (0, 2)$ için $M$'yi bulun.
:::

## Konuşalım

1. Bir doğru, bir vektör denklemiyle ya da $n_1 x + n_2 y = c$ denklemiyle verilebilir. Bu bölümün hangi işleri için hangi biçim daha uygundur? Bir arkadaşınızla bir liste yapın.
2. $3x + 4y = 12$ denklemindeki 3 ve 4 sayılarının neden doğru boyunca değil, doğruya dik bir doğrultu verdiğini bir arkadaşınıza formülsüz, bir çizimle açıklayın.
3. Yolları kesişen iki geminin buluşması gerekmez. Bir radar operatörü çarpışma uyarısı vermek için ne hesaplamalıdır ve iki yolun kesişme noktası neden yetmez?
4. Proje: bir şehir haritasında düz bir yol ve yakınında bir ev seçin. Haritaya bir ızgara koyun, yolu bir vektör denklemiyle yazın ve evin yola en kısa uzaklığını hesaplayın. Haritada ölçün ve karşılaştırın.
