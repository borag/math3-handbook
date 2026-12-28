---
title: "Adım kuralları ve formüller"
source: content/S20-sequences-and-series/07-recursion-fibonacci/01-rcs-rules.md
source_hash: "a353629f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1'de bir diziyi, $a_n = n^2$ gibi bir genel terim formülüyle vermiştik. Böyle bir formülle 100. terimi hemen hesaplayabiliriz. Bir diziyi vermenin ikinci bir yolu daha var: dizinin nereden başladığını ve her terimin kendinden önceki terimden nasıl bulunacağını söyleriz. Bir hesap tablosunda bir sütunu, üstteki hücreye başvuran tek bir formülle doldurduğunuzda tablo bu biçimde çalışır.

## Bir diziyi vermenin iki yolu

::: definition def:rcs-recursive (İndirgeme bağıntısı)
Bir $(a_n)$ dizisinin bir ya da daha fazla ilk terimini ve sonraki her terimi kendinden önceki terimlerden hesaplayan bir kuralı veren tanıma **indirgeme bağıntısı** denir. $a_n$ terimini doğrudan $n$ indisinden veren formüle ise **açık formül** denir. İndirgeme bağıntısıyla verilen diziye okul kitaplarında indirgemeli dizi de denir.
:::

$a_1 = 5$, $a_{n+1} = a_n + 3$ kuralı bir indirgeme bağıntısıdır. Terimleri 5, 8, 11, 14 diye birbiri ardından verir. Bununla $a_{100}$'ü bulmak için önce ondan önceki 99 terimi hesaplamamız gerekir. $a_n = 3n + 2$ formülü ise açıktır. Aynı diziyi verir ve $a_{100} = 302$ değerini hemen verir.

::: example ex:rcs-known (Eski diziler yeni biçimde)
1. İlk terimi $a$ ve ortak farkı $d$ olan bir [[arithmetic-sequence|aritmetik dizinin]] indirgeme bağıntısı $a_1 = a$, $a_{n+1} = a_n + d$'dir. Açık formülü @prop:ari-nth gereğince $a_n = a + (n - 1)d$'dir.
2. İlk terimi $a$ ve [[common-ratio|ortak oranı]] $r$ olan bir [[geometric-sequence|geometrik dizinin]] kuralı $a_1 = a$, $a_{n+1} = r a_n$, açık formülü $a_n = a r^{n-1}$'dir.
3. Faktöriyellerin kuralı $1! = 1$, $(n + 1)! = (n + 1) \cdot n!$'dir. Kural, önceki terimin yanında $n$ indisini de kullanır. Açık formül $n! = 1 \cdot 2 \cdot 3 \cdots n$ çarpımıdır.
:::

Kural bir $f$ fonksiyonu için $a_{n+1} = f(a_n)$ ise her adımda $f$ makinesi bir kez çalışır. Yani $a_2 = f(a_1)$, $a_3 = f(f(a_1))$ olur ve genel olarak $a_n$, S17'deki $f^{n-1}(a_1)$ yinelemesidir (@def:fcomp-iterate).

## Hanoi kuleleri

S18'deki @exr:dbl-hanoi alıştırmasında üç çubuklu ve $n$ diskli bir bulmacayla karşılaşmıştık. Bir hamle, bir çubuğun en üstteki diskini başka bir çubuğa taşır ve bir disk hiçbir zaman daha küçük bir diskin üstüne konamaz. $M_n$, $n$ diskin hepsini birinci çubuktan üçüncü çubuğa taşıyan en az hamle sayısı olsun.

@fig:rcs-hanoi planı gösteriyor. En büyük disk ancak öteki bütün diskler başka bir çubuktayken hareket edebilir. O hâlde üstteki $n$ diski ortadaki çubuğa taşırız, sonra en büyük diski taşırız, sonra $n$ diski onun üstüne taşırız. Bu şu kuralı verir:
$$ M_1 = 1, \qquad M_{n+1} = 2M_n + 1. $$
İlk terimler 1, 3, 7, 15, 31, 63'tür. Her terim 2'nin bir kuvvetinden bir eksiktir ve açık formülün $M_n = 2^n - 1$ olduğunu tahmin ederiz.

::: figure fig:rcs-hanoi {fig=s20-rcs-hanoi width=0.85}
$n + 1$ disk için plan. (a) Başlangıç. (b) $M_n$ hamleden sonra üstteki $n$ disk ortadaki çubuktadır. (c) Bir hamle en büyük diski üçüncü çubuğa taşır. (d) $M_n$ hamle daha sonra $n$ disk en büyük diskin üstünde durur.
:::

Altı terimden yapılan bir tahmin ispat değildir. Ama burada tahmini, indirgeme bağıntılarının genel bir özelliğiyle ispatlayabiliriz.

::: proposition prop:rcs-same-start (Aynı başlangıç ve aynı kural)
Bir kural, $n + 1$ indisli terimi $n$ ve $n$ indisli terimden hesaplasın. $(a_n)$ ve $(b_n)$ dizilerinin ikisi de bu kurala uyuyorsa ve $a_1 = b_1$ ise her $n \ge 1$ için $a_n = b_n$ olur.
:::

::: proof
Bir $n$ indisi için $a_n = b_n$ olsun. Kural $a_{n+1}$'i $n$ ve $a_n$'den, $b_{n+1}$'i $n$ ve $b_n$'den hesaplar. Girdiler aynıdır, bu yüzden $a_{n+1} = b_{n+1}$ olur. Yani eşitlik her indisten bir sonrakine geçer. $n = 1$ için doğrudur, bu yüzden $n = 2$ için, sonra $n = 3$ için ve böylece her indis için doğrudur. Bölüm 8 bu tür bir akıl yürütmeye tümevarımla ispat der.
:::

