---
title: Parmak izleri
source: content/D12-algorithms/10-strings/02-str-rabin-karp.md
source_hash: "986592cb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Bir pencerenin değeri

Harfleri $\{0, \dots, \sigma - 1\}$ içindeki sayılar olarak okuyun ya da Go'daki gibi $\{0, \dots, 255\}$ içindeki baytlar olarak. O zaman $m$ uzunluğundaki bir $x$ kelimesi, $b > \sigma$ olan her $b$ tabanı için $b$ tabanında bir sayıdır: $\sum_j x_j b^{m-1-j}$. $m$ uzunluğundaki iki kelime ancak ve ancak bu sayılar eşitse eşittir. Bu sayılar $m$ basamaklı olduğu için tek adımda karşılaştırılamayacak kadar büyüktür. Bu yüzden onları bir asal modülünde indirgeriz.

::: definition def:str-fingerprint (Parmak izi)
$q$, her harften büyük bir asal sayı olsun ve $b \in \{0, \dots, q - 1\}$ olsun. Bir $x = x_0 \cdots x_{m-1}$ kelimesinin **parmak izi** (fingerprint) şudur:
$$ h_b(x) = \Bigl(\sum_{j=0}^{m-1} x_j \, b^{m-1-j}\Bigr) \bmod q . $$
:::

::: lean def:str-fingerprint
:::

Eşit kelimelerin parmak izleri eşittir. Farklı kelimeler aynı parmak izini paylaşabilir ve bu durumda yanlış eşleşmeden söz ederiz. Horner kuralı, $j = 0, \dots, m - 1$ için $h \leftarrow (hb + x_j) \bmod q$ işlemiyle $h_b(x)$ değerini $q$ modülünde $m$ çarpma ve toplamayla hesaplar. $q < 2^{31}$ olan kelime RAM'inde her adım $O(1)$'dir, çünkü iki kalanın çarpımı 64 bite sığar.

Metnin $t[s:s+m]$ pencereleri üst üste biner ve bir pencerenin parmak izi bir sonrakini hemen verir. $s$'den $s + 1$'e geçmek, ağırlığı $b^{m-1}$ olan $t_s$ harfini atar, geri kalanı bir basamak kaydırır ve $t_{s+m}$ harfini ekler:
$$ h_b(t[s+1:s+m+1]) = \bigl(b\,(h_b(t[s:s+m]) - t_s \, b^{m-1}) + t_{s+m}\bigr) \bmod q . $$
Buna yuvarlanma kuralı diyeceğiz. $b^{m-1} \bmod q$ bir kez hesaplanırsa her adım $O(1)$ maliyetlidir. @fig:str-rolling içindeki resim bu kuralı 10 tabanında, 11 modülünde gösterir.

::: figure fig:str-rolling {fig=d12-str-rolling width=0.9}
2718281828 basamaklarındaki 3 uzunluğundaki pencereler, 10 tabanında, 11 modülünde. Her pencerenin değeri bir öncekinden yuvarlanma kuralıyla bulunur, örneğin $718 = 10(271 - 2 \cdot 100) + 8$. 828 örüntüsünün parmak izi 3'tür. 3 ve 7 kaydırmalarındaki pencereler birer geçiştir, 1 kaydırmasındaki 718 penceresi ise yanlış bir eşleşmedir.
:::

## Rabin-Karp algoritması

**Rabin-Karp algoritması** (Rabin-Karp algorithm), $p$'nin parmak izini her pencerenin parmak iziyle karşılaştırır. Harfleri yalnızca parmak izleri eşit olduğunda karşılaştırır.

::: algorithm alg:str-rabin-karp (Rabin-Karp eşleme)
Girdi: $n$ uzunluğunda bir $t$ metni, $m \le n$ uzunluğunda bir $p$ örüntüsü, bir $q$ asalı ve bir $b$ tabanı.

1. $h_p = h_b(p)$, $h = h_b(t[0:m])$ ve $c = b^{m-1} \bmod q$ değerlerini hesaplayın
2. $s = 0, 1, \dots, n - m$ için:
3. $\quad$ eğer $h = h_p$ ise: $t[s:s+m]$ ile $p$'yi harf harf karşılaştırın ve eşitlerse $s$'yi bildirin
4. $\quad$ eğer $s < n - m$ ise: $h = (b(h - t_s c) + t_{s+m}) \bmod q$ olsun
:::

```go file=examples/D12/strings/rabinkarp.go region=rabin-karp
var hp, ht, top uint64 = 0, 0, 1 // top = b^(m-1) mod Mod
for j := 0; j < m; j++ {
    hp = (hp*b + uint64(p[j])) % Mod
    ht = (ht*b + uint64(t[j])) % Mod
    if j > 0 {
        top = top * b % Mod
    }
}
for s := 0; ; s++ {
    if ht == hp { // a candidate: check it
        if t[s:s+m] == p {
            occ = append(occ, s)
        } else {
            bad++
        }
    }
    if s+m == n {
        break
    }
    // roll the window: drop t[s], add t[s+m]
    ht = (ht + Mod - uint64(t[s])*top%Mod) % Mod
    ht = (ht*b + uint64(t[s+m])) % Mod
}
```

