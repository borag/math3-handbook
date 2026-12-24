---
title: Galois ölçütü
source: content/A5-galois-theory/08-radicals/05-kumm-criterion.md
source_hash: "39dc07e1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, A3'ün Kısım 10.3'ünde ifade ettiği teoremi ispatlar: bir polinom, ancak ve ancak Galois grubu çözülebilir ise köklerle çözülebilirdir. Bir yön, bir kök kulesini alt gruplar zincirine çevirir. Öbür yön, bir alt gruplar zincirini bir kök kulesine çevirir. İkisi de temel teoremi kullanır ve ikisi de önce birim köklere ihtiyaç duyar.

## Bir kök genişlemesini Galois yapmak

Bir kök kulesinin sonu, $\mathbb{Q}(\sqrt[3]{2})$ örneğinin gösterdiği gibi, Galois genişlemesi olmak zorunda değildir. İlk adım eşlenikleri ekler.

::: proposition prop:kumm-radical-galois-closure (Bir kök genişlemesinin normal kapanışı) {lean="none: the construction of a Galois closure that is again a radical extension is long and left to a later pass"}
$K$ karakteristiği 0 olan bir cisim ve $R/K$ bir kök genişlemesi olsun. O zaman $R \subseteq M$ olan ve $M/K$ Galois olan bir kök genişlemesi $M/K$ vardır. Ayrıca, verilen herhangi bir $n \geq 1$ için $M$, ilkel bir $n$. dereceden birim kök içerecek biçimde seçilebilir.
:::

::: proof
$K = K_0 \subseteq \dots \subseteq K_r = R$, $K_i = K_{i-1}(\alpha_i)$ ve $\alpha_i^{n_i} \in K_{i-1}$ olan bir kök kulesi olsun. $m_i$, $\alpha_i$'nin $K$ üzerindeki minimal polinomu olsun ve $M$, $f = (x^n - 1)m_1 \cdots m_r$ polinomunun $R$ üzerindeki parçalanma cismi olsun. $R$, $K$ üzerinde $f$'nin kökleriyle üretildiği için $M$ aynı zamanda $f$'nin $K$ üzerindeki parçalanma cismidir. Böylece $M/K$ normaldir (@thm:sepn-normal-splitting) ve ayrılabilirdir (@thm:sepn-char-zero), yani Galois'dır. Karakteristik 0'da $x^n - 1$ polinomunun $M$ içinde $n$ farklı kökü vardır ve bunlar devirli bir grup oluşturur (@prop:fab-field-cyclic). Bu yüzden $M$, ilkel bir $n$. dereceden birim kök $\zeta$ içerir.

$G = \operatorname{Gal}(M/K) = \{\tau_1, \dots, \tau_s\}$ olsun. $M$ aynı zamanda $f$'nin farklı indirgenemez çarpanlarının çarpımının parçalanma cismidir ve bu çarpım ayrılabilirdir. Bu yüzden @prop:ftgt-transitive gereğince $m_i$'nin $M$ içindeki her kökü, bir $j$ için $\tau_j(\alpha_i)$ biçimindedir. Böylece $M$, $K$ üzerinde $\zeta$ ve $\tau_j(\alpha_i)$ elemanlarıyla üretilir. Bunları şu sırayla ekleyin:
$$ \zeta, \ \tau_1(\alpha_1), \dots, \tau_s(\alpha_1), \ \tau_1(\alpha_2), \dots, \tau_s(\alpha_2), \ \dots, \ \tau_1(\alpha_r), \dots, \tau_s(\alpha_r) . $$
Burada $\zeta^n = 1 \in K$. $\alpha_i^{n_i} \in K(\alpha_1, \dots, \alpha_{i-1})$ olduğundan $\tau_j$ uygulanınca şu elde edilir:
$$ \tau_j(\alpha_i)^{n_i} \in K(\tau_j(\alpha_1), \dots, \tau_j(\alpha_{i-1})) , $$
ve bu cisim, listedeki önceki elemanlarla üretilen cismin içinde yer alır. Böylece liste, tepesi $M$ olan bir kök kulesi verir.
:::

