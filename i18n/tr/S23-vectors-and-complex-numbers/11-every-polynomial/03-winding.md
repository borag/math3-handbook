---
title: Neden doğrudur
source: content/S23-vectors-and-complex-numbers/11-every-polynomial/03-winding.md
source_hash: "3dd0c346"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, birçok modern kitapta kullanılan bir fikirle her polinomun neden bir kökü olduğunu açıklar. Bir çember üzerinde yürüyün ve polinomun yürüyüşü nereye götürdüğüne bakın. Açıklama, sonraki ciltlerin ispatladığı iki temel bilgiyi kullanır ve bunların nerede devreye girdiğini söyleriz.

## Çemberler ve görüntüleri

$p(z) = z^3 - z + 1$ polinomunu yine ele alın. $z$, $|z| = r$ çemberi üzerinde saat yönünün tersine bir kez dolaşsın. O zaman $w = p(z)$ noktası, ikinci bir düzlemde kapalı bir eğri boyunca yürür. Bu eğri çemberin görüntüsüdür. @fig:fta-circles üç çemberi, @fig:fta-winding ise onların görüntülerini gösteriyor.

::: figure fig:fta-circles {fig=s23-fta-circles width=0.5}
$|z| = 0.5$, $|z| = 1$ ve $|z| = 2$ çemberleri ile $z^3 - z + 1$ polinomunun üç kökü. Küçük çemberin içinde kök yoktur, ortadaki çemberin içinde iki kök vardır, büyük çemberin içinde üç kök vardır.
:::

::: figure fig:fta-winding {fig=s23-fta-winding width=1.0}
@fig:fta-circles içindeki üç çemberin $p(z) = z^3 - z + 1$ altındaki $p(z)$ görüntüleri. Her resim kendi ölçeğindedir. Eğri üzerindeki nokta $p(r)$ başlangıcıdır ve ok yönü gösterir. Eğri $0$ noktasının çevresini (a)'da sıfır kez, (b)'de iki kez, (c)'de üç kez dolaşır.
:::

Her eğrinin $0$ noktasının çevresini kaç kez dolaştığını sayın. (a)'daki küçük görüntü $p(0) = 1$ yakınında kalır ve $0$'ı dolaşmaz. (c)'deki büyük görüntü, $z^3$'ün görüntüsü gibi $0$'ı üç kez dolaşır. İkisinin arasında sayı değişir. @fig:fta-circles içindeki resimde $|z| = 1$ çemberinin içinde iki kök vardır ve (b) eğrisi $0$'ı iki kez dolaşır.

