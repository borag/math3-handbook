---
title: "Alt modül teoremi"
source: content/A8-representations-of-finite-groups/09-young-tableaux/03-ytab-submodule.md
source_hash: "d1d7f9f0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, $S^\lambda$'nın indirgenemez, karakterinin de $\chi^\lambda$ olduğunu ispatlar. James'in ispatı, $M^\lambda$ üzerinde bir iç çarpımı ve Bölüm 8'in satırlar ve sütunlar hakkındaki lemmasını kullanır. Hiçbir karakter değeri gerektirmez.

## Permütasyon modülü üzerinde bir iç çarpım

$M^\lambda$'ya, tabloitlerin bir ortonormal taban olduğu iç çarpımı verin:
$$ \Big\langle \sum_{\{s\}} a_{\{s\}}\{s\}, \sum_{\{s\}} b_{\{s\}}\{s\} \Big\rangle = \sum_{\{s\}} a_{\{s\}}\overline{b_{\{s\}}} . $$
Her $\sigma \in S_n$ tabloitleri permüte eder, dolayısıyla $\langle \sigma u, \sigma v \rangle = \langle u, v \rangle$ ve $\langle \sigma u, v \rangle = \langle u, \sigma^{-1}v \rangle$ olur. $q$, $C_t$'yi tararken $q^{-1}$ de tarar ve $\varepsilon(q^{-1}) = \varepsilon(q)$'dur. Demek ki
$$ \langle \kappa_t u, v \rangle = \langle u, \kappa_t v \rangle \qquad (u, v \in M^\lambda) . $$ {#eq:ytab-self-adjoint}
Bir $U$ alt modülü için $U^\perp$ ortogonal tümleyeni bir alt modüldür ve $M^\lambda = U \oplus U^\perp$ olur (@cor:msk-unitary-complement).

## James'in alt modül teoremi

::: lemma lem:ytab-submodule (Alt modül teoremi) {lean="none: the proof needs the theory of the Specht modules, which Mathlib does not have, and is left to a later pass"}
$t$, şekli $\lambda$ olan bir Young tablosu olsun.

1. $\mu$, $n$'nin bir bölüntüsü, $s$ de şekli $\mu$ olan bir Young tablosu olsun. $s$'nin bir satırındaki iki sayı $t$'nin aynı sütununda bulunuyorsa $\kappa_t\{s\} = 0$ olur. $\mu = \lambda$ ise ve $s$'nin aynı satırındaki sayıların hiçbir ikisi $t$'nin aynı sütununda bulunmuyorsa $\kappa_t\{s\} = \pm e_t$ olur.
2. Her $u \in M^\lambda$ için $\kappa_t u$, $e_t$'nin bir katıdır.
3. $M^\lambda$'nın her $U$ alt modülü ya $S^\lambda$'yı içerir ya da $(S^\lambda)^\perp$'in içindedir.
:::

::: proof
1. $a$ ve $b$, $s$'nin bir satırında ve $t$'nin bir sütununda birlikte bulunsun. O zaman $\tau = (a\ b)$, $C_t$'dedir ve $\tau\{s\} = \{s\}$ olur. $p_1, \dots, p_m$, $\{1, \tau\}$'nun $C_t$'deki sol yan kümelerinin temsilcileri olsun. $\varepsilon(p_i\tau) = -\varepsilon(p_i)$ olduğundan
$$ \kappa_t = \sum_i \varepsilon(p_i)\,p_i(1 - \tau), \qquad \kappa_t\{s\} = \sum_i \varepsilon(p_i)\,p_i(\{s\} - \tau\{s\}) = 0 . $$
Şimdi $\mu = \lambda$ olsun ve $s$'nin aynı satırındaki sayıların hiçbir ikisi $t$'nin aynı sütununda bulunmasın. @lem:symr-row-column lemmasının 2. maddesi gereğince her $i$ için $s$'nin $i$ satırındaki sayılar, her birinde bir tane olmak üzere, $t$'nin $1, \dots, \lambda_i$ sütunlarındadır. Demek ki $t$'nin $c$ sütunu, $s$'nin $1, \dots, \lambda'_c$ satırlarının her birinden bir sayı içerir. $q \in C_t$, her sütunda, $s$'nin $i$ satırından gelen sayıyı $i$ satırına taşısın. O zaman $qt$ ile $s$'nin satırları aynıdır, dolayısıyla $\{s\} = q\{t\}$ olur. @lem:ytab-polytabloid-action gereğince $\kappa_t\{s\} = \kappa_t q\{t\} = \varepsilon(q)e_t$ olur.
2. $u$'yu tabloitlerin bir bileşimi olarak yazın ve madde 1'i her birine uygulayın.
3. Önce bir $u \in U$ ve bir $t$ tablosu için $\kappa_t u \ne 0$ olduğunu varsayın. Madde 2 gereğince $c \ne 0$ olmak üzere $\kappa_t u = ce_t$ olur. $U$ bir alt modül olduğundan $\kappa_t u \in U$, dolayısıyla $e_t \in U$ olur. O zaman $U$ her $\sigma e_t = e_{\sigma t}$'yi içerir, dolayısıyla $S^\lambda \subseteq U$ olur. Aksi hâlde bütün $u \in U$ ve bütün $t$ için $\kappa_t u = 0$'dır. @eq:ytab-self-adjoint eşitliğinden $\langle u, e_t \rangle = \langle u, \kappa_t\{t\} \rangle = \langle \kappa_t u, \{t\} \rangle = 0$ olur. Demek ki $U \subseteq (S^\lambda)^\perp$'tir.
:::

## Specht modülleri indirgenemez modüllerdir

::: theorem thm:ytab-irreducible (Specht modülleri indirgenemezdir) {lean="none: the proof needs the theory of the Specht modules, which Mathlib does not have, and is left to a later pass"}
$\lambda$ ve $\mu$, $n$'nin bölüntüleri olsun.

1. $S^\lambda$ indirgenemezdir.
2. Sıfırdan farklı bir $S^\lambda \to M^\mu$ homomorfizması varsa $\lambda \trianglerighteq \mu$ olur.
3. $S^\lambda$'nın karakteri $\chi^\lambda$'dır. Dolayısıyla $S^\lambda$'ların hiçbir ikisi denk değildir ve $S_n$'nin her indirgenemez temsili bunlardan tam olarak birine denktir.
:::

::: proof
1. $U$, $S^\lambda$'nın bir alt modülü olsun. @lem:ytab-submodule lemmasının 3. maddesi gereğince ya $U = S^\lambda$'dır ya da $U \subseteq S^\lambda \cap (S^\lambda)^\perp = 0$ olur.
2. $\theta: S^\lambda \to M^\mu$ sıfırdan farklı bir homomorfizma olsun. Onu, ikinci toplam terimi üzerinde $0$ alarak $M^\lambda = S^\lambda \oplus (S^\lambda)^\perp$'e genişletin. $e_t$'ler $S^\lambda$'yı gerer, dolayısıyla bir $t$ için $\theta(e_t) \ne 0$'dır ve $\theta(e_t) = \theta(\kappa_t\{t\}) = \kappa_t\theta(\{t\})$ olur. $\theta(\{t\})$'yi şekli $\mu$ olan tabloitlerin bir bileşimi olarak yazın. O zaman bunlardan en az biri, $\{s\}$, için $\kappa_t\{s\} \ne 0$'dır. @lem:ytab-submodule lemmasının 1. maddesi gereğince $s$'nin aynı satırındaki sayıların hiçbir ikisi $t$'nin aynı sütununda bulunmaz. @lem:symr-row-column lemmasının 1. maddesini, oradaki $t$ doldurması yerine $s$ ile kullanınca $\lambda \trianglerighteq \mu$ elde ederiz.
3. $\psi^\lambda$, $S^\lambda$'nın karakteri olsun. $\psi^\lambda$, $\xi^\mu$'nün bir indirgenemez bileşeni ise Maschke teoremi gereğince $M^\mu$'nün $S^\lambda$'ya izomorf bir alt modülü vardır ve madde 2, $\lambda \trianglerighteq \mu$ verir. Demek ki $\psi^\lambda = \psi^\nu$ ise $S^\nu \subseteq M^\nu$ olması $\lambda \trianglerighteq \nu$ verir; aynı biçimde $\nu \trianglerighteq \lambda$ ve $\lambda = \nu$ olur. Şimdi bölüntüleri azalan sözlük sırasıyla alın; bu sıra, $\nu \triangleright \lambda$ olduğunda $\nu$'yü $\lambda$'dan önce yazar (@sec:symr-dominance). $\lambda$'dan önceki bütün $\nu$'ler için $\psi^\nu = \chi^\nu$ olduğunu varsayın. $S^\lambda \subseteq M^\lambda$ olduğundan $\psi^\lambda$, $\xi^\lambda$'nın bir indirgenemez bileşenidir. @prop:symr-triangular gereğince bu ya $\chi^\lambda$'dır ya da $\nu \triangleright \lambda$ olan bir $\chi^\nu$'dür. İkinci durumda $\nu \ne \lambda$ ile $\psi^\lambda = \chi^\nu = \psi^\nu$ olur ve bu olanaksızdır. Demek ki bütün $\lambda$'lar için $\psi^\lambda = \chi^\lambda$'dır. Son iddia @thm:symr-irreducibles teoreminden çıkar.
:::

Demek ki $M^\lambda = S^\lambda \oplus (S^\lambda)^\perp$'tir; burada $S^\lambda$'nın karakteri $\chi^\lambda$, $(S^\lambda)^\perp$'in karakteri $\xi^\lambda - \chi^\lambda$'dır. $\lambda = (2, 1)$ için $M^{(2, 1)} = \mathbb{C}^3$'tür ve $S^{(2, 1)}$, koordinatlarının toplamı $0$ olan vektörlerin düzlemidir; tümleyeni $(1, 1, 1)$'in gerdiği doğrudur.

## Rasyonel matrisler

::: corollary cor:ytab-rational (Rasyonel temsiller) {lean="none: the proof needs the theory of the Specht modules, which Mathlib does not have, and is left to a later pass"}
$S_n$'nin $\mathbb{C}$ üzerindeki her indirgenemez temsili, elemanları rasyonel sayılar olan matrislerle verilen bir temsile denktir.
:::

::: proof
@thm:ytab-irreducible gereğince $S^\lambda$'yı ele almak yeter. Politabloitler $S^\lambda$'yı gerer, dolayısıyla bunların bazıları, $e_{t_1}, \dots, e_{t_d}$, bir taban oluşturur. $A$, sütunları bunların tabloitler tabanındaki koordinatları olan matris olsun; elemanları tam sayıdır ve rankı $d$'dir. $A$'nın, tersinir bir $A_0$ matrisi oluşturan $d$ satırını seçin. $\sigma \in S_n$ için $\sigma e_{t_k} = e_{\sigma t_k}$ vektörünün $b$ koordinatları tam sayıdır ve $c$, bu tabandaki koordinatları olmak üzere $b = Ac$ olur. O zaman, $b_0$ $b$'nin seçilen satırlarından oluşmak üzere, $c = A_0^{-1}b_0$ olur. Cramer kuralı gereğince $c$ rasyoneldir.
:::

Bu kısımdaki ispatlar, aynı iç çarpımla, $\mathbb{Q}$ üzerinde de kelimesi kelimesine geçerlidir. Karakteristiği $p$ olan bir cisim üzerinde iç çarpım $S^\lambda$ üzerinde sıfır olabilir ve teoremin 1. maddesi geçersiz olabilir; Bölüm 11 bu tür cisimleri inceler (@exr:ytab-submodule-field).

::: check chk:ytab-submodule
1. $t = 12|3$ ve $s = 13|2$ olsun. $\kappa_t\{s\}$'yi hesaplayın ve @lem:ytab-submodule lemmasının 1. maddesini kontrol edin.
2. @thm:ytab-irreducible teoreminin 2. maddesini kullanarak $M^{(2, 2)}$'nin $S^{(2, 1, 1)}$'e izomorf bir alt modülü olmadığını gösterin.
3. $\lambda = (n - 1, 1)$ için $(S^\lambda)^\perp$'i bulun.
:::
