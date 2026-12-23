---
title: "Modeller"
source: content/G8-riemannian-geometry/10-space-forms/03-scc-models.md
source_hash: "01c29434"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İzometriler ve alt uzaylar

@prop:rmet-models-symmetric gereğince $O(n+1)$ grubu, $A \in O(n)$ olan $x \mapsto Ax + b$ izometrileri ve $O^+(n, 1)$ sırasıyla $S^n$, $\mathbb{R}^n$ ve $\mathbb{H}^n$ üzerinde etki eder ve bir noktadaki her ortonormal tabanı başka her ortonormal tabana götürür. @thm:rgeo-isometry-rigidity gereğince bunlar izometrilerin hepsidir. Burada $O^+(n, 1)$, $\mathbb{R}^{n,1}$'in Lorentz çarpımını ve $\mathbb{H}^n$ kanadını koruyan doğrusal dönüşümlerinin grubudur. $\mathbb{R}^{n+1}$, $\mathbb{R}^n$ ya da $\mathbb{R}^{n,1}$ içinde, eğriliği $1$, $0$ ya da $-1$ olan model uzay için $M$ yazıyoruz.

::: proposition prop:scc-subspaces (Tamamen jeodezik alt uzaylar)
$1 \le m \le n$ olsun. $M$'nin, boyutu $m$ olan tam, bağlantılı ve tamamen jeodezik altmanifoldları şunlardır:

- $U \subseteq \mathbb{R}^{n+1}$ doğrusal ve boyutu $m + 1$ olmak üzere $S^n \cap U$ küreleri;
- $\mathbb{R}^n$'nin, boyutu $m$ olan afin alt uzayları;
- $U \subseteq \mathbb{R}^{n,1}$ doğrusal ve boyutu $m + 1$ olmak üzere boş olmayan $\mathbb{H}^n \cap U$ kümeleri.

Her biri, boyutu $m$ olan modele izometriktir. $p \in M$ ve boyutu $m$ olan bir $T \subseteq T_pM$ alt uzayı için, bunların $p$'den geçen ve teğet uzayı $T$ olan tam olarak bir tanesi vardır.
:::

::: proof
$N = M \cap U$ listenin bir kümesi ve $p \in N$ olsun. $\mathbb{H}^n$ için $U$ alt uzayı zaman benzeri $p$ vektörünü içerir, dolayısıyla çarpım $U^\perp$ üzerinde pozitif tanımlıdır ve $\mathbb{R}^{n,1} = U \oplus U^\perp$'dir. Demek ki $U$ üzerinde $1$, ortogonal yönler üzerinde $-1$ olan bir $s$ doğrusal dönüşümü ($\mathbb{R}^n$ için bir afin dönüşüm) vardır. Çarpımı koruduğu ve $p$'yi sabit bıraktığı için $M$'nin bir izometrisidir. Sabit noktaları $N$'nin noktalarıdır. $U$'nun bir ortonormal tabanı $N$'den, boyutu $m \ge 1$ olan modele bir izometri verir, dolayısıyla $N$ bağlantılıdır. @prop:rgeo-fixed-set gereğince $N$ tamamen jeodezik ve kapalıdır, @prop:hori-submanifold gereğince de tamdır.

Şimdi $N$, boyutu $m$ olan herhangi bir tam, bağlantılı ve tamamen jeodezik altmanifold, $p \in N$ ve $T = T_pN$ olsun. Jeodezikleri $M$'nin jeodezikleridir, dolayısıyla $N$'nin $\exp_p$'si, $\exp_p$'nin $T$'ye kısıtlamasıdır. @thm:hori-hopf-rinow gereğince $N = \exp_p(T)$'dir. Demek ki $N$'yi $p$ ve $T$ belirler. Listenin $U = \mathbb{R}p \oplus T$ ya da $\mathbb{R}^n$ için $U = p + T$ olan kümesinin $p$'si ve $T$'si aynıdır. Demek ki bu küme $N$'dir.
:::

$0$ boyutu noktaları verir. $m = 1$ için, @prop:rgeo-model-geodesics içindeki gibi, büyük çemberleri, düz doğruları ve hiperbolik doğruları elde ederiz. $m = n - 1$ için alt uzaylara *hiperdüzlem* deriz.

## Üçgenler

