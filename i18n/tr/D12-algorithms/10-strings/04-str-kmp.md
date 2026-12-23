---
title: Knuth-Morris-Pratt algoritması
source: content/D12-algorithms/10-strings/04-str-kmp.md
source_hash: "c392b893"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Uyuşmazlıktan sonraki kaydırma

Örüntü $s$ kaydırmasında dursun ve ilk $q$ harfi eşleşsin, yani $t[s:s+q] = p[0:q]$ olsun. Sonraki harf farklı olsun: $t_{s+q} \ne p_q$. Saf eşleyici $s + 1$ kaydırmasına geçer ve yeniden $p_0$'dan başlar. $0 < d < q$ olmak üzere bir $s + d$ kaydırması ancak $p[0:q-d] = t[s+d:s+q] = p[d:q]$ ise, yani ancak $p[0:q]$ kelimesinin $q - d$ uzunluğunda bir kenarlığı varsa bir geçiş olabilir. Böyle en küçük $d$ değeri $q - \pi(q)$'dur. Bu yüzden örüntü bir seferde $q - \pi(q)$ kadar kaydırılabilir. Yeni kaydırmada ilk $\pi(q)$ harfin eşleştiği zaten bilinir ve karşılaştırma, $p_{\pi(q)}$ ile aynı $t_{s+q}$ metin harfi arasında sürer. @fig:str-kmp-shift içindeki resim böyle bir adımı gösterir.

::: figure fig:str-kmp-shift {fig=d12-str-kmp-shift width=0.85}
ababaca örüntüsü, ababababacaba metninin 0 kaydırmasında. Beş harf eşleşir ve 5 konumundaki b metin harfi c'den farklıdır. $\pi(5) = 3$ olduğu için örüntü $5 - 3 = 2$ kadar kaydırılır ve aba kenarlığı eşleşen son üç harfin altına gelir. Sonraki karşılaştırma yine 5 konumundadır.
:::

Metin işaretçisi hiçbir zaman geri gitmez. Eşleyici tek bir $q$ sayısı tutar: $p$'nin şimdiye kadar okunan metinle eşleşen kısmının uzunluğu. Eşleyici $t$'nin her harfini soldan sağa bir kez okur.

## Eşleyici

**Knuth-Morris-Pratt algoritması** (Knuth-Morris-Pratt algorithm) bu kuralı @alg:str-prefix-function algoritmasıyla hesaplanan önek fonksiyonuyla birleştirir. $t_0, t_1, \dots$ harflerini sırayla okur. Sonraki harf eşleşirse $q$ 1 artar; eşleşmezse $q$ yerine $\pi(q)$ konur ve yeniden denenir. $q$, $m$'ye ulaşınca algoritma bir geçiş bildirir ve üst üste binen geçişler de bulunsun diye $\pi(m)$'den devam eder.

::: algorithm alg:str-kmp (Knuth-Morris-Pratt eşleme)
Girdi: $n$ uzunluğunda bir $t$ metni ve $m \ge 1$ uzunluğunda bir $p$ örüntüsü.

1. $\pi$'yi @alg:str-prefix-function algoritmasıyla hesaplayın ve $q = 0$ olsun
2. $i = 0, 1, \dots, n - 1$ için:
3. $\quad$ $q > 0$ ve $p_q \ne t_i$ olduğu sürece: $q = \pi(q)$ olsun
4. $\quad$ eğer $p_q = t_i$ ise: $q = q + 1$ olsun
5. $\quad$ eğer $q = m$ ise: $i - m + 1$ geçişini bildirin ve $q = \pi(m)$ olsun
:::

```go file=examples/D12/strings/kmp.go region=kmp
q := 0 // the number of letters of p matched so far
for i := 0; i < len(t); i++ {
    for {
        cmp++
        if p[q] == t[i] {
            q++
            break
        }
        if q == 0 {
            break
        }
        q = pi[q] // shift p by q - pi[q]
    }
    if q == m {
        occ = append(occ, i-m+1)
        q = pi[q]
    }
}
```

Go döngüsü bir örüntü harfinin bir metin harfiyle her karşılaştırmasını sayar ve test, sonraki teoremin sınırını rastgele metinlerde kontrol eder. Bu kısmın ve bir önceki kısmın iki algoritması aynı biçimdedir: @alg:str-prefix-function, eşleyicinin örüntü üzerinde, ikinci harften başlayarak örüntünün kendisine karşı çalıştırılmasıdır.

Bir $x$ kelimesi için $\sigma(x)$, $p$'nin $x$'in soneki olan ve $p$'den kısa olan en uzun önekinin uzunluğu olsun. Eşleyici $q = \sigma(t[0:i])$ değerini tutar.

::: theorem thm:str-kmp (Eşleyicinin doğruluğu ve maliyeti) {lean="none: this library has not stated the matcher of Knuth, Morris and Pratt as a program yet"}
@alg:str-kmp algoritmasındaki döngünün her $i$ turunun başında $q = \sigma(t[0:i])$ olur. Algoritma $p$'nin $t$ içindeki geçişlerini bildirir ve yalnızca onları bildirir; en çok $2n$ harf karşılaştırması yapar. Önek fonksiyonuyla birlikte $O(n + m)$ adımda çalışır.
:::

