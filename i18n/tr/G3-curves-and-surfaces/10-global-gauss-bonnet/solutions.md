---
title: Çözümler
source: content/G3-curves-and-surfaces/10-global-gauss-bonnet/solutions.md
source_hash: "4dee8fd0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ggb-triangulations
1. İkisi de öyledir. Disk kompakttır ve düzlemdeki sınırı birim çemberdir, yani köşesi olmayan tek bir basit kapalı eğridir. Kare kompakttır ve sınırı, dört pürüzsüz kenarı ve dört köşesi olan tek bir basit kapalı eğridir. Her köşenin dış açısı $\frac{\pi}{2}$'dir.
2. İşaretlerin her seçimi için köşeleri $\pm\mathbf{e}_1$, $\pm\mathbf{e}_2$, $\pm\mathbf{e}_3$ olan yüz, $S^2$'nin bir sekizde birlik bölgedeki parçasına gider, örneğin $x, y, z \ge 0$. Kenarları büyük çemberlerin dörtte biridir, her açı $\frac{\pi}{2}$'dir ve alanı $\frac{4\pi}{8} = \frac{\pi}{2}$'dir.
3. $m = 2$ olduğunda aynı sıradaki dikdörtgenlerin iki alt ayrıtı, aynı iki köşeyi birleştiren farklı ayrıtlardır. Bu ayrıtları içeren iki üçgen iki köşede de buluşur ve @exr:ggb-torus-grid alıştırmasının gösterdiği gibi koşul 2 bozulur.
:::

::: answer chk:ggb-euler-characteristic
1. $V = 5$, $E = 8$ ve $F = 5$ olur, yani $V - E + F = 2$.
2. $4$ üçgenin her biri bir yeni köşe ve üç yeni ayrıt alır ve üç üçgene dönüşür. Böylece $V = 4 + 4 = 8$, $E = 6 + 12 = 18$ ve $F = 12$ olur ve yine $V - E + F = 2$ bulunur.
3. Her yüzün $3$ ayrıtı vardır ve her ayrıt $2$ yüzde bulunur. Bu yüzden (yüz, ayrıt) çiftlerini saymak $3F = 2E$ verir. $F = \frac{2E}{3}$ değerini $V - E + F = 2$ içine koyun: o zaman $V - \frac{E}{3} = 2$ olur, yani $E = 3V - 6$ ve $F = 2V - 4$.
:::

::: answer chk:ggb-theorem
1. Köşeler kuzey kutbu ve ekvator üzerindeki dört noktadır, yani $V = 5$. Ayrıtlar dört çeyrek meridyen ve ekvatorun dört yayıdır, yani $E = 8$ ve $F = 4$. Böylece $\chi = 1$ olur. Alan $2\pi$'dir, ekvator bir jeodeziktir ve köşesi yoktur, bu yüzden @eq:ggb-gauss-bonnet-region denkleminin sol tarafı $0 + 2\pi + 0 = 2\pi = 2\pi\chi$ olur.
2. $V - E + F = 0$ olduğundan $\iint_S K\,dA = 0$ bulunur.
3. @eq:ggb-gauss-bonnet-region denkleminin solundaki üç terimin hepsi $0$'dır, bu yüzden $\chi(\mathcal{T}) = 0$ olur. Bir örnek, iki paralel çember arasındaki bir silindir şerididir.
:::

::: answer chk:ggb-consequences
1. $2\pi\chi(S) = 4\pi$ olduğundan $\chi(S) = 2$ bulunur.
2. Birim kürede $K = 1$ olduğundan teorem $-\pi + A = 2\pi \cdot 0$ verir ve $A$ alanı $\pi$ olur.
3. $\chi(S) = 2$ olduğunda toplam eğrilik $4\pi > 0$ olur ve pozitif bir toplam $K$'nin negatif değerlerini gerektirmez. Akıl yürütme, toplamın $\le 0$ olmasının ve $K > 0$ olan bir noktanın $K < 0$ olan bir noktayı zorunlu kıldığını kullanır. Yuvarlak kürede her yerde $K > 0$ olur.
:::

