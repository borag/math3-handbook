---
title: "Çözümler"
source: content/G8-riemannian-geometry/10-space-forms/solutions.md
source_hash: "f5c34713"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:scc-opening
1. Tek bir sınıf, çünkü her öteleme iki köşeyi öbür ikisine götürür. Toplam $4 \cdot 90° = 360°$'dir.
2. Karşıt yüz $36°$ döndürülmüştür. $72°$'lik bir dönme bu farkı bırakır, dolayısıyla beşgen öbür beşgenin üzerine düşmez.
3. Hayır. Eğrilikler $\frac{1}{4}$ ve $1$'dir ve bir yerel izometri eğriliği korur.
:::

::: answer chk:scc-killing-hopf
1. $\exp_p$'nin $B$ yuvarının tamamı üzerinde tanımlı olması için. $\mathbb{R}^2$'deki açık bir disk için $K = 0$'dır. Tam değildir, dolayısıyla $\mathbb{R}^2$'nin böyle bir gruba göre bölüm uzayı değildir.
2. İlk $F$ dönüşümü $-\bar{p}$'de tanımlı değildir.
3. Yalnızca $M_k^n$, yani yarıçapı $1/\sqrt{k}$ olan küre, çünkü $\Gamma \cong \pi_1(M)$ aşikârdır.
:::

::: answer chk:scc-models
1. Sonsuz çoklukta. Doğru, $\dim U = 2$ ile $\mathbb{H}^3 \cap U$'dur ve $U$'yu içeren, boyutu $3$ olan her doğrusal alt uzay bir hiperdüzlem verir.
2. $\cos c = \cos a \cos b$, küre üzerinde Pisagor teoremi.
3. @eq:scc-angle-law gereğince $\cosh c = (\cos\frac{\pi}{4} + \cos^2\frac{\pi}{4})/\sin^2\frac{\pi}{4} = 1 + \sqrt{2}$'dir.
:::

::: answer chk:scc-spherical
1. Yalnızca $S^4$. Boyut çift sayıdır ve $\mathbb{R}P^4$ yönlendirilebilir değildir.
2. Hayır. Dönmenin karesi $x_3$, $x_4$ düzleminde birim dönüşümdür ve $S^3$ üzerinde sabit noktaları vardır, ama $1$ değildir.
3. Hayır. Yalnızca $-1$'in mertebesi $2$ olabilir.
:::

::: answer chk:scc-lens
1. $5 \equiv -3$ olduğundan $L(8, 3) \cong L(8, 5)$'tir. $L(8, 1)$ onlara izometrik değildir, çünkü $8$ modülünde $3 \not\equiv \pm 1$'dir.
2. Dört. $120$ hücre, $120 \cdot 12/2 = 720$ yüz ve $120 \cdot 30/3 = 1200$ ayrıt vardır. $S^3$'ün Euler karakteristiği $0$'dır, dolayısıyla $1200 - 720 + 120 = 600$ köşe vardır. Her hücrenin $20$ köşesi vardır ve $120 \cdot 20/600 = 4$'tür.
3. $Q_8$'in komütatör alt grubu $Q_8$ değil, $\{1, -1\}$'dir. $\rho(Q_8)$ görüntüsü değişmelidir. Demek ki $H_1 = Q_8/\{1, -1\} \cong (\mathbb{Z}/2)^2$'dir.
:::

::: answer chk:scc-bieberbach
1. Bölüm uzayı kompakt değildir, çünkü eksene uzaklık aynı kalır.
2. $h_i$ komütatörlerinin sonlu çoklukta eleman olduğu Adım 1'de ve $(A - 1)^kc$ ile ötelemelerin $0$'a yakınsadığı Adım 3'te. Ayrıca $m$ indeksi için Adım 4'te.
3. $\alpha^2$ ve $\beta$'nın gerdiği $L = \mathbb{Z}^2$; indeksi $2$'dir.
:::

::: answer chk:scc-flat
1. $a = b = 1$'dir ve alan $\frac{1}{2}$'dir.
2. Dikdörtgen kafesler. Nokta $it$'dir; burada $t \ge 1$ kenarların oranıdır.
3. $|v_1| = \frac{1}{2}$ ile $1 = |v_1|^2\operatorname{Im} z$'dir. Dolayısıyla $\operatorname{Im} z = 4$'tür.
:::

