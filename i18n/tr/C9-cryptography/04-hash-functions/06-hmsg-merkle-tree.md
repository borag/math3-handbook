---
title: Merkle ağaçları
source: content/C9-cryptography/04-hash-functions/06-hmsg-merkle-tree.md
source_hash: "019df978"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir sunucu uzun bir kayıt listesi, bir istemci ise kısa tek bir değer tutuyor. Daha sonra istemci bir kaydı ister ve sunucunun onu değiştirmediğini kontrol etmek ister. Kısa değer bütün listenin özetiyse kontrol bütün listeyi gerektirir. Bir özet ağacı çok daha iyisini yapar: istemci bir kaydı yaklaşık $\log_2 n$ özetle kontrol eder. Merkle böyle ağaçları, birçok mesajı herkese açık tek bir değerle imzalamak için ortaya koydu [@merkle1989b]. Bugün herkese açık sertifika günlükleri, bir günlüğün kayıtlarını herkes kontrol edebilsin diye bunları kullanır [@rfc6962].

$H^s$, @def:hmsg-collision-resistant tanımındaki gibi, çıktıları $\ell$ bitlik olan çakışmaya dirençli bir özet fonksiyonu olsun. Onaltılık düzende bu değerleri taşıyan iki bayt için $\mathtt{00}$ ve $\mathtt{01}$ yazarız.

