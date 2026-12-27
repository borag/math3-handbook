---
title: Yeniden Erdős ve Stone
source: content/D7-extremal-combinatorics/05-counting-removal/06-rmvl-erdos-stone.md
source_hash: "5dc11124"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzenlilik lemması, şişirmeler hakkındaki bir soruyu küçük çizgeler hakkındaki bir soruya dönüştürür. Temizlenmiş bir çizgenin parçaları bir klik içeriyorsa çizge bu kliğin büyük bir şişirilmesini içerir. Bu, Erdős ve Stone teoreminin (@thm:esst-erdos-stone) başka bir ispatını verir. Teoremi hatırlayalım: $r \ge 1$, $t \ge 1$ ve $\varepsilon > 0$ için, $n \ge n_0$ köşeli ve en az $\left(1 - \frac{1}{r} + \varepsilon\right) \frac{n^2}{2}$ ayrıtlı her çizge $K_{r+1}(t)$ içerir. @sec:esst-blowup kısmındaki ispat birçok klik saydı. Burada bir klik yeterlidir.

::: proof (@thm:esst-erdos-stone için ikinci ispat)
$\varepsilon \le 1$ olduğunu varsayabiliriz, çünkü hiçbir çizgenin $\frac{n^2}{2}$ ayrıtı yoktur. $H = K_{r+1}(t)$ çizgesinin $h = (r + 1)t$ köşesi vardır ve her derece $\Delta = rt$'dir. Şöyle alalım:
$$ \rho = \frac{\varepsilon}{2} , \qquad \eta = \frac{1}{2 \Delta} \left( \frac{\varepsilon}{4} \right)^{\Delta} \le \frac{\varepsilon}{8} . $$
O zaman $\rho - \eta \ge \frac{\varepsilon}{4}$, dolayısıyla $(\rho - \eta)^{\Delta} \ge 2 \Delta \eta$ olur. Bu, $d = \rho$ ile ve $\varepsilon$ yerine $\eta$ ile @eq:rmvl-embedding-condition koşuludur.

$M$, @lem:rmvl-cleaning içindeki sayının $\eta$ için değeri olsun ve $n \ge n_0 = \lceil 2 M h / (\Delta \eta) \rceil$ olsun. Bu lemmanın $\eta$ ve $\rho$ için verdiği bölüntüyü ve $G'$ çizgesini alalım. En çok $\left( \eta + \frac{\rho}{2} \right) n^2 \le \frac{3 \varepsilon}{8} n^2$ ayrıt silinir. Böylece $G'$ çizgesinin hâlâ en az $\left( 1 - \frac{1}{r} \right) \frac{n^2}{2} + \frac{\varepsilon}{8} n^2 > t_r(n)$ ayrıtı vardır. Turán teoremi (@thm:tur-turan) gereğince $G'$ bir $K_{r+1}$ içerir. Bunun köşeleri $r + 1$ farklı parçada, $U_1, \dots, U_{r+1}$ parçalarındadır ve bu parçaların bütün ikilileri $G$'de en az $\rho$ yoğunluğuyla $\eta$-düzenlidir. Her parçanın en az $\frac{n}{2M} \ge \frac{h}{\Delta \eta}$ köşesi vardır.

Şimdi @lem:rmvl-embedding lemmasını uygulayalım. $K_{r+1}(t)$'nin $i$ sınıfındaki $t$ köşenin hepsine $U_i$ kümesi verilir. Lemma, $G$'de $K_{r+1}(t)$ oluşturan farklı köşeler verir.
:::

İki ispat yoğunluğu farklı biçimlerde kullanır. Birincisi, olanaklı bütün kliklerin pozitif bir kısmını, sonra da bunların arasında bir örüntü bulur. İkincisi, kliklerin sık olmak zorunda olduğu yerleri bulur. Birincisi çok daha iyi $n_0$ sayıları verir.

## Her çizge için kararlılık

@thm:tstb-stability teoreminden biliyoruz ki $K_{r+1}$ içermeyen ve yaklaşık $t_r(n)$ ayrıtı olan bir çizge Turán çizgesine yakındır. Aynısı, kromatik sayısı $r + 1$ olan her yasaklı çizge için doğrudur. Kliklerden genel çizgelere geçiş adımını çıkarma lemması sağlar.

::: theorem thm:rmvl-stability (Yasaklı bir çizge için kararlılık, Erdős ve Simonovits)
$H$, $\chi(H) = r + 1 \ge 2$ olan bir çizge olsun. Her $\varepsilon > 0$ için, $H$'ye ve $\varepsilon$'a bağlı olan ve şu özelliği taşıyan $\delta > 0$ ve $n_0$ vardır. $n \ge n_0$ köşeli ve en az $t_r(n) - \delta n^2$ ayrıtlı, $H$ içermeyen her çizgenin $T_r(n)$'ye uzaklığı en çok $\varepsilon n^2$'dir.
:::

@fig:rmvl-stability planı küçük bir çizge üzerinde gösteriyor. $H$ içermeyen bir çizgede $K_{r+1}$'in az sayıda kopyası vardır. Bu yüzden hepsini az sayıda silmeyle yok edebiliriz ve ardından bilinen teorem uygulanır.

