---
title: RSA'ya yeniden bakış
source: content/T1-elementary-number-theory/11-primality-factoring/07-prt-rsa.md
source_hash: "76e49a53"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1, RSA'yı Fermat'nın küçük teoreminden kurdu (@prop:pc-rsa-correct). Bir anahtar, $p \neq q$ asalları için $n = pq$ sayısından, bir açık $e$ üssünden ve $ed \equiv 1 \pmod{(p - 1)(q - 1)}$ koşulunu sağlayan gizli bir $d$ sayısından oluşur. Bir $m$ iletisi $c = m^e \bmod n$ olarak gönderilir ve $m = c^d \bmod n$ olur. Bu bölüm F1'in varsaydığı şeyleri sağlar: büyük asalları bulmanın bir yolunu, hızlı bir şifre çözmeyi ve düzeneği neyin bozduğunun bir dökümünü.

## Anahtar üretmek

2048 bitlik bir modül için 1024 bitlik iki asal gerekir. Bölüm 10'daki asal sayı teoremi gereğince $2^{1024}$ civarındaki rastgele bir sayı yaklaşık $1/(1024 \log 2) \approx 1/710$ olasılıkla asaldır. Rastgele bir tek sayı ise yaklaşık $1/355$ olasılıkla asaldır. Bir program 1024 bitlik rastgele tek sayılar seçer, küçük bir asal çarpanı olanları eler ve geri kalanlara @alg:prt-miller-rabin algoritmasını uygular. $t$ tur için @thm:prt-miller-rabin teoremi, bileşik bir sayının testi geçme olasılığını $4^{-t}$ ile sınırlar. `rsa` paketi $e = 65\,537$ alır ve $\gcd(e, (p - 1)(q - 1)) = 1$ olsun diye $p \not\equiv 1 \pmod e$ olan asalları seçer.

## Çin kalan teoremiyle şifre çözme

Anahtarın sahibi $p$ ve $q$ sayılarını bilir ve bunların her birinin modülünde ayrı ayrı hesap yapabilir.

::: proposition prop:prt-rsa-crt (Çin kalan teoremiyle şifre çözme)
$p \neq q$ asalları için $n = pq$ olsun. $d_p = d \bmod (p - 1)$, $d_q = d \bmod (q - 1)$ ve $q' = q^{-1} \bmod p$ olsun. $c$ için şunları tanımlayın:
$$
m_1 = c^{d_p} \bmod p, \qquad m_2 = c^{d_q} \bmod q, \qquad h = q'(m_1 - m_2) \bmod p .
$$
Bu durumda $m = m_2 + hq$ sayısı $c^d \bmod n$ değerine eşittir.
:::

::: proof
$p \nmid c$ ise $c^{p-1} \equiv 1 \pmod p$ olur ve $d \equiv d_p \pmod{p - 1}$ olduğundan $c^d \equiv c^{d_p} \pmod p$ bulunur. $p \mid c$ ise iki taraf da 0'dır. Böylece $c^d \equiv m_1 \pmod p$ olur ve aynı şekilde $c^d \equiv m_2 \pmod q$ olur. Şimdi $m \equiv m_2 \pmod q$ ve $m \equiv m_2 + q q'(m_1 - m_2) \equiv m_1 \pmod p$ eşitlikleri geçerlidir. Ayrıca $0 \leq m \leq (q - 1) + (p - 1)q = n - 1$ olur. @thm:zn-crt-map gereğince $m = c^d \bmod n$ olur.
:::

::: algorithm alg:prt-rsa-crt (Çin kalan teoremiyle RSA şifre çözme)
1. girdi: $c$ ile gizli $p$, $q$, $d_p$, $d_q$ ve $q'$
2. $m_1 = c^{d_p} \bmod p$ ve $m_2 = c^{d_q} \bmod q$ olsun
3. $h = q'(m_1 - m_2) \bmod p$ olsun
4. $m_2 + hq$ değerini döndürün
:::

```go file=examples/T1/rsa/rsa.go region=crt
// DecryptCRT returns c^D mod N with two powers of half the size:
// m1 = c^DP mod P and m2 = c^DQ mod Q. Garner's form of the Chinese
// remainder theorem joins them: m = m2 + Q h with h = QInv (m1 - m2) mod P.
func (k *Key) DecryptCRT(c *big.Int) *big.Int {
    m1 := new(big.Int).Exp(c, k.DP, k.P)
    m2 := new(big.Int).Exp(c, k.DQ, k.Q)
    h := new(big.Int).Sub(m1, m2)
    h.Mul(h, k.QInv).Mod(h, k.P)
    return h.Mul(h, k.Q).Add(h, m2)
}
```