::: answer chk:ggb-genus
1. $2\pi\chi = -12\pi$ olduğundan $\chi = -6 = 2 - 2g$ ve $g = 4$ bulunur.
2. Küre, $P_3$ bölgesi ile üç kalotun birleşimidir. Bunlar üç pürüzsüz sınır çemberinde buluşur ve her kalot $\chi = 1$ olan basit bir bölgedir. Böylece @lem:ggb-gluing, $2 = \chi(P_3) + 3$ verir ve $\chi(P_3) = -1$ olur.
3. Önerme her yerde $K > 0$ olduğunu varsayar. Simitte $K < 0$ olan noktalar vardır ve @prop:ggb-torus-total gereğince simit küreye difeomorf değildir.
:::

::: answer chk:ggb-poincare-hopf
1. $(\cos t, \sin t)$ boyunca $(y, x)$ alanı $(\sin t, \cos t) = \big( \cos(\frac{\pi}{2} - t), \sin(\frac{\pi}{2} - t) \big)$ olur. Açısı $\frac{\pi}{2} - t$, $2\pi$ azalır, yani indeks $-1$'dir. $(-y, -x)$ alanının açısı $\frac{3\pi}{2} - t$'dir ve indeksi de $-1$'dir.
2. İndekslerin toplamı $\chi = 2 - 2 \cdot 2 = -2$ olur, bu yüzden iki sıfır vardır.
3. İspat, sıfırı olmayan bir alanın $\chi(S) = 0$ verdiğini gösterir. Simitte $\chi = 0$ olduğundan çelişki yoktur ve @ex:ggb-torus-field simit üzerinde sıfırı olmayan bir alan verir.
:::

::: answer chk:ggb-discrete
1. Sekizyüzlünün bir köşesinde $\frac{\pi}{3}$'lük dört açı buluşur, bu yüzden eksiklik $2\pi - \frac{4\pi}{3} = \frac{2\pi}{3}$ ve $6 \cdot \frac{2\pi}{3} = 4\pi$ olur. Onikiyüzlünün bir köşesinde $\frac{3\pi}{5}$'lik üç açı buluşur, bu yüzden eksiklik $2\pi - \frac{9\pi}{5} = \frac{\pi}{5}$ ve $20 \cdot \frac{\pi}{5} = 4\pi$ olur.
2. Her eksiklik $2\pi - 6 \cdot \frac{\pi}{3} = 0$'dır, bu yüzden $2\pi\chi = 0$ ve $\chi = 0$ olur.
3. Katı cisim, $g$ birim sütunu çıkarılmış $[0, 3] \times [0, 2g + 1] \times [0, 1]$ kutusudur ve kalınlığı $1$'dir. Bu yüzden kutudaki tam sayı kafesinin her noktası üst ya da alt yüzdedir ve o yüzün bir birim karesinin köşesidir. Kutuda böyle $4 \cdot (2g + 2) \cdot 2 = 16(g + 1)$ nokta vardır.
:::

## Alıştırmalar

::: solution exr:ggb-polyhedra-chi
1. Küpte $V = 8$, $E = 12$, $F = 6$ olur, yani $V - E + F = 2$.
2. Sekizyüzlüde $V = 6$, $E = 12$, $F = 8$ olur, yani $V - E + F = 2$.
3. Üçgen tabanlı prizmada $V = 6$, $E = 9$, $F = 5$ olur. $n$-genli prizmada $2n$ köşe, üstte $n$, altta $n$ ve düşey olarak $n$ ayrıt, üst ve alt yüzle birlikte $n$ yan yüz vardır. Böylece $V - E + F = 2n - 3n + (n + 2) = 2$ olur.

Köşegenler $6$ ayrıt ekler ve her biri bir yüzü ikiye böler, bu yüzden $V = 8$, $E = 18$, $F = 12$ olur ve yine $V - E + F = 2$ bulunur.
:::