Bir açık formülü ispatlamak için iki şeyi kontrol ederiz: formül doğru ilk terimi verir ve formül kurala uyar.

::: example ex:rcs-hanoi-proof (Kuleler için formül)
$b_n = 2^n - 1$ olsun. O zaman $b_1 = 1 = M_1$ olur. Ayrıca her $n$ için şu eşitlik geçerlidir:
$$ 2b_n + 1 = 2(2^n - 1) + 1 = 2^{n+1} - 1 = b_{n+1}, $$
yani $(b_n)$ dizisi $b_{n+1} = 2b_n + 1$ kuralına uyar. @prop:rcs-same-start gereğince her $n$ için $M_n = 2^n - 1$'dir. 10 diskli bulmaca $2^{10} - 1 = 1023$ hamle ister. $2^n - 1$ sayısı aynı zamanda Bölüm 5'teki $1 + 2 + 4 + \dots + 2^{n-1}$ [[geometric-sum|geometrik serisidir]].
:::

::: pitfall pit:rcs-no-start (Bir kural başlangıcını ister)
İlk terimi olmayan $a_{n+1} = 2a_n + 1$ kuralı bir dizi belirlemez. $a_1 = 1$ için 1, 3, 7, 15, 31 verir ama $a_1 = 2$ için 2, 5, 11, 23, 47 verir. Bir indirgeme bağıntısı her zaman ilk terimiyle birlikte gelir ve açık formül bu terimle uyuşmalıdır.
:::

## $a_{n+1} = r a_n + c$ biçimindeki kurallar

Kulelerin kuralı, $r$ ve $c$ sabit sayılar olmak üzere $a_{n+1} = r a_n + c$ kuralının bir örneğidir. Her adımda $f(x) = rx + c$ doğrusal fonksiyonu çalışır. $r \ne 1$ için S17'deki @thm:fcomp-linear-iterate, $f$'nin yinelemelerini $p = \frac{c}{1 - r}$ [[fixed-point-of-function|sabit noktası]] çevresinde verir. Bu teorem dizilerin diliyle şunu söyler.

::: proposition prop:rcs-linear ($a_{n+1} = r a_n + c$ kuralı)
$r \ne 1$ olsun, $p = \frac{c}{1 - r}$ olsun ve her $n \ge 1$ için $a_{n+1} = r a_n + c$ olsun. O zaman her $n \ge 1$ için şu eşitlik geçerlidir:
$$ a_n = p + r^{n-1}(a_1 - p) \quad \text{koşul: } n \ge 1. $$
:::

::: proof
$b_n = p + r^{n-1}(a_1 - p)$ olsun. O zaman $b_1 = p + (a_1 - p) = a_1$ olur. $p = \frac{c}{1 - r}$ olduğundan $p - rp = c$ olur, yani $rp + c = p$. Buradan şu eşitlik çıkar:
$$ r b_n + c = rp + c + r^n(a_1 - p) = p + r^n (a_1 - p) = b_{n+1}. $$
Yani $(b_n)$ dizisinin başlangıcı ve kuralı $(a_n)$ ile aynıdır ve @prop:rcs-same-start gereğince $a_n = b_n$ olur.
:::

Kuleler için $r = 2$ ve $c = 1$ olduğundan $p = -1$ ve yine $M_n = -1 + 2^{n-1}(1 + 1) = 2^n - 1$ bulunur. S18'deki @prop:cmpd-loan önermesinde bir kredinin bakiyesi de aynı biçimde bir kurala uyar.

::: example ex:rcs-pond (Bir göletteki balıklar)
Bir gölette 500 kg balık var. Her yıl balıkçılar balığın %20'sini alıyor, sonra yavru balıklar 300 kg ekliyor. $a_n$, $n$. yılın başındaki balık kütlesi olsun (kg cinsinden). O zaman $a_1 = 500$ ve $a_{n+1} = 0.8 a_n + 300$ olur. Burada $p = \frac{300}{0.2} = 1500$ olduğundan şu eşitlik geçerlidir:
$$ a_n = 1500 - 1000 \cdot 0.8^{n-1}. $$
Kütleler 500, 700, 860, 988 diye gider. $0.8^{n-1}$ giderek küçüldüğünden kütle 1500 kg'a gittikçe yaklaşır ama onun altında kalır (@fig:rcs-pond). 1500 kg balığı olan bir gölet 1500 kg'da kalır: balıkçılar 300 kg alır, yavru balıklar 300 kg ekler.
:::

::: figure fig:rcs-pond {fig=s20-rcs-pond width=0.7}
@ex:rcs-pond örneğindeki $a_n = 1500 - 1000 \cdot 0.8^{n-1}$ kütleleri, $n = 1$ ile 15 arasında noktalar olarak. Kütleler 1500 sabit noktasına (kesikli çizgi) doğru yükselir ve çizgiye olan her fark, bir önceki farkın 0.8 katıdır.
:::

::: check chk:rcs-rules
1. $a_1 = 2$ ve $a_{n+1} = 3a_n - 2$ olan dizinin ilk beş terimini yazın.
2. 7, 11, 15, 19 diye devam eden dizi için bir indirgeme bağıntısı ve bir açık formül verin.
3. Birinci sorudaki dizinin $a_n = 3^{n-1} + 1$ olduğunu ispatlamak için @prop:rcs-same-start önermesini kullanın.
4. Bir kural $a_{n+1} = 0.5 a_n + 6$ olsun. Sabit nokta $p$'yi ve $a_1 = 20$ için açık formülü bulun.
:::