Demek ki bir kök genişlemesinin normal kapanışı (@def:sepn-normal-closure) bir kök Galois genişlemesinin içinde yer alır ve aynı ispatla ($n = 1$ alınarak) kendisi de bir kök genişlemesidir.

## Teorem

::: theorem thm:kumm-criterion (Galois ölçütü) {lean="none: Mathlib proves only the direction from solvable by radicals to a solvable group, and the converse is left to a later pass"}
$K$ karakteristiği 0 olan bir cisim, $f \in K[x]$ sabit olmayan bir polinom ve $L$, $f$'nin $K$ üzerindeki parçalanma cismi olsun. O zaman $f$, $K$ üzerinde ancak ve ancak $\operatorname{Gal}(L/K)$ çözülebilir ise köklerle çözülebilirdir.
:::

$L/K$ genişlemesi Galois'dır, çünkü $L$ aynı zamanda $f$'nin farklı indirgenemez çarpanlarının çarpımının parçalanma cismidir ve bu çarpım ayrılabilirdir. @fig:kumm-criterion içindeki resim ispatın iki yönünü yan yana gösterir.

::: figure fig:kumm-criterion {fig=a5-kumm-criterion width=0.95}
Galois ölçütünün iki yönü. Soldan sağa: bir kök kulesi $K \subseteq K(\zeta) \subseteq F_1 \subseteq \dots \subseteq M$, temel teorem gereğince, bölüm grupları değişmeli olan bir alt gruplar zinciri $G \supseteq H_0 \supseteq H_1 \supseteq \dots \supseteq 1$ verir. Sağdan sola: bölüm grupları asal mertebeli olan bir alt gruplar zinciri, bir sabit cisimler kulesi verir. Birim kökler mevcut olunca her adım bir Kummer genişlemesidir.
:::

::: proof
*Kökler çözülebilir bir grup verir.* $L \subseteq R$ olsun ve $R/K$ kök genişlemesi olsun. $n_1, \dots, n_r$, $R$ için bir kök kulesinin üsleri olsun. $n = n_1 \cdots n_r$ olsun. @prop:kumm-radical-galois-closure gereğince $R \subseteq M$ olur, $M/K$ Galois'dır ve $M$ ilkel bir $n$. dereceden birim kök $\zeta$ içerir. Bu önermenin ispatı bir kök kulesi verir:
$$ K \subseteq F_0 = K(\zeta) \subseteq F_1 \subseteq \dots \subseteq F_t = M $$
Burada $F_i = F_{i-1}(\beta_i)$ ve $\beta_i^{e_i} \in F_{i-1}$ olur; her $e_i$, $n_j$'lerden biridir, dolayısıyla $e_i$, $n$'yi böler. $G = \operatorname{Gal}(M/K)$ ve $0 \leq i \leq t$ için $H_i = \operatorname{Gal}(M/F_i)$ olsun.

$F_0/K$ adımı $x^n - 1$ polinomunun parçalanma cismidir, dolayısıyla Galois'dır. Grubundaki her $\tau$ için $\tau(\zeta) = \zeta^{a_\tau}$ ve $a_\tau \in (\mathbb{Z}/n)^\times$ olur; $\tau \mapsto a_\tau$ birebir bir homomorfizmadır. Bu yüzden $\operatorname{Gal}(F_0/K)$ değişmelidir. $F_i/F_{i-1}$ adımı, $\beta_i^{e_i} \in F_{i-1}$ olan $\beta_i$'yi ekler ve $F_{i-1}$ ilkel $e_i$. dereceden birim kök $\zeta^{n/e_i}$'yi içerir. @thm:kumm-pure gereğince bu adım Galois'dır ve grubu devirlidir. ($\beta_i = 0$ ise adım aşikârdır.)