::: definition def:hmsg-merkle-tree (Merkle ağacı)
$n = 2^D$ olmak üzere $d_0, \ldots, d_{n-1}$ kelimeler olsun. Yaprak değerleri, $k < n$ için $v_{0,k} = H^s(\mathtt{00} \,\|\, d_k)$'dir. $j = 1, \ldots, D$ ve $k < 2^{D-j}$ için düğüm değerleri şunlardır:
$$ v_{j,k} = H^s(\mathtt{01} \,\|\, v_{j-1,2k} \,\|\, v_{j-1,2k+1}) . $$ {#eq:hmsg-node}
Bu değerlerin oluşturduğu, kökü $v_{D,0}$ olan ağaca **Merkle ağacı** (Merkle tree) denir. $i$ yaprağının ispatı, $j = 0, \ldots, D - 1$ için $\pi_j = v_{j,\, \lfloor i/2^j \rfloor \oplus 1}$ kardeş değerlerinin listesidir; burada $\oplus 1$ bir sayının son bitini değiştirir.
:::

$v_{j, \lfloor i/2^j \rfloor}$ düğümü, $j$ düzeyinde $i$ yaprağının üzerindeki düğümdür; $\pi_j$ ise onun kardeşi, yani aynı ebeveynin diğer çocuğudur. $i$'nin $j$ numaralı biti, yol üzerindeki düğümün sol çocuk mu (bit 0) yoksa sağ çocuk mu (bit 1) olduğunu söyler. Demek ki ispat ve indis, yapraktan köke giden yolu hesaplamak için gereken her şeyi doğrulayıcıya verir.

::: algorithm alg:hmsg-merkle-tree (Bir Merkle ağacının ispatını kontrol etme)
1. bir $r$ kökü, bir $i < 2^D$ indisi, bir $d$ kelimesi ve bir $\pi_0, \ldots, \pi_{D-1}$ ispatı verilsin; $v = H^s(\mathtt{00} \| d)$ olsun
2. $j = 0, \ldots, D - 1$ için: $i$'nin $j$ numaralı biti 0 ise $v$'nin yerine $H^s(\mathtt{01} \| v \| \pi_j)$, değilse $H^s(\mathtt{01} \| \pi_j \| v)$ koyun
3. $v = r$ ise kabul edin, aksi hâlde reddedin
:::

Doğru bir ispat için $j$ üzerinden tümevarım, @eq:hmsg-node gereğince, adım 2'nin $j$ numaralı turundan sonra $v$ değerinin $v_{j+1, \lfloor i/2^{j+1} \rfloor}$ olduğunu gösterir. Son turdan sonra bu değer köktür, bu yüzden kontrol kabul eder. Kontrol $H^s$'nin $D + 1$ çağrısına mal olur ve ispatta $D$ değer vardır. $n = 2^{20}$ kayıt ve SHA-256 için ispat $20 \cdot 32 = 640$ bayttır, listenin kendisi ise gigabaytlarca yer tutabilir. Ağacı kurmak $2n - 1$ çağrıya mal olur ve bir kaydın değişmesi yalnızca yolu üzerindeki $D + 1$ değeri değiştirir.

```go file=examples/C9/hashing/merkle.go region=merkle-verify
// MerkleVerify checks that d is the leaf i of a tree with the given root and
// with 2^len(proof) leaves. At level j, bit j of i says whether the value so
// far is the right child (bit 1) or the left child (bit 0).
func MerkleVerify(root [32]byte, i int, d []byte, proof [][32]byte) bool {
    if i < 0 || i>>len(proof) != 0 {
        return false
    }
    v := LeafHash(d)
    for j, p := range proof {
        if (i>>j)&1 == 1 {
            v = NodeHash(p, v)
        } else {
            v = NodeHash(v, p)
        }
    }
    return v == root
}
```

Paket ağacı ve ispatlarını da kurar. Testleri, en çok 64 yapraklı 1000 rastgele ağacı kontrol eder: her doğru ispat geçer, bir ispat yanlış indiste başarısız olur ve bir yaprakta tek bir baytın değişmesi kökü değiştirir.

::: example ex:hmsg-merkle-tree (Sekiz yapraklı bir ağaç)
SHA-256'yı ve veri olarak bir harflik sekiz metni, $\mathtt{a}, \ldots, \mathtt{h}$'yi alın; demek ki $D = 3$'tür. @fig:hmsg-tree her değerin ilk dört onaltılık basamağını gösterir. Kök `a5dac6b1ff1dca13` ile başlar. $\mathtt{f}$ yaprağının indisi $5$'tir, bu da ikili düzende $101$'dir. İspatı şudur:
$$ \pi_0 = \mathtt{2824a7cc}\ldots, \qquad \pi_1 = \mathtt{49dac0ee}\ldots, \qquad \pi_2 = \mathtt{33376a3b}\ldots , $$
bunlar sırasıyla $\mathtt{e}$ yaprağının, $\mathtt{g}$ ile $\mathtt{h}$'nin üzerindeki düğümün ve $\mathtt{a}, \ldots, \mathtt{d}$'nin üzerindeki düğümün değerleridir. Kontrol, `f5a06d3c` ile başlayan $v = H(\mathtt{00} \| \mathtt{f})$ ile başlar. İndisin 0 numaralı biti 1'dir, bu yüzden $v$, `91856618` ile başlayan $H(\mathtt{01} \| \pi_0 \| v)$ olur. 1 numaralı biti 0'dır, bu yüzden $v$, `942c3c76` ile başlayan $H(\mathtt{01} \| v \| \pi_1)$ olur. 2 numaralı biti 1'dir, bu yüzden $v$, $H(\mathtt{01} \| \pi_2 \| v)$ olur ve bu köktür. $\mathtt{f}$ yerine $\mathtt{F}$ metniyle aynı ispat `0b63bd8c` ile başlayan bir değerde biter ve kontrol reddeder.
:::

::: figure fig:hmsg-tree {fig=c9-hmsg-tree width=0.9}
Sekiz $\mathtt{a}, \ldots, \mathtt{h}$ metni üzerinde @ex:hmsg-merkle-tree içindeki Merkle ağacı, her değerin ilk dört onaltılık basamağıyla birlikte. $\mathtt{f}$ yaprağından köke giden yol renklidir. Gölgeli üç düğüm $\mathtt{f}$'nin ispatıdır: doğrulayıcı onlarla ve $\mathtt{f}$ ile renkli düğümleri hesaplar ve sonuncusunu kökle karşılaştırır.
:::

Saldırgan bir çakışma bulmadıkça yanlış bir ispat işe yaramaz. Teorem bunu, saldırganın kendisinin seçtiği bir kök için söyler; bu, dürüst olmayan bir sunucunun durumudur.

::: theorem thm:hmsg-merkle-tree (Merkle ağaçları bağlayıcıdır)
$H$ çakışmaya dirençli olsun ve $D$ sabit olsun. Verimli bir saldırgan $s$'yi alır ve bir $r$ kökü, bir $i < 2^D$ indisi ve $d \ne d'$ olan iki ikili, $(d, \pi)$ ve $(d', \pi')$ verir. @alg:hmsg-merkle-tree algoritmasının $r$ ve $i$ için iki ikiliyi de kabul etmesi olasılığı ihmal edilebilirdir. Böyle iki ikiliden, $H^s$'nin $2D + 2$ ek çağrısıyla $H^s$'nin bir çakışması bulunur.
:::

::: proof
Kontrolü iki ikili üzerinde de çalıştırın. $u_0 = \mathtt{00} \| d$ ve $u'_0 = \mathtt{00} \| d'$ adım 1'in girdileri, $u_{j+1}$ ve $u'_{j+1}$ ise adım 2'nin $j$ numaralı turunda $H^s$'nin girdileri olsun. Bunlardan sonraki değerler $w_j = H^s(u_j)$ ve $w'_j = H^s(u'_j)$ olsun. İki kontrol de kabul eder, bu yüzden $w_D = r = w'_D$ olur.

