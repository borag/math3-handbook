---
title: Unutkan funktörün endomorfizmaları
source: content/F14-monoidal-categories/10-tannaka-finite-groups/02-tnfg-endomorphisms.md
source_hash: "d58aa2d9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Z}/2$ için doğal aileler $(a, b)$ ikilileriydi. İndirgenemez temsillerini bilmediğimiz bir grup ve bir cisim için bütün doğal aileleri nasıl buluruz?

$G$ sonlu bir grup, $K$ da herhangi bir karakteristikte bir cisim olsun. @sec:mnct-examples kısmındaki gibi $\operatorname{Rep}_K(G)$, $G$'nin sonlu boyutlu $K$-uzayları üzerindeki temsillerinin kategorisidir. $\omega \colon \operatorname{Rep}_K(G) \to \mathsf{Vect}_K$ unutkan funktör olsun. $V$'nin $\omega(V)$ uzayı için sık sık $V$ yazarız. @eq:tnfg-natural eşitliğini sağlayan bir aile, bir $\theta \colon \omega \Rightarrow \omega$ doğal dönüşümüdür. Bunlar, çarpımı bileşke olan, $K$ üzerinde bir $\operatorname{End}(\omega)$ cebiri oluşturur.

## Bir değer bütün öbürlerini belirler