$\mathrm{cs}_k$, $\mathrm{sn}_k$'nin (@eq:rmet-sn) türevi, yani $\cos \sqrt{k}\,r$, $1$ ve $\cosh \sqrt{-k}\,r$ olsun. O zaman $\mathrm{cs}_k^2 + k\,\mathrm{sn}_k^2 = 1$ ve $\mathrm{cs}_k(r) = 1 - 2k\,\mathrm{sn}_k(\frac{r}{2})^2$'dir. $M_k^2$'deki bir üçgenin, aynı jeodezik doğru üzerinde olmayan üç köşesi vardır ve kenarları en kısa jeodeziklerdir. Demek ki $k > 0$ için her kenar $\pi/\sqrt{k}$'den küçüktür. $a$ kenarı $\alpha$ açısının karşısındadır ve öbürleri de böyledir.

::: proposition prop:scc-cosine (İki kosinüs teoremi)
$M_k^2$'deki her üçgen ve her $k \in \mathbb{R}$ için
$$ \mathrm{sn}_k\big(\tfrac{c}{2}\big)^2 = \mathrm{sn}_k\big(\tfrac{a - b}{2}\big)^2 + \mathrm{sn}_k(a)\,\mathrm{sn}_k(b) \sin^2 \tfrac{\gamma}{2} , $$ {#eq:scc-side-law}
$$ \cos \gamma = -\cos\alpha \cos\beta + \sin\alpha \sin\beta \ \mathrm{cs}_k(c) . $$ {#eq:scc-angle-law}
$k \ne 0$ için birinci teorem $\mathrm{cs}_k(c) = \mathrm{cs}_k(a)\,\mathrm{cs}_k(b) + k\,\mathrm{sn}_k(a)\,\mathrm{sn}_k(b)\cos\gamma$'ya denktir.
:::

::: proof
Denklik $\mathrm{cs}_k(a - b) = \mathrm{cs}_k(a)\,\mathrm{cs}_k(b) + k\,\mathrm{sn}_k(a)\,\mathrm{sn}_k(b)$, $\mathrm{cs}_k(r) = 1 - 2k\,\mathrm{sn}_k(\frac{r}{2})^2$ ve $\cos\gamma = 1 - 2\sin^2\frac{\gamma}{2}$'den gelir.

*Birinci teorem.* $k = 0$ için bu, $c^2 = (a - b)^2 + 4ab\sin^2\frac{\gamma}{2} = a^2 + b^2 - 2ab\cos\gamma$'nın $4$'e bölünmüş hâlidir. $k = 1$ için $p$, açısı $\gamma$ olan köşe ve $u$, $v$ oradaki kenarların yönleri olsun. @eq:rgeo-models gereğince öbür köşeler $\cos a\,p + \sin a\,u$ ve $\cos b\,p + \sin b\,v$'dir. Çarpımları $\cos c = \cos a\cos b + \sin a\sin b\cos\gamma$'dır. $k = -1$ için hiperboloit teoremi aynı biçimde verir (@exr:scc-hyperboloid). Öbür $k$'ler için metriği $1/|k|$ ile çarpın. Uzunluklar $\sqrt{|k|}$'ye bölünür, açılar aynı kalır ve @eq:scc-side-law eşitliğinin her terimi $|k|$'ye bölünür.

*İkinci teorem.* $k = 0$ için $\cos\gamma = -\cos(\alpha + \beta)$ der; $\alpha + \beta + \gamma = \pi$ olduğundan bu doğrudur. $k \ne 0$ olsun ve $a$, $b$, $c$'nin $\mathrm{cs}_k$'leri için $A$, $B$, $C$, $\mathrm{sn}_k$'leri için $s_a$, $s_b$, $s_c$ yazın. Birinci teorem gereğince
$$ \cos\alpha = \frac{A - BC}{k\,s_b s_c} , \qquad \cos\beta = \frac{B - AC}{k\,s_a s_c} , \qquad \cos\gamma = \frac{C - AB}{k\,s_a s_b} . $$
$k\,s_a^2 = 1 - A^2$ olduğundan, $\Delta = 1 - A^2 - B^2 - C^2 + 2ABC$ ile $k^2 s_a^2 s_b^2 \sin^2\gamma = (1 - A^2)(1 - B^2) - (C - AB)^2 = \Delta$ elde ederiz ve bu, üç harfe göre simetriktir. Bir üçgenin açılarının sinüsleri pozitiftir, dolayısıyla $\sin\alpha\sin\beta = \Delta / (k^2 s_a s_b s_c^2)$'dir. İki tarafın açılımı $\Delta C - (A - BC)(B - AC) = (1 - C^2)(C - AB)$ olduğunu gösterir. Dolayısıyla
$$ \sin\alpha\sin\beta\,C - \cos\alpha\cos\beta = \frac{(1 - C^2)(C - AB)}{k^2 s_a s_b s_c^2} = \frac{C - AB}{k\,s_a s_b} = \cos\gamma . $$
:::

Bir programda, $a - b$'li birinci teorem, @eq:chad-half içindeki gibi, küçük üçgenler için de basamaklarını korur. Düzlemde ikinci teorem yalnızca açıların toplamının $\pi$ olduğunu söyler. Birinci teorem aynı zamanda @eq:rtop-half eşitliğidir. Yukarıdaki ispat bu bölümü Bölüm 9'dan bağımsız yapar. $k \ne 0$ için üç açı kenarları belirler, dolayısıyla benzer üçgenler yoktur.

@thm:lgb-angle-sum gereğince bir üçgenin açılarının toplamı $\pi + k \cdot \text{alan}$'dır (@fig:scc-models).

::: figure fig:scc-models {fig=g8-scc-models width=1.0}
$S^2$, $\mathbb{R}^2$ ve $\mathbb{H}^2$'de, alanı $1$ olan üç eşkenar üçgen. Her biri, merkezinden yapılan ve merkezdeki açıların ve merkeze uzaklıkların doğru olduğu izdüşümde çizilmiştir. Açılar $79.1°$, $60°$ ve $40.9°$'dir. Açı toplamı eksi $\pi$; $1$, $0$ ve $-1$'dir: bu, $k$ çarpı alandır.
:::

::: example ex:scc-regular (Düzgün çokgenler)
$M_k^2$'de, $k \ne 0$ ile, $N$ kenarlı düzgün bir çokgenin açısı $\theta$, çevrel yarıçapı $R$, iç yarıçapı $r$ ve kenarı $s$ olsun. Merkez, bir köşe ve bir kenarın orta noktası, açıları $\frac{\pi}{N}$, $\frac{\theta}{2}$ ve $\frac{\pi}{2}$ olan bir üçgen oluşturur. Üç kez @eq:scc-angle-law:
$$ \mathrm{cs}_k(R) = \cot\frac{\pi}{N}\cot\frac{\theta}{2} , \qquad \mathrm{cs}_k(r) = \frac{\cos\frac{\theta}{2}}{\sin\frac{\pi}{N}} , \qquad \mathrm{cs}_k\big(\tfrac{s}{2}\big) = \frac{\cos\frac{\pi}{N}}{\sin\frac{\theta}{2}} . $$ {#eq:scc-regular}
$k = -1$ ve $0 < \theta < \pi - \frac{2\pi}{N}$ olsun. O zaman $\cot\frac{\pi}{N}\cot\frac{\theta}{2} > 1$'dir, dolayısıyla $\cosh R$'si bu değer olan bir $R$ vardır. Bir noktaya $R$ uzaklığında, eşit adımlı yönlerde $N$ nokta alın. Bunlar düzgün bir çokgen oluşturur ve aynı formül gereğince açısı $\theta$'dır. $N = 8$ ve $\theta = \frac{\pi}{4}$ için $\cosh R = (1 + \sqrt{2})^2$ elde ederiz, dolayısıyla $R = 2.44845$'tir. Ayrıca $\cosh r = \cosh\frac{s}{2} = 1 + \sqrt{2}$'dir, dolayısıyla $s = 2r = 3.05714$'tür. @thm:lgb-angle-sum gereğince alan $6\pi - 8 \cdot \frac{\pi}{4} = 4\pi$'dir.
:::

::: check chk:scc-models
1. $\mathbb{H}^3$'ün kaç hiperdüzlemi verilen bir hiperbolik doğruyu içerir?
2. $k = 1$ için birinci teoremde $\gamma = \frac{\pi}{2}$ koyun. Hangi formülü elde edersiniz?
3. $\mathbb{H}^2$'deki bir eşkenar üçgenin açıları $\frac{\pi}{4}$'tür. Kenarının $\cosh$'unu bulun.
:::
