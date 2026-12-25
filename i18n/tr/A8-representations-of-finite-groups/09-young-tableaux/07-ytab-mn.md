---
title: "Murnaghan-Nakayama kuralı"
source: content/A8-representations-of-finite-groups/09-young-tableaux/07-ytab-mn.md
source_hash: "d03b98e4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kanca uzunluğu formülü $\chi^\lambda(1)$'i verir. $\chi^\lambda$'nın öteki sınıflardaki değerleri, her seferinde bir devri ve her devir için diyagramdan bir kutu şeridini çıkaran bir kuraldan gelir.

## Sınır şeritleri

$\nu \subseteq \lambda$, $\nu$'nün diyagramı $\lambda$'nınkinin içinde olmak üzere, bölüntüler olsun. $\lambda/\nu$ çarpık diyagramı, $\lambda$'nın $\nu$'de olmayan kutularının kümesidir. Bir ayrıtı paylaşan iki kutu komşudur.

::: definition def:ytab-border-strip (Sınır şeridi)
Bir $\gamma = \lambda/\nu$ çarpık diyagramı şu özellikleri taşıyorsa ona $\lambda$'nın bir **sınır şeridi** (border strip) denir. Boş değildir, herhangi iki kutusu $\gamma$'nın komşu kutularından oluşan bir zincirle birbirine bağlıdır ve kutulardan oluşan hiçbir $2 \times 2$ kare içermez. $|\gamma|$ büyüklüğü kutularının sayısı, $\operatorname{ht}(\gamma)$ yüksekliği de satırlarının sayısının $1$ eksiğidir.
:::

::: lean def:ytab-border-strip
:::

Sınır şeridine kenar kancası da denir. $\lambda$'nın sağ alt kenarı boyunca uzanır ve onu çıkarmak geriye $\nu$ diyagramını bırakır. @fig:ytab-border-strips, $(4, 3, 2, 1)$'in büyüklüğü $3$ olan üç sınır şeridini gösterir.

::: figure fig:ytab-border-strips {fig=a8-ytab-border-strips width=0.95}
$(4, 3, 2, 1)$'in büyüklüğü $3$ olan üç sınır şeridi, boyalı olarak. Bunları çıkarınca geriye $(2, 2, 2, 1)$, $(4, 1, 1, 1)$ ve $(4, 3)$ kalır. Her şerit iki satıra yayılır, dolayısıyla her birinin yüksekliği $1$'dir.
:::

Büyüklüğü $1$ olan şeritler köşelerdir ve yükseklikleri $0$'dır. Bir $\lambda$ diyagramının kendisi ancak ve ancak $2 \times 2$ kare içermiyorsa, yani $\lambda = (n - k, 1^k)$ bir kanca ise bir sınır şerididir. O zaman yüksekliği $k$'dir.

## Kural