::: solution exr:ggb-ellipsoid
1. $(x, y, z) \mapsto (x/a, y/b, z/c)$ doğrusal dönüşümü, $S$'yi birim küreye gönderen, $\mathbb{R}^3$'ün bir difeomorfizmasıdır. Bu yüzden @thm:ggb-chi-invariant gereğince $\chi(S) = 2$ olur ve @thm:ggb-gauss-bonnet, $\iint_S K\,dA = 4\pi$ verir.
2. $S$'nin $(x, y, z)$ noktasındaki normali $(2x/a^2, 2y/b^2, 2z/c^2)$ gradyanına paraleldir. $z = 0$ üzerinde üçüncü bileşeni $0$'dır, bu yüzden $\mathbf{N}$, $z = 0$ düzleminde yer alır. $\boldsymbol{\gamma}$ birim hızlı olsun. O zaman $\boldsymbol{\gamma}'$ ve $\boldsymbol{\gamma}''$ düzlemde yer alır ve $\boldsymbol{\gamma}'' \perp \boldsymbol{\gamma}'$ olur. Düzlemde $\boldsymbol{\gamma}'$'ya dik vektörler bir doğru oluşturur ve $\mathbf{N}$ bu doğru üzerindedir. Yani $\boldsymbol{\gamma}''$, $\mathbf{N}$'ye paraleldir, teğet kısmı $\mathbf{0}$'dır ve $\boldsymbol{\gamma}$ bir jeodeziktir (@def:geo-geodesic).
3. $z \mapsto -z$ yansıması $S$'yi kendine gönderir ve bir izometridir, bu yüzden $K$'yi ve alanı korur. İki yarının yerini değiştirir, bu yüzden her yarının değeri $\frac{4\pi}{2} = 2\pi$ olur. Aynı şekilde üç koordinat düzlemindeki yansımalar sekiz sekizde birlik parçayı birbirine gönderir, bu yüzden her birinin değeri $\frac{4\pi}{8} = \frac{\pi}{2}$ olur.

Gauss-Bonnet aynı değerleri verir. Yarı, tek bir jeodezik sınır eğrisi olan ve köşesi olmayan basit bir bölgedir, bu yüzden $\iint K\,dA = 2\pi$ olur. Sekizde birlik parça, 2. maddeye göre kenarları jeodezik olan bir üçgendir. $(a, 0, 0)$ noktasında teğet düzlem $x = a$'dır ve iki kenarın teğetleri $\mathbf{e}_2$ ve $\mathbf{e}_3$'tür, bu yüzden açı $\frac{\pi}{2}$'dir. Diğer iki köşede de aynısı geçerlidir. Böylece $\iint K\,dA = 2\pi - 3 \cdot \frac{\pi}{2} = \frac{\pi}{2}$ olur.
:::

::: solution exr:ggb-saddle-index
1. $\boldsymbol{\beta}(t) = (\cos t, \sin t)$ boyunca alan $(\cos t, -\sin t) = (\cos(-t), \sin(-t))$ olur. $-t$ açısı $2\pi$ azalır, yani indeks $-1$'dir.
2. $x^2 - y^2$ fonksiyonunun gradyanı $(2x, -2y) = 2(x, -y)$'dir. Pozitif bir çarpan açıyı değiştirmez, bu yüzden 1. maddeye göre indeks $-1$'dir. $xy$ fonksiyonunun gradyanı $(y, x)$'tir. $\boldsymbol{\beta}$ boyunca $(\sin t, \cos t)$ olur ve açısı $\frac{\pi}{2} - t$'dir, yani indeks $-1$'dir.
3. $x^2 + y^2$ fonksiyonunun gradyanı $2(x, y)$'dir, açısı $t$'dir, yani indeks $1$'dir. $-x^2 - y^2$ fonksiyonunun gradyanı $-2(x, y)$'dir, açısı $t + \pi$'dir, yani indeks yine $1$'dir. Bir maksimumun ve bir minimumun indeksi aynıdır.
:::

::: solution exr:ggb-torus-grid
1. Karenin ızgara noktaları simit üzerinde $mn$ köşe verir, çünkü sağ kenardaki noktalar sol kenardakilerle, üst kenardakiler de alt kenardakilerle aynıdır. Her küçük kare alt ayrıtını ve sol ayrıtını katar, bu yüzden $E = 2mn$ ve $F = mn$ olur. Böylece $V - E + F = 0$ bulunur.
2. Köşegenler $mn$ ayrıt ekler ve her kareyi ikiye böler, bu yüzden $V = mn$, $E = 3mn$, $F = 2mn$ olur ve yine $V - E + F = 0$ bulunur.
3. Önce, koşul 2 aynı iki $\mathbf{p}$ ve $\mathbf{q}$ köşesini birleştiren iki farklı $e \ne e'$ ayrıtına izin vermez. İzin verdiğini varsayın. $T$, $e$'yi ve $T'$, $e'$'yi içersin. Bir üçgenin köşe çiftlerinin her biri için tek bir ayrıtı vardır, bu yüzden $T \ne T'$ olur. $T \cap T'$ kümesi $\mathbf{p}$ ve $\mathbf{q}$'yu içerir, bu yüzden koşul 2'ye göre uçları $\mathbf{p}$ ve $\mathbf{q}$ olan, her ikisine de ait tek bir ayrıttır. $T$ içinde bu ayrıt $e$, $T'$ içinde $e'$'dür, yani $e = e'$ olur ve bu bir çelişkidir.

