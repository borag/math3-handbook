---
title: Kareli kâğıtta şekiller ve parçalardan oluşan şekiller
source: content/S7-shapes-area-and-volume/07-cut-and-move/05-cutm-grids-and-pieces.md
source_hash: "f42eff00"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık dört şekil için kurallarınız var: dikdörtgen, paralelkenar, üçgen ve yamuk. Bu kısımda bu kuralları başka şekiller için kullanacaksınız. Bir şekli, alanlarını bildiğiniz parçalara keseceksiniz ya da çevresine bir dikdörtgen çizip parçaları çıkaracaksınız.

## Çevresine bir dikdörtgen çizin

Kareli kâğıtta, köşeleri karelerin köşelerinde olan bir şeklin kenarları çizgiler boyunca gidiyorsa onu ölçmek kolaydır. Ama @fig:cutm-grid-surround içindeki (a) resminde görülen üçgenin hiçbir kenarı çizgiler boyunca gitmez, bu yüzden tabanını ve yüksekliğini ölçmek zordur. İşte bir yol. Şeklin çevresine, kenarları çizgiler boyunca giden en küçük dikdörtgeni çizin. Burada bu dikdörtgen 4'e 4'lük bir karedir, yani içinde 16 kare vardır.

::: figure fig:cutm-grid-surround {fig=s7-cutm-grid-surround width=0.9}
Şeklin çevresine bir dikdörtgen çizin ve köşelerdeki parçaları çıkarın. (a) Bir üçgen: $16 - 2 - 2 - 4.5 = 7.5$ kare. (b) Bir dörtgen: $20 - 2 - 1.5 - 2 - 1.5 = 13$ kare.
:::

Üçgenle büyük kare arasında üç açık renkli dik üçgen vardır. Kenarları çizgiler boyunca gider, bu yüzden tabanlarını ve yüksekliklerini saymak kolaydır. Alttaki üçgenin tabanı 4, yüksekliği 1'dir, yani $4 \times 1 \div 2 = 2$ kare eder. Sağdaki $1 \times 4 \div 2 = 2$ kare, sol üstteki $3 \times 3 \div 2 = 4.5$ kare eder. Hepsi birlikte 8.5 kare yapar. Böylece üçgen $16 - 8.5 = 7.5$ karedir.

\(b) resminde şeklin çevresindeki dikdörtgen 5'e 4'lüktür, yani 20 karedir. Dört köşe üçgeni 2, 1.5, 2 ve 1.5 karedir, birlikte 7 kare eder. Şeklin alanı $20 - 7 = 13$ karedir.

::: example ex:cutm-grid-check (Bir kuralla kontrol edin)
\(b) resminde şeklin her kenarı ya 4 kare yana ve 1 kare yukarı ya da 1 kare yana ve 3 kare yukarı gider. Karşılıklı kenarlar aynı yöne gittiği için bu şekil bir paralelkenardır (Bölüm 1). Ama tabanı ve yüksekliği çizgiler boyunca değildir, bu yüzden taban çarpı yükseklik kuralını kullanmak zordur. Çevresindeki dikdörtgen ise hiç ölçmeden alanı verir.
:::

## Parçalara kesin

Birçok şekil dikdörtgenlerden, üçgenlerden ve yamuklardan oluşur. Bölüm 6'da dikdörtgenler için yaptığınız gibi her parçanın alanını bulun ve toplayın. @fig:cutm-composite içindeki (a) resmine bakın. Resim bir barakanın yan duvarını gösteriyor. Duvar 6 m genişliğinde ve 3 m yüksekliğinde bir dikdörtgendir, üstünde 2 m yüksekliğinde bir üçgen vardır. 1 m genişliğinde ve 2 m yüksekliğinde bir kapı da var.

::: figure fig:cutm-composite {fig=s7-cutm-composite width=0.95}
(a) Kapılı bir barakanın yan duvarı. (b) ABCD tarlası, AC patikasıyla iki üçgene kesilmiş.
:::