::: theorem thm:ytab-murnaghan-nakayama (Murnaghan-Nakayama kuralı) {lean="none: Mathlib does not have the Murnaghan-Nakayama rule, and its proof is long and left to a later pass"}
$\lambda$, $n$'nin bir bölüntüsü olsun ve $\sigma \in S_n$'nin devirlerinin uzunlukları, herhangi bir sırayla, $\rho_1, \dots, \rho_l$ olsun. $\sigma'$, $n - \rho_1$ sayının, devirlerinin uzunlukları $\rho_2, \dots, \rho_l$ olan bir permütasyonu olsun. O zaman
$$ \chi^\lambda(\sigma) = \sum_\gamma (-1)^{\operatorname{ht}(\gamma)}\,\chi^{\lambda \setminus \gamma}(\sigma') , $$ {#eq:ytab-murnaghan-nakayama}
olur; burada $\gamma$, $\lambda$'nın büyüklüğü $\rho_1$ olan sınır şeritlerini tarar, $\lambda \setminus \gamma$ geriye kalan diyagramdır ve $\chi^\emptyset = 1$'dir.
:::

Kuralı ispatsız veriyoruz. @exr:ytab-mn-proof, Frobenius'un formülünden bir ispatın ana hatlarını çizer; @exr:ytab-n-cycle-mn ise tek bir devir durumunu kuraldan ispatlar. Bu, **Murnaghan-Nakayama kuralı**dır (Murnaghan-Nakayama rule). $\rho_1 = 1$ için şeritler köşelerdir ve kural, $\sigma \in S_{n - 1}$'de @thm:ytab-branching teoremindeki dallanma kuralıdır.

Kuralı tekrar tekrar kullanmak, şerit zincirleri üzerinden bir toplam verir; @fig:ytab-mn bunu bir ağaç olarak çizer. Kökten boş diyagrama giden her yol, işaretlerinin çarpımı kadar katkı verir. $\lambda = (3, 3)$'ü ve $(2, 2, 2)$ devir tipini alın. $(3, 3)$'ün büyüklüğü $2$ olan iki şeridinden yüksekliği $0$ olanı çıkarınca $(3, 1)$, yüksekliği $1$ olanı çıkarınca $(2, 2)$ kalır. $\chi^{(3, 1)}$'in $(2, 2)$'deki değeri $-1$, $\chi^{(2, 2)}$'nin $(2, 2)$'deki değeri $1 + 1 = 2$'dir. Demek ki
$$ \chi^{(3, 3)}\big((1\ 2)(3\ 4)(5\ 6)\big) = -1 - 2 = -3 , $$
olur; bu, @exr:symr-s6-table alıştırmasında @alg:symr-gram-schmidt algoritmasının hesapladığı $S_6$ tablosundaki değerdir.

::: figure fig:ytab-mn {fig=a8-ytab-mn width=0.95}
$\chi^{(3, 3)}$'ün $(2, 2, 2)$ devir tipindeki değeri için Murnaghan-Nakayama kuralının ağacı. Her ayrıt, büyüklüğü $2$ olan bir sınır şeridini çıkarır ve onun $(-1)^{\operatorname{ht}}$ işaretini taşır. Boş diyagrama giden üç yol $-1$, $-1$ ve $-1$ verir, dolayısıyla değer $-3$'tür.
:::

## Bir n-devirdeki değer

::: proposition prop:ytab-n-cycle (Karakterlerin bir $n$-devirdeki değeri) {lean="none: the proof rests on the Murnaghan-Nakayama rule, which is left to a later pass"}
$c \in S_n$ bir $n$-devir olsun. Bir $k$ için $\lambda = (n - k, 1^k)$ ise $\chi^\lambda(c) = (-1)^k$, değilse $\chi^\lambda(c) = 0$ olur.
:::

::: proof
Şekli $\mu$ olan bir tabloit, ancak her satırı $c$'nin devirlerinin bir birleşimi ise $c$ tarafından sabit bırakılır; dolayısıyla $\mu = (n)$ ise $\xi^\mu(c) = 1$, değilse $0$'dır. @thm:ytab-young-rule gereğince
$$ \sum_\lambda K_{\lambda\mu}\,\chi^\lambda(c) = \xi^\mu(c) \qquad (\mu \vdash n) . $$
Kostka matrisi birim üçgenseldir, dolayısıyla tersinirdir ve bu denklemler $\chi^\lambda(c)$'leri belirler. Demek ki öne sürülen değerlerin bu denklemleri çözdüğünü kontrol etmek yeter. $\mu$'nün $l$ parçası olsun. $(n - k, 1^k)$'nin, içeriği $\mu$ olan ve $K$'nin saydığı bir doldurmasında $1$'ler birinci satırın başını doldurur. Birinci sütunun bunların altındaki kısmında $\{2, \dots, l\}$ kümesinden $k$ farklı sayı artan sırayla bulunur; öteki sayılar birinci satırı artan sırayla doldurur. $k$ sayının her seçimi bir doldurma verir, dolayısıyla $K_{(n - k, 1^k)\mu} = \binom{l - 1}{k}$ olur. O zaman
$$ \sum_k (-1)^k\binom{l - 1}{k} = (1 - 1)^{l - 1} , $$
olur; bu, $l = 1$ ise, yani $\mu = (n)$ ise $1$, değilse $0$'dır.
:::

Örneğin $\chi^{(3, 2)}$, bir $5$-devirde $0$ değerini alır. Kural da aynısını söyler, çünkü $(3, 2)$ bir $2 \times 2$ kare içerir ve bu yüzden büyüklüğü $5$ olan bir sınır şeridi yoktur.

## Tabloyu hesaplama

Program için, $k$ parçalı bir bölüntüyü $k$ tane $\lambda_i + k - i$ sayısının kümesi olarak saklayın. Bu sayılar birbirinden farklıdır ve diyagram onlardan geri elde edilir. Büyüklüğü $r$ olan bir sınır şeridini çıkarmak, bu sayılardan birini $r$ azaltarak, kümede bulunmayan ve en az $0$ olan bir yere indirir. Şeridin yüksekliği, kümenin eski yer ile yeni yer arasında kesin olarak kalan elemanlarının sayısıdır. @exr:ytab-mn-proof bu olguların ispatını ister.

::: algorithm alg:ytab-mn (Murnaghan-Nakayama kuralıyla karakterler)
Girdi: bir $\lambda$ bölüntüsü ve aynı büyüklükte bir $\rho$ devir tipi. Çıktı: $\chi^\lambda$'nın $\rho$ sınıfındaki değeri.

1. $\rho$ boş ise, $\lambda$ boşsa $1$, değilse $0$ döndürün. $\lambda$ ve $\rho$ için değer bellekteyse onu döndürün.
2. $\lambda$'nın kümesindeki, $b - \rho_1 \ge 0$ olan ve $b - \rho_1$'i kümede bulunmayan her $b$ sayısı için: $b$'nin yerine $b - \rho_1$ koyun, yüksekliği sayın ve yeni diyagramın $(\rho_2, \dots)$'deki işaretli değerini toplama ekleyin.
3. Toplamı belleğe yazın ve döndürün.
:::

```go file=examples/A8/young/young.go region=mn
r := rho[0]
var chi int64
for i, b := range beta {
    if b-r < 0 || used[b-r] {
        continue
    }
    height := 0
    for _, c := range beta {
        if b-r < c && c < b {
            height++
        }
    }
    nb := append([]int(nil), beta...)
    nb[i] = b - r
    sort.Sort(sort.Reverse(sort.IntSlice(nb)))
    var nu Partition
    for j, c := range nb {
        if p := c - (k - 1 - j); p > 0 {
            nu = append(nu, p)
        }
    }
    term := Char(nu, rho[1:])
    if height%2 == 1 {
        term = -term
    }
    chi += term
}
```

Bellek, ağacın birçok dalının paylaştığı daha küçük diyagramların değerlerini tutar. Test, kuralın bütün $n \le 7$ için @alg:symr-gram-schmidt algoritmasının tablosunu verdiğini kontrol eder; bunların arasında @exr:symr-s6-table alıştırmasındaki $S_6$ tablosu da vardır. Test ayrıca $n \le 9$ için @prop:ytab-n-cycle önermesini kontrol eder.

::: check chk:ytab-mn
1. $(3, 2)$'nin büyüklüğü $2$ olan sınır şeritlerini ve yüksekliklerini bulun.
2. $\chi^{(3, 2)}$'nin $(2, 2, 1)$ devir tipindeki değerini kuralla hesaplayın.
3. @prop:ytab-n-cycle ile $\chi^{(2, 1, 1)}$ ve $\chi^{(2, 2)}$'nin bir $4$-devirdeki değerlerini bulun.
:::
