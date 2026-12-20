---
title: Strateji çalma
source: content/D11-olympiad-combinatorics/12-games/03-cgt-stealing.md
source_hash: "455e9f15"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bazı oyunlar için ilk oyuncunun kazandığını ispatlayabiliriz ve yine de nasıl kazandığını bilmeyiz. İspat, ikinci oyuncunun bir kazanma stratejisi olduğunu varsayar, sonra ilk oyuncunun aynı stratejiyi sahibine karşı kullanmasını sağlar. Buna **strateji çalma** (strategy stealing) denir. Oyunun tek bir özelliği gerekir: fazladan bir hamle ya da tahtada fazladan bir taş, ona sahip olan oyuncuya hiçbir zaman zarar vermez.

## Her tahtada XOX

Sonlu bir hücre kümesi ve onun bazı alt kümelerini alın; bunlar doğrulardır. İki oyuncu sırayla sahibi olmayan bir hücreyi alır. Bir doğrunun bütün hücrelerine ilk sahip olan oyuncu kazanır. Bütün hücreler alınmış ve kimse kazanmamışsa oyun berabere biter. XOX oyununda 9 hücre ve 8 doğru vardır. $m \times n$ tahtada $k$ taşı yan yana dizme oyununda doğrular, yatay, dikey ve köşegen yönlerdeki $k$ komşu hücrelik sıralardır. Bu oyunlar taraflıdır, çünkü her oyuncunun işaretleri farklı türdedir.

::: proposition prop:cgt-tic-tac-toe (İlk oyuncu kaybetmez)
Böyle bir oyunda ikinci oyuncunun kazanma stratejisi yoktur. Yani ilk oyuncu kazanmayı ya da berabere kalmayı zorlayabilir.
:::

::: proof
İkinci oyuncunun bir $\sigma$ kazanma stratejisi olduğunu varsayalım. İlk oyuncu şöyle oynar. İlk hamlede herhangi bir hücreyi alır ve ona fazla hücre der. Bundan sonra fazla hücrenin sahipsiz olduğunu ve kendisinin ikinci oyuncu olduğunu varsayar, rakibin her hamlesine $\sigma$'nın verdiği hamleyle karşılık verir. $\sigma$ zaten sahip olduğu fazla hücreyi isterse, bunun yerine boş herhangi bir hücreyi alır ve o hücre yeni fazla hücre olur. Boş hücre kalmamışsa oyun bitmiştir.

Her anda ilk oyuncu, varsayımdaki ikinci oyuncunun hücrelerine ve bir fazla hücreye sahiptir. Rakip ise tam olarak varsayımdaki ilk oyuncunun hücrelerine sahiptir. Bu yüzden her hamle geçerlidir. Fazla hücre hiçbir zaman zarar vermez: daha çok hücreye sahip olmak yalnızca daha çok doğruyu tamamlayabilir ve rakipten bir şey almaz. Varsayımdaki oyunda $\sigma$ kazanır, yani varsayımdaki ikinci oyuncu önce bir doğruyu tamamlar. Gerçek oyunda ilk oyuncu bir doğruyu varsayımdaki oyundan daha geç tamamlamaz, rakip de daha erken tamamlamaz. Böylece bu strateji, ikinci oyuncunun her oynayışına karşı ilk oyuncuyu kazandırır.

Şimdi ikinci oyuncu $\sigma$'yı bu stratejiye karşı kullansın. İki strateji de her oynayışa karşı kazanır ve iki oyuncu aynı oyunu birlikte kazanamaz. Bu çelişki, $\sigma$'nın var olmadığını gösterir. @thm:cgt-zermelo sonrasında verilen, beraberlikli oyunlar için Zermelo teoremi biçimine göre, ilk oyuncu en azından beraberliği zorlayabilir.
:::

9 hücreli XOX oyununda iki oyuncu da beraberliği zorlayabilir. examples/D11/tictactoe programı bunu, bir oyunun ulaşabileceği 5478 konumun hepsini tarayarak ispatlar. Yukarıdaki ispat, daha büyük bir tahtada iki sonuçtan hangisinin geçerli olduğu hakkında bir şey söylemez.

