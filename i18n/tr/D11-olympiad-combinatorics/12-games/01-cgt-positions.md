---
title: Konumlar ve kazanmak
source: content/D11-olympiad-combinatorics/12-games/01-cgt-positions.md
source_hash: "25b1c4e0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümdeki bir oyunun iki oyuncusu vardır ve oyuncular sırayla hamle yapar. İki oyuncu da konumun tamamını görür ve hiçbir şeyi zar ya da kart belirlemez. Önce bunu kesin hâle getiririz, sonra hangi konumların kazanılan konumlar olduğunu buluruz.

## Oyunlar ve konumlar

::: definition def:cgt-impartial (Kombinatoryal oyun, tarafsız oyun)
Bir **kombinatoryal oyun** (combinatorial game), bir konumlar kümesine ve bir başlangıç konumuna sahiptir. Her konum için, bir hamleyle ulaşılabilen konumlardan oluşan bir küme vardır. Bu küme, konumun seçenekleridir. İki oyuncu başlangıçtan itibaren sırayla hamle yapar ve her hamle, bulunulan konumdan onun seçeneklerinden birine gider. Oyunun sonlu olmasını isteriz: konumlar sonlu sayıdadır ve hiçbir oyun bir konumu iki kez ziyaret etmez. Hiç seçeneği olmayan konuma uç konum denir.

Her konumda iki oyuncunun da seçenekleri aynıysa oyun bir **tarafsız oyun**dur (impartial game). Hamle yapamayan oyuncunun, yani uç konumdaki oyuncunun kaybettiği kurala **normal oyun** (normal play) kuralı denir.
:::

::: lean def:cgt-impartial
:::

Bu anlamdaki bir oyun, @def:ivt-state-graph içindeki gibi bir [[state-graph|durum çizgesi]]dir. Her konumdan her seçeneğine bir ok gider. Hiçbir oyunun bir konumu iki kez ziyaret etmemesi koşulu, okların döngü oluşturmadığını söyler. Yani her oyun biter ve uzunluğu en çok konum sayısı kadardır.

@fig:cgt-opening içindeki yığın bir tarafsız oyundur. Konumları $0, 1, \dots, n$ yığınlarıdır, $k$ konumunun seçenekleri 0 ya da daha büyük olmaları koşuluyla $k - 1$ ve $k - 2$'dir ve tek uç konum 0'dır. Satrançta ve XOX oyununda iki oyuncunun taşları farklıdır, bu yüzden bu oyunlar tarafsız değildir. Bunlar taraflı oyunlardır. Bu bölümdeki teorinin büyük kısmı normal oyun altındaki tarafsız oyunlar hakkındadır, ama Kısım 2 ve 3 bazı taraflı oyunları da ele alır.

Tarafsız bir oyunda iki oyuncunun hamleleri aynı olduğu için, bir konumun sonucu yalnızca hamle sırası kendisinde olan oyuncunun mu yoksa diğer oyuncunun mu kazandığına bağlıdır.

::: definition def:cgt-p-position (P-konumu ve N-konumu)
$x$, normal oyun altındaki bir tarafsız oyunun konumu olsun. Son hamleyi yapan önceki oyuncu $x$ konumundan kazanmayı zorlayabiliyorsa $x$ bir **P-konumu**dur (P-position). Şimdi hamle yapması gereken sonraki oyuncu $x$ konumundan kazanmayı zorlayabiliyorsa $x$ bir **N-konumu**dur (N-position).
:::

::: lean def:cgt-p-position
:::

Kazanmayı zorlamak, bir stratejiye sahip olmak demektir: her turda bir hamle seçen ve diğer oyuncu ne yaparsa yapsın, kurala uyan her oyunun kazançla bittiği bir kural. Tanım, her konumun bu iki türden biri olduğunu söylemez. Sıradaki teorem bunu ispatlar.

## Sondan etiketlemek

