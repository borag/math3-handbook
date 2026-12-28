---
title: Değişim ve ortadaki adam
source: content/C9-cryptography/06-discrete-logarithms/01-dlgc-opening.md
source_hash: "567e8f24"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Diffie ve Hellman 1976'da, hiçbir sır paylaşmayan iki tarafın açık bir hat üzerinden bir sır üzerinde nasıl anlaşabileceğini gösterdi [@diffie1976]. T1 bu değişimi bir asal modülündeki indeksler hakkında bir olgu olarak ele alır. Bu kısım onu bir grup için ifade eder, dinleyen birinin ondan ne öğrendiğini söyler ve mesajları değiştirebilen bir saldırganın onunla ne yaptığını gösterir. Birinci sorunun cevabı sonraki kısmın konusudur. İkinci sorunun cevabı ise yalın değişimin böyle bir saldırgana karşı hiçbir koruma sağlamadığıdır.

## Değişim

$\mathbb{G}$, üreteci $g$ olan, asal $q$ mertebeli devirli bir grup olsun. $(\mathbb{G}, q, g)$ betimlemesi açıktır ve iki taraf da onu bilir.

1. Alice $a \leftarrow \mathbb{Z}/q\mathbb{Z}$ çeker ve $A = g^a$ gönderir.
2. Bob $b \leftarrow \mathbb{Z}/q\mathbb{Z}$ çeker ve $B = g^b$ gönderir.
3. Alice $K = B^a$ değerini, Bob $K = A^b$ değerini hesaplar.

İki değer aynıdır, çünkü $B^a = g^{ba} = g^{ab} = A^b$. Her taraf bir kendi kuvvetini, bir de aldığı değerin bir kuvvetini hesaplar; bu yüzden maliyet iki kuvvettir ve ardışık kare almayla her biri yaklaşık $2 \log_2 q$ çarpma gerektirir. Taraflar $a$ ve $b$ sayılarını gizli tutar ve her değişim için yeni üsler çeker.

::: example ex:dlgc-exchange (Örnek grupta değişim)
Örnek grupta, yani $2039$ modülündeki karelerde, mertebesi $q = 1019$ olan $g = 4$ ile $a = 123$ ve $b = 456$ olsun. O zaman
$$ A = 4^{123} \bmod 2039 = 572, \qquad B = 4^{456} \bmod 2039 = 1777 , $$
ve
$$ K = 1777^{123} \bmod 2039 = 572^{456} \bmod 2039 = 348 . $$
Dinleyen kişi $572$ ve $1777$ sayılarını görür. $348$ sayısını apaçık yoldan bulmak için $572$'den $123$'ü ya da $1777$'den $456$'yı bulması gerekir: bu, mertebesi $1019$ olan bir grupta bir ayrık logaritmadır.
:::

Program değişimi aynı yolla hesaplar. `Middle` fonksiyonu aşağıdaki saldırıya aittir.

```go file=examples/C9/dlog/dlog.go region=exchange
// Exchange returns the public values A = g^a and B = g^b and the shared
// value g^(ab), computed by Alice as B^a.
func Exchange(gr Group, a, b *big.Int) (A, B, K *big.Int) {
    A = gr.Exp(gr.G, a)
    B = gr.Exp(gr.G, b)
    K = gr.Exp(B, a)
    return A, B, K
}

// Middle returns the keys of an adversary with exponent e who replaces A and
// B by E = g^e: the key E^a that Alice shares with it, and the key E^b that
// Bob shares with it.
func Middle(gr Group, a, b, e *big.Int) (E, KA, KB *big.Int) {
    E = gr.Exp(gr.G, e)
    return E, gr.Exp(E, a), gr.Exp(E, b)
}
```

## Dinleyen ne öğrenir

Dinleyen kişi $(g^a, g^b)$ konuşma kaydını görür. Neyi yapamaması gerekir? En zayıf istek, $g^{ab}$ değerini hesaplayamamasıdır. Bu, @def:dlgc-cdh ile verilen hesaplamalı Diffie-Hellman problemidir ve en çok $a$'yı bulma problemi kadar zordur: $a$ elindeyse $(g^b)^a = g^{ab}$ değerini hesaplar. Ama taraflar $K$'yi anahtar olarak kullanmak ister ve yalnızca hesaplanması zor olan bir anahtar yine de bazı bitleri sızdırabilir. Güçlü istek, $K$'nin dinleyene düzgün dağılımlı bir eleman gibi görünmesidir. Bu, @def:dlgc-ddh ile verilen karar problemidir. Yalnızca hesaplamalı varsayım altında, @prop:dlgc-hashed-elgamal önermesinin şifreleme için yaptığı gibi, rastgele kâhin modelinde bir özet fonksiyonuyla $K$'den yine de bir anahtar üretilebilir.

