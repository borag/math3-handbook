---
title: "Birinci Bieberbach teoremi"
source: content/G8-riemannian-geometry/10-space-forms/06-scc-bieberbach.md
source_hash: "eb180a39"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$K = 0$ olan bir Riemann manifolduna **düz Riemann manifoldu** (flat Riemannian manifold) denir. Tam ve bağlantılı ise, $A \in O(n)$ olan $g(x) = Ax + a$ dönüşümlerinin bir $\Gamma$ grubu için $\mathbb{R}^n/\Gamma$'dır. $A$'ya $g$'nin *dönme kısmı*, $a = g(0)$'a ise *öteleme kısmı* diyoruz. Düz simitlerin grupları ötelemelerden oluşur. Hiç ötelemesi olmayan gruplar var mıdır?

Her $r$ için yalnızca sonlu çoklukta $g \in \Gamma$, $|g(0)| \le r$'yi sağlıyorsa $\Gamma$'ya *ayrık* deyin. Bu, bir uzay formunun güverte grubu için geçerlidir, çünkü etkisi serbesttir ve bir yörüngenin noktaları yığılmaz. Ama ayrık bir grubun sabit noktaları olan elemanları olabilir. $\mathbb{R}^n/\Gamma$ bölüm uzayı ancak ve ancak şöyle bir $d$ sayısı varsa kompakttır: $\mathbb{R}^n$'nin her noktasının $0$'ın yörüngesine uzaklığı en çok $d$'dir. Aşağıdaki, **birinci Bieberbach teoremi**dir (Bieberbach's first theorem).

::: theorem thm:scc-bieberbach (Bieberbach)
$\Gamma$, $\mathbb{R}^n$'nin, bölüm uzayı kompakt olan ayrık bir izometri grubu olsun. O zaman $\Gamma$'daki ötelemeler, indeksi sonlu olan bir $L \cong \mathbb{Z}^n$ normal alt grubu oluşturur ve $L$, doğrusal bağımsız $n$ öteleme içerir.
:::

*Plan:* iki dönme kısmı $1$'e yakınsa komütatör çok daha yakındır. Komütatörlerin komütatörleri birim dönüşüme öyle yaklaşır ki, grup ayrık olduğundan, birim dönüşümün kendisidirler. Bu, küçük dönme kısımlarının birbiriyle değişmeli olduğunu, sonra da $1$ olduklarını gösterir (@fig:scc-bieberbach).

