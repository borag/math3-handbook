---
title: Çatallanmalar
source: content/N4-ordinary-differential-equations/01-first-order/06-foe-bifurcations.md
source_hash: "59b24617"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---
Avlanma modelinde faz doğrusu $h < \tfrac14$ için biçimini korudu: bir çukurun altında bir kaynak vardı. $h > \tfrac14$ için ise iki denge noktası da kayboldu. Bu kısım, bir parametre içeren bir denklem için bu tür değişimleri inceler:
$$ y' = f(r, y) , $$ {#eq:foe-parameter}
Burada $f$, $(r, y)$-düzleminin bir açık kümesinde $C^2$ sınıfındandır.

::: definition def:foe-bifurcation (Çatallanma)
$r_0$ yakınındaki $r$ değerleri için faz doğrularının hepsi aynı biçimde değilse $r_0$ değerine @eq:foe-parameter denkleminin bir **çatallanma** (bifurcation) değeri denir. Yani $r_0$'a istenildiği kadar yakın öyle $r$ değerleri vardır ki bu değerlerde denge noktalarının sayısı ya da türleri $r_0$'dakilerden farklıdır. Her denge noktasının türüyle birlikte çizilen $\{ (r, y) : f(r, y) = 0 \}$ kümesine **çatallanma diyagramı** (bifurcation diagram) denir.
:::

Bir çatallanma diyagramında parametre sağa doğru gider ve denge noktaları onun üstüne çizilir. $r$ noktasındaki düşey doğru, diyagramı $r$ değerindeki faz doğrusunun denge noktalarında keser. Çukurları düz çizgilerle, kaynakları kesikli çizgilerle çizeriz.

## Çatallanmalar nerede olabilir

::: lemma lem:foe-no-bifurcation (Basit bir denge noktasında çatallanma olmaz)
$f(r_0, c) = 0$ ve $f_y(r_0, c) \ne 0$ olsun. O zaman öyle $\varepsilon, \delta > 0$ sayıları ve $(r_0 - \varepsilon, r_0 + \varepsilon)$ üzerinde $\gamma(r_0) = c$ olan $C^2$ sınıfından bir $\gamma$ fonksiyonu vardır ki bu aralıktaki her $r$ için $(c - \delta, c + \delta)$ içindeki tek denge noktası $\gamma(r)$'dir ve bu noktanın türü $c$'nin türüdür.
:::

::: proof
Kapalı fonksiyon teoremi (@thm:implicit-function-two-variables) gereğince, $f$'nin $(r_0 - \varepsilon, r_0 + \varepsilon) \times (c - \delta, c + \delta)$ dikdörtgenindeki sıfırları $(r, \gamma(r))$ noktaları olacak biçimde $\varepsilon$, $\delta$ ve $\gamma$ vardır. $\varepsilon$'u küçülterek, her $r$ için $f_y(r, \gamma(r))$'nin işaretinin $f_y(r_0, c)$'nin işaretiyle aynı olduğunu varsayabiliriz. @prop:foe-sign-test gereğince $\gamma(r)$'nin türü $c$'nin türüdür.
:::

Demek ki bir çatallanma için $f(r_0, c) = 0$ ve $f_y(r_0, c) = 0$ olan bir $c$ denge noktası gerekir. Bu gerekli bir koşuldur. Kısmın geri kalanı en sık görülen üç biçimi gösterir.

## Eyer-düğüm çatallanması

Şu denklemin $r < 0$ için iki denge noktası ($\pm\sqrt{-r}$), $r = 0$ için bir denge noktası vardır, $r > 0$ için hiç denge noktası yoktur:
$$ y' = r + y^2 $$ {#eq:foe-saddle-node}
$f_y = 2y$ türevi $-\sqrt{-r}$ noktasında negatiftir, yani bu nokta bir çukurdur; $\sqrt{-r}$ noktasında pozitiftir, yani bu nokta bir kaynaktır. $r$ artarak $0$'a yaklaşırken ikisi buluşur ve kaybolur. @fig:foe-saddle-node içindeki resim bunları $r$'ye karşı çizer. Bu olaya **eyer-düğüm çatallanması** (saddle-node bifurcation) denir. Ad, aynı olayın bir eyer ile bir düğümü birleştirdiği düzlem sistemlerinden gelir (Bölüm 9). Bazı kitaplar [katlanma çatallanması]{.idx} ya da [teğet çatallanması]{.idx} der.

