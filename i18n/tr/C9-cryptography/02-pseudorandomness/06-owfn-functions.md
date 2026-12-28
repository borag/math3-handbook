---
title: Sözde rastgele fonksiyonlar
source: content/C9-cryptography/02-pseudorandomness/06-owfn-functions.md
source_hash: "9ee3ba34"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Uzun bir tek kullanımlık anahtarın bir sırası vardır: @fig:owfn-stretch içindeki zincirde $2^{40}$ numaralı bite ulaşmak için ondan önceki bütün bitleri hesaplamanız gerekir. Bir anahtarı paylaşan iki kişi, ikisinin de istediği sayfasından açabileceği bir tablo ister. Her $x \in \{0, 1\}^{128}$ için 128 bitlik rastgele bir kelime içeren bir tablo $2^{135}$ bittir, bu yüzden onu kimse saklayamaz. 128 bitlik bir anahtar böyle bir tablonun yerini tutabilir mi?

İlk deneme $F_k(x) = k \oplus x$'tir. Tek başına her değer düzgün dağılımlıdır. Ama iki değer soran bir saldırgan $F_k(x) \oplus F_k(x') = x \oplus x'$ değerini hesaplar ve anahtar aradan çıkmıştır. Demek ki tanım, saldırganın sormasına izin vermelidir.

::: definition def:owfn-prf (Sözde rastgele fonksiyon)
$n$ ve $m$, değerleri pozitif tam sayılar olan polinomlar olsun. Anahtarlı bir fonksiyon, bir $k \in \{0, 1\}^\lambda$ anahtarından ve $x \in \{0, 1\}^{n(\lambda)}$'dan $F_k(x) \in \{0, 1\}^{m(\lambda)}$'yı hesaplayan polinom zamanlı bir algoritmadır. $\mathcal{D}$ saldırganı $F$ algoritmasını bilir ve $1^\lambda$'yı alır. Kendi seçtiği $x$ sorgularını birbiri ardınca gönderir ve her sorgu kendinden önceki cevaplara bağlı olabilir. Meydan okuyan iki dünyadan birinde cevap verir.

- Başlangıçta bir kez $k \leftarrow \{0, 1\}^\lambda$ çeker ve her $x$'e $F_k(x)$ cevabını verir.
- $R$'yi bütün $\{0, 1\}^{n(\lambda)} \to \{0, 1\}^{m(\lambda)}$ fonksiyonlarının kümesinden düzgün dağılımla çeker ve her $x$'e $R(x)$ cevabını verir.

