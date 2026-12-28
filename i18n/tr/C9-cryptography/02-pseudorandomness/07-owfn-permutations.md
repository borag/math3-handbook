---
title: Sözde rastgele permütasyonlar
source: content/C9-cryptography/02-pseudorandomness/07-owfn-permutations.md
source_hash: "384c27e2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir şifre geri çevrilebilmelidir, sözde rastgele bir fonksiyon ise geri çevrilemez: iki girdinin değeri aynı olabilir. 128 bitlik bloklar üzerinde bir şifre için, blokların bir [[permutation|permütasyonu]] olan ve hiç kimsenin rastgele bir permütasyondan ayırt edemediği anahtarlı bir fonksiyon isteriz.

::: definition def:owfn-prp (Sözde rastgele permütasyon)
$F$, @def:owfn-prf tanımındaki gibi, $n = m$ olan anahtarlı bir fonksiyon olsun; her $F_k$, $\{0, 1\}^n$'den kendi üzerine birebir örten olsun ve $F_k^{-1}(y)$, $k$ ve $y$'den polinom zamanda hesaplansın. $\mathcal{D}$ saldırganı $F$'yi bilir, $1^\lambda$'yı alır ve $x$ sorguları gönderir. Cevaplar, gizli bir $k \leftarrow \{0, 1\}^\lambda$ için $F_k(x)$'tir ya da $\{0, 1\}^n$'nin düzgün dağılımlı bir $P$ permütasyonu için $P(x)$'tir. $\mathcal{D}$ yalnızca cevapları görür ve bir bit döndürür. Avantajı, iki dünyadaki 1 çıktısının olasılıklarının farkının mutlak değeridir. Avantaj her verimli $\mathcal{D}$ için ihmal edilebilirse, $F$'ye **sözde rastgele permütasyon** (pseudorandom permutation) denir.

Güçlü biçimde $\mathcal{D}$, ters $y$ sorguları da gönderebilir; bunlar birinci dünyada $F_k^{-1}(y)$ ile, ikincisinde $P^{-1}(y)$ ile cevaplanır. İki tür sorgu dönüşümlü olabilir. Bu türden her verimli $\mathcal{D}$ için avantaj ihmal edilebilirse, $F$ güçlü bir sözde rastgele permütasyondur.
:::

Güçlü biçim, şifre de çözebilen bir saldırganın modelidir. Bölüm 3 böyle saldırganlarla karşılaşır.

Rastgele bir permütasyon rastgele bir fonksiyon değildir: değerleri hiçbir zaman tekrarlanmaz. Bu, kaç sorgudan sonra belli olur? Cevap **permütasyonlar için geçiş lemması**dır (switching lemma for permutations).

