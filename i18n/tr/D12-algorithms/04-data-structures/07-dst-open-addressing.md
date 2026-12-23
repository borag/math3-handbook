---
title: Açık adresleme
source: content/D12-algorithms/04-data-structures/07-dst-open-addressing.md
source_hash: "ef3d3eb8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Zincirleme, her göz için bir liste ve her çift için bir işaretçi ister. Açık adresleme çiftleri gözlerin kendisinde saklar. Gözünü dolu bulan bir anahtar, boş bir göz bulana kadar başka gözleri sabit bir sırayla dener.

## Yoklama dizileri

Çakışmalar erken başlar. $n$ anahtar rastgele $m$ göze özetlenirse, hiçbir iki anahtarın çakışmama olasılığı, doğum günü problemi (@prop:birthday) gereğince en çok $\exp(-n(n-1)/(2m))$'dir. $m = 10^6$ için bu değer, tablo yaklaşık $\%0.1$ dolu olduğunda, yani $n \ge 1178$ olduğunda $\frac12$'den küçüktür. Bu yüzden her özet tablosu çakışmaları ele almalıdır, neredeyse boş bir tablo bile.

Her $k$ anahtarının, gözlerin bir permütasyonu olan bir $h(k, 0), h(k, 1), \dots, h(k, m - 1)$ yoklama dizisinin olduğu yönteme **açık adresleme** (open addressing) denir. Ekleme, $k$'yi dizisindeki ilk boş göze koyar. Arama, $k$'yi ya da boş bir gözü bulana kadar aynı diziyi izler. İki yaygın dizi şunlardır:

- [doğrusal yoklama]{.idx}: $h(k, i) = (h(k) + i) \bmod m$;
- [çift özetleme]{.idx}: $h(k, i) = (h_1(k) + i \, h_2(k)) \bmod m$. Burada $h_2(k)$ ile $m$'nin ortak çarpanı yoktur. Örneğin $m$ asal ve $1 \le h_2(k) < m$ olabilir.

Silme, gözünü boşaltamaz. Dizisi bu gözden geçen bir anahtarı sonradan arayan arama burada durur ve anahtarı yok sayar. Bu yüzden göze “silindi” işareti konur. Arama işaretin üzerinden geçer, ekleme ise işareti yeniden kullanabilir.

::: algorithm alg:dst-linear-probing (Doğrusal yoklamalı özet tablosu)
Girdi: gözleri boş, dolu ya da silinmiş olan bir $T[0..m-1]$ tablosu ve bir $h$ özet fonksiyonu.

1. Search($k$): $m$ gözü geçmeyecek biçimde, $s = h(k), h(k) + 1, \dots$ için ($m$ modülünde):
2. $\quad$ $T[s]$ boşsa “yok” döndürün; $T[s]$ doluysa ve $k$ anahtarını tutuyorsa değerini döndürün
3. Insert($k, v$): $k$'yi arayın; bulunursa değerini $v$ yapın ve durun
4. $\quad$ bulunmazsa $(k, v)$ çiftini, aramanın silinmiş ya da boş olan ilk gözüne koyun
5. Delete($k$): $k$'yi arayın; bulunursa gözünü silinmiş olarak işaretleyin
:::

Go'daki `ProbeTable` tipi, dolu ya da silinmiş, kullanılan gözleri sayar. Bir ekleme gözlerin yarısından fazlasını kullanılmış yapacaksa, yeni bir özet fonksiyonuyla ve işaretsiz, en az $4(n + 1)$ gözlü yeni bir tablo kurar. @thm:amz-dynamic-array içindeki ikiye katlama argümanı burada yine geçerlidir, bu yüzden yeniden kurmalar ekleme başına $O(1)$ amortize adıma mal olur.

```go file=examples/D12/dict/probe.go region=linear-probing
// find returns the slot of k, or -1 and the first slot on the probe
// path of k that a new key can take.
func (t *ProbeTable) find(k uint64) (int, int) {
    m := len(t.keys)
    free := -1
    for i, s := 0, t.h.Hash(k); i < m; i, s = i+1, (s+1)%m {
        t.Probes++
        switch t.state[s] {
        case empty:
            if free < 0 {
                free = s
            }
            return -1, free
        case deleted:
            if free < 0 {
                free = s
            }
        case full:
            if t.keys[s] == k {
                return s, free
            }
        }
    }
    return -1, free
}

// Insert sets the value of k to v.
func (t *ProbeTable) Insert(k uint64, v int) {
    s, free := t.find(k)
    if s >= 0 {
        t.vals[s] = v
        return
    }
    if t.state[free] == empty {
        if 2*(t.used+1) > len(t.keys) { // more than half would be used
            t.rebuild()
            _, free = t.find(k)
        }
        t.used++
    }
    t.keys[free], t.vals[free], t.state[free] = k, v, full
    t.n++
}

// Delete removes k and leaves a marker in its slot.
func (t *ProbeTable) Delete(k uint64) bool {
    s, _ := t.find(k)
    if s < 0 {
        return false
    }
    t.state[s] = deleted
    t.n--
    return true
}
```

## Beklenen yoklama sayısı