Şimdi temel teoremi (@thm:ftgt-fundamental) $M/F_{i-1}$ genişlemesine uygulayın; bu genişleme @prop:ftgt-galois-over-intermediate gereğince Galois'dır. $F_i/F_{i-1}$ Galois olduğundan $H_i$, $H_{i-1}$ içinde normaldir ve $H_{i-1}/H_i \cong \operatorname{Gal}(F_i/F_{i-1})$ devirlidir. Aynı biçimde $H_0$, $G$ içinde normaldir ve $G/H_0 \cong \operatorname{Gal}(F_0/K)$ değişmelidir. Böylece
$$ G \supseteq H_0 \supseteq H_1 \supseteq \dots \supseteq H_t = 1 $$
çarpanları değişmeli olan bir alt normal seridir ve $G$ çözülebilirdir (@def:solv-solvable). Son olarak $L/K$ Galois'dır, dolayısıyla temel teorem gereğince $\operatorname{Gal}(L/K) \cong G/\operatorname{Gal}(M/L)$ olur. Çözülebilir bir grubun bölüm grubu çözülebilirdir (@thm:solv-closure).

*Çözülebilir bir grup kökler verir.* $\operatorname{Gal}(L/K)$ çözülebilir olsun ve $n = [L : K]$ olsun. $L'$, $x^n - 1$ polinomunun $L$ üzerindeki parçalanma cismi olsun. O zaman $L'$, $f \cdot (x^n - 1)$ polinomunun $K$ üzerindeki parçalanma cismidir, dolayısıyla $L'/K$ Galois'dır ve $L'$ ilkel bir $n$. dereceden birim kök $\zeta$ içerir. $K' = K(\zeta)$ ve $H = \operatorname{Gal}(L'/K')$ olsun.

$L/K$ normal olduğundan $\tau \mapsto \tau|_L$ kısıtlaması, $H$'yi $\operatorname{Gal}(L/K)$'ye götürür. Bu kısıtlama birebirdir: $L'$, $K'$ üzerinde $f$'nin kökleriyle üretilir ve bu kökler $L$ içindedir, dolayısıyla $L$'yi sabit bırakan bir $H$ elemanı birim elemandır. Böylece $H$, $\operatorname{Gal}(L/K)$'nin bir alt grubuna izomorftur. Dolayısıyla $H$, @thm:solv-closure gereğince çözülebilirdir ve Lagrange teoremi gereğince $\lvert H\rvert$, $n$'yi böler.

@prop:solv-composition gereğince $H$'nin $H = H_0 \supseteq H_1 \supseteq \dots \supseteq H_s = 1$ biçiminde bir serisi vardır; her terim bir öncekinde normaldir ve bölüm grupları $p_1, \dots, p_s$ asal mertebeli devirli gruplardır. $E_i$, $H_i$'nin sabit cismi olsun; böylece $L'/K'$ genişlemesine uygulanan temel teorem gereğince $K' = E_0 \subseteq E_1 \subseteq \dots \subseteq E_s = L'$ olur. Temel teoremi grubu $H_{i-1}$ olan $L'/E_{i-1}$ genişlemesine yeniden uygulayın. $H_i$, $H_{i-1}$ içinde normal olduğundan $E_i/E_{i-1}$ genişlemesi Galois'dır ve grubu $H_{i-1}/H_i$, yani $p_i$ mertebeli devirli gruptur. Her $p_i$, $\lvert H\rvert$'yi böler, o da $n$'yi böler. Bu yüzden $E_{i-1}$, ilkel $p_i$. dereceden birim kök $\zeta^{n/p_i}$'yi içerir. @thm:kumm-cyclic gereğince $E_i = E_{i-1}(\beta_i)$ ve $\beta_i^{p_i} \in E_{i-1}$ olur. Böylece
$$ K \subseteq K(\zeta) \subseteq E_1 \subseteq \dots \subseteq E_s = L' $$
bir kök kulesidir, çünkü $\zeta^n = 1 \in K$. Kule, $L$'yi içeren $L'$ ile biter. Dolayısıyla $f$ köklerle çözülebilirdir.
:::