::: figure fig:rmvl-stability {fig=d7-rmvl-stability width=1}
$H = C_5$ ve $r = 2$ için üç adım, 10 köşeli bir çizge üzerinde. (a) $C_5$ içermeyen, 19 ayrıtlı ve kalın çizilmiş tek bir üçgeni olan bir çizge. (b) Bir ayrıtın silinmesi üçgeni yok eder. Yeni çizge iki parçalıdır ve 18 ayrıtı vardır. (c) Kesikli çizilen 7 ayrıtın eklenmesi $T_2(10) = K_{5,5}$ çizgesini verir. Demek ki ilk çizgenin $T_2(10)$'a uzaklığı en çok 8'dir.
:::

::: proof
$h = v(H)$ olsun ve $\delta_1$, @thm:tstb-stability içindeki sayının $r$ ve $\frac{\varepsilon}{2}$ için değeri olsun. $\delta = \frac{\delta_1}{2}$ ve $\varepsilon_1 = \min\left( \frac{\varepsilon}{2}, \frac{\delta_1}{2} \right)$ alalım. $\gamma$, çizge çıkarma lemmasındaki (@thm:rmvl-graph-removal) sayının $K_{r+1}$ ve $\varepsilon_1$ için değeri olsun. $G$, $n$ köşeli ve en az $t_r(n) - \delta n^2$ ayrıtlı, $H$ içermeyen bir çizge olsun.

*Az sayıda klik.* $G$'nin köşeleri üzerinde, ayrıtları $K_{r+1}$'in $G$'deki kopyalarının köşe kümeleri olan $(r+1)$-düzgün hiperçizgeyi ele alalım. Bu hiperçizgenin en az $\gamma n^{r+1}$ ayrıtı olduğunu varsayalım. O zaman büyük $n$ için, @cor:esst-partite-zero gereğince, her sınıfında $h$ köşe olan tam $(r+1)$-parçalı hiperçizgeyi içerir. Farklı sınıflardan iki köşe ortak bir ayrıtta bulunur, dolayısıyla $G$'de komşudur. Demek ki $G$, $K_{r+1}(h)$ içerir. $H$'nin $r + 1$ renkle bir boyaması $H$'yi $K_{r+1}(h)$'nin içine yerleştirir, bu bir çelişkidir. Demek ki $G$'de $K_{r+1}$'in $\gamma n^{r+1}$ sayısından az kopyası vardır.

*Çıkarma.* @thm:rmvl-graph-removal gereğince en çok $\varepsilon_1 n^2$ ayrıtın silinmesi $G$'yi $K_{r+1}$ içermeyen bir $G_1$ çizgesine dönüştürür. Bu çizgenin en az $t_r(n) - (\delta + \varepsilon_1) n^2 \ge t_r(n) - \delta_1 n^2$ ayrıtı vardır.

*Klikler için kararlılık.* @thm:tstb-stability gereğince $G_1$ çizgesinin $T_r(n)$'ye uzaklığı en çok $\frac{\varepsilon}{2} n^2$'dir. Demek ki $G$'nin $T_r(n)$'ye uzaklığı en çok $\left( \varepsilon_1 + \frac{\varepsilon}{2} \right) n^2 \le \varepsilon n^2$'dir.
:::

::: example ex:rmvl-octahedron (Turán çizgesine yakın ve yine de onun üstünde)
$H$, $K_{2,2,2}$ sekizyüzlüsü olsun; burada $\chi(H) = 3$ ve $r = 2$'dir. @thm:esst-octahedron gereğince, bir $c > 0$ sabiti için $\frac{n^2}{4} + c n^{3/2}$ ayrıtlı, $H$ içermeyen çizgeler vardır. @thm:rmvl-stability gereğince bunların her birinin $T_2(n)$'ye uzaklığı $o(n^2)$'dir. Demek ki sekizyüzlü için ekstremal bir çizge, neredeyse eşit iki parçadan ve bunların arasındaki neredeyse bütün ayrıtlardan oluşur. Parçaların içindeki fazladan ayrıtların sayısı $o(n^2)$'dir. Teorem çizgenin kaba biçimini bulur ama $n^{3/2}$ terimini görmez.
:::

::: pitfall pit:rmvl-nearly (Neredeyse ekstremal, ekstremal demek değildir)
Teorem, $H$ için ekstremal çizgelerin $T_r(n)$'ye yakın olduğunu söyler. $T_r(n)$'nin ekstremal olduğunu söylemez. Sekizyüzlü için ekstremal değildir. Sonraki kısım, hangi $H$ için ekstremal olduğunu gösterir.
:::

::: check chk:rmvl-erdos-stone
1. Erdős ve Stone teoreminin ikinci ispatı, $G'$ çizgesinin yalnızca $\frac{n^2}{4}$'ten fazla değil, $t_r(n)$'den fazla ayrıtı olduğunu nerede kullanır?
2. @thm:rmvl-stability iki parçalı bir $H$ çizgesi için ne söyler?
3. @fig:rmvl-stability içindeki (a) çizgesi neden $C_5$ içermez?
:::
