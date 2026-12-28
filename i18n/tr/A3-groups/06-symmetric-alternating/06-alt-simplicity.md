---
title: Basitlik
source: content/A3-groups/06-symmetric-alternating/06-alt-simplicity.md
source_hash: "4b871450"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$G$ grubunun bir normal alt grubu $N$, $G$'yi daha küçük $N$ ve $G/N$ gruplarına ayırır. Böyle bir ayrımı olmayan gruplar, Bölüm 9'un kesinleştireceği anlamda, bütün sonlu grupların yapı taşlarıdır. Bu kısım $A_n$'nin $n \geq 5$ için bu yapı taşlarından biri olduğunu ispatlar.

::: definition def:alt-simple-group (Basit grup)
Normal alt grupları yalnızca $\{e\}$ ve $G$ olan $G \neq \{e\}$ grubuna **basit grup** (simple group) denir.
:::

::: lean def:alt-simple-group
:::

Mertebesi asal olan bir grup basittir, çünkü Lagrange teoremine göre alt grupları yalnızca $\{e\}$ ve grubun kendisidir. Tersine, bir değişmeli grupta her alt grup normaldir. Bu yüzden basit bir değişmeli grubun $\{e\}$ ve kendisinden başka alt grubu yoktur ve grup mertebesi asal olan devirli bir gruptur. $A_2 = \{e\}$, $A_3$ ve $A_4$ grupları aşağıdaki teoreme karşı örnek değildir: $A_2$ aşikârdır, $A_3$ mertebesi 3 olan devirli ve basit bir gruptur, $A_4$'ün ise mertebesi 4 olan normal bir alt grubu $V$ vardır (@ex:alt-classes-a4).

## $A_5$ grubu

Bir normal alt grup eşlenik sınıflarının birleşimidir: $x \in N$ ise her $g$ için $gxg^{-1} \in N$ olur. Bu, $A_5$ için hızlı bir ispat verir.

::: theorem thm:alt-a5-simple ($A_5$ basittir)
Mertebesi 60 olan $A_5$ alterne grubu basittir.
:::

::: proof
$N$, $A_5$'in bir normal alt grubu olsun. $N$, $A_5$'in sınıflarının birleşimidir ve $\{e\}$ sınıfını içerir. @eq:alt-a5-classes gereğince $|N|$, 1 ile $15$, $20$, $12$, $12$ sayılarından bazılarının toplamıdır. Olası toplamlar şunlardır:
$$ 1,\ 13,\ 16,\ 21,\ 25,\ 28,\ 33,\ 36,\ 40,\ 45,\ 48,\ 60 . $$
Lagrange teoremine göre $|N|$, 60'ı böler. 60'ın bölenleri $1, 2, 3, 4, 5, 6, 10, 12, 15, 20, 30, 60$'tır. İki listenin ortak elemanları yalnızca $1$ ve $60$'tır (@fig:alt-a5-class-sums). Demek ki $N = \{e\}$ ya da $N = A_5$.
:::

::: lean thm:alt-a5-simple
:::

::: figure fig:alt-a5-class-sums {fig=a3-alt-a5-class-sums width=1.0}
$A_5$'in bir normal alt grubunun mertebesi. Çizginin üstünde: 60'ın bölenleri. Çizginin altında: $1$ ile $15, 20, 12, 12$ sınıf büyüklüklerinden bazılarının toplamları. İki satırda da yalnızca $1$ ve $60$ vardır.
:::

Düzgün yirmiyüzlünün dönme grubu $I$ de aynı sayımla basittir. Yirmiyüzlünün 12 köşesi, 30 ayrıtı ve 20 yüzü vardır ve $I$ her köşeyi her köşeye taşır. Bir köşenin sabitleyeni, o köşeden geçen eksen etrafındaki 5 dönmenin grubudur. Bu yüzden @thm:act-orbit-stabilizer gereğince $|I| = 12 \cdot 5 = 60$ olur. @fig:alt-icosahedron-classes, birim dışındaki 59 dönmeyi eksenlerine göre ayırır. Karşılıklı köşelerden geçen 6 eksen, karşılıklı yüzlerin merkezlerinden geçen 10 eksen ve karşılıklı ayrıtların orta noktalarından geçen 15 eksen vardır.

::: figure fig:alt-icosahedron-classes {fig=a3-alt-icosahedron-classes width=1.0}
Yirmiyüzlünün dönmeleri. Solda: her türden bir eksen; iki karşılıklı köşeden geçen (mertebe 5), iki karşılıklı yüzün merkezinden geçen (mertebe 3) ve iki karşılıklı ayrıtın orta noktasından geçen (mertebe 2). Sağda: 60 dönme türlerine göre, $1 + 15 + 20 + 12 + 12 = 60$.
:::

