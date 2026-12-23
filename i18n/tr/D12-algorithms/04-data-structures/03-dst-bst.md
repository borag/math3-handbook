---
title: İkili arama ağaçları
source: content/D12-algorithms/04-data-structures/03-dst-bst.md
source_hash: "64bf9f08"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sıralı bir dizi $O(\log n)$ adımda arama yapar, ama bir ekleme en çok $n$ anahtarı yerinden oynatır. İkili arama ağacı, anahtarların sırasını düğümleri arasındaki bağlantılarda tutar. Bu yüzden bir anahtarı, ötekileri yerinden oynatmadan ekleyebilir.

## Arama ağacı sırası

D1'deki gibi, her düğümünün en çok iki çocuğu, yani bir sol çocuğu ve bir sağ çocuğu olan [[rooted-tree|köklü ağaca]] [ikili ağaç]{.idx} denir. Bir düğümün sol alt ağacı, onun sol çocuğunun altındaki alt ağaçtır. Bir düğümün yüksekliği, ondan bir yaprağa inen en uzun yoldaki ayrıt sayısıdır (Bölüm 2'deki gibi) ve boş ağacın yüksekliği $-1$'dir.

::: definition def:dst-bst (İkili arama ağacı)
Her düğümünde bir anahtar bulunan, anahtarları birbirinden farklı olan ve tam sıralı bir kümeden gelen ve şu koşulu sağlayan ikili ağaca **ikili arama ağacı** (binary search tree) denir: her $x$ düğümü için, $x$'in sol alt ağacındaki her anahtar $x$'in anahtarından küçüktür, sağ alt ağacındaki her anahtar ise ondan büyüktür.
:::

::: lean def:dst-bst
:::

$k$'yi aramak için kökten başlayın. Anahtarı $k$ olan bir $x$ düğümünde durun. $k$, $x$'in anahtarından küçükse sol çocuğa, değilse sağ çocuğa gidin. Çocuk yoksa $k$ ağaçta yoktur. Arama her düzeyde bir düğüm ziyaret eder, bu yüzden yüksekliği $h$ olan bir ağaçta $O(h)$ adım tutar. En küçük anahtar en soldaki düğümdür: kökten başlayıp sol çocukları izleyin. Bir $x$ düğümünün ardılı, $x$'in bir sağ çocuğu varsa sağ alt ağacının en soldaki düğümüdür. Yoksa sol alt ağacı $x$'i içeren en alçak atadır (@exr:dst-successor). $k$'yi eklemek için onu arayın. Arama eksik bir çocukta biterse, anahtarı $k$ olan yeni bir düğümü oraya koyun.

::: proposition prop:dst-inorder (Sıralı gezinti)
Sıralı gezinti önce sol alt ağacı, sonra kökü, sonra sağ alt ağacı ziyaret eder ve her alt ağaca aynı biçimde uygulanır. Bir ikili arama ağacında anahtarları artan sırada listeler. Anahtarları birbirinden farklı bir ikili ağaç, ancak ve ancak sıralı gezintisi anahtarları artan sırada listeliyorsa bir ikili arama ağacıdır.
:::

::: proof
Düğüm sayısı üzerinden güçlü tümevarımla. Önerme boş ağaç için doğrudur. Kök $r$'nin anahtarı $k$ olsun. Tümevarım gereğince sol alt ağacın gezintisi anahtarlarını artan sırada listeler ve hepsi $k$'dan küçüktür. Aynısı, anahtarları $k$'dan büyük olan sağ alt ağaç için de geçerlidir. Böylece listenin tamamı artandır. Tersine, liste artansa sol alt ağacın her anahtarı listede $k$'dan önce gelir, dolayısıyla $k$'dan küçüktür, sağ alt ağacın her anahtarı ise ondan büyüktür. Alt ağaçların listeleri de artandır, bu yüzden tümevarımla onlar da arama ağaçlarıdır.
:::

::: lean prop:dst-inorder
:::