$\mathcal{D}$ yalnızca cevapları görür. Sonunda bir bit döndürür ve avantajı şudur:
$$ \mathrm{Adv}(\mathcal{D}) = \bigl\lvert \Pr[\mathcal{D}^{F_k}(1^\lambda) = 1] - \Pr[\mathcal{D}^{R}(1^\lambda) = 1] \bigr\rvert . $$ {#eq:owfn-prf}
Bu avantaj her verimli $\mathcal{D}$ için ihmal edilebilirse, $F$'ye **sözde rastgele fonksiyon** (pseudorandom function) denir.
:::

$\mathcal{D}^{O}$ gösterimi, $\mathcal{D}$'nin sorgularını $O$'nun cevapladığı anlamına gelir. Rastgele bir $R$ fonksiyonu bir kerede çekilemeyecek kadar uzundur, ama buna gerek de yoktur. Her yeni sorgu için düzgün dağılımlı yeni bir kelime çekin ve eski bir sorgu için eski cevabı tekrarlayın. Cevapların dağılımı aynıdır. Bir sorguyu tekrarlayan ayırt edici ondan hiçbir şey öğrenmez, bu yüzden bundan sonra bütün sorguların farklı olduğunu varsayarız.

Bir üreteç böyle bir fonksiyonu nasıl verir? $G$ girdisini iki katına çıkarsın: her biri $\lambda$ bitlik iki yarıyla $G(s) = G_0(s) \,\|\, G_1(s)$. Bir ek bit veren herhangi bir güvenli üreteç varsa, @prop:owfn-stretch gereğince böyle bir üreteç de vardır. $G$'nin bir kullanımı bir anahtardan iki anahtar yapar. Bunu yeni anahtarlar üzerinde tekrarlayın; $n$ turdan sonra $2^n$ tane anahtar olur. Bunlar, kökünde anahtar bulunan ikili bir ağacın yapraklarıdır; bu ağaca, Goldreich, Goldwasser ve Micali'nin adlarından, **GGM ağacı** (GGM tree) denir. Bir yaprağı bulmak için, @fig:owfn-ggm ile gösterildiği gibi, yalnızca ona giden yol gerekir.

::: algorithm alg:owfn-ggm (Ağacın bir yaprağı)
Girdi: bir $k \in \{0, 1\}^\lambda$ anahtarı ve $x = x_1 \cdots x_n \in \{0, 1\}^n$.

1. $s \gets k$
2. $i = 1, \ldots, n$ için: $s \gets G_{x_i}(s)$
3. $F_k(x) = s$ döndürün
:::

::: figure fig:owfn-ggm {fig=c9-owfn-ggm width=0.92}
Üç bit üzerindeki bir fonksiyonun ağacı. Oyuncak üreteç bir baytı, onaltılık basamaklarla yazılmış iki bayta gönderir. Anahtar $\mathtt{2a}$'dır ve $x = 101$'in yolu sağa, sola, sağa gider ve $F_k(101) = \mathtt{39}$'da biter.
:::

::: example ex:owfn-ggm (Üç bit)
@fig:owfn-ggm içinde $\mathtt{2a}$ anahtarının çocukları $\mathtt{68}$ ve $\mathtt{48}$'dir. $101$ girdisi $\mathtt{48}$'e, sonra onun sol çocuğu $\mathtt{44}$'e, sonra bunun sağ çocuğu $\mathtt{39}$'a gider. Bu, üretecin 3 çağrısını gerektirir. Tablonun tamamının 8 değeri vardır ve 7 çağrı gerektirir. $n = 128$ için bir değerin maliyeti 128 çağrıdır ve tablo hiçbir zaman yazılmaz.
:::

```go file=examples/C9/prng/prng.go region=ggm
// Double is a model of a generator: 32 bytes in, 64 bytes out.
func Double(s [32]byte) (left, right [32]byte) {
    left = sha256.Sum256(append([]byte{0}, s[:]...))
    right = sha256.Sum256(append([]byte{1}, s[:]...))
    return left, right
}

// GGM walks down the tree from the root k: left for a bit 0 of x and
// right for a bit 1. All words x of one key must have the same length.
func GGM(k [32]byte, x []int) [32]byte {
    for _, b := range x {
        left, right := Double(k)
        if k = left; b == 1 {
            k = right
        }
    }
    return k
}
```

Program, bir üretecin modeli olarak SHA-256'yı kullanır. Onun bir üreteç olduğunu hiç kimse ispatlamadı.

::: theorem thm:owfn-ggm (Goldreich, Goldwasser ve Micali)
$G$, uzatması $2\lambda$ olan güvenli bir sözde rastgele üreteç ve $n$, değerleri pozitif tam sayılar olan bir polinom olsun. O zaman @alg:owfn-ggm ile verilen, anahtarları ve değerleri $\lambda$ bit, girdileri $n(\lambda)$ bit olan $F$ fonksiyonu sözde rastgele bir fonksiyondur.

Kesin biçimiyle: $\mathcal{D}$, @def:owfn-prf tanımındaki oyunda en çok $q \ge 1$ sorgu soran bir saldırgan olsun. O zaman $G$'ye karşı, avantajı şu olan bir $\mathcal{B}$ ayırt edicisi vardır:
$$ \mathrm{Adv}(\mathcal{B}) = \frac{\mathrm{Adv}(\mathcal{D})}{q\,n} . $$ {#eq:owfn-ggm}
Bu ayırt edici $\mathcal{D}$'yi bir kez, $G$'yi en çok $qn$ kez çalıştırır ve $\lambda$ bitlik en çok $2q + 1$ kelime ile iki rastgele indis çeker.
:::

::: proof
Plan:

1. ağacın etiketlerini kökten başlayarak düzey düzey rastgele kelimelerle değiştirmek; bu $n$ adım verir;
2. her adımı, sorguların ulaştığı her düğüm için bir tane olmak üzere, daha küçük $q$ adıma bölmek;
3. $\mathcal{B}$'nin $qn$ küçük adımdan birini rastgele seçmesini sağlamak.

*Adım 1.* $0 \le j \le n$ için $K_j$, derinliği $j$ olan bütün düğümlerin bağımsız ve düzgün dağılımlı etiketler taşıdığı dünya olsun. Aşağıdaki etiketler $G$ ile elde edilir ve bir $x$ sorgusu $x$ yaprağının etiketiyle cevaplanır. $K_0$'da kökün düzgün dağılımlı bir etiketi, yani anahtar vardır, bu yüzden $K_0$, $F_k$'nin dünyasıdır. $K_n$'de bütün yaprakların bağımsız ve düzgün dağılımlı etiketleri vardır, bu yüzden $K_n$ rastgele bir fonksiyonun dünyasıdır.

*Adım 2.* $1 \le j \le n$ olan bir $j$'yi sabit tutalım. Bir $x$ sorgusu, $j - 1$ derinliğindeki $x_1 \cdots x_{j-1}$ düğümünden geçer. Bu derinlikteki farklı düğümleri, sorguların onlara ulaşma sırasıyla numaralandırın. En çok $q$ tane vardır. $0 \le t \le q$ için $K_{j,t}$ şu dünya olsun. İlk $t$ düğümün çocukları bağımsız ve düzgün dağılımlı etiketler alır. Daha sonraki her düğümün çocukları, düzgün dağılımlı yeni bir $s$ için $G(s)$'nin iki yarısını alır. $j$ derinliğindeki etiketler gerektikçe çekilir ve $j$ derinliğinin altındaki bütün etiketler $G$ ile elde edilir.

$K_{j,0}$ içinde, $j - 1$ derinliğinde ortaya çıkan bütün düğümlerin bağımsız ve düzgün dağılımlı $s$ etiketleri vardır. Bu yüzden $K_{j,0}$, $K_{j-1}$'in cevaplarını verir. $K_{j,q}$ içinde $j$ derinliğindeki bütün etiketler düzgün dağılımlı ve bağımsızdır, bu yüzden bu dünya $K_j$'nin cevaplarını verir.

*Adım 3.* $\mathcal{B}$, $2\lambda$ bitlik bir $w$ kelimesi alır. $J \in \{1, \ldots, n\}$ ve $T \in \{1, \ldots, q\}$ indislerini düzgün dağılımla ve bağımsız olarak çeker ve $\mathcal{D}$'yi çalıştırır. Sorguları $K_{J,T}$ dünyasındaki gibi, bir değişiklikle cevaplar: $T$ numaralı düğümün çocukları $w$'nin iki yarısını alır. Sonunda $\mathcal{D}$'nin bitini döndürür.

$w$ düzgün dağılımlıysa $\mathcal{D}$, $K_{J,T}$ içinde oynar. Düzgün dağılımlı bir $s$ için $w = G(s)$ ise, $T$ numaralı düğüme sonraki düğümler gibi davranılır ve $\mathcal{D}$, $K_{J,T-1}$ içinde oynar. Sorgular $T$'den az düğüme ulaşırsa $w$ kullanılmaz ve iki dünya da aynı cevapları verir. $\pi(K)$, $\mathcal{D}$'nin $K$ dünyasında 1 döndürme olasılığı olsun. $(J, T)$'nin $qn$ seçimi üzerinden ortalama şudur:
$$ \frac{1}{qn} \sum_{j=1}^{n} \sum_{t=1}^{q} \bigl( \pi(K_{j,t-1}) - \pi(K_{j,t}) \bigr) = \frac{1}{qn} \sum_{j=1}^{n} \bigl( \pi(K_{j-1}) - \pi(K_j) \bigr) = \frac{\pi(K_0) - \pi(K_n)}{qn} . $$ {#eq:owfn-ggm-sum}
Bunun mutlak değeri @eq:owfn-ggm ile verilen değerdir.

*Maliyet.* $\mathcal{B}$ her sorgu için $J - 1$ derinliğindeki bir düğümü ve onun altındaki yolu, $G$'nin en çok $n$ çağrısıyla hesaplar. En çok $q$ düğümün her biri için ya düzgün dağılımlı iki kelime ya da bir $s$ çeker. $\mathcal{D}$ verimliyse $q$ en çok bir polinom kadardır, $\mathcal{B}$ verimlidir ve $\mathrm{Adv}(\mathcal{D}) = qn\, \mathrm{Adv}(\mathcal{B})$ ihmal edilebilirdir.
:::

İspat ağacın tamamını hiçbir zaman yazmaz: yalnızca $q$ sorgunun yollarındaki düğümler vardır. $n = 128$ ve $q = 2^{32}$ için kayıp $2^{39}$'dur. Verilen sürede avantajı en çok $2^{-80}$ olan bir üreteç, geriye $2^{-41}$ sınırını bırakır.

::: pitfall pit:owfn-prefix (Bütün girdilerin uzunluğu aynı olmalıdır)
$x$ kelimelerinin uzunlukları farklı olabiliyorsa fonksiyon kırılır. $F_k(x)$ değeri bir düğümün etiketidir ve onunla herkes $F_k(x0) = G_0(F_k(x))$ değerini ve altındaki bütün ağacı hesaplar. İspat, sorguların yalnızca yapraklarla cevaplandığını söylerken sabit bir $n$ kullanır (@exr:owfn-prefix).
:::

::: check chk:owfn-functions
1. $n = m = \lambda$ ile $F_k(x) = k \oplus x$. $0^\lambda$ ve $1^\lambda$ sorgularını soran saldırganın avantajı nedir?
2. @fig:owfn-ggm içindeki resimden $F_k(011)$ ve $F_k(110)$'u hesaplayın.
3. Bütün ağacı dolaşırsanız, $2^n$ değerin hepsini $G$'nin kaç çağrısı verir?
:::
