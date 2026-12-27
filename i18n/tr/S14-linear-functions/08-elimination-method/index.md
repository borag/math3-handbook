---
title: "Yok etme yöntemiyle çözmek"
source: content/S14-linear-functions/08-elimination-method/index.md
source_hash: "8cbe36a6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Toplamı 10 ve farkı 4 olan iki sayı nedir? Sayılara $x$ ve $y$ deyin. Bu durumda $x + y = 10$ ve $x - y = 4$ olur. İki denklem de doğrudur, bu yüzden sol tarafları ve sağ tarafları ayrı ayrı toplayabiliriz: $(x + y) + (x - y) = 10 + 4$. $y$ ve $-y$ terimleri birbirini yok eder ve $2x = 14$ elde ederiz. @fig:elm-opening bu toplamayı gösteriyor.

::: figure fig:elm-opening {fig=s14-elm-opening width=0.5}
$x + y = 10$ ve $x - y = 4$ denklemlerinin toplanması. $y$ ve $-y$ terimleri birbirini yok eder, bu yüzden toplam yalnızca $x$ içeren bir denklem olan $2x = 14$ olur.
:::

Demek ki $x = 7$ olur. Sonra $7 + y = 10$ denkleminden $y = 3$ bulunur. Kontrol edin: $7 + 3 = 10$ ve $7 - 3 = 4$. Sayılar 7 ve 3'tür.

Bölüm 7'de bir bilinmeyeni yerine koyma ile yok etmiştik. Bu bölümde onu denklemlerin tamamını toplayarak ya da çıkararak yok edeceğiz. Bu yönteme yok etme yöntemi denir. Hiçbir katsayı 1 olmadığında çoğu zaman daha kısa yoldur ve iki bilinmeyenli iki birinci dereceden denklemden oluşan her sistemin çözümü için bir formüle götürür.

::: note {for=teachers}
Bölüm, bir denklemin katını diğerine eklemenin bir sistemin çözümlerini değiştirmediğini ispatlar ve yok etme yöntemini bu temel üzerine tanımlar. İkinci kısım, bir bilinmeyenin katsayıları ters işaretli ya da eşit olsun diye önce denklemleri çarpar. Üçüncü kısım, $ae - bd \neq 0$ olduğunda çözüm formülünü ispatlar ve diğer durumlar için $0 = 5$ ve $0 = 0$ denklemlerini gösterir. Son kısım iki yöntemi karşılaştırır ve nehirdeki bir tekne dâhil hikâyeleri çözer. Sık görülen hatalar şunlardır: bir denklemi çıkarırken yapılan işaret hataları, yalnızca bir tarafı çarpmak ve bulunan ikiliyi verilen denklemlerde kontrol etmemek.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki birinci dereceden denklemden oluşan bir sistemi denklemleri toplayarak ya da çıkararak çözmek;
- bir denklemin katını diğerine eklemenin neden çözümleri koruduğunu açıklamak;
- toplamadan ya da çıkarmadan önce bir denklemi ya da iki denklemi uygun sayılarla çarpmak;
- $0 = 5$ ya da $0 = 0$ sonucundan bir sistemin çözümünün olmadığını ya da sonsuz sayıda çözümü olduğunu anlamak;
- $ae - bd \neq 0$ olduğunda bir sistemin çözüm formülünü kullanmak;
- yerine koyma ile yok etme yöntemi arasında seçim yapmak ve hikâyeleri yok etme yöntemiyle çözmek.

## Başlamadan önce

Bölüm 6'dan [[system-of-equations|denklem sistemleri]] ile [[solution-of-system|sistemin çözümü]] kavramlarını ve bir denklemi 0'dan farklı bir sayıyla çarpmanın çözümleri koruduğunu bilmeniz gerekir. Bölüm 7'den, yeni yöntemle karşılaştırmak için [[substitution-method]] gerekir. S11'den [[equivalent-equations]] gerekir. Negatif sayılar içeren parantezleri [[expand|açmayı]] da bilmeniz gerekir.
