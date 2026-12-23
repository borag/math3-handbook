---
title: Argüman ilkesi
source: content/N5-complex-analysis/07-argument-principle/02-argp-principle.md
source_hash: "8f28dc9e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f'/f$ fonksiyonunun rezidüsü, bir sıfırda sıfırın mertebesine, bir kutupta ise kutbun mertebesinin eksi işaretlisine eşittir. Rezidü teoremi bunları toplar. Sonuç, kapalı bir eğrinin içindeki sıfır sayısı ile kutup sayısının farkını sayar ve @eq:argp-substitution bu sayıyı görüntü eğrisinin $0$ etrafındaki dolanımına çevirir.

## Teorem

::: theorem thm:argp-argument-principle (Argüman ilkesi) {lean="none: rests on thm:res-residue-theorem"}
$U$ açık olsun. $f$, $U$ üzerinde meromorf olsun ve $U$'nun hiçbir bileşeninde özdeş olarak $0$ olmasın. $\Gamma$, $U$ içinde, $f$'nin hiçbir sıfırından ve hiçbir kutbundan geçmeyen bir döngü olsun ve her $w \notin U$ için $n(\Gamma, w) = 0$ olsun. O zaman $f$'nin $n(\Gamma, c) \ne 0$ olan yalnızca sonlu sayıda sıfırı ve kutbu $c$ vardır ve
$$ \frac{1}{2\pi i} \oint_\Gamma \frac{f'(z)}{f(z)} \, dz = \sum_{a} n(\Gamma, a) \, m_a - \sum_{b} n(\Gamma, b) \, m_b , $$ {#eq:argp-principle}
olur. Burada $a$, $f$'nin sıfırları üzerinden, $b$ ise kutupları üzerinden değişir; $m_a$ ve $m_b$ bunların mertebeleridir.
:::

::: proof
$K$, $\Gamma^*$ izi ile $n(\Gamma, w) \ne 0$ olan $w \notin \Gamma^*$ noktalarının kümesinin birleşimi olsun. İndis $\Gamma^*$ dışında yerel sabittir (@thm:cint-index-integer), bu yüzden $K$'nın tümleyeni açıktır ve $K$ kapalıdır. İndis sınırsız bileşen üzerinde $0$ olduğundan $K$ sınırlıdır. Demek ki $K$ kompakttır ve $\Gamma$ üzerindeki varsayım gereğince $K \subseteq U$ olur.

$Z$, $f$'nin sıfırları ve kutuplarının kümesi olsun. $Z$'nin $U$ içinde yığılma noktası yoktur, bu yüzden $K$ içindeki kısmı sonludur: sonsuz bir kısım @thm:cpt-heine-borel gereğince $K$ içinde bir yığılma noktasına sahip olurdu. $Z \setminus K$ kümesi $U$ içinde kapalıdır, bu yüzden $U' = U \setminus (Z \setminus K)$ açıktır. $\Gamma$ döngüsü $U'$ içinde yer alır ve her $w \notin U'$ için $n(\Gamma, w) = 0$ olur, çünkü böyle bir $w$ ya $U$'nun dışındadır ya da $K$'nın dışındadır.

$U'$ üzerinde $f'/f$ fonksiyonu, $S = Z \cap K$ sonlu kümesi dışında holomorftur. Rezidü teoremi (@thm:res-residue-theorem) gereğince
$$ \frac{1}{2\pi i} \oint_\Gamma \frac{f'}{f} \, dz = \sum_{c \in S} n(\Gamma, c) \operatorname{Res}(f'/f, c) . $$
@prop:argp-log-derivative-residues gereğince rezidü, bir sıfırda $m_c$, bir kutupta $-m_c$ olur. $Z$'nin $K$ dışındaki noktalarının indisi $0$ olduğundan onları eklemek hiçbir şeyi değiştirmez ve toplam @eq:argp-principle eşitliğini verir.
:::

@thm:argp-argument-principle teoremine **argüman ilkesi** (argument principle) deriz. Çoğu kullanımda $\Gamma$, $\bar D \subseteq U$ olan sınırlı bir $D$ bölgesinin etrafında saat yönünün tersine bir kez dönen kapalı bir $\gamma$ eğrisidir. İndis $D$ üzerinde $1$, $\bar D$ dışında $0$ olduğundan
$$ \frac{1}{2\pi i} \oint_\gamma \frac{f'(z)}{f(z)} \, dz = Z_f - P_f , $$ {#eq:argp-inside}
olur. Burada $Z_f$ ve $P_f$, $f$'nin $D$ içindeki sıfırlarının ve kutuplarının sayısıdır ve her biri mertebesiyle sayılır. Holomorf bir $f$ için integral yalnızca sıfırları sayar.

## Argümanın değişimi

@eq:argp-substitution gereğince, $f'/f$ fonksiyonunun $\gamma$ boyunca integrali, $dw/w$ ifadesinin $f \circ \gamma$ görüntü eğrisi boyunca integraline eşittir. Bu, $f \circ \gamma$ eğrisinin $0$ etrafındaki indisinin $2\pi i$ katıdır (@def:cint-index). Yani
$$ Z_f - P_f = n(f \circ \gamma, 0) = \frac{1}{2\pi} \Delta_\gamma \arg f . $$ {#eq:argp-winding}
$\gamma$ içindeki sıfır sayısı ile kutup sayısının farkı, $t$ parametre aralığını dolaşırken $f(\gamma(t))$ noktasının $0$ etrafında kaç kez döndüğüne eşittir. Ad buradan gelir. @fig:argp-count, birim çemberin içinde iki, dışında bir sıfırı olan bir üçüncü dereceden polinomu ve çemberin görüntüsünü gösteriyor.

::: figure fig:argp-count {fig=n5-argp-count width=1}
(a) $f(z) = (z - 1/2)(z + 2i/5)(z - 9/5)$ fonksiyonunun $1/2$, $-2i/5$ ve $9/5$ sıfırları; ikisi birim çemberin içindedir. (b) Birim çemberin $f$ altındaki görüntüsü, saat yönünün tersine çizilmiştir. Pozitif gerçek ışını iki kez, ikisinde de aşağıdan yukarıya doğru keser, bu yüzden $0$ etrafında iki kez dolanır.
:::

İndis, Bölüm 3'teki gibi resimden okunabilir. $0$ noktasından çıkan ve görüntü eğrisinin sonlu sayıda noktada, hiçbir zaman bir teğet boyunca olmayacak biçimde kestiği bir ışın alın. Saat yönünün tersindeki kesişimleri $+1$, diğerlerini $-1$ diye sayın. Toplam indistir. @fig:argp-count içinde pozitif gerçek ışının iki kesişimi de saat yönünün tersindedir ve sayı $2$ olur.

Aynı düşünce, $f$'nin $\gamma^*$ üzerinde almadığı bir $w$ değeri için $f - w$ fonksiyonuna da uygulanır. $f$, $U$ üzerinde holomorf ise
$$ \frac{1}{2\pi i} \oint_\gamma \frac{f'(z)}{f(z) - w} \, dz = n(f \circ \gamma, w) $$ {#eq:argp-w-points}
değeri, $D$ içindeki $f(z) = w$ çözümlerinin sayısıdır ve her çözüm mertebesiyle sayılır. $w$ görüntü eğrisinin tümleyeninin bir bileşeni içinde hareket ederken bu sayı sabittir; bunu @thm:cint-index-integer sağlar.

::: example ex:argp-opening-cubic (Büyük bir çember üzerinde üçüncü dereceden polinom)
Bölümün açılışındaki gibi $p(z) = z^3 - z + 1/2$ ve $\gamma = C(0, 3/2)$ olsun. Çember üzerinde $|z^3| = 27/8$ ve $|-z + 1/2| \le 2$ olur. Böylece $|u(z)| \le 16/27 < 1$ olmak üzere $p(z) = z^3 (1 + u(z))$ yazılır. $z^3$'ün argümanı $6\pi$ artar. $1 + u(z)$'nin argümanı ilk değerine döner, çünkü $1 + u(z)$ fonksiyonu $D(1, 1)$ diskinde kalır ve bu diskte sürekli bir argüman $(-\pi/2, \pi/2)$ aralığındadır. Yani $\Delta_\gamma \arg p = 6\pi$ olur ve $p$'nin $D(0, 3/2)$ içinde üç sıfırı vardır.
:::

Bu örnekteki düşünce, bir sonraki kısımdaki Rouché teoreminin ispatıdır.

::: pitfall
Argüman ilkesi sıfırları mertebeleriyle sayar. $z^2$ fonksiyonunun $0$'da tek bir sıfırı vardır, ama $\frac{1}{2\pi i} \oint_{C(0, 1)} \frac{2z}{z^2} \, dz = 2$ olur. İlke ayrıca $f$'nin eğri üzerinde ne sıfırı ne de kutbu olmasını ister: $C(0, 1)$ üzerinde $f(z) = z - 1$ için integral yoktur.
:::

::: check chk:argp-principle
1. $f(z) = \tan z$ için $\frac{1}{2\pi i} \oint_{C(0, 4)} \frac{f'}{f} \, dz$ değerini hesaplayın.
2. $p$, derecesi $n$ olan bir polinom olsun. Yeterince büyük her $R$ için $\frac{1}{2\pi i} \oint_{C(0, R)} \frac{p'}{p} \, dz = n$ olduğunu gösterin.
3. $f(z) = z^5 + 1/10$ altında $C(0, 1)$ çemberinin görüntüsü $0$ etrafında kaç kez dolanır?
:::
