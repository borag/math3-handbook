---
title: "Diyagramların kök sistemleri"
source: content/A9-lie-algebras/09-dynkin-classification/06-dynk-construction.md
source_hash: "97349c3f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 9.1'in birinci sorusu cevaplandı. Şimdi dokuz tipin her birinin ortaya çıktığını gösteriyoruz. Klasik seriler de $G_2$ de tamamlandı. Geriye dört kök sistemi kalır ve dördü de koordinatları tam sayı ya da yarım tam sayı olan vektörlerden gelir.

## Taban için bir test

Birçok vektör arasından basit kökleri bulmak için tek bir doğrusal fonksiyon kullanırız.

::: lemma lem:dynk-base-test (Taban için bir test) {lean="none: needs Weyl chambers and the generation by simple reflections, which Mathlib does not have"}
$\Phi$, $E$ içinde rankı $n$ olan bir kök sistemi ve $\gamma \in E$, her $\beta \in \Phi$ için $(\gamma, \beta)$ bir tam sayı olacak ve $0$ olmayacak biçimde bir vektör olsun. $\alpha_1, \dots, \alpha_n$, $(\gamma, \alpha_i) = 1$ olan $n$ farklı kök ise $\Phi$'nin bir tabanını oluşturur. Bir $\beta$ kökünün bu tabana göre yüksekliği $(\gamma, \beta)$'dır.
:::

::: proof
$\gamma$ vektörü düzenlidir. Bir $\beta \in \Phi^+(\gamma)$ pozitif kökü için $(\gamma, \beta) \geq 1$'dir, dolayısıyla iki pozitif kökün toplamının değeri en az $2$'dir. Demek ki $\alpha_i$ böyle bir toplam değildir ve $\alpha_i \in \Delta(\gamma)$'dır. @thm:rsys-base-exists gereğince $\Delta(\gamma)$ bir tabandır, dolayısıyla $n$ elemanı vardır ve $\{\alpha_1, \dots, \alpha_n\}$'dir. $\beta = \sum k_i\alpha_i$ ise $(\gamma, \beta) = \sum k_i$'dir.
:::

## $F_4$ ve $E_8$

::: proposition prop:dynk-exceptional-roots ($F_4$, $E_8$, $E_7$ ve $E_6$ kök sistemleri) {lean="none: Mathlib does not construct the root systems F4, E6, E7 and E8 from lattices"}
Bir koşul verilen yerler dışında, aşağıdaki listelerde bütün işaret seçimleri bulunur.

