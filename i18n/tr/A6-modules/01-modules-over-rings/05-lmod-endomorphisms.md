---
title: Endomorfizma halkaları
source: content/A6-modules/01-modules-over-rings/05-lmod-endomorphisms.md
source_hash: "0a426ee5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir modülden kendisine giden homomorfizmalar toplanabilir ve bileşkesi alınabilir, bu yüzden bir halka oluştururlar. Bu halka bölümün en yararlı aracıdır. Halkayı matris halkasına dönüştürür, bir modülün direkt toplam terimlerini bulur ve bir modülün ne kadar simetriye sahip olduğunu ölçer.

## Endomorfizma halkası

::: definition def:lmod-endomorphism-ring (Endomorfizma halkası)
$M$ bir sol $R$-modül olsun. $(\varphi + \psi)(m) = \varphi(m) + \psi(m)$ toplamı ve $\varphi\psi = \varphi \circ \psi$ çarpımıyla birlikte $\operatorname{Hom}_R(M, M)$ kümesine $M$'nin **endomorfizma halkası** (endomorphism ring) denir ve $\operatorname{End}_R(M)$ ile gösterilir.
:::

::: lean def:lmod-endomorphism-ring
:::

İki homomorfizmanın bileşkesi bir homomorfizmadır. Bileşke işlemi birleşmelidir ve toplam üzerine dağılır, bu yüzden $\operatorname{End}_R(M)$, birimi $\mathrm{id}_M$ olan bir halkadır. $M$ modülü, $\varphi \cdot m = \varphi(m)$ ile $\operatorname{End}_R(M)$ üzerinde bir sol modüldür. $\varphi(rm) = r\varphi(m)$ koşulu da iki etkinin birbiriyle değişmeli olduğunu söyler.

$R = k$ ve $M = k^n$ için $\operatorname{End}_k(k^n)$ halkası $M_n(k)$'dir. $R = k[x]$ ve $M$, bir $A$ matrisinin modülü ise bir endomorfizma, $XA = AX$ koşulunu sağlayan bir $X$ matrisidir. Dolayısıyla $\operatorname{End}_{k[x]}(M)$, $A$'nın komütantıdır. @sec:lmod-concrete içinde küçük $A$ matrisleri için komütantın boyutunu saydık. @alg:lmod-commutant ise herhangi bir matris listesinin komütantı için bir taban bulur.

::: algorithm alg:lmod-commutant (Bir matris listesinin komütantı) {lean="none: this library has the linear system, but not the row reduction and the basis"}
Girdi: bir $k$ cismi üzerinde $n \times n$ boyutlu $A_1, \dots, A_s$ matrisleri. Çıktı: $\{X : XA_i = A_iX \text{ şu değerlerin her biri için: } i\}$ kümesinin bir tabanı.

1. $X$'i $n^2$ bilinmeyen elemanla yazın. Her $XA_i - A_iX = 0$ denklemi, bilinmeyenlerde $n^2$ doğrusal denklem verir.
2. Bütün $sn^2$ denklemi tek bir matrise koyun ve bu matrisi indirgenmiş satır basamak biçimine getirin.
3. Her serbest bilinmeyen için sıfır uzayının bir taban vektörünü, $n \times n$ matris olarak yazarak döndürün.
:::

```go file=examples/A6/modules/modules.go region=commutant
var eqs [][]E
for _, a := range mats {
    for i := 0; i < n; i++ {
        for j := 0; j < n; j++ {
            // (XA - AX)_{ij} = sum_k X_{ik} A_{kj} - A_{ik} X_{kj}
            row := make([]E, n*n)
            for t := range row {
                row[t] = f.Zero()
            }
            for k := 0; k < n; k++ {
                row[i*n+k] = f.Add(row[i*n+k], a[k][j])
                row[k*n+j] = f.Add(row[k*n+j], f.Neg(a[i][k]))
            }
            eqs = append(eqs, row)
        }
    }
}
vecs := NullSpace(f, eqs, n*n)
```

