---
title: "Düşük boyutlu düz manifoldlar"
source: content/G8-riemannian-geometry/10-space-forms/07-scc-flat.md
source_hash: "e4e9d246"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yüzeyler

::: proposition prop:scc-flat-surfaces (Kompakt düz yüzeyler)
Kompakt ve bağlantılı her düz yüzey, bir düz simide ya da şu Klein şişesine izometriktir:
$$ K_{a,b} = \mathbb{R}^2/\langle \alpha, \beta \rangle , \qquad \alpha(x, y) = \big(x + \tfrac{a}{2}, -y\big) , \quad \beta(x, y) = (x, y + b) , $$ {#eq:scc-klein}
burada $a, b > 0$'dır (@fig:scc-klein). Yüzey $a$ ve $b$ sayılarını belirler.
:::

::: proof
Yüzey $\mathbb{R}^2/\Gamma$ olsun ve $L$, $\Gamma$'daki ötelemelerin kafesi olsun. $\mathbb{R}^2$'nin yönü koruyan bir izometrisi ya bir ötelemedir ya da bir sabit noktası vardır. Demek ki $\Gamma$'nın yönü koruyan her elemanı $L$'dedir. Başka eleman yoksa yüzey bir düz simittir.

Varsa $\gamma \in \Gamma$ yönü değiştirsin. Koordinatları $\gamma(x, y) = (x + s, -y)$ olacak biçimde seçiyoruz. Sabit noktası yoktur, dolayısıyla $s \ne 0$'dır. Grup $L \cup L\gamma$'dır. $\gamma^2$ karesi $(2s, 0)$ ile ötelemedir. Demek ki $L$'nin $x$ ekseni boyunca ötelemeleri, $c > 0$ ile bir $(c, 0)$'ın katlarıdır ve $2s \in c\mathbb{Z}$'dir. $v = (v_1, v_2) \in L$ için $\gamma v\gamma^{-1}$'in vektörü $(v_1, -v_2)$'dir, dolayısıyla $(2v_1, 0) \in L$ ve $2v_1 \in c\mathbb{Z}$'dir.

$v\gamma$ elemanı $(x, y) \mapsto (x + s + v_1, -y + v_2)$'dir. $s + v_1 = 0$ ise sabit noktaları vardır. $(c, 0)$'ın katlarını da eklersek her $v \in L$ için $s + v_1 \notin c\mathbb{Z}$ olduğunu görürüz. $v = 0$ için bu $s \in \frac{c}{2} + c\mathbb{Z}$, sonra da her $v \in L$ için $v_1 \in c\mathbb{Z}$ verir. Demek ki $b > 0$ ile $L = \mathbb{Z}(c, 0) \oplus \mathbb{Z}(0, b)$'dir. $\gamma$'yı $L$'nin bir ötelemesiyle, $s = \frac{c}{2}$ olacak biçimde değiştirebiliriz. $a = c$ ile $\Gamma = \langle \alpha, \beta \rangle$'dır.

Tersine, $\langle\alpha, \beta\rangle$'nın elemanları $(ma, lb)$ ile ötelemeler ve $(x, y) \mapsto (x + \frac{a}{2} + ma, -y + lb)$ dönüşümleridir. $1$ dışında hiçbirinin sabit noktası yoktur. Yönü değiştiren bir elemanın bir noktayı götürdüğü en küçük uzaklık $\frac{a}{2}$'dir ve alan $\frac{ab}{2}$'dir. İkisi de eşlenik alma altında değişmez, dolayısıyla $a$ ve $b$ belirlenmiştir.
:::

::: figure fig:scc-klein {fig=g8-scc-klein width=1.0}
(a) $a = 3$, $b = 1.1$ ile $K_{a,b}$ Klein şişesi. Sol kenar bir yansımadan sonra sağ kenara, alt kenar ise üst kenara yapıştırılır. $y = 0$ ve $y = \frac{b}{2}$ doğruları $\frac{a}{2}$ uzunluğundan sonra kapanır. (b) Çift örtüsü, kenarları $a$ ve $b$ olan dikdörtgen simit. Kenarın yarısıyla kaydırma, yansımayla birlikte, iki yarının yerlerini değiştirir.
:::

::: example ex:scc-klein (Bir Klein şişesinin çift örtüsü)
$K_{a,b}$'nin $L$ kafesini $(a, 0)$ ve $(0, b)$ gerer ve $\Gamma/L$ iki elemanlıdır. Demek ki simit örtüsü hakkındaki sonucun verdiği simit, kenarları $a$ ve $b$ olan dikdörtgen simittir. Kafesinin ortogonal iki taban vektörü olmayan bir simit, örneğin altıgen simit, hiçbir düz Klein şişesini iki yapraklı olarak örtmez. Yatay doğrular, uzunluğu $\frac{a}{2}$ olan ikisi dışında, uzunluğu $a$ olan kapalı jeodezikler verir.
:::

## 3 boyut

$3$ boyutta, afin dönüşümler farkıyla, tam olarak on kompakt düz manifold vardır [@hantzschewendt1935; @conwayrossetti2003]. Altısı yönlendirilebilirdir ve holonomi grupları $1$, $\mathbb{Z}/2$, $\mathbb{Z}/3$, $\mathbb{Z}/4$, $\mathbb{Z}/6$ ve $\mathbb{Z}/2 \times \mathbb{Z}/2$'dir. Dördü yönlendirilebilir değildir. Yönlendirilebilir olanların ilk beşi için, bir kafes hücresi üzerinde bir prizma alın ve kafesi koruyan bir dönmeden sonra üstü alta yapıştırın. Eksenin yönü aynı kalır, dolayısıyla $b_1 \ge 1$'dir. Altıncısı farklıdır.

::: proposition prop:scc-hantzsche-wendt (Hantzsche-Wendt manifoldu)
$\Gamma$, $\mathbb{R}^3$'ün şu vida hareketlerinin ürettiği grup olsun:
$$ \begin{aligned} a(x, y, z) &= \big(x + \tfrac12, -y + \tfrac12, -z\big) , \\ b(x, y, z) &= \big({-x}, y + \tfrac12, -z + \tfrac12\big) , \\ c(x, y, z) &= \big({-x} + \tfrac12, -y, z + \tfrac12\big) . \end{aligned} $$ {#eq:scc-hw}
O zaman $\mathbb{R}^3/\Gamma$, birinci Betti sayısı $b_1 = 0$ olan kompakt, yönlendirilebilir bir düz manifolddur.
:::

Bu manifold **Hantzsche-Wendt manifoldu**dur (Hantzsche-Wendt manifold) (@fig:scc-hantzsche-wendt).

::: proof
$a^2(x, y, z) = (x + 1, y, z)$ hesaplarız ve aynı biçimde $b^2$ ve $c^2$, öbür birim vektörlerle $e_2$ ve $e_3$ ötelemeleridir. Demek ki $\Gamma$, $L = \mathbb{Z}^3$'ü içerir. Ayrıca $ab(x, y, z) = (-x + \frac12, -y, z - \frac12)$'dir, dolayısıyla $ab = e_3^{-1}c$'dir. Demek ki $a$, $b$, $c$'nin ikisinin her çarpımı, $L$'nin bir elemanı farkıyla, üçüncüsü ya da $1$'dir. Dönme kısımları, elemanları $\pm 1$ olan köşegen matrislerdir, dolayısıyla $L$'yi korurlar. Demek ki $\Gamma = L \cup La \cup Lb \cup Lc$'dir. $La$'nın bir elemanı $x$'i bir $s \in \frac12 + \mathbb{Z}$ ile değiştirir, dolayısıyla sabit noktası yoktur. Aynısı $y$ ile $Lb$ için ve $z$ ile $Lc$ için geçerlidir. Demek ki $\Gamma$ serbest etki eder. Ayrıktır ve bölüm uzayı bir küpün görüntüsüdür, dolayısıyla kompakttır. Bütün dönme kısımlarının determinantı $1$'dir, dolayısıyla yönlendirilebilirdir.

@thm:shom-hurewicz gereğince $H_1$, $\Gamma$'nın değişmelileştirmesidir. $\Gamma$'da $be_1b^{-1} = e_1^{-1}$'dir, dolayısıyla $H_1$'de $2[e_1] = 0$'dır. Aynı biçimde, $a$ ile eşlenik alarak, $2[e_2] = 2[e_3] = 0$'dır. $a^2 = e_1$ olduğundan $4[a] = 0$ elde ederiz, $b$ ve $c$ için de aynısını. Demek ki $H_1$'in üreteçlerinin mertebesi sonludur, $H_1$ sonludur ve $b_1 = 0$'dır.
:::

::: figure fig:scc-hantzsche-wendt {fig=g8-scc-hantzsche-wendt width=0.75}
Kafesin $0 \le x, y, z \le 1$ birim hücresinde $a$, $b$, $c$ vida hareketlerinin eksenleri. $a$'nın ekseni $y = \frac14$, $z = 0$ doğrusudur. $b$ için $x = 0$, $z = \frac14$, $c$ için $x = \frac14$, $y = 0$'dır. Her hareket, okun gösterdiği gibi, $180°$ döndürür ve eksen boyunca $\frac12$ ilerletir. Eksenlerin hiçbir ikisi kesişmez.
:::

$\mathbb{R}^3$'ün $0$ dışındaki hiçbir vektörü üç dönme kısmının hepsi altında sabit değildir. Demek ki bu manifold üzerinde $0$ dışında paralel alan yoktur ve kapalı eğrilerinin her birinin, sınır olan bir katı vardır.

## Düz simitlerin uzayı

@prop:rmet-flat-tori gereğince düz simitlerin izometri farkıyla sınıfları, kafeslerin $O(n)$ farkıyla sınıflarıdır. $2$ boyutta bu sınıflar bir resim oluşturur. $T$, alanı $1$ olan yönlendirilmiş bir düz simit olsun. Kafesini $\mathbb{C}$'de yazıyor ve $v_2$, $v_1$'in solunda olacak biçimde bir $v_1, v_2$ tabanı seçiyoruz. $z = v_2/v_1$ sayısı $\operatorname{Im} z > 0$ üst yarı düzlemindedir.

::: proposition prop:scc-flat-moduli (Noktalar olarak düz simitler)
1. Alanı $1$ olan yönlendirilmiş iki düz simit, ancak ve ancak sayıları $ps - qr = 1$ olan bazı tam sayılar için $z' = \frac{pz + q}{rz + s}$'yi sağlıyorsa, yönü koruyan bir dönüşümle izometriktir. $\operatorname{Im} z > 0$ olan her $z$ ortaya çıkar.
2. $D$, $\operatorname{Im} z > 0$, $|\operatorname{Re} z| \le \frac12$ ve $|z| \ge 1$ olan $z$'lerin kümesi olsun. Her sınıfın $D$'de bir noktası vardır. Farklı iki $z, z' \in D$ noktası, ancak ve ancak iki düşey kenar üzerinde $z' = z \pm 1$ ya da $|z| = 1$ yayı üzerinde $z' = -\frac{1}{z}$ ise aynı sınıftadır.
3. İzometri yönü değiştirebilirse $z$ ve $-\bar{z}$ de aynı simidi verir.
:::

Demek ki sınıflar, $SL(2, \mathbb{Z})$ modüler grubuna göre bölüm uzayının noktalarıdır ve $D$ onun bir temel bölgesidir (@fig:scc-moduli).

::: proof
*1.* Yönü aynı olan bir başka taban, $ps - qr = 1$ ile $v_2' = pv_2 + qv_1$, $v_1' = rv_2 + sv_1$'dir ve oranı $\frac{pz + q}{rz + s}$'dir. Yönü koruyan bir izometri, bir kafesi öbürüne götüren bir dönmeden gelir (@prop:rmet-flat-tori). Bir dönme $v_1$ ve $v_2$'yi aynı sayıyla çarpar ve $z$'yi değiştirmez. Tersine, kafes $v_1(\mathbb{Z} + \mathbb{Z}z)$'dir ve $1 = |v_1|^2\operatorname{Im} z$ alanı $|v_1|$'i belirler. Demek ki $z$, kafesi bir dönme farkıyla belirler.

*2.* $v_1$, kafesin $0$ olmayan bir en kısa vektörü olsun. Bir $v_1, v_2$ tabanına aittir (@alg:rmet-lattice). $|\operatorname{Re} z| \le \frac12$ olacak biçimde $v_2$'ye $v_1$'in bir katını ekleyin. O zaman $|z| = |v_2|/|v_1| \ge 1$'dir, dolayısıyla $z \in D$'dir.

Şimdi $z \in D$ olsun ve $m$, $l$, ikisi birden $0$ olmayan tam sayılar olsun. O zaman
$$ |m + lz|^2 = m^2 + 2ml\operatorname{Re} z + l^2|z|^2 \ge m^2 - |ml| + l^2 \ge 1 . $$ {#eq:scc-shortest}
Demek ki $\Lambda_z = \mathbb{Z} + \mathbb{Z}z$'deki en kısa uzunluk $1$'dir. $z, z' \in D$ aynı sınıftaysa bir $w \in \mathbb{C}$ için $\Lambda_{z'} = w\Lambda_z$'dir. En kısa uzunlukları karşılaştırmak $|w| = 1$, alanları karşılaştırmak $\operatorname{Im} z' = \operatorname{Im} z$ verir.

$w = \pm 1$ ise $\Lambda_z$, $z'$'yü içerir ve sanal kısımlar aynı olduğundan $z' = z + m$'dir. İkisi de $D$'dedir, dolayısıyla ya $m = 0$'dır ya da $m = \pm 1$'dir ve noktalar iki kenarın üzerindedir. $w \ne \pm 1$ ise $\Lambda_z$, uzunluğu $1$ olan $w^{-1}$ vektörünü, $\Lambda_{z'}$ ise $w$'yi içerir. Demek ki ikisinin de $l \ne 0$ olan bir $m + lz$ en kısa vektörü vardır. O zaman @eq:scc-shortest bir eşitliktir ve ilk adımı $|z| = 1$, ayrıca $|z'| = 1$ verir. Sanal kısımlar eşit olduğundan $z' = z$ ya da $z' = -\bar{z} = -\frac1z$'dir. Karşıtı, $z + 1$ ve $-\frac{1}{z}$ için 1\. maddedir.

*3.* Kafesin ayna görüntüsünün, yönü doğru olan $\bar{v}_1, -\bar{v}_2$ tabanı vardır, dolayısıyla sayısı $-\bar{z}$'dir.
:::

@eq:rmet-reduced içindeki indirgenmiş taban, $D$'nin $0 \le \operatorname{Re} z \le \frac12$ sağ yarısındaki noktayı verir. Bu yarı, yönlendirmesiz, alanı $1$ olan her simit için tek bir nokta içerir.

::: figure fig:scc-moduli {fig=g8-scc-moduli width=0.7}
$D$ bölgesi. Oklar kenarların nasıl yapıştırıldığını gösterir: $z \mapsto z + 1$ ile ve yay üzerinde $z \mapsto -\frac{1}{z}$ ile. $i$ noktası kare simit, $e^{i\pi/3}$ ise eşi $e^{2\pi i/3}$ ile birlikte altıgen simittir. $0.4 + 1.8i$ noktası Kısım 10.9'daki simittir. $D$'de çok yukarıda olan simitlerin kısa bir kapalı jeodeziği vardır. Kesikli çizgiler kenarların görüntüleridir.
:::

::: check chk:scc-flat
1. @ex:chad-flat-manifolds içindeki Klein şişesi için $a$ ve $b$'yi ve alanını bulun.
2. $D$'nin sanal eksen üzerindeki noktalarına hangi kafesler aittir?
3. Alanı $1$ olan bir düz simidin, uzunluğu $\frac12$ olan bir en kısa kapalı jeodeziği vardır. $D$'deki noktasının $\operatorname{Im} z$'sini bulun.
:::
