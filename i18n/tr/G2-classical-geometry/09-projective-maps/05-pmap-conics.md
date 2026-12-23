---
title: Projektif düzlemde konikler
source: content/G2-classical-geometry/09-projective-maps/05-pmap-conics.md
source_hash: "65d0e063"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Afin düzlemde elips, parabol ve hiperbol üç ayrı eğri türüdür. Projektif düzlemde bunlar, üç afin haritada görülen tek bir eğri olur. Bu kısımda $F$, $1 + 1 \ne 0$ koşulunu sağlayan bir cisimdir.

::: definition def:pmap-projective-conic (Projektif konik)
$S$, $F$ üzerinde tersinir simetrik bir $3 \times 3$ matris olsun. $C_S = \{[x] \in \mathbf{P}^2(F) : x^{\mathsf T} S x = 0\}$ kümesi boş değilse bu kümeye bir **projektif konik** (projective conic) denir. $S$'ye koniğin bir matrisi deriz.
:::

::: lean def:pmap-projective-conic
:::

$x^{\mathsf T} S x = 0$ koşulu, $x$'in sınıfı içinden seçimine bağlı değildir, çünkü $(\lambda x)^{\mathsf T} S (\lambda x) = \lambda^2 x^{\mathsf T} S x$ olur. $S$ ve $\lambda S$ matrisleri aynı koniği verir. Gerçek $\operatorname{diag}(1, 1, -1)$ matrisi $x^2 + y^2 = z^2$ çemberini verir. Bu çember, $z = 1$ haritasında birim çemberdir.

Bir $[A]$ projektif dönüşümü $C_S$'yi bir koniğe götürür. Gerçekten de $y = Ax$ için $S' = A^{-\mathsf T} S A^{-1}$ olmak üzere $x^{\mathsf T} S x = y^{\mathsf T} S' y$ olur, dolayısıyla $[A](C_S) = C_{S'}$ bulunur. $S'$ matrisi yine simetrik ve tersinirdir.

::: theorem thm:pmap-conic-normal-form (Projektif dönüşümler farkıyla tek bir konik) {lean="none: the proof is long and is left to a later pass"}
$F$ üzerindeki her projektif konik, $xz = y^2$ koniğinin bir projektif dönüşüm altındaki görüntüsüdür.
:::

::: proof
$C = C_S$ olsun ve $f(x) = x^{\mathsf T} S x$ yazalım. $C$ üzerinde bir $P$ noktası seçin ve onu bir projektif dönüşümle $[1:0:0]$'a götürün. O zaman $f$'nin $x^2$ terimi yoktur, yani $f = x L(y, z) + g(y, z)$ olur. Burada $L$ doğrusal, $g$ ikinci dereceden bir formdur. $L = 0$ olsaydı $S$'nin ilk satırı sıfır olurdu, bu ise yanlıştır. $L(y, z) \ne 0$ olacak şekilde $(y, z)$ seçin ve $x = -g(y, z)/L(y, z)$ alın. Bu, $C$'nin $P$'den farklı ikinci bir $Q$ noktasını verir. $Q$'yu, $[1:0:0]$'ı sabit tutan bir projektif dönüşümle $[0:0:1]$'e götürün.

Şimdi $f$'nin ne $x^2$ ne de $z^2$ terimi vardır, yani $f = s\,xz + t\,xy + u\,yz + v\,y^2$ olur. Burada $s \ne 0$'dır, çünkü aksi hâlde $S$'nin ilk satırı $(0, t/2, 0)$, üçüncü satırı $(0, u/2, 0)$ olurdu ve bu satırlar bağımlı olurdu. Şu çarpımı açın:
$$(sx + uy)\Big(z + \frac{t}{s}y\Big) = s\,xz + t\,xy + u\,yz + \frac{ut}{s}y^2.$$
$X = sx + uy$, $Y = y$, $Z = z + (t/s)y$ ve $w = v - ut/s$ ile $f = XZ + wY^2$ elde ederiz. Bu koordinat değişimi tersinirdir. $w = 0$ olsaydı $XZ$ formunun matrisi, orta satırı sıfır olan bir tekil matris olurdu, bu ise yanlıştır. Demek ki $w \ne 0$'dır ve $X' = -X/w$ ile konik $X'Z = Y^2$ olur.
:::

$\mathbb{R}$ üzerinde $x^2 + y^2 = z^2$ çemberi bir koniktir, dolayısıyla projektif olarak $xz = y^2$ ile aynıdır. $x \mapsto z - x$, $z \mapsto z + x$ yerine koyması bunu doğrudan gösterir. Sylvester'in eylemsizlik yasası (@thm:form-sylvester) aynı sonucu öteki yönden verir: $C_S$ boş olmayan gerçek tersinir bir $S$ matrisinin imzası $(2, 1)$ ya da $(1, 2)$'dir. Yani $S$ ya da $-S$, $\operatorname{diag}(1, 1, -1)$ ile kongrüenttir.

$z = 1$ haritasında çember bir elipstir. Başka haritalar başka eğriler gösterir. $xz = y^2$ koniği, $z = 1$ haritasında $x = y^2$ parabolüdür, $y = 1$ haritasında ise $xz = 1$ hiperbolüdür. Genel olarak bir konik, bir haritanın sonsuzdaki doğrusunu $0$, $1$ ya da $2$ noktada kesiyorsa o haritada sırasıyla bir elips, bir parabol ya da bir hiperbol olur. Parabolü ve hiperbolü bir çemberin görüntüleri olarak @exr:pmap-affine-types alıştırmasında bulacaksınız.

