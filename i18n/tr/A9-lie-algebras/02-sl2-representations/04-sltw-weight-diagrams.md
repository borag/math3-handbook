---
title: "Ağırlık diyagramları"
source: content/A9-lie-algebras/02-sl2-representations/04-sltw-weight-diagrams.md
source_hash: "deea7f0a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Katlılıklar

$V$, $\mathfrak{sl}_2$ üzerinde sonlu boyutlu bir modül olsun. $\lambda \in \mathbb{C}$ için $n_\lambda$, $h$'nin $V$ üzerindeki karakteristik polinomunun bir kökü olarak $\lambda$'nın katlılığı olsun; $\lambda$ bir kök değilse $n_\lambda = 0$'dır. $h$, $V$ üzerinde [[diagonalizable|köşegenleştirilebilir]] olduğunda $n_\lambda = \dim V_\lambda$'dır. @thm:sltw-classification teoremindeki tabanlar gereğince, $V$ indirgenemez modüllerin bir direkt toplamı olduğunda durum böyledir. Kısım 2.7 her $V$'nin böyle bir toplam olduğunu gösterir, dolayısıyla sonuçta iki sayı her zaman aynıdır.

::: proposition prop:sltw-symmetric (Ağırlıklar tam sayıdır, simetriktir ve tek tepelidir) {lean="none: needs the classification of the modules of sl2 of finite dimension, which Mathlib does not have"}
$V$, $\mathfrak{sl}_2(\mathbb{C})$ üzerinde sonlu boyutlu bir modül olsun. O zaman $\lambda$ bir tam sayı olmadıkça $n_\lambda = 0$'dır. Bütün $\lambda$ tam sayıları için $n_{-\lambda} = n_\lambda$'dır ve $\lambda \ge -1$ ise $n_\lambda \ge n_{\lambda + 2}$'dir.
:::

::: proof
$V \ne 0$ ise, boyutu en küçük olan, sıfırdan farklı bir $V_1$ alt modülü alın. Bu alt modül indirgenemezdir. Aynı şeyi $V/V_1$'de tekrarlayın ve böyle devam edin. Bu, her $V_j/V_{j-1}$ bölüm modülü indirgenemez olan bir $0 = V_0 \subset V_1 \subset \dots \subset V_r = V$ alt modüller zinciri verir; dolayısıyla @thm:sltw-classification gereğince bir $m_j \ge 0$ tam sayısı için $V_j/V_{j-1} \cong V(m_j)$'dir.

$V_1$'in bir tabanını seçin, onu $V_2$'nin bir tabanına genişletin ve böyle devam edin. Bu tabanda $h$'nin matrisi blok üçgendir ve $j$ indisli köşegen bloğu $h$'nin $V_j/V_{j-1}$ üzerindeki matrisidir. Demek ki $h$'nin $V$ üzerindeki karakteristik polinomu, $V(m_j)$ modülleri üzerindekilerin çarpımıdır. $V(m_j)$ için kökler, her birinin katlılığı $1$ olmak üzere, $m_j, m_j - 2, \dots, -m_j$'dir. Demek ki bir $\lambda$ tam sayısı için
$$ n_\lambda = \#\{ j : \lvert \lambda \rvert \le m_j \text{ ve } m_j - \lambda \text{ çift sayıdır} \} $$ {#eq:sltw-count-strings}
ve öteki bütün $\lambda$'lar için $n_\lambda = 0$'dır. $\lambda$'nın yerine $-\lambda$ geldiğinde sağ taraf değişmez. $\lambda \ge -1$ ise $\lvert \lambda \rvert \le \lvert \lambda + 2 \rvert$'dir, dolayısıyla $\lambda + 2$ için sayılan her $j$, $\lambda$ için de sayılır.
:::

Demek ki çift sayı olan ağırlıklar boyunca katlılıklar $0$ ağırlığına kadar yükselir, sonra alçalır. Tek sayı olan ağırlıklar boyunca $-1$'e kadar yükselir, $-1$ ve $1$'de eşittir, sonra alçalır. Eşit adımlara izin verilmek üzere, önce yükselen sonra alçalan sonlu bir diziye tek tepeli denir. İki parite karışmaz: $V(4) \oplus V(1)$'de $4, 3, 2, 1, 0$ ağırlıklarının katlılıkları $1, 0, 1, 1, 1$'dir.

## Toplam terimlerini okumak

::: definition def:sltw-weight-diagram (Ağırlık diyagramı)
$\mathfrak{sl}_2$ üzerinde sonlu boyutlu bir $V$ modülünün [ağırlık diyagramı]{.idx}, her $\lambda$ tam sayısının üzerinde üst üste $n_\lambda$ nokta bulunan tam sayılar sırasıdır.
:::

::: lean def:sltw-weight-diagram
:::