$0$ çevresindeki dönüş sayısına [dolanım sayısı]{.idx} denir. Onu ölçmek için yürüyüş boyunca $w = p(z)$ değerinin [[argument|argümanını]] izleyin. Argüman $\pi$'yi geçtiğinde $2\pi$ kadar geriye sıçramayın. Argüman sürekli büyüsün ya da küçülsün. Yürüyüşün sonunda $w$ başlangıca döner, bu yüzden argümanın toplam değişimi $2\pi$'nin tam katıdır. Dolanım sayısı şudur:
$$ \frac{\text{şu ifadenin argümanındaki toplam değişim: } p(z)}{2\pi}. $$ {#eq:fta-winding}
Bu sayı yalnızca eğri $0$'dan geçmiyorsa tanımlıdır, çünkü $0$'ın argümanı yoktur. Bu kısımdaki resimler bu yolla yapıldı: bilgisayar, eğrinin 720 noktası arasındaki küçük argüman değişimlerini toplar.

İki durum için bilgisayara gerek yoktur. $w = z^n$ ve $z = r(\cos t + i\sin t)$ ise De Moivre formülüne göre $w = r^n(\cos nt + i\sin nt)$ olur. $t$, $0$'dan $2\pi$'ye giderken $w$'nin argümanı $nt$, $2\pi n$ kadar artar. Yani $z^n$, $0$'ın çevresini $n$ kez dolaşır. $a_n \ne 0$ için $a_n z^n$ de öyle. $w$, içinde $0$ olmayan bir dairenin içinde kalırsa $w$'nin argümanı tam bir tur yapamaz ve dolanım sayısı $0$ olur.

## Küçük çemberler

$p(z) = a_n z^n + \dots + a_1 z + a_0$ polinomunun derecesi $n \ge 1$ olsun. $a_0 = 0$ ise $p(0) = 0$ olur ve $0$ bir köktür. O hâlde $a_0 \ne 0$ alalım.

::: lemma lem:fta-small (Küçük çemberler)
$a_0 \ne 0$ olsun, $L = |a_1| + |a_2| + \dots + |a_n|$ olsun ve $0 < r \le 1$ sayısı $r L < |a_0|$ koşulunu sağlasın. $|z| = r$ çemberi üzerinde $p(z)$ görüntüsü, merkezi $a_0$ ve yarıçapı $|a_0|$ olan dairenin içinde kalır. Bu yüzden görüntünün dolanım sayısı $0$'dır.
:::

::: proof
$|z| = r \le 1$ için $k \ge 1$ olduğunda $|z^k| = r^k \le r$ olur. Karmaşık sayılar için üçgen eşitsizliği şunu verir:
$$ |p(z) - a_0| = |a_n z^n + \dots + a_1 z| \le |a_n|\,r + \dots + |a_1|\,r = rL < |a_0|. $$
Yani $p(z)$ dairenin içindedir. $0$ noktası merkeze $|a_0|$ uzaklıktadır, bu yüzden dairenin içinde değildir.
:::

::: lean lem:fta-small
:::

## Büyük çemberler

Büyük bir çember üzerinde $a_n z^n$ terimi, diğer bütün terimlerin toplamından büyüktür.

::: lemma lem:fta-large (Büyük çemberler)
$M = |a_0| + |a_1| + \dots + |a_{n - 1}|$ olsun ve $R > 1$ ve $R > \frac{M}{|a_n|}$ olsun. O zaman $|z| = R$ çemberi üzerinde şu eşitsizlik geçerlidir:
$$ |p(z) - a_n z^n| < |a_n z^n|, $$ {#eq:fta-leash}
ve $p(z)$ görüntüsü $0$'ın çevresini $n$ kez dolaşır.
:::

::: proof
$|z| = R > 1$ ve $k \le n - 1$ için $|z^k| = R^k \le R^{n - 1}$ olur. Bu yüzden şu eşitsizlik geçerlidir:
$$ |p(z) - a_n z^n| \le |a_{n - 1}|\,R^{n - 1} + \dots + |a_0|\,R^{n - 1} = M R^{n - 1} < |a_n|\,R \cdot R^{n - 1} = |a_n z^n|. $$
Dolanım sayısı için $u = a_n z^n$ ve $w = p(z)$ olsun, $q = \frac{w}{u}$ alalım. @eq:fta-leash gereğince $|q - 1| < 1$ olur, yani $q$ merkezi $1$ ve yarıçapı $1$ olan dairenin içinde kalır. Bu dairenin içinde $0$ yoktur, bu yüzden $q$'nun dolanım sayısı $0$'dır. $w = u\,q$ değerinin argümanı, $u$'nun argümanı ile $q$'nun argümanının toplamıdır. Yürüyüş boyunca birincisi $2\pi n$, ikincisi $0$ kadar değişir. Yani $w$, $0$'ın çevresini $n$ kez dolaşır.
:::

::: lean lem:fta-large
:::

@fig:fta-leash içindeki resim, lemmayı $z^3 - z + 1$ ve $R = 2$ için gösteriyor. Yarıçapı $8$ olan çember üzerinde bir ağacın çevresinde üç kez yürüyen bir kişiyi düşünün. Yanında en çok $3$ uzunluğunda bir tasmayla bir köpek var. Köpek, yarıçapları $5$ ile $11$ arasındaki halkada kalır. Ağacı geçemez, bu yüzden o da ağacın çevresini üç kez dolaşır.

::: figure fig:fta-leash {fig=s23-fta-leash width=0.5}
$|z| = 2$ üzerinde $z^3$ noktası, yarıçapı $8$ olan kesik çizgili çemberin çevresini üç kez dolaşır. $p(z) = z^3 - z + 1$ noktası ona $|1 - z| \le 3$ uzaklığından fazla uzaklaşmaz ve renkli halkanın içinde kalır, bu yüzden o da $0$'ın çevresini üç kez dolaşır.
:::

## Sıfırdan n'ye

Şimdi $p$ polinomunun derecesinin $n \ge 1$ olduğunu ve hiç kökü olmadığını varsayın. O zaman hiçbir görüntü eğrisi $0$'dan geçmez ve $|z| = r$ çemberinin görüntüsünün dolanım sayısı $W(r)$ her $r > 0$ için tanımlıdır. @lem:fta-small gereğince küçük $r$ için $W(r) = 0$ olur. @lem:fta-large gereğince büyük $r$ için $W(r) = n \ge 1$ olur. Yani $W(r)$ ikisinin arasında bir yerde değişir.

Ama eğri $0$'dan uzak kaldıkça dolanım sayısı değişemez. $r$'deki küçük bir değişiklik eğrinin her noktasını biraz kaydırır. Her nokta, $0$'a olan uzaklığından daha az kayarsa yeni $w'$ noktası ile eski $w$ noktası $|w' - w| < |w|$ koşulunu sağlar. Bu, $a_n z^n$ yerine $w$ konmuş hâliyle @lem:fta-large lemmasındaki tasmanın aynısıdır, bu yüzden iki eğrinin dolanım sayısı aynıdır. Sıçrayamayan bir tam sayı aynı kalır. Bu çelişki $p$'nin bir kökü olduğunu gösterir ve @thm:fta-fundamental teoremini ispatlar.

@fig:fta-jump içindeki resim, $z^3 - z + 1$ için sayının nerede değiştiğini gösteriyor. $r$, $0.869$'dan biraz küçükken eğri $0$'ın sağından geçer. $r = 0.869$ iken eğri $0$'dan geçer: çember, gerçek olmayan iki kökten geçer. Daha büyük $r$ için eğri $0$'ın solundan geçer ve dolanım sayısı $0$'dan $2$'ye değişmiştir.

::: figure fig:fta-jump {fig=s23-fta-jump width=1.0}
$|z| = r$ çemberinin $z^3 - z + 1$ altındaki görüntüsü, $0$ çevresinde küçük bir pencerede. (a) $r = 0.8$ için $0$ noktası ilmeklerin dışındadır. (b) $r = 0.869$ için, yani gerçek olmayan iki kökün modülü için, eğri $0$'dan geçer. (c) $r = 0.95$ için eğri $0$'ı iki kez dolaşır.
:::

::: remark rem:fta-gaps (İspatın sonraki ciltlere bıraktığı noktalar)
Yukarıdaki akıl yürütmede iki boşluk var. Birincisi, dolanım sayısının tanımlı olması için $0$'dan kaçınan kapalı bir eğri boyunca argümanın sürekli bir seçimi gerekir. İkincisi, “her nokta $0$'a olan uzaklığından daha az kayar” ifadesi, eğriden $0$'a bütün noktalar için aynı olan, pozitif bir en küçük uzaklık ister. Bir çember üzerinde pozitif değerler alan sürekli bir fonksiyonun pozitif bir en küçük değeri vardır, ama bunun ispatı limit teorisini gerektirir. N3 Gerçek Analiz en küçük değeri ispatlar. N2 Çok Değişkenli Analiz ile N5 Karmaşık Analiz dolanım sayısını özenle tanımlar.
:::

Resimler teoremden daha fazlasını düşündürür. @fig:fta-winding içindeki resimde dolanım sayısı, çemberin içindeki kök sayısıdır: $0$, $2$ ve $3$. Bu, her polinom ve hiçbir kökten geçmeyen her çember için doğrudur. Bu, N5 Karmaşık Analiz'deki argüman ilkesinin bir özel durumudur.

::: check chk:fta-winding
1. @lem:fta-large lemmasını kullanarak, $|z| = R$ çemberinin $z^2 - 3z + 1$ altındaki görüntüsünün $0$'ı iki kez dolaşacağı bir $R$ yarıçapı verin.
2. $|z| = 1$ çemberinin $p(z) = z^2 + 3$ altındaki görüntüsünün dolanım sayısı kaçtır? @lem:fta-small lemmasını kullanın.
3. $|z| = 2$ çemberinin bir $p$ polinomu altındaki görüntüsü $0$'ı $4$ kez dolaşıyor, $|z| = 1$ çemberinin görüntüsü ise bir kez dolaşıyor. $p$'nin kaç kökünün modülü $1$ ile $2$ arasındadır?
:::