$m = 2$ için $[0, \pi] \times [v_j, v_{j+1}]$ dikdörtgeninin alt ayrıtı ile $[\pi, 2\pi] \times [v_j, v_{j+1}]$ dikdörtgeninin alt ayrıtı, $(0, v_j)$ ve $(\pi, v_j)$ noktalarının görüntülerini birleştirir. Bunlar farklı ayrıtlardır, bu yüzden koşul 2 bozulur. $n = 2$ durumu sol ayrıtlarla aynıdır.

Şimdi $m, n \ge 3$ olsun. Dikdörtgen sütunlarını $i \in \mathbb{Z}_m$ ile numaralayın. $i$ sütununun $i$ ve $i + 1$ düşey doğruları vardır ve $m \ge 3$ olduğundan iki farklı sütunun en çok bir ortak düşey doğrusu olur. Aynısı satırlar için de geçerlidir. Bu yüzden buluşan iki dikdörtgen, $3 \times 3$ ızgara noktası olan $2 \times 2$ dikdörtgenlik bir blokta yer alır. $m, n \ge 3$ olduğundan bu $9$ ızgara noktası simitte $9$ farklı noktaya gider ve harita bloğu görüntüsü üzerine birebir gönderir. Düzlemde bloğun üçgenleri koşul 2'yi sağlar, bu yüzden görüntüleri de sağlar. Her ayrıt, her iki yanında birer tane olmak üzere iki üçgende bulunur ve bu da koşul 3'tür.
:::

::: solution exr:ggb-genus-two-total
1. @prop:ggb-genus-chi gereğince $\chi(S) = 2 - 2 \cdot 2 = -2$ olur, yani $\iint_S K\,dA = -4\pi$.
2. @thm:gcv-compact-elliptic gereğince $S$'nin $K > 0$ olan bir noktası vardır. $K$ sürekli olduğundan bu noktanın çevresindeki küçük bir diskte $K > 0$ olur, bu yüzden $A > 0$'dır. $K = 0$ olan küme integrale bir şey katmaz, bu yüzden $A + B = -4\pi$ ve $B = -4\pi - A$ olur.
3. $A \ge 4\pi$ ile $B \le -4\pi - 4\pi = -8\pi$ bulunur. $g$ cinsi için $A + B = 4\pi(1 - g)$ olur, bu yüzden $B = 4\pi(1 - g) - A \le -4\pi g$ olur. Dönel simitte $B = -4\pi$ olur (@exr:ggb-negative-genus), bu yüzden sınır $g = 1$ için keskindir.
:::

::: solution exr:ggb-hemisphere-geodesic
Birim kürede $K = 1$ olduğundan $\iint_R K\,dA$, $R$'nin alanıdır. Aşağıdaki her bölge basit bir bölgedir, yani $\chi = 1$'dir ve kenarları büyük çember yaylarıdır, yani bu kenarlarda $\kappa_g = 0$'dır.

1. Alan $2\pi$'dir ve ekvatorun köşesi yoktur, bu yüzden @eq:ggb-gauss-bonnet-region denkleminin sol tarafı $2\pi = 2\pi \cdot 1$ olur.
2. Her köşede iki kenar dik açıyla buluşur, bu yüzden her dış açı $\frac{\pi}{2}$'dir ve alan $2\pi - \frac{3\pi}{2} = \frac{\pi}{2}$ olur.
3. Küresel ikigenin iki köşesi, yani kutupları vardır. Her birinin açısı $\varphi$ ve dış açısı $\pi - \varphi$'dir. Böylece alan $2\pi - 2(\pi - \varphi) = 2\varphi$ olur. $\varphi = \pi$ için bu, yarım küredir.
4. Dış açılar $\frac{\pi}{2}$, $\frac{2\pi}{3}$ ve $\frac{2\pi}{3}$'tür, bu yüzden alan $2\pi - \frac{11\pi}{6} = \frac{\pi}{6}$ olur. Bu, @thm:lgb-girard teoreminin dediği gibi açıların toplamından $\pi$ çıkarılmış hâlidir.
:::

