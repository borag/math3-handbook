---
title: Alıştırmalar
source: content/D2-combinatorics/08-labelled-structures/exercises.md
source_hash: "86f3b5a3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:lbl-small-egf {level=1}
1. Büyüklüğü en az 2 olan kavanozların ve çift uzunluklu devirli permütasyonların üstel üreteç fonksiyonlarını bulun.
2. $[n]$ kümesinden $[m]$ kümesine giden fonksiyonların $\operatorname{SEQ}_m(\mathcal{U})$ sınıfını oluşturduğunu gösterin ve serilerinin $\exp(mx)$ olduğunu çıkarın.
3. Hangi etiketli sınıfın serisi $x \exp x$'tir? Bu sınıfın $n$ büyüklüğündeki nesnelerini sayın.
:::

::: exercise exr:lbl-involutions-small {level=1 lean=true}
1. $[4]$ kümesinin 10 involüsyonunu, 2-devirlerinin sayısına göre gruplayarak listeleyin.
2. @eq:lbl-involutions içindeki toplamla $n \le 6$ için $t_n$ değerlerini hesaplayın ve @prop:lbl-involutions içindeki indirgeme bağıntısını kontrol edin.
:::

::: lean exr:lbl-involutions-small
:::

::: exercise exr:lbl-connected-small {level=1 compute=true}
1. $[3]$ üzerindeki 4 bağlantılı çizgeyi çizin.
2. @fig:lbl-opening içindeki altı biçimin her biri için simetri sayısı $s$'yi bulun ve $24/s$ değerinin onun etiketli çizge sayısı olduğunu kontrol edin.
3. `examples/D2/labelled` içindeki `ConnectedGraphs` fonksiyonunu $n = 12$'ye kadar çalıştırın ve $n = 10$ ile $n = 12$ için bağlantılı çizgelerin bütün çizgeler içindeki payını hesaplayın.
:::

::: exercise exr:lbl-cycles-three {level=2}
$a_n$, $[n]$ kümesinin bütün devirlerinin uzunluğu en çok 3 olan permütasyonlarının sayısı olsun.

1. $A' = (1 + x + x^2) A$ olduğunu gösterin ve $a_{n+1} = a_n + n \, a_{n-1} + n (n - 1) \, a_{n-2}$ bağıntısını çıkarın.
2. $n \le 7$ için $a_n$ değerlerini hesaplayın.
3. $[5]$ kümesinin 4 ya da 5 uzunluğunda bir devri olan permütasyonlarını sayarak $a_5$ değerini kontrol edin.
:::

::: exercise exr:lbl-blocks-two-three {level=2 compute=true}
1. $[n]$ kümesinin 2 ve 3 elemanlı bloklara bölüntülerinin serisini yazın.
2. Seriden $n \le 9$ için bu bölüntülerin sayısını hesaplayın.
3. $2 + 2 + 2$ ve $3 + 3$ tiplerinin her birindeki bölüntüleri sayarak $n = 6$ için değeri kontrol edin.
:::

::: exercise exr:lbl-no-fixed-maps {level=2 lean=true}
1. $[n]$ kümesinin sabit noktası olmayan dönüşümlerini doğrudan sayın.
2. @thm:lbl-mappings içinde 1 uzunluklu devirleri çıkararak bunların serisinin $\exp(-T(x))/(1 - T(x))$ olduğunu gösterin.
3. Bu serinin $n \le 3$ için katsayılarını kontrol edin.
:::

::: lean exr:lbl-no-fixed-maps
:::

::: exercise exr:lbl-zigzag-eight {level=2 compute=true}
1. Boustrophedon üçgenini 8. satıra kadar elle yazın ve $n \le 9$ için $E_n$ değerlerini okuyun.
2. @eq:lbl-zigzag-recurrence ile $E_8 = 1385$ olduğunu kontrol edin.
3. `examples/D2/labelled` içindeki `Boustrophedon` fonksiyonunu $n = 20$'ye kadar çalıştırın. $E_n/n!$ değerini $2 (2/\pi)^{n+1}$ ile karşılaştırın ve gördüğünüzü anlatın.
:::

::: exercise exr:lbl-fubini {level=2}
$a_n$, $[n]$ kümesinin sıralı küme bölüntülerinin sayısı olsun; bunların serisi @eq:lbl-fubini eşitliğindedir.

