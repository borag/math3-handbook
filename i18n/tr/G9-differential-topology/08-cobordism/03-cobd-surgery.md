---
title: Cerrahi
source: content/G9-differential-topology/08-cobordism/03-cobd-surgery.md
source_hash: "b1006d0e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kobordizm karmaşık olabilir. Bir Morse fonksiyonu onu her birinde bir kritik nokta bulunan dilimlere keser ve bir kritik noktada olan şey bir cerrahidir (@def:hndl-surgery). Bir $S^{\lambda-1} \times D^{m-\lambda+1}$ tüpü gider ve sınırı aynı olan bir $D^\lambda \times S^{m-\lambda}$ tüpü gelir. @fig:cobd-surgery 2 boyutta iki durumu gösteriyor.

::: figure fig:cobd-surgery {fig=g9-cobd-surgery width=0.95}
Yüzeyler üzerinde iki cerrahi. (a) $\lambda = 1$: $p$ ve $q$ noktalarının çevresindeki iki disk gider ve bir $D^1 \times S^1$ tüpü gelir. (b) $\lambda = 2$: $C$ çemberinin çevresindeki bir bant gider ve iki disk, $D^2 \times S^0$, gelir. Her cerrahi ötekini geri alır.
:::

Bir yüzey için dört tür cerrahi vardır. Aşağıdaki tablo her birinin ne yaptığını gösteriyor.

| $\lambda$ | giden | gelen | bir yüzey üzerindeki etkisi |
| --- | --- | --- | --- |
| 0 | hiçbir şey | $D^0 \times S^2$ | yüzeyin yanında yeni bir küre ortaya çıkar |
| 1 | $S^0 \times D^2$, iki disk | $D^1 \times S^1$, bir tüp | iki bileşen birleşir ya da bir bileşen bir kulp kazanır |
| 2 | $S^1 \times D^1$, bir bant | $D^2 \times S^0$, iki disk | bir bileşen kesilir ya da bir kulp kaybeder |
| 3 | $S^2 \times D^0$, bir küre | hiçbir şey | küre olan bir bileşen yok olur |