::: solution exr:ggb-euler-from-descartes
1. $k$ kenarlı dışbükey bir düzlem çokgeninin açılar toplamı $(k - 2)\pi$'dir. $f$ yüzünün $k_f$ kenarı olsun. Her ayrıt iki yüzde bulunur, bu yüzden $\sum_f k_f = 2E$ olur ve bütün yüz açılarının toplamı $\sum_f (k_f - 2)\pi = 2\pi E - 2\pi F$ olur.
2. Yüz açılarının toplamı, köşeler üzerinden her köşedeki açıların toplamıdır. Bu yüzden eksikliklerin toplamı $\sum_v (2\pi - \text{şu köşedeki açılar: } v) = 2\pi V - 2\pi(E - F)$ olur. Descartes teoremi bunun $4\pi$ olduğunu söyler, yani $V - E + F = 2$.
3. Küpün bir köşesinde üç dik açı buluşur, bu yüzden eksiklik $2\pi - \frac{3\pi}{2} = \frac{\pi}{2}$ ve $8 \cdot \frac{\pi}{2} = 4\pi$ olur. Sekizyüzlünün bir köşesinde $\frac{\pi}{3}$'lük dört açı buluşur, bu yüzden eksiklik $\frac{2\pi}{3}$ ve $6 \cdot \frac{2\pi}{3} = 4\pi$ olur.
:::

::: solution exr:ggb-negative-genus
1. @prop:ggb-genus-chi gereğince $\iint_S K\,dA = 4\pi(1 - g) \le 0$ olur. @thm:gcv-compact-elliptic gereğince bir noktada $K > 0$ olur, dolayısıyla çevresindeki küçük bir diskte de olur. Her yerde $K \ge 0$ olsaydı integral $> 0$ olurdu. Bu yüzden bir noktada $K < 0$ olur.
2. 1\. maddeye göre cins $0$'dır ve @thm:ggb-classification gereğince yüzey küreye difeomorftur.
3. $\mathbf{x}(u, v) = \big( (a + r\cos v)\cos u, \ (a + r\cos v)\sin u, \ r\sin v \big)$ için eğrilik $K = \dfrac{\cos v}{r(a + r\cos v)}$ ve $dA = r(a + r\cos v)\,du\,dv$ olur. $a + r\cos v > 0$ olduğundan $K < 0$ ancak ve ancak $\cos v < 0$, yani $\frac{\pi}{2} < v < \frac{3\pi}{2}$ ise geçerlidir. Bu, simidin eksene bakan yarısıdır. Alanı şudur:
$$ \int_0^{2\pi} \int_{\pi/2}^{3\pi/2} r(a + r\cos v)\,dv\,du = 2\pi r(\pi a - 2r) . $$
Bu küme üzerinde $K\,dA = \cos v\,du\,dv$ olur, bu yüzden $\iint_{K < 0} K\,dA = 2\pi \cdot (-2) = -4\pi$ bulunur.
:::

::: solution exr:ggb-refinement
İpucu. Barisentrik altbölüntüde her eski ayrıt $2$ ayrıta dönüşür ve her üçgenin içinde $6$ yeni ayrıt oluşur, yani $V' = V + E + F$, $E' = 2E + 6F$, $F' = 6F$ olur. Orta nokta altbölüntüsünde $V' = V + E$, $E' = 2E + 3F$, $F' = 4F$ olur. 3. madde için her üçgende 1. hareketi yapın, sonra her eski ayrıtın orta noktasında 2. ya da 3. hareketi yapın. Hareketler bir ayrıtın hiçbir parçasını kaldırmaz ve bir $T$ üçgeninin içindeki ilk hareket, $T$ içinde uzanan ve $T$'nin bir köşesine giden bir ayrıt ekler. O köşenin yakınında orta nokta altbölüntüsünde böyle bir ayrıt yoktur.
:::