Bir matrisin $|X| = \max_{|v| = 1} |Xv|$ normunu kullanıyoruz. Bir ortogonal matrisle çarparsak değişmez. $[g, h] = ghg^{-1}h^{-1}$ yazın. $g(x) = Ax + a$ ve $h(x) = Bx + b$ için $[g, h]$'nin dönme kısmı $C = [A, B]$'dir. $C - 1 = \big((A - 1)(B - 1) - (B - 1)(A - 1)\big)A^{-1}B^{-1}$ eşitliğinden şunu elde ederiz:
$$ |C - 1| \le 2\,|A - 1|\,|B - 1| . $$ {#eq:scc-commutator}
$c$ öteleme kısmı $C(Ba + b) + c = Ab + a$'yı sağlar, çünkü $[g, h]hg = gh$'dir. Dolayısıyla
$$ c = (A - 1)b - (B - 1)a - (C - 1)(Ba + b) . $$ {#eq:scc-commutator-shift}

::: lemma lem:scc-frobenius (Bir komütatörle değişmeli olmak)
$A, B \in O(n)$ olsun, $A$, $[A, B]$ ile değişmeli olsun ve $|B - 1| < \sqrt{2}$ olsun. O zaman $AB = BA$'dır.
:::

::: proof
$[A, B] = A \cdot BA^{-1}B^{-1}$'dir, dolayısıyla $A$, $A' = BAB^{-1}$ ile değişmelidir. $V_\lambda \subseteq \mathbb{C}^n$, $A$'nın özuzayları olsun. Birbirlerine ortogonaldirler ve $BV_\lambda$'lar $A'$'nün özuzaylarıdır. $A$, $A'$ ile değişmeli olduğundan $BV_\lambda$'yı kendisine götürür, dolayısıyla $BV_\lambda$, $BV_\lambda \cap V_\mu$ uzaylarının doğrudan toplamıdır. $\mu \ne \lambda$ ile $BV_\lambda \cap V_\mu \ne 0$ olduğunu varsayalım. O zaman $Bv \in V_\mu$ olan bir $v \in V_\lambda$ birim vektörü vardır. Dolayısıyla $v \perp Bv$ ve $|Bv - v| = \sqrt{2}$'dir; bu bir çelişkidir. Demek ki her $\lambda$ için $BV_\lambda = V_\lambda$'dır ve $B$, $A$ ile değişmelidir.
:::

::: proof (@thm:scc-bieberbach teoreminin ispatı)
*Adım 1. $g, h \in \Gamma$ için $|A - 1| < \frac14$ ve $|B - 1| < \frac14$ ise $AB = BA$'dır.* $h_0 = h$ ve, kısımları $B_i$ ve $b_i$ olmak üzere, $h_{i+1} = [g, h_i]$ olsun. @eq:scc-commutator gereğince $|B_{i+1} - 1| \le \frac12|B_i - 1|$'dir, dolayısıyla $|B_i - 1| \le 2^{-i-2}$'dir. @eq:scc-commutator-shift gereğince
$$ |b_{i+1}| \le \tfrac14|b_i| + |B_i - 1|\,|a| + |B_{i+1} - 1|\,(|a| + |b_i|) \le \tfrac12|b_i| + 2^{-i-1}|a| . $$
Dolayısıyla $b_i \to 0$'dır. $\Gamma$ ayrık olduğundan $h_i$'ler sonlu çoklukta farklı elemandır. Birim dönüşüme yakınsarlar, dolayısıyla bir $i$ için $h_i = 1$ ve $B_i = 1$'dir. $i \ge 1$ ile $B_{i+1} = 1$ ise $A$, $B_i = [A, B_{i-1}]$ ile değişmelidir. @lem:scc-frobenius gereğince $B_{i-1}$ ile değişmelidir, dolayısıyla $B_i = 1$'dir. $B_1 = [A, B] = 1$'e kadar ineriz.

*Adım 2. $u$ bir birim vektör, $\varepsilon > 0$ ve $r > 0$ olsun. $|B - 1| < \varepsilon$, $|b| > r$ ve $\big|\frac{b}{|b|} - u\big| < \varepsilon$ olan bir $h \in \Gamma$ vardır.* Her $j \ge 1$ tam sayısı için $|h_j(0) - ju| \le d$ olan bir $h_j \in \Gamma$ vardır. $O(n)$ grubu kompakttır, dolayısıyla $B_j$ dönme kısımları bir alt dizi için yakınsar. Bu alt dizide, sonraki bütün $j$'ler için $|B_jB_i^{-1} - 1| < \varepsilon$ olacak biçimde büyük bir $i$'yi sabitleyin. $h = h_jh_i^{-1}$ elemanının öteleme kısmı $b_j - B_jB_i^{-1}b_i$'dir. $ju$'ya uzaklığı en çok $d + |b_i|$'dir. Demek ki büyük $j$ için uzundur ve yönü hemen hemen $u$'dur.

*Adım 3. $g \in \Gamma$ için $|A - 1| < \frac14$ ise $A = 1$'dir.* $A \ne 1$ olduğunu varsayalım. $W$, $A - 1$'in çekirdeğinin ortogonal tümleyeni olsun. $A$ ortogonal olduğundan $W$'yi kendisine götürür ve $A - 1$, $W$ üzerinde tersinirdir. Demek ki öyle bir $\sigma > 0$ vardır ki $w \in W$ için $|(A - 1)^2w| \ge \sigma|w|$'dir. Bir $w \in W$ birim vektörü ve Adım 2'deki gibi, $u = w$, $\varepsilon < \frac14$ ve $\varepsilon < \sigma$ ile bir $h$ alın. Adım 1 gereğince $C = [A, B] = 1$'dir, dolayısıyla $[g, h]$, $c = (A - 1)b - (B - 1)a$ ile ötelemedir. $\Gamma$, $x$ ile ötelemeyi içeriyorsa, onun $g$ ile komütatörü $(A - 1)x$ ile ötelemedir. Demek ki $\Gamma$, bütün $k$'ler için $(A - 1)^kc$ ile ötelemeleri içerir. Bunlar $0$'a yakınsar, dolayısıyla bir $k$ için $(A - 1)^kc = 0$'dır. $A - 1$ matrisi $W$ üzerinde tersinir ve $W^\perp$ üzerinde sıfırdır, dolayısıyla $(A - 1)c = 0$'dır. Yani
$$ (A - 1)^2b = (A - 1)(B - 1)a . $$
Sağ tarafın uzunluğu en çok $\frac{1}{16}|a|$'dır. Sol tarafta $|e| < \varepsilon$ ile $b = |b|(w + e)$'dir, dolayısıyla uzunluk en az $|b|(\sigma - \frac{\varepsilon}{16}) \ge \frac{\sigma}{2}|b|$'dir. Bu bir çelişkidir, çünkü $|b|$ istediğimiz kadar büyük olabilir.

*Adım 4. Ötelemeler $\mathbb{R}^n$'yi gerer.* Adım 2'yi $\varepsilon < \frac14$ ile kullanın. Adım 3 gereğince $h$ elemanı bir ötelemedir ve yönü $u$'ya istediğimiz kadar yakındır. $u$'yu bir ortonormal tabanın $n$ vektörünün yakınında alarak $n$ bağımsız $t_1, \dots, t_n$ ötelemesi elde ederiz. $\Gamma$'daki bütün ötelemelerin $L$ grubu $g \mapsto A$'nın çekirdeğidir, dolayısıyla normaldir. $\mathbb{R}^n$'nin ayrık bir alt grubu olarak, $t_i$'lerin gerdiği hücrede yalnızca sonlu çoklukta elemanı vardır, dolayısıyla $\mathbb{Z}t_1 + \dots + \mathbb{Z}t_n$'nin $L$'deki $m$ indeksi sonludur. Demek ki $L$, bu grup ile onun $\frac{1}{m}$ katı arasındadır ve $L \cong \mathbb{Z}^n$'dir.

*Adım 5. İndeks sonludur.* $g, g' \in \Gamma$'nın $A$, $A'$ dönme kısımları için $|A' - A| < \frac14$ ise $|A'A^{-1} - 1| < \frac14$'tür. Adım 3 gereğince $A' = A$'dır. Demek ki farklı dönme kısımlarının uzaklığı en az $\frac14$'tür. Kompakt $O(n)$ kümesinde böyle yalnızca sonlu çoklukta matris vardır. Bunların grubu $\Gamma/L$'ye izomorftur.
:::

Dönme kısımlarının $\Gamma/L$ grubu, bir $\mathbb{R}^n/\Gamma$ düz manifoldunun [[holonomy-group|holonomi grubudur]]: bir noktadaki ilmekler boyunca paralel taşımalar bu matrislerdir.

::: figure fig:scc-bieberbach {fig=g8-scc-bieberbach width=1.0}
(a) $\mathbb{R}^3$'ün, ortogonal eksenler çevresinde $14°$'lik iki dönmesi için Adım 1. Noktalar, logaritmik ölçekte $|B_i - 1|$'dir. Doğru, ispatın $2^{-i-2}$ sınırıdır. (b) $14°$'lik bir $A$ dönmesi için, $W$ düzleminde Adım 3. $(A - 1)^kc$ vektörleri $\Gamma$'nın ötelemelerine aittir. $0$'a giderler ve ayrık bir grupta bu olanaksızdır. Ölçek her oktan sonrakine $4$ ile çarpılır.
:::

::: corollary cor:scc-flat-cover (Örtü olarak bir simit)
$M$ kompakt ve bağlantılı bir düz Riemann manifoldu olsun. O zaman öyle bir $T$ düz simidi ve $T$ üzerinde serbest olarak ve izometrilerle etki eden öyle bir sonlu $G$ grubu vardır ki $M$, $T/G$'ye izometriktir. Özel olarak $T \to M$, sonlu sayıda yaprağı olan bir normal örtüdür.
:::

::: proof
@thm:scc-killing-hopf gereğince $M = \mathbb{R}^n/\Gamma$'dır ve $\Gamma$ ayrıktır, bölüm uzayı kompakttır. @thm:scc-bieberbach içindeki $L$ ile $T = \mathbb{R}^n/L$ ve $G = \Gamma/L$ olsun. $L$ normal olduğundan $G$, $T$ üzerinde etki eder ve $T/G = \mathbb{R}^n/\Gamma$'dır. $gL$, $x$'in noktasını sabit bıraksın. O zaman bir $t \in L$ ile $g(x) = x + t$'dir, dolayısıyla $t^{-1}g$, $x$'i sabit bırakır. $\Gamma$ serbest etki ettiğinden $g = t \in L$'dir.
:::

Bieberbach'ın iki teoremi daha ispatsız kullanılır [@bieberbach1912]. *İkincisi*, izomorf grupları bir kez sayarsak, her boyutta bölüm uzayı kompakt olan yalnızca sonlu çoklukta ayrık grup olduğunu söyler. *Üçüncüsü*, böyle iki grup arasındaki bir izomorfizmanın, $P$ tersinir bir matris olmak üzere bir $\psi(x) = Px + s$ afin dönüşümü için, $g \mapsto \psi g\psi^{-1}$ olduğunu söyler. Demek ki her boyutta, afin dönüşümler farkıyla, yalnızca sonlu çoklukta kompakt düz manifold vardır. Düz simitlerin gösterdiği gibi, metrik belirlenmiş değildir.

::: check chk:scc-bieberbach
1. $\mathbb{R}^3$'ün, $e_3$'ün ekseni çevresinde, $\pi$'nin rasyonel bir katı olmayan bir $\theta$ açısıyla bir $A$ dönmesi için $x \mapsto Ax + e_3$ vida hareketinin grubu, $1$ dışında hiçbir öteleme içermez. @thm:scc-bieberbach teoreminin hangi varsayımı sağlanmaz?
2. İspat, $\Gamma$'nın ayrık olmasını nerede kullanır? İki yer verin.
3. @ex:chad-flat-manifolds içindeki Klein şişesi için $L$ nedir ve indeksi nedir?
:::