Euler karakteristiği $+2$, $-2$, $+2$ ve $-2$ kadar değişir. Genel olarak $M_\varphi$, kapalı bir $m$-manifold $M$'den $\lambda - 1$ boyutlu bir küre üzerinde cerrahiyle elde edilsin. Giden ve gelen iki parça aynı $S^{\lambda-1} \times S^{m-\lambda}$ boyunca yapıştırılır ve bir disk için $\chi = 1$ olur. Mayer ve Vietoris dizisi gereğince (@thm:exc-mayer-vietoris) bir birleşimin Euler karakteristiği $\chi(A) + \chi(B) - \chi(A \cap B)$ olur. Buna göre şu eşitlik geçerlidir:
$$ \chi(M_\varphi) - \chi(M) = \chi(S^{m-\lambda}) - \chi(S^{\lambda-1}) = (-1)^\lambda \bigl( 1 + (-1)^m \bigr) . $$ {#eq:cobd-surgery-euler}
Demek ki bir cerrahi $\chi$'yi bir çift sayı kadar değiştirir. Tek boyutlarda onu değiştirmez.

## Her kobordizm bir cerrahiler zinciridir

$M$ yönlendirilmiş olsun. $M$'nin tüpün dışında kalan parçası $M_\varphi$ içinde kalır. $M_\varphi$'nin, orada $M$'ninkiyle uyuşan bir yönlendirmesi varsa ve iz $\partial W = M_\varphi - M$ olacak şekilde yönlendirilmişse cerrahiye *yönlendirilmiş* deriz. @prop:hndl-trace, madde 4 gereğince bu, $\lambda \neq 1$ için bir koşul değildir. $\lambda = 1$ için bu, $\varphi$'nin iki diskin birinde yönlendirmeyi koruduğu, ötekinde ise ters çevirdiği anlamına gelir. $\lambda = 0$ için yeni küre her iki yönlendirmeyi de alabilir.

::: theorem thm:cobd-surgery (Kobordizm cerrahidir) {lean="none: Mathlib has no Morse functions and no cobordism relation"}
$M$ ve $M'$ aynı boyutlu kapalı manifoldlar olsun.

1. Bunlar ancak ve ancak $M'$, $M$'den sonlu sayıda cerrahiyle, bir difeomorfizma farkıyla, elde ediliyorsa kobordanttır.
2. Her ikisi de yönlendirilmiş olsun. Bunlar ancak ve ancak $M'$, $M$'den sonlu sayıda yönlendirilmiş cerrahiyle, yönlendirmeyi koruyan bir difeomorfizma farkıyla, elde ediliyorsa yönlendirilmiş kobordanttır.
:::

::: proof
Madde 1, @prop:hndl-trace içindeki madde 3'tür. Oradaki ispat, $M$'ye göre bir kulp ayrışımı alır ve her kulbu üst sınırın bir cerrahisi olarak okur. Bu ispat boyunca yönlendirmeleri izleriz.

*Cerrahilerden bir kobordizme.* Her yönlendirilmiş cerrahinin $M$'den $M_\varphi$'ye yönlendirilmiş bir izi vardır ve yönlendirmeyi koruyan bir difeomorfizma da bir kobordizm verir. Bunları @thm:cobd-group, madde 1'deki gibi yapıştırın.

*Bir kobordizmden cerrahilere.* $W$ kompakt ve yönlendirilmiş olsun ve $\partial W = M' - M$ olsun. @cor:hndl-existence gereğince öyle $[0, 1] \times M \cong W_0 \subset W_1 \subset \dots \subset W_r \cong W$ manifoldları vardır ki $W_j$, $W_{j-1}$'den $N_{j-1}$ üst sınırı üzerindeki bir kulpla elde edilir ve bütün difeomorfizmalar $M = \{0\} \times M$ üzerinde özdeşliktir. Her $W_j$'ye $W$'nin yönlendirmesini, $N_j$'ye de sınır yönlendirmesini verin. Böylece $\partial W_j = N_j - M$ olur. Yönlendirilmiş manifoldlar olarak $N_0 \cong M$ ve $N_r \cong M'$ olur. $\varphi$, $W_{j-1}$'den $W_j$'ye geçişteki $\lambda$ indeksli $h$ kulbunun yapıştırma dönüşümü olsun. @prop:hndl-trace, madde 1 gereğince $N_j$, $(N_{j-1})_\varphi$'dir. $N_{j-1}$ ve $N_j$'nin yönlendirmeleri tüpün dışında uyuşur, çünkü her ikisi de dışa doğru vektör başa alınarak $W$'den gelir.

$\lambda = 1$ için @lem:hndl-side, madde 5, $\varphi$'nin $\partial h$'nin bir parçası olarak $S^0 \times D^m$'nin yönlendirmesini ters çevirdiğini söyler. $1 \times D^m$ ve $-1 \times D^m$'nin sınır yönlendirmeleri birbirine terstir. Bu yüzden $\varphi$, $D^m$'nin yönlendirmesini bir diskte korur, ötekinde ters çevirir. O hâlde her adım yönlendirilmiş bir cerrahidir.
:::

$\lambda = 0$ durumu gereklidir: bir küre $\emptyset$ ile kobordanttır ve boş manifold üzerinde başka hiçbir yolla cerrahi yapamayız. $M$ boş değilse ve $W$ bağlantılıysa, @prop:hndl-one-zero-handle $0$ indeksini içermeyen bir zincir bulur. $M'$ de boş değilse $m + 1$ indeksi de gerekmez.

::: example ex:cobd-rp2-surgery (Bir Klein şişesini çözmenin iki yolu)
@fig:cobd-surgery (b) durumunun $\mathbb{R}P^2 \mathbin{\#} \mathbb{R}P^2$ üzerinde bir benzeri vardır. Bu yüzey, bir boyunla birleştirilmiş iki çapraz başlığı olan bir küredir.

*Boynu kesin.* $C$, boynun çevresindeki çember olsun. $C$ üzerinde, bandıyla birlikte yapılan cerrahi $\mathbb{R}P^2 \sqcup \mathbb{R}P^2$ verir. Bu, $[0, 1] \times \mathbb{R}P^2$'nin sınırıdır.

*Her iki çapraz başlıktan geçen bir çember boyunca kesin.* Klein şişesi, $(x, 0) \sim (x, 1)$ ve $(0, y) \sim (1, 1 - y)$ ile birlikte $[0, 1]^2$ dikdörtgenidir. $x = 1/2$ doğrusunun $C'$ görüntüsü, çevresinde bir $(1/2 - \varepsilon, 1/2 + \varepsilon) \times S^1$ bandı olan bir çemberdir. Yüzeyi $C'$ boyunca kesersek bir dairesel halka elde ederiz. İki disk onu bir $S^2$ küresine kapatır ve $S^2$ bir yuvarı sınırlar.

Böylece bir cerrahi ve bir yuvar, $\mathbb{R}P^2 \mathbin{\#} \mathbb{R}P^2$'nin bir sınır olduğunu yeniden gösterir. İkinci yolun 3-manifoldu, @ex:cobd-klein içindeki dolu Klein şişesidir.
:::

## Basit bağlantılı bir temsilci

Bir çember üzerinde cerrahi, çemberi bir diskle doldurur. Bu yüzden cerrahiler temel grubu küçültebilir. Bunun için 4 boyuttan başlayarak yer vardır.

::: proposition prop:cobd-simply-connected (Temel grubu yok etme) {lean="none: Mathlib has no surgery on manifolds"}
$m \geq 4$ olsun. Her kapalı yönlendirilmiş $m$-manifold, [[simply-connected-space|basit bağlantılı]] bir manifoldla yönlendirilmiş kobordanttır.
:::

::: proof
*Bağlantılı.* $M = \emptyset$ ise $S^m$'yi alın. $M$'nin iki ya da daha çok bileşeni varsa, iki bileşenin her birindeki birer nokta üzerinde $\lambda = 1$ olan yönlendirilmiş bir cerrahi bu bileşenleri birleştirir. Sonlu sayıda adımdan sonra $M$ bağlantılı olur.

*Sonlu sayıda üreteç.* @thm:mrse-cw gereğince $M$, sonlu ve bağlantılı bir CW kompleksine homotopi denktir. Bu kompleksin 1-iskeletinin temel grubu sonlu ranklı serbest bir gruptur ve kompleksin grubu üzerine örten olarak gider (@thm:svk-attach-cell, @prop:svk-higher-cells). Bu yüzden $\pi_1(M)$'yi üreten $g_1, \dots, g_r$ vardır.

*Gömülü bir çember.* Bir $\gamma \colon S^1 \to M$ ilmeği $g_1$'i temsil etsin. $m \geq 3 = 2 \cdot 1 + 1$ olduğundan ilmek, görüntüsü $C$ olan bir $c \colon S^1 \to M$ gömmesine homotoptur. Bu, @prop:trnv-discs önermesidir; ardından gelen metnin söylediği gibi, bu önermenin ispatı $3$ ya da daha büyük boyutta bir çember için de geçerlidir. Homotopi taban noktasını hareket ettirebilir. Bu yüzden $c$, onu taban noktasına bir yolla bağladıktan sonra, $g_1$'in bir eşleniğini temsil eder.

*Normal demeti aşikârdır.* $\nu_C$'yi $[0, 1]$ üzerine geri çekin. Orada aşikârdır, bu yüzden $\nu_C$, $[0, 1] \times \mathbb{R}^{m-1}$'den uçların bir $A \in \mathrm{GL}_{m-1}(\mathbb{R})$ matrisiyle yapıştırılmasıyla elde edilir. $M$ ve $S^1$ yönlendirilmiş olduğundan $\nu_C$ de yönlendirilmiştir ve $\det A > 0$ olur. Determinantı pozitif olan matrisler birbirine yollarla bağlanır. $A$'dan birim matrise giden bir yol $\nu_C$'nin bir çatısını verir. Bu yüzden @thm:tubn-tubular gereğince $\varphi(u, 0) = c(u)$ olan bir $\varphi \colon S^1 \times D^{m-1} \to M$ gömmesi vardır.

*Cerrahinin etkisi.* $M_0 = M \setminus \varphi(S^1 \times \operatorname{int} D^{m-1})$ olsun. O zaman şu geçerlidir:
$$ M_\varphi = M_0 \cup (D^2 \times S^{m-2}) \quad \text{şunun boyunca: } T = S^1 \times S^{m-2} . $$
$M \setminus C$ tümleyeni, tüpün yarıçapları boyunca $M_0$'a itilebilir. $C$'nin koboyutu $m - 1 \geq 3$ olduğundan, @prop:trnv-complement gereğince $M_0$ bağlantılıdır ve $\pi_1(M_0) \to \pi_1(M)$ bir izomorfizmadır.

$M_\varphi$ için, iki parçayı $T$'nin açık yakalarıyla büyüterek van Kampen teoremini (@thm:svk-van-kampen) kullanırız. $m - 2 \geq 2$ olduğundan $S^{m-2}$ küresi basit bağlantılıdır. Bu yüzden $D^2 \times S^{m-2}$ basit bağlantılıdır ve $\pi_1(T) = \mathbb{Z}$ grubunu $t = [S^1 \times w]$ üretir. O hâlde $\pi_1(M_\varphi)$, $\pi_1(M_0)$'ın, $t$'nin görüntüsünün ürettiği normal alt gruba bölümüdür. $\pi_1(M)$ içinde bu görüntü $g_1$'in bir eşleniğidir, çünkü $\varphi(S^1 \times w)$, $c$'ye homotoptur. O hâlde $\pi_1(M_\varphi)$, $\pi_1(M)$'nin $g_1$'in normal alt grubuna bölümüdür. Onu $g_2, \dots, g_r$'nin görüntüleri üretir. Cerrahide $\lambda = 2$'dir, bu yüzden cerrahi yönlendirilmiştir ve $M_\varphi$ bağlantılıdır. $r$ adımdan sonra grup aşikâr olur.
:::

$m = 4$ için ilk durum, $S^1 \times w$ çemberiyle birlikte $M = S^1 \times S^3$'tür. Geriye $S^1 \times D^3$ kalır ve bu, $D^2 \times S^2$ ile birlikte $D^2 \times D^3$'ün sınırını verir. Böylece bir cerrahi, $S^4$'ü $S^1 \times S^3$'ten yapar.

İspat $m \geq 4$ koşulunu iki yerde kullanır: çemberin koboyutu en az $3$ olmalıdır ve $S^{m-2}$ basit bağlantılı olmalıdır. $m = 3$ için yeni $D^2 \times S^1$ parçasının kendine ait bir temel grubu vardır ve bir cerrahi, götürdüğü kadarını getirebilir. Sonraki adım, küreler üzerinde cerrahilerle 2 boyuttaki homolojiyi yok etmek olurdu. $2q$ boyutunda böyle bir girişim orta boyutta bir engelle karşılaşır. $4k$-manifoldlar için bu engelin bir parçası Kısım 8.6'daki imzadır.

::: check chk:cobd-surgery
1. Yönlendirilmiş bir yüzeyin aynı bileşenindeki iki nokta üzerinde $\lambda = 1$ olan bir cerrahinin yönlendirilmiş olmadığını varsayın. Bu cerrahi $S^2$'den hangi yüzeyi yapar?
2. Hangi cerrahiler üç $S^2$ küresinden boş kümeye götürür? Kobordizm nasıl görünür?
3. $S^1 \times S^3$'ten $S^4$'e götüren cerrahi için @eq:cobd-surgery-euler eşitliğini kontrol edin.
:::
