---
title: Asallık ispatları
source: content/T1-elementary-number-theory/11-primality-factoring/05-prt-proofs.md
source_hash: "41adc8c9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadarki testler bir sayının bileşik olduğunu ispatlar. $n$ sayısının asal olduğunu ispatlamak için mertebesi $n - 1$ olan bir tersinir eleman bulmak yeter, çünkü o zaman $1, \dots, n - 1$ sayılarının hepsi tersinir elemandır. Bölüm 2'deki mertebeler, $n - 1$ sayısının çarpanları bilindiğinde bunu kontrol eder.

## Lucas ve Pocklington

::: theorem thm:prt-lucas (Lucas testi)
$n \geq 2$ olsun ve $a$, $a^{n-1} \equiv 1 \pmod n$ koşulunu ve $n - 1$ sayısını bölen her $q$ asalı için $a^{(n-1)/q} \not\equiv 1 \pmod n$ koşulunu sağlayan bir tam sayı olsun. O zaman $n$ asaldır.
:::

::: proof
İlk denklik $a$ sayısını bir tersinir eleman yapar. @prop:ord-divides gereğince mertebesi $n - 1$ sayısını böler ama $(n - 1)/q$ sayılarının hiçbirini bölmez, dolayısıyla @prop:ord-test önermesindeki gibi mertebe $n - 1$'dir. Mertebe, @prop:euler-theorem gereğince $\varphi(n)$ sayısını da böler, bu yüzden $n - 1 \leq \varphi(n)$ olur. O zaman $1 \leq k \leq n - 1$ olan her $k$ sayısı $n$ ile aralarında asaldır ve $n$ asaldır.
:::

::: lean thm:prt-lucas
:::