$r$ bir eksen etrafında $\theta$ açısıyla dönme ve $g \in I$ ise $grg^{-1}$, $g$'nin eksene uygulanmasıyla bulunan eksen etrafında, yönler birlikte taşınarak, $\theta$ açısıyla dönmedir. Bir matris olarak $grg^{-1}$, $r$'ye benzerdir, dolayısıyla aynı $1 + 2\cos\theta$ izine sahiptir. Böylece $I$'nın sınıfları şunlardır.

1. Birim eleman.
2. Ayrıt eksenleri etrafındaki 15 yarım dönüş. $I$ her ayrıtı her ayrıta taşır, bu yüzden bunlar eşleniktir.
3. Yüz eksenleri etrafındaki, bir tam dönüşün üçte biri kadar olan 20 dönme. Bir eksenin bir yönünde $2\pi/3$ kadar dönme, öbür yönünde $-2\pi/3$ kadar dönmedir. $I$ her yüzü her yüze taşır, bu yüzden bu 20 dönme eşleniktir.
4. Köşe eksenleri etrafındaki $\pm 2\pi/5$ kadar 12 dönme; aynı gerekçe köşelerle uygulanınca eşleniktirler.
5. $\pm 4\pi/5$ kadar 12 dönme. İzleri olan $1 + 2\cos(4\pi/5)$, önceki sınıfın izi $1 + 2\cos(2\pi/5)$'ten farklıdır, bu yüzden iki sınıf farklıdır.

Büyüklükler $1, 15, 20, 12, 12$'dir; bunlar @eq:alt-a5-classes içindeki büyüklüklerdir ve @thm:alt-a5-simple ispatı kelimesi kelimesine uygulanır. Aslında $I \cong A_5$ olur (@exr:alt-icosahedron-a5).

## $n \geq 5$ için $A_n$ grupları

Daha büyük $n$ için sınıf büyüklükleri o kadar işe yaramaz, bu yüzden bunun yerine 3-devirlerle çalışırız. İlk adım, bütün 3-devirlerin $A_n$ içinde eşlenik olduğunu göstermektir.

::: lemma lem:alt-three-cycles-conjugate (3-devirler eşleniktir)
$n \geq 5$ olsun. Herhangi iki 3-devir $A_n$ içinde eşleniktir.
:::

::: proof
$\tau$ ve $\rho$ iki 3-devir olsun. @thm:alt-conjugacy gereğince $\sigma\tau\sigma^{-1} = \rho$ olacak biçimde $\sigma \in S_n$ vardır. $\sigma$ çift ise işimiz biter. $\sigma$ tek permütasyon ise $\tau$'nun desteği dışında iki nokta $d, e$ seçin; $n \geq 5$ olduğu için bu mümkündür. $(d\ e)$ transpozisyonu $\tau$ ile değişmelidir, bu yüzden $\sigma' = \sigma(d\ e)$ çifttir ve $\sigma'\tau\sigma'^{-1} = \sigma\tau\sigma^{-1} = \rho$ olur.
:::

::: lean lem:alt-three-cycles-conjugate
:::

::: theorem thm:alt-an-simple ($A_n$ basittir)
$n \geq 5$ için $A_n$ alterne grubu basittir.
:::

::: proof
$N \neq \{e\}$, $A_n$'nin bir normal alt grubu olsun. $N$'nin bir 3-devir içerdiğini göstereceğiz. O zaman @lem:alt-three-cycles-conjugate gereğince $N$ bütün 3-devirleri içerir ve @prop:alt-three-cycles-generate gereğince $N = A_n$ olur.

Tek bir araç kullanırız. $\sigma \in N$ ve $\rho \in A_n$ ise $\rho\sigma\rho^{-1} \in N$ olur, dolayısıyla $\rho\sigma\rho^{-1}\sigma^{-1}$ komütatörü $N$ içindedir. $N$ içinde $\sigma \neq e$ seçin ve noktaları, $\sigma$'nın devirleri en uzun devirden başlayarak $1, 2, 3, \dots$ ile başlayacak biçimde numaralandırın. Aşağıdaki her durumda noktalar sağdan sola izlenir.