::: proposition prop:pmap-conic-parametrization (Rasyonel parametrizasyon) {lean="none: this library has not stated it yet"}
$[s:t] \mapsto [s^2 : st : t^2]$ dönüşümü, $\mathbf{P}^1(F)$'den $xz = y^2$ koniğine birebir örten bir dönüşümdür. Dolayısıyla $\mathbb{F}_q$ üzerindeki bir koniğin tam $q + 1$ noktası vardır.
:::

::: proof
Görüntü konik üzerindedir, çünkü $s^2 t^2 = (st)^2$ olur. $[x:y:z]$ konik üzerinde olsun. $x \ne 0$ ise $[x:y:z] = [x^2 : xy : xz] = [x^2 : xy : y^2]$ olur ve bu, $[x:y]$'nin görüntüsüdür. $x = 0$ ise $y = 0$'dır ve nokta $[0:0:1]$'dir, yani $[0:1]$'in görüntüsüdür. Görüntü $[s:t]$'yi belirler: $s \ne 0$ iken $[s:t] = [s^2 : st]$, $t \ne 0$ iken $[s:t] = [st : t^2]$ olur. Nokta sayısı @thm:pmap-conic-normal-form teoreminden çıkar, çünkü $\mathbf{P}^1(\mathbb{F}_q)$'nin $q + 1$ noktası vardır.
:::

Bir $P$ noktasından geçen doğrular demeti, dual düzlemin bir doğrusudur. Bu yüzden $P$'deki demetten $Q$'daki demete giden bir projektif dönüşüm anlamlıdır.

::: theorem thm:pmap-steiner (Steiner yapısı) {lean="none: the proof is long and is left to a later pass"}
$P \ne Q$, $\mathbf{P}^2(F)$ içinde iki nokta olsun ve $\varphi$, $P$'deki demetten $Q$'daki demete giden, $\varphi(PQ) \ne PQ$ olan bir projektif dönüşüm olsun. O zaman $\ell \cap \varphi(\ell)$ noktaları, $P$ ve $Q$'dan geçen bir projektif konik oluşturur. $P$ ve $Q$'dan geçen her konik bu yolla elde edilir.
:::

::: proof
$P = [1:0:0]$ ve $Q = [0:0:1]$ olacak şekilde koordinatlar alın. $P$'den geçen doğrular $[0:b:c]$, $Q$'dan geçen doğrular $[a:b:0]$ doğrularıdır ve $PQ$, $[0:1:0]$ doğrusu, yani $y = 0$ doğrusudur. $\varphi$'yi, tersinir bir $2 \times 2$ $M = (m_{ij})$ matrisi için $(b, c) \mapsto M(b, c)^{\mathsf T}$ olarak yazın.

$[x:y:z]$ noktası, $P$'den geçen $[0:b:c]$ doğrusu üzerinde $[b:c] = [z:-y]$ için, $Q$'dan geçen $[a:b:0]$ doğrusu üzerinde ise $[a:b] = [y:-x]$ için bulunur. Dolayısıyla nokta, ancak ve ancak $M(z, -y)^{\mathsf T}$ ile $(y, -x)^{\mathsf T}$ bağımlı ise bir $\ell$, $\varphi(\ell)$ çiftinin üzerinde bulunur:
$$m_{11}\,xz - m_{12}\,xy + m_{21}\,yz - m_{22}\,y^2 = 0.$$
Bu formun $S$ matrisi için $\det S = \tfrac14 m_{11} \det M$ olur ve $\varphi(PQ) = PQ$ olması $M(1, 0)^{\mathsf T} \in F(0, 1)^{\mathsf T}$ demektir, yani $m_{11} = 0$. Demek ki geometrik yer, ancak ve ancak $\varphi(PQ) \ne PQ$ ise bir koniktir. Bu konik $P$ ve $Q$'yu içerir.

Tersine, $P$ ve $Q$'dan geçen bir koniğin bu koordinatlardaki denkleminde ne $x^2$ ne de $z^2$ terimi vardır. Denklem, bir $M$ için yukarıdaki biçimdedir. $\det S \ne 0$ olduğundan hem $m_{11}$ hem de $\det M$ sıfırdan farklıdır, dolayısıyla $M$, $\varphi(PQ) \ne PQ$ olan bir $\varphi$ projektif dönüşümünü verir.
:::

@fig:pmap-steiner içindeki resimde $PX$ doğrusu $QX$ doğrusuyla eşlenmiştir. Doğruların eğimlerini projektif doğrunun noktaları olarak okuyun: eğimler arasındaki dönüşüm kesirli doğrusal bir dönüşümdür. Steiner bu yapıyı koniğin tanımı olarak aldı [@steiner1832]. Yapı bir metrik gerektirmez ve koniği iki demetten ve bunlar arasındaki bir projektif dönüşümden elde eder.

::: figure fig:pmap-steiner {fig=g2-pmap-steiner width=0.6}
Steiner yapısı. $P$'den geçen her doğru, bir projektif dönüşümle $Q$'dan geçen bir doğruyla eşlenir ve her çift, elipsin bir noktasında kesişir.
:::

::: check chk:pmap-conics
1. $xz = y^2$ koniğinin $S$ matrisini yazın ve $\det S \ne 0$ olduğunu kontrol edin.
2. $\mathbb{R}$ üzerinde $x^2 + y^2 + z^2 = 0$ bir projektif konik midir?
3. $x^2 + y^2 = z^2$ koniğinin $\mathbb{F}_5$ üzerinde kaç noktası vardır? Hepsini sıralayın.
:::