Bu, Lucas'ın 1876'da verdiği **Lucas testi**dir (Lucas's test) [@lucas1878]. Testte $n - 1$ sayısının asal çarpanları gerekir. Bu çarpanlar, $k \cdot 2^m + 1$ gibi onlara sahip olacak biçimde kurulmuş sayılar için bilinir. Kısmi bir çarpanlara ayırma yeterlidir.

::: theorem thm:prt-pocklington (Pocklington testi)
$n - 1 = FR$ olsun, burada $F \geq \sqrt n$ ve $F$ sayısının asal çarpanları bilinmektedir. $F$ sayısını bölen her $q$ asalı için $a_q^{n-1} \equiv 1 \pmod n$ ve $\gcd(a_q^{(n-1)/q} - 1, n) = 1$ koşullarını sağlayan bir $a_q$ olsun. O zaman $n$ asaldır.
:::

::: proof
$p$, $n$ sayısının bir asal çarpanı olsun ve $q^e$, $F$ sayısını bölen en büyük $q$ kuvveti olsun. $a_q$ sayısının $p$ modülündeki mertebesi $n - 1$ sayısını böler ama $(n - 1)/q$ sayısını bölmez, çünkü $p \nmid a_q^{(n-1)/q} - 1$. Dolayısıyla $q^e$ bu mertebeyi böler, mertebe de $p - 1$ sayısını böler. Buradan $F \mid p - 1$ ve $p > F \geq \sqrt n$ bulunur. Bileşik bir $n$ sayısının @prop:pc-trial-division gereğince $p \leq \sqrt n$ olan bir asal çarpanı vardır, dolayısıyla $n$ asaldır.
:::

Pocklington bu testi 1914'te yayımladı [@pocklington1914]. Test, bir $p$ asalının asallığını, $p - 1$ sayısının basamaklarının yaklaşık yarısı kadar büyüklükteki bir kısmının çarpanları bilindiğinde ispatlar.

@sec:rcp-applications kısmındaki $F_n = 2^{2^n} + 1$ Fermat sayıları için $F_n - 1$ sayısı 2'nin bir kuvvetidir ve tek bir taban yeter.

::: proposition prop:prt-pepin (Pépin testi)
$n \geq 1$ olsun. O zaman ancak ve ancak $3^{(F_n - 1)/2} \equiv -1 \pmod{F_n}$ ise $F_n$ asaldır.
:::

::: proof
@sec:rcp-applications kısmı, asal bir $F_n$ için bu denkliği ispatladı. Tersine, denklik sağlanırsa $3^{F_n - 1} \equiv 1$ olur. $F_n - 1 = 2^{2^n}$ sayısının tek asal çarpanı 2'dir ve $3^{(F_n - 1)/2} \equiv -1 \not\equiv 1$. Dolayısıyla @thm:prt-lucas gereğince $F_n$ asaldır.
:::

::: lean prop:prt-pepin
:::

Pépin bu testi 1877'de verdi [@pepin1877]. Test, $F_n$ modülünde $2^n - 1$ kare alma ister. Her $F_n$ sayısına bir **Fermat sayısı** (Fermat number) denir; $F_0, \dots, F_4$ asaldır ve başka bir Fermat asalı bilinmemektedir.

## Mersenne sayıları

@prop:arf-mersenne-prime-exponent gereğince $M_p = 2^p - 1$ yalnızca $p$ asal olduğunda asal olabilir. Burada $M_p + 1$ sayısı 2'nin bir kuvvetidir ve Lucas'ın, Lehmer'in 1930'da son biçimini verdiği bir testi bunu kullanır [@lucas1878; @lehmer1930].

::: theorem thm:prt-lucas-lehmer (Lucas-Lehmer testi)
$p$ tek sayı olan bir asal olsun. $s_0 = 4$ ve $k \geq 0$ için $s_{k+1} = s_k^2 - 2$ olsun. O zaman ancak ve ancak $M_p \mid s_{p-2}$ ise $M_p$ asaldır.
:::

::: proof
$M_p \mid s_{p-2}$ koşulunun $M = M_p$ sayısını asal yaptığını ispatlıyoruz. Karşıtını @exr:prt-ll-converse alıştırması ispatlar. $\omega = 2 + \sqrt 3$ ve $\bar\omega = 2 - \sqrt 3$ olsun, böylece $\omega \bar\omega = 1$ olur. Tümevarımla $s_k = \omega^{2^k} + \bar\omega^{2^k}$ bulunur, çünkü
$$
\big(\omega^{2^k} + \bar\omega^{2^k}\big)^2 - 2 = \omega^{2^{k+1}} + \bar\omega^{2^{k+1}} + 2(\omega \bar\omega)^{2^k} - 2 .
$$
$M$ sayısının bileşik olduğunu varsayalım ve $q$ onun en küçük asal çarpanı olsun, böylece $q^2 \leq M$ olur ve $q$ tek sayıdır. $X$, $a, b \in \mathbb{Z}_q$ için $a + b\sqrt 3$ elemanlarının kümesi olsun ve çarpma $(\sqrt 3)^2 = 3$ kuralıyla yapılsın. Bu, $q^2$ elemanlı bir halkadır, dolayısıyla elemanlarından en çok $q^2 - 1$ tanesi tersinirdir. $q \mid s_{p-2}$ olduğundan $X$ içinde
$$
\omega^{2^{p-2}} = -\bar\omega^{2^{p-2}}, \qquad \text{yani} \qquad \omega^{2^{p-1}} = -(\omega \bar\omega)^{2^{p-2}} = -1 .
$$
Yani $\omega$, $X$ içinde $\omega^{2^p} = 1$ ve $\omega^{2^{p-1}} \neq 1$ olan bir tersinir elemandır ve mertebesi @prop:ord-divides önermesindeki argümanla $2^p$ olur. Kuvvetleri $\omega, \omega^2, \dots, \omega^{2^p}$ birbirinden farklı tersinir elemanlardır, dolayısıyla $2^p \leq q^2 - 1 < M = 2^p - 1$ olur. Bu bir çelişkidir.
:::

::: lean thm:prt-lucas-lehmer
:::

::: algorithm alg:prt-lucas-lehmer (Lucas-Lehmer testi)
1. girdi: tek sayı olan bir $p$ asalı; $M = 2^p - 1$ ve $s = 4$ olsun
2. $p - 2$ kez tekrarlayın: $s$ yerine $(s^2 - 2) \bmod M$ yazın
3. $s = 0$ ise “asal”, değilse “bileşik” döndürün
:::

```go file=examples/T1/primality/primality.go region=lucas-lehmer
// LucasLehmer reports whether the Mersenne number M = 2^p - 1 is prime, for
// an odd prime p. It computes s_0 = 4 and s_(k+1) = s_k^2 - 2 modulo M, and
// M is prime exactly when s_(p-2) ≡ 0 (mod M).
func LucasLehmer(p uint) bool {
    two := big.NewInt(2)
    m := new(big.Int).Lsh(big.NewInt(1), p)
    m.Sub(m, big.NewInt(1))
    s := big.NewInt(4)
    for range p - 2 {
        s.Mul(s, s).Sub(s, two).Mod(s, m)
    }
    return s.Sign() == 0
}
```

Bu, **Lucas-Lehmer testi**dir (Lucas-Lehmer test). @fig:prt-lucas-lehmer içindeki resim testi $p = 7$ ve $p = 11$ için çalıştırır. Testin maliyeti, $p$ bitlik sayıların $p - 2$ kez karesini almaktır ve $2^p - 1$ modülünde indirgeme bir kaydırma ile bir toplamadır.

::: figure fig:prt-lucas-lehmer {fig=t1-prt-lucas-lehmer width=0.9}
Lucas-Lehmer testi. Solda: 127 kalandan oluşan bir çember üzerine çizilmiş, $M_7 = 127$ modülünde $s_0, \dots, s_5 = 4, 14, 67, 42, 111, 0$ terimleri; $s_5 = 0$ olduğundan 127 asaldır. Sağda: $M_{11} = 2047 = 23 \cdot 89$ modülünde $s_0, \dots, s_9$ terimleri, bunlar $1736 \neq 0$ ile biter.
:::

Robinson'ın 1952'de bir bilgisayarla $M_{521}$ sayısını bulmasından beri, @fig:prt-record-primes içindeki resmin gösterdiği gibi rekor asalların çoğu bu testle bulunan Mersenne asalları olmuştur. Büyük İnternet Mersenne Asalı Araması (GIMPS) testi 1996'dan beri çalıştırmaktadır. Ekim 2024'te Luke Durant, 41 024 320 basamaklı $M_{136279841}$ sayısını buldu [@gimps].

::: figure fig:prt-record-primes {fig=t1-prt-record-primes width=0.85}
Bilinen en büyük asalın basamak sayısı, 1952'den 2024'e kadar, logaritmik ölçekte. Biri dışında bütün rekorlar Mersenne asallarıdır; istisna, 1989'daki $391\,581 \cdot 2^{216193} - 1$ sayısıdır. Kasım 1996'daki $M_{1398269}$ ile başlayan, GIMPS'in bulduğu rekorlar ikinci renktedir.
:::

## Polinom zamanda asallık

2002'de Agrawal, Kayal ve Saxena, rastgelelik ve ispatsız hipotez içermeden asallığa karar veren bir test buldu [@agrawal2004]. Basamak işlemlerinin sayısı en çok basamak sayısının bir kuvveti kadardır. Test, asal $n$ için $n$ modülünde geçerli olan $(x + a)^n \equiv x^n + a$ özdeşliğinin küçük bir $r$ için $x^r - 1$ modülünde kontrol edilmesine dayanır. Bu test teorinin bir dönüm noktasıdır, ama uygulamada yukarıdaki testlerden çok daha yavaştır.

::: check chk:prt-proofs
1. $5^{48} \equiv 96$ ve $5^{32} \equiv 35 \pmod{97}$ verildiğine göre, @thm:prt-lucas ile $a = 5$ alarak 97'nin asal olduğunu ispatlayın. $3^{48} \equiv 1$ verildiğine göre $a = 3$ neden başarısız olur?
2. $s_0, \dots, s_3$ değerlerini $M_5 = 31$ modülünde hesaplayın ve sonucu çıkarın.
3. Pépin testi $F_{20}$ için kaç kare alma ister?
:::