@ex:pc-rsa-small örneğindeki anahtar için, $p = 61$, $q = 53$, $d = 2753$ ve $c = 2790$ alınırsa $d_p = 53$, $d_q = 49$ ve $q' = 38$ bulunur. Sonra $m_1 = 2790^{53} \bmod 61 = 4$, $m_2 = 2790^{49} \bmod 53 = 12$, $h = 38 \cdot (4 - 12) \bmod 61 = 1$ ve $m = 12 + 53 = 65$ olur. Bu, F1'deki iletidir.

@prop:prt-power-cost gereğince bir kuvvetin maliyeti yaklaşık olarak basamak sayısının kübü kadardır. İki kuvvetin her birinde basamak sayısı yarıya iner ve üssün uzunluğu da yarıya iner. Bu yüzden her biri tam kuvvetin yaklaşık $1/8$'ine mal olur ve ikisi birlikte $1/4$'üne mal olur. @fig:prt-rsa-crt içindeki resim iki yolu karşılaştırıyor. Go'da 2048 bitte bir şifre çözme, düz yolla 9.1 ms, Çin kalan teoremiyle 3.1 ms sürer. Kazanç yaklaşık 3 kattır ve bu, sayımın öngördüğünden biraz azdır.

::: figure fig:prt-rsa-crt {fig=t1-prt-rsa-crt width=0.95}
Şifre çözmenin iki yolu. Üstte: $2k$ bitlik bir modül ve üsle tek bir $c^d \bmod n$ kuvveti, maliyeti 1. Altta: her biri $k$ bitlik iki kuvvet, $c^{d_p} \bmod p$ ve $c^{d_q} \bmod q$, maliyeti $1/8 + 1/8$; Çin kalan teoremiyle birleştirilir.
:::

## RSA'yı ne bozar

$n$'yi çarpanlarına ayıran herkes, F1'de Bob'un yaptığı gibi $d$'yi hesaplayabilir. Yukarıdaki kısımlar, düzeneğin çökmesinin birkaç yolunu verir.

- Birbirine yakın asallar. $|p - q| < 2n^{1/4}$ ise Fermat yöntemi $n$'yi hemen çarpanlarına ayırır (@prop:prt-fermat-factor).
- Pürüzsüz $p - 1$. Pollard yöntemi $p$'yi bulur (@prop:prt-pollard-p-1). 1024 bitlik rastgele asallar, yüksek olasılıkla ondan güvendedir.
- Ortak asallar. İki anahtar $n_1$ ve $n_2$ bir asalı paylaşıyorsa $\gcd(n_1, n_2)$ onu bir anda ortaya çıkarır. Rastgele sayı üretimi zayıf olan cihazlar böyle anahtarlar üretmiştir.
- Küçük iletiler. $e = 3$ ve $m < n^{1/3}$ ise $c = m^3$ bir tam sayı olarak elde edilir ve onun küpkökü $m$'dir. Gerçek sistemler her iletiyi rastgele bitlerle doldurur (@pit:pc-rsa-toy).

En büyük tehdit yeni türden bir makinedir. 1994'te Shor, bir kuantum bilgisayarda $n$'yi, basamak sayısının bir polinomu kadar sürede çarpanlarına ayıran bir algoritma buldu [@shor1997]. Algoritma, $n$ modülünde bir birimsel elemanın mertebesini bulur ve @exr:prt-order-factor alıştırmasındakine çok benzer biçimde mertebe bir çarpan verir. Henüz hiçbir kuantum bilgisayar bunun gerektirdiği büyüklüğe yaklaşmış değildir. Yine de NIST, Ağustos 2024'te FIPS 203'ü yayımladı. Bu, çarpanlara ayırmaya değil kafeslere dayanan bir anahtar değişimi standardıdır [@fips203].

::: check chk:prt-rsa
1. Yukarıdaki örnekte $d_p$, $d_q$ ve $q'$ değerlerini kontrol edin.
2. $3233$ ve $4087$ anahtarları bir asalı paylaşıyor. Onu bulun ve iki anahtarı da çarpanlarına ayırın.
3. @alg:prt-rsa-crt ile neden yalnızca anahtarın sahibi şifre çözebilir?
:::
