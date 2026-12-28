---
title: Eşleşmelerden kısa imzalar
source: content/C9-cryptography/08-digital-signatures/07-dsig-bls.md
source_hash: "78f3ae34"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Schnorr imzası bir $(R, s)$ ikilisidir, bir RSA imzası ise $N$ kadar uzun bir sayıdır. Boneh, Lynn ve Shacham, bir grubun tek bir elemanından oluşan bir imza buldular [@bls2004]. Doğrulaması bir eşleşme gerektirir; bu, Kısım 7.6'nın aracıdır. Aynı doğrulama, birçok imza tek bir imzada toplandıktan sonra hepsini bir kerede de test eder.

## Eşleşmeler ve şema

Grupları, Bölüm 6'daki gibi, çarpımsal yazarız. $\mathbb{G}$, $g$ üreteçli ve mertebesi bir $q$ asalı olan bir grup olsun. $\mathbb{G}$ üzerinde bir simetrik eşleşme, mertebesi $q$ olan bir $\mathbb{G}_T$ grubuna giden, iki özelliği olan verimli bir $\hat e \colon \mathbb{G} \times \mathbb{G} \to \mathbb{G}_T$ dönüşümüdür.

1. Çift doğrusaldır: bütün $u, v \in \mathbb{G}$ ve bütün $a, b$ tam sayıları için $\hat e(u^a, v^b) = \hat e(u, v)^{ab}$ olur.
2. Dejenere değildir: $\hat e(g, g) \ne 1$.

Kısım 7.6 böyle bir eşleşmeyi, süpertekil bir eğri üzerinde Weil eşleşmesinden ve bir bozma dönüşümünden kurar (@prop:eccp-modified-pairing). Özelliklerden iki olgu çıkar. Birincisi, $q$ asal olduğundan $\hat e(g, g)$'nin mertebesi $q$'dur. Bu yüzden $v = g^b \ne 1$ için $u \mapsto \hat e(u, v)$ dönüşümü birebirdir: $u = g^a$ ve $\hat e(u, v) = \hat e(g, g)^{ab} = 1$ ise $q$, $ab$'yi, dolayısıyla $a$'yı böler ve $u = 1$ olur. İkincisi, @def:dlgc-ddh içindeki karar problemi $\mathbb{G}$'de kolaydır: $(g^a, g^b, g^c)$ üçlüsü, ancak ve ancak $\hat e(g^a, g^b) = \hat e(g^c, g)$ ise $c \equiv ab$ koşulunu sağlar. @def:dlgc-cdh içindeki hesaplamalı problem yine de zor olabilir ve şema ona dayanır.

::: definition def:dsig-bls (BLS imzası)
$\mathrm{Gen}_{\hat e}$, simetrik bir eşleşmeyle birlikte $(\mathbb{G}, q, g, \hat e)$ döndürsün ve $H$, $\{0,1\}^*$ kümesini $\mathbb{G}$'ye göndersin. **BLS imzası** (BLS signature) şemasının algoritmaları şunlardır.

1. $\mathrm{Gen}$, düzgün dağılımlı bir $x \in \mathbb{Z}/q\mathbb{Z}$ çeker ve $pk = g^x$ ile $sk = x$ döndürür.
2. $\mathrm{Sign}_{sk}(m) = H(m)^x$.
3. Ancak ve ancak $\hat e(\sigma, g) = \hat e(H(m), pk)$ ise $\mathrm{Vrfy}_{pk}(m, \sigma) = 1$ olur.
:::

Şema çift doğrusallık gereğince doğrudur: $\hat e(H(m)^x, g) = \hat e(H(m), g)^x = \hat e(H(m), g^x)$. Birinci olgu gereğince $u \mapsto \hat e(u, g)$ birebirdir, bu yüzden $H(m)^x$, $m$ için yegâne geçerli imzadır. İmzaları tek olan ve taklit edilemez olan bir şema, @def:dsig-unforgeable içindeki güçlü biçimde de taklit edilemezdir, çünkü eski bir mesaj için yeni bir geçerli imza yoktur.