1. Seriden ve ilk bloğun seçimiyle, $n \ge 1$ için $a_n = \sum_{k=1}^{n} \binom{n}{k} a_{n-k}$ olduğunu gösterin.
2. $n \le 6$ için $a_n$ değerlerini hesaplayın.
3. $a_n = \sum_k k! \, S(n, k)$ olduğunu gösterin.
:::

::: exercise exr:lbl-rooted-forests {level=2 lean=true}
1. $[2]$ ve $[3]$ üzerindeki köklü ormanları listeleyin ve bunların $(n + 1)^{n-1}$ tane olduğunu kontrol edin.
2. $[n]$ üzerindeki köklü ormanlardan, $[n + 1]$ üzerindeki, kökü $n + 1$ olan köklü ağaçlara giden eşlemeyi tanımlayın ve $[n + 1]$ üzerindeki, kökü herhangi bir köşe olan köklü ağaçların sayısının neden bunların sayısının $n + 1$ katı olduğunu açıklayın.
:::

::: exercise exr:lbl-even-cycles {level=2}
$b_n$, $[n]$ kümesinin bütün devirlerinin uzunluğu çift olan permütasyonlarının sayısı olsun.

1. Bunların $B$ serisinin $(1 - x^2) B' = x B$ ve $B^2 = 1/(1 - x^2)$ eşitliklerini sağladığını gösterin.
2. $b_{2m} = \bigl( 1 \cdot 3 \cdots (2m - 1) \bigr)^2$ olduğunu ve tek $n$ için $b_n = 0$ olduğunu çıkarın.
3. @eq:lbl-odd-cycles ile karşılaştırın: çift $n$ için bütün devirlerinin uzunluğu çift olan permütasyonlar ile bütün devirlerinin uzunluğu tek sayı olan permütasyonlar eşit sayıdadır. Bunu $n = 4$ için listeleyerek kontrol edin.
:::

::: exercise exr:lbl-exp-formula-proof {level=3}
@thm:lbl-exponential-formula teoreminin 1. ve 3. maddelerini @thm:lbl-set-cycle kullanmadan, iki adımda ispatlayın.

1. @eq:lbl-exp-recurrence bağıntısını, $n$ etiketini taşıyan parçaya bakarak ispatlayın.
2. $\exp C(x)$ serisinin sabit teriminin 1 olduğunu ve aynı indirgeme bağıntısını sağladığını gösterin ve $G = \exp C$ olduğunu çıkarın.
3. Bağıntıyı kullanarak, her $n$ için $g_n = 1$ olduğunda bağlantılı nesnelerin serisini hesaplayın ve bu nesnelere ad verin.
:::

::: exercise exr:lbl-dobinski-polynomial {level=3}
$B_n(u) = \sum_k S(n, k) \, u^k$ olsun; böylece $B_n(1) = B_n$ olur.

1. @thm:lbl-dobinski ispatını uyarlayarak her gerçek $u > 0$ için $B_n(u) = e^{-u} \sum_{m \ge 0} m^n u^m/m!$ olduğunu gösterin.
2. Formülü, $B_2(u) = u + u^2$ olan $n = 2$ için kontrol edin.
3. $\exp(u (\exp x - 1))$ fonksiyonunun $x$'e göre türevini kullanarak $B_{n+1}(u) = u \sum_{k} \binom{n}{k} B_k(u)$ olduğunu gösterin.
:::

::: exercise exr:lbl-connected-mappings {level=3 compute=true}
$c_n$, $[n]$ kümesinin bağlantılı dönüşümlerinin sayısı olsun.

1. $g_n = n^n$ ile @eq:lbl-exp-recurrence bağıntısını kullanarak $n \le 5$ için $c_n$ değerlerini hesaplayın.
2. $n \le 8$ için $c_n = \sum_{k=1}^{n} \frac{n!}{(n - k)!} \, n^{n-k-1}$ eşitliğini sayısal olarak kontrol edin. $k$'li terimi, devirli noktaların sayısı $k$ ile açıklayın.
3. $n = 10, 20, 40$ için $c_n/n^n$ payını hesaplayın ve $\sqrt{\pi/(2n)}$ ile karşılaştırın.
:::

