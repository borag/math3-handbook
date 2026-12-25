---
title: "Bir çözülümün uzunluğu"
source: content/A10-homological-algebra/03-resolutions/07-resl-length.md
source_hash: "62303bbb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Schanuel lemması

::: proposition prop:resl-schanuel (Schanuel lemması) {lean="none: the proof is long and is left to a later pass"}
$P$ ve $P'$ projektif olmak üzere, $0 \to K \to P \to M \to 0$ ve $0 \to K' \to P' \to M \to 0$ bir Abel kategorisinde tam diziler olsun. O zaman $K \oplus P' \cong K' \oplus P$ olur.
:::

Bu, **Schanuel lemması**dır (Schanuel's lemma). İspat iki tarafı tek bir nesneyle, $P$ ile $P'$'nün $M$ üzerindeki, @fig:resl-schanuel içindeki geri çekmesiyle karşılaştırır. @exr:resl-schanuel onu ister.

::: figure fig:resl-schanuel {fig=a10-resl-schanuel width=0.95}
İki epinin $W$ geri çekmesi. Renkli satır ve renkli sütun tamdır ve projektif nesnelerle biter, dolayısıyla ikisi de parçalanır. Buradan $W \cong K' \oplus P$ ve $W \cong K \oplus P'$ çıkar.
:::

## Boyutlar

::: definition def:resl-syzygy (Syzygy'ler) {lean="none: the definition is left to a later pass, with the results that use it"}
$P$, $M$'nin bir projektif çözülümü olsun. $\Omega_0(P) = M$, $\Omega_1(P) = \ker \varepsilon$ ve $n \geq 2$ için $\Omega_n(P) = \ker d_{n-1}$ alın. Modüller için $\Omega_n(P)$, $M$'nin $P$ çözülümündeki $n$'inci **syzygy modülü**dür (syzygy module).
:::

$0 \to \Omega_{n+1}(P) \to P_n \to \Omega_n(P) \to 0$ satırları bütün $n \geq 0$ için tamdır. @eq:resl-over-z4 için her syzygy $\mathbb{Z}/2$'dir.

::: definition def:resl-dimension (Projektif ve injektif boyut)
$\operatorname{pd} M$ **projektif boyut**u (projective dimension), $M$'nin uzunluğu en çok $n$ olan bir projektif çözülümü bulunan en küçük $n \geq 0$'dır. $\operatorname{id} M$ **injektif boyut**u (injective dimension), $M$'nin uzunluğu en çok $n$ olan bir injektif çözülümü bulunan en küçük $n \geq 0$'dır. Böyle bir $n$ yoksa boyut $\infty$'dur.
:::

::: lean def:resl-dimension
:::

Demek ki ancak ve ancak $M$ projektif ise $\operatorname{pd} M = 0$'dır ve $\operatorname{pd} 0 = 0$'dır. Kısa bir çözülüm bir üst sınır verir. Sonraki teorem, tek bir çözülümün belirleyici olduğunu söyler.

::: theorem thm:resl-syzygy (Tek bir çözülüm belirler) {lean="none: the proof is long and is left to a later pass"}
$\mathcal{A}$ yeterince projektif nesnesi olan bir Abel kategorisi, $M$ bir nesne ve $n \geq 0$ olsun. Aşağıdakiler denktir.

1. $\operatorname{pd} M \leq n$'dir.
2. $M$'nin bir $P$ projektif çözülümü için $\Omega_n(P)$ projektiftir.
3. $M$'nin her $P$ projektif çözülümü için $\Omega_n(P)$ projektiftir.
:::

::: proof
*1'den 2 çıkar.* Uzunluğu en çok $n$ olan bir $P$ çözülümü alın. $P_n \to \Omega_n(P)$ episinin çekirdeği, $P_{n+1} = 0$'ın bir bölüm nesnesi olan $\Omega_{n+1}(P)$'dir. Demek ki $\Omega_n(P) \cong P_n$'dir.

*2'den 1 çıkar.* $n = 0$ için $M$ nesnesi kendi çözülümüdür. $n \geq 1$ için $0 \to \Omega_n(P) \to P_{n-1} \to \cdots \to P_0 \to M \to 0$ dizisi uzunluğu en çok $n$ olan bir projektif çözülümdür.

*3'ten 2 çıkar*, çünkü bir çözülüm vardır.

*2'den 3 çıkar.* Bazı $A$ ve $A'$ projektif nesneleri için $X \oplus A \cong X' \oplus A'$ ise iki $X$ ve $X'$ nesnesine *kararlı eşit* deyin. $P$ ve $P'$, syzygy'leri $\Omega_i$ ve $\Omega'_i$ olan iki çözülüm olsun. $\Omega_i$ ile $\Omega'_i$'nün kararlı eşit olduğunu tümevarımla gösteriyoruz. Bu $i = 0$ için geçerlidir. $\Omega_i \oplus A \cong \Omega'_i \oplus A'$ olsun ve bu nesneye $Z$ deyin. $0 \to \Omega_{i+1} \to P_i \oplus A \to Z \to 0$ ve $0 \to \Omega'_{i+1} \to P'_i \oplus A' \to Z \to 0$ dizileri tamdır ve ortadaki terimleri projektiftir. @prop:resl-schanuel gereğince $\Omega_{i+1} \oplus P'_i \oplus A' \cong \Omega'_{i+1} \oplus P_i \oplus A$ olur. Demek ki iddia $i + 1$ için geçerlidir. $\Omega_n$ projektif ise $\Omega'_n$, projektif $\Omega_n \oplus A$ nesnesinin bir direkt toplam terimidir, dolayısıyla projektiftir.
:::

Dual teorem, $I$ injektif çözülümleri için, $\Omega_n(P)$ yerine $\operatorname{coker}(I^{n-2} \to I^{n-1})$ nesneleriyle geçerlidir.

::: example ex:resl-dimensions (Üç halka üzerinde k cismi)
$k$ bir cisim olsun ve her değişken $k$ üzerinde $0$ olarak etki etsin.

1. *$k[x]$ üzerinde.* $0 \to R \xrightarrow{x} R \to k \to 0$ çözülümü $\operatorname{pd} k \leq 1$ verir. Serbest bir modül üzerinde $x$, çekirdeği $0$ olarak etki eder, dolayısıyla $k$ serbest bir modülün bir alt modülü değildir ve projektif değildir. Buradan $\operatorname{pd} k = 1$ çıkar.
2. *$k[x, y]$ üzerinde.* Koszul çözülümünün (@thm:proj-koszul) uzunluğu $2$'dir. Matrislerinin elemanları $x$ ve $\pm y$'dir, dolayısıyla $- \otimes_R k$ bütün dönüşümlerini $0$'a dönüştürür ve $-2$ derecesindeki kohomoloji $k$'dir. @prop:resl-invariant gereğince daha kısa bir çözülüm yoktur. Buradan $\operatorname{pd} k = 2$ çıkar.
3. *$k[x]/(x^2)$ üzerinde.* @prop:proj-periodic önermesindeki çözülümün bütün dönüşümleri $x$'tir ve $- \otimes_R k$ onları $0$'a dönüştürür. Kohomoloji her $-n$ derecesinde $k$'dir, dolayısıyla $\operatorname{pd} k = \infty$'dur.
:::

$\mathbb{Z}$ üzerinde, @ex:resl-z-injective gereğince, bu gruplar bölünebilir olmadığından, $\operatorname{id} \mathbb{Z} = 1$ ve $n \geq 2$ için $\operatorname{id} \mathbb{Z}/n = 1$'dir. Bir esas ideal bölgesi üzerinde hiçbir modülün injektif boyutu bundan büyük değildir (@exr:resl-pid).

## Minimal serbest çözülümler

Bir $k$ cismi üzerinde sonlu boyutlu bir cebir olan ve $\mathfrak{m} = J(R)$ maksimal ideali için $R/\mathfrak{m} = k$ olan bir $R$ yerel halkası alın. Terimleri sonlu ranklı olan bir $P$ serbest çözülümüne, bütün $n \geq 1$ için $d_n(P_n) \subseteq \mathfrak{m}P_{n-1}$ ise *minimal* denir.

::: proposition prop:resl-minimal-free (Minimal serbest çözülümler) {lean="none: the statement uses minimal free resolutions over a local ring, which Mathlib does not have"}
$R$ böyle bir cebir ve $M$ sonlu üreteçli bir modül olsun.

1. $M$'nin bir $P$ minimal serbest çözülümü vardır.
2. $P_n$'nin rankı $\dim_k H^{-n}(k \otimes_R P)$'dir. Demek ki yalnızca $M$'ye bağlıdır ve $M$'nin sonlu ranklı serbest modüllerle herhangi bir çözülümündeki $P'_n$ teriminin rankı en az bu kadar büyüktür.
:::

::: proof
Sonlu üreteçli bir $K$ modülü için, görüntüleri $K/\mathfrak{m}K$'nin bir tabanını oluşturan elemanlar seçin. Bunlar $K$'yi üretir (@prop:jrad-minimal-generators), dolayısıyla bir $f\colon R^r \to K$ episi verir. $f(v) = 0$ ise $v$'nin $k^r \cong K/\mathfrak{m}K$'deki görüntüsü $0$'dır, dolayısıyla $v \in \mathfrak{m}R^r$ olur. Buradan $\ker f \subseteq \mathfrak{m}R^r$ çıkar ve $\ker f$, $k$ üzerinde sonlu boyutludur. Bunu $K = M$'ye, sonra $\ker \varepsilon$'a, sonra $\ker d_1$'e uygulayın ve böyle sürdürün. Bu, madde 1'i verir.

$k \otimes_R \mathfrak{m}P_{n-1} \to k \otimes_R P_{n-1}$, $0$ olduğundan $k \otimes_R P$'de bütün dönüşümler $0$'dır. Demek ki $H^{-n}(k \otimes_R P) = k \otimes_R P_n$'dir ve boyutu $P_n$'nin rankıdır. @prop:resl-invariant gereğince aynı uzay $k \otimes_R P'$'nün kohomolojisidir ve $k \otimes_R P'_n$'nün bir alt uzayının bir bölüm uzayıdır.
:::

::: algorithm alg:resl-minimal (Minimal serbest çözülüm)
Girdi: $\mathbb{F}_p$ üzerinde $R/\mathfrak{m} = \mathbb{F}_p$ olan sonlu boyutlu bir $R$ yerel cebiri, $b_i \in \mathfrak{m}$ olmak üzere $1, b_1, \dots, b_m$ taban elemanlarının çarpımlarının bir tablosu olarak; bir $K \subseteq \mathfrak{m}R^r$ alt modülünün bir tabanı; bir $N$ sayısı. Çıktı: $R^r/K$'nin minimal çözülümünün ilk $d_1, \dots, d_N$ dönüşümleri.

1. $K$'nin $v$ taban elemanları için $b_iv$ çarpımlarını $\mathfrak{m}K$'nin bir tabanına indirgeyin.
2. $K$'nin tabanını baştan sona tarayın. Bir elemanı, $\mathfrak{m}K$'nin ve daha önce tutulan elemanların gerdiği uzayda değilse tutun. Tutulan elemanlar sonraki tabanın görüntüleridir.
3. Yeni dönüşümün çekirdeğini doğrusal cebirle hesaplayın. $K$'nin yerine onu koyun ve $N$ dönüşüm elde edilene kadar adım 1'e gidin.
:::

```go file=examples/A10/resl/resl.go region=minimal
for len(res) < n {
    span := &Span{p: a.P}
    for _, v := range k {
        for i := 1; i < a.Dim; i++ {
            span.Add(a.Scale(i, v), nil) // the span is mK
        }
    }
    d := Map{Rank: rank}
    for _, v := range k {
        if span.Add(v, nil) { // v is new modulo mK
            d.Cols = append(d.Cols, v)
        }
    }
    res = append(res, d)
    k, rank = a.Kernel(d), len(d.Cols)
}
```

::: example ex:resl-ranks (Büyüyen ranklar)
$k = \mathbb{F}_2$, $R = k[x]/(x^2)$ ve $M = k$ için program, @ex:resl-dimensions örneğindeki gibi, her derecede $1$ rankını bulur. $R = k[x, y]/(x^2, y^2)$ için $1, 2, 3, 4, \dots$ ranklarını bulur. $\mathfrak{m}$ idealinin üreteçleri $x$ ve $y$'dir, dolayısıyla $P_1 = R^2$'dir. $(a, b) \mapsto ax + by$'nin çekirdeği üç üretece, $(x, 0)$, $(0, y)$ ve $(y, -x)$'e ihtiyaç duyar. @exr:resl-ranks ilk on rankı ve bir ispatı ister.
:::

::: check chk:resl-length
1. $\mathbb{Z}$ üzerinde ve $\mathbb{Z}/6$ üzerinde $\operatorname{pd} \mathbb{Z}/6$ nedir?
2. $P$ projektif ve $\operatorname{pd} M = 3$ olmak üzere $0 \to K \to P \to M \to 0$ tam olsun. $\operatorname{pd} K$ nedir?
3. $R$, @prop:resl-minimal-free önermesindeki gibi olsun ve $R$'de $s\mathfrak{m} = 0$ olan bir $s \neq 0$ alın. $\mathfrak{m}$'nin bir kuvveti $0$ olduğundan böyle bir $s$ vardır. $P$, $M$'nin bir minimal çözülümü olsun. $n \geq 1$ ve $P_n \neq 0$ olan hiçbir $d_n$'nin birebir olmadığını ve $\operatorname{pd} M$'nin $0$ ya da $\infty$ olduğunu gösterin.
:::
