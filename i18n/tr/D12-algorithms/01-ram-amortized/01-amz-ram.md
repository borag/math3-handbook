---
title: Kelime RAM
source: content/D12-algorithms/01-ram-amortized/01-amz-ram.md
source_hash: "a0f52f34"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısa bir döngünün adımlarını sayın. $a[1], \dots, a[n]$ sayılarını toplamak için $s = 0$ yapın, sonra $i = 1, \dots, n$ için $a[i]$ değerini okuyun ve $s$'ye ekleyin. Her turda bir sayı okunur, eklenir, $i$ artırılır ve $i$ ile $n$ karşılaştırılır. Bu dört adımdır, bu yüzden döngünün maliyeti yaklaşık $4n$ adımdır. Peki bir bilgisayarın adımı bu kadar basit midir? İki sayıyı, büyüklükleri ne olursa olsun, tek adımda toplayabilir mi? Cevap makinenin bir modeline bağlıdır ve bu kısım bir modeli belirler.

## Algoritmalar ve model

Algoritma, kesin talimatlardan oluşan sonlu bir listedir. Bir girdi alır, talimatları birer birer uygular, sonlu sayıda talimattan sonra durur ve bir çıktı verir. D1, bir algoritmanın çalışma süresini en kötü durumdaki adım sayısı olarak tanımladı (@def:running-time), ama adımın ne olduğunu söylemedi. Bir adım, gerçek bir bilgisayarın girdi ne olursa olsun sabit bir sürede yaptığı bir işlem olmalıdır.

::: definition def:amz-word-ram (Kelime RAM)
$w \geq 1$ bir tam sayı, yani kelime büyüklüğü olsun. $M[0], M[1], M[2], \dots$ kelimelerinden oluşan bir belleği ve sabit sayıda yazmacı olan, her kelimesi ve her yazmacı 0 ile $2^w - 1$ arasında bir tam sayı tutan makineye **kelime RAM** (word RAM) denir. Kelime RAM tek adımda şu işlemlerden birini yapar:

1. $M[j]$ kelimesini bir yazmaca okumak ya da bir yazmacı $M[j]$ içine yazmak; burada $j$ adresi bir yazmaçtadır;
2. iki yazmacı toplamak, çıkarmak, çarpmak ya da kalanlı bölmek, karşılaştırmak veya bit bit birleştirmek;
3. bir karşılaştırma sağlanıyorsa ya da her durumda, programın başka bir talimatına atlamak.

$n$ büyüklüğünde bir girdi $n$ kelimeyi doldurur ve $w \geq \log_2 n$ olduğunu varsayarız. Bir çalıştırmanın maliyeti, adım sayısıdır.
:::

::: lean def:amz-word-ram
:::

@fig:amz-ram makineyi gösteriyor. $a[1..n]$ dizisi, bir $b$ başlangıç adresinden itibaren ardışık adresli kelimeleri doldurur, yani $a[i]$ değeri $b + i - 1$ adresindedir. Bir toplama adresi verir, bir okuma da $a[i]$ değerini verir. Modele adını veren rastgele erişim budur: her kelimenin okunma maliyeti, nerede olursa olsun aynıdır.

::: figure fig:amz-ram {fig=d12-amz-ram width=0.9}
Kelime RAM. İşlemcinin birkaç yazmacı vardır ve bir adımın işlemlerini yapar. Bellek, adresleri 0, 1, 2 ve böyle devam eden, $w$ bitlik kelimelerden oluşan bir satırdır. Burada $a[1..5]$ dizisi 100 adresinde başlar ve bir adım, 102 adresinden $a[3]$ değerini $r_3$ yazmacına okur.
:::

$w \geq \log_2 n$ koşulu, bir kelimenin girdinin her öğesinin adresini tutabileceğini söyler. Bu koşul olmasaydı makine son öğeye tek adımda ulaşamazdı bile. Gerçek bir bilgisayarda $w = 64$'tür ve bu, bir belleğe sığan her girdi için $\log_2 n$ değerinden büyüktür.