Her iki istek de yalnızca okuyan bir dinleyiciyle ilgilidir. Aynı zamanda yazan bir saldırgan hakkında hiçbir şey söylemezler.

## Ortadaki adam

Saldırganın hattı denetlediğini varsayalım: bir mesajı durdurabilir ve iki taraftan herhangi birinin adına kendi mesajını gönderebilir. Alice ve Bob'un bir grup elemanının nereden geldiğini anlamasının hiçbir yolu yoktur, çünkü bütün elemanlar birbirine benzer.

::: proposition prop:dlgc-man-in-the-middle (Ortadaki adam)
Yukarıdaki değişimde bir saldırgan $e \leftarrow \mathbb{Z}/q\mathbb{Z}$ çeksin, $A$ ve $B$ mesajlarını durdursun ve iki tarafa da $E = g^e$ göndersin. O zaman:

1. Alice'in elinde $K_A = g^{ae}$ anahtarı, Bob'un elinde $K_B = g^{be}$ anahtarı bulunur ve saldırgan ikisini de $A^e$ ve $B^e$ olarak hesaplar.
2. Alice'in görünümünün, yani $a$ ile aldığı elemanın dağılımı, saldırganın bulunmadığı bir değişimdeki dağılımla aynıdır; aynısı Bob için de geçerlidir.
:::

::: proof
1. Alice $E^a = g^{ea}$ değerini, saldırgan $A^e = g^{ae}$ değerini hesaplar; bunlar aynı elemandır. Aynı şekilde Bob $E^b = g^{eb} = B^e$ değerini hesaplar.

2. Saldırgan yokken Alice $a$ ve $B = g^b$ değerlerini görür; burada $a$ ve $b$ bağımsızdır ve $\mathbb{Z}/q\mathbb{Z}$ üzerinde düzgün dağılır. Saldırgan varken $a$ ve $E = g^e$ değerlerini görür; burada $e$ düzgün dağılır ve $a$'dan bağımsızdır. Bu iki ikilinin dağılımı aynıdır. Bob'un durumu, $a$ yerine $b$ konarak aynıdır.
:::

Bu saldırıya **ortadaki adam saldırısı** (man-in-the-middle attack) denir. Değişimden sonra saldırgan, sonraki bütün trafiği okuyabilir ve değiştirebilir. Alice $K_A$ altında şifrelenmiş bir mesaj gönderdiğinde saldırgan onun şifresini çözer, mesajı okur ya da değiştirir, $K_B$ altında şifreler ve Bob'a iletir. Önermenin 2. maddesi, alınan elemanın hiçbir testinin saldırıyı ortaya çıkaramayacağını söyler, çünkü alınan elemanın dağılımı dürüst bir elemanınkiyle aynıdır.

::: example ex:dlgc-middle (Örnek grupta ortadaki adam)
Önceki gibi $a = 123$ ve $b = 456$ alın ve saldırgan $e = 789$ seçsin, yani $E = 4^{789} \bmod 2039 = 1332$ olsun. Alice $1332^{123} \bmod 2039 = 386$, Bob $1332^{456} \bmod 2039 = 360$ hesaplar. Saldırgan $572^{789} \bmod 2039 = 386$ ve $1777^{789} \bmod 2039 = 360$ hesaplar. Alice ve Bob bir anahtarı paylaştıklarına inanır, ama ellerinde iki farklı anahtar vardır ve saldırgan ikisine de sahiptir. @fig:dlgc-middle bu çalıştırmayı gösterir, programın testi de sayıları kontrol eder.
:::

Önerme, sonraki kısmın problemlerinden hiçbirini kırmaz. Saldırgan hiçbir logaritma hesaplamaz. Değişimin, her elemanı kimin gönderdiğini söylememesinden yararlanır. Bu yüzden çare daha büyük bir grup değil, kimlik doğrulamadır: her taraf, aldığı elemanın öteki taraftan geldiğini kontrol edebilmelidir. Bölüm 8 bunun aracını, dijital imzaları verir ve onlarla değişimde kimlik doğrulaması yapılabilir. O zamana kadar bu bölümün değişim hakkındaki her ifadesi, yalnızca okuyan bir dinleyiciyle ilgilidir.

::: check chk:dlgc-opening
Örnek grupta $a = 5$ ve $b = 7$ için açık değerleri ve ortak anahtarı bulun. Saldırganın yalnızca Alice'in aldığı elemanı $E = g^e$ ile değiştirdiğini ve $A$'yı değiştirmeden Bob'a ilettiğini varsayın. Her tarafın elinde hangi anahtar vardır ve saldırgan bunlardan hangisini bilir?
:::