Maliyet, $sn^2$ satırlı ve $n^2$ sütunlu bir matriste tek bir Gauss yok etmesidir. Paketin testleri @sec:lmod-concrete içinde bulunan boyutları kontrol eder: boyutu $2$ olan birim matris için $4$, boyutu $2$ olan sıfırdan farklı bir nilpotent $N$ için $2$, $\operatorname{diag}(1, 1, 2)$ için $5$ ve $E_{12}$, $E_{21}$ ikilisi için $1$.

## Halkanın kendi endomorfizmaları

${}_R R$ sol modülü için $\operatorname{End}_R(R)$ nedir? Bir $\varphi$ homomorfizması $a = \varphi(1)$ ile belirlenir, çünkü $\varphi(r) = \varphi(r \cdot 1) = r\varphi(1) = ra$. Yani her endomorfizma bir sağ çarpmadır, $\rho_a : r \mapsto ra$. Her $\rho_a$ da bir homomorfizmadır, çünkü $\rho_a(sr) = sra = s\rho_a(r)$. Şimdi bileşkesini alın: $\rho_a\rho_b(r) = rba = \rho_{ba}(r)$. Sıra tersine döner. @fig:lmod-endomorphism, $R = \mathbb{Z}/6$ durumunu çiziyor.

::: theorem thm:lmod-end-of-r (Halkanın endomorfizmaları)
$R^{\mathrm{op}} \to \operatorname{End}_R({}_R R)$, $a \mapsto \rho_a$ ($\rho_a(r) = ra$) dönüşümü bir halka izomorfizmasıdır.
:::

::: proof
Yukarıdaki paragraf dönüşümün örten olduğunu gösterir. $\rho_a(1) = a$ olduğundan dönüşüm birebirdir. Dönüşüm toplamsaldır ve $\rho_{a * b} = \rho_{ba} = \rho_a\rho_b$ olduğundan $R^{\mathrm{op}}$ halkasından giden bir halka homomorfizmasıdır.
:::

::: lean thm:lmod-end-of-r
:::

::: figure fig:lmod-endomorphism {fig=a6-lmod-endomorphism width=0.9}
$R = \mathbb{Z}/6$ için ${}_R R$'nin endomorfizmaları, 6 noktalı saat üzerinde çizilmiştir. Solda: $r = 5$'in sol etkisi, $1$ ile $5$'in ve $2$ ile $4$'ün yerini değiştirir. Sağda: bir endomorfizma, $1$'in görüntüsü $a$ ile belirlenir ve $a$ ile sağ çarpmadır. Oklar $\rho_2$'yi gösterir. Önce $\rho_a$, sonra $\rho_b$ yapmak, sağdan okunan $ab$ ile sağ çarpmadır. Bu da karşıt halkanın $b * a$ çarpımıdır.
:::

Değişmeli bir halka için $R^{\mathrm{op}} = R$ olur ve teorem $\operatorname{End}_R(R) = R$ olduğunu söyler. A4 bunu @prop:modh-hom-from-r biçiminde kullandı. Aynı akıl yürütme bir serbest modüle uygulanınca matrisler çıkar.

::: theorem thm:lmod-end-free (Serbest bir modülün endomorfizmaları)
$n \geq 1$ için $\operatorname{End}_R(R^n) \cong M_n(R^{\mathrm{op}})$.
:::