::: answer chk:scc-hyperbolic
1. Üçer köşeli iki sınıf. Her birinin toplamı $3 \cdot 120° = 360°$'dir, dolayısıyla koşul sağlanır. Sonuç bir düz simittir.
2. Dört köşenin hepsi aynı sınıftadır ve $4 \cdot 90° = 360°$'dir. Demek ki koşul sağlanır. Kelime yönlendirilebilir değildir ve $\chi = 1 - 2 + 1 = 0$'dır, dolayısıyla yüzey bir Klein şişesidir. $aabbcc$ için altı köşenin hepsi aynı sınıftadır, dolayısıyla açı $60°$ olmalıdır. Böyle bir altıgen $\mathbb{H}^2$'dedir.
3. $\chi = 1 - 6 + 1 = -4$'tür, dolayısıyla cins $3$'tür. Açı $\frac{2\pi}{12} = 30°$'dir.
:::

::: answer chk:scc-computing
1. $\cosh\ell = 7$'dir, dolayısıyla $\ell = 2.63392$'dir.
2. Hayır, çünkü $m = 2$ çift sayıdır.
3. $z = 5 + i$'dir ve $z - 5 = i$, $D$'dedir. Bu, kare kafestir.
:::

## Alıştırmalar

::: solution exr:scc-volume
$\mathrm{vol}(S^3) = 2\pi^2$'dir, dolayısıyla $\mathrm{vol}\,L(p, q) = \frac{2\pi^2}{p}$ ve $\mathrm{vol}(\mathbb{R}P^3) = \pi^2$'dir. @thm:lgp-su2-so3 gereğince $S^3$'ün $\cos\frac{\theta}{2} + \sin\frac{\theta}{2}\,\mathbf{n}$ elemanı $\theta$ dönmesine aittir. $1$'e uzaklığı $\frac{\theta}{2}$, $-1$'e uzaklığı $\pi - \frac{\theta}{2} \ge \frac{\theta}{2}$'dir. Demek ki $K = 1$ ile dönmenin $1$'e uzaklığı $\frac{\theta}{2}$'dir. Bütün uzunluklar iki katına çıkarılmalıdır. Hacim $8\pi^2$ olur ve $K = \frac{1}{4}$'tür.
:::

::: solution exr:scc-area
1. Gauss ve Bonnet teoremi gereğince $K \cdot \text{alan} = 2\pi\chi = 4\pi(1 - g)$'dir. Demek ki alan $K = -1$ için $4\pi(g - 1)$, $K = k$ için $4\pi(g - 1)/|k|$'dir.
2. Bir üçgenin alanı $\pi - \frac{3\pi}{7} = \frac{4\pi}{7}$, yüzeyin alanı $8\pi$'dir. Dolayısıyla $N = 14$'tür. Kontrol: üçgenlerin $21$ ayrıtı ve $14 \cdot 3/14 = 3$ köşesi vardır ve $3 - 21 + 14 = -4 = \chi$'dir.
:::

::: solution exr:scc-seven
$7$ modülünde tersinir elemanların $q \mapsto -q$ ve $q \mapsto q^{-1}$ altındaki sınıfları $\{1, 6\}$ ve $\{2, 5, 4, 3\}$'tür, çünkü $2 \cdot 4 \equiv 1$ ve $3 \cdot 5 \equiv 1$'dir. @prop:scc-lens-isometry gereğince iki farklı uzay vardır: $L(7, 1) \cong L(7, 6)$ ve $L(7, 2) \cong L(7, 3) \cong L(7, 4) \cong L(7, 5)$.
:::

::: solution exr:scc-spherical-triangle
1. $\alpha + \beta \ge \pi$ ise $\gamma > 0$ olduğundan iddia doğrudur. Değilse $\cos c < 1$ ve @eq:scc-angle-law, $\cos\gamma < -\cos\alpha\cos\beta + \sin\alpha\sin\beta = \cos(\pi - \alpha - \beta)$ verir. Kosinüs $[0, \pi]$ üzerinde azalır, dolayısıyla $\gamma > \pi - \alpha - \beta$'dır.
2. @thm:lgb-girard gereğince alan $3 \cdot \frac{2\pi}{3} - \pi = \pi$'dir. Böyle dört üçgen, alanı $4\pi$ olan küreyi doldurur. Bunlar, merkezinden küreye izdüşürülen bir dörtyüzlünün yüzleridir. Kenar için $\cos c = (-\frac{1}{2} + \frac{1}{4})/\frac{3}{4} = -\frac{1}{3}$'tür, dolayısıyla $c = 1.91063$, yani $109.47°$'dir.
:::