::: solution exr:ggb-closed-geodesics-sharp
İpucu. 1. maddede düşey doğru parçasının üzerindeki kısım silindirin bir parçasıdır ve paralelleri silindirdeki gibi jeodeziklerdir. Orada $K = 0$ olur, bu yüzden $K > 0$ varsayımı bozulur. 2. maddede $z = 0$ ve $y = 0$ düzlemlerindeki elipsler $(\pm a, 0, 0)$ noktalarında buluşur ve böyle devam eder. 3. maddede dış ve iç ekvatorları, yani $v = 0$ ve $v = \pi$ çemberlerini alın. Bunlar @exr:ggb-ellipsoid alıştırmasındaki akıl yürütmeyle jeodeziklerdir. İspat, kapalı bir jeodeziğin $S$'yi her biri için $\iint K\,dA = 2\pi$ olan iki basit bölgeye ayırdığını kullanır. Simitte iki ekvatordan hiçbiri onu iki parçaya ayırmaz.
:::

::: solution exr:ggb-index-power
İpucu. $z = \rho e^{it}$ çemberinde $z^n$ alanı $\rho^n e^{int}$ olur ve açısı $nt$'dir. Basit bir $a$ kökünün yakınında $f(z) = f'(a)(z - a) + O(\lvert z - a \rvert^2)$ ve $f'(a) \ne 0$ olur, bu yüzden küçük çember, küçük bir hata farkıyla $f'(a)(z - a)$ alanını görür (@prop:li-winding-rules). Büyük bir çemberde $f(z) = c z^n (1 + o(1))$ olur. $f$'nin kökü yoksa, $K = 0$ ile @lem:ggb-index-region lemmasındaki gibi Green teoremi gereğince her çemberdeki dolanım sayısı, küçük bir çemberdeki dolanım sayısına eşittir ve bu da $0$'dır.
:::

::: solution exr:ggb-genus-from-gb
İpucu. Simit, $k$ pürüzsüz çember boyunca $k$ kalota yapıştırılmış $T_k$'dır ve her kalotta $\chi = 1$'dir, bu yüzden $0 = \chi(T_k) + k$ olur. Bir difeomorfizma bir üçgenlemeyi aynı sayılara sahip bir üçgenlemeye gönderir, bu yüzden 2. maddedeki parçaların $\chi = -1$ ve $\chi = -2$ değerleri vardır. Onları birer birer yapıştırın: $2(-1) + (g - 2)(-2) = 2 - 2g$. Sonra $\iint K\,dA = 2\pi(2 - 2g)$ olur.
:::

::: solution exr:ggb-bonnet1848
Kaynak: [@bonnet1848]. Basit bir bölge için @eq:lgb-gauss-bonnet, $\int_C \kappa_g\,ds + \iint_R K\,dA + \sum \theta_l = 2\pi$ biçimindedir ve her köşe dış açısını ekler. Jeodezik bir üçgende $\kappa_g = 0$ ve $\theta_l = \pi - \alpha_l$ olur, bu da $\alpha_1 + \alpha_2 + \alpha_3 = \pi + \iint_R K\,dA$ verir. Bir şerit ve kompakt bir yüzey için sağ taraf $2\pi\chi$ olur, yani sırasıyla $0$ ve $2\pi\chi(S)$, @thm:ggb-gauss-bonnet-region teoremindeki gibi.
:::

::: solution exr:ggb-poincare1885
Kaynak: [@poincare1885]. $(x, y)$ ve $(-x, -y)$ alanları, $t$ ve $t + \pi$ açılarıyla düğümlerdir. $(x - y, x + y)$ alanı birim çember boyunca $\sqrt{2}\big( \cos(t + \frac{\pi}{4}), \sin(t + \frac{\pi}{4}) \big)$ olur ve indeksi $1$ olan bir odaktır. $(x, -y)$ alanı indeksi $-1$ olan bir eyerdir (@exr:ggb-saddle-index). Böylece @thm:ggb-poincare-hopf ve @prop:ggb-genus-chi, $N + F - C = \chi(S) = 2 - 2p$ verir. Yan yatmış simitte yükseklik fonksiyonunun bir maksimumu, bir minimumu ve iç ekvator üzerinde iki eyeri vardır ve $2 - 2 = 0$ olur.
:::

