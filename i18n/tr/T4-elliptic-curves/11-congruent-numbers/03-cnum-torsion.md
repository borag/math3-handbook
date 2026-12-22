---
title: "Burulma her zaman 2-burulmadır"
source: content/T4-elliptic-curves/11-congruent-numbers/03-cnum-torsion.md
source_hash: "eb9572f1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:cnum-congruent-rank gereğince alanı $n$ olan üçgenler, $E_n$ eğrisinin sonsuz mertebeli noktalarından gelir. Bu kısım, $E_n$ eğrisinin $O$, $T_1$, $T_2$ ve $T_3$ dışında sonlu mertebeli noktası olmadığını gösterir. O zaman $y \neq 0$ olan her nokta sonsuz mertebelidir ve bir üçgen sonsuz çoklukta üçgen verir.

::: theorem thm:cnum-torsion ($E_n$ eğrisinin burulması)
Her $n \geq 1$ tam sayısı için
$$ E_n(\mathbb{Q})_{\mathrm{tors}} = \{ O, (0, 0), (n, 0), (-n, 0) \} \cong \mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z} . $$
:::

İspat, eğriyi $p \equiv 3 \pmod 4$ olan asallar modülünde indirger; orada nokta sayısı, @prop:ecff-x3-minus-x içindeki $y^2 = x^3 - x$ eğrisininkiyle aynıdır.

::: proof
Adım 1: sayım. $p \equiv 3 \pmod 4$, $p \nmid n$ olan bir asal olsun ve $\mathbb{F}_p$ üzerinde $f(x) = x^3 - n^2x$ alın. $p$ tek sayı ve $p \nmid n$ olduğundan kökleri $0$, $n$, $-n$ birbirinden farklıdır. $f$ tek fonksiyondur ve @thm:qres-supplements gereğince $\left(\frac{-1}{p}\right) = -1$ olur. Bu yüzden $x \notin \{0, \pm n\}$ için $f(x)$ ile $f(-x) = -f(x)$ değerlerinden biri sıfırdan farklı bir karedir, öbürü değildir. O zaman $(p - 3)/2$ tane $\{x, -x\}$ ikilisinin her biri iki nokta, üç kökün her biri bir nokta verir ve $O$ bir nokta daha ekler. Demek ki $\#\tilde{E}_n(\mathbb{F}_p) = (p - 3) + 3 + 1 = p + 1$ olur.

Adım 2: bölünebilme. Burada $p \nmid 2(4a^3 + 27b^2) = -8n^6$ olur. Bu yüzden @thm:tors-reduction-injective gereğince, $E_n(\mathbb{Q})_{\mathrm{tors}}$ grubunun mertebesi $m$, $p \equiv 3 \pmod 4$ ve $p \nmid n$ olan her $p$ asalı için $p + 1$ sayısını böler.

Adım 3: asallar. İfadedeki dört nokta bir alt grup oluşturur, bu yüzden $4 \mid m$ olur. $m \neq 4$ olsun. O zaman $8 \mid m$ olur ya da tek sayı olan bir $\ell$ asalı $m$'yi böler. $8 \mid m$ ise Dirichlet teoremi (@thm:cheb-dirichlet), $p > n$ ve $p \equiv 3 \pmod 8$ olan bir $p$ asalı verir. O zaman $p + 1 \equiv 4 \pmod 8$ olur, bu yüzden $8 \nmid p + 1$ olur ve bu bir çelişkidir. $\ell \mid m$ ise Çin kalan teoremi, $4\ell$ modülünde, $4\ell$ ile aralarında asal olan ve $p \equiv 3 \pmod 4$ ile $p \equiv 1 \pmod \ell$ koşullarını sağlayan bir sınıf verir. Dirichlet teoremi böyle bir $p > n$ asalı verir. O zaman $p + 1 \equiv 2 \pmod \ell$ olur, bu yüzden $\ell \nmid p + 1$ olur ve bu yine bir çelişkidir. Demek ki $m = 4$ olur.
:::

