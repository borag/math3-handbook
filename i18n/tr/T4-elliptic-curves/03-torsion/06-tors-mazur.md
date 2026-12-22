---
title: Tam sayı koordinatlı noktalar ve Mazur teoremi
source: content/T4-elliptic-curves/03-torsion/06-tors-mazur.md
source_hash: "878b3e02"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Nagell-Lutz teoremi, burulma noktalarının tam sayı koordinatlı olduğunu söyler. Bunun karşıtı geçersizdir ve bu kısım, karşıtın sekiz kez bozulduğu bir eğriyle başlar. Sonra konuyu çerçeveleyen iki sonluluk teoremini ifade eder: tam sayı koordinatlı noktalar için Siegel teoremi ve burulma için Mazur teoremi.

## Sonsuz mertebeli tam sayı koordinatlı noktalar

@alg:dio-search algoritmasıyla yapılan arama $y^2 = x^3 + 17$ eğrisinde $-2 \leq x \leq 10^6$ için çalıştırılınca, $x$ değerleri şunlar olan tam sayı koordinatlı noktaları bulur:
$$ x = -2, \ -1, \ 2, \ 4, \ 8, \ 43, \ 52, \ 5234 , $$
ve bu noktalarda $y = \pm 3, \pm 4, \pm 5, \pm 9, \pm 23, \pm 282, \pm 375, \pm 378\,661$'dir. Bu noktalar @fig:tors-integer-points içinde çizilmiştir. @ex:tors-x3-plus-17 gereğince bu eğrinin burulma alt grubu aşikârdır. Yani on altı noktanın hepsi sonsuz mertebelidir. Tam sayı koordinatlı olmak sonlu mertebe için gereklidir ama yeterli olmaktan çok uzaktır.

::: figure fig:tors-integer-points {fig=t4-tors-integer-points width=0.9}
$y^2 = x^3 + 17$ eğrisinin tam sayı koordinatlı noktaları. Solda: $x \leq 8$ olan on nokta. Sağda: $x = 43$ ve $x = 52$'deki noktaları içeren daha geniş bir pencere. $x = 5234$'teki, $y = \pm 378\,661$ olan çift her iki pencerenin de çok dışında kalır.
:::

Liste neden duruyor? Sonsuz mertebeli bir noktanın katlarının paydaları büyür; @fig:tors-filtration içindeki resim bunu $y^2 = x^3 - 2$ için gösterir. Bunların arasında tam sayı koordinatlı noktalar nadirdir ve Siegel'in bir teoremi, tam sayı koordinatlı noktaların yalnızca sonlu sayıda olduğunu söyler.

::: theorem thm:tors-siegel (Siegel teoremi, ispatsız)
$E$, tam sayı katsayılı bir Weierstrass denklemiyle verilsin ve $\Delta \neq 0$ olsun. O zaman $E$ üzerinde $x, y \in \mathbb{Z}$ olan yalnızca sonlu sayıda $(x, y)$ noktası vardır.
:::

Siegel bunu 1929'da cinsi en az 1 olan her afin eğri için ispatladı [@siegel1929]. Diofant yaklaşımına dayanan ispatı vermiyoruz [@silverman2009, Kısım IX.3]. Teorem noktaların büyüklüğü için bir sınır vermez, bu yüzden bir aramanın ne zaman durabileceğini söylemez.

## Mazur teoremi

Burulma grupları tam sayı koordinatlı noktalardan çok daha kısıtlıdır. Bütün eğriler göz önüne alındığında yalnızca on beş grup ortaya çıkar.

::: theorem thm:tors-mazur (Mazur, ispatsız)
$E$, $\mathbb{Q}$ üzerinde bir eliptik eğri olsun. O zaman $E(\mathbb{Q})_{\mathrm{tors}}$, şu on beş gruptan birine izomorftur:
$$ \mathbb{Z}/N\mathbb{Z} \ \ (1 \leq N \leq 10 \text{ ya da } N = 12) , \qquad \mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/2N\mathbb{Z} \ \ (1 \leq N \leq 4) . $$
On beş grubun her biri ortaya çıkar.
:::