::: exercise exr:lbl-mean-cycles {level=3}
1. @thm:lbl-stirling-bgf ve @thm:smb-mean-variance kullanarak $[n]$ kümesinin bir permütasyonunun ortalama olarak $H_n = 1 + \frac12 + \dots + \frac1n$ devri olduğunu gösterin.
2. Aynı yolla devir sayısının varyansının $H_n - \sum_{k=1}^{n} 1/k^2$ olduğunu gösterin.
3. Beklenen değerin doğrusallığıyla, her $k \le n$ için $k$ uzunluklu devirlerin ortalama sayısının $1/k$ olduğunu gösterin ve 1. maddeyi yeniden çıkarın.
:::

::: exercise exr:lbl-andre {level=4 source=andre1879}
D. André'nin alterne permütasyonların serisini bulduğu [@andre1879] çalışmasını okuyun.

1. Notta seri için verilen denklemi bulun ve @thm:lbl-andre ispatıyla karşılaştırın.
2. $[n]$ üzerinde azalan ikili ağaç, etiketleri kökten başlayan her yol boyunca azalan bir ikili ağaçtır. En büyük etiketten ayırmayı kullanarak $[n]$ kümesinin permütasyonlarından bu ağaçlara giden bir eşleme verin.
3. $n$ tek sayı olsun. $[n]$ üzerindeki yukarı-aşağı permütasyonların, her köşesinin 0 ya da 2 çocuğu olan ağaçlara karşılık geldiğini gösterin. Kökünün sol alt ağacında 3 köşe bulunan, $[5]$ üzerindeki 8 tane böyle ağacı çizin.
:::

::: exercise exr:lbl-riddell {level=4 source=riddell1953}
[@riddell1953] çalışmasının çizgeleri sayan kısımlarını okuyun. R. J. Riddell ve G. E. Uhlenbeck, bir gazın basıncının açılımı için bağlantılı çizgelere ihtiyaç duydu.

1. Bütün çizgelerin serisi ile bağlantılı çizgelerin serisi arasındaki bağıntıyı bulun ve @thm:lbl-connected-graphs ile karşılaştırın.
2. Her çizgeye $y^e$ ağırlığını verin; burada $e$ çizgenin ayrıt sayısıdır. Bu durumda bağlantılı çizgelerin serisinin $\log \sum_n (1 + y)^{\binom{n}{2}} x^n/n!$ olduğunu gösterin.
3. $[4]$ üzerindeki bağlantılı çizgeleri ayrıt sayılarına göre bulun ve 3 ayrıtlı olanların Cayley formülündeki $4^2$ ağaç olduğunu kontrol edin.
:::

::: exercise exr:lbl-gilbert {level=4 source=gilbert1956}
E. N. Gilbert'in etiketli köşeler üzerindeki bağlantılı çizgeleri çizgi (ayrıt) sayısına göre saydığı [@gilbert1956] çalışmasını okuyun.

1. Onun indirgeme bağıntısını @eq:lbl-exp-recurrence ve @exr:lbl-riddell alıştırmasının 2. maddesiyle karşılaştırın.
2. Gilbert ayrıca halkalı (“slings”) ya da iki köşe arasında birden çok çizgisi olan çizgeleri de sayar. Bu türlerden biri için bütün bu çizgelerin serisini yazın ve üstel formülü kullanarak $[3]$ üzerindeki bağlantılı olanları sayın.
:::

::: exercise exr:lbl-joyal {level=4 source=joyal1981}
A. Joyal'in yapı türünü tanımladığı [@joyal1981] çalışmasının ilk kısmını okuyun.

1. Tanımı ifade edin ve @sec:lbl-classes içindeki yeniden etiketlemenin, yapıların eşlemeler boyunca taşınması olduğunu açıklayın.
2. Bir türün türevi, yapılarını fazladan bir noktası olan bir küme üzerine koyar. Türevin serisinin, türün serisinin türevi olduğunu gösterin.
3. Devirlerin türevinin diziler olduğunu, serisinin $\bigl( \log \frac{1}{1 - x} \bigr)' = \frac{1}{1 - x}$ olduğunu gösterin ve bunu devri fazladan noktada keserek açıklayın.
:::
