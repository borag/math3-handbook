---
title: Sonlu mertebeli noktalar
source: content/T4-elliptic-curves/03-torsion/01-tors-points.md
source_hash: "68e4dece"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir eliptik eğrinin her noktası, $E(K)$ içinde bir devirli alt grup üretir. Bu alt grup sonlu olduğunda nokta bir burulma noktasıdır. Bu kısımda bu noktalara ad verilir ve mertebesi 2 ile 3 olan noktalar bulunur.

## Burulma noktaları

::: definition def:tors-torsion-point (Burulma noktası)
$E$, bir $K$ cismi üzerinde bir eliptik eğri olsun (@def:glaw-elliptic-curve). Bir $n \geq 1$ tam sayısı için $nP = O$ oluyorsa $P \in E(K)$ noktasına **burulma noktası** (torsion point) denir. Böyle en küçük $n$, $P$'nin [[order-of-element|mertebesi]]dir. Burulma noktaları, $E(K)$'nin $E(K)_{\mathrm{tors}}$ burulma alt grubunu oluşturur (@def:fab-torsion). $n \geq 1$ için $E[n]$ grubu, $nP = O$ olan ve koordinatları bir $\overline{K}$ cebirsel kapanışında bulunan $P$ noktalarının kümesidir.
:::

Burulma noktasına sonlu mertebeli nokta da denir. $K = \mathbb{Q}$ için $E[n]$ grubu $E(\overline{\mathbb{Q}})$ içinde yer alır ve $E(\mathbb{Q})_{\mathrm{tors}}$, $E[n] \cap E(\mathbb{Q})$ gruplarının birleşimidir.

$y^2 = x^3 + 1$ eğrisinde @prop:glaw-e1-z6 içindeki altı nokta burulma noktalarıdır. $O$, $P$, $2P$, $3P$, $4P$, $5P$ noktalarının mertebeleri sırasıyla 1, 6, 3, 2, 3, 6'dır. @sec:tors-nagell-lutz kısmı $E(\mathbb{Q})$ içinde başka burulma noktası olmadığını gösterir. $y^2 = x^3 - 2$ eğrisinde $(3, 5)$ noktası, @exr:tors-x3-minus-2 alıştırmasının gösterdiği gibi, burulma noktası değildir.

Bölüm 4, $E(\mathbb{Q})$ grubunun sonlu üreteçli olduğunu ispatlar. Bu nedenle burulma alt grubu, @thm:fab-structure gereğince sonludur. Bu bölüm o teoreme ihtiyaç duymaz. Nagell-Lutz teoremi sonluluğu, açık bir aday listesiyle doğrudan verir.

## Mertebesi 2 olan noktalar

Bundan sonra kısa biçim, $2 \neq 0$ olan bir $K$ cismi üzerinde $f(x) = x^3 + ax + b$ olmak üzere $y^2 = f(x)$ denklemi demektir. Diskriminantı $\Delta = -16(4a^3 + 27b^2)$'dir ve bu, $f$'nin diskriminantının 16 katıdır. Dolayısıyla ancak ve ancak $f$'nin $\overline{K}$ içinde üç farklı kökü varsa $\Delta \neq 0$'dır.

::: proposition prop:tors-order-two (Mertebesi 2 olan noktalar)
$E : y^2 = f(x)$, $2 \neq 0$ olan bir $K$ cismi üzerinde ve $\Delta \neq 0$ olan bir kısa biçim olsun. Bir $P = (x, y) \in E(K)$ noktasının mertebesi ancak ve ancak $y = 0$ ve $f(x) = 0$ ise 2'dir. $E[2]$ grubunun dört elemanı vardır ve $\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$ grubuna izomorftur. $E(K)[2] = E[2] \cap E(K)$ grubunun, $f$'nin $K$ içinde 0, 1 ya da 3 kökü olmasına göre 1, 2 ya da 4 elemanı vardır.
:::

::: proof
Kısa biçimde $-(x, y) = (x, -y)$'dir. Bir $P \neq O$ noktasının mertebesi, $P = -P$, yani $y = -y$ olduğunda 2'dir. $2 \neq 0$ olduğundan bu $y = 0$ demektir ve bu durumda $f(x) = 0$'dır.

$\overline{K}$ üzerinde $f$ kübiğinin $e_1$, $e_2$, $e_3$ diye üç farklı kökü vardır, dolayısıyla $E[2] = \{O, (e_1, 0), (e_2, 0), (e_3, 0)\}$'dır. Her $P$ elemanı için $2P = O$ olan ve mertebesi 4 olan bir grup devirli değildir, bu nedenle $\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$ grubudur. Son olarak $f$'nin $K$ içinde tam iki kökü olamaz, çünkü üç kökün toplamı $0 \in K$'dır.
:::