::: proof
$e_1, \dots, e_n$ standart taban olsun ve $R^n$ elemanlarını $(r_1, \dots, r_n) = \sum r_i e_i$ satırları olarak yazalım. Bir $\varphi$ endomorfizması, $\varphi(e_i) = \sum_j a_{ij} e_j$ satırlarıyla belirlenir, çünkü $\varphi(\sum r_i e_i) = \sum_i r_i\varphi(e_i)$. Yani $\varphi$, $r \mapsto rA$ dönüşümüdür: $r$ satırı ile $A = (a_{ij})$ matrisinin çarpımı. Her $A \in M_n(R)$ bu biçimde bir endomorfizma verir. $\varphi$ dönüşümü $r \mapsto rA$ ve $\psi$ dönüşümü $r \mapsto rB$ ise $\varphi\psi$ dönüşümü $r \mapsto rBA$ olur. Böylece $\operatorname{End}_R(R^n)$, çarpımı tersine çevrilmiş $M_n(R)$, yani $M_n(R)^{\mathrm{op}}$'dir. Son olarak devrik, $M_n(R)^{\mathrm{op}} \to M_n(R^{\mathrm{op}})$ için bir izomorfizmadır: $(BA)^{\mathsf{T}}$'nin $(i, j)$ elemanı $\sum_k b_{jk}a_{ki} = \sum_k a_{ki} * b_{jk}$'dir. Bu da $A^{\mathsf{T}}$ ile $B^{\mathsf{T}}$'nin $M_n(R^{\mathrm{op}})$ içindeki çarpımının $(i, j)$ elemanıdır.
:::

::: lean thm:lmod-end-free
:::

$n = 1$ için bu, @thm:lmod-end-of-r teoremidir. $R = k$ bir cisim ise tanıdık $\operatorname{End}_k(k^n) \cong M_n(k)$ sonucudur.

## İdempotentler ve direkt toplam terimleri

Bir halkanın $e$ elemanı, $e^2 = e$ ise idempotenttir (A4, @def:rng-idempotent). $\operatorname{End}_R(M)$ içinde idempotentler izdüşümlerdir ve direkt toplam terimlerini bulurlar (@fig:lmod-idempotent-summand).

::: theorem thm:lmod-summands-idempotents (Toplam terimleri ve idempotentler)
$M$ bir sol $R$-modülü olsun.

1. $e \in \operatorname{End}_R(M)$ idempotent ise $M = eM \oplus (1 - e)M$ olur ve $(1 - e)M = \ker e$'dir.
2. $M = N \oplus K$ ise $K$ boyunca $N$ üzerine izdüşüm olan $e$, $\operatorname{End}_R(M)$ içinde $eM = N$ ve $\ker e = K$ olan bir idempotenttir.
3. Bu iki kurulum birbirinin tersidir. Yani $M = N \oplus K$ ayrışımları, $\operatorname{End}_R(M)$'nin idempotentleriyle birebir karşılık gelir.
:::

::: proof
1. $eM$ ve $(1 - e)M$ kümeleri $e$ ve $1 - e$ homomorfizmalarının görüntüleridir, bu yüzden alt modüllerdir. Her $m$, $em + (1 - e)m$ olduğundan $M = eM + (1 - e)M$ olur. $m = ex = (1 - e)y$ ise $m = ex = e^2 x = e(1 - e)y = (e - e^2)y = 0$ olur. Yani toplam direkttir. Son olarak $e(1 - e) = 0$ olduğundan $(1 - e)M \subseteq \ker e$ olur ve $m \in \ker e$ ise $m = (1 - e)m$ olur.
2. $e(n + k) = n$ izdüşümü bir homomorfizmadır ve $n \in N$ için $e(n) = n$ olduğundan $e^2 = e$'dir. Görüntüsü $N$, çekirdeği $K$'dır.
3. $e$'den başlarsak madde 1 $(eM, \ker e)$ ikilisini verir ve $\ker e$ boyunca $eM$ üzerine izdüşüm yine $e$'dir. $(N, K)$'dan başlarsak madde 2 $eM = N$ ve $\ker e = K$ olan $e$'yi verir.
:::

::: lean thm:lmod-summands-idempotents
:::

::: figure fig:lmod-idempotent-summand {fig=a6-lmod-idempotent-summand width=0.85}
$\mathbb{R}^2$ üzerinde etki eden $e = \begin{pmatrix} 1 & 1 \\ 0 & 0 \end{pmatrix}$ idempotenti. Görüntüsü $\mathbb{R}e_1$ doğrusu, çekirdeği $(1, -1)$ ile gerilen doğrudur ve her $m$ vektörü, birinci doğru üzerindeki $em$ ile ikinci doğru üzerindeki $(1 - e)m$'nin toplamıdır.
:::