@fig:sltw-weight-diagram bir örnek gösterir. $V$'nin indirgenemez modüllerin bir direkt toplamı olduğunu varsayalım ve $a_m$, $V(m)$'ye izomorf toplam terimlerinin sayısı olsun. O zaman, her toplam terimi için yalnız bir $j$ olmak üzere, @eq:sltw-count-strings, $m \ge 0$ için $n_m = a_m + a_{m+2} + a_{m+4} + \dots$ verir, dolayısıyla
$$ a_m = n_m - n_{m+2} \qquad (m \ge 0) . $$ {#eq:sltw-multiplicity}
Özellikle $a_m$ sayıları yalnızca $V$'ye bağlıdır, onun nasıl bir toplam olarak yazıldığına bağlı değildir.

::: figure fig:sltw-weight-diagram {fig=a9-sltw-weight-diagram width=0.8}
Boyutu $14$ olan bir modülün ağırlık diyagramı. $-4$'ten $4$'e kadar ağırlıkların katlılıkları $1, 0, 3, 1, 4, 1, 3, 0, 1$'dir. $0$ ve $1$ üzerindeki dolu noktalar @cor:sltw-count sonucunun saydığı noktalardır.
:::

::: corollary cor:sltw-count (Toplam terimlerinin sayısı) {lean="none: needs the decomposition of a module of sl2 into irreducible parts, which Mathlib does not have"}
$\mathfrak{sl}_2(\mathbb{C})$ üzerinde sonlu boyutlu $V$ modülü indirgenemez modüllerin bir direkt toplamı olsun. Toplam terimlerinin sayısı $\dim V_0 + \dim V_1$'dir.
:::

::: proof
$V(m)$'nin ağırlıkları, her birinin katlılığı $1$ olmak üzere, $m, m - 2, \dots, -m$'dir. $m$ çift sayı ise $0$, $V(m)$'nin bir ağırlığıdır ve $1$ değildir. $m$ tek sayı ise $1$ bir ağırlıktır ve $0$ değildir. Demek ki her toplam terimi $\dim V_0 + \dim V_1$'e tam olarak $1$ ekler.
:::

::: example ex:sltw-read-diagram (Bir diyagramı kesmek)
@fig:sltw-weight-diagram içindeki diyagram için $n_4 = 1$, $n_3 = 0$, $n_2 = 3$, $n_1 = 1$ ve $n_0 = 4$'tür. @eq:sltw-multiplicity formülü şunu verir:
$$ a_4 = 1, \qquad a_3 = 0, \qquad a_2 = 3 - 1 = 2, \qquad a_1 = 1 - 0 = 1, \qquad a_0 = 4 - 3 = 1 . $$
Demek ki toplam terimleri $V(4)$, iki kez $V(2)$, $V(1)$ ve $V(0)$'dır (@fig:sltw-strings). Boyutların toplamı $5 + 3 + 3 + 2 + 1 = 14$, toplam terimlerinin sayısı $n_0 + n_1 = 4 + 1 = 5$'tir.
:::

::: figure fig:sltw-strings {fig=a9-sltw-strings width=0.8}
@fig:sltw-weight-diagram içindeki diyagram, her toplam terimi için bir satır olmak üzere dizilere kesilmiş olarak. Uzunluğu $5$ olan $1$, uzunluğu $3$ olan $2$, uzunluğu $2$ olan $1$ ve uzunluğu $1$ olan $1$ dizi vardır. Modül $V(4) \oplus V(2) \oplus V(2) \oplus V(1) \oplus V(0)$'dır.
:::

Önce en uzun diziyi de çıkarabiliriz. Bu, bir sayı listesinin ne zaman hiçbir modüle ait olmadığını bulur.

::: algorithm alg:sltw-decompose (Ağırlıklardan toplam terimleri)
Girdi: $\lambda$ tam sayıları için, yalnızca sonlu sayıda olanı $0$ olmayan $n_\lambda$ katlılıkları. Çıktı: $V(m)$ toplam terimlerinin $a_m$ sayıları ya da hiçbir modülün katlılıklarının bunlar olmadığı cevabı.

1. $M$, $n_\lambda \ne 0$ olan en büyük $\lvert \lambda \rvert$ ya da böyle bir tam sayı yoksa $0$ olsun.
2. $m = M, M - 1, \dots, 0$ için: $a_m = n_m$ koyun. $a_m < 0$ ise hayır cevabını verin ve durun. $n_m, n_{m-2}, \dots, n_{-m}$'den $a_m$'yi çıkarın.
3. Bir $n_\lambda$ hâlâ $0$ değilse hayır cevabını verin. Aksi hâlde $a_m$ sayılarını verin.
:::

```go file=examples/A9/sl2/decompose.go region=decompose
for m := top; m >= 0; m-- {
    n := left[m] // the number of summands V(m)
    if n < 0 {
        return nil, false
    }
    if n > 0 {
        out[m] = n
    }
    for w := m; w >= -m; w -= 2 {
        left[w] -= n // take off n strings
    }
}
```

@eq:sltw-count-strings gereğince herhangi bir modülün katlılıkları dizilerin bir toplamıdır. Böyle bir girdi için 2. adım $m$'ye ulaştığında, en büyük ağırlığı daha büyük olan diziler gitmiştir ve $m$'de kalan, orada başlayan dizilerin sayısıdır. $m = 0$'dan sonra bütün diziler gitmiştir ve 3. adım geriye kalan bir şey bulmaz. Demek ki algoritma hayır cevabını vermez ve hayır cevabı doğrudur. Algoritma $a_m \ge 0$ sayılarıyla biterse, girdi, bütün $m$'ler üzerinden $V(m)$'nin $a_m$ kopyasının direkt toplamının diyagramıdır.

::: check chk:sltw-weight-diagrams
1. İndirgenemez modüllerin bir direkt toplamında $4, 2, 0, -2, -4$ ağırlıklarının katlılıkları $1, 2, 2, 2, 1$'dir. Toplam terimlerini bulun.
2. Ağırlıkları $3, 1, 1, -1, -3$ olan sonlu boyutlu bir modül var mıdır?
3. $V(5) \oplus V(4) \oplus V(4)$'ün kaç toplam terimi vardır? @cor:sltw-count ile kontrol edin.
:::