::: theorem thm:dsig-bls (BLS imzaları taklit edilemezdir)
$H$, değerleri $\mathbb{G}$ içinde düzgün dağılan bir rastgele kâhin olsun. $\mathcal{A}$, @def:dsig-bls içindeki şemaya karşı en çok $q_H$ özet sorgusu ve $q_S$ imzalama sorgusu yapan bir saldırgan olsun ve $Q = q_H + q_S + 1$ alın. O zaman $\mathbb{G}$'deki hesaplamalı Diffie-Hellman problemi için, $\mathcal{A}$'yı bir kez çalıştıran ve $\mathbb{G}$'de en çok $2Q$ kuvvet hesaplayan öyle bir $\mathcal{B}$ algoritması vardır ki şu sağlanır:
$$ \mathrm{Adv}_{\mathrm{BLS}}(\mathcal{A}) \le Q \cdot \mathrm{Adv}_{\mathrm{CDH}}(\mathcal{B}) . $$ {#eq:dsig-bls}
:::

::: proof
İspatın planı @thm:dsig-fdh ispatının planıdır. $\mathcal{A}$'yı o ispattaki $\mathcal{A}'$ normal biçimine getirin: en çok $Q$ farklı $m_1, m_2, \ldots$ özet sorgusu yapar ve $H(m)$'yi, $m$ için bir imzalama sorgusundan ve çıktısından önce sorar. $\mathcal{B}$, $(g, g^a, g^b)$ alır. $\{1, \ldots, Q\}$ kümesinden düzgün dağılımla bir $j$ çeker ve $\mathcal{A}'$'nü $pk = g^a$ üzerinde çalıştırır.

1. $i \ne j$ olan $m_i$ özet sorgusu için düzgün dağılımlı bir $r_i \in \mathbb{Z}/q\mathbb{Z}$ çeker ve $g^{r_i}$ cevabını verir. $m_j$ için $g^b$ cevabını verir.
2. $i \ne j$ olan $m_i$ için bir imzalama sorgusuna $(g^a)^{r_i}$ cevabını verir. $m_j$ için bir imzalama sorgusunda durur ve başarısız olur.
3. $\mathcal{A}'$, $(m_j, \sigma^*)$ döndürürse $\mathcal{B}$, $\sigma^*$ döndürür.

$g^a$ anahtarının dağılımı gerçek bir anahtarın dağılımıdır. $g^{r_i}$ ve $g^b$ özet değerleri bağımsızdır ve $\mathbb{G}$ içinde düzgün dağılır, çünkü $g$, $\mathbb{G}$'yi üretir. İmzalama cevapları doğrudur: $(g^a)^{r_i} = (g^{r_i})^a = H(m_i)^a$. Demek ki $\mathcal{B}$ durana kadar $\mathcal{A}'$ gerçek oyunu görür ve gördüğü hiçbir şey $j$'ye bağlı değildir. @thm:dsig-fdh ispatındaki gibi, $\mathcal{A}'$, $\mathrm{Adv}_{\mathrm{BLS}}(\mathcal{A})/Q$ olasılıkla $m^* = m_j$ ile kazanır ve o zaman $\mathcal{B}$ durmamıştır. Bu durumda $\hat e(\sigma^*, g) = \hat e(g^b, g^a) = \hat e(g^{ab}, g)$ olur ve $u \mapsto \hat e(u, g)$ birebir olduğundan $\sigma^* = g^{ab}$'dir. Her özet sorgusu ve her imzalama sorgusu $\mathcal{B}$ için en çok bir kuvvet gerektirir.
:::

Burada, @eq:dsig-fdh eşitsizliğindekinden farklı olarak, hiçbir hata terimi yoktur, çünkü $\mathbb{G}$'nin her elemanı $g$'nin bir kuvvetidir. $Q$ kaybı, tam tanım kümeli özette olduğu gibi, Coron'un yöntemiyle yaklaşık $q_S$'ye indirilebilir [@bonehshoup2023, Kısım 15.5.1].

Teorem, $\mathbb{G}$'ye giden ve değerlerinin logaritmaları bilinmeyen bir özet fonksiyonu gerektirir. Herkesin hesaplayabildiği bir $h$ fonksiyonu için $H(m) = g^{h(m)}$ ise, herkes $m$'nin imzası olan $pk^{h(m)} = (g^{h(m)})^x = H(m)^x$ değerini hesaplar. Gerçek şemalar bir özet değerini eğrinin bir noktasına, hiçbir logaritma vermeyen bir yöntemle gönderir. Aşağıdaki oyuncak örnek yalnızca sayıları küçük tutmak için $H(m) = h(m) P_0$ kullanır ve imzaları bu yolla taklit edilebilir.

## Birçok imza, tek bir doğrulama

$n$ imzalayanın anahtarları $pk_i = g^{x_i}$ olsun ve $\sigma_i$, $i$ numaralı imzalayanın $m_i$ mesajı için bir imzası olsun. İmzaları tek bir $\sigma = \sigma_1 \cdots \sigma_n$ elemanı olarak, gizli bir anahtar olmadan ve imzalamadan çok sonra, herkes çarpabilir. Bu çarpıma **birleştirilmiş imza** (aggregate signature) denir. Bu, imzaları bire inen bir sertifika zinciri için yararlıdır [@bonehshoup2023, Kısım 15.5.2].

::: proposition prop:dsig-aggregate (Birleştirilmiş imzalar)
$\sigma_1, \ldots, \sigma_n$, $m_1, \ldots, m_n$ için $pk_1, \ldots, pk_n$ altında geçerli BLS imzaları olsun ve $\sigma = \sigma_1 \cdots \sigma_n$ olsun. O zaman şu sağlanır:
$$ \hat e(\sigma, g) = \prod_{i=1}^n \hat e(H(m_i), pk_i) , $$ {#eq:dsig-aggregate}
ve $\sigma$, $\mathbb{G}$'nin @eq:dsig-aggregate eşitliğini sağlayan yegâne elemanıdır.
:::

İspat @exr:dsig-aggregate alıştırmasıdır. @eq:dsig-aggregate doğrulaması $2n$ yerine $n + 1$ eşleşmeye mal olur ve birleştirilmiş $\sigma$ imzası tek bir imza kadar kısadır. @alg:dsig-bls algoritmaları bir araya getirir.

::: algorithm alg:dsig-bls (BLS imzaları ve birleştirilmeleri)
Girdi: $(\mathbb{G}, q, g, \hat e)$ ve $\mathbb{G}$'ye giden bir $H$ özet fonksiyonu.
1. $\mathrm{Gen}$: $x \leftarrow \mathbb{Z}/q\mathbb{Z}$ çekin; $pk = g^x$, $sk = x$ döndürün
2. $\mathrm{Sign}(x, m)$: $\sigma = H(m)^x$ döndürün
3. $\mathrm{Vrfy}(pk, m, \sigma)$: $\hat e(\sigma, g) = \hat e(H(m), pk)$ ise 1, değilse 0 döndürün
4. $\mathrm{Agg}(\sigma_1, \ldots, \sigma_n)$: $\sigma = \sigma_1 \cdots \sigma_n$ döndürün
5. $\mathrm{AggVrfy}((pk_i, m_i)_{i \le n}, \sigma)$:
6. $\quad$ $\hat e(\sigma, g) = \prod_{i} \hat e(H(m_i), pk_i)$ ise 1, değilse 0 döndürün
:::

::: example ex:dsig-bls-toy (17 mertebeli grupta iki imza)
Bir eğri üzerinde grup işlemini toplama olarak yazarız, böylece $g^x$, $x P_0$ olur ve imzaların çarpımı bir toplam olur. $\mathbb{F}_{1019}$ üzerinde, 1020 noktası olan $y^2 = x^3 + x$ eğrisini ve mertebesi $17$ olan $P_0 = (568, 136)$ noktasını alın. Eşleşme $\hat e(P, Q) = e_{17}(P, \phi(Q))$'dur; burada $e_{17}$ Weil eşleşmesidir (@def:isog-weil-pairing) ve $\phi(x, y) = (-x, iy)$'dir; değerler $\mathbb{F}_{1019^2} = \mathbb{F}_{1019}(i)$ içindedir ve $i^2 = -1$'dir. Bir programın hesabına göre $z = \hat e(P_0, P_0) = 498 + 885i$ ve $z^{17} = 1$ olur.

İmzalayan 1 için $x_1 = 3$ ve $pk_1 = 3P_0 = (672, 683)$'tür. İmzalayan 2 için $x_2 = 10$ ve $pk_2 = 10P_0 = (115, 547)$'dir. Oyuncak özet, $h(m) = \mathrm{SHA256}(m) \bmod 17$ olmak üzere $H(m) = h(m) P_0$'dır. O zaman $h(\texttt{buy}) = 7$ ve $h(\texttt{sell}) = 11$ olur, bu yüzden şunlar elde edilir:
$$ \sigma_1 = 3 \cdot 7 P_0 = 4P_0 = (493, 621), \qquad \sigma_2 = 10 \cdot 11 P_0 = 8P_0 = (406, 115) . $$
Birleştirilmiş imza $\sigma = \sigma_1 + \sigma_2 = 12P_0 = (969, 464)$'tür. @eq:dsig-aggregate doğrulaması şöyle okunur:
$$ \hat e(\sigma, P_0) = 130 + 960i = (789 + 947i)(842 + 512i) = \hat e(H(\texttt{buy}), pk_1) \, \hat e(H(\texttt{sell}), pk_2) . $$
$z$ cinsinden iki taraf da $z^{12}$'dir, çünkü $21 + 110 = 131 \equiv 12 \pmod{17}$ olur. @fig:dsig-aggregate iki imzayı ve tek doğrulamayı gösterir.
:::

::: figure fig:dsig-aggregate {fig=c9-dsig-aggregate width=0.86}
17 mertebeli gruptaki iki BLS imzası tek bir nokta olur ve üç eşleşmeli tek bir doğrulama ikisini de test eder. Sayılar @ex:dsig-bls-toy içindekilerdir.
:::

## Hileli bir anahtar

$n$ imzalayanın hepsinin aynı $m$ mesajını imzaladığını varsayalım. O zaman @eq:dsig-aggregate, her $n$ için iki eşleşmeyle, $\hat e(\sigma, g) = \hat e(H(m), pk_1 \cdots pk_n)$ olur. Burada, anahtarını $A$ imzalayanının $pk_A$ anahtarını gördükten sonra seçen bir $E$ saldırganı hile yapabilir. $t$ çeker ve $pk_E = g^t \, pk_A^{-1}$ hileli anahtarını yayımlar. $pk_E$'nin gizli anahtarını bilmez. Ama her $m$ mesajı için $\sigma = H(m)^t$ elemanı şunu sağlar:
$$ \hat e(H(m)^t, g) = \hat e(H(m), g^t) = \hat e(H(m), pk_A \, pk_E) . $$
Demek ki $\sigma$, $A$ ile $E$'nin $m$ için imzalarının birleştirilmişi olarak doğrulamadan geçer, oysa $A$ hiçbir şey imzalamamıştır [@bonehshoup2023, Kısım 15.5.2.1].

İki yaygın onarım vardır [@bonehshoup2023, Kısım 15.5.3]. Birincisinde her imzalayan $m$ yerine $(pk, m)$ ikilisini imzalar. O zaman imzalayanlar farklı girdilerin özetini alır ve anahtarların çarpımı artık doğrulamada görünmez. İkincisinde her açık anahtar bir sahiplik ispatıyla gelir: anahtarın kendisi için, @pit:hmsg-domains içindeki gibi $H$'den ayrılmış ikinci bir $H'$ özet fonksiyonuyla atılan $H'(pk)^x$ imzası. Saldırgan $pk_E$ için bu ispatı üretemez, çünkü gizli anahtarı bilmez. @exr:dsig-rogue-key ayrıntıları ister. Aşağıdaki Go kodu oyuncak grupta çalışır ve testleri örneği, sekiz imzanın toplamını ve hileli anahtarı kontrol eder.

Eşleşme ve şema aşağıdaki gibidir; $\mathbb{F}_{1019^2}$ içindeki aritmetik, noktalar ve Miller fonksiyonları aynı dosyadadır.

```go file=examples/C9/signatures/bls.go region=bls
// Pair returns e(P, Q) = e_17(P, distort(Q)) = -f_{17,P}(Q')/f_{17,Q'}(P),
// with Q' = distort(Q), for P and Q in the group generated by P0.
func Pair(P, Q BPoint) Fp2 {
    if P.Inf || Q.Inf {
        return Fp2{1, 0}
    }
    Qd := distort(Q)
    e := millerF(blsN, P, Qd).mul(millerF(blsN, Qd, P).inv())
    return f2(0, 0).sub(e) // the sign (-1)^n with n = 17
}

// BlsHash is a toy hash to the group: (SHA-256(m) mod 17) P0. Its values
// have known logarithms, so it is not a random oracle into the group.
func BlsHash(m []byte) BPoint {
    h := sha256.Sum256(m)
    r := 0
    for _, b := range h {
        r = (r*256 + int(b)) % blsN
    }
    return BMul(r, P0)
}

// BlsPublic returns the public key x P0 of the secret key x.
func BlsPublic(x int) BPoint { return BMul(x, P0) }

// BlsSign returns the signature x H(m).
func BlsSign(x int, m []byte) BPoint { return BMul(x, BlsHash(m)) }

// BlsVerify checks e(sigma, P0) = e(H(m), pk).
func BlsVerify(pk BPoint, m []byte, sigma BPoint) bool {
    return Pair(sigma, P0).equal(Pair(BlsHash(m), pk))
}

// BlsAggregate adds the signatures.
func BlsAggregate(sigs []BPoint) BPoint {
    s := BPoint{Inf: true}
    for _, x := range sigs {
        s = BAdd(s, x)
    }
    return s
}

// BlsAggregateVerify checks e(sigma, P0) = prod_i e(H(m_i), pk_i).
func BlsAggregateVerify(pks []BPoint, msgs [][]byte, sigma BPoint) bool {
    rhs := Fp2{1, 0}
    for i := range pks {
        rhs = rhs.mul(Pair(BlsHash(msgs[i]), pks[i]))
    }
    return Pair(sigma, P0).equal(rhs)
}
```

::: check chk:dsig-bls
1. @ex:dsig-bls-toy içinde $\hat e(\sigma_1, P_0)$ ve $\hat e(H(\texttt{buy}), pk_1)$ değerlerini $z$'nin kuvvetleri olarak yazın ve eşit olduklarını kontrol edin.
2. BLS imzalarının taklit edilemezliği neden güçlü biçimdeki taklit edilemezliği de kendiliğinden verir?
3. @ex:dsig-bls-toy içindeki oyuncak özetle, herhangi biri yeni bir $m$ mesajı için imzalayan 1'in imzasını nasıl hesaplar?
:::
