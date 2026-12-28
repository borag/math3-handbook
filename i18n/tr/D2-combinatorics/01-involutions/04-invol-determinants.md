---
title: Determinantlar işaretli toplamlar olarak
source: content/D2-combinatorics/01-involutions/04-invol-determinants.md
source_hash: "0b2aedaa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A1'deki determinant formülü, permütasyonlar üzerinden alınan işaretli bir toplamdır, bu yüzden bu bölümün yöntemi ona uygulanır. Bu kısım iki durum gösterir. Birincisinde A1 bir involüsyonu adını anmadan zaten kullanmıştı. İkincisinde, yani Gessel'in Vandermonde determinantı için verdiği ispatta, işaretli bir turnuva kümesi sadeleşerek permütasyonlara iner.

## Formül işaretli bir küme olarak

@thm:det-formula gereğince $n \times n$ boyutlu bir $A = (a_{ij})$ matrisinin determinantı şudur:
$$ \det A = \sum_{\sigma} \operatorname{sgn} \sigma \; a_{1\sigma(1)} a_{2\sigma(2)} \cdots a_{n\sigma(n)} , $$
burada $\operatorname{sgn} \sigma = (-1)^{N(\sigma)}$ ve $N(\sigma)$ inversiyon sayısıdır (@def:permutation-sign). Yani $\det A$, $[n]$ kümesinin permütasyonlarının işaretli toplamıdır. Her permütasyonun ağırlığı, elemanların bir çarpımı olan $a_{1\sigma(1)} \cdots a_{n\sigma(n)}$ çarpımıdır. @thm:det-formula ispatı, $i$ ve $k$ numaralı iki satırı eşit olan bir matrisin determinantının 0 olduğunu göstermişti. İspat, $\sigma$ permütasyonunu $\sigma(i)$ ile $\sigma(k)$ değerlerinin yeri değiştirilmiş $\sigma'$ ile eşlemişti. Bu dönüşüm sabit noktası olmayan bir involüsyondur. @lem:sign-exchange gereğince işareti tersine çevirir ve satırlar eşit olduğu için ağırlığı korur. Demek ki ispat, @thm:invol-signed-sum teoreminin bir uygulamasıydı.

## Turnuvalar