1. *Uzunluğu en az 4 olan bir devir.* O zaman $\sigma = (1\ 2\ 3\ 4\ \dots)\cdots$ olur. $\rho = (1\ 2\ 3)$ ile komütatör $\rho\sigma\rho^{-1}\sigma^{-1} = (1\ 2\ 4)$ olur; bu bir 3-devirdir.
2. *Uzunluğu 3 olan en az iki devir ve daha uzun devir yok.* O zaman $\sigma = (1\ 2\ 3)(4\ 5\ 6)\cdots$ olur. $\rho = (1\ 2\ 4)$ ile komütatör $(1\ 2\ 5\ 3\ 4)$ 5-devridir. Bu devir $N$ içindedir ve ona 1. durumu uygulamak bir 3-devir verir.
3. *Uzunluğu 3 olan bir devir, diğerlerinin uzunluğu en çok 2.* O zaman $\sigma = (1\ 2\ 3)\tau$ olur; burada $\tau$, ayrık transpozisyonların $(1\ 2\ 3)$ ile değişmeli olan bir çarpımıdır. $\tau^2 = e$ olduğu için $\sigma^2 = (1\ 2\ 3)^2 = (1\ 3\ 2)$ elde ederiz; bu bir 3-devirdir.
4. *Yalnızca uzunluğu 2 olan devirler.* $\sigma$ çift olduğu için bunlardan en az iki tane vardır: $\sigma = (1\ 2)(3\ 4)\cdots$. $\rho = (1\ 2\ 3)$ ile komütatör $\xi = (1\ 3)(2\ 4)$ olur. $n \geq 5$ gerektiren $\eta = (1\ 3\ 5)$ ile $\eta\xi\eta^{-1}\xi^{-1}$ komütatörü $(1\ 5\ 3)$ olur.

Her durumda $N$ bir 3-devir içerir.
:::

::: lean thm:alt-an-simple
:::

1\. ve 4. durumlar kısa hesaplardır. 1. durumda $\sigma = (1\ 2\ 3\ 4\ a_5 \dots a_k)\tau$ yazın; burada $\tau$ diğer devirlerdir ve $1, 2, 3, 4$ noktalarına dokunmaz. O zaman @eq:alt-relabel gereğince $\rho\sigma\rho^{-1} = (2\ 3\ 1\ 4\ a_5 \dots a_k)\tau$ olur ve bunun $\sigma^{-1}$ ile çarpımı $1, 2, 4$ dışındaki her noktayı sabit tutar. @exr:alt-compute dört durumun hepsini bir programla kontrol etmenizi ister.

Teorem aynı zamanda $S_n$'nin normal alt gruplarını da verir.

::: corollary cor:alt-normal-sn ($S_n$'nin normal alt grupları)
$n \geq 5$ için $S_n$'nin normal alt grupları yalnızca $\{e\}$, $A_n$ ve $S_n$'dir.
:::

::: proof
$N$, $S_n$ içinde normal olsun. O zaman $N \cap A_n$, $A_n$ içinde normaldir, dolayısıyla $\{e\}$ ya da $A_n$'dir. $N \cap A_n = A_n$ ise $A_n \subseteq N$ olur ve $A_n$'nin indeksi 2 olduğu için $N = A_n$ ya da $N = S_n$ olur.

$N \cap A_n = \{e\}$ ise işaret $N$ üzerinde birebirdir, dolayısıyla $|N| \leq 2$ olur. $N = \{e, t\}$ olsun. O zaman $t$'nin sınıfı $\{t\}$'dir, yani $t$, $S_n$'nin merkezindedir. Ama $n \geq 3$ için $S_n$'nin merkezi aşikârdır. $\sigma \neq e$ ise $b = \sigma(a) \neq a$ olacak biçimde bir $a$ ve $a, b$'den farklı üçüncü bir $c$ noktası seçin. O zaman @eq:alt-relabel gereğince $(b\ c)\sigma(b\ c)^{-1}$, $a$'yı $c$'ye gönderir, yani $\sigma$ değildir. Demek ki $N = \{e\}$.
:::

::: lean cor:alt-normal-sn
:::

::: check chk:alt-simplicity
1. $A_5$'in mertebesi 20 olan bir normal alt grubu neden olamaz?
2. $N$, $A_6$ içinde normal olsun ve $(1\ 2)(3\ 4)$'ü içersin. İspatın 4. durumu hangi 3-devri üretir?
3. $S_4$, @cor:alt-normal-sn için bir karşı örnek midir? $S_4$'ün $\{e\}$, $A_4$ ve $S_4$ dışında bir normal alt grubunu söyleyin.
:::
