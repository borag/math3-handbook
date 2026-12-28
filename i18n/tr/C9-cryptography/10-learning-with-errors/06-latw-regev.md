---
title: Regev'in şifreleme şeması
source: content/C9-cryptography/10-learning-with-errors/06-latw-regev.md
source_hash: "2b43d5de"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Rastgele görünen bir açık anahtar ve yine rastgele görünen bir şifreli metin: birincisini karar LWE, ikincisini bir sayma lemması verir. Regev ikisini 2005'te bir araya getirdi [@regev2009]. Sonuç her defasında bir bit şifreler ve güvenliği yalnızca LWE'ye dayanır. Bu kısım şemayı tanımlar, şifreyi doğru çözdüğünü ispatlar ve biti gizlediğini ispatlar.

## Şema

Parametreler bir $n$ boyutu, tek sayı olan bir $q$ modülü, açık anahtardaki örneklerin $m$ sayısı ve $\chi$ hata dağılımıdır. $1$ biti, $\frac q2$'ye alttan en yakın tam sayı olan $\frac{q-1}{2}$ olarak kodlanır.

::: definition def:latw-regev (Regev'in şifreleme şeması)
Üç algoritmadan oluşan şu şemaya **Regev şifreleme şeması** (Regev's encryption scheme) denir.

1. Anahtar üretimi: $s \in \mathbb{Z}_q^n$ ve $A \in \mathbb{Z}_q^{n \times m}$'yi düzgün dağılımla, $e \in \mathbb{Z}^m$'yi $\chi^m$'den çekin ve $b = sA + e \bmod q$ koyun. Açık anahtar $(A, b)$, gizli anahtar $s$'dir.
2. Bir $\mu \in \{0, 1\}$ bitinin şifrelenmesi: $x \in \{0, 1\}^m$'yi düzgün dağılımla çekin ve $(u, v)$ şifreli metnini döndürün; burada $u = A x^{T} \bmod q$, $n$ elemanlı bir sütundur ve $v = \langle b, x \rangle + \mu \frac{q-1}{2} \bmod q$'dur.
3. $(u, v)$'nin çözülmesi: $-\frac{q-1}{2} \le c \le \frac{q-1}{2}$ aralığında alınan $c = v - \langle s, u \rangle \bmod q$'yu hesaplayın. $\lvert c \rvert < \frac q4$ ise $0$, aksi hâlde $1$ döndürün.
:::

Şifreli metin, açık anahtardaki örneklerin rastgele bir alt küme toplamıdır. $u$ vektörü, $x_j = 1$ olan $a_j$ sütunlarının toplamıdır, $v$ ise bunlara karşılık gelen $b_j$'lerin toplamı artı mesajdır. Şifre çözme şu nedenle işler:
$$ c \equiv \langle b, x \rangle + \mu \tfrac{q-1}{2} - \langle s, A x^{T} \rangle = \langle e, x \rangle + \mu \tfrac{q-1}{2} \pmod q . $$ {#eq:latw-regev-dec}
En çok $m$ küçük hatanın toplamı olan $E = \langle e, x \rangle$ terimine toplam hata diyoruz. Bu küçükse $c$, $\mu = 0$ için $0$'a, $\mu = 1$ için $\pm\frac q2$'ye yakındır.

::: proposition prop:latw-regev-correct (Doğru şifre çözme)
$\lvert E \rvert < \frac q4 - \frac12$ ise şifre çözme $\mu$'yü döndürür. Özel olarak, her hata $\{-1, 0, 1\}$ içindeyse ve $m < \frac q4 - \frac12$ ise şema şifreyi her zaman doğru çözer.
:::

İspat @exr:latw-regev-correct alıştırmasıdır. Sınır neredeyse keskindir. $q = 521$ ve $E = -130$ ile, $1$'in şifrelenmesi $c = 260 - 130 = 130$ verir ve $4 \cdot 130 = 520 < 521$'dir, bu yüzden şifre çözme $0$ döndürür. $\frac{521}{4} - \frac12 = 129.75$ olduğundan $\lvert E \rvert = 129$ toplam hatası her zaman güvenlidir.

::: example ex:latw-regev-small (n = 2 ile bir bit)
$n = 2$, $q = 29$, $m = 4$ ve $s = (5, 11)$ alın. $A$'nın sütunları $(3, 14)$, $(20, 7)$, $(9, 25)$, $(16, 2)$ ve hatalar $e = (1, -1, 0, 1)$ olsun. O zaman $sA = (24, 3, 1, 15)$ ve $b = (25, 2, 1, 16)$ olur.

$\mu = 1$'i $x = (1, 0, 1, 1)$ ile şifrelemek için: $29$ modülünde $u = (3 + 9 + 16, 14 + 25 + 2) = (28, 12)$ ve $v = 25 + 1 + 16 + 14 = 56 \equiv 27$. Çözmek için: $\langle s, u \rangle = 140 + 132 = 272 \equiv 11$'dir, bu yüzden $c = 27 - 11 = 16$ olur ve bu, $-14$ ile $14$ arasında $-13$'tür. $\lvert -13 \rvert \ge \frac{29}{4}$ olduğundan çıktı $1$'dir. Toplam hata $E = 1 + 0 + 1 = 2$'dir ve $\frac{29}{4} - \frac12 = 6.75$'in altındadır. $\mu = 0$ ile aynı $x$, $v = 13$ ve $c = 2$ verir.
:::

::: algorithm alg:latw-regev (Bir biti şifreleme ve çözme)
1. girdi: $(A, b)$ açık anahtarı, bir $\mu$ biti ve şifre çözme için $s$ sırrı
2. $x \in \{0, 1\}^m$'yi düzgün dağılımla çekin
3. $u := \sum_{j : x_j = 1} a_j \bmod q$ ve $v := \sum_{j : x_j = 1} b_j + \mu \frac{q-1}{2} \bmod q$ koyun
4. $(u, v)$'yi çözmek için: $[-\frac{q-1}{2}, \frac{q-1}{2}]$ aralığına taşınmış $c := v - \langle s, u \rangle \bmod q$ koyun
5. $4 \lvert c \rvert < q$ ise $0$, aksi hâlde $1$ döndürün
:::

```go file=examples/C9/lattices/regev.go region=regev
// RegevGen draws a secret s, a matrix A and errors e in {-1, 0, 1}, and
// returns the public key (A, b = sA + e) and the secret s.
func RegevGen(rng *rand.Rand, n, m int, q int64) (RegevKey, []int64) {
    s := make([]int64, n)
    for i := range s {
        s[i] = rng.Int64N(q)
    }
    a := make([][]int64, n)
    for i := range a {
        a[i] = make([]int64, m)
        for j := range a[i] {
            a[i][j] = rng.Int64N(q)
        }
    }
    b := make([]int64, m)
    for j := range b {
        sum := rng.Int64N(3) - 1 // the error e_j
        for i := range s {
            sum += s[i] * a[i][j]
        }
        b[j] = mod(sum, q)
    }
    return RegevKey{Q: q, A: a, B: b}, s
}

// RegevEnc encrypts the bit mu. It draws x in {0, 1}^m and returns
// u = Ax and v = <b, x> + mu (q-1)/2, modulo q.
func RegevEnc(rng *rand.Rand, pk RegevKey, mu int64) ([]int64, int64) {
    u := make([]int64, len(pk.A))
    v := mu * (pk.Q - 1) / 2
    for j := range pk.B {
        if rng.IntN(2) == 0 {
            continue
        }
        for i := range u {
            u[i] += pk.A[i][j]
        }
        v += pk.B[j]
    }
    for i := range u {
        u[i] = mod(u[i], pk.Q)
    }
    return u, mod(v, pk.Q)
}

// RegevValue returns c = v - <s, u> modulo q, in the range from -(q-1)/2
// to (q-1)/2.
func RegevValue(s []int64, q int64, u []int64, v int64) int64 {
    c := v
    for i := range s {
        c -= s[i] * u[i]
    }
    c = mod(c, q)
    if c > q/2 {
        c -= q
    }
    return c
}

// RegevDec returns 0 when |c| < q/4 and 1 otherwise.
func RegevDec(s []int64, q int64, u []int64, v int64) int64 {
    c := RegevValue(s, q, u, v)
    if 4*max(c, -c) < q {
        return 0
    }
    return 1
}
```

Go testi şemayı $n = 4$, $m = 80$, $q = 521$ ve $\{-1, 0, 1\}$ üzerinde düzgün dağılan hatalarla, 10 000 yeni anahtar ve rastgele bit için çalıştırır. $80 < 129.75$ olduğundan @prop:latw-regev-correct her şifre çözmenin doğru olacağını vaat eder ve 10 000'inin hepsi doğruydu. $E$ toplam hatasının ortalaması $0$, varyansı $80 \cdot \frac13$'tür, bu yüzden standart sapması $5.16$'dır. 10 000 çalıştırmadaki en büyük $\lvert E \rvert$ $25$'ti; bu, $4.8$ standart sapmada, olağandışı büyük bir çekiliştir; başka tohumlar $18$ ile $23$ arasında verdi. @fig:latw-regev, $c$ değerlerini gösterir.

::: figure fig:latw-regev {fig=c9-latw-regev width=0.86}
Şemanın $n = 4$, $m = 80$ ve $q = 521$ ile 10 000 çalıştırmasında @eq:latw-regev-dec formülünün $c$ değeri. $\mu = 0$ olan çalıştırmalar (siyah) $0$'ın yakınında, $\mu = 1$ olan çalıştırmalar (vurgu rengi) $\pm 260$'ın yakınında toplanır. $\pm\frac{q}{4} = \pm 130.25$'teki kesikli doğrular iki cevabı ayırır ve hiçbir çalıştırma onlara yaklaşmaz.
:::

## Artık özet lemması

Şifreli metin $\mu$'yü neden gizler? Bir an için $b$'nin bir LWE vektörü değil, düzgün dağılımlı olduğunu varsayalım. O zaman satırları $A$'nın satırları ve $b$ satırı olan $(n + 1) \times m$ boyutlu $A'$ matrisi düzgün dağılımlıdır ve $(u, v - \mu\frac{q-1}{2}) = A' x^{T}$, onun sütunlarının rastgele bir alt küme toplamıdır. Bir sayma lemması, $2^m$ sayısı $q^{n+1}$'den çok daha büyük olduğunda böyle bir toplamın düzgün dağılıma yakın olduğunu söyler.

Sonlu bir $X$ kümesinden sonlu bir $Y$ kümesine fonksiyonların bir $\mathcal{H}$ ailesi, $h$ $\mathcal{H}$'de düzgün dağılımlı olmak üzere, $X$'teki her $x \ne x'$ için $\Pr_h[h(x) = h(x')] \le 1/\lvert Y \rvert$ ise evrenseldir.

::: lemma lem:latw-leftover-hash (Artık özet lemması)
$\mathcal{H}$, $X$'ten $Y$'ye fonksiyonların evrensel bir ailesi olsun. $h$ $\mathcal{H}$'de, $x$ $X$'te ve $y$ $Y$'de düzgün dağılımlı ve hepsi bağımsız olsun. O zaman şu geçerlidir:
$$ \Delta\bigl( (h, h(x)), (h, y) \bigr) \le \frac12 \sqrt{\frac{\lvert Y \rvert}{\lvert X \rvert}} . $$
:::

::: proof
$P$, $(h, h(x))$'in $\mathcal{H} \times Y$ üzerindeki dağılımı, $U$ da oradaki düzgün dağılım olsun; $K = \lvert \mathcal{H} \rvert \lvert Y \rvert$ için $U(h, y) = 1/K$'dir. $\sum P(h, y)^2$ çakışma olasılığı, iki bağımsız $(h, h(x))$ ve $(h', h'(x'))$ kopyasının aynı olması olasılığıdır. Olasılığı $1/\lvert \mathcal{H} \rvert$ olan $h = h'$ olayı ile $h(x) = h(x')$ olayı birlikte gerçekleştiğinde kopyalar aynıdır. İkinci olayın olasılığı en çok $\Pr[x = x'] + \Pr[h(x) = h(x') \mid x \ne x'] \le \frac{1}{\lvert X \rvert} + \frac{1}{\lvert Y \rvert}$'dir. Demek ki şu geçerlidir:
$$ \sum (P - U)^2 = \sum P^2 - \frac2K \sum P + \frac1K = \sum P^2 - \frac1K \le \frac{1}{\lvert \mathcal{H} \rvert} \Bigl( \frac{1}{\lvert X \rvert} + \frac{1}{\lvert Y \rvert} \Bigr) - \frac{1}{\lvert \mathcal{H} \rvert \lvert Y \rvert} = \frac{1}{\lvert \mathcal{H} \rvert \lvert X \rvert} . $$
$\sum \lvert P - U \rvert$ toplamının $K$ terimi vardır, bu yüzden Cauchy-Schwarz eşitsizliği gereğince en çok $\sqrt{K} \sqrt{\sum (P - U)^2} \le \sqrt{\lvert Y \rvert / \lvert X \rvert}$'dir. Yarısı $\Delta$'dır.
:::

Düzgün dağılımlı bir $A'$ için, $X = \{0, 1\}^m$'den $Y = \mathbb{Z}_q^{n+1}$'e $h_{A'}(x) = A' x^{T} \bmod q$ dönüşümlerine **artık özet lemması** (leftover hash lemma) uygulanır. Bu aile her $q$ için evrenseldir. $x \ne x'$ için $z = x - x'$ farkının bir $z_j = \pm 1$ bileşeni vardır ve $A' z^{T}$, $\pm a'_j$ sütunu artı $a'_j$'ye bağlı olmayan bir toplamdır. Demek ki $A' z^{T}$ düzgün dağılımlıdır ve $q^{-(n+1)}$ olasılıkla $0$'dır. Lemma şunu verir:
$$ \Delta\bigl( (A', A' x^{T}), (A', y) \bigr) \le \delta, \qquad \delta = \frac12 \sqrt{\frac{q^{n+1}}{2^m}} . $$ {#eq:latw-leftover}
$n = 4$, $q = 521$ ve $m = 80$ için bu, $\delta = \frac12 \sqrt{521^5 / 2^{80}} = 2.82 \cdot 10^{-6}$'dır. $n = 4$, $q = 97$ ve $m = 20$ için şema şifreyi yine doğru çözer, çünkü $20 < \frac{97}{4} - \frac12 = 23.75$'tir, ama sınır $45.3$'tür ve hiçbir şey söylemez. Lemma $m > (n + 1) \log_2 q$ ister, küçük bir $\delta$ için ise çok daha büyüğünü.

## Güvenlik

Saldırgan açık anahtarı ve bir şifreli metni görür ve $0$'ın bir şifrelenmesini $1$'in bir şifrelenmesinden ayırt etmeye çalışır. @def:secd-distinguisher biçimindeki avantajı şudur:
$$ \operatorname{Adv}(\mathcal{A}) = \bigl\lvert \Pr[\mathcal{A}(A, b, u, v) = 1 \mid \mu = 0] - \Pr[\mathcal{A}(A, b, u, v) = 1 \mid \mu = 1] \bigr\rvert . $$
Bu cildin Kısım 5.1'i, bir şemaya, her verimli saldırganın kendisinin seçebildiği mesajlar için bu anlamdaki avantajı ihmal edilebilir olduğunda, seçilmiş açık metin saldırılarına karşı güvenli der. Bir bit için tek mesajlar $0$ ve $1$'dir, bu yüzden yukarıdaki tanım konunun tamamıdır.

::: theorem thm:latw-regev-secure (Regev şeması biti gizler)
Her $\mathcal{A}$ saldırganı için, $n$, $q$, $\chi$, $m$ parametreleriyle karar LWE'nin öyle $\mathcal{B}_0$ ve $\mathcal{B}_1$ algoritmaları vardır ki her biri $\mathcal{A}$'yı bir kez çalıştırır, bunun dışında $q$ modülünde $O(nm)$ işlem yapar ve şu geçerlidir:
$$ \operatorname{Adv}(\mathcal{A}) \le \operatorname{Adv}(\mathcal{B}_0) + \operatorname{Adv}(\mathcal{B}_1) + 2\delta , $$
Burada $\delta$, @eq:latw-leftover içindeki gibidir. Demek ki karar LWE zorsa ve $m \ge (n+1) \log_2 q + \omega(\log n)$ ise şema biti gizler.
:::

::: proof
$\mu \in \{0, 1\}$'i sabit tutun ve her biri $(A, b, u, v)$'nin bir dağılımı olan üç dünyayı düşünün.

- $H_\mu^0$: gerçek dünya. $b = sA + e$ vektörü bir LWE vektörüdür ve $(u, v)$, $\mu$'yü şifreler.
- $H_\mu^1$: aynısı, ama $b$ $\mathbb{Z}_q^m$'de düzgün dağılımlıdır.
- $H^2$: $A$, $b$, $u$ ve $v$'nin hepsi düzgün dağılımlı ve bağımsızdır. Bu dünya $\mu$'ye bağlı değildir.

$p_\mu^i$, $\mathcal{A}$'nın $H_\mu^i$'de $1$ cevabını verme olasılığı, $p^2$ de $H^2$'deki olasılık olsun.

$H_\mu^0$'dan $H_\mu^1$'e. $\mathcal{B}_\mu$ algoritması $(A, b)$'yi alır, $x$ çeker, $u = Ax^{T}$ ve $v = \langle b, x \rangle + \mu \frac{q-1}{2}$'yi hesaplar ve $\mathcal{A}$'nın $(A, b, u, v)$ üzerindeki cevabını döndürür. $(A, b)$ bir LWE örneğiyse $\mathcal{A}$, $H_\mu^0$'ı görür. $b$ düzgün dağılımlıysa $H_\mu^1$'i görür. Demek ki $\lvert p_\mu^0 - p_\mu^1 \rvert = \operatorname{Adv}(\mathcal{B}_\mu)$'dür.

$H_\mu^1$'den $H^2$'ye. $H_\mu^1$'de satırları $A$'nın satırları ve $b$ satırı olan $A'$ matrisi düzgün dağılımlıdır ve $(A, b, u, v) = f_\mu(A', A' x^{T})$'dir; burada $f_\mu$, ikinci parçanın son bileşenine $\mu \frac{q-1}{2}$ ekler. $H^2$'de dağılım, $y$ düzgün dağılımlı olmak üzere $f_\mu(A', y)$'nin dağılımıdır, çünkü düzgün dağılımlı bir $y$ kaydırmadan sonra da düzgün dağılımlıdır. @prop:secd-tv-map ve @eq:latw-leftover gereğince iki dağılımın uzaklığı en çok $\delta$'dır ve @prop:secd-tv-optimal gereğince $\lvert p_\mu^1 - p^2 \rvert \le \delta$'dır.

Demek ki her $\mu$ için $\lvert p_\mu^0 - p^2 \rvert \le \operatorname{Adv}(\mathcal{B}_\mu) + \delta$'dır ve $\operatorname{Adv}(\mathcal{A}) = \lvert p_0^0 - p_1^0 \rvert \le \lvert p_0^0 - p^2 \rvert + \lvert p^2 - p_1^0 \rvert$ sınırı verir. $m \ge (n + 1) \log_2 q + \omega(\log n)$ ise $\delta = \frac12 2^{-(m - (n+1)\log_2 q)/2}$, @def:secd-negligible gereğince ihmal edilebilirdir.
:::

İspat, Bölüm 1'deki anlamda oyunlar arasında geçiştir: geçişlerden biri hesaplamalı bir varsayımı, öteki istatistiksel bir lemmayı kullanır. İspat $\chi$'nin biçimini hiç kullanmaz. Karar LWE'nin zor olduğu herhangi bir dağılım işe yarar ve $\chi$'nin büyüklüğü yalnızca @prop:latw-regev-correct ile işin içine girer.

Şema pratik olmaktan uzaktır. Bir açık anahtar, $q$ modülünde $(n + 1) m$ sayı tutar ve mesajın her biti $n + 1$ sayılık bir şifreli metne mal olur. Sırlardan oluşan bir matrisle, bir açık anahtar aynı anda birçok biti şifreler; @exr:latw-many-bits bunu ayrıntılarıyla işler. Kullanımdaki şemalar daha ileri gider ve $\mathbb{Z}_q^n$'nin yerine bir polinomlar halkası koyar; bu, anahtarları $n$'ye yakın bir çarpanla küçültür.

::: pitfall pit:latw-regev-malleable (Gizlemek bütünlükle aynı şey değildir)
Şema biçimlendirilebilirdir. $v$'ye $\frac{q-1}{2}$ ekleyen herkes, $\mu$'yü bilmeden, $\mu$'nün bir şifrelenmesini, toplam hatada bir birim fazla farkıyla, $1 - \mu$'nün bir şifrelenmesine dönüştürür. @thm:latw-regev-secure böyle değişiklikler hakkında hiçbir şey söylemez. Şifre çözmeleri de isteyebilen bir saldırgan şemayı hemen kırar, bu yüzden kullanımdaki şemalar şifreli metni kontrol eden bir dönüşüm ekler.
:::

::: check chk:latw-regev
1. @ex:latw-regev-small içinde $\mu = 1$'i $x = (0, 1, 0, 0)$ ile şifreleyin ve çözün.
2. $m < n \log_2 q$ ise @thm:latw-regev-secure ispatında ne aksar?
3. $1$ biti neden $1$ olarak değil de $\frac{q-1}{2}$ olarak kodlanır?
:::
