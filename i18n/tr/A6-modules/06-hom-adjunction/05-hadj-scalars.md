---
title: Skalerlerin genişletilmesi ve kısıtlanması
source: content/A6-modules/06-hom-adjunction/05-hadj-scalars.md
source_hash: "b157117d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Halkayı değiştirmenin iki yolu

$\varphi: R \to S$ bir halka homomorfizması olsun. Her sol $S$-modül $N$, $r \cdot n = \varphi(r)n$ ile bir sol $R$-modül olur. Buna, A2'de cisimler için olduğu gibi, [[restriction-of-scalars|skalerlerin kısıtlanması]] denir. $S$ halkası, $s \cdot s' \cdot r = ss'\varphi(r)$ ile bir $(S, R)$-çift modüldür. Bu yüzden bir sol $R$-modül $M$ için $S \otimes_R M$ grubu bir sol $S$-modüldür (@prop:tnsm-bimodule). Değişmeli halkalarda bu, skalerlerin genişletilmesidir (@def:tnsm-extension-of-scalars). $\iota: M \to S \otimes_R M$, $m \mapsto 1 \otimes m$ dönüşümü $R$-doğrusaldır.

::: theorem thm:hadj-scalars (Skalerlerin genişletilmesi ve kısıtlanması)
$\varphi: R \to S$ bir halka homomorfizması, $M$ bir sol $R$-modül ve $N$ bir sol $S$-modül olsun. Şu dönüşüm değişmeli gruplar arasında bir izomorfizmadır:
$$ \operatorname{Hom}_S(S \otimes_R M, N) \to \operatorname{Hom}_R(M, N), \qquad f \mapsto f\iota , $$
Tersi, $g$'yi $s \otimes m \mapsto s\, g(m)$ olan dönüşüme götürür. Yani her $R$-doğrusal $M \to N$ dönüşümü, tek bir $S$-doğrusal $S \otimes_R M \to N$ dönüşümüne genişler.
:::

::: proof
@thm:hadj-adjunction teoremini $(S, R)$-çift modül $S$'ye uygulayın:
$$ \operatorname{Hom}_S(S \otimes_R M, N) \cong \operatorname{Hom}_R(M, \operatorname{Hom}_S(S, N)) . $$
$\operatorname{Hom}_S(S, N) \to N$, $h \mapsto h(1)$ dönüşümü bir grup izomorfizmasıdır (@prop:modh-hom-from-r). @thm:hadj-adjunction teoreminin 1. maddesindeki modül yapısına göre $R$-doğrusaldır, çünkü $(rh)(1) = h(\varphi(r)) = \varphi(r)h(1)$. Bileşke, $f$'yi $m \mapsto \Phi(f)(m)(1) = f(1 \otimes m)$ dönüşümüne, yani $f\iota$'ya götürür. Ters dönüşüm, $g$'yi $s \otimes m \mapsto h_m(s)$ olan dönüşüme götürür. Burada $h_m(1) = g(m)$ olduğundan $h_m(s) = s\,g(m)$ olur.
:::

::: lean thm:hadj-scalars
:::

::: example ex:hadj-scalars (Halka değişimleri)
$A$ bir değişmeli grup olsun.

1. $\mathbb{Z} \to \mathbb{Q}$ boyunca: $\mathbb{Q}$ üzerinde bir vektör uzayı $V$ için $\operatorname{Hom}_{\mathbb{Q}}(\mathbb{Q} \otimes A, V) \cong \operatorname{Hom}_{\mathbb{Z}}(A, V)$ olur. Sonlu $A$ için iki taraf da $0$'dır: $\mathbb{Q} \otimes A = 0$ (@prop:tnsm-q-torsion) ve $V$'de $0$ dışında sonlu mertebeli eleman yoktur.
2. $\mathbb{Z} \to \mathbb{F}_p$ boyunca: $\mathbb{F}_p \otimes A \cong A/pA$ (@thm:tnsm-quotient). Bu yüzden $\mathbb{F}_p$ üzerinde bir vektör uzayı $V$ için $\operatorname{Hom}_{\mathbb{F}_p}(A/pA, V) \cong \operatorname{Hom}_{\mathbb{Z}}(A, V)$ olur. Her toplamsal $A \to V$ dönüşümü $pA$ üzerinde $0$'dır.
3. $\mathbb{R} \to \mathbb{C}$ boyunca: karmaşık doğrusal $\mathbb{C}^n \to \mathbb{C}^m$ dönüşümleri, gerçek doğrusal $\mathbb{R}^n \to \mathbb{C}^m$ dönüşümleridir. İkisinin de gerçek boyutu $2mn$'dir.
:::

## İndüklenmiş modüller

$G$ sonlu bir grup, $H$ bir alt grup ve $k$ bir cisim olsun. O zaman $k[H]$, $k[G]$'nin bir alt halkasıdır (@def:lmod-group-algebra). Bir $k[G]$-modül, $G$'nin üzerinde etki ettiği bir vektör uzayıdır (@prop:lmod-group-action). Bir $k[G]$-modül $W$ için aynı uzayın $k[H]$-modül olarak görünümü $\operatorname{Res} W$ ile yazılır.

::: definition def:hadj-induced-module (İndüklenmiş modül)
$H$, sonlu bir $G$ grubunun alt grubu, $k$ bir cisim ve $V$ bir $k[H]$-modül olsun. Şu $k[G]$-modüle **indüklenmiş modül** (induced module) denir:
$$ \operatorname{Ind}_H^G V = k[G] \otimes_{k[H]} V , \qquad g(x \otimes v) = gx \otimes v . $$
:::