::: solution exr:scc-hyperboloid
$p \in \mathbb{H}^2$, açısı $\gamma$ olan köşe ve $u$, $v$, $p$'de kenarlar boyunca birim vektörler olsun. @eq:rgeo-models gereğince öbür köşeler $x = \cosh a\,p + \sinh a\,u$ ve $y = \cosh b\,p + \sinh b\,v$'dir. Bir jeodeziğin iki $x$ ve $y = \cosh t\,x + \sinh t\,w$ noktası için $\langle x, y \rangle = -\cosh t$'dir. Dolayısıyla $\cosh c = -\langle x, y \rangle$'dir. $\langle p, p \rangle = -1$, $\langle p, u \rangle = \langle p, v \rangle = 0$ ve $\langle u, v \rangle = \cos\gamma = 1 - 2\sin^2\frac{\gamma}{2}$ ile şunu elde ederiz:
$$ \cosh c = \cosh a\cosh b - \sinh a\sinh b\cos\gamma = \cosh(a - b) + 2\sinh a\sinh b\sin^2\tfrac{\gamma}{2} . $$
İki tarafta da $\cosh t = 1 + 2\sinh^2\frac{t}{2}$ koyun, $1$ çıkarın ve $2$'ye bölün.
:::

::: solution exr:scc-orientable
$n$ tek sayı ve $\det A = -1$ ile $A \in O(n+1)$ olsun. $n + 1$ çift sayı olduğundan
$$ \det(A - 1) = \det A\,\det(1 - A^T) = -\det(1 - A) = -\det(A - 1) . $$
Dolayısıyla $\det(A - 1) = 0$'dır ve $A$'nın $S^n$ üzerinde bir sabit noktası vardır. Demek ki $\Gamma$ böyle bir $A$ içermez ve $\Gamma \subset SO(n+1)$'dir. $\Gamma$'nın elemanları $S^n$'nin yönünü korur, dolayısıyla $S^n/\Gamma$'nın bir yönlendirmesi vardır. Bu, $K = 1$ için @thm:svar-synge teoreminin 2\. maddesidir.
:::

::: solution exr:scc-rpn
Her $A \in O(n+1)$, $-1$ ile değişmelidir, dolayısıyla $\mathbb{R}P^n$'nin bir izometrisini indükler. Bu, $O(n+1)$'den izometri grubuna bir homomorfizma verir. Örtendir, çünkü @thm:scc-killing-hopf ispatı gereğince bölüm uzayının her izometrisi $S^n$'nin bir izometrisine yükselir. $A$ birim dönüşümü indüklesin. O zaman her $x \in S^n$ için $Ax = \pm x$'tir ve $S^n$ bağlantılı olduğundan işaret sabittir. Demek ki $A = \pm 1$'dir ve çekirdek $\{1, -1\}$'dir.

Çift sayı olan $n$ için $-1$ matrisinin determinantı $-1$'dir. Demek ki her $\{A, -A\}$ sınıfı $SO(n+1)$'in tam olarak bir elemanını içerir ve $SO(n+1) \to O(n+1)/\{1, -1\}$ bir izomorfizmadır.
:::

::: solution exr:scc-even-order
1. $g \ne 1$ için $L(g) = \sum_k (-1)^k\operatorname{tr}\big(g \mid H_k(X; \mathbb{Q})\big)$ Lefschetz sayısı @prop:lef-free-action gereğince $0$'dır ve $L(1) = \chi(X)$'tir. Dolayısıyla
$$ \frac{\chi(X)}{|G|} = \frac{1}{|G|}\sum_{g \in G} L(g) = \sum_k (-1)^k\,\frac{1}{|G|}\sum_{g \in G}\operatorname{tr}\big(g \mid H_k(X; \mathbb{Q})\big) = \sum_k (-1)^k\dim H_k(X; \mathbb{Q})^G , $$
ve bu bir tam sayıdır.
2. $\chi(S^n) = 2$ ve $\chi(S^n \times S^n) = 4$'tür. Demek ki $|G|$, $2$'yi ve $4$'ü böler. $S^n$'nin mertebesi $2$ olan homeomorfizması burada $-1$ olmak zorunda değildir, çünkü izometri olduğu varsayılmamıştır.
3. Dört $(x, y) \mapsto (\pm x, \pm y)$ dönüşümü izometridir. $1$ dışında her biri $x$'i $-x$'e ya da $y$'yi $-y$'ye değiştirir, dolayısıyla sabit noktası yoktur.
:::

