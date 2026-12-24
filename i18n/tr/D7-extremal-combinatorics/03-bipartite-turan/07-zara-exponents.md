---
title: Hangi üsler ortaya çıkar?
source: content/D7-extremal-combinatorics/03-bipartite-turan/07-zara-exponents.md
source_hash: "e3f9dc2d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$H$ bir çizge olsun. Bütün büyük $n$ için $c_1 n^\alpha \le \operatorname{ex}(n, H) \le c_2 n^\alpha$ olacak şekilde $c_1, c_2 > 0$ sabitleri varsa, $H$'nin [üs]{.idx}sü $\alpha$'dır deriz. Üs, $\operatorname{ex}(n, H)$ sayısının mertebesini bir sabit çarpan farkıyla betimler. Hangi sayılar üstür?

::: proposition prop:zara-exponents (Üç çizge türü)
$H$ en az iki ayrıtı olan bir çizge olsun.

1. $H$ iki parçalı değilse $H$'nin üssü 2'dir.
2. $H$ bir ormansa $H$'nin üssü 1'dir.
3. $H$ iki parçalıysa ve bir döngü içeriyorsa, $H$'ye bağlı olan öyle $1 < \alpha \le \beta < 2$ ve $c_1, c_2 > 0$ sayıları vardır ki bütün $n \ge 2$ için $c_1 n^\alpha \le \operatorname{ex}(n, H) \le c_2 n^\beta$ olur. Dolayısıyla $H$'nin bir üssü varsa bu üs kesin olarak 1 ile 2 arasındadır.
:::

::: proof
1. Sınıflarının büyüklükleri $\lfloor n/2 \rfloor$ ve $\lceil n/2 \rceil$ olan tam iki parçalı çizge $H$'yi içermez. Dolayısıyla $\lfloor n^2/4 \rfloor \le \operatorname{ex}(n, H) \le \binom{n}{2}$ olur.
2. Bu, @exr:zara-forest alıştırmasıdır.
3. $s \le t$, $H$'nin sınıflarının büyüklükleri olsun. Bir döngü her sınıfta iki köşe gerektirir, dolayısıyla $s \ge 2$ olur. @thm:tur-kst gereğince üst sınır $\beta = 2 - 1/s$ ve $c_2 = t$ ile geçerlidir. Alt sınır için $C_{2k}$, $H$ içinde bir döngü olsun. $C_{2k}$ içermeyen bir çizgede $H$ yoktur, dolayısıyla aşağıdaki @eq:zara-deletion eşitsizliği $\alpha = 1 + 1/(2k - 1)$ ve $c_1 = \frac{1}{8}$ verir.
:::