::: lean def:hadj-induced-module
:::

Sol yan kümelerin temsilcilerini seçin: $G = g_1 H \cup \dots \cup g_t H$, $t = [G : H]$. Sağ $k[H]$-modül olarak $k[G] = \bigoplus_i g_i k[H]$ olur ve $x \mapsto g_i x$ bir $k[H] \to g_i k[H]$ izomorfizmasıdır. @prop:tnsm-direct-sums ve @prop:tnsm-unit gereğince şunlar elde edilir:
$$ \operatorname{Ind}_H^G V = \bigoplus_{i=1}^t g_i \otimes V , \qquad \dim \operatorname{Ind}_H^G V = [G : H] \dim V . $$
$g \in G$ için $gg_i = g_j h$ yazın, burada $h \in H$. O zaman $g(g_i \otimes v) = g_j \otimes hv$ olur. Yani $g$, $V$'nin $t$ kopyasını yan kümeleri permüte ettiği gibi permüte eder ve kopyaların içinde $H$'nin bir elemanıyla etki eder.

::: example ex:hadj-induced-s3 (İki elemandan $S_3$'e)
$G = S_3$, $H = \{e, (1\,2)\}$ ve $V = k$ olsun; her $h \in H$ birim dönüşüm olarak etki etsin. İki eleman $g$ ve $g'$, ancak ve ancak $g(3) = g'(3)$ ise $H$'nin aynı yan kümesindedir. Bu yüzden $e$, $(1\,3)$ ve $(2\,3)$ temsilcilerdir. $g(3) = i$ olan temsilci $g$ için $x_i = g \otimes 1$ olsun. Her $h$, $V$'yi sabit bıraktığından $g x_i = x_{g(i)}$ olur. Yani $\operatorname{Ind}_H^G k$, $S_3$'ün koordinatları permüte ettiği $k^3$'tür. @fig:hadj-induced, $V$'nin üç kopyasını gösteriyor.
:::

::: figure fig:hadj-induced {fig=a6-hadj-induced width=0.85}
$G = S_3$ ve $H = \{e, (1\,2)\}$ için $\operatorname{Ind}_H^G V$ indüklenmiş modülü. $H$, $(1\,3)H$ ve $(2\,3)H$ yan kümelerinin her biri $V$'nin bir kopyasını taşır. Oklar $(1\,3)$'ün etkisini gösterir: $H$ ve $(1\,3)H$ üzerindeki kopyaların yerini değiştirir, $(2\,3)H$ üzerindeki kopyayı sabit bırakır. Orada $(1\,2) \in H$ olarak etki eder, çünkü $(1\,3)(2\,3) = (2\,3)(1\,2)$.
:::

::: proposition prop:hadj-frobenius-reciprocity (Frobenius karşılıklılığı)
$H$, sonlu bir $G$ grubunun alt grubu, $V$ bir $k[H]$-modül ve $W$ bir $k[G]$-modül olsun. O zaman şu izomorfizma vardır:
$$ \operatorname{Hom}_{k[G]}(\operatorname{Ind}_H^G V, W) \cong \operatorname{Hom}_{k[H]}(V, \operatorname{Res} W), \qquad f \mapsto \bigl(v \mapsto f(1 \otimes v)\bigr) . $$
:::

::: proof
Bu, $k[H] \to k[G]$ içerme dönüşümü için @thm:hadj-scalars teoremidir.
:::

::: lean prop:hadj-frobenius-reciprocity
:::

@ex:hadj-induced-s3 örneğinde, her $g$'nin birim dönüşüm olarak etki ettiği $W = k$ alın. Sağ taraf $\operatorname{Hom}_{k[H]}(k, k) = k$'dir ve boyutu $1$'dir. Sol tarafta, $S_3$-doğrusal bir $f: k^3 \to k$ dönüşümü için her $g$ için $f(x_i) = f(x_{g(i)})$ olur, bu yüzden $f$, $x_i \mapsto 1$ dönüşümünün bir katıdır. Şimdi bunun yerine $g$'nin işaretiyle etki ettiği $W = k$ alın ve $k$'nin karakteristiği $2$'den farklı olsun. Sağ taraf $0$'dır, çünkü $(1\,2)$, $V$ üzerinde $1$ ile, $W$ üzerinde $-1$ ile etki eder. Sol tarafta $f(x_3) = f((1\,2)x_3) = -f(x_3)$ olur, yani $f(x_3) = 0$ ve $x_1 = (1\,3)x_3$, $x_2 = (2\,3)x_3$ olduğundan $f = 0$ çıkar. A8, karakterleri hesaplamak için bu kuraldaki boyutları kullanır.

::: check chk:hadj-scalars
1. $\operatorname{Hom}_{\mathbb{Q}}(\mathbb{Q} \otimes (\mathbb{Z}^2 \oplus \mathbb{Z}/3), \mathbb{Q})$ uzayının boyutunu bulun.
2. $G = \{e, g, g^2, g^3\}$ mertebesi $4$ olan devirli grup ve $H = \{e, g^2\}$ olsun. $H$, $k$ üzerinde birim dönüşüm olarak etki etsin. $\operatorname{Ind}_H^G k$ modülünü bir taban ve $g$'nin etkisiyle betimleyin.
3. @ex:hadj-induced-s3 örneğindeki $k^3$ modülü için @prop:hadj-frobenius-reciprocity önermesini kullanarak $\dim \operatorname{Hom}_{k[S_3]}(k^3, k^3)$ değerini bulun.
:::
