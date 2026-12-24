---
title: Küçük bir itme
source: content/G9-differential-topology/02-transversality/01-trnv-opening.md
source_hash: "ddffbf20"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hangi resimler küçük bir değişiklikten sonra ayakta kalır ve her resim ayakta kalan bir resme dönüştürülebilir mi? Bu kısım üç küçük duruma bakar ve bölümde kullanılacak sözcükleri belirler.

## Bir teğet doğru

$y = x^2$ parabolünün $p = (1/2, 1/4)$ noktasındaki teğet doğrusunun eğimi $1$'dir, bu yüzden $x$ ekseniyle yaptığı açı $45°$'dir. Onu $p$ etrafında, $0 < |\theta| < 90°$ olan bir $\theta$ açısı kadar döndürün. $\theta = 45°$ olmadıkça yeni doğrunun eğimi $t = \tan(45° + \theta)$ olur. Bu doğru üzerinde $y - 1/4 = t (x - 1/2)$, parabol üzerinde ise $y - 1/4 = (x - 1/2)(x + 1/2)$ olur. Demek ki ortak noktalarda $x = 1/2$ ya da $x = t - 1/2$ olur. $\theta \neq 0$ için $t \neq 1$ olur, bu yüzden iki nokta birbirinden farklıdır. $\theta = 5°$ için eğim yaklaşık $1.1918$'dir ve ikinci noktada $x \approx 0.6918$ olur. $\theta = 0.1°$ için ikinci noktada $x \approx 0.5035$ olur. İki eğri artık $p$ noktasında $|\theta|$ açısıyla kesişir. Demek ki doğru, ne kadar küçük olursa olsun her $\theta \neq 0$ açısı için $p$ noktasında parabole transversaldir.

$\theta = 45°$ için doğru düşeydir ve parabole transversaldir, ama yalnız bir ortak nokta vardır. $\theta$ açısı $45°$'ye yaklaşırken ikinci nokta parabol boyunca sonsuza kaçar. Demek ki bir nokta kaçabiliyorsa, transversal konumlar arasında sayı değişebilir. Kompakt bir manifoldun bir dönüşümü ve kapalı bir alt küme olan bir $Z$ altmanifoldu için, yol üzerindeki bütün dönüşümler $Z$'ye transversal olduğu sürece sayı aynı kalır (@cor:trnv-constant-count).

## Bir seviye kümesi ve kritik noktası

$\mathbb{R}^2$ üzerinde $f(x, y) = xy$ olsun. $f^{-1}(0)$ seviyesi iki koordinat ekseninin birleşimidir ve bu bir altmanifold değildir. $f$'nin yakınında daha iyi bir fonksiyon istemenin iki yolu vardır ve bunların cevapları farklıdır.

*$0$'ı bir regüler değer yapabilir miyiz?* Evet. $f + \varepsilon$ fonksiyonunun yalnız bir kritik noktası vardır: $(0, 0)$. Buradaki değer $\varepsilon$'dur. $\varepsilon \neq 0$ için $0$ sayısı $f + \varepsilon$ fonksiyonunun bir regüler değeridir ve $xy = -\varepsilon$ seviyesi bir hiperboldür.

*Kritik noktayı yok edebilir miyiz?* Birinci türevleri küçük olan hiçbir küçük değişiklik bunu yapmaz. $g$, kapalı birim disk $D^2$ üzerinde $|\nabla g - \nabla f| \leq 1$ koşulunu sağlayan pürüzsüz bir fonksiyon olsun. Şöyle tanımlayalım:
$$ G(x, y) = \Bigl( x - \frac{\partial g}{\partial y}(x, y), \ y - \frac{\partial g}{\partial x}(x, y) \Bigr) . $$
$\nabla f = (y, x)$ olduğundan $G(x, y)$ vektörünün uzunluğu $|\nabla g - \nabla f| \leq 1$ olur. Demek ki $G$, $D^2$'yi kendisine götürür ve Brouwer teoremi (@thm:fgrp-brouwer) gereğince bir sabit noktası vardır. Sabit noktada $\nabla g = 0$ olur. Demek ki $g$'nin diskte bir kritik noktası vardır.

Bu iki soru iki transversallik koşuludur. Birincisi $f \colon \mathbb{R}^2 \to \mathbb{R}$ ve $\{0\}$ altmanifoldu hakkındadır. İkincisi $(f, df)$ ikilisi ve $df = 0$ olan küme hakkındadır. @sec:trnv-generic kısmı, $f$'nin ikinci koşulu zaten sağladığını gösterir.

