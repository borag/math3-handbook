---
title: "Bileşik cisimler"
source: content/T2-algebraic-number-theory/02-norm-trace-discriminant/08-nrmd-composite.md
source_hash: "9913cdc0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$K$ ve $L$, $\mathbb{C}$ içinde, tam sayılarını bildiğimiz sayı cisimleri olsun. Bu kısım, iki diskriminantın ortak çarpanı olmadığı durumda $KL$ [[compositum|bileşik cisminin]] tam sayılarını bulur.

## Teorem

$x_1, \dots, x_k$ ve $w_1, \dots, w_l$, $K$'nin ve $L$'nin tam tabanları ise $x_iw_j$ çarpımları $KL$'yi $\mathbb{Q}$ üzerinde gerer. Bunlar ancak ve ancak $[KL : \mathbb{Q}] = kl$ ise bir tabandır. Bunlar tam sayılardır, ama $\mathcal{O}_{KL}$'nin tamamını germeleri gerekmez.

::: theorem thm:nrmd-composite (Bir bileşik cismin tam sayıları) {lean="none: this library has the discriminant formula only up to sign, and not the integral basis of products"}
$K$ ve $L$, dereceleri $k$ ve $l$ olan, $[KL : \mathbb{Q}] = kl$ ve $\gcd(d_K, d_L) = 1$ koşullarını sağlayan sayı cisimleri olsun. $x_1, \dots, x_k$, $K$'nin bir tam tabanı, $w_1, \dots, w_l$ de $L$'nin bir tam tabanı olsun. O zaman $kl$ tane $x_iw_j$ çarpımı $KL$'nin bir tam tabanıdır ve şu geçerlidir:
$$ d_{KL} = d_K^{\,l}\, d_L^{\,k} . $$ {#eq:nrmd-composite}
:::

::: proof
$z \in \mathcal{O}_{KL}$ olsun. Çarpımlar $KL$'nin $\mathbb{Q}$ üzerinde bir tabanıdır, dolayısıyla $c_{ij}$ ve $r \ge 1$ tam sayılarıyla şu geçerlidir:
$$ z = \sum_{i,j} \frac{c_{ij}}{r}\, x_iw_j $$
$r$'nin ve bütün $c_{ij}$'lerin $1$'den büyük ortak çarpanı olmadığını varsayabiliriz. $r = 1$ olduğunu göstermeliyiz ve bunun için $r$'nin $d_K$'yi ve $d_L$'yi böldüğünü gösteririz.

*Gömmeler.* $KL$'nin $\mathbb{C}$'nin içine bir gömmesi, $K$'ye ve $L$'ye kısıtlamalarıyla belirlenir. $KL$'nin $kl$ gömmesi vardır ve $K$'nin bir gömmesi ile $L$'nin bir gömmesinden oluşan $kl$ çift vardır (@prop:nfld-embeddings). Demek ki her çift, $KL$'nin tek bir gömmesinden gelir. Özel olarak, $\sigma_1, \dots, \sigma_k$, $K$'nin gömmeleri olsun ve $\tau_h$, $KL$'nin, $K$ üzerinde $\sigma_h$ olan ve $L$'nin her elemanını sabit bırakan gömmesi olsun.

*Bir doğrusal sistem.* $y_i = \sum_j \frac{c_{ij}}{r}w_j \in L$ koyun; böylece $z = \sum_i y_ix_i$ olur. $\tau_1, \dots, \tau_k$'yi uygular ve $k$ denklem elde ederiz:
$$ \tau_h(z) = \sum_{i=1}^{k} \tau_h(x_i)\, y_i , \qquad h = 1, \dots, k . $$
$D = \det(\tau_h(x_i)) = \det(\sigma_h(x_i))$ olsun. @prop:nrmd-square gereğince $D^2 = \operatorname{disc}(x_1, \dots, x_k) = d_K \ne 0$ olur. Cramer kuralı gereğince $D y_i = D_i$'dir; burada $D_i$, $i$ sütununun yerini $\tau_h(z)$ sayılarının aldığı matrisin determinantıdır. Bütün $\tau_h(x_i)$ ve $\tau_h(z)$ elemanları cebirsel tam sayılardır, dolayısıyla $D$ ve $D_i$ de cebirsel tam sayılardır. Bu yüzden
$$ d_K\, y_i = D^2y_i = D\,D_i $$
bir cebirsel tam sayıdır ve $L$'nin içindedir. Demek ki $d_Ky_i = \sum_j \frac{d_Kc_{ij}}{r}w_j$, $\mathcal{O}_L$'nin içindedir. $w_1, \dots, w_l$ bir tam taban olduğundan bütün $d_Kc_{ij}/r$ sayıları tam sayılardır.

*Son.* Demek ki $r$, bütün $i$ ve $j$'ler için $d_Kc_{ij}$'yi böler ve $r$, $d_Kr$'yi de böler. $r$'nin ve bütün $c_{ij}$'lerin ortak böleni $1$'dir, dolayısıyla $r$, $d_K$'yi böler. $K$ ile $L$ yer değiştirdiğinde varsayımlar aynıdır, dolayısıyla $r$, $d_L$'yi de böler. Bu yüzden $r = 1$'dir ve çarpımlar bir tam tabandır.

*Diskriminant.* $\rho_1, \dots, \rho_l$, $L$'nin gömmeleri olsun. $x, x' \in K$ ve $w, w' \in L$ için bütün çiftler üzerinden toplam şunu verir:
$$ \operatorname{Tr}_{KL/\mathbb{Q}}(xw \cdot x'w') = \sum_{h,g} \sigma_h(xx')\,\rho_g(ww') = \operatorname{Tr}_{K/\mathbb{Q}}(xx')\operatorname{Tr}_{L/\mathbb{Q}}(ww') . $$
Demek ki çarpımların izler matrisi, büyüklükleri $k$ ve $l$ olan iki $A$ ve $B$ izler matrisinin $A \otimes B$ [[kronecker-product|Kronecker çarpımıdır]]. $A \otimes B = (A \otimes I_l)(I_k \otimes B)$ olur. İkinci çarpan, $k$ tane $B$ bloğu olan bir blok köşegen matristir. Birincisi, satırların ve sütunların sırası aynı biçimde değiştirildikten sonra, $l$ tane $A$ bloğu olan bir blok köşegen matristir. Demek ki determinant $\det(A)^l\det(B)^k = d_K^{\,l}d_L^{\,k}$'dir. Bu, @eq:nrmd-composite eşitliğidir.
:::

İspatın son parçası $\gcd(d_K, d_L) = 1$ koşulunu kullanmadı. Demek ki $[KL : \mathbb{Q}] = kl$ olduğunda çarpımların diskriminantı her zaman $d_K^{\,l}d_L^{\,k}$'dir ve $d_{KL}$, bunun bir kareye bölünmesiyle elde edilir. Orta parça da daha fazlasını verir: $r$ sayısı her zaman $\gcd(d_K, d_L)$'yi böler.

::: example ex:nrmd-i-sqrt5 (i'nin ve 5'in karekökünün cismi)
$K = \mathbb{Q}(i)$ ve $L = \mathbb{Q}(\sqrt5)$ olsun; $d_K = -4$ ve $d_L = 5$'tir. $KL$'nin derecesi $4$'tür, çünkü $i$, gerçek $L$ cisminin içinde değildir. Demek ki $\omega = \frac{1 + \sqrt5}{2}$ olmak üzere $1, i, \omega, i\omega$, $\mathbb{Q}(i, \sqrt5)$'in bir tam tabanıdır ve şu geçerlidir:
$$ d_{KL} = (-4)^2 \cdot 5^2 = 400 . $$
Cismin üçüncü bir kuadratik alt cismi vardır: diskriminantı $-20$ olan $\mathbb{Q}(\sqrt{-5})$. Üç kuadratik diskriminantın çarpımı yine $(-4) \cdot 5 \cdot (-20) = 400$'dür. Diyagram @fig:nrmd-composite içindedir.
:::

::: figure fig:nrmd-composite {fig=t2-nrmd-composite width=0.62}
$\mathbb{Q}(i, \sqrt5)$ cismi, onun üç kuadratik alt cismi ve bunların diskriminantları. $-4$ ve $5$ diskriminantlarının ortak çarpanı yoktur ve teorem bu ikisini kullanır.
:::

## Diskriminantların ortak bir çarpanı olduğunda

Bir **bikuadratik cisim** (biquadratic field), $d, e \in \mathbb{Z}$ olmak üzere, derecesi $4$ olan bir $\mathbb{Q}(\sqrt d, \sqrt e)$ sayı cismidir. Tam üç kuadratik alt cismi vardır: $\mathbb{Q}(\sqrt d)$, $\mathbb{Q}(\sqrt e)$ ve $\mathbb{Q}(\sqrt{de})$. İspat, A5, @prop:ftgt-v4 içinde $\mathbb{Q}(\sqrt2, \sqrt3)$ için verilen ispattır.

::: example ex:nrmd-sqrt2-sqrt3 (2'nin ve 3'ün kareköklerinin cismi)
$M = \mathbb{Q}(\sqrt2, \sqrt3)$ olsun. $\mathbb{Q}(\sqrt2)$ ve $\mathbb{Q}(\sqrt3)$'ün diskriminantları $8$ ve $12$'dir; ortak çarpanları $4$'tür. Teorem uygulanamaz ve $1, \sqrt2, \sqrt3, \sqrt6$ çarpımları bir tam taban değildir. Şu sayı,
$$ \beta = \frac{\sqrt2 + \sqrt6}{2} , \qquad \beta^2 = \frac{8 + 4\sqrt3}{4} = 2 + \sqrt3 , $$
$(x^2 - 2)^2 - 3 = x^4 - 4x^2 + 1$'in bir köküdür, dolayısıyla bir tam sayıdır. Çarpımların diskriminantı $8^2 \cdot 12^2 = 9216$'dır. $\sqrt6$'nın yerinde $\beta$ varken $9216/4 = 2304$'tür. @exr:nrmd-biquadratic, $1, \sqrt2, \sqrt3, \beta$'nın bir tam taban olduğunu gösterir, dolayısıyla $d_M = 2304$'tür.

Üçüncü alt cisim, diskriminantı $24$ olan $\mathbb{Q}(\sqrt6)$'dır ve $8 \cdot 12 \cdot 24 = 2304$'tür. Demek ki burada da $d_M$, üç kuadratik diskriminantın çarpımıdır.
:::

::: pitfall pit:nrmd-linearly-disjoint (Derece kontrol edilmelidir)
$[KL : \mathbb{Q}] = kl$ koşulu varsayımın bir parçasıdır. $K = L = \mathbb{Q}(\sqrt5)$ için $1$ ve $\omega$'nın dört çarpımı doğrusal bağımlıdır ve bir diskriminant yoktur. $K$, $L$ cisimlerinden biri $\mathbb{Q}$'nun bir Galois genişlemesi olduğunda koşul, $K \cap L = \mathbb{Q}$ ile aynıdır (A5, @prop:ftgt-compositum).
:::

Bir $F \subseteq K$ kulesi için, $d_K$'nin $d_F^{[K : F]}$ ile bölünebildiği daha genel bir formül vardır. Bu formül bir idealin normunu gerektirir ve Bölüm 4 onu ispatlar. Onu örnekte görebiliriz: $400 = (-4)^2 \cdot 25$, $400 = 5^2 \cdot 16$ ve $400 = (-20)^2 \cdot 1$.

::: check chk:nrmd-composite
1. $\mathbb{Q}(\sqrt5, \sqrt{13})$'ün bir tam tabanını ve diskriminantını bulun.
2. $\mathbb{Q}(\sqrt[3]{2}, \sqrt5)$'in diskriminantını bulun.
3. Teorem $\mathbb{Q}(i, \sqrt3)$'ün tam sayılarını $\mathbb{Q}(i)$ ve $\mathbb{Q}(\sqrt3)$'ten neden vermez? Bunu hangi iki alt cisim yapar?
:::