::: solution exr:scc-klein-group
1. $\alpha^{-1}(x, y) = (x - \frac{a}{2}, -y)$'dir, dolayısıyla $\alpha\beta\alpha^{-1}(x, y) = \alpha(x - \frac{a}{2}, -y + b) = (x, y - b) = \beta^{-1}(x, y)$'dir. Demek ki $\alpha\beta = \beta^{-1}\alpha$ ve $\alpha^{-1}\beta = \beta^{-1}\alpha^{-1}$'dir. Bu kurallarla $\alpha$'nın bütün kuvvetleri sağa taşınır. $\beta^l\alpha^m$ dönüşümü $(x, y) \mapsto (x + \frac{ma}{2}, (-1)^my + lb)$'dir, dolayısıyla $l$ ve $m$'yi belirler.
2. $\alpha^2$ ve $\beta$, $(a, 0)$ ve $(0, b)$ ile ötelemelerdir. Bir kafesle ötelemeleri üretirler. Bunlar, $m$ çift sayı olmak üzere $\beta^l\alpha^m$ elemanlarıdır, dolayısıyla indeks $2$'dir.
3. $\alpha$ ve $\beta^2$, $K_{a,2b}$'nin üreteçleridir. $\langle \alpha, \beta^2 \rangle$'nin elemanları, $l$ çift sayı olmak üzere $\beta^l\alpha^m$'lerdir, dolayısıyla indeks $2$'dir. Demek ki $K_{a,2b}$, $K_{a,b}$'yi iki yapraklı olarak örter ve Klein şişesi, topolojik uzay olarak, kendisini örter.
:::

::: solution exr:scc-quaternion
1. $\mathrm{vol}(M) = \frac{2\pi^2}{8} = \frac{\pi^2}{4}$'tür. $iji^{-1}j^{-1} = -1$ olduğundan $Q_8$'in komütatör alt grubu $\{1, -1\}$'dir, dolayısıyla $H_1(M) \cong (\mathbb{Z}/2)^2$'dir. Bir birim kuaterniyonla sağdan çarpma, soldan çarpmalarla değişmelidir, dolayısıyla $M$'nin bir izometrisini indükler. $S^3$ üzerinde bu dönüşümler geçişlidir, dolayısıyla $M$ üzerinde de geçişlidir.

2. @thm:scc-killing-hopf içindeki gibi, $M$'nin izometrilerini, $g \in Q_8$ olan $\lambda_g(x) = gx$ dönüşümlerinin grubunu normalleyen $\psi \in O(4)$'ler indükler. $\psi(x) = pxq^{-1}$ için $\psi\lambda_g\psi^{-1} = \lambda_{pgp^{-1}}$'dir. Demek ki $p$, $N = \{p : pQ_8p^{-1} = Q_8\}$'de olmalıdır ve $q$ serbesttir. $\psi(x) = p\bar{x}q^{-1}$ için bir hesap $\psi\lambda_g\psi^{-1}(x) = x\,qg^{-1}q^{-1}$ verir. Bu $\lambda_h$ ise $x = 1$, $h = qg^{-1}q^{-1}$ verir ve bütün $x$'ler için $hx = xh$'dir, dolayısıyla $h = \pm 1$'dir. Bu, $g = i$ için yanlıştır. Demek ki bu $\psi$'ler ortaya çıkmaz.

Bir $x \mapsto pxq^{-1}$ dönüşümü ancak ve ancak $\lambda_g$'lerden biriyse $M$'nin birim dönüşümünü indükler. O zaman $x = 1$, $g = pq^{-1}$ verir ve bütün $x$'ler için $gx = pxq^{-1}$ olması $qx = xq$ verir, dolayısıyla $q = \pm 1$ ve $p \in Q_8$'dir. Demek ki izometri grubu $(N \times S^3)/(Q_8 \times \{1, -1\}) \cong N/Q_8 \times SO(3)$'tür.

$p$ elemanı, ancak ve ancak $\rho(p)$ üç koordinat eksenini bir sırayla kendilerine götürüyorsa $N$'dedir. Demek ki $\rho(N)$, küpün $24$ dönmesinin grubudur ve $|N| = 48$'dir. $N/Q_8$ grubunun $6$ elemanı vardır. Üç eksen üzerinde etki eder. Her ekseni koruyan bir eleman $\rho(Q_8)$'dedir, dolayısıyla etki birebirdir ve $N/Q_8 \cong S_3$'tür.
:::

::: solution exr:scc-noncompact
$M = \mathbb{R}^2/\Gamma$'dır ve $\Gamma$ ayrıktır ve serbest etki eder. $L$ onun ötelemelerinin grubu olsun. $L$'nin bağımsız iki ötelemesi olsaydı bölüm uzayı kompakt olurdu. Demek ki $L$ aşikârdır ya da tek bir $t \ne 1$ ötelemesiyle üretilir. @prop:scc-flat-surfaces ispatındaki gibi, $\Gamma$'nın öbür elemanları kayan yansımalardır ve bir kayan yansımanın karesi $1$ olmayan bir ötelemedir.