## Chomp

Bir çikolata tabletinin $m$ satırı ve $n$ sütunu vardır. Sol alt köşedeki hücre zehirlidir. İki oyuncu sırayla hâlâ duran bir hücre seçer ve onu, üstündeki ve sağındaki bütün hücrelerle birlikte yer. Zehirli hücreyi yemek zorunda kalan oyuncu kaybeder. Kısım 1'in diliyle, zehirli hücre seçilemez ve hamle yapamayan oyuncu kaybeder. D. Gale bu oyunu 1974'te anlattı [@gale1974]; oyuna Chomp adı sonradan verildi.

Hücreleri $(x, y)$ ikilileri olarak yazın. $x$ soldan sütun, $y$ alttan satırdır ve ikisi de 0'dan başlar. $(a, b)$ hücresindeki hamle, $x \ge a$ ve $y \ge b$ olan her $(x, y)$ hücresini kaldırır; bu, hamlenin bloğudur. Chomp tarafsızdır ve sonludur, çünkü her hamle en az bir hücre kaldırır. @fig:cgt-chomp solda, 4 satırlı ve 7 sütunlu bir tahtada bir hamle gösteriyor.

::: theorem thm:cgt-chomp (İlk oyuncu Chomp'u kazanır)
$m$ satırlı ve $n$ sütunlu her tahtada, tek hücreli tahta ($m = n = 1$) dışında, dolu tahta bir N-konumudur.
:::

::: proof
$c = (n - 1, m - 1)$ sağ üst köşedeki hücre olsun. Tahtada birden çok hücre olduğu için $c$ zehirli hücre değildir. Bu yüzden ilk oyuncu onu seçebilir ve bu hamle yalnızca $c$'yi yer. $X$, $c$ olmayan tahta olsun.

@thm:cgt-zermelo gereğince $X$ bir P-konumu ya da bir N-konumudur. $X$ bir P-konumuysa dolu tahtanın P-konumu olan bir seçeneği vardır, yani dolu tahta bir N-konumudur.

$X$ bir N-konumuysa, $X$'in bir $(a, b)$ hücresindeki hamleyle ulaşılan, P-konumu olan bir $Y$ seçeneği vardır. $n - 1 \ge a$ ve $m - 1 \ge b$ olduğu için $(a, b)$ bloğu $c$'yi içerir. Bu yüzden dolu tahtada $(a, b)$ hücresindeki hamle, aralarında $c$ de olan aynı hücreleri kaldırır ve o da $Y$'yi verir. Yine dolu tahtanın P-konumu olan bir seçeneği vardır, yani dolu tahta bir N-konumudur.
:::

::: figure fig:cgt-chomp {fig=d11-cgt-chomp}
4 satırlı ve 7 sütunlu Chomp; zehirli hücre çarpıyla işaretli. Solda: 3. sütun ve 1. satırdaki hücrede yapılan hamle, boyalı bloğu kaldırır. Ortada: @thm:cgt-chomp ispatındaki ilk hamle sağ üst hücreyi yer. Sağda: soldakiyle aynı hücredeki bir karşılık. Koyu renkli sağ üst hücre zaten gitmiştir ama karşılığın bloğu onu içerir, bu yüzden karşılıktan sonraki tahta, o hücrede yapılan bir ilk hamleden sonraki tahtadır.
:::

İlk oyuncu, köşe hamlesine verilen karşılığı çalar. Karşılık iyiyse ilk oyuncu onu ilk hamle olarak yapabilirdi. İspat, kazandıran bir ilk hamlenin var olduğunu gösterir ama hangisi olduğunu göstermez. Kare tahtalar ve iki satırlı tahtalar için kazandıran hamle bilinir (@exr:cgt-chomp-square, @exr:cgt-chomp-two-rows). Genel bir dikdörtgen için kazandıran hamleyi veren bir kural bilinmez.

## Hex

Hex, eşkenar dörtgen biçimli bir tahtada oynanır; tahtada her biri $n$ altıgen hücreden oluşan $n$ satır vardır. Her oyuncu tahtanın iki karşılıklı kenarına sahiptir: ilk oyuncu üst ve alt kenarlara, ikinci oyuncu sol ve sağ kenarlara. Oyuncular sırayla boş bir hücreye kendi türünden bir taş koyar. İlk oyuncu, her biri bir öncekine komşu olan, üst kenardan alt kenara uzanan ilk tür taşlardan bir zincirle kazanır. İkinci oyuncu, sol kenardan sağ kenara uzanan böyle bir zincirle kazanır.

Oyunda beraberlik yoktur. Sıradaki olgu Hex teoremidir.

::: theorem thm:cgt-hex (Hex teoremi)
Tahtanın her hücresinde bir taş olduğunda, iki oyuncudan tam olarak birinin, kendi iki kenarını birleştiren bir zinciri vardır.
:::

D. Gale, iki tür taşı ayıran kenarlar boyunca bir yürüyüşe dayanan bir ispat verdi ve teoremin düzlemdeki Brouwer sabit nokta teoremine denk olduğunu gösterdi [@gale1979]. İspatı @exr:cgt-hex-theorem alıştırmasına bırakıyoruz. @fig:cgt-hex içindeki program, teoremi 7 satırlı 2000 rastgele dolu tahtada kontrol eder.

::: figure fig:cgt-hex {fig=d11-cgt-hex}
7 satırlı ve her satırda 7 hücreli iki dolu Hex tahtası. İlk oyuncu koyu hücrelere ve düz çizgiyle çizilen üst ve alt kenarlara sahiptir. İkinci oyuncu açık renkli hücrelere ve kesikli çizilen sol ve sağ kenarlara sahiptir. Solda: noktalarla işaretli koyu hücrelerden bir zincir üstü ve altı birleştirir. Sağda: açık renkli hücrelerden bir zincir solu ve sağı birleştirir. Her tahtada oyunculardan yalnızca birinin böyle bir zinciri vardır.
:::

::: proposition prop:cgt-hex-first (İlk oyuncu Hex'i kazanır)
$n$ satırlı ve her satırda $n$ hücreli her tahtada ilk oyuncunun bir kazanma stratejisi vardır.
:::

::: proof
Bir oyun, tahta dolduğunda ya da bir oyuncu kazandığında, en çok $n^2$ hamlede biter. @thm:cgt-hex gereğince oyun beraberlikle bitemez. Bu yüzden Zermelo teoremine göre oyunculardan birinin kazanma stratejisi vardır.

İkinci oyuncunun bir stratejisi olduğunu varsayalım. İlk oyuncu onu @prop:cgt-tic-tac-toe ispatındaki gibi çalar. Herhangi bir yere bir taş koyar, sonra ikinci oyuncunun stratejisini oynar ve fazla taşı yok sayar. Strateji fazla taşın hücresini isterse, başka herhangi bir yere bir taş koyar. Hex'te fazla bir taş hiçbir zaman zarar vermez, çünkü yalnızca sahibinin zincirlerine ekleme yapabilir. Böylece çalınan strateji, her oynayışa karşı ilk oyuncuyu kazandırır. O zaman iki strateji birbirine karşı oynadığında ikisi de kazanırdı ve bu imkânsızdır. Demek ki kazanma stratejisi ilk oyuncudadır.
:::

Kazanma stratejisi yalnızca küçük tahtalar için bilinir. 2 satırlı ve 3 satırlı tahtada doğru yere konan bir ilk taş çabuk kazandırır (@exr:cgt-hex-small). Büyük tahtalar için kazandıran bir ilk hamleyi kimse bilmez.

::: check chk:cgt-stealing
1. @thm:cgt-chomp ispatı, tek hücreli tahtada neden başarısız olur?
2. 1 satırlı ve $n \ge 2$ hücreli bir Chomp tahtasında kazandıran hamle nedir?
3. @prop:cgt-tic-tac-toe ispatında, $\sigma$ fazla hücreyi istediğinde sorun çıkar da ilk oyuncunun sahip olduğu başka bir hücreyi istediğinde neden çıkmaz?
4. @prop:cgt-hex-first ispatı @thm:cgt-hex teoremini nerede kullanır?
:::