::: proof
$i = 0$ için okunan metin boştur ve $q = 0$'dır. $i$ turunun başında $q = \sigma(t[0:i])$ olduğunu varsayın ve $a = t_i$ olsun. $p$'nin $t[0:i+1]$'in soneki olan boş olmayan bir öneki $p[0:k+1]$ biçimindedir; burada $k < m$, $p[0:k]$ kelimesi $t[0:i]$'in bir sonekidir ve $p_k = a$ olur. $p$'nin $t[0:i]$'in soneki olan ve $p$'den kısa olan önekleri $p[0:q]$ ve onun kenarlıklarıdır. Gerçekten bunların hepsi $t[0:i]$'in sonekidir, ve daha kısa olan her biri $p[0:q]$'nun hem soneki hem öneki, yani bir kenarlığıdır. @prop:str-border-chain gereğince bunların uzunlukları $q$ ve $\pi^*(q)$ kümesinin elemanlarıdır.

3\. satır bu uzunlukları en uzundan başlayarak gezer ve $p_k = a$ olan ilk $k$'de ya da 0'da durur. Sonra 4. satır $q$'yu, $p$'nin $t[0:i+1]$'in soneki olan ve uzunluğu en çok $m$ olan en uzun önekinin uzunluğuna eşitler. Bu uzunluk ancak ve ancak $p$, $i$ konumunda bitiyorsa $m$ olur ve o zaman 5. satır bunu bildirir. Bu durumda sonek olan daha kısa öneklerin en uzunu, $p$'nin $\pi(m)$ uzunluğundaki en uzun kenarlığıdır. Her durumda 5. satırdan sonra $q = \sigma(t[0:i+1])$ olur.

Maliyet için karşılaştırmaları Go fonksiyonunun yaptığı gibi sayalım: 3. satırı bitiren test 4. satır için de kullanılır. Her turda bir karşılaştırma $t_i$ üzerindeki işi bitirir: bir eşleşme ya da $q = 0$ iken bir uyuşmazlık. Bu yüzden bunlardan $n$ tane vardır. Öbür her karşılaştırma $q > 0$ iken bir uyuşmazlıktır ve $q$'yu en az 1 azaltır. $q$ değeri 0'dan başlar, hiç negatif olmaz ve her $i$ için en çok 1 artar. Bu yüzden en çok $n$ kez azalır ve ikinci türden en çok $n$ karşılaştırma vardır. @prop:str-prefix-function-linear gereğince önek fonksiyonu $O(m)$ adım ekler.
:::

Bu sınır, @prop:str-prefix-function-linear önermesindeki potansiyel argümanının $q$ potansiyeliyle bir kez daha uygulanmasıdır. Metnin tek bir harfi yine de çok sayıda karşılaştırmaya mal olabilir. $p = a^{m-1}b$ ve $t = a^{m-1}c$ için c harfi $q = m - 1$'den 0'a iner ve $m$ karşılaştırmaya mal olur. Ondan önceki $m - 1$ tane a harfi $q$'yu yükseltmiş ve bu inişin bedelini ödemiştir.

## Otomat olarak eşleyici

$q$ değerleri, metni okuyan bir makinenin durumlarıdır. $q < m$ durumundan $p_q$ harfi $q + 1$ durumuna götürür. Başka her harf $q$'dan $\pi(q)$'ya giden bağı izler ve bir harf eşleşene ya da durum 0 olana kadar yeniden dener. @fig:str-automaton içindeki resim ababaca için durumları ve bağları çizer.

::: figure fig:str-automaton {fig=d12-str-automaton width=0.9}
$p = \text{ababaca}$ için eşleyicinin $0, \dots, 7$ durumları. $q$'dan $q + 1$'e giden düz ok $p_q$ harfini taşır. Kesikli bir yay $q$'dan geriye $\pi(q)$'ya gider; $\pi(1), \dots, \pi(7)$ değerleri $0, 0, 1, 2, 3, 0, 1$'dir. Vurgu renginde gösterilen 7 durumu, örüntünün tamamının eşleştiği anlamına gelir.
:::

Bağlar önceden izlenebilir. Her $q$ durumu ve her $a$ harfi için $\delta(q, a)$, $q$ durumunda $a$ okunduktan sonraki durum olsun. O zaman $\delta(q, p_q) = q + 1$, öbür harfler için $\delta(q, a) = \delta(\pi(q), a)$ ve $a \ne p_0$ için $\delta(0, a) = 0$ olur. Tablonun $(m + 1)\sigma$ elemanı vardır ve tabloyu doldurmak $O(m\sigma)$ adım sürer. Bundan sonra eşleyici metnin her harfi için tek bir adım atar. Bu, $p$ ile biten kelimeler için, kombinatorikte ve hesaplanabilirlikte incelenen türden bir deterministik sonlu otomattır. Önek fonksiyonu aynı makineyi, alfabenin büyüklüğü ne olursa olsun, $O(m)$ yerde saklar; bunun bedeli harf başına ortalama birkaç ek adımdır.

::: check chk:str-kmp
1. $p = \text{aba}$ için @alg:str-kmp algoritmasını $t = \text{ababa}$ üzerinde çalıştırın. Her harften sonraki $q$ değerini ve geçişleri yazın.
2. @fig:str-kmp-shift içindeki resimde eşleyici 0 ile 2 arasındaki hangi kaydırmaları atlar ve bunlar neden geçiş olamaz?
3. ababaca örüntüsü için $\delta(5, a)$, $\delta(5, b)$ ve $\delta(5, c)$ değerlerini bulun.
:::