$n$ düğümlü bir ağaç, gezinti her düğümü bir kez ziyaret ettiği için anahtarlarını $O(n)$ adımda listeler. Yani bir arama ağacı anahtarlarını sıralar ve $n$ eklemeli bir sıralama, Bölüm 2'deki alt sınıra göre en az $\log_2 n!$ karşılaştırma yapar.

## Silme

En çok bir çocuğu olan bir düğüm, ebeveynine çocuğu (ya da hiçbir şey) bağlanarak silinir. İki çocuklu bir düğüm bu yolla silinemez. Anahtarı, sağ alt ağacının en soldaki düğümü olan ardılı $y$'nin anahtarıyla değiştirilir ve $y$ silinir. $y$'nin sol çocuğu yoktur, bu yüzden onun silinmesi kolay durumdur.

::: algorithm alg:dst-bst-delete (İkili arama ağacından silme)
Girdi: bir ikili arama ağacı ve bir $k$ anahtarı.

1. $k$'yi arayın; yoksa durun; varsa düğümüne $x$ deyin
2. $x$'in sol çocuğu yoksa $x$'i sağ alt ağacıyla değiştirin
3. değilse, $x$'in sağ çocuğu yoksa $x$'i sol alt ağacıyla değiştirin
4. değilse:
5. $\quad$ $y$, $x$'in sağ alt ağacının en soldaki düğümü olsun
6. $\quad$ $y$'yi sağ alt ağacıyla değiştirin ve $y$'nin anahtarını ve değerini $x$'e kopyalayın
:::

Sıra 6. satırdan sonra korunur. $y$'nin anahtarı, $x$'in sağ alt ağacındaki en küçük anahtardır. Bu yüzden sol alt ağaçtaki her anahtardan büyüktür ve sağ alt ağaçtaki öteki her anahtardan küçüktür. @fig:dst-bst-delete, 6. satırı yüksekliği 4 olan bir ağaçta gösteriyor. Go yöntemi `Delete`, geçerli düğümü tutan bağlantıyı gösteren bir $p$ işaretçisi tutar. Böylece 2. satır tek bir `*p = x.right` atamasıdır.

::: figure fig:dst-bst-delete {fig=d12-dst-bst-delete width=1.0}
İki çocuğu olan kökteki 50 anahtarının silinmesi. Ardılı 60, sağ alt ağacın en soldaki düğümüdür. 60 anahtarı köke taşınır ve 60'ın, kökü 65 olan sağ alt ağacı, 70'in sol çocuğu olarak 60'ın yerini alır. Yükseklik 4'ten 3'e düşer.
:::

```go file=examples/D12/dict/bst.go region=bst-delete
func (t *BST) Delete(k int) bool {
    p := &t.root // p points to the link that holds the current node
    for *p != nil && (*p).key != k {
        if k < (*p).key {
            p = &(*p).left
        } else {
            p = &(*p).right
        }
    }
    x := *p
    if x == nil {
        return false
    }
    switch {
    case x.left == nil:
        *p = x.right
    case x.right == nil:
        *p = x.left
    default: // two children: take the successor y, the leftmost node of the right subtree
        q := &x.right
        for (*q).left != nil {
            q = &(*q).left
        }
        y := *q
        *q = y.right // y has no left child
        x.key = y.key
    }
    t.n--
    return true
}
```

Search, Insert, Delete, Min ve Successor, kökten başlayan tek bir yol boyunca yürür. Delete için iki yol gerekebilir. Bu yüzden her biri $O(h)$ adım tutar. Yükseklik eklemelerin sırasına bağlıdır. $1, 2, \dots, n$ sıralı düzeni, @fig:dst-tree-heights içindeki gibi yüksekliği $n - 1$ olan bir yol verir.

## Rastgele arama ağaçları

$n$ farklı anahtarı, $n!$ sıranın hepsi eşit olasılıklı olacak biçimde rastgele bir sırayla ekleyin. Bir düğümün derinliği, kökten ona giden ayrıtların sayısıdır ve ağaçta bir anahtarın aranması derinliğinin bir fazlası kadar düğüm ziyaret eder.