Bu teoreme **Galois ölçütü** (Galois's criterion) denir. Formüller hakkındaki bir soruyu sonlu gruplar hakkındaki bir soruya indirger ve @thm:solv-sn bu soruyu simetrik gruplar için cevaplar. @fig:kumm-radical-tower içindeki resim, $x^5 - 2$ için bu sözlüğü gösterir.

::: figure fig:kumm-radical-tower {fig=a5-kumm-radical-tower width=0.9}
$x^5 - 2$ polinomunun $\mathbb{Q} \subset \mathbb{Q}(\zeta_5) \subset \mathbb{Q}(\zeta_5, \sqrt[5]{2})$ kök kulesi ve onun verdiği $F_{20} \supset T \supset 1$ alt gruplar zinciri. İlk adım bir birim kök ekler ve değişmeli grubu $F_{20}/T \cong \mathbb{Z}/4$'tür. İkinci adım bir beşinci kök ekler ve devirli grubu $T \cong \mathbb{Z}/5$'tir.
:::

## Sonuçlar

Karakteristiği 0 olan bir cisim üzerinde derecesi en çok 4 olan her polinom köklerle çözülebilirdir. Galois grubu kökleri sadık biçimde permüte eder, dolayısıyla $S_4$'ün bir alt grubudur ve $S_4$ çözülebilirdir (@thm:solv-sn). @sec:kumm-cubic-quartic ispatı izler ve formülleri bulur.

Saf denklemler olması gerektiği gibi köklerle çözülebilirdir ve grupları @sec:kumm-pure gereğince çözülebilirdir. $x^5 - 2$ için $F_{20}$ grubunun zinciri $F_{20} \supset T \supset 1$'dir.

A3'teki $x^5 - 4x + 2$ polinomu $\mathbb{Q}$ üzerinde köklerle çözülebilir değildir. A3, grubunun $S_5$ olduğunu iki olgudan gösterdi ve bu olgular artık ispatlandı. Birincisi, polinom 5. dereceden indirgenemezdir; bu yüzden @prop:ftgt-transitive önermesinin 3. maddesi gereğince 5, grubunun mertebesini böler. İkincisi, karmaşık eşlenik alma kökler kümesini kendisine götürür, dolayısıyla $L$'yi $L$'ye götürür ve grubun bir elemanını verir. $S_5$ çözülebilir olmadığından (@thm:solv-sn), Galois ölçütü, köklerin köklerle yazılan hiçbir formülle verilemeyeceğini söyler. Bölüm 9 aynısını derecesi 5 ya da daha büyük olan genel denklem için ispatlar.

::: pitfall pit:kumm-roots-of-unity-first (Birim kökler önce gelir)
İspatın ikinci yarısında kule $K(\zeta)$ ile başlar. Bu adım atlanamaz. $x^3 - 3x + 1$ polinomunun devirli kübik cismi $L$, çözülebilir $\mathbb{Z}/3$ grubuna sahiptir, ama $L$, $\mathbb{Q}$ üzerinde kök genişlemesi değildir (@pit:kumm-contained). Onun $\mathbb{Q} \subset \mathbb{Q}(\omega) \subset \mathbb{Q}(\omega, \zeta_9)$ kulesi, $L$'nin dışında kalan $\mathbb{Q}(\omega)$ cisminden geçer.
:::

::: check chk:kumm-criterion
1. @prop:kumm-radical-galois-closure önermesinin ispatına göre, $\mathbb{Q}(\sqrt[3]{2})$ cismini içeren, $\mathbb{Q}$ üzerinde bir kök Galois genişlemesi bulun.
2. $\mathbb{Q}$ üzerinde $f = x^4 - 2$ için, grubu 8 mertebeli $D_4$ olduğuna göre, bölüm grupları 2 mertebeli olan bir alt gruplar zinciri ve ona karşılık gelen cisimleri yazın.
3. İspatın ikinci yarısı neden $\lvert H\rvert$'nin $n$'yi bölmesine ihtiyaç duyar?
:::