Alt sınır, silme yönteminin bir uygulamasıdır. $k \ge 2$ ve $n \ge 2$ için iddiamız şudur:
$$ \operatorname{ex}(n, C_{2k}) \ge \frac{1}{8} \, n^{1 + 1/(2k-1)} . $$ {#eq:zara-deletion}
$a = n^{1/(2k-1)}$ olsun ve $p = a/n \le 1$ ile $G(n, p)$ rastgele çizgesini alalım. Ayrıt sayısının beklenen değeri $p \binom{n}{2} = a(n - 1)/2$ olur. @prop:altr-short-cycles gereğince, uzunluğu $2k$ olan döngülerin sayısının beklenen değeri $2k \le n$ ise en çok $(np)^{2k}/(4k)$'dir, aksi hâlde 0'dır. Burada $(np)^{2k}/(4k) = a \cdot a^{2k - 1}/(4k) = an/(4k) \le an/8$ olur. Böyle her döngüden bir ayrıt silelim. Kalan ayrıtların sayısının beklenen değeri en az $a(n - 1)/2 - an/8 = a(3n - 4)/8 \ge an/8$'dir, çünkü $n \ge 2$'dir. Dolayısıyla en az bu kadar ayrıtı olan ve $C_{2k}$ içermeyen bir çizge vardır.

$C_4$, $C_6$ ve $C_{10}$ için bu, $\frac{4}{3}$, $\frac{6}{5}$ ve $\frac{10}{9}$ üslerini verir; bunlar gerçek değerler olan $\frac{3}{2}$, $\frac{4}{3}$ ve $\frac{6}{5}$ sayılarının altındadır. @fig:zara-exponents, üsleri bilinen on çizgeyi gösterir.

::: figure fig:zara-exponents {fig=d7-zara-exponents width=1}
1'den 2'ye uzanan aralık ve on çizgenin üsleri. Üs, $P_4$ yolu için 1, $C_{10}$ için $\frac{6}{5}$, $C_6$ ve $\theta_{3,3}$ için $\frac{4}{3}$, $C_4$ ve $K_{2,3}$ için $\frac{3}{2}$'dir. $K_{3,3}$ için $\frac{5}{3}$, $K_{4,7}$ için $\frac{7}{4}$, $K_{5,25}$ için $\frac{9}{5}$ ve $K_3$ için 2'dir.
:::

Değerler bu bölümden ve bölümün ifade ettiği sonuçlardan gelir: $C_{10}$ ve $C_6$ için @cor:zara-three-orders sonucundan, $\theta_{3,3}$ için @exr:zara-theta alıştırmasından ve $C_6$ alt çizgesinden. $K_{2,3}$ için değer, $C_4$ alt çizgesinden ve @thm:tur-kst teoreminden gelir. $K_{4,7}$ ve $K_{5,25}$ için değer, norm çizgeleri hakkında ifade edilen teoremin $3! + 1 = 7$ ve $4! + 1 = 25$ ile verdiği değerdir.

## Açık durumlar

İki parçalı çizgelerin çoğu için üs bilinmemektedir; hatta iki parçalı her çizgenin bir üssü olduğu bile bilinmemektedir. Üç küçük örnek bilgimizin durumunu gösterir.

| Çizge | Alt üs | Üst üs | Gerekçe |
| --- | --- | --- | --- |
| $C_8$ | $6/5$ | $5/4$ | @sec:zara-wenger ve @thm:zara-bondy-simonovits |
| $K_{4,4}$ | $5/3$ | $7/4$ | @cor:zara-k33 ve @thm:tur-kst |
| küp çizgesi | $3/2$ | $8/5$ | $C_4$ alt çizgesi ve Erdős ile Simonovits'in bir teoremi |

Küp çizgesi için sınır, [@furedisimonovits2013] derleme makalesindedir ve @thm:drch-turan-bipartite teoreminin verdiği $\frac{5}{3}$ üssünden daha iyidir.

## Rasyonel üsler sanısı

P. Erdős ve M. Simonovits, $1 \le r \le 2$ olan her $r$ rasyonel sayısının en az bir çizgenin üssü olduğu sanısını ortaya attı. 1 ve 2 dışında, bu bölümün çizgeleri yalnızca $1 + \frac{1}{k}$ ve $2 - \frac{1}{s}$ biçiminde sayılar verir. B. Bukh ve D. Conlon 2018'de, $[1, 2]$ aralığındaki her rasyonel sayının sonlu bir çizge *ailesinin* üssü olduğunu ispatladı; burada bir çizge, ailenin bütün üyelerinden kaçınmalıdır [@bukhconlon2018]. Onların çizgeleri, sonlu bir cisim üzerinde rastgele polinom denklemleriyle tanımlanır. Norm çizgeleri hakkındaki teorem sabit denklemler kullanır. Rastgele denklemlerde bir denklem sisteminin ya az sayıda çözümü ya da büyük bir çözüm kümesi vardır ve ikinci durum, silme yöntemi için yeterince seyrektir. Bunu ispatsız ifade ediyoruz.

Tek tek çizgeler için 2018'den sonra birçok makale daha fazla rasyonel üs buldu, ama hepsini bulmadı. 13 Ekim 2026'da, sanının tek tek çizgeler için doğru olduğu iddiasını taşıyan bir ön baskı yayımlandı [@conlon2026]. Yazarlar, Epoch AI tarafından iddia edilen bir ispatı sunduklarını yazıyor ve bu ispatın daha önceki çalışmalara nasıl dayandığını açıklıyor. Bu bölüm yazıldığında ön baskı hakem değerlendirmesinden geçmemişti; bu yüzden onu bir iddia olarak kaydediyor ve hiçbir şey için kullanmıyoruz.

::: check chk:zara-exponents
1. $C_6$ ile karşılıklı iki köşe arasındaki fazladan bir ayrıttan oluşan çizgenin üssü için bir üst sınır ve bir alt sınır bulun.
2. $K_{4,7}$ çizgesinin üssü neden her $t \ge 7$ için $K_{4,t}$ çizgesinin de üssüdür?
3. Bir $H$ çizgesinin iki bileşeni vardır: bir üçgen ve bir $C_4$ döngüsü. Üssü nedir?
:::