## Bölümde kullanılacak sözcükler

Bütün manifoldlar pürüzsüz, Hausdorff ve ikinci sayılabilirdir. $M$, $N$ ve $P$ harfleri sınırı olmayan manifoldların yerine geçer, $X$ ise bir $\partial X$ sınırı olabilen bir manifoldun yerine geçer. $x \in \partial X$ için $T_xX$ teğet uzayı yine $\dim X$ boyutlu bir vektör uzayıdır ve $T_x(\partial X)$ uzayını $\dim X - 1$ boyutlu bir alt uzay olarak içerir. $X$ üzerindeki bir $f$ dönüşümünün $\partial X$'e kısıtlaması için $\partial f$ yazarız.

$Z \subseteq N$ sınırı olmayan gömülü bir altmanifold olsun. Pürüzsüz bir $f \colon X \to N$ dönüşümünün bir $x$ noktasında $Z$'ye transversal olması, $f(x) \notin Z$ olması ya da şu eşitliğin sağlanması demektir:
$$ df_x(T_xX) + T_{f(x)}Z = T_{f(x)}N . $$ {#eq:trnv-transverse-at}
Bu, her $x \in X$ için sağlanıyorsa dönüşüm $Z$'ye transversaldir ve bu $f \pitchfork Z$ diye yazılır. Sınırı olmayan bir dönüşüm için bu, @def:pou-transverse ile verilen tanımdır. Bir batırma her $Z$'ye transversaldir. $\dim X < \operatorname{codim} Z$ ise $f \pitchfork Z$, $f(X)$'in $Z$ ile kesişmediği anlamına gelir.

::: example ex:trnv-planes (4 boyutta iki düzlem)
$P$, $\mathbb{R}^4$ içindeki $(x_1, x_2, 0, 0)$ noktalarının düzlemi olsun. $Q$ ise $\mathbf{a}, \mathbf{b}, \mathbf{c}, \mathbf{d} \in \mathbb{R}^2$ olmak üzere $(\mathbf{a}, \mathbf{b})$ ve $(\mathbf{c}, \mathbf{d})$ tarafından gerilsin. Düzlemler ancak ve ancak sütunları $\mathbf{b}$ ve $\mathbf{d}$ olan $2 \times 2$ boyutundaki $D$ matrisi tersinir ise $\mathbb{R}^4$'ü gerer. Bu durumda transversaldirler ve yalnızca $\mathbf{0}$'da kesişirler. $D$ tekil ise bir doğru boyunca kesişirler ya da eşittirler ve transversal değildirler. $D$'nin yerine $D + sI$ koyun. Bunun determinantı $s$'ye göre $2$. dereceden bir polinomdur, bu yüzden küçük her $s \neq 0$ için $0$'dan farklıdır.

$\mathbb{R}^3$'te $\mathbf{0}$'dan geçen iki farklı düzlem her zaman bir doğru boyunca kesişir. 3 boyuttaki resim, 4 boyutta iki yüzeyin genel olarak tek tek noktalarda kesiştiğini gizler.
:::

::: pitfall pit:trnv-crossing (Bir açıyla kesişmek yetmez)
$\mathbb{R}^3$'te dik açıyla kesişen iki doğru transversal görünür. Ama doğrultuları yalnızca bir düzlem gerer, bu yüzden transversal değildirler. $\mathbb{R}^3$'te iki eğri ancak ve ancak kesişmiyorlarsa transversaldir. Koşul, iki teğet uzayın farklı olmasını değil, çevrelerindeki uzayı doldurmasını ister.
:::

::: check chk:trnv-opening
1. $(0, 0)$ noktasından geçen ve eğimi $t$ olan doğru, hangi $t$ eğimleri için $y = x^3$ eğrisine transversaldir?
2. $\mathbb{R}$ üzerinde $f(x) = x^2$ olsun. $f$'nin yakınında, sıfırı olmayan bir fonksiyon bulun ve $[-1, 1]$ üzerinde $|g' - f'| < 1$ koşulunu sağlayan hiçbir $g$ fonksiyonunun neden kritik noktasız olamayacağını açıklayın.
3. $Z$, $\mathbb{R}^5$ içinde bir düzlem ve $f \colon S^2 \to \mathbb{R}^5$ pürüzsüz olsun. $f \pitchfork Z$ ne söyler?
:::