$R = k$ üzerinde her alt uzay bir direkt toplam terimidir ve çok sayıda idempotent vardır. Diğer modüllerde idempotentler az olabilir ve o zaman modülün toplam terimleri da azdır.

::: example ex:lmod-few-idempotents (Toplam terimi olmayan modüller)
1. $\mathbb{Z}/4$ üzerinde $\mathbb{Z}$-doğrusal her dönüşüm aynı zamanda $\mathbb{Z}/4$-doğrusaldır, çünkü $\mathbb{Z}/4$'ün etkisi $\mathbb{Z}$'nin etkisinden gelir. Bu yüzden @thm:lmod-end-of-r gereğince $\operatorname{End}_\mathbb{Z}(\mathbb{Z}/4) = \operatorname{End}_{\mathbb{Z}/4}(\mathbb{Z}/4) \cong \mathbb{Z}/4$ olur ve tek idempotentleri $0$ ile $1$'dir. Yani $\mathbb{Z}/4$, sıfırdan farklı iki alt modülün direkt toplamı değildir. Aynı biçimde $\operatorname{End}_\mathbb{Z}(\mathbb{Z}/6) \cong \mathbb{Z}/6$ olur. Bu halkanın idempotentleri $0, 1, 3, 4$'tür ve $\mathbb{Z}/6 = 3\mathbb{Z}/6 \oplus 4\mathbb{Z}/6 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/3$ olur.
2. $N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ nilpotent matrisinin $k[x]$-modülünün komütantı $\{aI + bN\}$'dir. İdempotentleri $(aI + bN)^2 = a^2I + 2abN = aI + bN$ koşulunu sağlar, dolayısıyla $a \in \{0, 1\}$ ve $b = 0$ olur. @sec:lmod-concrete içinde üç alt modülünden görüldüğü gibi, modülün $0$ ve kendisi dışında toplam terimi yoktur.
:::

Sıfır olmayan ve $0$ ile kendisi dışında direkt toplam terimi bulunmayan bir modüle ayrışmaz denir. Bölüm 9, sonlu uzunluklu her modülün ayrışmaz modüllerin direkt toplamı olduğunu ve toplam terimlerinin izomorfizma ve sıra farkıyla tek olduğunu gösterir (Krull-Schmidt teoremi). İspatı @thm:lmod-summands-idempotents teoremine dayanır.

## Komütant

Endomorfizma halkası, $M$ üzerinde etki eden ikinci bir halka verir ve iki etki birbiriyle değişmelidir. $k$ üzerinde $n \times n$ matrislerden oluşan bir $S$ kümesi için $S' = \{X : XA = AX \text{ şu değerlerin her biri için: } A \in S\}$ komütantı, $S$'nin $M_n(k)$ içindeki [[centralizer|merkezleyenidir]]. Bu, $k^n$'nin $S$ tarafından üretilen cebir üzerinde bir modül olarak endomorfizma halkasıdır. Kurulumu iki kez uygulamak $S$'yi içeren çift komütant $S''$'yi verir. Bölüm 13, $S$ birimi içeren ve $M_n(k)$ içinde basit bir alt cebir olduğunda $S'' = S$ olduğunu gösterir. @exr:lmod-double-commutant ise $S$'nin basit olmadığı bir durumu hesaplar.

::: check chk:lmod-endomorphisms
1. $\operatorname{End}_\mathbb{Z}(\mathbb{Z}/12)$ halkasını ve idempotentlerini bulun.
2. $\operatorname{End}_{M_2(k)}(M_2(k))$ bir halka olarak nedir?
3. $\operatorname{diag}(1, 1, 2)$ matrisinin komütantının idempotentlerini bulun.
:::