::: solution exr:ggb-hopf1927
Kaynak: [@hopf1927]. Burada $\mathbf{w}(\mathbf{x}) \cdot \mathbf{x} = -x_2 x_1 + x_1 x_2 - x_4 x_3 + x_3 x_4 = 0$ ve $\lvert \mathbf{w}(\mathbf{x}) \rvert = \lvert \mathbf{x} \rvert = 1$ olur, yani $\mathbf{w}$ teğettir ve sıfırı yoktur. Hopf teoremi Euler karakteristiğinin $0$ olduğunu verir. Çemberde $(-x_2, x_1)$ alın. Fikir koordinatların çiftler hâlinde olmasını ister, $S^2$'de ise üç koordinat vardır. Boyutu $n$ tek sayı olan kürede $n + 1$ koordinat, yani çift sayıda koordinat vardır, bu yüzden aynı alan işe yarar ve $1 + (-1)^n = 0$ uyuşur. Çift $n$ için Euler karakteristiği $2 \ne 0$'dır, bu yüzden her teğet alanın bir sıfırı vardır.
:::

::: solution exr:ggb-rado1925
Kaynak: [@rado1925]. @exr:ggb-torus-grid alıştırmasındaki akıl yürütmeyle iki köşe en çok bir ayrıtla birleştirilir, bu yüzden $E \le V(V - 1)/2$ olur. $3F = 2E$ ve $V - E + F = \chi$ eşitliklerinden $V - \frac{E}{3} = \chi$ bulunur, yani $E = 3(V - \chi)$. O zaman $6(V - \chi) \le V(V - 1)$, yani $V^2 - 7V + 6\chi \ge 0$ olur. Küre için bu $(V - 3)(V - 4) \ge 0$ olur ve $V = 3$ mümkün değildir, çünkü $F = 2$ üçgenin aynı üç köşesi olurdu ve koşul 2'nin istediği gibi buluşamazlardı. Böylece $V \ge 4$ olur ve dörtyüzlünün $4$ köşesi vardır. Simit için $V(V - 7) \ge 0$, yani $V \ge 7$ olur ve @fig:ggb-seven-vertex içindeki resimde gösterilen yedi köşeli simidin $7$ köşesi vardır.
:::

::: solution exr:ggb-mesh-compute
1. Program, @sec:ggb-discrete kısmındaki tabloyu yazdırır. Toplamlar $12.566370614359$, $0.000000000000$, $-12.566370614359$ ve $-25.132741228718$'dir.
2. `Slab(2)` köşeleri, uzunluğu en çok $0.1$ olan rastgele vektörlerle kaydırıldığında bazı eksiklikler yaklaşık $0.46$'ya kadar değişir. $V$, $E$ ve $F$ sayıları değişmez ve toplam yazdırılan bütün basamaklarda $-12.566370614359 = -4\pi$ olur, çünkü @thm:ggb-discrete-gauss-bonnet ispatı yalnızca sayıları ve üçgenlerin açı toplamlarını kullanır.
3. Bir üçgen çıkarılınca `Slab(0)` için $V = 16$, $E = 42$, $F = 27$ olur, yani $V - E + F = 1$ ve eksikliklerin toplamı $5\pi$ olur. Çıkarılan üçgenin açıları toplamda $\pi$ eder ve artık üç köşesinde sayılmazlar, bu yüzden toplam $4\pi$'den $\pi$ kadar artar. Ağ artık kapalı değildir ve @thm:ggb-discrete-gauss-bonnet uygulanmaz. Sınırdaki üç köşenin her birinde doğru nicelik, köşedeki dönmeyle birlikte @eq:ggb-gauss-bonnet-region eşitliğindeki gibi $\pi$ eksi açılardır. Bu üç terimle toplam $5\pi - 3\pi = 2\pi = 2\pi \cdot 1$ olur.
:::

::: solution exr:ggb-lean
$3F = 2E$ ve $V - E + F = 0$ eşitliklerinden $3V - 3E + 2E = 0$, yani $E = 3V$ bulunur ve `omega` bunu bulur. Sonra $6V \le V(V - 1)$ olur, yani $V(V - 7) \ge 0$ ve $V > 0$ olduğundan $V \ge 7$ çıkar. `nlinarith` taktiği bunu bulur.

```lean
example (V E F : ℤ) (hV : 0 < V) (hF : 3 * F = 2 * E) (hχ : V - E + F = 0)
    (hK : 2 * E ≤ V * (V - 1)) : E = 3 * V ∧ 7 ≤ V := by
  have hE : E = 3 * V := by omega
  refine ⟨hE, ?_⟩
  subst hE
  nlinarith
```
:::