::: theorem thm:cgt-zermelo (Her konumun bir kazananı vardır)
Normal oyun altındaki sonlu bir tarafsız oyunda her konum ya bir P-konumudur ya da bir N-konumudur, ikisi birden olamaz. Bir konum ancak ve ancak bütün seçenekleri N-konumu ise P-konumudur. Özellikle her uç konum bir P-konumudur.
:::

::: proof
Bir $x$ konumu için $r(x)$, $x$'ten başlayan en uzun oyunun uzunluğu olsun. Hiçbir oyun bir konumu iki kez ziyaret etmediği için bu sayı sonludur. $x$'in her $y$ seçeneği için $r(y) < r(x)$ olur, çünkü $y$'den başlayan bir oyunun önüne bir hamle eklemek $x$'ten başlayan bir oyun verir. $r(x)$ üzerinde güçlü tümevarım kullanırız.

$r(x) = 0$ ise $x$ uç konumdur. Hamle yapacak oyuncu hemen kaybeder, bu yüzden $x$ bir P-konumudur ve N-konumu değildir.

$r(x) \ge 1$ olsun. Tümevarım hipotezine göre $x$'in her seçeneği bir P-konumu ya da bir N-konumudur, ikisi birden değildir. Bir $y$ seçeneğinin P-konumu olduğunu varsayalım. O zaman hamle yapacak oyuncu $y$'ye gider ve bundan sonra, $y$'yi önceki oyuncu için kazandıran stratejiyi oynar. Bu kazandırır, yani $x$ bir N-konumudur. Diğer oyuncunun $x$'i kazandıran bir stratejisi yoktur, çünkü böyle bir strateji her hamleyi, $y$'ye giden hamleyi de yenmek zorunda olurdu.

Bunun yerine $x$'in her seçeneğinin bir N-konumu olduğunu varsayalım. Hamle yapacak oyuncu hangi hamleyi yaparsa yapsın, diğer oyuncu bir N-konumunda sonraki oyuncu olur ve orada kazandıran bir stratejiye sahiptir. Yani $x$ bir P-konumudur ve daha önceki gibi N-konumu değildir.
:::

::: lean thm:cgt-zermelo
:::

İspat bir algoritmadır. Uç konumları P diye etiketleyin. Sonra bir konumu, seçeneklerinden biri P etiketi alır almaz N diye, bütün seçenekleri N etiketi alır almaz P diye etiketleyin. En küçük $r(x)$ değerine sahip konumlar etiketlerini ilk önce alır. @fig:cgt-opening içinde etiketler yapraklardan ağacın yukarısına doğru çıkar.

İspattan bir kazandıran strateji de çıkar. Bir N-konumundan bir P-konumuna gidin. Diğer oyuncu bu durumda bir N-konumuna gider, çünkü bir P-konumunun her seçeneği bir N-konumudur, siz de yeniden bir P-konumuna gidersiniz. Oyun bir uç konumda biter ve bu konum bir P-konumudur. Son hamleyle oraya ulaşan oyuncu kazanır.

E. Zermelo 1913'te, beraberlikle bitebilen taraflı bir oyun olan satranç hakkında yazdı [@zermelo1913]. Kitaplar onun sonucunu çoğu zaman bu türden bir teorem olarak yazar, ama makalesi başka sorular soruyordu [@schwalbe2001]. Aynı tümevarım bunu da ispatlar. İki oyunculu, tam bilgili, şansın olmadığı ve bir oyunun iki oyuncudan biri için kazançla ya da beraberlikle bitebildiği sonlu bir oyun alın. O zaman şu üç şeyden tek biri doğrudur: birinci oyuncu kazanmayı zorlayabilir, ikinci oyuncu kazanmayı zorlayabilir ya da her oyuncu en azından beraberliği zorlayabilir. Bu biçimi Kısım 3'te XOX ve Hex için kullanırız.

## Çıkarma oyunları

