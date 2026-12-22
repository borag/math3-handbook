---
title: Sonuçlar
source: content/G3-curves-and-surfaces/09-local-gauss-bonnet/06-lgb-consequences.md
source_hash: "7057c9ed"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$K \le 0$ olan bir yüzeyde, yerel Gauss-Bonnet teoremindeki $K$'nin integrali sınırın kapanmasına yardım edemez. Bu kısım bu gözlemi jeodezikler hakkında iki olguya dönüştürür. Sonra holonomi teoremini tersinden okuyarak, küçük döngülerin dönüşünden bir noktadaki $K$'yi bulur.

## İki kez buluşan jeodezikler

Birim kürede iki meridyen kuzey kutbundan çıkar ve güney kutbunda yeniden buluşur. Birlikte iki köşeli bir küresel ikigeni sınırlarlar ve $n = 2$ için @thm:lgb-angle-sum onun alanını verir: iki açı eşittir, diyelim ki $\alpha$, ve $2\alpha = 0 + \iint K\,dA$ olur, yani alan $2\alpha$'dır, @sec:lgb-triangles kısmındaki gibi. $K \le 0$ olan yerde bu olamaz.

::: proposition prop:lgb-no-digon ($K \le 0$ olan yerde jeodezik ikigen yoktur)
$S$, her noktasında $K \le 0$ olan yönlendirilmiş bir yüzey olsun. O zaman $S$ üzerinde iki köşeli bir jeodezik çokgen yoktur. Yani bir $\mathbf{p}$ noktasından bir $\mathbf{q} \ne \mathbf{p}$ noktasına giden iki jeodezik yayı birlikte basit bir bölgeyi asla sınırlamaz.
:::

::: proof
$P$, dış açıları $\theta_1$ ve $\theta_2$ olan, ikisi de $(-\pi, \pi)$ içinde bulunan, iki köşeli bir jeodezik çokgen olsun. Kenarlarda $\kappa_g = 0$ olduğundan @thm:lgb-gauss-bonnet şunu verir:
$$ \iint_P K\,dA = 2\pi - \theta_1 - \theta_2 > 0 , $$
ama $P$ üzerinde $K \le 0$ olduğundan integral en çok $0$'dır.
:::

::: lean prop:lgb-no-digon
:::

@fig:lgb-digon içindeki resim bu karşıtlığı gösteriyor. Önerme, $K \le 0$ olan yerde bir noktadan çıkan iki jeodeziğin bir daha asla buluşmadığını söylemez. Silindirde, bir noktadan geçen düşey doğru ve bir helis, helis bir kez dolandıktan sonra yeniden buluşur (@exr:lgb-cylinder-geodesics). Ama iki yay basit bir bölgeyi sınırlamaz: oluşturdukları eğri silindirin çevresini dolanır.

::: figure fig:lgb-digon {fig=g3-lgb-digon width=1.0}
(a) Kürede kuzey kutbundan çıkan iki jeodezik güney kutbunda yeniden buluşur ve bir küresel ikigen sınırlar; burada $K > 0$. (b) $K < 0$ olan $z = \frac12(x^2 - y^2)$ eyerinde bir noktadan çıkan jeodezikler birbirinden uzaklaşır ve hiçbir ikisi bu noktanın yakınında yeniden buluşmaz.
:::

Aynı gerekçe, köşesiz ya da tek köşeli kapalı bir jeodezik için de işler.

::: corollary cor:lgb-no-closed-geodesic ($K \le 0$ olan yerde kapalı jeodezikler)
$S$, her noktasında $K \le 0$ olan yönlendirilmiş bir yüzey olsun. O zaman $S$'nin basit bir bölgesinin sınırı ne kapalı bir jeodeziktir ne de tek köşeli bir jeodeziktir.
:::

::: proof
Köşe yoksa @thm:lgb-gauss-bonnet $\iint_R K\,dA = 2\pi$ verir. Dış açısı $\theta \in (-\pi, \pi)$ olan tek köşe varsa $\iint_R K\,dA = 2\pi - \theta > \pi$ verir. İkisi de pozitiftir.
:::

Kapalı jeodezikler $K < 0$ olan yerde de bulunur. Katenoidin boğazı ve $x^2 + y^2 - z^2 = 1$ hiperboloidinin bel çemberi kapalı jeodeziklerdir ve iki yüzeyde de $K < 0$'dır. Sonuç, böyle bir eğrinin basit bir bölgeyi sınırlamadığını söyler: eğri boğazı dolanır ve yüzeyin bu eğrinin içinde kalan bir diski yoktur. Bölüm 10 bunu bütün yüzeyin biçimi hakkında bir ifadeye dönüştürür.

$K \le 0$ olan bir yüzeyde @thm:lgb-angle-sum ayrıca, bir jeodezik üçgenin açılarının toplamının en çok $\pi$ olduğunu söyler. Yani böyle bir yüzeyin basit bir bölgesinin içindeki geometri en çok düzlem kadar yuvarlaktır: üçgenler incedir ve bir noktadan çıkan jeodezikler yeniden bir araya gelmez.

