---
title: Homomorfizmalar
source: content/A4-rings/08-modules/03-modh-homomorphisms.md
source_hash: "cdcc330f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Homomorfizmaların modülü

$M$ ve $N$ birer $R$-modül olsun. $M \to N$ homomorfizmalarının kümesini $\operatorname{Hom}_R(M, N)$ ile gösterin. Vektör uzayları arasındaki doğrusal dönüşümlerde A1, iki dönüşümü toplar ve bir dönüşümü bir skalerle çarpar, böylece bir vektör uzayı elde eder. Aynısı değişmeli bir halka üzerinde de işler.

::: proposition prop:modh-hom-module (Homomorfizmalar bir modül oluşturur)
$\varphi, \psi \in \operatorname{Hom}_R(M, N)$ ve $r \in R$ için $(\varphi + \psi)(m) = \varphi(m) + \psi(m)$ ve $(r\varphi)(m) = r\varphi(m)$ olsun. Bu işlemlerle $\operatorname{Hom}_R(M, N)$ bir $R$-modülüdür.
:::

::: proof
$\varphi + \psi$ toplamının bir homomorfizma olduğu kısa bir kontrolle görülür. $r\varphi$ için kontrol, $R$'nin değişmeli olduğunu kullanır:
$$ (r\varphi)(sm) = r\varphi(sm) = r(s\varphi(m)) = (rs)\varphi(m) = (sr)\varphi(m) = s\big((r\varphi)(m)\big) . $$
Bir modülün aksiyomları $\operatorname{Hom}_R(M, N)$ içinde de geçerlidir, çünkü her $m$ noktasında $N$ içinde geçerlidirler.
:::

::: lean prop:modh-hom-module
:::

::: pitfall pit:modh-noncommutative (Skalerler değişmeli olmalıdır)
Değişmeli olmayan bir halka üzerinde $m \mapsto r\varphi(m)$ bir homomorfizma olmayabilir. $M = \mathbb{R}^2$ üzerinde etki eden $R = M_2(\mathbb{R})$ matris halkasında birim dönüşüm bir homomorfizmadır, ama $r$ her matrisle değişmeli olmadıkça $m \mapsto rm$ bir homomorfizma değildir. Bu yüzden böyle bir halka üzerinde $\operatorname{Hom}_R(M, N)$ yalnızca bir değişmeli gruptur. Bu kitap $R$'yi değişmeli tutar.
:::

$R$'den çıkan bir homomorfizma tek bir değerle belirlenir. $\varphi: R \to M$ bir homomorfizma ise $\varphi(r) = \varphi(r \cdot 1) = r\varphi(1)$ olur. Tersine, her $m \in M$ için $r \mapsto rm$ dönüşümü bir homomorfizmadır. Bu, sonraki önermeyi ispatlar.

::: proposition prop:modh-hom-from-r (Halkadan çıkan dönüşümler)
$\operatorname{Hom}_R(R, M) \to M$, $\varphi \mapsto \varphi(1)$ dönüşümü, $R$-modüllerinin bir izomorfizmasıdır.
:::

::: lean prop:modh-hom-from-r
:::

## Çekirdekler, görüntüler ve koçekirdekler

Bir $\varphi: M \to N$ homomorfizmasının çekirdeği ve görüntüsü alt modüllerdir (@prop:modh-kernel-image). Çekirdek, $\varphi$'nin birebir olmaktan ne kadar uzak olduğunu ölçer. *Koçekirdek* $\operatorname{coker}\varphi = N / \operatorname{im}\varphi$ ise dönüşümün örten olmaktan ne kadar uzak olduğunu ölçer: $\varphi$ ancak ve ancak $\operatorname{coker}\varphi = 0$ ise örtendir.

::: example ex:modh-kernels (Tam sayılar üzerinde çekirdekler ve koçekirdekler)
1. $\mathbb{Z}$ üzerinde $n \geq 1$ ile çarpmanın çekirdeği $0$, görüntüsü $n\mathbb{Z}$ ve koçekirdeği $\mathbb{Z}/n$'dir. Dönüşüm birebirdir ama $n \geq 2$ olduğunda örten değildir.
2. $\mathbb{Z}/12$ üzerinde $4$ ile çarpmanın çekirdeği $\{0, 3, 6, 9\}$, görüntüsü $\{0, 4, 8\}$'dir. Koçekirdek $(\mathbb{Z}/12)/\{0, 4, 8\} \cong \mathbb{Z}/4$'tür. Birinci izomorfizma teoremi mertebeleri eşleştirir: $12 / 4 = 3$.
3. $\begin{pmatrix} 2 & 1 \\ 0 & 3 \end{pmatrix}$ matrisiyle verilen $\varphi: \mathbb{Z}^2 \to \mathbb{Z}^2$ dönüşümü birebirdir, çünkü determinant $6$ sıfır değildir. Görüntüsü @fig:modh-z-module içindeki $N$ alt modülüdür ve koçekirdeği $\mathbb{Z}^2/N \cong \mathbb{Z}/6$'dır (@ex:modh-quotient).
:::