Analiz bir model kullanır, tıpkı zincirlemenin basit düzgün özetlemeyi kullanması gibi. [Düzgün özetleme]{.idx} altında her anahtarın yoklama dizisi, gözlerin düzgün rastgele bir permütasyonudur ve diğer anahtarların dizilerinden bağımsızdır. @fig:dst-probes içindeki simülasyonlarda çift özetleme bu modeli izler, doğrusal yoklama izlemez.

::: theorem thm:dst-open-addressing (Açık adreslemede beklenen yoklamalar) {lean="none: the statement uses uniform hashing on the probe sequences, which this library has not stated yet"}
Düzgün özetleme altında, $m$ gözlü bir tablo $n$ anahtar tutsun, $\alpha = n/m < 1$ olsun ve işaret bulunmasın. Tabloda olmayan bir anahtarın araması beklenen değerde en çok $1/(1 - \alpha)$ yoklama yapar. Yeni bir anahtarın eklenmesi de öyle.
:::

::: proof
$X$ yoklama sayısı olsun. Arama, ancak ve ancak ilk $i - 1$ yoklamasının hepsi dolu gözlere çarparsa $i$. yoklamayı yapar. İlk yoklama $m$ göz üzerinde düzgün dağılır ve $n/m$ olasılıkla dolu bir göze çarpar. Bu olduğunda ikinci yoklama, diğer $m - 1$ göz üzerinde düzgün dağılır ve bunların $n - 1$ tanesi doludur, ve böyle devam eder. Yani
$$
\Pr[X \ge i] = \frac{n}{m} \cdot \frac{n-1}{m-1} \cdots \frac{n-i+2}{m-i+2} \le \alpha^{i-1} ,
$$
çünkü $0 \le j < n$ için $(n - j)/(m - j) \le n/m$. O zaman $\mathbb{E}[X] = \sum_{i \ge 1} \Pr[X \ge i] \le \sum_{i \ge 1} \alpha^{i-1} = 1/(1 - \alpha)$. Yeni bir anahtarın eklenmesi, başarısız bir aramanın yoklamalarını yapar.
:::

$\alpha = \frac12$ için sınır 2 yoklamadır, $\alpha = 0.9$ için 10'dur. Tabloda bulunan bir anahtarın araması, daha düşük bir doluluk düzeyinde yapılmış olan ekleme yoklamalarını yineler. Knuth, bunun beklenen değerde yaklaşık $\frac1\alpha \ln \frac{1}{1 - \alpha}$ yoklama yaptığını gösterir [@knuth1998, Kısım 6.4]. Doğrusal yoklama kümeler oluşturur: bir anahtar dolu gözlerden oluşan bir diziye ya da ondan sonraki göze özetlendiğinde dizi bir göz uzar ve daha uzun diziler daha çok anahtar yakalar. Knuth'un analizi, başarısız bir arama için yaklaşık $\frac12 (1 + 1/(1 - \alpha)^2)$, başarılı bir arama için $\frac12 (1 + 1/(1 - \alpha))$ yoklama verir [@knuth1998, Kısım 6.4]. @fig:dst-probes üç yöntemi karşılaştırır. Doğrusal yoklama, doluluk yarı ya da daha az olduğunda hâlâ yaygındır, çünkü yoklamaları bellekte yan yana duran gözleri okur ve bu okumalar hızlıdır.

::: figure fig:dst-probes {fig=d12-dst-probes width=0.85}
Başarısız bir aramanın beklenen yoklama sayısı, doluluk oranı $\alpha$'ya karşı. Kesikli çizgi $1 + \alpha$ zincirlemedir ve gözü ile zincirindeki anahtarları sayar. İnce eğri $1/(1 - \alpha)$ düzgün özetlemedir, kalın eğri $\frac12 (1 + 1/(1 - \alpha)^2)$ doğrusal yoklamadır. Noktalar, rastgele özet değerleriyle 4093 gözlü bir tabloda doğrusal yoklama ve çift özetleme için yapılan simülasyonlardır.
:::

@thm:dst-open-addressing düzgün özetlemeyi varsayar ve bu, evrensel bir aileden daha güçlü bir varsayımdır. Go tablosu @thm:dst-universal içindeki aileyi kullanır ve testi yoklama sayısını değil, işlemlerin bir Go haritasına göre doğru olduğunu kontrol eder.

::: pitfall pit:dst-markers (İşaretler tabloyu doldurur)
Silinmiş gözler boş değildir. Birçok ekleme ve silmeden sonra bir tabloda az anahtar ama hiç boş göz olmayabilir. O zaman her başarısız arama $m$ gözün hepsini yoklar. Yoklamalar için önemli olan yük, $n/m$ değil, dolu ya da silinmiş, kullanılan gözlerin oranıdır. İşaretli bir tablo bunları saymalı ve işaretler birikince `ProbeTable`'ın yaptığı gibi kendini yeniden kurmalıdır.
:::

::: check chk:dst-open-addressing
1. 5, 16, 27, 6 anahtarlarını $h(k) = k \bmod 11$ ve doğrusal yoklama ile $m = 11$ gözlü bir tabloya ekleyin. Her anahtar nereye gider ve her ekleme kaç yoklama yapar?
2. Bu tablodan 16'yı silin ve 27'yi arayın. 16'nın gözü boş yapılırsa arama neden başarısız olur?
3. Düzgün özetleme altında, başarısız bir aramanın beklenen değerde en çok 4 yoklama yapması isteniyorsa bir tablo en çok ne kadar dolu olabilir?
:::