## Küçük döngülerden eğrilik

Holonomi teoremi bir bölgenin toplam eğriliğini, bir vektörün sınırı dolaşırken dönüşüyle ölçer. Küçük bölgeler için bu, bir noktadaki eğriliği verir.

::: proposition prop:lgb-small-loop (Alan başına holonomi olarak eğrilik)
$\mathbf{p}$, yönlendirilmiş bir yüzeyin bir noktası olsun ve $R_1, R_2, \dots$, $\mathbf{p}$'yi içeren basit bölgeler olsun; öyle ki uzayda $\mathbf{p}$'den $R_n$'nin bir noktasına olan en büyük uzaklık $0$'a yakınsasın. $\Delta_n \in (-\pi, \pi]$, $R_n$'nin pozitif yönlendirilmiş sınırının holonomi açısı olsun. O zaman
$$ K(\mathbf{p}) = \lim_{n \to \infty} \frac{\Delta_n}{A(R_n)} . $$ {#eq:lgb-small-loop}
:::

::: proof
$m_n$ ve $M_n$, kompakt olan $R_n$ üzerinde $K$'nin en küçük ve en büyük değeri olsun. O zaman $m_n A(R_n) \le \iint_{R_n} K\,dA \le M_n A(R_n)$ olur ve $K$ sürekli olduğundan $m_n$ ve $M_n$, $K(\mathbf{p})$'ye yakınsar. Bölgeler $\mathbf{p}$ çevresindeki bir haritanın gitgide küçülen parçalarında yer aldığından alanlar $0$'a yakınsar. Böylece büyük $n$ için integral $(-\pi, \pi)$ içinde kalır. @thm:lgb-holonomy gereğince integral $\Delta_n$'den $2\pi$'nin bir katı kadar farklıdır ve ikisi de $(-\pi, \pi]$ içinde olduğundan eşittirler. O zaman $m_n \le \Delta_n/A(R_n) \le M_n$ olur ve limit buradan çıkar.
:::

Paralel taşıma yalnızca birinci temel forma bağlıdır, bu yüzden bu, $K$'nin içsel olduğunun bir ispatı daha olur. Eğriliğin daha yüksek boyutlarda tanımlanma yolu da budur. Riemann geometrisinde (G8) bir noktadaki eğrilik, her doğrultu düzlemi için paralel taşımanın küçük döngüler boyunca, birim alan başına dönüşüdür.

@fig:lgb-small-loop içindeki resim, @sec:lgb-holonomy kısmındaki simit üzerinde limiti gösteriyor. $(u, v)$ düzleminde üç nokta çevresindeki $\rho$ yarıçaplı çemberler için program, çemberin görüntüsü boyunca bir paralel alanın dönüşünü bulur ve alana böler. Burada $E = (2 + \cos v)^2$, $F = 0$ ve $G = 1$ olduğundan @eq:lgb-ab $a = \sin v$ ve $b = 0$ verir. @eq:lgb-frame-derivative gereğince bir paralel alan için $\psi' = -u'\sin v$ olur ve program bu denklemi çember boyunca çözer. Değerler @alg:lgb-holonomy algoritmasının değerleriyle uyuşur. $\rho \to 0$ iken oranlar, üç merkezdeki $K = \cos v/(2 + \cos v)$ değerlerine gider. Birim kürede oran her kalot için hemen $1$'dir, çünkü orada $\iint K\,dA$ alandır.

::: figure fig:lgb-small-loop {fig=g3-lgb-small-loop width=0.8}
$((2 + \cos v)\cos u, (2 + \cos v)\sin u, \sin v)$ simidinin $(u, v)$ düzleminde, $v = 0.6$, $v = 1.8$ ve $v = \pi$ noktaları çevresindeki $\rho$ yarıçaplı çemberler için holonomi açısının alana oranı. Kesikli doğrular merkezlerdeki $K$ değerleridir. Oranlar, $\rho^2$ mertebesinde bir hatayla, $\rho \to 0$ iken bu değerlere ulaşır.
:::

::: check chk:lgb-consequences
1. $K < 0$ olan bir yüzeyde bir jeodezik üçgenin açılar toplamı $\pi$ olabilir mi?
2. $x^2 + y^2 - z^2 = 1$ hiperboloidinin bel çemberi kapalı bir jeodeziktir ve hiperboloitte $K < 0$'dır. Bu neden @cor:lgb-no-closed-geodesic ile çelişmez?
3. Bir $\mathbf{p}$ noktası çevresindeki küçük bir döngü $0.01$ alanı çevreliyor ve etrafında taşınan bir vektör $-0.003$ kadar dönüyor. $K(\mathbf{p})$'yi tahmin edin.
:::