İspat, T1'in ifade ettiği ve kaynak gösterdiği Dirichlet teoremini kullanır. Verilen bir $n$ için genellikle iki asal yeter. $3 \nmid n$ ise $p = 3$, hemen $\#\tilde{E}_n(\mathbb{F}_3) = 4$ ve $m = 4$ verir. $n = 6$ için 7 ve 11 asalları 8 ve 12 verir ve bunların en büyük ortak böleni 4'tür; bunlar, @sec:tdsc-examples kısmının $n = 1, 2, 3$ için kullandığı asallardır. @exr:cnum-torsion-proof, Mazur teoremiyle, Dirichlet teoremi olmadan ikinci bir ispat verir.

## Bir üçgen sonsuz çoklukta üçgen verir

::: proposition prop:cnum-infinitely-many (Sonsuz çoklukta üçgen)
$n$ bir kongrüent sayıysa, kenarları rasyonel ve alanı $n$ olan, herhangi ikisinin kenarları aynı olmayan sonsuz çoklukta dik üçgen vardır.
:::

::: proof
$(a, b, c)$, alanı $n$ olan bir üçgen ve $P$, onun @thm:cnum-triangles-points ile verilen noktası olsun. $y(P) \neq 0$ olduğundan, @thm:cnum-torsion gereğince $P$ bir burulma noktası değildir. Bu yüzden $k \geq 1$ için $kP$ katları birbirinden farklıdır ve hiçbiri burulma noktası değildir, dolayısıyla her birinde $y \neq 0$ olur. Her biri $\mathcal{T}_n$ kümesinin bir üçlüsünü verir ve farklı noktalar farklı üçlüler verir. Mutlak değer almak bir üçlüyü alanı $n$ olan bir üçgene gönderir ve en çok sekiz üçlü aynı üçgeni verir. Demek ki sonsuz çoklukta üçgen ortaya çıkar.
:::

$n = 6$ için $P = (-3, 9)$ alın. İlk katları şunlardır:
$$ 2P = \left( \frac{25}{4}, -\frac{35}{8} \right) , \qquad 3P = \left( -\frac{1587}{1369}, -\frac{321057}{50653} \right) , \qquad 4P = \left( \frac{1442401}{19600}, \frac{1726556399}{2744000} \right) . $$
$P$, $2P$ ve $3P$ noktalarının üçgenlerinin kenarları şunlardır:
$$ (3, 4, 5) , \qquad \left( \frac{7}{10}, \frac{120}{7}, \frac{1201}{70} \right) , \qquad \left( \frac{3404}{1551}, \frac{4653}{851}, \frac{7776485}{1319901} \right) . $$
Örneğin $\frac12 \cdot \frac{7}{10} \cdot \frac{120}{7} = 6$ ve $49/100 + 14400/49 = (2401 + 1440000)/4900 = 1442401/4900 = (1201/70)^2$ olur. Bölüm 4'teki kanonik yüksekliğin öngördüğü gibi, $kP$ noktasının basamak sayısı kabaca $k^2$ gibi büyür. @fig:cnum-curve noktaları gösterir.

::: figure fig:cnum-curve {fig=t4-cnum-curve width=0.95}
$-6 \le x \le 19$ için $y^2 = x^3 - 36x$ eğrisi. Sekiz boş nokta, 3, 4, 5 üçgeninin sekiz üçlüsünün noktalarıdır: $(-3, \pm 9)$, $(-2, \pm 8)$, $(12, \pm 36)$ ve $(18, \pm 72)$. Dolu noktalar, $P = (-3, 9)$ için $2P = (25/4, -35/8)$ ve $3P \approx (-1.16, -6.34)$ noktalarıdır; çarpı işaretleri mertebesi 2 olan üç noktadır.
:::

## Alanı 157 olan üçgen