$d \ne d'$ olduğu için $u_0$ ve $u'_0$ girdileri farklıdır. $j$, $0, \ldots, D$ içinde $u_j \ne u'_j$ olan en büyük indis olsun. $j = D$ ise $H^s(u_D) = r = H^s(u'_D)$ bir çakışmadır. $j < D$ ise $u_{j+1} = u'_{j+1}$'dir. İki girdi de $\mathtt{01}$ ve ardından $\ell$ bitlik iki değerdir; o ana kadarki değer, $i$'nin $j$ numaralı bitinin verdiği taraftadır ve bu taraf iki kontrolde de aynıdır. Bu yüzden $w_j = w'_j$ olur ve $H^s(u_j) = H^s(u'_j)$ bir çakışmadır. İki durumda da, iki ikili de kabul edildiğinde kontrolleri çalıştıran saldırgan $H^s$'nin bir çakışmasını bulur, bu yüzden bu ihmal edilebilir olasılıkla gerçekleşir.
:::

İspat, $\mathtt{00}$ ve $\mathtt{01}$ baytlarını kullanmaz, çünkü $D$ sabittir ve iki kontrolün tur sayısı aynıdır. Bu baytlar, doğrulayıcı derinliği sabitlemediğinde önemlidir.

::: pitfall pit:hmsg-leaf-node (Yapraklar ve düğümler farklı olmalıdır)
$\mathtt{00}$ ve $\mathtt{01}$ baytları olmadan bir yaprak değeri $H(d)$, bir düğüm değeri $H(L \| R)$'dir. O zaman bir iç düğümün iki çocuk değerinin $d = L \| R$ kelimesi, hiçbir zaman bir kayıt olmadığı hâlde, düğümün daha kısa ispatıyla, bir düzey yukarıda bir yaprak olarak kabul edilir. RFC 6962 iki baytı bu nedenle ekler [@rfc6962, Kısım 2.1]. @exr:hmsg-tree-domains, baytlar varken yanlış uzunluktaki bir ispatın da bir çakışma verdiğini gösterir.
:::

::: check chk:hmsg-merkle-tree
1. $2^{30}$ yapraklı bir ağaçta bir ispatın kaç değeri vardır ve bu, SHA-256 ile kaç bayttır?
2. @ex:hmsg-merkle-tree içinde $\mathtt{c}$ yaprağının ispatını hangi değerler oluşturur?
3. Bir sunucu bir kaydı değiştirir ve yeni kökü yayımlar. Ağacın hangi değerleri değişir?
:::
