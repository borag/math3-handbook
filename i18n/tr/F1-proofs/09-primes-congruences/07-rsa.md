---
title: Küçük sayılarla RSA
source: content/F1-proofs/09-primes-congruences/07-rsa.md
source_hash: "c61f7ef9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Alice, Bob'a internet üzerinden gizli bir sayı göndermek istiyor. İnternette herkes mesajları okuyabilir. Alice ile Bob hiç karşılaşmadılar, bu yüzden ortak bir gizli şifreleri yok. Bob, bir mesajı kendisi için nasıl şifreleyeceğini bütün dünyaya söyleyip yine de onu okuyabilen tek kişi olabilir mi? 1977'de Ron Rivest, Adi Shamir ve Leonard Adleman bunun bir yolunu buldular. Yol yalnızca bu bölümün teoremlerini kullanır ve bugün internet trafiğinin büyük bir bölümünü korur.

## Yöntem

Bob kilidini ve sırrını üç adımda hazırlar.

1. İki farklı asal $p$ ve $q$ seçer, sonra $n = pq$ ve $\varphi(n) = (p - 1)(q - 1)$ değerlerini hesaplar.
2. $\gcd(e, \varphi(n)) = 1$ olacak şekilde bir $e$ üssü seçer.
3. $e$'nin $\varphi(n)$ modülündeki tersi $d$'yi hesaplar (@prop:inverse-mod-n). Burada $1 \leq d < \varphi(n)$ olur.

$(n, e)$ ikilisi Bob'un **açık anahtar**ıdır (public key). Bob bunu yayımlar. $p$, $q$ ve $d$ sayıları onun sırrıdır. Alice, $0 \leq m < n$ olan bir $m$ mesajını göndermek için
$$ c = m^e \bmod n $$
değerini hesaplar ve $c$'yi gönderir. Bob $c^d \bmod n$ değerini hesaplar. Sonraki önerme bunun $m$ olduğunu gösterir. Bu yönteme, üç mucidinin baş harflerinden dolayı **RSA** denir.

::: example ex:pc-rsa-small (Küçük bir RSA anahtarı)
Bob $p = 61$ ve $q = 53$ seçer. O zaman $n = 3233$ ve $\varphi(n) = 60 \cdot 52 = 3120$ olur. $e = 17$ seçer. Bu sayı asaldır ve 3120'yi bölmez. $d$'yi bulmak için Öklid algoritmasını çalıştırır: $3120 = 183 \cdot 17 + 9$, $17 = 1 \cdot 9 + 8$ ve $9 = 1 \cdot 8 + 1$. Geriye doğru gidince $1 = 2 \cdot 3120 - 367 \cdot 17$ bulunur, yani $d \equiv -367 \equiv 2753 \pmod{3120}$. Kontrol edin: $17 \cdot 2753 = 46\,801 = 15 \cdot 3120 + 1$.

Alice $m = 65$ göndermek istiyor. Kare alıp çarpma yöntemiyle (@alg:modpow) $65^{17} \bmod 3233 = 2790$ hesaplar ve 2790'ı gönderir. Bob $2790^{2753} \bmod 3233 = 65$ hesaplar. @fig:rsa-flow kimin neyi bildiğini gösterir.
:::

::: figure fig:rsa-flow {fig=f1-rsa-flow width=0.95}
RSA örneği. Bob $(3233, 17)$ ikilisini yayımlar. Alice $m = 65$ mesajını $c = 65^{17} \bmod 3233 = 2790$ olarak şifreler ve kesik çizgili kutudaki açık kanaldan gönderir. Orada herkes onu okuyabilir. Bob mesajı $d = 2753$ ile çözer. Yalnızca Bob kutusunun altındaki sırrı bilir: $p = 61$, $q = 53$ ve $d$.
:::

## Neden işe yarar

::: proposition prop:pc-rsa-correct (RSA doğru çözer)
$p \neq q$ asal sayılar olsun, $n = pq$ olsun ve $e, d \geq 1$ için $ed \equiv 1 \pmod{(p - 1)(q - 1)}$ olsun. O zaman her $m$ tam sayısı için $m^{ed} \equiv m \pmod{n}$ olur.
:::

::: proof
$ed = 1 + k(p - 1)(q - 1)$ yazın, burada $k \geq 0$. Önce $m^{ed} \equiv m \pmod{p}$ olduğunu iki durumda gösterelim.

$p \mid m$ ise iki taraf da $\equiv 0 \pmod{p}$ olur.