157 sayısı, $157 \equiv 5 \pmod 8$ olan bir asaldır, bu yüzden Kısım 11.6'daki Heegner ve Monsky teoremi (@prop:cnum-heegner) gereğince kongrüenttir. Bir üçgen bulmak zordur. Zagier, $E_{157}$ eğrisinin bir noktasından bir üçgen hesapladı [@koblitz1993, Bölüm I]:
$$ a = \frac{6803298487826435051217540}{411340519227716149383203} , \qquad b = \frac{411340519227716149383203}{21666555693714761309610} , $$
$$ c = \frac{224403517704336969924557513090674863160948472041}{8912332268928859588025535178967163570016480830} . $$
Dik kenarları yaklaşık 16.54 ve 18.99, hipotenüsü yaklaşık 25.18'dir. $a$ sayısının payı 25, paydası 24 basamaklıdır; bu sayılar $b$ için 24 ve 23, $c$ için 48 ve 46'dır (@fig:cnum-157). @thm:cnum-triangles-points gereğince $(-b, -a, c)$ üçlüsü şu noktadan gelir:
$$ x = -\frac{166136231668185267540804}{2825630694251145858025} \approx -58.80 , $$
bu noktanın $y$ değerinin payı 36, paydası 33 basamaklıdır.

::: figure fig:cnum-157 {fig=t4-cnum-157 width=0.95}
Alanı 5, 6, 7 ve 157 olan üçgenlerdeki basamak sayıları, sütunlarla. Her kenar için sol sütun payı, sağ sütun paydayı gösterir. Alanı 5, 6 ve 7 olan üçgenlerin kenarlarında en çok 3 basamak vardır. 157 için $a$, $b$ ve $c$ sütunlarının yükseklikleri sırasıyla 25 ve 24, 24 ve 23, 48 ve 46'dır.
:::

## Nokta aramak

Yüksekliği küçük olan bir nokta aramayla bulunur. Bölüm 5 nereye bakılacağını gösterir. $n$ karesiz olsun ve $P = (x, y)$, $y \neq 0$ olan bir nokta olsun. $e_1 = 0$ için uygulanan @thm:tdsc-image-finite gereğince $x$'in karesiz kısmı $d$'nin asal çarpanları $n$'yi böler. Bu yüzden, işaret farkıyla $d \mid n$ ve $u, t \geq 1$ aralarında asal tam sayılar olmak üzere $x = du^2/t^2$ olur. O zaman
$$ x^3 - n^2x = \frac{du^2 (du^2 - nt^2)(du^2 + nt^2)}{t^6} , $$
olur ve $P$ ancak ve ancak $R = d(du^2 - nt^2)(du^2 + nt^2)$ bir kare ise vardır.

::: algorithm alg:cnum-search (Yüksekliği küçük olan noktaları arama)
Girdi: karesiz bir $n \geq 1$ tam sayısı ve bir $H$ sınırı.
1. $h = 1, 2, \dots, H$ için:
2. | $\max(u, t) = h$ olan aralarında asal $u, t \geq 1$ ve $n$'nin her böleni için $d = \pm$ o bölen olmak üzere:
3. | | $R \gets d(du^2 - nt^2)(du^2 + nt^2)$
4. | | $R > 0$ bir kare ise $(du^2/t^2, \ u\sqrt{R}/t^3)$ döndürün
5. nokta bulunamadığını bildirin
:::

`examples/T4/congruent/search.go` içindeki `Search` fonksiyonu bunu uygular. $H = 10$ ile $E_5$ üzerinde $(-4, 6)$, $E_6$ üzerinde $(-2, 8)$ ve $E_7$ üzerinde $(112/9, 980/27)$ noktasını bulur; sonuncusu $(35/12, 24/5, 337/60)$ üçlüsünün noktasıdır. Bir başarısızlık hiçbir şey ispatlamaz. $E_{157}$ eğrisinin yukarıdaki noktası için $d = -1$, $u = 407598125202$ ve $t = 53156661805$ olur. Bu yüzden arama için $4 \cdot 10^{11}$ dolayında bir $H$ ve yaklaşık $10^{23}$ tane $(u, t)$ ikilisi gerekirdi.

::: check chk:cnum-torsion
1. $\#\tilde{E}_5(\mathbb{F}_3)$ sayısını hesaplayın ve $E_5$ eğrisinin burulmasını Dirichlet teoremi olmadan çıkarın.
2. $(12, 36)$ neden $E_6$ üzerinde sonlu mertebeli bir nokta olamaz?
3. $n = 6$ için yapılan aramada hangi $d$, $u$ ve $t$ değerleri $(12, 36)$ noktasını verir?
:::