1. $i < j$ olan $24$ tane $\pm\varepsilon_i \pm \varepsilon_j$ vektörü ile $24$ tane $\pm\varepsilon_i$ ve $\tfrac12(\pm\varepsilon_1 \pm \varepsilon_2 \pm \varepsilon_3 \pm \varepsilon_4)$ vektörü $\mathbb{R}^4$ içinde bir kök sistemi oluşturur. Bu sistemde
$$ \varepsilon_2 - \varepsilon_3, \quad \varepsilon_3 - \varepsilon_4, \quad \varepsilon_4, \quad \tfrac12(\varepsilon_1 - \varepsilon_2 - \varepsilon_3 - \varepsilon_4) $$
kökleri, diyagramı $F_4$ olan bir taban oluşturur.
2. $i < j$ olan $112$ tane $\pm\varepsilon_i \pm \varepsilon_j$ vektörü ile eksi işaretlerinin sayısı çift olan $128$ tane $\tfrac12\sum_{i=1}^8 \pm\varepsilon_i$ vektörü $\mathbb{R}^8$ içinde bir kök sistemi oluşturur. Bu sistemde
$$ \alpha_1 = \tfrac12(\varepsilon_1 + \varepsilon_8) - \tfrac12(\varepsilon_2 + \dots + \varepsilon_7), \quad \alpha_2 = \varepsilon_1 + \varepsilon_2, \quad \alpha_i = \varepsilon_{i-1} - \varepsilon_{i-2} \ (3 \leq i \leq 8) $$ {#eq:dynk-e8-base}
kökleri, diyagramı $E_8$ olan bir taban oluşturur.
3. $E_8$'in, $\delta = \varepsilon_7 + \varepsilon_8$ köküne ortogonal olan kökleri, rankı $7$ olan, $126$ köklü ve tabanı $\alpha_1, \dots, \alpha_7$ olan bir kök sistemi oluşturur. Diyagramı $E_7$'dir.
4. $E_8$'in, $\delta$'ya ve $\delta' = \varepsilon_6 - \varepsilon_7$'ye ortogonal olan kökleri, rankı $6$ olan, $72$ köklü ve tabanı $\alpha_1, \dots, \alpha_6$ olan bir kök sistemi oluşturur. Diyagramı $E_6$'dır. $\delta$ ve $\delta'$ kökleri bir $A_2$ kök sistemi üretir.
:::

::: proof
*$E_8$ için aksiyomlar.* $M$, $\mathbb{R}^8$ içinde, koordinatlarının hepsi tam sayı olan ya da hepsi $\tfrac12 + \mathbb{Z}$ içinde olan ve koordinatlarının toplamı çift sayı olan vektörlerin kümesi olsun. Böyle vektörlerin toplamları ve farkları yine $M$'dedir. Bütün $x, y \in M$ için $(x, y) \in \mathbb{Z}$ olduğunu iddia ediyoruz. İkisinin de koordinatları tam sayıysa bu açıktır. Koordinatları yarım tam sayı olan bir vektörü, $h = \tfrac12(1, \dots, 1)$ ve $a_i$ tam sayıları ile $h + a$ biçiminde yazın. Toplamı $4 + \sum a_i$'dir, dolayısıyla $\sum a_i$ çift sayıdır. Koordinatları tam sayı olan bir $y \in M$ vektörü için $(h + a, y) = \tfrac12\sum y_i + (a, y) \in \mathbb{Z}$ elde ederiz. Koordinatları yarım tam sayı olan iki vektör için $(h + a, h + b) = 2 + \tfrac12\sum a_i + \tfrac12\sum b_i + (a, b) \in \mathbb{Z}$'dir.

$\Phi = \{v \in M : (v, v) = 2\}$ olsun. $\Phi$'nin koordinatları tam sayı olan bir vektörünün iki koordinatı $\pm1$'dir ve bunlardan $\binom82 \cdot 4 = 112$ tane vardır. Koordinatları yarım tam sayı olan bir vektörde her kare en az $\tfrac14$'tür ve $8 \cdot \tfrac14 = 2$'dir. Demek ki bütün koordinatlar $\pm\tfrac12$'dir. $m$ eksi işareti varsa toplam $4 - m$'dir, dolayısıyla $m$ çift sayıdır ve böyle $2^7 = 128$ vektör vardır. Demek ki $\Phi$, 2. maddedeki kümedir. Sonludur, $\mathbb{R}^8$'i gerer ve $0$'ı içermez. $v$ ile $cv$, $\Phi$'de ise $c^2 = 1$'dir ve (R2) geçerlidir. $\alpha, \beta \in \Phi$ için $\langle\beta, \alpha\rangle = (\beta, \alpha) \in \mathbb{Z}$'dir. Demek ki $s_\alpha(\beta) = \beta - \langle\beta, \alpha\rangle\alpha$, $M$'dedir ve uzunluğu $\beta$'nınkiyle aynıdır. Demek ki $\Phi$'dedir.

*$E_8$'in tabanı.* $\gamma = (0, 1, 2, 3, 4, 5, 6, 23)$ olsun. $\gamma$'nın koordinatları birbirinden farklı ve $\geq 0$ olduğundan, $i < j$ için $(\gamma, \pm\varepsilon_i \pm \varepsilon_j)$ sayıları tam sayıdır ve $0$ değildir. $\gamma$'nın koordinatlarının toplamı $44$'tür. Demek ki koordinatların işaretlerle alınan bir toplamı çift sayıdır ve $23 > 0 + 1 + \dots + 6 = 21$ olduğundan $0$ değildir. Demek ki $(\gamma, \beta)$, bütün kökler için sıfırdan farklı bir tam sayıdır. $(\gamma, \alpha_1) = \tfrac12(0 + 23 - 21) = 1$ ve $(\gamma, \alpha_2) = 0 + 1 = 1$'dir ve öteki $\alpha_i$'ler $0, 1, \dots, 6$ dizisindeki komşuların farklarını verir. @lem:dynk-base-test gereğince bir tabanımız vardır.

Bütün köklerin uzunluğu $\sqrt2$'dir, dolayısıyla $c_{ij} = (\alpha_i, \alpha_j)$'dir. $\alpha_3, \dots, \alpha_8$ kökleri bir zincir oluşturur. $\alpha_2$ kökünün $\alpha_3 = \varepsilon_2 - \varepsilon_1$ ile çarpımı $1 - 1 = 0$, $\alpha_4 = \varepsilon_3 - \varepsilon_2$ ile çarpımı $-1$, sonrakilerle çarpımı $0$'dır. $\alpha_1$ kökünün $\alpha_2$ ile çarpımı $\tfrac12 - \tfrac12 = 0$, $\alpha_3$ ile çarpımı $-\tfrac12 - \tfrac12 = -1$, sonrakilerle çarpımı $0$'dır. Demek ki diyagram, $2$ köşesi $4$ ile birleştirilmiş olan $1, 3, 4, 5, 6, 7, 8$ zinciridir. Bu, $E_8$'dir.

*$F_4$.* $M'$, $\mathbb{R}^4$ içinde, koordinatlarının hepsi tam sayı olan ya da hepsi $\tfrac12 + \mathbb{Z}$ içinde olan vektörlerin kümesi olsun. Toplama ve çıkarma altında kapalıdır. $\Phi$, $(v, v) \in \{1, 2\}$ olan $v \in M'$ vektörlerinin kümesi olsun. $\Phi$'deki, koordinatları tam sayı olan vektörler $\pm\varepsilon_i$ ve $\pm\varepsilon_i \pm \varepsilon_j$'dir. Yarım tam sayı koordinatlar için $(v, v)$, dört tek sayının karelerinin toplamının $\tfrac14$ katıdır. Bir tek sayının karesi $1$'dir, ya da $9$ veya daha büyüktür. Demek ki toplam $4$'tür ya da en az $12$'dir ve $(v, v) \in \{1, 2\}$ koşulu, koordinatları $\pm\tfrac12$ olan $16$ vektörü bırakır. Demek ki $\Phi$, 1. maddedeki kümedir.

Bu küme (R1)'i sağlar. $v$ ile $cv$, $\Phi$'de ise $c^2 \in \{\tfrac12, 1, 2\}$'dir ve koordinatlar rasyonel olduğundan $c$ rasyoneldir. Demek ki $c = \pm1$'dir. (R4) için $\alpha, \beta \in \Phi$ olsun. $(\alpha, \alpha) = 1$ ise $\langle\beta, \alpha\rangle = 2(\beta, \alpha)$'dır. Bu bir tam sayıdır, çünkü bütün $x, y \in M'$ için $2(x, y) \in \mathbb{Z}$'dir: koordinatları yarım tam sayı olan iki vektör için $(x, y)$, $\tfrac14 + \tfrac12\mathbb{Z}$ içindeki dört sayının toplamıdır. $(\alpha, \alpha) = 2$ ise $\alpha = \pm\varepsilon_i \pm \varepsilon_j$ ve $\langle\beta, \alpha\rangle = (\beta, \alpha) = \pm\beta_i \pm \beta_j \in \mathbb{Z}$'dir. Demek ki $s_\alpha(\beta) \in M'$'dür, uzunluğu $\beta$'nınkidir ve (R3) geçerlidir.

Taban için $\gamma = (8, 3, 2, 1)$ alın. Bunun $\Phi$'nin koordinatları tam sayı olan vektörleriyle çarpımları $\pm8, \pm3, \pm2, \pm1$ ve bunlardan ikisinin toplamları ve farklarıdır, dolayısıyla $0$ değildir. Koordinatların toplamı $14$'tür. Demek ki $\tfrac12(\pm8 \pm 3 \pm 2 \pm 1)$ bir tam sayıdır ve $8 > 6$ olduğundan $0$ değildir. Dört vektörün değerleri $3 - 2$, $2 - 1$, $1$ ve $\tfrac12(8 - 6)$'dır; hepsi $1$'e eşittir. @lem:dynk-base-test gereğince bir taban oluştururlar. Komşuların iç çarpımları $-1$, $-1$ ve $-\tfrac12$'dir, öteki çarpımlar $0$'dır ve uzunlukların kareleri $2, 2, 1, 1$'dir. Demek ki $c_{12} = c_{21} = -1$, $c_{23} = -2$, $c_{32} = -1$ ve $c_{34} = c_{43} = -1$'dir. Bu, @ex:dynk-read-f4 örneğindeki matristir.

*$E_7$ ve $E_6$.* $W$, $\mathbb{R}^8$'in bir alt uzayı olsun. $E_8$'in $W$'deki kökleri, gerdikleri uzayda bir kök sistemi oluşturur: (R2) ve (R4) kalıtılır ve $\alpha, \beta \in W$ için $s_\alpha(\beta) \in W$'dir. 3. maddede $W$, $\delta$'nın ortogonal tümleyenidir. $(\delta, \alpha_1) = -\tfrac12 + \tfrac12 = 0$ olduğunu, $\delta$'nın $\alpha_2, \dots, \alpha_7$'ye ortogonal olduğunu ve $(\delta, \alpha_8) = 1$ olduğunu kontrol ederiz. Demek ki bir $\beta = \sum k_i\alpha_i$ kökü için $(\delta, \beta) = k_8$'dir. Demek ki ancak ve ancak $k_8 = 0$ ise $\beta \in W$'dir ve $\alpha_1, \dots, \alpha_7$, $W$'de (B1) ve (B2)'yi sağlar. Diyagramları, $8$ köşesi çıkarılmış $E_8$, yani $E_7$'dir. 4. maddede ayrıca $i \leq 6$ için $(\delta', \alpha_i) = 0$ ve $(\delta', \alpha_7) = 1$'dir. Demek ki ikisine de ortogonal olan köklerde $k_7 = k_8 = 0$'dır ve $\alpha_1, \dots, \alpha_6$, diyagramı $E_6$ olan bir tabandır. $(\delta, \delta') = -1$ olduğundan $\pm\delta$, $\pm\delta'$, $\pm(\delta + \delta')$ kökleri bir $A_2$ kök sistemi oluşturur.

*Sayılar.* Bir kök, son koordinatları $x_7 = -x_8$'i sağlıyorsa $\delta$'ya ortogonaldir. Bunlar, $i < j \leq 6$ olan $4 \cdot \binom62 = 60$ tane $\pm\varepsilon_i \pm \varepsilon_j$ kökü, iki $\pm(\varepsilon_7 - \varepsilon_8)$ kökü ve koordinatları yarım tam sayı olan $2 \cdot 2^5 = 64$ köktür. Toplam $126$'dır. Kök $\delta'$'ye de ortogonalse $x_6 = x_7 = -x_8$'dir. Bu özelliği olan, koordinatları tam sayı olan vektörlerde $x_6 = x_7 = x_8 = 0$'dır ve bunlardan $4 \cdot \binom52 = 40$ tane vardır. Ötekiler için $x_6$'nın $2$ seçimi ve ilk beş işaretin $2^4$ seçimi, dolayısıyla $32$ kök vardır. Toplam $72$'dir.
:::

$E_8$ için verilen ispat, Bölüm 7'de $D_n$ için verileni izler. Toplama altında kapalı bir kümedeki, uzunluğu $\sqrt2$ olan bütün vektörleri alırız. $\mathbb{R}^8$ içinde küme, koordinatları yarım tam sayı olan vektörleri de içerebilir ve bütün çarpımlar tam sayı olarak kalır. @fig:dynk-f4 ve @fig:dynk-e8-petrie içindeki resimler $F_4$ ile $E_8$'i bir düzlemde gösterir.

::: figure fig:dynk-f4 {fig=a9-dynk-f4 width=0.62}
$F_4$'ün $48$ kökü, dört basit yansımanın bir çarpımının $30^\circ$ döndürdüğü bir düzlemde. $24$ uzun kök siyah, $24$ kısa kök renkli çizilmiştir. Her tür, $12$ noktalı iki çember oluşturur.
:::

::: figure fig:dynk-e8-petrie {fig=a9-dynk-e8-petrie width=0.8}
$E_8$'in $240$ kökü, sekiz basit yansımanın bir çarpımının $12^\circ$ döndürdüğü düzlemde. Bunlar, her birinde $30$ kök bulunan sekiz çember üzerindedir. Aralarındaki açı $60^\circ$ ise bir çizgi, dış çemberin iki kökünü ya da dış çemberin bir köküyle sonraki çemberin bir kökünü birleştirir.
:::

@fig:dynk-e8-petrie içindeki $30$ sayısı, $E_8$'in sekiz basit yansımasının bir çarpımının mertebesidir. Bölüm 8 buna Coxeter sayısı der ve onu her tip için listeler (@prop:wgrp-coxeter-table). Resim için program bu çarpımın kuvvetlerini hesaplar ve birim dönüşüm olan ilk kuvvet $30$. kuvvettir.

## Dokuz tipin hepsi

::: theorem thm:dynk-root-systems (İndirgenemez kök sistemleri ve diyagramlar) {lean="none: needs the classification of Dynkin diagrams, which Mathlib does not have"}
1. @thm:dynk-diagrams teoreminin dokuz tipinin her biri için, bu diyagrama sahip bir tabanı olan indirgenemez bir kök sistemi vardır.
2. Farklı tiplerdeki kök sistemleri izomorf değildir. İndirgenemez bir kök sisteminin bütün tabanlarının Dynkin diyagramı aynıdır.

Demek ki Dynkin diyagramı, izomorfizma farkıyla indirgenemez kök sistemleri ile dokuz tip arasında birebir örten bir eşleme verir.
:::

::: proof
1. $A_n$, $B_n$, $C_n$ ve $D_n$ için @prop:rsys-classical ve @ex:dynk-classical-matrices alın. $G_2$ için @ex:rsys-g2-coordinates alın; onun iki kökü, Kısım 7.7'nin gösterdiği gibi bir taban oluşturur. Öteki dördü @prop:dynk-exceptional-roots içindedir. Diyagramlar bağlantılıdır, dolayısıyla @prop:dynk-connected gereğince kök sistemleri indirgenemezdir.

2. İzomorf kök sistemlerinin rankı ve kök sayısı aynıdır. Demek ki Kısım 9.1'deki tablonun sayılarını eşit $n$ rankı için karşılaştırırız. $n(n + 1) = 2n^2$ yalnızca $n = 1$ için, $n(n + 1) = 2n(n - 1)$ ise yalnızca $n = 3$ için geçerlidir ve orada $D_n$ listede değildir. İstisnai tiplerin rankları $2$, $4$, $6$, $7$ ve $8$'dir. Orada klasik sayılar rank $2$'de $6, 8$ ve rank $4$'te $20, 32, 24$'tür. Rank $6$, $7$ ve $8$'de $42, 72, 60$, sonra $56, 98, 84$, sonra da $72, 128, 112$'dir. Demek ki her $n \geq 3$ rankında yalnızca $B_n$ ile $C_n$'nin sayıları aynıdır; rank $6$'da $72$ ile $E_6$'nınki de aynıdır.

Bir izomorfizma eşleme sayılarını korur. Demek ki $|\langle\beta, \alpha\rangle| \geq 2$ olan bir $\beta \neq \pm\alpha$ kökünün var olduğu $\alpha$ köklerinin $s$ sayısını da korur. @prop:rsys-pairs gereğince böyle bir $\alpha$, $\beta$'dan kısadır. $B_n$'de bunlar $\pm\varepsilon_i$ kökleridir, dolayısıyla $s = 2n$'dir. $C_n$'de bunlar $\pm\varepsilon_i \pm \varepsilon_j$ kökleridir, dolayısıyla $s = 2n(n - 1)$'dir. $E_6$'da bütün köklerin uzunluğu aynıdır, dolayısıyla $s = 0$'dır. $n \geq 3$ için bu sayılar farklıdır.

Şimdi $\Phi$ indirgenemez olsun ve iki tabanı verilsin. @thm:dynk-diagrams gereğince iki diyagram da listededir. @thm:dynk-cartan-determines gereğince $\Phi$, 1. maddedeki iki tipin her birinin kök sistemine izomorftur. Demek ki iki tip eşittir. Son cümle için, @thm:dynk-cartan-determines diyagramları aynı olan kök sistemlerinin izomorf olduğunu, 1. madde de her tipin ortaya çıktığını gösterir.
:::

Demek ki indirgenemez bir kök sisteminin tipi iyi tanımlıdır. İndirgenebilir bir kök sisteminin tipi, $A_1 \times A_1$'deki gibi, parçalarının tiplerinin listesidir.

## En yüksek kök

Bölüm 7'deki, $G_2$'nin Hasse diyagramında en üstte yalnız bir kök vardır. Bu, her indirgenemez kök sistemi için doğrudur.

::: definition def:dynk-highest-root (En yüksek kök)
$\Phi$ indirgenemez ve $\Delta$ onun bir tabanı olsun. Yüksekliği en büyük olan $\theta$ pozitif köküne $\Phi$'nin $\Delta$'ya göre **en yüksek kök**ü (highest root) denir.
:::

::: lean def:dynk-highest-root
:::

::: proposition prop:dynk-highest (En yüksek kök biriciktir) {lean="none: the uniqueness of the highest root needs a long argument on irreducible root systems; Mathlib does not have it"}
$\Phi$ indirgenemez ve $\alpha_1, \dots, \alpha_n$ onun bir tabanı olsun. Hiçbir $\theta + \alpha_i$'nin kök olmadığı tek bir $\theta$ pozitif kökü vardır. $\theta$'nın bütün katsayıları pozitiftir. Her $\beta$ kökü için $\theta - \beta$ farkı, basit köklerin $\geq 0$ tam sayı katsayılı bir bileşimidir.
:::

::: proof
$\theta = \sum k_i\alpha_i$, hiçbir $\theta + \alpha_i$ kök olmayacak biçimde bir pozitif kök olsun. Yüksekliği en büyük olan bir kökün bu özelliği vardır. @cor:rsys-difference gereğince her $i$ için $(\theta, \alpha_i) \geq 0$'dır, dolayısıyla her $\beta$ pozitif kökü için $(\theta, \beta) \geq 0$'dır.

*Katsayılar pozitiftir.* $I$, $k_i > 0$ olan $i$'lerin kümesi olsun ve $j \notin I$ olsun. O zaman $(\theta, \alpha_j) = \sum_{i \in I} k_i(\alpha_i, \alpha_j)$, $\leq 0$ olan sayıların bir toplamıdır ve $\geq 0$'dır. Demek ki her terim $0$'dır ve $\alpha_j$, $i \in I$ olan bütün $\alpha_i$'lere ortogonaldir. @prop:rsys-irreducible-base gereğince böyle bir $j$ yoktur.

*$\delta$ bir pozitif kök olmak üzere hiçbir $\theta + \delta$ kök değildir.* Böyle bir $\delta$ olduğunu varsayalım ve yüksekliği en küçük olan birini alalım. Bu kök basit değildir. @prop:rsys-add-simple gereğince, $\delta_1$ bir pozitif kök olmak üzere $\delta = \delta_1 + \alpha_i$'dir. $\sigma = \theta + \delta$ olsun. O zaman $(\sigma, \delta) = (\theta, \delta) + (\delta, \delta) > 0$'dır, dolayısıyla $(\sigma, \delta_1) > 0$ ya da $(\sigma, \alpha_i) > 0$'dır. Birinci durumda @cor:rsys-difference gereğince $\sigma - \delta_1 = \theta + \alpha_i$ bir köktür, ki bu yanlıştır. İkinci durumda $\sigma - \alpha_i = \theta + \delta_1$ bir köktür, ama $\delta_1$'in yüksekliği $\delta$'nınkinden küçüktür. İki durum da olanaksızdır.

*Yalnızca bir tane vardır.* $\theta' = \sum k'_i\alpha_i$ bu özelliği olan başka bir kök olsun. O zaman $(\theta, \theta') = \sum k'_i(\theta, \alpha_i)$'dir; burada bütün $k'_i > 0$ ve bütün terimler $\geq 0$'dır. $\theta \neq 0$ olduğundan terimlerin en az biri $0$'dan farklıdır. Demek ki $(\theta, \theta') > 0$'dır ve $\theta - \theta'$ bir köktür. Pozitifse $\theta' + (\theta - \theta')$ bir köktür ve bu, $\theta'$ için son adımla çelişir. Negatifse $\theta$ ile $\theta'$'nün yerlerini değiştirin.

*Fark.* $\beta$ bir pozitif kök olsun. Sonuç bir kök olduğu sürece $\beta$'ya basit kökler ekleriz. Sonlu sayıda kök olduğundan bu sona erer ve $\theta$'da sona erer. Demek ki $\theta - \beta$, basit köklerin bir toplamıdır. Negatif bir $\beta$ kökü için $\theta$'ya $-\beta$'yı ekleyin.
:::

Son adım aynı zamanda bir algoritmadır. İçindeki hiçbir seçim yanlış olamaz.

::: algorithm alg:dynk-highest-root (En yüksek kök)
Girdi: indirgenemez bir kök sisteminin Cartan matrisi. Çıktı: en yüksek kökün katsayıları.

1. Bütün pozitif kökleri @thm:dynk-cartan-determines teoreminin ispatındaki gibi bulun.
2. $\beta = \alpha_1$ ile başlayın. Bir $\beta + \alpha_i$ kök olduğu sürece $\beta$'nın yerine $\beta + \alpha_i$ koyun.
3. $\beta$'yı döndürün.
:::

```go file=examples/A9/dynkin/dynkin.go region=highest
for grown := true; grown; {
    grown = false
    for i := range beta {
        if up := add(beta, i, 1); roots.Has(up) {
            beta, grown = up, true
        }
    }
}
```

Tablo, $k_1, \dots, k_n$ katsayılarını @fig:dynk-opening içindeki numaralamayla verir. Koordinatlar bu bölümün ve Bölüm 7'nin tabanlarına aittir.

| Tip | En yüksek kök | Katsayılar | Yükseklik |
| --- | --- | --- | --- |
| $A_n$ | $\varepsilon_1 - \varepsilon_{n+1}$ | $1, 1, \dots, 1$ | $n$ |
| $B_n$ | $\varepsilon_1 + \varepsilon_2$ | $1, 2, \dots, 2$ | $2n - 1$ |
| $C_n$ | $2\varepsilon_1$ | $2, \dots, 2, 1$ | $2n - 1$ |
| $D_n$ | $\varepsilon_1 + \varepsilon_2$ | $1, 2, \dots, 2, 1, 1$ | $2n - 3$ |
| $E_6$ | $\tfrac12(1, 1, 1, 1, 1, -1, -1, 1)$ | $1, 2, 2, 3, 2, 1$ | $11$ |
| $E_7$ | $\varepsilon_8 - \varepsilon_7$ | $2, 2, 3, 4, 3, 2, 1$ | $17$ |
| $E_8$ | $\varepsilon_7 + \varepsilon_8$ | $2, 3, 4, 6, 5, 4, 3, 2$ | $29$ |
| $F_4$ | $\varepsilon_1 + \varepsilon_2$ | $2, 3, 4, 2$ | $11$ |
| $G_2$ | $-\varepsilon_1 - \varepsilon_2 + 2\varepsilon_3$ | $3, 2$ | $5$ |

Bir satırı kontrol etmek için üç şeyi görmek yeter. Vektör, uzunluğu en büyük olan köklerden biridir; bu katsayılarla alınan toplamdır ve bütün basit köklerle çarpımları $\geq 0$'dır. O zaman $\theta + \alpha_i$, $\theta$'dan uzundur, dolayısıyla kök değildir ve @prop:dynk-highest uygulanır. Uzunluk önemlidir: $B_n$'de kısa olan $\varepsilon_1$ kökünün de bütün basit köklerle çarpımları $\geq 0$'dır. $E_8$'de en yüksek kök $\delta$'nın kendisidir. $\alpha_8$ dışındaki bütün basit köklere ortogonaldir ve bu, ona ortogonal olan köklerin neden $E_7$'yi oluşturduğunu açıklar.

Uzun kökler, $G_2$'yi kurmanın ikinci bir yolunu verir (@fig:dynk-g2-in-a2). $A_2$ altıgenini alın ve daha küçük bir altıgen ekleyin. Bunun köşeleri, $0$'ın iki komşu kökle oluşturduğu altı üçgenin merkezleridir. Aynı biçimde $F_4$, uzun kökleri olarak $D_4$'ü içerir ve @exr:dynk-f4 alıştırması oradan başlar.

::: figure fig:dynk-g2-in-a2 {fig=a9-dynk-g2-in-a2 width=0.58}
İki altıgen olarak $G_2$. Siyah çizilen uzun kökler, basit kökleri $\alpha_2$ ve $3\alpha_1 + \alpha_2$ olan bir $A_2$ kök sistemi oluşturur. Renkli çizilen kısa kökler, dış altıgendeki iki komşunun toplamlarının üçte biridir. Demek ki $2\alpha_1 + \alpha_2$, renkli üçgenin merkezidir. En yüksek kök $3\alpha_1 + 2\alpha_2$'dir.
:::

::: check chk:dynk-construction
1. $F_4$'ün kaç pozitif kökü vardır ve kök sistemi bu olan yarı basit bir Lie cebirinin boyutu nedir?
2. $B_3$'ün hangi kökleri en yüksek köküne ortogonaldir? Bu kök sisteminin tipi nedir?
3. $F_4$'ün en yüksek kökü uzundur. $\gamma = (8, 3, 2, 1)$ yardımıyla, yüksekliği en büyük olan kısa pozitif kökü bulun.
:::
