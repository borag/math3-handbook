---
title: Resmi tamamlayın
source: content/S7-shapes-area-and-volume/04-folding-and-turning/03-symm-complete.md
source_hash: "86d4cee3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kareli kâğıtta bir resmi katlamadan ve ayna kullanmadan tamamlayabiliriz. Kareleri sayarız. @prop:symm-point-image bunun nasıl yapılacağını söyler: her nokta, doğrunun öbür tarafında, doğruya aynı uzaklıkta ve tam karşısındaki noktaya gider.

## Kareli kâğıdın çizgileri boyunca giden doğru

@fig:symm-complete içindeki resme bakın. Yukarıdan aşağıya giden bir doğrunun solunda bir roketin yarısı boyalıdır. Roketi tamamlamak için boyalı karelerin her birini sırayla alın.

1. Karenin doğruya kaç kare uzaklıkta olduğunu sayın. En üstteki kare doğruya 0 kare uzaklıktadır: doğruya değer.
2. Doğrunun öbür tarafında, aynı satırda, doğruya aynı sayıda kare uzaklıktaki kareyi bulun. O kareyi boyayın.
3. Bunu her boyalı kare için yapın. Sonra aynayı doğrunun üzerine koyup kontrol edin.

::: figure fig:symm-complete {fig=s7-symm-complete width=0.95}
(a) Doğrunun solunda roketin yarısı. (b) Her kare, doğrunun öbür tarafında aynı satırda, doğruya aynı uzaklıktaki kareye kopyalanır.
:::

Bu kopya, yarımın sağa kaydırılmasıyla aynı değildir. Doğruya yakın bir kare doğruya yakın kalır, doğruya uzak bir kare de doğruya uzak kalır. Roketin sol kanadı sağ kanat olur. Yarımı çevirmek yerine kaydırırsanız iki kanat da aynı yöne bakar ve roket simetrik olmaz.

::: example ex:symm-count-squares (Doğrunun yanından başlayarak sayın)
Bir simetri doğrusu kareli kâğıtta yukarıdan aşağıya iner. Boyalı bir kare 3. satırdadır ve onunla doğru arasında 4 kare vardır. Görüntüsü nerededir? O da 3. satırdadır, doğrunun öbür tarafındadır ve onunla doğru arasında 4 kare vardır. Doğru yukarıdan aşağıya giderken satırlar değişmez. Doğru yatay giderken sütunlar değişmez.
:::

## Köşeden köşeye giden doğru

Bir simetri doğrusu, @fig:symm-diagonal-mirror içindeki gibi, kareleri köşeden köşeye de kesebilir. Bu durumda sayma biçimi farklıdır. Sütunları soldan, satırları aşağıdan, 0'dan başlayarak numaralandırın. P noktası, 5 sağda ve 2 yukarıdaki köşededir. Görüntüsü $P'$, 2 sağda ve 5 yukarıdadır. Katlama iki sayının yerini değiştirir.

::: figure fig:symm-diagonal-mirror {fig=s7-symm-diagonal-mirror width=0.5}
Kareli kâğıdı köşeden köşeye kesen bir simetri doğrusu. Her boyalı karenin görüntüsü öbür taraftadır. $PP'$ doğru parçası doğruyu dik açıyla keser.
:::

Bu neden işe yarar? P'den $P'$'ne giden doğru parçası kareleri köşeden köşeye, yukarı ve sola doğru keser. Doğru ise onları yukarı ve sağa doğru keser. Bir karenin iki köşegeni dik açıyla kesiştiği için doğru parçası doğruyu dik açıyla keser. Doğru parçası doğruyla 3.5 sağdaki ve 3.5 yukarıdaki noktada, yani tam ortasında buluşur. @prop:symm-point-image bir nokta ve görüntüsü için tam olarak bunu söyler.

::: check chk:symm-grid
1. Yukarıdan aşağıya giden bir doğrusu olan kareli kâğıtta, boyalı bir kare doğrunun solunda doğruya değiyor. Görüntüsü nerededir?
2. @fig:symm-diagonal-mirror içindeki gibi köşeden köşeye giden bir doğrusu olan kareli kâğıtta bir nokta 4 sağda ve 1 yukarıdadır. Görüntüsü nerededir?
3. Kareli kâğıda, yukarıdan aşağıya giden bir doğrunun iki kare solunda büyük bir L harfi çizin. Görüntüsünü çizin. Görüntünün ayağı hangi yöne bakar?
:::

## Oyun: Ayna resimleri

İki kişilik bir oyun. 8'e 6 kareli bir ızgara çizin ve @fig:symm-game içindeki gibi ortadan bir simetri doğrusu çizin.

::: figure fig:symm-game {fig=s7-symm-game width=0.5}
Oynanmakta olan bir oyun. İkinci oyuncu 4 numaralı kareyi doğruya bir kare fazla yakın koydu. Kesikli çizgili kare doğru yerdir.
:::

1. Birinci oyuncu doğrunun solunda bir kareyi boyar ve içine 1 yazar.
2. İkinci oyuncu sağdaki görüntü karesini boyar ve içine o da 1 yazar.
3. 2, 3, 4 diye 10'a kadar devam ederler.
4. Sonunda birinci oyuncu, ikinci oyuncunun her karesini doğrunun üzerine koyduğu bir aynayla kontrol eder. İkinci oyuncu, doğru yerde olan her kare için bir puan alır.
5. Sonra oyuncular yer değiştirir ve yeni bir ızgarada oynar. Puanı fazla olan oyuncu kazanır.

Daha zor bir oyun için doğruyu ızgaranın üzerinden köşeden köşeye çizin.