::: figure fig:foe-saddle-node {fig=n4-foe-saddle-node width=0.8}
$y' = r + y^2$ denkleminin çatallanma diyagramı: $r = -y^2$ parabolü; $-\sqrt{-r}$ çukurları düz, $\sqrt{-r}$ kaynakları kesikli çizgiyle. $r = -1, 0, 1$ değerlerindeki faz doğruları oklu düşey doğrular olarak çizilmiştir.
:::

Avlanma modeli de aynı biçimdedir: $y(1 - y) - h = \tfrac14 - h - (y - \tfrac12)^2$ olduğundan $u = y - \frac12$ ile $u' = (\tfrac14 - h) - u^2$ bulunur. Bu, $r = h - \tfrac14$ için @eq:foe-saddle-node denkleminin $u \mapsto -u$ yansımasıdır. Sonraki önerme bu biçimin tipik olduğunu söyler.

::: proposition prop:foe-saddle-node (Eyer-düğüm çatallanması için bir test)
$f(r_0, c) = 0$ ve $f_y(r_0, c) = 0$ olsun ve şu koşullar sağlansın:
$$ f_{yy}(r_0, c) \ne 0 , \qquad f_r(r_0, c) \ne 0 . $$ {#eq:foe-saddle-node-test}
O zaman $(r_0, c)$ yakınında $f$'nin sıfırları, $\rho(c) = r_0$ ve $\rho'(c) = 0$ olan ve şu eşitliği sağlayan bir $r = \rho(y)$ eğrisi oluşturur:
$$ \rho''(c) = -\frac{f_{yy}(r_0, c)}{f_r(r_0, c)} \ne 0 . $$
Dolayısıyla $r_0$'ın bir yanında $c$ yakınında iki denge noktası vardır, öbür yanında hiç yoktur.
:::

::: proof
$f_r(r_0, c) \ne 0$ olduğundan, $r$ ile $y$'nin rollerinin yeri değiştirilerek uygulanan kapalı fonksiyon teoremi $c$ yakınında $f(\rho(y), y) = 0$ olan $C^2$ sınıfından bir $\rho$ fonksiyonu verir ve $(r_0, c)$ yakınındaki bütün sıfırlar bunlardır. Türev alalım:
$$ f_r \rho' + f_y = 0 , \qquad f_{rr} \rho'^2 + 2 f_{ry} \rho' + f_r \rho'' + f_{yy} = 0 . $$
$y = c$ noktasında $f_y(r_0, c) = 0$ olduğundan birincisi $\rho'(c) = 0$ verir, sonra ikincisi $f_r \rho''(c) + f_{yy} = 0$ verir. Böylece $\rho$'nun $c$ noktasında kesin bir yerel ekstremumu vardır. Bu bir minimumsa $r_0$'ın biraz üstündeki $r$ için $\rho(y) = r$ denkleminin $c$ yakınında iki çözümü vardır, $r < r_0$ için hiç çözümü yoktur. Bir maksimum bunun tersini verir.
:::

@eq:foe-saddle-node için $f_{yy} = 2$ ve $f_r = 1$ olduğundan $\rho''(0) = -2$ ve $\rho(y) = -y^2$ olur.

## Dirgen çatallanmaları

Bazı denklemlerin bir simetrisi vardır: $f(r, -y) = -f(r, y)$. O zaman her $r$ için $y = 0$ bir denge noktasıdır ve $f_r(r, 0) = 0$ olur, dolayısıyla @eq:foe-saddle-node-test testi sonuç vermez. En basit örnek şudur:
$$ y' = r y - y^3 . $$ {#eq:foe-pitchfork}
$r \le 0$ için tek denge noktası $0$'dır ve bu nokta bir çukurdur: $r < 0$ için türev testi gereğince, $r = 0$ için de $y' = -y^3$ olduğundan. $r > 0$ için üç denge noktası vardır: $0$ ve $\pm\sqrt{r}$. Burada $f_y(r, 0) = r > 0$ olduğundan $0$ bir kaynaktır ve $f_y(r, \pm\sqrt{r}) = r - 3r = -2r < 0$ olduğundan iki yeni denge noktası çukurdur. $r = 0$ değerinde $0$'daki çukur, bir dirgenin dişleri gibi üç denge noktasına ayrılır. Bu olaya **dirgen çatallanması** (pitchfork bifurcation) denir. Yeni denge noktaları çukur olduğu ve $0$ kararlılığını yitirdiğinde ortaya çıktığı için bu çatallanma [süperkritik]{.idx} türdendir.

$y' = ry + y^3$ denkleminde durum tersidir: $r < 0$ için $0$ çukuruna yaklaşan ve $r = 0$ değerinde geride bir kaynak bırakan iki kaynak ($\pm\sqrt{-r}$) vardır. Bu, [subkritik]{.idx} bir dirgendir. Subkritik durumda, $0$ yakınındayken $\pm\sqrt{-r}$'nin ötesine itilen bir çözüm $0$'dan uzaklaşır ve $r > 0$ için $0$ dışındaki bütün çözümler her sınırlı kümeyi terk eder. Subkritik bir dirgenin yakınındaki fiziksel bir sistem, hiçbir uyarı olmadan uzak bir duruma sıçrayabilir.

Üçüncü bir biçim, $y' = ry - y^2$ denkleminin [transkritik çatallanma]{.idx}sıdır: $0$ ve $r$ denge noktaları $r = 0$ değerinde kesişir ve türlerini değiş tokuş eder. @exr:foe-transcritical alıştırmasında bunun diyagramı istenir.

## Histerezis

Şu denklemi ele alalım:
$$ y' = r + y - y^3 . $$ {#eq:foe-hysteresis}
Denge noktaları $r = y^3 - y$ eğrisi üzerindedir ve $f_y = 1 - 3y^2$ türevi $y = \pm 1/\sqrt3$ noktalarında sıfırdır; bu noktalarda $r = \mp 2/(3\sqrt3) = \mp 0.385$ olur. İki noktada da $f_{yy} = -6y \ne 0$ ve $f_r = 1$ olduğundan @prop:foe-saddle-node iki eyer-düğüm çatallanması olduğunu gösterir. $|r| < 0.385$ için üç denge noktası vardır: dıştaki ikisi çukur, ortadaki kaynaktır. $|r| > 0.385$ için tek bir çukur vardır. @fig:foe-hysteresis içindeki resim denge noktalarının eğrisini gösterir.

::: figure fig:foe-hysteresis {fig=n4-foe-hysteresis width=0.8}
$y' = r + y - y^3$ denkleminin çatallanma diyagramı: $r = y^3 - y$ eğrisi; iki çukur kolu düz, ortadaki kaynak kolu kesikli çizgiyle. $r$ yavaşça artarken durum alt kolu $r = 0.385$ noktasındaki katlanmaya kadar izler ve $2/\sqrt3$'e sıçrar; $r$ yavaşça azalırken üst kolu $r = -0.385$'e kadar izler ve aşağı sıçrar.
:::

$r$, $-1$'den başlayarak yavaşça artsın. Durum, @fig:foe-hysteresis içindeki resimde alt kol boyunca yukarı çıkan alt çukurun yakınında kalır. $r = 2/(3\sqrt3)$ değerinde bu çukur kaynakla buluşur ve kaybolur; durum, üst koldaki tek çukura, $y = 2/\sqrt3$'e geçer. Şimdi $r$ azalırsa durum üst kolda kalır, sıçradığı değeri geçerek $r = -2/(3\sqrt3)$ değerine kadar iner ve sonra aşağı sıçrar. Verilen bir $r$ için durum, $r$'nin geçmişine bağlıdır. Buna [histerezis]{.idx} denir.

Bu çözümleme $r$'yi sabit sayar ve çözümün yerleşmesini bekler. $r$ zamanla değişirse denklem otonom olmayan $y' = f(r(t), y)$ denklemidir ve bu anlatım yalnızca $r$, çözümlerin çukurlarına yaklaşmasından çok daha yavaş değişiyorsa doğrudur.

::: pitfall pit:foe-diagram-not-solutions
Bir çatallanma diyagramı çözümlerin resmi değildir. Yatay ekseni zaman değil parametredir ve her düşey doğru bir faz doğrusudur. Diyagramdaki bir eğri bir denge noktaları ailesidir. Diyagramın bir kolunu bir $y(t)$ çözümünün grafiği gibi okumak “çözüm $t = 0$ anında ikiye ayrılır” gibi yanlış ifadelere götürür.
:::

::: check chk:foe-bifurcations
1. $y' = y^2 - 2y + r$ denkleminin çatallanma değerlerini bulun ve iki yandaki faz doğrularını çizin.
2. $y' = r - e^{y}$ denkleminin $r = 0$ değerinde bir eyer-düğüm çatallanması olduğunu gösterin ya da neden olmadığını açıklayın.
3. @eq:foe-pitchfork denkleminde $r = 1$ ve $y(0) = -0.1$ ise $t \to \infty$ iken $y(t)$'nin limiti nedir?
:::