$x_1, \dots, x_n$ sayılarının [Vandermonde matrisi]{.idx}, satırları $(1, x_i, x_i^2, \dots, x_i^{n-1})$ olan matristir. A1, satır işlemleri ve tümevarımla şunu ispatlamanızı istemişti:
$$ \det \bigl( x_i^{\,j-1} \bigr)_{i,j=1}^{n} = \prod_{1 \le i < j \le n} (x_j - x_i) $$ {#eq:invol-vandermonde}
(@exr:vandermonde). Gessel bunun bir involüsyonla ispatını buldu [@gessel1979]. @eq:invol-vandermonde eşitliğinin iki yanı da işaretli toplamdır. Önce sağ yanı işaretli bir toplam olarak yazıyoruz.

$[n]$ üzerinde bir [turnuva]{.idx}, ikişer oyuncu arasındaki $\binom{n}{2}$ oyunun her biri için bir sonuçtur: her $i < j$ çifti için ya $i$, $j$'yi yener ya da $j$, $i$'yi yener. Her oyunu kazanandan kaybedene giden bir okla çizeriz. $k$ oyuncusunun $s_k$ [puan]{.idx}ı, $k$'nin kazandığı oyunların sayısıdır. $[n]$ üzerinde $2^{\binom{n}{2}}$ turnuva vardır. Bir $T$ turnuvasına $(-1)^{e(T)}$ işaretini verin; burada $e(T)$, küçük oyuncunun kazandığı oyunların sayısıdır. Ağırlığı da $x^{s(T)} = x_1^{s_1} x_2^{s_2} \cdots x_n^{s_n}$ olsun.

$\prod_{i < j} (x_j - x_i)$ çarpımını açın. Her terim, her çarpandan $x_j$ ya da $-x_i$ seçer. $x_j$ seçimini “$j$, $i$'yi yener”, $-x_i$ seçimini “$i$, $j$'yi yener” diye okuyun. O zaman her terim bir turnuvadır. $x_k$ değişkeni, $k$ oyuncusunun kazandığı her oyun için terime bir kez girer ve küçük oyuncunun her galibiyeti bir $-1$ çarpanı getirir. Böylece şu eşitlik elde edilir:
$$ \prod_{1 \le i < j \le n} (x_j - x_i) = \sum_{T} (-1)^{e(T)}\, x^{s(T)} , $$ {#eq:invol-tournament-sum}
burada toplam $[n]$ üzerindeki bütün turnuvalar üzerinden alınır. $n = 3$ için çarpımın $2^3 = 8$ terimi vardır. Bunlardan ikisi $x_1x_2x_3$ ve $-x_1x_2x_3$'tür: 3 uzunluklu iki döngüden, yani $1 \to 2 \to 3 \to 1$ ve $1 \to 3 \to 2 \to 1$ döngülerinden gelirler ve ikisi de her oyuncuya bir galibiyet verir. İnvolüsyonun birbirine götürdüğü şey bu tür çiftlerdir.

Bir turnuvada oyuncular, her oyuncu sıralamada kendinden aşağıdaki bütün oyuncuları yenecek biçimde sıralanabiliyorsa bu turnuvaya [geçişli]{.idx} denir. O zaman puanlar, bir sırayla, $0, 1, \dots, n - 1$ olur. Bunun karşıtı da doğrudur.

::: lemma lem:invol-distinct-scores (Farklı puanlar) {lean="none: tournaments are not defined in D2 or Mathlib; the transitivity proof is long"}
Puanlarının hepsi farklı olan $[n]$ üzerindeki bir turnuva geçişlidir.
:::

::: proof
Puanlar $\{0, 1, \dots, n - 1\}$ kümesindedir ve $n$ farklı sayıdır, bu yüzden tam olarak $0, 1, \dots, n - 1$ sayılarıdır. Puanı $n - 1$ olan oyuncu bütün öbür oyuncuları yener. Bu oyuncuyu çıkarın. Her diğer oyuncu bu oyuncuya karşı oyunu kaybetmiştir, bu yüzden diğerlerinin puanları değişmez ve hâlâ hepsi farklıdır. $n$ üzerinden tümevarımla geri kalan geçişlidir ve çıkarılan oyuncu sıralamasının en üstünde yer alır.
:::

## Gessel'in involüsyonu

::: theorem thm:invol-vandermonde-tournaments (Turnuvalarla Vandermonde determinantı) {lean="none: this library has only the Vandermonde determinant, not the involution on the tournaments"}
$[n]$ üzerindeki turnuvalarda $\iota(T)$ şöyle tanımlansın. $T$'nin puanlarının hepsi farklıysa $\iota(T) = T$ olsun. Değilse, $(1, 2), (1, 3), \dots, (n-1, n)$ sırasında $s_u = s_v$ olan ilk çift $u < v$ olsun. O zaman $\iota(T)$, $T$'de $u$ ve $v$ adlarının yerlerinin değiştirilmesiyle elde edilen turnuvadır. Bu $\iota$, $x^{s(T)}$ ağırlığını koruyan, işareti tersine çeviren bir involüsyondur ve @eq:invol-vandermonde eşitliğini ispatlar.
:::

::: proof
$\tau$, $u$ ile $v$'nin yerini değiştirsin. $T' = \iota(T)$ turnuvasında $\tau(i)$ oyuncusu $\tau(j)$ oyuncusunu ancak ve ancak $T$'de $i$, $j$'yi yeniyorsa yener. Yani $T'$'de $u$'nun puanı $T$'de $v$'nin puanıdır, tersi de öyledir ve diğer bütün puanlar aynı kalır. $s_u = s_v$ olduğu için $T'$'nin puanları $T$'nin puanlarıdır. Böylece ağırlık korunur, $u < v$ yine puanları eşit olan ilk çifttir ve $\iota(T') = T$ olur.

Şimdi küçük oyuncunun kazandığı oyunları sayın. $u$ ve $v$'nin oynamadığı oyunlar değişmez. $u$ ile $v$ arasındaki oyunun kazananı değişir, dolayısıyla $e(T)$ bir değişir. Üçüncü bir $w$ oyuncusu alın. $w < u$ ya da $w > v$ ise, $w$'nin $u$ ve $v$'ye karşı iki oyununun sonuçları yer değiştirir ve iki oyunda da $w$ aynı tarafta durur, bu yüzden bu iki oyunun $e(T)$'ye katkısı değişmez. $u < w < v$ ise $T$'de $u$, $w$'yi yeniyorsa $p = 1$, $w$, $v$'yi yeniyorsa $q = 1$ olsun; aksi hâlde 0 olsun. Bu oyunlar $e(T)$'ye $p + q$ ekler. $T'$'de ise $(1 - q) + (1 - p)$ eklerler ve bu sayı $p + q$ ile aynı paritededir. Yani $e(T') - e(T)$ tek sayıdır ve $\iota$ işareti tersine çevirir.

@thm:invol-signed-sum ve @eq:invol-tournament-sum gereğince çarpım, sabit noktalar, yani puanları farklı olan turnuvalar üzerindeki işaretli toplamdır. @lem:invol-distinct-scores gereğince bunlar geçişli turnuvalardır. Geçişli bir turnuvanın puanları, $[n]$ kümesinin tek bir $\sigma$ permütasyonu için $s_k = \sigma(k) - 1$ olur ve her $\sigma$ bir turnuva verir. $i$ oyuncusu $j$'yi ancak ve ancak $\sigma(i) > \sigma(j)$ ise yener. Böylece $i < j$ için küçük oyuncu ancak ve ancak $(i, j)$ çifti $\sigma$'nın bir inversiyonu ise kazanır ve $(-1)^{e(T)} = \operatorname{sgn} \sigma$ olur. Sabit noktalar üzerindeki toplam şudur:
$$ \sum_{\sigma} \operatorname{sgn} \sigma \; x_1^{\sigma(1) - 1} \cdots x_n^{\sigma(n) - 1} = \det \bigl( x_i^{\,j-1} \bigr) $$
burada son eşitlik @thm:det-formula gereğince geçerlidir.
:::

@fig:invol-tournament içindeki resim, $n = 4$ için involüsyonun eşlediği bir çifti gösterir. $[4]$ üzerindeki $2^6 = 64$ turnuvadan $4! = 24$ geçişli olan kalır, öbür 40 turnuva 20 çift hâlinde sadeleşir.

::: figure fig:invol-tournament {fig=d2-invol-tournament width=0.8}
Puanları $1, 2, 1, 2$ olan dört oyunculu bir turnuva (solda) ve eşi (sağda). Puanları eşit olan ilk çift $u = 1$, $v = 3$ çiftidir ve eş, bu iki adın yerini değiştirir. 1, 2 ve 3 arasındaki üç renkli oyunun yönü değişir. Ağırlıklar aynıdır, işaretler zıttır.
:::

İşe yarayan tek seçim bu $u < v$ çifti değildir. Yalnızca puanlara bakarak puanları eşit bir çift seçen her kural bir involüsyon verir, çünkü puanlar değişmez. Önemli olan örüntüdür: $T$'yi değiştirdiğimiz yer yalnızca değişikliğin koruduğu verilere bağlıdır.

`examples/D2/involution` içindeki `Swap` fonksiyonu involüsyonu uygular. Test, onu $n \le 6$ için bütün turnuvalarda çalıştırır ve `Check` ile bunun puanları koruyan, işareti tersine çeviren bir involüsyon olduğunu kontrol eder. Ayrıca geçişli turnuvalar üzerindeki işaretli toplamı, açılmış $\prod_{i<j}(x_j - x_i)$ çarpımıyla karşılaştırır.

```go file=examples/D2/involution/tournament.go region=swap
for u := 0; u < t.N; u++ {
    for v := u + 1; v < t.N; v++ {
        if s[u] != s[v] {
            continue
        }
        name := func(i int) int { // the transposition (u v)
            switch i {
            case u:
                return v
            case v:
                return u
            }
            return i
        }
        w := Tournament{N: t.N, Beats: make([][]bool, t.N)}
        for i := range w.Beats {
            w.Beats[i] = make([]bool, t.N)
        }
        for i := 0; i < t.N; i++ {
            for j := 0; j < t.N; j++ {
                w.Beats[name(i)][name(j)] = t.Beats[i][j]
            }
        }
        return w
    }
}
```

::: check chk:invol-determinants
1. $[3]$ üzerindeki 8 turnuvayı işaretleri ve ağırlıklarıyla listeleyin ve toplayın. $\iota$ hangi iki çifti eşler?
2. $[4]$ üzerindeki bir turnuvanın puanları $(2, 1, 2, 1)$ olsun. $\iota$ hangi iki adın yerini değiştirir?
:::
