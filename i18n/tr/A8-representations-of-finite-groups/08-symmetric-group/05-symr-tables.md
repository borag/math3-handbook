---
title: "Permütasyon karakterlerinden tablolar"
source: content/A8-representations-of-finite-groups/08-symmetric-group/05-symr-tables.md
source_hash: "4d2c06c0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:symr-characters kısmının teoremi indirgenemez karakterleri adlandırır, ama henüz hesaplamaz. Bu kısım, $\xi^\lambda$'nın, $\chi^\lambda$ ile baskınlık sıralamasında daha yukarıda olan bölüntülerin karakterlerinin toplamı olduğunu gösterir. Sonra Gram-Schmidt yöntemi tabloyu bulur.

::: proposition prop:symr-triangular (Permütasyon karakterleri üçgenseldir) {lean="none: the proof needs the inner products of the Young permutation characters and the construction of the characters chi^lambda, which is long and left to a later pass"}
$\lambda$, $n$'nin bir bölüntüsü olsun. O zaman
$$ \xi^\lambda = \chi^\lambda + \sum_{\mu \triangleright \lambda} m_{\lambda\mu}\chi^\mu $$
olur; burada $m_{\lambda\mu} \ge 0$'lar tam sayılardır.
:::

::: proof
$\chi^\mu$, $\xi^\lambda$'nın bir bileşeni olsun. $\varepsilon\xi^{\mu'}$'nün de bir bileşenidir, dolayısıyla $\langle \xi^\lambda, \varepsilon\xi^{\mu'} \rangle \ge 1$ ve @thm:symr-unique-common gereğince $\mu \trianglerighteq \lambda$ olur. Aynı teorem gereğince $\chi^\lambda$ bileşeni bir kez geçer.
:::

$S_4$ için katlılıklar $\xi^{(3, 1)} = \chi^{(4)} + \chi^{(3, 1)}$, $\xi^{(2, 2)} = \chi^{(4)} + \chi^{(3, 1)} + \chi^{(2, 2)}$ ve $\xi^{(2, 1, 1)} = \chi^{(4)} + 2\chi^{(3, 1)} + \chi^{(2, 2)} + \chi^{(2, 1, 1)}$ verir. Bölüm 9, $m_{\lambda\mu}$'leri diyagramın doldurmalarıyla sayar.

## Permütasyon karakterlerinin iç çarpımları

$\langle \xi^\lambda, \xi^\mu \rangle$ iç çarpımları @lem:symr-double-cosets lemmasından çıkar.

::: proposition prop:symr-gram (Permütasyon karakterlerinin iç çarpımları) {lean="none: the proof needs the inner products of the Young permutation characters and the construction of the characters chi^lambda, which is long and left to a later pass"}
$\lambda$ ve $\mu$, $n$'nin bölüntüleri olsun. O zaman $\langle \xi^\lambda, \xi^\mu \rangle$, satır toplamları $\lambda_1, \lambda_2, \dots$ ve sütun toplamları $\mu_1, \mu_2, \dots$ olan, negatif olmayan tam sayılardan oluşan matrislerin sayısıdır.
:::

::: proof
$H = S_\lambda$, $K = S_\mu$ ve $\psi = \varphi = 1$ ile @cor:mck-intertwining gereğince iç çarpım, $K \backslash S_n / H$ üzerinden $\sum_s \langle 1, 1 \rangle_{K_s}$'dir. Her terim $1$'dir, dolayısıyla bu, çift yan kümelerin sayısıdır. @lem:symr-double-cosets gereğince bu, matrislerin sayısıdır.
:::

Örneğin $\langle \xi^{(3, 2)}, \xi^{(3, 2)} \rangle = 3$'tür; sayılan matrisler, satırları $(3, 0), (0, 2)$ olan, satırları $(2, 1), (1, 1)$ olan ve satırları $(1, 2), (2, 0)$ olan matrislerdir. @fig:symr-gram $n = 5$ için bütün iç çarpımları gösterir. $\xi^{(1^5)}$ düzenli karakter olduğundan son satır $\langle \xi^{(1^5)}, \xi^\mu \rangle = \xi^\mu(1)$'dir.