Go fonksiyonu çıkarmadan önce `Mod` ekler, böylece kalan işaretsiz aralıkta kalır. Her aday kontrol edildiği için çıktısı her zaman doğrudur. Yalnızca süre tabana bağlıdır. Kötü durum, birçok pencerenin parmak izinin $p$'ninkiyle aynı olduğu bir tabandır. Örneğin $b = 1$ için parmak izi harflerin toplamıdır ve $p$'nin bir permütasyonu olan her pencere yanlış bir eşleşmedir. Go paketinin testi bu tabanı dener ve çıktı yine doğrudur.

## Rastgele bir taban

$b$'yi $\{0, \dots, q - 1\}$ kümesinden düzgün rastgele seçin. Sonraki teorem, iki farklı kelimenin aynı parmak izini paylaşma olasılığını sınırlar. İspat, bir cisim üzerinde $d$ dereceli sıfırdan farklı bir polinomun en çok $d$ kökü olmasına dayanır. Bir $q$ asalı modülünde tam sayılar bir cisim oluşturur, çünkü sıfırdan farklı her kalanın bir tersi vardır (@prop:inverse-mod-n).

::: theorem thm:str-rabin-karp (Yanlış eşleşmeler nadirdir)
$q$, her harften büyük bir asal sayı olsun ve $b$, $\{0, \dots, q - 1\}$ üzerinde düzgün dağılımlı olsun.

1. $m$ uzunluğunda iki farklı $x$ ve $y$ kelimesi için $h_b(x) = h_b(y)$ olma olasılığı en çok $(m - 1)/q$ olur.
2. @alg:str-rabin-karp algoritmasının yanlış eşleşmelerinin beklenen sayısı en çok $(n - m + 1)(m - 1)/q$ olur ve beklenen karşılaştırma sayısı en çok $m \cdot k + (n - m + 1)(m - 1)m/q$ olur; burada $k$ geçişlerin sayısıdır.
:::

::: proof
Madde 1. $D(z) = \sum_{j=0}^{m-1} (x_j - y_j) z^{m-1-j}$ olsun. Bu, katsayıları $q$ modülünde olan bir polinomdur. O zaman $h_b(x) - h_b(y) \equiv D(b) \pmod q$ olur. Kelimeler bir $j$ için farklıdır ve harfler $q$'dan küçük olduğu için $0 < |x_j - y_j| < q$ olur. Bu yüzden $D$, $q$ modülünde sıfır polinomu değildir ve derecesi en çok $m - 1$'dir. $q$ modülündeki kalanlar cismi üzerinde, $d$ dereceli sıfırdan farklı bir polinomun en çok $d$ kökü vardır: her $r$ kökü bir $z - r$ çarpanı ayırır ve derece bir azalır. Yani $q$ tabandan en çok $m - 1$ tanesi $h_b(x) = h_b(y)$ verir.

Madde 2. $t[s:s+m] \ne p$ olan her $s$ kaydırması için, parmak izleri uyuşuyorsa $X_s = 1$, aksi hâlde $X_s = 0$ olsun. 1. madde gereğince $E[X_s] \le (m - 1)/q$ olur. Yanlış eşleşmelerin sayısı $\sum_s X_s$'dir ve beklenen değerin doğrusallığı (@thm:linearity-expectation) ilk sınırı verir. Her geçiş ve her yanlış eşleşme en çok $m$ karşılaştırmaya mal olur, öbür kaydırmalar hiç karşılaştırma yapmaz.
:::

::: lean thm:str-rabin-karp
:::

Go'daki gibi bir asal olan $q = 2^{31} - 1$ sayısını alın. $10^6$ harflik bir metin ve 100 harflik bir örüntü için yanlış eşleşmelerin beklenen sayısı $10^6 \cdot 100 / 2^{31} < 0.05$ değerinin altındadır. Böylece beklenen süre $O(n + m)$ artı her geçiş için $m$ olur. En kötü durum hâlâ $O(nm)$'dir. Bir yanlış eşleşme $m$ karşılaştırmaya mal olur ve sınır, her sabit metin ve örüntü için yalnızca taban üzerinden ortalamada geçerlidir.

Algoritmanın iki biçimi vardır. Yukarıdaki biçim her adayı kontrol eder ve her zaman doğrudur; yalnızca süresi rastgeledir. Daha hızlı bir biçim her adayı kontrol etmeden bildirir. Süresi her durumda $O(n + m)$'dir ama teoremdeki küçük olasılıkla yanlış bir eşleşme bildirebilir. İlk tür rastgele algoritmaya Las Vegas algoritması, ikincisine Monte Carlo algoritması denir.

Parmak izi, @sec:dst-chaining içindeki gibi kelimeler üzerinde bir özet fonksiyonudur ve ek olarak yuvarlanabilir. Bu, onu diğer eşleyicilerin elverişsiz kaldığı yerlerde yararlı kılar. Aynı uzunlukta birçok örüntü aramak için parmak izlerini bir özet tablosuna koyun ve her pencerenin parmak izini tabloda arayın. İki boyutlu bir örüntünün satırlarının parmak izleri de aynı biçimde yuvarlanır.

::: check chk:str-rabin-karp
1. $h_{10}(\text{3141})$ değerini 7 modülünde Horner kuralıyla hesaplayın.
2. 10 tabanında, 11 modülünde 182 penceresinin parmak izi 6'dır. @fig:str-rolling içindeki bir sonraki 828 penceresinin parmak izini yuvarlanma kuralıyla hesaplayın.
3. Bir rakibin bildiği sabit bir $b$ tabanı için @thm:str-rabin-karp sınırı neden işe yaramaz?
:::