$L = 1$ ise $\Gamma = 1$'dir ve $M$ düzlemdir. $\Gamma = L \ne 1$ ise $M$, $c$, $t$'nin uzunluğu olmak üzere, silindirdir. Değilse $\gamma(x, y) = (x + s, -y)$, $\Gamma$'da olsun. O zaman $\gamma^2 \in L$, $x$ ekseni boyuncadır, dolayısıyla $L$, bir $(c', 0)$'ın katlarıyla ötelemelerden oluşur ve $2s \in c'\mathbb{Z}$'dir. $s \in c'\mathbb{Z}$ ise $L$'nin bir ötelemesi çarpı $\gamma$'nın sabit noktaları vardır. Dolayısıyla $s \in \frac{c'}{2} + c'\mathbb{Z}$'dir ve $\gamma$'yı $L$ ile değiştirdikten sonra $s = \frac{c'}{2}$'dir. O zaman $\gamma^2$, $L$'yi üretir ve $\Gamma = L \cup L\gamma = \langle\gamma\rangle$'dır. Demek ki $M$, $c = \frac{c'}{2}$ olan Möbius şerididir.

Düzlem bir noktaya büzülür. Öbür durumlarda, $0 \le t \le 1$ için $f_t(x, y) = (x, (1 - t)y)$ dönüşümleri $\Gamma$ ile değişmelidir. Demek ki $M$'nin, $y = 0$ doğrusunun görüntüsü, yani uzunluğu $c$ olan bir kapalı jeodezik üzerine bir deformasyon retraksiyonunu tanımlarlar.
:::

::: solution exr:scc-hw-homology
$H_1$'i toplamsal yazıyoruz. @prop:scc-hantzsche-wendt ispatı $2[e_i] = 0$, $2[a] = [e_1]$, $2[b] = [e_2]$, $2[c] = [e_3]$ ve $[a] + [b] = -[e_3] + [c] = -[c]$ verir. Demek ki $[a]$ ve $[b]$, $H_1$'i üretir ve ikisinin de mertebesi $4$'ü böler. Dolayısıyla $H_1$, $(\mathbb{Z}/4)^2$'nin bir bölüm grubudur.

Şimdi $f \colon \Gamma \to \mathbb{Z}/4$'ü, $v \in \mathbb{Z}^3$ ve $w \in \{1, a, b, c\}$ için $f(vw) = 2(v_1 + v_3) + f(w)$ ile, $f(1) = 0$, $f(a) = 1$, $f(b) = 0$ ve $f(c) = -1$ alarak tanımlayın. Dönme kısımları $v$'nin yalnızca işaretlerini değiştirir ve $\mathbb{Z}/4$'te $2 = -2$'dir. Dolayısıyla $f(wv) = f(vw)$'dir ve $a$, $b$, $c$'nin çarpımlarını kontrol etmek yeter:

| Çarpım | $a^2$ | $b^2$ | $c^2$ | $ab$ | $ba$ | $ac$ | $ca$ | $bc$ | $cb$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $v$ ötelemesi | $e_1$ | $e_2$ | $e_3$ | $(0,0,-1)$ | $(-1,1,0)$ | $(1,0,-1)$ | $(0,-1,0)$ | $(-1,0,0)$ | $(0,-1,1)$ |
| $w$ elemanı | $1$ | $1$ | $1$ | $c$ | $c$ | $b$ | $b$ | $a$ | $a$ |
| $f$ | $2$ | $0$ | $2$ | $1$ | $1$ | $0$ | $0$ | $-1$ | $-1$ |

Her sütunda son satır, iki çarpanın değerlerinin toplamıdır. Demek ki $f$ bir homomorfizmadır. Koordinatların $x \to y \to z \to x$ devirli değişimi $a$'yı $b$'ye, $b$'yi $c$'ye ve $c$'yi $a$'ya götürür. Demek ki $f'(b) = 1$, $f'(c) = 0$ ve $f'(a) = -1$ olan bir $f'$ homomorfizması da vardır. $(f, f')$ dönüşümü $a$'yı $(1, -1)$'e ve $b$'yi $(0, 1)$'e götürür, dolayısıyla $(\mathbb{Z}/4)^2$ üzerine örtendir. Demek ki $H_1 \cong (\mathbb{Z}/4)^2$'dir.
:::

::: solution exr:scc-opposite
$N$ modülünde $s_j = v_jv_{j+1}$ olsun. Öteleme $s_{j+N/2}$'yi $s_j$'ye ve $v_{j+N/2}$'yi $v_{j+1}$'e götürür. Demek ki $v_i$, $v_{i - (N/2 - 1)}$'e yapıştırılır ve sınıf sayısı $\frac{N}{2} - 1$ ile $N$'nin en büyük ortak bölenidir. Bu, $\frac{N}{2} - 1$ ile $2$'ninkidir, çünkü $N = 2(\frac{N}{2} - 1) + 2$'dir. Ötelemelerle eşlemeler yönlendirilebilir bir kelime verir.

1. $\frac{N}{2} - 1 = 2g - 1$ tek sayıdır, dolayısıyla tek bir sınıf vardır ve açı $\frac{2\pi}{4g} = \frac{\pi}{2g}$'dir. @eq:scc-regular gereğince $\cosh R = \cot^2\frac{\pi}{4g}$'dir. Ayrıca $\chi = 1 - 2g + 1$'dir, dolayısıyla cins $g$'dir.
2. $\frac{N}{2} - 1 = 2g$ çift sayıdır, dolayısıyla her birinde $2g + 1$ köşe olan iki sınıf vardır. Açı $\frac{2\pi}{2g + 1}$'dir. Ayrıca $\chi = 2 - (2g + 1) + 1 = 2 - 2g$'dir, dolayısıyla cins $g$'dir. $g = 1$ için açı $120°$'dir ve $\mathbb{R}^2$'nin altıgenini ve bir düz simidi elde ederiz.
:::

::: solution exr:scc-seifert-weber
$1$'in komşuları $0$, $2$, $5$, $3'$, $4'$'dür ve öbür $2, \dots, 5$ yüzlerininkiler bundan $1, 2, 3, 4, 5$ devrindeki adımlarla elde edilir. Dönmenin, $0' \to 0$ yapıştırmasının $2'$ komşusuna olan ayrıtı $1$ komşusuna olan ayrıta götürdüğü yönünü kullanıyoruz. O zaman $(i + 1)'$'yü $i$'ye götürür. $1' \to 1$ yapıştırması $1'$'nün $0', 2', 3, 4, 5'$ komşularını $1$'in $2, 4', 5, 3', 0$ komşularına götürür. Öbür yapıştırmalar devirdeki adımlarla elde edilir. Dönmenin öbür yönü ayna görüntüsüdür.

$f$ ve $g$ yüzleri arasındaki ayrıt için $fg$ yazın. Her seferinde ikinci yüzden geçin. Şu zinciri elde ederiz:
$$ 01 \to 1'5' \to 53' \to 32 \to 2'0' \to 01 , $$
dolayısıyla bu beş ayrıt tek bir sınıftır. Devirdeki adımlar bu biçimde dört sınıf daha verir. Bunlar beş $0i$ ayrıtını, beş $0'i'$ ayrıtını, beş $i(i+1)$ ayrıtını, beş $i'(i+1)'$ ayrıtını ve on $ij'$ ayrıtının beşini içerir. Öbür beşi son sınıftır:
$$ 13' \to 35' \to 52' \to 24' \to 41' \to 13' . $$
`Dodecahedron` programı aynı sayıları bulur. @thm:scc-gluing gereğince $X$ sonucu, boyutu $3$ olan kapalı bir manifolddur, dolayısıyla @thm:pdual-closed gereğince $\chi(X) = 0$'dır. Boyutu $3$ olan tek bir hücresi, altı yüzü ve altı ayrıtı vardır. Demek ki köşelerin $V$ sayısı $V - 6 + 6 - 1 = 0$'ı sağlar ve $V = 1$'dir.
:::

::: solution exr:scc-buser
$\mu = |A - 1| \le \frac12$ olsun. $(A - 1)^T(A - 1) = 2 - A - A^T$ matrisi simetriktir ve $A$ ile değişmelidir. $E$, onun en büyük $\mu^2$ özdeğeri için özuzayıdır. Demek ki $A$, $E$'yi ve $E^\perp$'i korur ve öyle bir $\mu' < \mu$ vardır ki $E^\perp$ üzerinde $|(A - 1)x| \le \mu'|x|$'tir. $\eta < \frac{1}{12}(\mu - \mu')$ olan bir $\eta > 0$ seçin. Özel olarak $\eta < \frac{1}{24}$'tür. $b' \in E$ ve $b'' \in E^\perp$ ile $b = b' + b''$ yazın.

$S$, $|B - 1| \le \eta$ ve $|b''| < |b'|$ olan $h \in \Gamma$'ların kümesi olsun. Bir $u \in E$ birim vektörüyle Adım 2 gereğince boş değildir. $\Gamma$ ayrık olduğundan $|b|$'si en küçük olan bir $h \in S$ vardır ve $b \ne 0$'dır. $[g, h]$'nin kısımları $C$ ve $c$ olsun. @eq:scc-commutator gereğince $|C - 1| \le 2\mu\eta \le \eta$'dır. @eq:scc-commutator-shift gereğince, $|e| \le \eta|a| + 2\mu\eta(|a| + |b|)$ ile $c = (A - 1)b + e$'dir. $B = 1$ ise $e = 0$'dır. $B \ne 1$ ise $h$'nin de $1$ olmayan küçük bir dönme kısmı vardır, dolayısıyla $g$'nin seçimi gereğince $|a| \le |b|$ ve $|e| \le 3\eta|b|$'dir. İki durumda da
$$ |c'| - |c''| \ge \mu|b'| - \mu'|b''| - 2|e| \ge (\mu - \mu')|b'| - 6\eta|b| \ge (\mu - \mu' - 12\eta)|b'| > 0 , $$
çünkü $|b| \le \sqrt{2}\,|b'| \le 2|b'|$'dür. Demek ki $[g, h] \in S$'dir. Ama $|c| \le (\frac12 + 3\eta)|b| < |b|$'dir; bu, $h$'nin seçimiyle çelişir.

Demek ki $|A - 1| \le \frac12$ olan her eleman bir ötelemedir. Bu ispat iki en kısa eleman ve tek bir komütatör kullanır, değişmeli matrisler üzerine bir lemma kullanmaz. Metnin ispatı birçok komütatör kullanır, önce küçük dönme kısımlarının birbiriyle değişmeli olduğunu gösterir ve $|A - 1| < \frac14$ gerektirir. Makaleyi okurken üç şeye bakın: hangi dönmelerin küçük sayıldığına, hangi elemanın en kısa olarak seçildiğine ve bölüm uzayının kompakt olmasının nerede kullanıldığına.
:::

::: solution exr:scc-wolf
Gruplar, izomorfizma farkıyla, aşağıdakiler ve bunların, mertebesi grubun mertebesiyle aralarında asal olan bir $\mathbb{Z}/m$ devirli grubuyla doğrudan çarpımlarıdır.

1. Aşikâr grup. $\mathbb{Z}/m$ çarpanıyla bütün devirli grupları verir.
2. $SU(2)$'de $e^{i\pi/n}$ ve $j$ ile üretilen, mertebesi $4n$ olan $Q_{4n}$ grupları, $n \ge 2$.
3. Dörtyüzlünün, küpün ve yirmiyüzlünün dönme gruplarının $SU(2)$'deki, mertebeleri $24$, $48$ ve $120$ olan $\mathcal{T}^*$, $\mathcal{O}^*$, $\mathcal{I}^*$ ters görüntüleri.
4. $k \ge 3$ ve $n \ge 1$ ile $D_{2^k(2n+1)} = \langle x, y \mid x^{2^k} = y^{2n+1} = 1,\ xyx^{-1} = y^{-1} \rangle$ grupları.
5. $r \ge 2$ ile $T'_{8 \cdot 3^r}$ grupları. Bunları $Q_8$ ve $ziz^{-1} = j$, $zjz^{-1} = k$, $zkz^{-1} = i$ olan, mertebesi $3^r$ olan bir $z$ elemanı üretir.

Listenin eksiksiz olması kaynaktaki teoremdir. Etkileri kontrol ediyoruz. $p$, $q$ birim kuaterniyonlarıyla $x \mapsto pxq$ dönüşümünün, ancak ve ancak $p = xq^{-1}x^{-1}$ ise, yani $\operatorname{Re} p = \operatorname{Re} q$ ise bir $x$ sabit noktası vardır. O zaman $p$ ve $q$'nun mertebesi aynıdır.

*1, 2 ve 3 numaralı gruplar* $SU(2)$'nin alt gruplarıdır ve soldan çarpmayla etki eder.

*Grup 4.* $y$ soldan $p = e^{2\pi i/(2n+1)}$ ile, $x$ ise soldan $p = j$ ve sağdan $q = e^{2\pi i/2^k}$ ile etki etsin. $k \ge 2$ için $j^{2^k} = 1$ olduğundan bağıntılar geçerlidir. $y^sx^t$'yi ele alın. $t$ tek sayı ise $p$, $1$'e ortogonaldir ve mertebesi $4$'tür, ama $q$'nun mertebesi $2^k \ge 8$'dir. $t$ çift sayı ise $p = \pm e^{2\pi is/(2n+1)}$'dir ve $q$'nun mertebesi $2$'nin bir kuvvetidir. Mertebeler eşitse $p = \pm 1$, dolayısıyla $q = p$'dir. Şimdi $p = (-1)^{t/2}$ ve $q = e^{2\pi it/2^k}$'dir. $q = 1$ ise $2^k$, $t$'yi böler ve eleman $1$'dir. $q = -1$ ise $t$, $2^{k-1}$'in tek sayı olan bir katıdır, dolayısıyla $\frac{t}{2}$ çift sayıdır ve $p = 1$'dir; bu bir çelişkidir. Demek ki etki serbesttir ve sadıktır.

*Grup 5.* $Q_8$ soldan etki etsin. $z$ soldan, mertebesi $3$ olan ve $pip^{-1} = j$, $pjp^{-1} = k$, $pkp^{-1} = i$ veren $p = -\frac{1}{2}(1 + i + j + k)$ ile, sağdan ise $q = e^{2\pi i/3^r}$ ile etki etsin. $h \in Q_8$ ile $hz^t$'yi ele alın. $3$, $t$'yi bölmezse $p \in \mathcal{T}^*$'ın mertebesi $3$ ya da $6$'dır ve $q$'nun mertebesi $3^r \ge 9$'dur. $3$, $t$'yi bölerse $p = h$'nin mertebesi $1$, $2$ ya da $4$'tür ve $q$'nun mertebesi $3$'ün bir kuvvetidir. Demek ki ikisi de $1$'dir ve eleman $1$'dir.

*$\mathbb{Z}/m$ çarpanı* sağdan $e^{2\pi i/m}$ ile etki eder. Bu, öbür dönüşümlerle değişmelidir, çünkü onların sağ çarpanları karmaşık sayılardır. $g$ ile $\mathbb{Z}/m$'nin bir elemanının çarpımı için $p$'yi $qq'$ ile karşılaştırıyoruz; burada $q'$, $1$'in bir $m$'inci köküdür. $p$ ve $q$'nun mertebeleri $m$ ile aralarında asaldır. Demek ki $p$ ve $qq'$'nün mertebelerinin eşit olması $q' = 1$ verir ve o zaman $g$'nin bir sabit noktası vardır, dolayısıyla $g = 1$'dir.
:::

::: solution exr:scc-words
`examples/G8/spaceforms` paketinin `Lengths(8)` fonksiyonunu kullanın. $8(1 + 7 + \dots + 7^7) = 7\,686\,400$ kelimeyi dolaşır. @prop:scc-octagon-lengths içindeki $\alpha$ ve $\beta/\sqrt{u}$ sayıları $1, \varepsilon, \varepsilon^2, \varepsilon^3$'ün tam sayı katsayılı bileşimleri olarak tutulur, dolayısıyla eşit uzunluklar kesin olarak tanınır.

| $(m, n)$ | $\ell$ | harf sayısı | | $(m, n)$ | $\ell$ | harf sayısı |
| --- | --- | --- | --- | --- | --- | --- |
| $(1, 1)$ | $3.05714$ | $1$ | | $(9, 6)$ | $7.10738$ | $4$ |
| $(3, 2)$ | $4.89690$ | $2$ | | $(9, 7)$ | $7.26316$ | $4$ |
| $(5, 3)$ | $5.82807$ | $2$ | | $(11, 8)$ | $7.59569$ | $4$ |
| $(5, 4)$ | $6.11428$ | $2$ | | $(13, 9)$ | $7.88069$ | $3$ |
| $(7, 5)$ | $6.67201$ | $3$ | | $(15, 10)$ | $8.13008$ | $4$ |

@prop:scc-octagon-lengths gereğince her uzunluk, $m$ tek sayı ve $|m - n\sqrt{2}| \le 1$ olan bir çifte aittir. `Candidates` fonksiyonu bu çiftleri $m + n\sqrt{2}$ sırasıyla listeler. Tablonun on çifti onun ilk on çiftidir ve her biri ortaya çıkar. Demek ki listede boşluk yoktur. En çok $4$ harfli kelimeler zaten yeter. $6.11428$ uzunluğu en küçüğünün iki katıdır: iki kez dolaşılan en kısa jeodeziktir.
:::

::: solution exr:scc-lean
$AA^T = 1$'den $A - 1 = A(1 - A)^T$ elde ederiz. Bir devriğin determinantı aynıdır ve boyutu $3$ olan bir matris için $\det(-X) = -\det X$'tir.

```lean
open Matrix in
example (A : Matrix (Fin 3) (Fin 3) ℝ) (h : A * Aᵀ = 1) (hd : A.det = 1) :
    (A - 1).det = 0 := by
  have h₁ : A - 1 = A * (1 - A)ᵀ := by
    rw [transpose_sub, transpose_one, mul_sub, mul_one, h]
  have h₂ : (A - 1).det = (1 - A).det := by
    conv_lhs => rw [h₁, det_mul, hd, one_mul, det_transpose]
  have h₃ : (1 - A).det = -(A - 1).det := by
    rw [← neg_sub A 1, det_neg]
    norm_num
  linarith
```
:::
