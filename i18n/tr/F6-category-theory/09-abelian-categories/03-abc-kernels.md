---
title: "Çekirdekler ve koçekirdekler"
source: content/F6-category-theory/09-abelian-categories/03-abc-kernels.md
source_hash: "5056be66"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, sıfır nesnesi olan bir kategoride bir morfizmanın çekirdeğini ve koçekirdeğini evrensel özelliklerle tanımlar. Bir çekirdek, sıfır morfizmasıyla bir eşitleyicidir ve bir monomorfizmadır. Ön toplamsal bir kategoride bir morfizma, ancak ve ancak çekirdeği sıfırsa bir monomorfizmadır. Tam sayı matrisleri için Smith normal biçimi hem çekirdeği hem koçekirdeği hesaplar.

## Tanım

Değişmeli grupların bir $f \colon A \to B$ homomorfizmasının çekirdeği, $k \colon K \to A$ içermesiyle birlikte bir $K$ alt grubudur ve $f \circ k = 0$ olur. $f \circ g = 0$ olan her $g \colon W \to A$ homomorfizması değerlerini $K$'de alır, dolayısıyla tek bir $u \colon W \to K$ için $g = k \circ u$ olur. Bu özellik $k$'yi, izomorfizma farkıyla, elemansız belirler.

::: definition def:abc-kernel (Çekirdek ve koçekirdek)
$\mathcal{C}$ sıfır nesnesi olan bir kategori, $f \colon X \to Y$ de bir morfizma olsun. $f k = 0$ olan bir $k \colon K \to X$ morfizması verilsin; $f g = 0$ olan her $g \colon W \to X$ morfizması için $g = k u$ olan tek bir $u \colon W \to K$ varsa $k$'ye **morfizmanın çekirdeği** (kernel of a morphism) denir; böyle bir $k$, $f$'nin bir çekirdeğidir. $f$'nin bir **koçekirdek**i (cokernel), $c f = 0$ olan bir $c \colon Y \to C$ morfizmasıdır; öyle ki $h f = 0$ olan her $h \colon Y \to V$ için $h = v c$ olan tek bir $v \colon C \to V$ vardır.
:::

::: lean def:abc-kernel
:::

Bir çekirdek için $\ker f \to X$, bir koçekirdek için $Y \to \operatorname{coker} f$ yazarız; bunların nesneleri için de $\ker f$ ve $\operatorname{coker} f$ yazarız. $f$'nin bir çekirdeği, $f$ ile $0 \colon X \to Y$'nin bir [[equalizer|eşitleyicisidir]] (@def:lim-equalizer), çünkü $f g = 0 g$, $f g = 0$ demektir. $\mathsf{Ab}$'de bu @prop:lim-kernel-equalizer önermesidir. Bir koçekirdek, $f$ ile $0$'ın bir [[coequalizer|koeşitleyicisidir]]. Demek ki bir çekirdek, her [[categorical-limit|limit]] gibi, tek bir izomorfizma farkıyla tektir. Bir çekirdek bir monomorfizmadır: $k u = k u'$ ise $g = k u$, $f g = 0$ eşitliğini sağlar ve $u$'nun tekliği $u = u'$ verir. Dual olarak bir koçekirdek bir epimorfizmadır. Dört örnek verelim.

1. *Modüller.* $\mathsf{Ab}$'de ve $\mathsf{Mod}_R$'de $f$'nin çekirdeği $\{x : f(x) = 0\}$ alt modülünün içermesidir, koçekirdeği $B \to B / \operatorname{im} f$ bölüm dönüşümüdür (@def:modh-quotient). $h f = 0$ olan bir $h \colon B \to V$ homomorfizması $\operatorname{im} f$ üzerinde sıfırdır, dolayısıyla bölüm üzerinden tek bir biçimde çarpanlara ayrılır.
2. *Gruplar.* $\mathsf{Grp}$'de $f \colon G \to H$'nin çekirdeği, alışılmış [[group-kernel|çekirdeğin]] içermesidir. Koçekirdek, $N$, $f(G)$'nin [[normal-closure|normal kapanışı]] olmak üzere $H \to H / N$ bölümüdür. $f(G)$'yi aşikâr elemana gönderen bir homomorfizma $N$'yi de ona gönderir. $f(G)$ görüntüsü normal olması gerekmeyen bir alt gruptur, bu yüzden $H/N$ beklenenden küçük olabilir.
3. *Noktalı kümeler.* $\mathsf{Set}_\ast$'da $f \colon (X, x_0) \to (Y, y_0)$'ın çekirdeği, taban noktası $x_0$ olan $f^{-1}(y_0)$ ters görüntüsünün içermesidir. Koçekirdek, $f(X)$'i taban noktasına indiren ve öbür noktaları koruyan $Y \to Y / f(X)$ fonksiyonudur.
4. *Matrisler.* $\mathrm{Mat}_K$'de $A \colon m \to n$, rankı $r$ olan $n \times m$ bir matris olsun. Bir çekirdek, sütunları $A$'nın sıfır uzayının bir tabanını oluşturan $m \times (m - r)$ matristir. Bir koçekirdek, satırları $A^{\mathsf{T}}$'nin sıfır uzayının bir tabanını oluşturan $(n - r) \times n$ bir matristir.