::: proposition prop:dst-random-bst-depth (Rastgele bir arama ağacının derinliği) {lean="none: the statement uses search trees built from a random order of insertion, which this library has not stated yet"}
$1, \dots, n$ anahtarları rastgele bir sırayla eklensin. Düğümlerin derinlikleri toplamının beklenen değeri $2(n + 1)H_n - 4n$'dir. Yani bir düğümün ortalama derinliği $2(1 + 1/n)H_n - 4 = 2 \ln n + O(1)$'dir.
:::

::: proof
$i \ne j$ olan iki anahtar seçin. $\min(i, j)$'den $\max(i, j)$'ye kadar olan bütün anahtarlar, bunlardan ilki eklenene kadar kökten aynı yolu izler, çünkü bu yoldaki her düğüm bu aralığın dışında bir anahtar taşır. $\ell$, aralıkta eklenen ilk anahtar olsun. $\ell = j$ ise sonradan yapılan $i$ araması $j$'den geçer, dolayısıyla $j$, $i$'nin atasıdır. $\ell$, $i$ ile $j$ arasında kesin olarak yer alıyorsa iki anahtar $\ell$'nin farklı yanlarına gider ve hiçbiri ötekinin atası değildir. $\ell = i$ ise $j$, $i$'nin atası değildir. Yani $j$, ancak ve ancak aralıktaki $|i - j| + 1$ anahtar arasında ilk sırada ise $i$'nin atasıdır ve bunun olasılığı $1/(|i - j| + 1)$'dir.

$i$'nin derinliği öz atalarının sayısıdır. Bu yüzden beklenen değerin doğrusallığı (@thm:linearity-expectation-finite) gereğince derinlikler toplamının beklenen değeri
$$
\sum_{i \ne j} \frac{1}{|i - j| + 1} = 2 \sum_{d=1}^{n-1} \frac{n - d}{d + 1} = 2 \sum_{k=2}^{n} \frac{n + 1 - k}{k} = 2(n + 1)(H_n - 1) - 2(n - 1) .
$$
Bu, $2(n + 1)H_n - 4n$'dir. $n$'ye bölün ve $H_n = \ln n + O(1)$ eşitliğini kullanın (@prop:harmonic-log).
:::

Bu toplam, @thm:srt-quicksort-expected içindeki hızlı sıralamanın ortalama karşılaştırma sayısıyla aynıdır. Bu bir rastlantı değildir. Eklenen ilk anahtar köktür ve bir pivot gibi öteki anahtarları sol ve sağ alt ağaca ayırır. Her anahtar aşağı inerken atalarıyla karşılaştırılır, hızlı sıralama da her anahtarı üstündeki pivotlarla karşılaştırır. $n = 1000$ için ortalama derinlik $10.99$'dur, oysa @fig:dst-tree-heights içindeki ağacın yüksekliği 19'dur. 100 rastgele sırada son yüksekliğin ortalaması $21.17$ çıktı. Yükseklik ortalama derinlikten büyüktür, ama bu denemelerde ortalama derinliğin iki katına yakın kalır.

::: pitfall pit:dst-sorted-input (Sıralı girdi bir yol oluşturur)
@prop:dst-random-bst-depth rastgele sıralar üzerinden alınmış bir ortalamadır. Gerçek veriler çoğu zaman sıralı gelir, örneğin tarihe ya da artan bir sayıya göre kayıtlar. O zaman her ekleme bir yolun sonuna bir düğüm ekler ve $n$ ekleme $1 + 2 + \dots + n = \Theta(n^2)$ adım tutar. Anahtarları eklemeden önce karıştırmak, yalnızca bütün anahtarlar önceden biliniyorsa işe yarar. Sonraki iki kısımdaki dengeli ağaçlar her sıra için $O(\log n)$ adım verir.
:::

::: check chk:dst-bst
1. $8, 3, 10, 1, 6, 14, 4, 7, 13$ anahtarlarını boş bir arama ağacına ekleyin. Yüksekliği kaçtır ve 7'nin ardılı hangi düğümdür?
2. Bu ağaçtan 3'ü @alg:dst-bst-delete ile silin. Hangi anahtar onun yerini alır?
3. $1, 2, 3$ anahtarlarının hangi sıraları yüksekliği 1 olan bir ağaç verir?
:::