$K[G]$ düzenli temsili 1 elemanını içerir ve oradan her $v \in V$ vektörüne ulaşırız: şu dönüşüm
$$ r_v \colon K[G] \to V , \qquad r_v(a) = av $$ {#eq:tnfg-orbit-map}
bir temsil dönüşümüdür, çünkü $r_v(ga) = g \, r_v(a)$'dır.

::: theorem thm:tnfg-end (Unutkan funktörün doğal endomorfizmaları)
$G$ sonlu bir grup ve $K$ bir cisim olsun. $a$'yı $\theta_V(v) = av$ ailesine gönderen $K[G] \to \operatorname{End}(\omega)$ dönüşümü bir cebir izomorfizmasıdır. Tersi $\theta$'yı $\theta_{K[G]}(1)$'e gönderir.
:::

::: proof
$a$'nın ailesi doğaldır, çünkü temsil dönüşümleri $K[G]$-modüllerinin dönüşümleridir (@thm:rgal-modules). $ab$ çarpımı bileşke olarak etki eder, dolayısıyla bir cebir homomorfizması elde ederiz. Birebirdir, çünkü $a$'nın ailesi $1 \in K[G]$'yi $a$'ya gönderir.

Şimdi $\theta \in \operatorname{End}(\omega)$ ve $a = \theta_{K[G]}(1)$ olsun. Bir $V$ temsili ve bir $v \in V$ vektörü alın. $r_v$ için @eq:tnfg-natural gereğince (@fig:tnfg-evaluate)
$$ \theta_V(v) = \theta_V(r_v(1)) = r_v(\theta_{K[G]}(1)) = r_v(a) = av . $$ {#eq:tnfg-evaluate}
Demek ki $\theta$, $a$'nın ailesidir.
:::

::: figure fig:tnfg-evaluate {fig=f14-tnfg-evaluate width=0.95}
Bir değer aileyi belirler. Solda: $r_v$ dönüşümü için doğallık karesi. Sağda: $1$ elemanı kareden her iki yolla geçer ve sağ alt köşe $\theta_V(v) = av$ der.
:::

Bu, [[yoneda-lemma|Yoneda lemmasının]] bir biçimidir: $v \mapsto r_v$ dönüşümleri bir $\omega(V) \cong \operatorname{Hom}(K[G], V)$ izomorfizmasıdır, dolayısıyla düzenli temsil $\omega$'yı temsil eder. İspat $G$'nin sonlu olmasını gerektirir: sonsuz bir grup için $K[G]$, $\operatorname{Rep}_K(G)$'nin bir nesnesi değildir.

Sonlu boyutlu bir $A$ cebiri için $\mathsf{mod}_A$, sonlu boyutlu sol $A$-modüllerinin kategorisi olsun.

::: corollary cor:tnfg-end-algebra (Bir cebir için aynısı)
$A$, $K$ üzerinde sonlu boyutlu bir cebir ve $\omega \colon \mathsf{mod}_A \to \mathsf{Vect}_K$ unutkan funktör olsun. O zaman $A \to \operatorname{End}(\omega)$, $a \mapsto (v \mapsto av)$ bir cebir izomorfizmasıdır.
:::

::: proof
@thm:tnfg-end ispatında $K[G]$'nin yerine $A$ sol modülünü koyun.
:::

Demek ki $A$ üzerindeki modüller $\omega$ ile birlikte $A$'yı geri verir. $\omega$ olmadan kategori bunu yapmaz: $W \mapsto W \otimes K^2$ bir $\mathsf{mod}_K \to \mathsf{mod}_{M_2(K)}$ denkliğidir.

## İki değişken ve koçarpım

@eq:tnfg-tensor $a$ hakkında ne söyler? Bunun için tensör çarpımları üzerinde doğal aileler gerekir.

::: lemma lem:tnfg-two-variables (Birkaç değişkenli doğal aileler)
$A$, $K$ üzerinde sonlu boyutlu bir cebir ve $n \geq 1$ olsun. $\Theta$, $\mathsf{mod}_A$'daki $V_1, \dots, V_n$ modülleri için, $V_1 \otimes \dots \otimes V_n$'den kendisine giden ve her $V_i$'ye göre doğal olan doğrusal dönüşümlerin bir ailesi olsun. O zaman $A^{\otimes n}$'nin, bütün $V_1 \otimes \dots \otimes V_n$'ler üzerinde $\Theta$ olarak etki eden tam olarak bir elemanı vardır. Burada $a_1 \otimes \dots \otimes a_n$, $v_1 \otimes \dots \otimes v_n \mapsto a_1 v_1 \otimes \dots \otimes a_n v_n$ ile etki eder.
:::

::: proof
$T \in A^{\otimes n}$, $\Theta_{A, \dots, A}$'nın $1 \otimes \dots \otimes 1$'deki değeri olsun. Bir eleman $\Theta$ olarak etki ediyorsa $T$'ye eşittir, dolayısıyla en çok bir tane vardır. Şimdi $v_i \in V_i$ olsun. $r_{v_i} \colon A \to V_i$ dönüşümleri modül dönüşümleridir. Her değişkene göre doğallık gereğince $\Theta(v_1 \otimes \dots \otimes v_n) = (r_{v_1} \otimes \dots \otimes r_{v_n})(T)$ olur ve bu, $T$'nin $v_1 \otimes \dots \otimes v_n$ üzerindeki etkisidir.
:::

$\theta \in \operatorname{End}(\omega)$, $a \in K[G]$'nin ailesi olsun. $\theta_{V \otimes W}$ dönüşümleri $V$'ye ve $W$'ye göre doğaldır, dolayısıyla lemma gereğince $K[G] \otimes K[G]$'nin bir tek elemanının etkisidir. Bu elemanı biliyoruz. $a = \sum_g a_g g$ için $a (v \otimes w) = \sum_g a_g \, (gv \otimes gw)$'dir ve bu, $\Delta(a) = \sum_g a_g \, g \otimes g$ koçarpımının etkisidir. Aşikâr temsil üzerinde $a$, $\sum_g a_g = \varepsilon(a)$ ile etki eder.

::: check chk:tnfg-endomorphisms
1. $G$'nin iki $g_1 \ne g_2$ elemanı için $\theta_V = \rho_V(g_1) + \rho_V(g_2)$ dönüşümleri doğal bir aile oluşturur. $K[G] \otimes K[G]$'nin hangi elemanı $\theta_V \otimes \theta_W$'yi, hangisi $\theta_{V \otimes W}$'yi verir?
2. $S_3$ için $\operatorname{End}(\omega)$'nın boyutu kaçtır? $\mathbb{C}$ üzerinde $K$, $L$, $V$ indirgenemez temsilleri üzerindeki matrislerle karşılaştırın.
:::
