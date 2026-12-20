---
title: Doğrusal programlama ve simpleks yöntemi
source: content/C4-optimization/05-linear-programming/index.md
source_hash: "abcd6098"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1'deki diyet problemi, üç besin maddesinden en az $4$, $3$ ve $6$ birim veren iki yiyeceğin en ucuz karışımını arar. Fiyatı $3$ olan birinci yiyecekten $x$ kilogram, fiyatı $2$ olan ikinci yiyecekten $y$ kilogram alınırsa problem şudur:
$$ \text{minimize edin: } 3x + 2y \quad \text{kısıtlar:} \quad 2x + y \ge 4 , \quad x + y \ge 3 , \quad x + 3y \ge 6 , \quad x, y \ge 0 . $$ {#eq:lpsx-diet}
Düzlemde bu problemi çizerek çözebiliriz. Eşit maliyetli $3x + 2y = c$ doğruları paraleldir ve $c$ azaldıkça orijine doğru kayar. Diyetlerin bölgesiyle hâlâ kesişen son doğru, bölgeye $(1, 2)$ köşesinde değer ve maliyeti $7$'dir. @fig:lpsx-opening doğruları gösteriyor.

::: figure fig:lpsx-opening {fig=c4-lpsx-opening width=0.75}
@eq:lpsx-diet diyet problemi. Renkli bölge, üç gereksinimi karşılayan diyetleri içerir. Köşeleri $(0, 4)$, $(1, 2)$, $(\frac32, \frac32)$ ve $(6, 0)$ noktalarıdır ve maliyetleri $8$, $7$, $\frac{15}2$ ve $18$'dir. $5$, $7$, $10$, $13$ ve $16$ maliyetli doğrular çizilmiştir. $5$ maliyetli doğru bölgeyi kesmez, vurgulu $7$ maliyetli doğru ise bölgeye yalnızca $(1, 2)$ noktasında değer.
:::

Gerçek bir diyette yüzlerce yiyecek ve onlarca besin maddesi vardır, bir ulaştırma planında ise binlerce güzergâh bulunur. O zaman çizim yapılamaz, ama çizimin iki gerçeği geçerliliğini korur. En iyi nokta bölgenin bir köşesidir ve bir köşe, bir doğrusal denklem sistemi çözülerek bulunabilir. Köşelerin sayısı çok büyük olabilir, bu yüzden hepsini denemek pratik değildir. G. Dantzig'in simpleks yöntemi bir köşeden başlar ve bir ayrıt boyunca maliyeti daha düşük bir komşu köşeye geçer. Hiçbir komşu daha ucuz olmayana kadar bunu sürdürür. Diyet probleminde yöntem $(6, 0)$ noktasından $(\frac32, \frac32)$ noktasına, oradan da $(1, 2)$ noktasına, yani iki adımda gider. Her adım, bir sayı tablosu üzerinde tek bir yok etme adımıdır.

$(1, 2)$ noktasının optimal olduğunun ispatı Bölüm 1'dekiyle aynıdır: ilk iki gereksinimin toplamı $3x + 2y \ge 7$ verir. Bu toplamın çarpanları $(1, 1, 0)$, ikinci bir doğrusal programı, yani duali çözer ve simpleks yöntemi bunları son tablosunda hesaplar. Bunlar besin maddelerinin fiyatlarıdır. Bu bölüm, problemin bir çözümü olduğunda dualin her zaman böyle bir sertifika verdiğini, Slater koşuluna gerek duymadan ispatlar.

@sec:lpsx-programs doğrusal programlara örnekler verir ve hepsini tek bir standart biçimde yazar. @sec:lpsx-geometry köşeleri doğrusal sistemlerin çözümleriyle ilişkilendirir ve bir köşenin optimal olduğunu ispatlar. @sec:lpsx-simplex simpleks yöntemini ve tablosunu kurar. @sec:lpsx-degeneracy yöntemin takılıp kalabileceği ya da döngüye girebileceği köşeleri ele alır ve R. Bland'in kuralının döngüye girmeyi önlediğini ispatlar. @sec:lpsx-start ilk köşeyi bulur. @sec:lpsx-duality doğrusal programlamanın dualite teoremini iki kez ispatlar ve dual çözümü fiyatlar olarak okur. @sec:lpsx-applications matris oyunlarını ve ulaştırma problemlerini çözer ve yöntemin kaç adım attığını sorar. @sec:lpsx-link-c3 kodların bir adımın doğrusal cebirini LU ayrışımıyla nasıl yaptığını gösterir.

Programlar `examples/C4/simplex/` içindedir. Her şekil, sayılarını kontrol eden ve `figs/C4/` içinde bulunan bir program tarafından çizilir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- doğrusal kısıtları olan bir problemi, aylak değişkenler ve bölünmüş değişkenlerle standart biçimde yazmak;
- $Ax = b$, $x \ge 0$ sisteminin temel olurlu çözümlerini bulmak ve bunları olurlu kümenin köşeleriyle ilişkilendirmek;
- simpleks yöntemini bir tablo üzerinde elle, optimallik testi, oran testi ve pivotla çalıştırmak;
- dejenere pivotları ve döngüye girmeyi tanımak ve döngüye girmeyi Bland kuralıyla önlemek;
- birinci aşamayla ilk temel olurlu çözümü ya da böyle bir çözüm olmadığını gösteren bir sertifikayı bulmak;
- bir doğrusal programın dualini yazmak, dualite teoremini ispatlamak ve bir çözümü test etmek için tamamlayıcı gevşekliği kullanmak;
- kısıtların gölge fiyatlarını son tablodan okumak;
- bir matris oyununu ve bir ulaştırma problemini doğrusal programlamayla çözmek.

## Ön koşullar

Bölüm 1'i bilmeniz gerekir: çokyüzlüler ve uç noktaları (@prop:cvxs-extreme-active, @prop:cvxs-pointed), sınırlı çokyüzlüler için Minkowski teoremi (@prop:cvxs-minkowski-weyl-bounded) ve Farkas lemması (@thm:cvxs-farkas). Bölüm 4'ten zayıf dualiteyi ve bir doğrusal programın dualini (@eq:ldual-lp-dual), ayrıca @sec:ldual-saddle içindeki matris oyunlarını bilmeniz gerekir. A1'den Gauss-Jordan yok etmesini ve bir matrisin rankını bilmeniz gerekir.