::: lemma lem:owfn-switching (Geçiş lemması)
$S$, $N$ elemanlı bir küme, $R$ düzgün dağılımlı bir $S \to S$ fonksiyonu ve $P$, $S$'nin düzgün dağılımlı bir permütasyonu olsun. En çok $q \le N$ sorgu soran, süresinde hiçbir sınır olmayan her $\mathcal{D}$ saldırganı için şu geçerlidir:
$$ \bigl\lvert \Pr[\mathcal{D}^{R} = 1] - \Pr[\mathcal{D}^{P} = 1] \bigr\rvert \le \frac{q(q-1)}{2N} . $$ {#eq:owfn-switching}
:::

İspat @exr:owfn-switching alıştırmasındadır. İki dünya, rastgele fonksiyonun iki değeri aynı olana kadar aynı cevapları verir ve sağ taraf bu olayın olasılığını sınırlar.

Sınır neredeyse keskindir. $q$ farklı sorgu soran ve iki cevap aynıysa 1 döndüren saldırganın avantajı, @prop:birthday gereğince, $1 - \prod_{i=1}^{q-1}(1 - i/N) \ge 1 - e^{-q(q-1)/(2N)}$'dir. @fig:owfn-switching bunu gösterir. 128 bitlik bloklar için $N = 2^{128}$'dir ve sınır $q = 2^{32}$ için yaklaşık $2^{-65}$, $q = 2^{48}$ için yaklaşık $2^{-33}$'tür. 64 bitlik bloklar ve $q = 2^{32}$ için şimdiden $\frac12$'dir. Demek ki 64 bitlik bloklar, şifre ne kadar iyi olursa olsun, bir anahtar altında büyük miktarda veri için fazla kısadır.

::: figure fig:owfn-switching {fig=c9-owfn-switching width=0.86}
64 ve 128 bitlik bloklar için, iki eşit cevap aramanın avantajı, sorguların $q$ sayısına göre; ikisi de 2 tabanında logaritma olarak. Eğim, avantaj $q \approx \sqrt N$'de 1'e yaklaşana kadar 2'dir.
:::

$2^{-n(\lambda)}$ ihmal edilebilirse, sınır her $q$ polinomu için ihmal edilebilirdir. O zaman her sözde rastgele permütasyon, aynı anahtarla ve toplanan bir terimlik kayıpla, sözde rastgele bir fonksiyondur. Öbür yön bir kurma işi gerektirir: tersi olmayan bir fonksiyon nasıl birebir örten bir dönüşüm verebilir? Feistel'in cevabı, bloğun bir yarısını korur ve öbür yarısını bir xor ile değiştirir.

::: definition def:owfn-feistel (Feistel ağı)
$f$ herhangi bir $\{0, 1\}^n \to \{0, 1\}^n$ fonksiyonu olsun. Tur fonksiyonu $f$ olan Feistel turu, iki yarı olarak $(L, R)$ biçiminde yazılan $2n$ bitlik bloklar üzerindeki şu dönüşümdür:
$$ \Phi_f(L, R) = (R,\ L \oplus f(R)) . $$ {#eq:owfn-feistel}
Tur fonksiyonları $f_1, \ldots, f_r$ olan **Feistel ağı** (Feistel network), önce $f_1$'i uygulayan $\Phi_{f_r} \circ \cdots \circ \Phi_{f_1}$ dönüşümüdür.
:::

::: proposition prop:owfn-feistel (Her tur bir permütasyondur)
Her $f : \{0, 1\}^n \to \{0, 1\}^n$ fonksiyonu için $\Phi_f$ turu birebir örtendir ve tersi şudur:
$$ \Phi_f^{-1}(A, B) = (B \oplus f(A),\ A) . $$ {#eq:owfn-feistel-inverse}
Demek ki her Feistel ağı birebir örtendir ve tersi, ters turları sonuncudan ilkine doğru uygular. $\tau(A, B) = (B, A)$ yer değiştirmesiyle $\Phi_f^{-1} = \tau\, \Phi_f\, \tau$ olur, bu yüzden aynı devre hem şifreler hem şifre çözer.
:::

$f$ fonksiyonunun birebir olması gerekmez ve hiç kimse onun tersini hesaplamaz. İspat @exr:owfn-feistel alıştırmasındadır ve @exr:owfn-lean onu Lean'de kontrol eder.

::: algorithm alg:owfn-feistel (Bir Feistel ağı ve tersi)
Girdi: $f_1, \ldots, f_r$ tur fonksiyonları ve bir $(L, R)$ bloğu.

1. şifrelemek için, $i = 1, \ldots, r$ için: $(L, R) \gets (R,\ L \oplus f_i(R))$
2. şifre çözmek için, $i = r, \ldots, 1$ için: $(L, R) \gets (R \oplus f_i(L),\ L)$
3. $(L, R)$'yi döndürün
:::

```go file=examples/C9/prng/prng.go region=feistel
// Round is a function on half blocks. It need not be a bijection.
type Round func(uint64) uint64

// Feistel sends the block (l, r) through the rounds in order.
func Feistel(f []Round, l, r uint64) (uint64, uint64) {
    for _, g := range f {
        l, r = r, l^g(r)
    }
    return l, r
}

// Unfeistel undoes Feistel: the same rounds, from the last to the first.
func Unfeistel(f []Round, l, r uint64) (uint64, uint64) {
    for i := len(f) - 1; i >= 0; i-- {
        l, r = r^f[i](l), l
    }
    return l, r
}
```

::: example ex:owfn-feistel (8 bit üzerinde iki tur)
0'dan 15'e kadar iki sayı olarak yazılan 8 bitlik blokları ve 16 modülünde $f_1(r) = r^2 + 3$ ile $f_2(r) = 5r + 7$ tur fonksiyonlarını alın. $(3, 9)$ bloğu için $f_1(9) = 84 \equiv 4$'tür, bu yüzden birinci tur $(9, 3 \oplus 4) = (9, 7)$ verir. Sonra $f_2(7) = 42 \equiv 10$ olur ve ikinci tur $(7, 9 \oplus 10) = (7, 3)$ verir. Geriye doğru, $(7, 3)$ önce $(3 \oplus f_2(7), 7) = (9, 7)$'ye, sonra $(7 \oplus f_1(9), 9) = (3, 9)$'a gider.
:::

::: check chk:owfn-permutations
1. $\{0, 1\}^2$'nin kaç permütasyonu ve kaç tane $\{0, 1\}^2 \to \{0, 1\}^2$ fonksiyonu vardır?
2. $f = 0$ için $\Phi_f$ turu nedir? Böyle iki tur nedir?
3. Bir şifrenin blokları 128 bittir. Hangi $q$ için @eq:owfn-switching sınırı yaklaşık $2^{-49}$ olur?
:::