$p \nmid m$ ise Fermat'nın küçük teoremine (@thm:fermat-little) göre $m^{p-1} \equiv 1 \pmod{p}$ olur. Böylece
$$ m^{ed} = m \cdot \left(m^{p-1}\right)^{k(q-1)} \equiv m \cdot 1 = m \pmod{p} . $$
Aynı biçimde $m^{ed} \equiv m \pmod{q}$ olur. Demek ki $m^{ed}$ ile $m$'nin ikisi de $x \equiv m \pmod{p}$, $x \equiv m \pmod{q}$ denklik çiftini sağlar. $p$ ve $q$ aralarında asaldır, bu yüzden @thm:chinese-remainder içindeki teklik $m^{ed} \equiv m \pmod{pq}$ sonucunu verir.
:::

::: lean prop:pc-rsa-correct
:::

Böylece Bob $c^d = (m^e)^d = m^{ed} \equiv m \pmod{n}$ elde eder. $0 \leq m < n$ olduğu için kalan $m$'nin kendisidir. Bob'un üç adımı ile Alice'in ve Bob'un hesapları kısa programlardır. Üs alma, @sec:fermat-euler içindeki paketi kullanır.

```go file=examples/F1/rsa/rsa.go region=keygen
// NewKey makes a key from two different primes p and q and an exponent e. The
// secret exponent d is the inverse of e modulo (p-1)(q-1), so e must be
// coprime to (p-1)(q-1). NewKey does not check that p and q are prime.
func NewKey(p, q, e uint64) (Key, error) {
    phi := (p - 1) * (q - 1)
    d, ok := inverse(e, phi)
    if !ok {
        return Key{}, errors.New("rsa: e has no inverse modulo (p-1)(q-1)")
    }
    return Key{N: p * q, E: e, D: d}, nil
}
```

```go file=examples/F1/rsa/rsa.go region=crypt
// Encrypt turns a message 0 <= m < N into m^E mod N. Anyone can do this.
func (k Key) Encrypt(m uint64) uint64 { return modpow.Pow(m, k.E, k.N) }

// Decrypt turns c back into c^D mod N. Only the owner of D can do this.
func (k Key) Decrypt(c uint64) uint64 { return modpow.Pow(c, k.D, k.N) }
```

## Neden güvenli sayılır

Herkes $n$ ve $e$'yi bilir. Bir saldırgan $d$'yi bulmak için $\varphi(n)$'ye ihtiyaç duyar. Saldırgan $\varphi(n) = n - p - q + 1$ değerini bilirse $p + q$ ve $pq$'yu bilir, $p$ ve $q$ da bir ikinci dereceden denklemin kökleridir. Yani $\varphi(n)$'yi bulmak, $n$'yi çarpanlarına ayırmak kadar zordur. $n = 3233$ için @prop:pc-trial-division içindeki deneme bölmesi $61$'i hemen bulur. Her biri 300 basamaklı asallar için $n$ yaklaşık 600 basamaklıdır ve bilinen hiçbir yöntem onu bir insan ömrü içinde çarpanlarına ayıramaz. Yine de kimse çarpanlara ayırmanın zor olduğunu ispatlamış değildir. RSA'nın güvenliği bir inançtır. Bu inanç, pek çok kişinin hızlı bir yöntem bulamamış olmasına dayanır. Bir teorem değildir.

::: pitfall pit:pc-rsa-toy
Bu kısımdaki yöntemi veya Go paketini gerçek verileri korumak için kullanmayın. Küçük asallar deneme bölmesiyle bir anda bulunur. Büyük asallar da yetmez. Alice aynı kısa mesajı iki kez gönderirse aynı $c$ çıkar. $m$ küçükse $m^e$ sayısı $n$'den küçük olabilir ve sıradan bir $e$-inci kök $m$'yi ortaya çıkarır. Gerçek sistemler her mesaja rastgele dolgu ekler ve yayımlanmış standartları izler. Go paketinin başındaki yorum da aynı şeyi söyler.
:::

::: check chk:pc-rsa
1. Bob $p = 5$, $q = 11$ ve $e = 3$ seçiyor. $n$, $\varphi(n)$ ve $d$ değerlerini bulun. $m = 2$ mesajını şifreleyin ve sonucu çözün.
2. $e$ neden $\varphi(n)$ ile aralarında asal olmalıdır?
3. @prop:pc-rsa-correct ispatı neden $p \mid m$ durumunu ayrı ele almak zorundadır? $0 < m < 3233$ olan ve 61'e bölünen bir $m$ mesajı verin.
:::
