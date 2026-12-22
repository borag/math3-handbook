---
title: "Doğruluk: değişmezler ve varyantlar"
source: content/D12-algorithms/01-ram-amortized/02-amz-invariants.md
source_hash: "8c6d7cd9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir sıradaki on iki bayrağı rengine göre sıralayın: önce kırmızılar, sonra beyazlar, sonra maviler. Bir kerede yalnızca bir bayrağa bakabilirsiniz, iki bayrağın yerini değiştirebilirsiniz ve sıra boyunca bir kez geçmek istiyorsunuz. Okumaya devam etmeden önce bunu R B W W R B W R B W R W sırasında deneyin (R kırmızı, W beyaz, B mavi). Siz çalışırken sırayla ilgili hangi bilgiler doğru kalıyor? Ve neden bitirmek zorundasınız?

Bu iki soru, bir döngünün ispatının iki yarısıdır. Değişmez birinci soruya cevap verir ve doğru sonucu verir. Varyant ikinci soruya cevap verir ve döngünün durduğunu ispatlar.

## Değişmezler

Bir döngü değişmezi (@def:loop-invariant), ilk geçişten önce doğru olan ve her geçişin doğru bıraktığı bir önermedir. Değişmezle yapılan bir ispatın üç parçası vardır:

1. başlangıç: değişmez ilk geçişten önce doğrudur;
2. koruma: değişmez ve döngü koşulu bir geçişten önce doğruysa, değişmez geçişten sonra da doğrudur;
3. bitiş: döngü durduğunda, değişmez ve koşulun değili sonucu verir.

Geçiş sayısı üzerinden tümevarımla, değişmez her geçişten sonra doğrudur. Ama üçüncü parça, döngünün durup durmadığı hakkında hiçbir şey söylemez. `while true: do nothing` döngüsü her değişmezi korur ve hiçbir sonuç vermez.

## Varyantlar

::: definition def:amz-variant (Döngü varyantı)
Algoritmanın değişkenlerinin, değerleri $\mathbb{N}$ içinde olan ve döngüden her geçişin değerini küçülttüğü bir $V$ fonksiyonuna döngünün bir **döngü varyantı** (loop variant) denir.
:::

::: lean def:amz-variant
:::

$V$'nin ilk geçişten önceki değeri $V_0$ ise, $k$ geçişten sonra değeri en çok $V_0 - k$ olur. $V \geq 0$ olduğundan döngü en çok $V_0$ geçiş yapar. Bir doğal sayı sonsuza kadar azalamaz ve bütün argüman budur. Bir varyant çoğu zaman maliyet için de bir sınır verir. $V$'nin değeri her geçişte yarısına ya da daha azına inerse, döngü $V \geq 1$ iken en çok $\lfloor \log_2 V_0 \rfloor + 1$ geçiş yapar.

Öklid algoritması (@alg:euclid), $b \neq 0$ iken $(a, b)$ ikilisini $(b, a \bmod b)$ ile değiştirir. Değişmezi, $(a_0, b_0)$ girdisi için $\gcd(a, b) = \gcd(a_0, b_0)$ eşitliğidir ve F1 bunu @thm:euclid-algorithm ile ispatlamıştı. Varyantı $b$'dir.

::: proposition prop:amz-euclid-variant (Öklid algoritması için bir varyant)
$a, b \in \mathbb{N}$ olsun. @alg:euclid içinde ikinci sayı $b$ bir döngü varyantıdır, bu yüzden döngü en çok $b$ geçişten sonra durur. $b \geq 1$ ise en çok $2 \lfloor \log_2 b \rfloor + 2$ geçişten sonra durur.
:::

::: proof
Bir geçiş $b$'yi $a \bmod b$ ile değiştirir ve $b \geq 1$ iken $a \bmod b < b$'dir. Yani $b$ bir varyanttır. Şimdi $r = a \bmod b \geq 1$ olmak üzere $(a, b)$'den $(b, r)$'ye, oradan $(r, b \bmod r)$'ye giden iki geçişe bakın. $b \geq r \geq 1$ olduğundan @prop:div-euclid-halving, $b \bmod r < b/2$ verir. Dolayısıyla döngü durmamışsa, $2k$ geçişten sonra ikinci sayı $b/2^k$'den küçüktür. $k = \lfloor \log_2 b \rfloor + 1$ alın. O zaman $b < 2^k$ olur, yani ikinci sayı 1'den küçüktür, dolayısıyla 0'dır. Döngü en çok $2k$ geçişten sonra durmuştur.
:::