$y^2 = x^3 - x$ eğrisinde $0$, $1$, $-1$ köklerinin üçü de rasyoneldir, bu yüzden $E(\mathbb{Q})[2]$'nin dört elemanı vardır. $y^2 = x^3 + 1$ eğrisinde yalnızca $-1$ kökü rasyoneldir ve $E(\mathbb{Q})[2] = \{O, (-1, 0)\}$'dır (@fig:tors-order-two-three). $E[2]$'nin diğer iki noktası için $x = (1 \pm \sqrt{-3})/2$'dir.

::: figure fig:tors-order-two-three {fig=t4-tors-order-two-three width=0.95}
Solda: $y^2 = x^3 - x$ eğrisinde teğetin dikey olduğu, mertebesi 2 olan üç nokta. Sağda: $y^2 = x^3 + 1$ eğrisinde mertebesi 3 olan iki nokta, yani teğetin eğriyle üç kez kesiştiği $(0, \pm 1)$ bükümleri.
:::

## Mertebesi 3 olan noktalar

Mertebesi 2 olan bir noktanın teğeti dikeydir. Mertebesi 3 olan bir noktanın teğeti, sıradaki önermeye göre eğriye üçüncü mertebeden değer. Bu durum @exr:glaw-flex-order-three alıştırması olarak da geçer.

::: proposition prop:tors-order-three-flex (Mertebesi 3 olan noktalar bükümdür)
$E$, bir $K$ cismi üzerinde bir eliptik eğri ve $P \in E(K)$, $P \neq O$ olsun. O zaman ancak ve ancak $P$, $E$'nin bir bükümüyse (@def:cubc-flex) $3P = O$'dır. $K$ içinde $2 \neq 0$ ise ve $E$, $y^2 = x^3 + ax + b$ kısa biçimiyse, $P = (x, y)$ noktasının mertebesi ancak ve ancak $\psi_3(x) = 0$ ise 3'tür; burada
$$ \psi_3(x) = 3x^4 + 6ax^2 + 12bx - a^2 . $$ {#eq:tors-psi3}
:::

::: proof
$T$, $P$ noktasındaki teğet olsun ve $P * P$ onun üçüncü noktası olsun. @exr:glaw-collinear-sum gereğince $P * P = -2P$'dir. Yani $3P = O$ olması $2P = -P$ demektir, bu da $P * P = P$ demektir. Bu, $T$'nin $E$ ile $P$ noktasında 3 katlılıkla kesiştiğini, yani $P$'nin bir büküm olduğunu söyler.

Şimdi kısa biçime geçin. @eq:glaw-short-add içindeki teğet formülü, $\lambda = (3x^2 + a)/(2y)$ eğimiyle, $y \neq 0$ için şunu verir:
$$ x(2P) = \lambda^2 - 2x = \frac{x^4 - 2ax^2 - 8bx + a^2}{4y^2} . $$ {#eq:tors-double-x}
$P$'nin mertebesi 3 olsun. O zaman $P$'nin mertebesi 2 olmadığından $y \neq 0$'dır ve $2P = -P$ olduğundan $x(2P) = x$'tir. $y^2 = x^3 + ax + b$ ile bu, $x^4 - 2ax^2 - 8bx + a^2 = 4x(x^3 + ax + b)$ olur, yani $-\psi_3(x) = 0$'dır.

Tersine, $\psi_3(x) = 0$ olsun. Doğrudan açılım $\psi_3 = 2ff'' - f'^2$ eşitliğini verir. $y = 0$ ise $f(x) = 0$ ve $\psi_3(x) = -f'(x)^2 \neq 0$'dır, çünkü $f$'nin kökleri basittir. Demek ki $y \neq 0$'dır ve yukarıdaki hesap $x(2P) = x$ verir. O zaman $2P = \pm P$'dir ve $2P = P$ olsaydı $P = O$ çıkardı. Yani $2P = -P$ ve $3P = O$'dır.
:::

$y^2 = x^3 + 1$ eğrisinde $\psi_3 = 3x^4 + 12x = 3x(x^3 + 4)$'tür. $x = 0$ kökü, mertebesi 3 olan $(0, \pm 1)$ noktalarını verir. Diğer üç kök için $x^3 = -4$ ve $y^2 = -3$'tür, bu yüzden bunların altı noktası gerçek değildir. Toplamda $E[3]$'ün $O$ dışında $2 + 6 = 8$ noktası vardır ve $E(\mathbb{Q})[3] = \{O, (0, 1), (0, -1)\}$'tür.

$9 = 3^2$ sayısı rastlantı değildir. Bir sonraki kısım, $E[n]$'in $\mathbb{C}$ üzerinde $n^2$ noktası olduğunu gösterir ve $\psi_3$, bu noktaları bulan $\psi_n$ polinom ailesinin ilkidir.

::: check chk:tors-points
1. $y^2 = x^3 + 1$ eğrisinde $(-1, 0)$ noktasının mertebesi kaçtır?
2. $y^2 = x^3 - 2$ eğrisinin $\mathbb{Q}$ üzerinde kaç tane, $\mathbb{R}$ üzerinde kaç tane mertebesi 2 olan noktası vardır?
3. $y^2 = x^3 - x$ için $\psi_3$'ü hesaplayın.
:::