## Devirli gruplar arasındaki homomorfizmalar

$\mathbb{Z}$ üzerinde $\operatorname{Hom}_{\mathbb{Z}}(M, N)$ modülü, doğrusal cebirdekinden çok daha küçük olabilir. Örneğin sıfırdan farklı hiçbir $\mathbb{Z}/n \to \mathbb{Z}$ homomorfizması yoktur: $\mathbb{Z}$ içinde $na = 0$ olan bir $a$ elemanı $0$'dır.

::: proposition prop:modh-hom-cyclic (Devirli gruplar arasındaki dönüşümler)
$m, n \geq 1$ ve $d = \gcd(m, n)$ olsun. O zaman $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/m, \mathbb{Z}/n) \cong \mathbb{Z}/d$ olur. Bu $d$ homomorfizma, $k = 0, 1, \dots, d - 1$ için $\varphi_k(x) = k \tfrac{n}{d} x$ dönüşümleridir.
:::

::: proof
Bir $\varphi: \mathbb{Z}/m \to \mathbb{Z}/n$ homomorfizması $a = \varphi(1)$ ile belirlenir, çünkü $\varphi(x) = x\varphi(1)$. $a$ değeri için $\mathbb{Z}/n$ içinde $ma = \varphi(m \cdot 1) = \varphi(0) = 0$ olmalıdır. Tersine, $\mathbb{Z}/n$ içinde $ma = 0$ ise $x \mapsto xa$ dönüşümü $\mathbb{Z}/m$ üzerinde iyi tanımlıdır: $m$ modülünde $x \equiv x'$ ise $x - x'$, $m$'nin bir katıdır, bu yüzden $xa = x'a$ olur. Böylece $\varphi \mapsto \varphi(1)$, $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/m, \mathbb{Z}/n)$ modülünden $\{a \in \mathbb{Z}/n : ma = 0\}$ alt modülüne bir izomorfizmadır.

$\gcd(m', n') = 1$ olacak biçimde $m = dm'$ ve $n = dn'$ yazın. O zaman ancak ve ancak $n' \mid m'a$ ise, yani Öklid lemması gereğince ancak ve ancak $n' \mid a$ ise $n \mid ma$ olur. Bu yüzden alt modül $\{0, n', 2n', \dots, (d - 1)n'\}$ kümesidir, yani $n'$ ile üretilen devirli alt gruptur. $d$ elemanı vardır, bu yüzden $\mathbb{Z}/d$ ile izomorftur.
:::

::: example ex:modh-hom-z4-z6 (4 modülündeki tam sayılardan 6 modülündeki tam sayılara)
Burada $d = \gcd(4, 6) = 2$ ve $n' = 3$'tür. $\mathbb{Z}/4 \to \mathbb{Z}/6$ için iki homomorfizma vardır: sıfır dönüşümü ve $0, 1, 2, 3$ değerlerini $0, 3, 0, 3$ değerlerine gönderen $\varphi(x) = 3x$. $x \mapsto x$ dönüşümü bir homomorfizma değildir: $4 = 0$ değerini $4 \neq 0$ değerine gönderirdi. @fig:modh-hom-zm-zn içindeki resim iki dönüşümü çiziyor.
:::

::: figure fig:modh-hom-zm-zn {fig=a4-modh-hom-zm-zn width=0.8}
$\mathbb{Z}/4$ grubundan $\mathbb{Z}/6$ grubuna giden iki homomorfizma. Her grubun elemanları bir çember üzerindedir. Solda: sıfır dönüşümü her elemanı $0$'a gönderir. Sağda: $x \mapsto 3x$ dönüşümü $0$ ve $2$'yi $0$'a, $1$ ve $3$'ü $3$'e gönderir.
:::

İspat biraz daha fazlasını verir. $R$'nin bir $I$ ideali ve bir $R$-modül $M$ için, bir $R/I \to M$ homomorfizması $1 + I$ elemanının görüntüsü $a$ ile belirlenir ve $a$, her $r \in I$ için $ra = 0$ olan herhangi bir eleman olabilir. @exr:modh-hom-zm-zn alıştırması bu modüllerden birkaçını hesaplar.

::: check chk:modh-homomorphisms
1. $\mathbb{Z}/12$ grubundan $\mathbb{Z}/18$ grubuna kaç homomorfizma vardır? Bunların $1$'deki değerlerini listeleyin.
2. $\mathbb{Z}/9$ üzerinde $6$ ile çarpmanın çekirdeğini, görüntüsünü ve koçekirdeğini bulun.
3. $\mathbb{Z}/3 \to \mathbb{Z}/6$, $x \mapsto 2x$ dönüşümü bir homomorfizma mıdır? $x \mapsto x$ dönüşümü bir homomorfizma mıdır?
:::