## Çekirdekler ve monomorfizmalar

$\mathsf{Ab}$'de bir homomorfizma, ancak ve ancak çekirdeği $0$ ise birebirdir. İspat çıkarma yapar: $f(x) = f(x')$, $f(x - x') = 0$ verir. Bir kategoride çıkarılacak elemanlar yoktur, ama ön toplamsal bir kategoride morfizmaların farkları vardır.

::: proposition prop:abc-mono-kernel (Monomorfizmalar ve çekirdekler)
$\mathcal{C}$ sıfır nesnesi olan bir kategori ve $f \colon X \to Y$ olsun.

1. $f$ bir [[monomorphism|monomorfizma]] ise $0 \to X$, $f$'nin bir çekirdeğidir.
2. $\mathcal{C}$ ön toplamsal ise şunlar denktir: $f$ bir monomorfizmadır; $f g = 0$ olan her $g$, $0$'dır; $0 \to X$ morfizması $f$'nin bir çekirdeğidir.
:::

::: proof
Madde 1 için $g \colon W \to X$, $f g = 0$ eşitliğini sağlasın. O zaman $f g = f 0$ olur, dolayısıyla $f$ mono olduğundan $g = 0$'dır. Demek ki $g$, $0 \to X$ üzerinden çarpanlara ayrılır ve $W \to 0$ çarpanı tektir. Demek ki $0 \to X$, $f$'nin bir çekirdeğidir.

Madde 2 için, madde 1'deki gibi, birinci ifade ikinciyi verir. İkinciyi varsayalım ve $f g = f g'$ olsun. O zaman bilineerlik gereğince $f (g - g') = f g - f g' = 0$ olur, dolayısıyla $g - g' = 0$ ve $g = g'$ bulunur. Demek ki $f$ monodur. İkinci ve üçüncü ifadeler denktir, çünkü bir $g \colon W \to X$ morfizması ancak ve ancak $g = 0$ ise $0 \to X$ üzerinden çarpanlara ayrılır.
:::

::: lean prop:abc-mono-kernel
:::

Madde 2, ön toplamsal yapı olmadan geçerli değildir. $\mathsf{Set}_\ast$'da $f \colon \{\ast, a, b\} \to \{\ast, c\}$, $\ast$'ı $\ast$'a, $a$ ve $b$'nin ikisini de $c$'ye göndersin. Taban noktasının ters görüntüsü $\{\ast\}$'dır, dolayısıyla $f$'nin çekirdeği $0$'dır. Ama $f$ birebir değildir, dolayısıyla bir monomorfizma değildir. @prop:abc-mono-kernel önermesinin duali, ön toplamsal bir kategoride $f$'nin ancak ve ancak $Y \to 0$, $f$'nin bir koçekirdeği ise bir [[epimorphism|epimorfizma]] olduğunu söyler. $\mathsf{Ab}$'de bu, bir epimorfizmanın örten olduğunu söyler, çünkü $B / \operatorname{im} f = 0$ olur.

## Tam sayı matrislerinin çekirdeklerini hesaplamak

$n \times k$ bir $A$ tam sayı matrisi bir $\mathbb{Z}^k \to \mathbb{Z}^n$ homomorfizmasıdır. $\mathsf{Ab}$'deki çekirdeği $\mathbb{Z}^k$'nin bir alt grubudur ve bu alt grup serbesttir (@thm:snf-submodule-free). Koçekirdeği $\mathbb{Z}^n / A \mathbb{Z}^k$ grubudur. $P A Q = D$ [[smith-normal-form|Smith normal biçimi]] (@thm:snf-smith) ikisini de bulur. Burada $P$ ve $Q$ tersinir tam sayı matrisleridir; $D$'nin köşegen elemanları, hepsi sıfırdan farklı olan $d_1 \mid d_2 \mid \dots \mid d_r$'dir ve başka her yerde sıfır vardır.

::: algorithm alg:abc-kernel (Bir tam sayı matrisinin çekirdeği ve koçekirdeği) {lean="none: Mathlib proves only that a Smith normal form exists and does not compute the two invertible matrices and the diagonal, and the other steps read off this form"}
1. $P$, $Q$ ve $D = P A Q$'yu, rankı $r$ olan Smith normal biçiminde hesaplayın
2. $K$, $Q$'nun $r + 1, \dots, k$ numaralı sütunlarından oluşan $k \times (k - r)$ matris olsun
3. $T$, $d_i > 1$ olan $d_i$'lerin listesi olsun
4. $\ker A$'nın bir tabanı olarak $K$'yi ve $\operatorname{coker} A \cong \mathbb{Z}^{n - r} \oplus \bigoplus_{d \in T} \mathbb{Z}/d$'yi döndürün
:::

Adım 2'deki sütunlar çekirdektedir, çünkü $A Q = P^{-1} D$'dir ve $j > r$ için $D$'nin $j$ numaralı sütunu sıfırdır. Bunlar çekirdeği gerer. $A x = 0$ ise $x = Q y$ yazın; o zaman $D y = P A x = 0$ olur, dolayısıyla $j \le r$ için $y_j = 0$'dır. $Q$ tersinir olduğundan bağımsızdırlar. Koçekirdek için $P$, $A \mathbb{Z}^k = A Q \mathbb{Z}^k$'yi $D \mathbb{Z}^k$ üzerine gönderir, dolayısıyla $\mathbb{Z}^n / A \mathbb{Z}^k \cong \mathbb{Z}^n / D \mathbb{Z}^k$ olur ve bu, adım 4'teki toplamdır. Maliyet, Smith normal biçiminin maliyetidir (@alg:snf-smith). `KernelCokernel` fonksiyonu A4'ün `smith` paketini çağırır.

```go file=examples/F6/abelian/abelian.go region=kernel
s := smith.Smith[*big.Int](smith.Int{}, smith.Ints(a))
k := len(a[0])
var ker [][]*big.Int
for j := s.Rank; j < k; j++ { // A Q e_j = P^{-1} D e_j = 0
    v := make([]*big.Int, k)
    for i := range v {
        v[i] = s.Q[i][j]
    }
    ker = append(ker, v)
}
coker := smith.StructureOf(a) // Z^{n-r} ⊕ Z/d_1 ⊕ ... ⊕ Z/d_r
```

@fig:abc-kernel içindeki resim, algoritmayı $2 \times 3$ bir matris üzerinde çalıştırır.

::: figure fig:abc-kernel {fig=f6-abc-kernel width=0.95}
Satırları $(2, 4, 4)$ ve $(-6, 6, 12)$ olan $A$ tam sayı matrisinin, bir $\mathbb{Z}^3 \to \mathbb{Z}^2$ dönüşümü olarak, Smith normal biçimiyle bulunan çekirdeği ve koçekirdeği. Solda: $P A Q = D$ olan $P$ ve $Q$ tersinir tam sayı matrisleri; $D$'nin köşegen elemanları $2$ ve $6$'dır ve üçüncü sütunu sıfırdır. Sağda: $0 \to \mathbb{Z} \to \mathbb{Z}^3 \to \mathbb{Z}^2 \to \mathbb{Z}/2 \oplus \mathbb{Z}/6 \to 0$ tam dizisi. $Q$'nun üçüncü sütunu $(-2, 4, -3)$ çekirdeği gerer ve $D$'nin köşegeni koçekirdeği verir. Program $P A Q = D$, $\det P = 1$ ve $\det Q = -1$ olduğunu kontrol eder. $A k = 0$ olduğunu, $k$'nin elemanlarının en büyük ortak böleninin $1$ olduğunu ve $\mathbb{Z}^2 / A \mathbb{Z}^3$'ün, $A$'nın $2 \times 2$ minörleri olan $36$, $48$ ve $24$'ün en büyük ortak böleni kadar, yani $12$ sınıfı olduğunu kontrol eder.
:::

$\mathbb{Q}$ üzerinde aynı matrisin rankı $2$ olduğundan çekirdeğinin boyutu $1$, koçekirdeği $0$'dır. $\mathbb{Z}$ üzerinde $\mathbb{Z}/2 \oplus \mathbb{Z}/6$ koçekirdeği, rasyonel hesabın kaçırdığı burulmayı kaydeder. $\mathbb{Z}$ üzerindeki çekirdek, rasyonel çekirdek doğrusu üzerindeki tam sayı noktalarının kümesidir ve $(-2, 4, -3)$ ilkel vektörü tarafından gerilir.

::: check chk:abc-kernels
1. $\mathbb{Z}/12$ üzerinde $4$ ile çarpmanın çekirdeğini ve koçekirdeğini bulun.
2. $\mathsf{Grp}$'de $A_3$ alterne grubunun $S_3$ içindeki içermesinin koçekirdeğini bulun.
3. Bir $\mathbb{Z}^2 \to \mathbb{Z}$ dönüşümü olarak $\left(\begin{smallmatrix} 2 & 4 \end{smallmatrix}\right)$ tam sayı matrisinin çekirdeğini ve koçekirdeğini bulun.
:::