::: lean prop:amz-euclid-variant
:::

$(89, 55)$ için döngü 9 geçiş yapar ve sınır $2 \cdot 5 + 2 = 12$'dir. @sec:amz-lean bu geçişleri Lean ile sayar.

İkili arama (@alg:binary-search) için değişmez şudur: “$x$ listedeyse, $a_{\mathit{lo}}, \dots, a_{\mathit{hi}-1}$ arasındadır”. Varyantı, geriye kalan aralığın uzunluğu olan $\mathit{hi} - \mathit{lo}$'dur. Her geçiş ya bir sonuç döndürür ya da bu uzunluğu yarısına ya da daha azına indirir ve @prop:asy-binary-search bunu $\lfloor \log_2 n \rfloor + 1$ sınırına çevirmişti.

::: pitfall pit:amz-no-progress (İlerleme yapmayan bir geçiş)
İkili aramayı, $\mathit{lo}$ değerini $\mathit{mid} + 1$ yerine $\mathit{mid}$ yapacak biçimde değiştirin. Değişmez yine korunur, ama $\mathit{hi} - \mathit{lo}$ artık bir varyant değildir. $\mathit{lo} = 0$, $\mathit{hi} = 1$ ve $a_0 < x$ için $\mathit{mid} = 0$ bulunur ve döngü sonsuza kadar yeniden $\mathit{lo} = 0$ atar. Döngünün her dalının varyantı küçülttüğünü, en küçük değerlerde de kontrol edin.
:::

## Hollanda bayrağı

İlk paragraftaki problem, Hollanda bayrağı problemidir. Algoritma sırayı dört bölgede tutar: kırmızı bayraklar, beyaz bayraklar, henüz bakmadığı bayraklar ve mavi bayraklar. @fig:amz-dutch-flag bölgeleri ve aralarındaki $\mathit{lo}$, $\mathit{mid}$ ve $\mathit{hi}$ konumlarını gösteriyor.

::: algorithm alg:amz-dutch-flag (Üç parçalı bölüntüleme)
Girdi: kırmızı, beyaz ve mavi renklerinden oluşan bir $a[1..n]$ dizisi.

1. $\mathit{lo} = 1$, $\mathit{mid} = 1$ ve $\mathit{hi} = n$ olsun
2. $\mathit{mid} \le \mathit{hi}$ iken:
3. $\quad$ $a[\mathit{mid}]$ kırmızıysa: $a[\mathit{lo}]$ ile $a[\mathit{mid}]$ öğelerinin yerini değiştirin, $\mathit{lo}$ ve $\mathit{mid}$ değerlerine 1 ekleyin
4. $\quad$ değilse, $a[\mathit{mid}]$ beyazsa: $\mathit{mid}$ değerine 1 ekleyin
5. $\quad$ değilse: $a[\mathit{mid}]$ ile $a[\mathit{hi}]$ öğelerinin yerini değiştirin ve $\mathit{hi}$ değerinden 1 çıkarın
:::

::: figure fig:amz-dutch-flag {fig=d12-amz-dutch-flag width=0.9}
R B W W R B W R B W R W sırasında, 12 geçişin 5'inden sonra @alg:amz-dutch-flag algoritmasının değişmezi. $\mathit{lo}$'dan önceki hücreler kırmızı, $\mathit{lo}$'dan $\mathit{mid} - 1$'e kadar olan hücreler beyaz, $\mathit{mid}$'den $\mathit{hi}$'ya kadar olan hücreler bilinmiyor (gri) ve $\mathit{hi}$'dan sonraki hücreler mavidir.
:::