::: pitfall pit:amz-huge-words (Sınırsız büyüklükte kelimeler)
Bir kelime her büyüklükte tam sayı tutabilseydi model fazlasıyla güçlü olurdu. $x = 2$ ile başlayın ve her adımda $x$'in karesini alın. $k$ adım sonra $x = 2^{2^k}$ olur, bu $2^k + 1$ bitlik bir sayıdır. Hiçbir gerçek bilgisayar bunu $k$ adımda yapamaz. $w$ üzerindeki sınır bunu yasaklar: $w$ bite sığmayan bir çarpım, uzunluğuyla büyüyen bir maliyetle parçalar hâlinde hesaplanmalıdır.
:::

## Kesinleşen çalışma süresi

D1'deki $T(n)$ çalışma süresi artık belirli bir fonksiyondur: $n$ büyüklüğündeki bütün girdiler üzerinde kelime RAM'in en büyük adım sayısı. Kesin sayım yine de küçük seçimlere bağlıdır; örneğin $i \leftarrow i + 1$ ile $i \leq n$ testinin bir adım mı iki adım mı olduğu gibi. Bu seçimler sayımı en çok sabit bir çarpanla değiştirir. Bu yüzden $T(n) = O(n)$ ya da $T(n) = \Theta(n \log n)$ gibi bir sınır onlara bağlı değildir ve maliyetlerin çoğunu bu biçimde yazarız. Örneğin ilk paragraftaki toplam $\Theta(n)$ adım tutar ve ikili arama, @prop:asy-binary-search gereğince $O(\log n)$ adım tutar.

Bazı kısımlar yalnızca tek tür işlemi sayar; örneğin bir sıralama algoritmasının karşılaştırmalarını ya da bir sayacın çevirdiği bitleri. Bu sayım, adım sayısı için bir alt sınırdır ve çoğu zaman onun sabit bir kesridir.

## Bit modeli

Kelime RAM'in tam sayıları en çok $w$ bit uzunluğundadır. $m$ bitlik bir tam sayı $\lceil m/w \rceil$ kelimeyi doldurur ve bu tür tam sayıların aritmetiği kelime kelime yapılır. Büyük sayıların aritmetiği için bunun yerine, okuldaki gibi, tek bitler üzerindeki işlemleri sayarız. Bu bit modelinde okul yöntemi iki $m$ bitlik sayıyı $O(m)$ bit işlemiyle toplar ve $O(m^2)$ ile çarpar. Bölüm 3 bunları daha hızlı çarpar. Bu kitap bit modelini kullandığında bunu söyler.

## Sözde kod

Bu kitabın algoritmaları D1'in biçiminde, numaralı satırlarla yazılır. “$x = y$ yapın” metni $x$ değişkenine $y$ değerini verir ve bir döngünün tekrarladığı satırlar girintilidir. Sözde kodda diziler 1'den indislenir, yani $a[1..n]$ dizisinin öğeleri $a[1], \dots, a[n]$ olur. Go programları, Go'nun yaptığı gibi, onları 0'dan indisler. Sözde kodun her satırı, başka bir algoritmayı çağırmıyorsa ya da bir aralık üzerinde döngü yapmıyorsa, $O(1)$ adım tutar. Bölümün her Go programında adımlarını sayan bir `Steps` alanı ya da sonucu vardır; böylece testler sayılan maliyeti ispatlanan sınırla karşılaştırabilir.

::: check chk:amz-ram
1. İlk paragraftaki toplamda her okumadan önce bir adım daha $a[i]$ adresini hesaplar ve iki adım başlangıçta $s$ ile $i$ değerlerini ayarlar. Toplamın maliyeti kaç adımdır?
2. 2 kelimelik öğelerden oluşan $a[1..n]$ dizisi $b$ adresinde başlıyor. $a[i]$ hangi adreste başlar?
3. $w = \log_2 n$ olan kelime RAM, @pit:amz-huge-words içindeki kare alma hilesine neden uzun süre izin vermez?
:::