$S$ pozitif tam sayılardan oluşan bir küme olsun. $S$ kümesiyle oynanan çıkarma oyununda konum bir taş yığınıdır ve bir hamle, $S$ içindeki bir $s$ için $s$ taş alır. Hamle yapamayan oyuncu kaybeder. @fig:cgt-opening içindeki oyun, $S = \{1, 2\}$ ile oynanan çıkarma oyunudur.

::: example ex:cgt-take-one-two (Bir ya da iki alın)
$S = \{1, 2\}$ ile oynanan çıkarma oyununda $n$ taşlık bir yığın ancak ve ancak $3$, $n$'yi bölüyorsa P-konumudur.

@thm:cgt-zermelo koşulunu $P = \{0, 3, 6, \dots\}$ kümesi için kontrol ederiz. 0 yığını $P$ içindedir. $m \ge 1$ olmak üzere $3m$ yığınından yapılan hamleler $3m - 1$ ve $3m - 2$'ye gider ve bunlar $P$ içinde değildir. $3m + 1$ yığınından bir taş alan hamle $P$ içindeki $3m$'ye gider. $3m + 2$ yığınından iki taş almak $3m$'ye gider. Yani $P$ dışındaki her konumun $P$ içinde bir seçeneği vardır ve $P$ içindeki konumların seçenekleri $P$ dışındadır. $n$ üzerinde güçlü tümevarımla P-konumları tam olarak $P$ içindeki konumlardır.
:::

Örnekteki ispat, tekrar tekrar kullandığımız bir biçime sahiptir. Bir $P$ konumlar kümesinin P-konumlarının kümesi olduğunu ispatlamak için iki şeyi kontrol etmek yeter:

1. $P$ içindeki bir konumdan $P$ içindeki bir konuma giden hamle yoktur;
2. $P$ dışındaki her konumdan $P$ içine giden bir hamle vardır.

O zaman uç konumlar, hamleleri olmadığı için ikinci koşul gereğince $P$ içindedir. @thm:cgt-zermelo ispatındaki gibi $r(x)$ üzerinde yapılan bir tümevarım, $P$'nin tam olarak P-konumlarının kümesi olduğunu gösterir.

::: example ex:cgt-one-three-four (Bir, üç ya da dört alın)
$S = \{1, 3, 4\}$ ile oynanan çıkarma oyununda $n$ taşlık bir yığın ancak ve ancak $n$'nin 7'ye bölümünden kalan 0 ya da 2 ise P-konumudur.

$P$ bu yığınların kümesi olsun. Birinci koşul için $P$ içinde bir $n$ ve $S$ içinde bir $s$ alın. $n \equiv 0$ için $n - s$ sayılarının kalanları $6, 4, 3$, $n \equiv 2$ için $1, 6, 5$'tir ve hepsi 7 modülüne göredir. Hiçbiri 0 ya da 2 değildir. İkinci koşul için kalanı 1, 3, 4, 5 ya da 6 olan bir yığının $P$ içine giden bir hamlesi vardır. Kalanı 1 ve 3 olanlardan 1 alın, 4 ve 6 olanlardan 4 alın, 5 olandan 3 alın. Bu hamleler geçerlidir, çünkü yığın kalanından az değildir.
:::

@fig:cgt-subtraction solda bu oyunun P-konumlarını gösteriyor. 7'şerli satırlara yazılınca iki sütunu doldururlar. Küçük bir $S$ kümesi çoğu zaman böyle bir periyot verir. Kısım 6 her sonlu $S$'nin bunu verdiğini ispatlar. Sonsuz bir $S$ ise örüntüsüz P-konumları verebilir. Resmin sağ tarafı bir sonraki problemin oyununu gösteriyor.