::: example ex:amz-flag (Bayrak algoritması doğrudur)
Değişmez şudur: $a[1..\mathit{lo}-1]$ kırmızı, $a[\mathit{lo}..\mathit{mid}-1]$ beyaz, $a[\mathit{hi}+1..n]$ mavidir ve dizi girdideki bayrakları içerir. Başlangıçta üç bölge de boştur, bu yüzden değişmez doğrudur. Değişmezin doğru olduğunu ve $\mathit{mid} \le \mathit{hi}$ olduğunu varsayın. $a[\mathit{mid}]$ kırmızıysa, $a[\mathit{lo}]$ ilk beyaz bayraktır, ya da $\mathit{lo} = \mathit{mid}$ ise aynı bayraktır. Yer değiştirme kırmızı bayrağı $\mathit{lo}$'ya, bir beyaz bayrağı $\mathit{mid}$'e koyar, böylece iki bölge de bir yer sağa kayar. $a[\mathit{mid}]$ beyazsa beyaz bölge bir büyür. Maviyse yer değiştirme onu $\mathit{hi}$'ya koyar ve mavi bölge bir büyür. Yer değiştirmeler bayrak kümesini değiştirmez.

Varyant, bilinmeyen bölgenin büyüklüğü olan $\mathit{hi} - \mathit{mid} + 1$'dir. Her geçiş $\mathit{mid}$'e 1 ekler ya da $\mathit{hi}$'dan 1 çıkarır, bu yüzden varyant tam 1 azalır. Dolayısıyla döngü tam $n$ geçiş yapar. Döngü durduğunda $\mathit{mid} = \mathit{hi} + 1$ olur, bilinmeyen bölge boştur ve değişmez sıranın sıralanmış olduğunu söyler.
:::

`amortized` paketinin Go fonksiyonu `Flag`, aynı işi 0'dan başlayan indislerle yapar. Onun `hi` değeri bilinmeyen bölgeden bir yer sonrasını gösterir, bu yüzden varyant `hi - mid`'dir:

```go file=examples/D12/amortized/flag.go region=flag
// Invariant: a[:lo] is red, a[lo:mid] is white, a[mid:hi] is unknown, a[hi:] is blue.
lo, mid, hi := 0, 0, len(a)
for mid < hi { // variant: hi - mid, the size of the unknown region
    steps++
    switch a[mid] {
    case 0:
        a[lo], a[mid] = a[mid], a[lo]
        lo++
        mid++
    case 1:
        mid++
    default:
        hi--
        a[mid], a[hi] = a[hi], a[mid]
    }
}
```

## Özyinelemeli algoritmalar

Özyinelemeli bir algoritma kendini daha küçük girdiler üzerinde çağırır. İspatı, girdinin büyüklüğü üzerinden güçlü tümevarımla (@thm:strong-induction) yapılır. Daha küçük girdilerdeki çağrıların doğru olduğunu varsayın ve $n$ büyüklüğündeki girdi için çağrının doğru olduğunu ispatlayın. Büyüklük varyantın rolünü oynar. Çağrı zincirinin, algoritmanın doğrudan cevapladığı bir durumda bitmesi için büyüklük her çağrıda azalmalıdır.

::: example ex:amz-power (Yarılayarak kuvvet alma)
$x^n$ değerini hesaplamak için $n = 0$ ise 1 döndürün. Aksi hâlde özyinelemeli bir çağrıyla $y = x^{\lfloor n/2 \rfloor}$ hesaplayın ve $n$ çiftse $y^2$, tekse $y^2 x$ döndürün. Doğruluk: $n = 0$ durumu doğrudur. $n \geq 1$ için $\lfloor n/2 \rfloor < n$ olduğundan, çağrı güçlü tümevarım varsayımı gereğince $x^{\lfloor n/2 \rfloor}$ döndürür. O zaman $y^2 = x^{2 \lfloor n/2 \rfloor}$ olur ve bu, çift $n$ için $x^n$, tek $n$ için $x^{n-1}$'dir. Maliyet: çağrıların üsleri $n$, $\lfloor n/2 \rfloor$, $\lfloor n/4 \rfloor$ ve böyle devam eder, bu yüzden $n \geq 1$ için $\lfloor \log_2 n \rfloor + 2$ çağrı vardır ve her birinde $O(1)$ çarpma yapılır.
:::

::: check chk:amz-invariants
1. @alg:amz-dutch-flag algoritmasını R B W W R B W R B W R W sırasında sonuna kadar çalıştırın. Kaç yer değiştirme yapar?
2. Bir döngü $i = 0$ ve $j = n$ ile başlar ve $i < j$ iken $i$'ye 2 ekler ya da $j$'den 1 çıkarır. Bir varyant verin.
3. @ex:amz-power içinde $\lfloor n/2 \rfloor < n$ koşulu neden gereklidir ve hangi $n$ için sağlanmaz?
:::