::: figure fig:symr-gram {fig=a8-symr-gram width=0.95}
$5$'in yedi bölüntüsü için, $(5), (4, 1), \dots, (1^5)$ sırasıyla, $\langle \xi^\lambda, \xi^\mu \rangle$ iç çarpımlarının matrisi. Her eleman, satır toplamları $\lambda$ ve sütun toplamları $\mu$ olan, negatif olmayan tam sayılardan oluşan matrisleri sayar. Matris simetriktir ve elemanları sol üstteki $1$'den sağ alttaki $120$'ye doğru büyür.
:::

## Gram-Schmidt yöntemi

$n$'nin bölüntülerini azalan sözlük sırasında listeleyin. @sec:symr-dominance kısmı gereğince $\mu \triangleright \lambda$ ise $\mu$, $\lambda$'dan önce gelir. @prop:symr-triangular gereğince $\xi^\lambda - \chi^\lambda$, $\lambda$'dan önceki $\mu$'ler için $\chi^\mu$'lerin bir bileşimidir ve $\chi^\lambda$ bunların hepsine ortogonaldir. Demek ki
$$ \chi^\lambda = \xi^\lambda - \sum_{\mu \text{, şundan önce: } \lambda}\langle \xi^\lambda, \chi^\mu \rangle\chi^\mu . $$ {#eq:symr-gram-schmidt}
Bu, $\xi^\lambda$'lara bu sırayla uygulanan Gram-Schmidt yöntemidir; yalnızca hiçbir adımda bir norma bölünmez. @thm:symr-irreducibles gereğince her yeni vektörün normu $1$'dir.

::: algorithm alg:symr-gram-schmidt (Gram-Schmidt yöntemiyle $S_n$'nin karakterleri)
Girdi: bir $n \ge 1$ tam sayısı. Çıktı: $S_n$'nin sınıfları üzerinde $\chi^\lambda$ karakterleri.

1. Sınıfları ve $n$'nin bölüntülerini @alg:symr-classes ile listeleyin.
2. Azalan sözlük sırasındaki her $\lambda$ bölüntüsü için, sınıflar üzerinde $\xi^\lambda$'yı @alg:symr-young-character ile hesaplayın.
3. Ondan, şimdiye kadar bulunan her $\chi^\mu$ için, @sec:symr-opening kısmının iç çarpımıyla $\langle \xi^\lambda, \chi^\mu \rangle\chi^\mu$'yü çıkarın. Sonuç $\chi^\lambda$'dır.
:::

```go file=examples/A8/symmetric/symmetric.go region=gram-schmidt
var chi [][]*big.Rat
for _, lam := range parts {
    v := YoungChar(cl, lam)
    for _, w := range chi {
        a := Inner(cl, v, w)
        for c := range v {
            v[c].Sub(v[c], new(big.Rat).Mul(a, w[c]))
        }
    }
    chi = append(chi, v)
}
```

Paket kesin kesirlerle çalışır. Testleri, $n \le 7$ için sonucun ortonormal olduğunu, değerlerinin tam sayı olduğunu, $\chi^{\lambda'} = \varepsilon\chi^\lambda$ eşitliğini sağladığını ve derecelerin karelerinin toplamının $n!$ olduğunu kontrol eder.

## S_5'in tablosu

Büyüklükleri $1, 10, 15, 20, 20, 30, 24$ olan $1$, $(1\ 2)$, $(1\ 2)(3\ 4)$, $(1\ 2\ 3)$, $(1\ 2\ 3)(4\ 5)$, $(1\ 2\ 3\ 4)$ ve $(1\ 2\ 3\ 4\ 5)$ sınıflarını alın. Devirleri satırlara koyma yollarını saymak şunları verir:
$$ \xi^{(4, 1)} = 5, 3, 1, 2, 0, 1, 0, \qquad \xi^{(3, 2)} = 10, 4, 2, 1, 1, 0, 0, \qquad \xi^{(3, 1, 1)} = 20, 6, 0, 2, 0, 0, 0 . $$
Önce $\chi^{(5)} = \xi^{(5)} = 1$'dir. Sonra $\langle \xi^{(4, 1)}, 1 \rangle = 1$'dir, dolayısıyla $\chi^{(4, 1)} = 4, 2, 0, 1, -1, 0, -1$ olur. Ardından $\xi^{(3, 2)}$'nin $\chi^{(5)}$ ve $\chi^{(4, 1)}$ ile iç çarpımları $1$ ve $1$'dir, dolayısıyla
$$ \chi^{(3, 2)} = \xi^{(3, 2)} - \xi^{(4, 1)} = 5, 1, 1, -1, 1, -1, 0 . $$
$\xi^{(3, 1, 1)}$ karakterinin şimdiye kadarki üç karakterle iç çarpımları $1$, $2$ ve $1$'dir, dolayısıyla
$$ \chi^{(3, 1, 1)} = 6, 0, -2, 0, 0, 0, 1 . $$
Öteki üç satır, @prop:symr-conjugate gereğince $\varepsilon\chi^{(3, 2)}$, $\varepsilon\chi^{(4, 1)}$ ve $\varepsilon$'dur. @fig:symr-s5-table bütün tabloyu gösterir. Dereceler $1, 4, 5, 6, 5, 4, 1$'dir ve $1 + 16 + 25 + 36 + 25 + 16 + 1 = 120$ olur.

::: figure fig:symr-s5-table {fig=a8-symr-s5-table width=0.95}
$S_5$'in karakter tablosu; her bölüntü için bir satır, her sınıf için bir sütun vardır ve $1$'in sınıfı ilk sıradadır. Pozitif elemanlar bir renkle, negatif elemanlar başka bir renkle boyanmıştır; daha büyük değerlerin tonu daha koyudur. $\lambda$ ve $\lambda'$ satırları, tek permütasyonların üç sütunundaki işaretlerle ayrılır; $(3, 1, 1)$ satırı orada $0$'dır.
:::

$\chi^{(3, 1, 1)}$ satırının $A_5$'e kısıtlaması, derecesi $3$ olan iki karakterin toplamıdır (@cor:mck-index-two) ve $\chi^{(3, 1, 1)}$, @prop:chor-sym-alt önermesinin formülü gereğince $\chi^{(4, 1)}$'in dış karesidir.

::: corollary cor:symr-rational ($S_n$'nin karakterleri tam sayılardır) {lean="none: the proof needs the action of a Galois group on the values of characters, which is long and left to a later pass"}
$S_n$'nin her karakteri tam sayı değerler alır.
:::

::: proof
@prop:symr-triangular gereğince, bölüntüler azalan sözlük sırasında olmak üzere $\langle \xi^\lambda, \chi^\mu \rangle$ katlılıklarının matrisi, elemanları tam sayı ve köşegen elemanları $1$ olan bir alt üçgensel matristir. Tersi yine bu biçimdedir. Demek ki her $\chi^\lambda$, $\xi^\mu$'lerin tam sayı katsayılı bir bileşimidir. $\xi^\mu$'ler sabit kalan tabloitleri sayar, dolayısıyla tam sayı değerler alır; $\chi^\lambda$'lar da öyledir. Her karakter indirgenemez karakterlerin bir toplamıdır.
:::

::: check chk:symr-tables
1. Satır toplamları $(2, 2)$ ve sütun toplamları $(2, 1, 1)$ olan, negatif olmayan tam sayılardan oluşan bütün matrisleri bulun ve $\langle \xi^{(2, 2)}, \xi^{(2, 1, 1)} \rangle$ ile karşılaştırın.
2. Yukarıdaki değerlerden $\langle \xi^{(3, 1, 1)}, \chi^{(4, 1)} \rangle$'i hesaplayın.
3. $\chi^{(2, 2, 1)}$'in $(1\ 2)$'deki değerini Gram-Schmidt yöntemini kullanmadan bulun.
:::