Buna **Mazur burulma teoremi** (Mazur's torsion theorem) denir [@mazur1977]. Teoremi ispatlamıyoruz. İspat, noktaları verilen mertebede bir noktası olan eğrileri temsil eden bazı modüler eğrilerin, birkaç özel nokta dışında rasyonel noktası olmadığını gösterir. Bu kitabın çok ötesinde yöntemler kullanır [@silverman2009, Kısım VIII.7]. Özellikle $\mathbb{Q}$ üzerinde hiçbir eğrinin mertebesi 11 olan ya da mertebesi en az 13 olan rasyonel noktası yoktur. Burulma alt grubunun en çok 16 noktası vardır (@fig:tors-mazur).

::: figure fig:tors-mazur {fig=t4-tors-mazur width=0.85}
@thm:tors-mazur içindeki on beş grup, mertebeye göre. Devirli grupların mertebeleri 1'den 10'a kadar ve 12'dir; 11'de bir boşluk vardır. $\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/2N\mathbb{Z}$ biçimindeki dört grubun mertebeleri 4, 8, 12 ve 16'dır.
:::

Her grubun ortaya çıkması, aşağıdaki normal biçim üzerine kurulu Kubert tablosundaki eğri ailelerinden çıkar [@kubert1976]. Teoremin zor yarısı, başka hiçbir şeyin ortaya çıkmadığıdır.

## Tate normal biçimi

On beş grubun çoğu uzun Weierstrass denklemleri ister. Mertebesi en az 4 olan bir nokta standart bir konuma taşınabilir. Bu, “$P$'nin mertebesi $N$'dir” önermesini tek bir polinom denklemine çevirir.

::: proposition prop:tors-tate-normal-form (Tate normal biçimi)
$K$ bir cisim, $E$, $K$ üzerinde bir eliptik eğri ve $P \in E(K)$, $2P \neq O$ ve $3P \neq O$ koşullarını sağlayan bir nokta olsun. O zaman $K$ üzerinde izin verilebilir bir değişken dönüşümü $P$'yi $(0, 0)$'a ve $E$'yi şu eğriye taşır:
$$ E(b, c) : y^2 + (1 - c)xy - by = x^3 - bx^2 $$ {#eq:tors-tate-normal}
Burada $b, c \in K$ ve $b \neq 0$'dır. $E(b, c)$ üzerinde, $P = (0, 0)$ için,
$$ -P = (0, b) , \quad 2P = (b, bc) , \quad -2P = (b, 0) , \quad 3P = (c, b - c) , \quad -3P = (c, c^2) . $$
Dolayısıyla $c = 0$ iken $P$'nin mertebesi 4, $b = c$ iken 5, $b = c + c^2$ iken 6'dır.
:::

::: proof
$x$ ve $y$'yi $P = (0, 0)$ olacak biçimde kaydırın; bu, $a_6 = 0$ olmasını sağlar. $(0, 0)$ noktasındaki teğet, doğrusal kısım olan $a_3y - a_4x = 0$ doğrusudur. $a_3 = 0$ ise teğet $x = 0$ düşey doğrusudur ve bu doğru $E$ ile $P$'de iki kez, $O$'da bir kez kesişir. O zaman $P * P = O$ olur ve @exr:glaw-collinear-sum gereğince $2P = -(P * P) = O$ çıkar, bu $2P \neq O$ ile çelişir. Demek ki $a_3 \neq 0$'dır. $y \mapsto y + (a_4/a_3)x$ dönüşümü teğeti $y = 0$ yapar, dolayısıyla $a_4 = 0$ olur.

Şimdi $y = 0$ teğeti $E$ ile $x^3 + a_2x^2 = 0$ olan yerde kesişir, yani $P * P = (-a_2, 0)$'dır. $a_2 = 0$ ise $P * P = P$ olur, yani $P$ bir bükümdür ve $3P = O$ çıkar (@prop:tors-order-three-flex). Demek ki $a_2 \neq 0$'dır. $u = a_3/a_2$ ile $x = u^2x'$, $y = u^3y'$ ölçeklemesi $a_2' = a_2^3/a_3^2 = a_3'$ verir. $b = -a_2'$ ve $c = 1 - a_1'$ alın. Bu, $b \neq 0$ olan @eq:tors-tate-normal denklemini verir.

$E(b, c)$ üzerinde $(x, y)$ noktasının tersi $(x, -y - (1 - c)x + b)$ noktasıdır. $y = 0$ teğeti $E$ ile $-2P = (b, 0)$ noktasında kesişir, dolayısıyla $2P = (b, bc)$'dir. $P$ ve $2P$ noktalarından geçen $y = cx$ doğrusu $E$ ile $x^3 - (b + c)x^2 + bcx = 0$ olan yerde, yani $x = 0, b, c$ noktalarında kesişir. Böylece $-3P = (c, c^2)$ ve $3P = (c, b - c)$ bulunur. Şimdi, $4P = O$ demek $2P = -2P$ demektir, yani $bc = 0$, dolayısıyla $c = 0$. Sonra, $5P = O$ demek $3P = -2P$ demektir, yani $b = c$. Son olarak, $6P = O$ demek $3P = -3P$ demektir, yani $b - c = c^2$.
:::

Hiçbir adımda 2'ye ya da 3'e bölünmez, bu yüzden önerme her karakteristikte geçerlidir. Mertebe 7 için $4P = -3P$ gerekir. Bir çözüm ailesi, $d \in K$ için $b = d^3 - d^2$, $c = d^2 - d$ ailesidir. Kubert bu aileyi, Mazur listesindeki öbür gruplar için ailelerle birlikte verir [@kubert1976]. $d = 2$ için bu, @fig:tors-tate-normal içinde çizilen $y^2 - xy - 4y = x^3 - 4x^2$ eğrisidir.

::: figure fig:tors-tate-normal {fig=t4-tors-tate-normal width=0.7}
$E(4, 2) : y^2 - xy - 4y = x^3 - 4x^2$ eğrisi ve $P = (0, 0)$ noktasının katları: $2P = (4, 8)$, $3P = (2, 2)$, $4P = (2, 4)$, $5P = (4, 0)$, $6P = (0, 4)$ ve $7P = O$.
:::

## Her grup için bir eğri

Tablo, @thm:tors-mazur içindeki her grup için bir eğri verir. Mertebesi en az 4 olan devirli grupların satırları Tate normal biçimleridir, $\mathbb{Z}/8\mathbb{Z}$ için katsayılar tam sayı olacak biçimde ölçeklenmiştir.

| Grup | $[a_1, a_2, a_3, a_4, a_6]$ | $\Delta$ |
| --- | --- | --- |
| $\mathbb{Z}/1\mathbb{Z}$ | $[0, 0, 0, 0, -2]$ | $-1728$ |
| $\mathbb{Z}/2\mathbb{Z}$ | $[0, 0, 0, 0, 8]$ | $-27\,648$ |
| $\mathbb{Z}/3\mathbb{Z}$ | $[0, 0, 0, 0, 4]$ | $-6912$ |
| $\mathbb{Z}/4\mathbb{Z}$ | $[1, -2, -2, 0, 0]$ | $528$ |
| $\mathbb{Z}/5\mathbb{Z}$ | $[-1, -2, -2, 0, 0]$ | $-608$ |
| $\mathbb{Z}/6\mathbb{Z}$ | $[-1, -6, -6, 0, 0]$ | $32\,832$ |
| $\mathbb{Z}/7\mathbb{Z}$ | $[-1, -4, -4, 0, 0]$ | $-1664$ |
| $\mathbb{Z}/8\mathbb{Z}$ | $[-1, -12, -24, 0, 0]$ | $352\,512$ |
| $\mathbb{Z}/9\mathbb{Z}$ | $[-3, -12, -12, 0, 0]$ | $-124\,416$ |
| $\mathbb{Z}/10\mathbb{Z}$ | $[-5, -24, -24, 0, 0]$ | $2\,737\,152$ |
| $\mathbb{Z}/12\mathbb{Z}$ | $[43, -210, -210, 0, 0]$ | $11\,650\,189\,824\,000$ |
| $\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$ | $[0, 0, 0, -1, 0]$ | $64$ |
| $\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/4\mathbb{Z}$ | $[1, -3, -3, 0, 0]$ | $3969$ |
| $\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/6\mathbb{Z}$ | $[5, -3, -6, 0, 0]$ | $72\,900$ |
| $\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/8\mathbb{Z}$ | $[-7, -90, -270, 0, 0]$ | $51\,438\,240\,000$ |

İlk üç satır, önceki kısımlardaki $y^2 = x^3 - 2$, $x^3 + 8$ ve $x^3 + 4$ eğrileridir. Mertebeleri 2 ve 3 olan noktalar $(-2, 0)$ ve $(0, 2)$'dir. $\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$ satırı $y^2 = x^3 - x$ eğrisidir. Öbür satırlarda $(0, 0)$ noktasının mertebesi, gruptaki en büyük mertebedir.

Burulma alt grubu her satırda nasıl belirlenir? İki sınır buluşur. Aşağıdan, $(0, 0)$ noktasının mertebesi onu kendisiyle toplayarak hesaplanır. Son dört satırda $4x^3 + b_2x^2 + 2b_4x + b_6$ 2-bölme polinomunun da üç rasyonel kökü vardır, dolayısıyla $E[2]$'nin tamamı rasyoneldir. Yukarıdan, her iyi $p$ asalı için, mertebesi $p$ ile aralarında asal olan burulma noktaları, @thm:tors-reduction-injective teoreminin alıntılanan sürümü gereğince $\tilde{E}(\mathbb{F}_p)$ içine birebir gömülür. Her satırda, 2'den farklı ve $p < 30$ olan iyi asallar üzerinde $\#\tilde{E}(\mathbb{F}_p)$ sayılarının en büyük ortak böleni, adı verilen grubun mertebesine eşittir. $30 < p < 60$ olan bu tür asallar üzerindeki en büyük ortak bölen de öyledir. Her $\ell$ asalı iki aralıktan birinde yoktur, dolayısıyla burulma alt grubunun mertebesinin $\ell$-kısmı adı verilen grubun mertebesini böler. `TestTateNormalForms` testi, $a_4 = a_6 = 0$ olan on bir satırı bu biçimde kontrol eder.

::: check chk:tors-mazur
1. $\mathbb{Q}$ üzerinde bir eğrinin mertebesi 11 olan bir rasyonel noktası olabilir mi? Mertebesi 12 olan?
2. $E(b, c)$ üzerinde $c = 0$ olduğunda $2P = (b, 0) = -2P$ olduğunu gösterin.
3. $y^2 = x^3 + 17$ eğrisinin tam sayı koordinatlı $(2, 5)$ noktası, @thm:tors-nagell-lutz ile neden çelişmez?
:::