::: figure fig:cgt-subtraction {fig=d11-cgt-subtraction}
Sol: $S = \{1, 3, 4\}$ ile oynanan çıkarma oyununun 0'dan 34'e kadar yığınları, 7'şerli satırlarda. P-konumları boyalıdır; bunlar kalanı 0 ya da 2 olan yığınlardır. Sağ: bir hamlenin bir asal sayıdan bir eksik taş aldığı @prop:cgt-prime-heap oyununun 0'dan 71'e kadar yığınları, 12'şerli satırlarda. 71'e kadar P-konumları 0, 3, 8, 11, 32, 35, 56, 59, 64 ve 67'dir.
:::

::: proposition prop:cgt-prime-heap (Putnam 2006, Problem A2)
Alice ve Bob, başlangıçta $n$ taşı olan bir yığından sırayla taş alarak bir oyun oynuyor. Her turda alınan taş sayısı bir asal sayıdan bir eksik olmalıdır. Son taşı alan oyuncu kazanır. Alice ilk oynar. Bob'un kazandıran bir stratejisinin olduğu sonsuz sayıda $n$ bulunduğunu ispatlayın. (Örneğin $n = 17$ ise Alice 6 alıp 11 bırakabilir; sonra Bob 1 alıp 10 bırakabilir; sonra Alice kalan taşları alarak kazanabilir.)

Bu, 2006 Putnam yarışmasının A2 problemidir [@putnam2006].
:::

Bob ancak ve ancak $n$, $S = \{p - 1 : p \text{ asal}\} = \{1, 2, 4, 6, 10, 12, \dots\}$ ile oynanan çıkarma oyununun bir P-konumu ise $n$'den kazanır. Sonsuz sayıda P-konumuna ihtiyacımız var. 71'e kadar olan listemizde bunlardan on tane var, ama bir kural göstermiyor, bu yüzden çelişkiyle ilerleriz.

::: proof
P-konumları kümesinin sonlu olduğunu varsayalım. Bu küme 0'ı içerir, bu yüzden en büyük bir $M \ge 0$ elemanı vardır. Şunu tanımlayalım:
$$ n = (M + 2)! + M + 1 . $$
O zaman $n > M$ olduğundan $n$ bir N-konumudur. @thm:cgt-zermelo gereğince seçenekleri arasında $0 \le b \le M$ olan bir P-konumu $b$ vardır. Hamle $n - b$ taş alır, bu yüzden $n - b + 1$ bir asaldır. Ama şu eşitlik geçerlidir:
$$ n - b + 1 = (M + 2)! + (M + 2 - b) , $$
Ayrıca $2 \le M + 2 - b \le M + 2$ olur. Yani $M + 2 - b$, $(M + 2)!$'i böler ve $n - b + 1$'i de böler. $n - b + 1 > M + 2 - b \ge 2$ olduğu için $n - b + 1$ asal değildir. Bu çelişki, sonsuz sayıda P-konumu olduğunu ve Bob'un bunların her birinden kazandığını gösterir.
:::

İspat hiçbir P-konumu bulmaz. Yalnızca her $M$'nin ötesinde, en çok $M$ taşlık bir yığına giden hamlesi olmayan bir yığın bulunduğunu gösterir. $(M + 2)! + 2, \dots, (M + 2)! + M + 2$ sayıları $M + 1$ ardışık bileşik sayıdan oluşan bir dizidir ve ispat bu diziyi, $n$'den $\{0, \dots, M\}$ kümesine giden her hamleyi engellemek için kullanır.

::: check chk:cgt-positions
1. $S = \{1, 2\}$ ile oynanan çıkarma oyununda 15 taşlık bir yığın P-konumu mudur, N-konumu mudur? Varsa kazandıran bir hamle verin.
2. $S = \{1, 3, 4\}$ ile oynanan çıkarma oyununda 20'den ve 26'dan kazandıran bir hamle bulun.
3. Normal oyun altında her uç konum neden bir P-konumudur?
4. @prop:cgt-prime-heap ispatında $M = 3$ için $n$ kaçtır ve $n$'den yapılan bir hamle en çok 3 taşlık bir yığına ulaşacaksa kaç taş alabilir?
:::