::: example ex:cutm-wall (Duvar için boya)
Dikdörtgen $6 \times 3 = 18\ \text{m}^2$ eder. Üçgenin tabanı 6 m, yüksekliği 2 m'dir, yani $6 \times 2 \div 2 = 6\ \text{m}^2$ eder. Duvar $18 + 6 = 24\ \text{m}^2$ eder. Kapıyı boyamayız, o hâlde onu çıkarın: $24 - 1 \times 2 = 22\ \text{m}^2$. Bir kutu boya $5\ \text{m}^2$ kaplar, bu yüzden 5 kutu gerekir: 4 kutu yalnızca $20\ \text{m}^2$ kaplar.
:::

Dört düz kenarlı bir tarla çoğu zaman ne paralelkenar ne de yamuktur. O zaman onu bir köşegen boyunca iki üçgene kesin. @fig:cutm-composite içindeki (b) resminde bir AC patikası ABCD tarlasını boydan boya geçer. Patika 10 m uzunluğundadır. B'den patikaya inen yükseklik 4 m, D'den patikaya inen yükseklik 3 m'dir. İki üçgenin de tabanı AC'dir. Böylece tarla $10 \times 4 \div 2 + 10 \times 3 \div 2 = 20 + 15 = 35\ \text{m}^2$ eder. Harita mühendisleri araziyi böyle ölçer: araziyi üçgenlere keserler ve her biri için bir taban ve bir yükseklik ölçerler.

::: pitfall pit:cutm-pieces (Parçalar boşluksuz ve üst üste binmeden oturmalıdır)
Bir şekli parçalara keserken parçalar şeklin tamamını kaplamalıdır. İki parça üst üste binmemelidir. Kesimleri resmin üzerine çizin ve her parçayı bir kez boyayın. Bir parça iki kez boyanmışsa alanını iki kez saymış olursunuz.
:::

## Oyun: Altı kare

İki oyunculu bir oyun. Noktalı kâğıt ve her oyuncu için bir kurşun kalem gerekir. Oyuncular sırayla oynar. Her turda bir oyuncu, köşeleri noktalarda olan ve alanı tam 6 kare olan bir şekil çizer. Öteki oyuncu alanı kontrol eder. Bir şekil yalnızca yeniyse sayılır: döndürülünce ya da ters çevrilince daha önceki bir şeklin üzerine tam oturmamalıdır. Yeni bir şekil çizemeyen ya da yanlış alanlı bir şekil çizen oyuncu kaybeder. @fig:cutm-game içindeki resim, Canan ile Eren arasındaki bir oyunun ilk dört turunu gösteriyor.

::: figure fig:cutm-game {fig=s7-cutm-game width=0.95}
Oyunun ilk dört turu: bir dikdörtgen, bir paralelkenar, bir üçgen ve bir yamuk. Her birinin alanı 6 karedir.
:::

Birkaç oyundan sonra konuşun. Alanı 6 olan kaç dikdörtgen çizebilirsiniz? Tabanı 4 ve alanı 6 olan kaç üçgen çizebilirsiniz? Hangi tür şekil önce tükenir?

::: check chk:cutm-grids
1. Köşeleri (0, 0), (5, 1) ve (2, 4) olan üçgeni kareli kâğıda çizin. Çevresine bir dikdörtgen çizin ve alanını bulun.
2. Bir şekil, 4 m'ye 4 m'lik bir kare ile üstündeki bir üçgenden oluşuyor. Üçgenin tabanı 4 m, yüksekliği 3 m'dir. Şeklin alanını bulun.
3. @fig:cutm-composite içindeki (b) resminde çiftçi AC patikası boyunca bir çit çekiyor. Çitin bir yanına çim tohumu, öbür yanına buğday ekiliyor. Hangi yanın alanı daha fazladır ve ne kadar fazladır?
:::
