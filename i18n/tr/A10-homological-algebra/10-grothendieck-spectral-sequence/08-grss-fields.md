---
title: "Bir cisimler kulesi"
source: content/A10-homological-algebra/10-grothendieck-spectral-sequence/08-grss-fields.md
source_hash: "bb018412"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir kulenin Brauer grupları {#sec:grss-link-fields link=A5}

$k \subseteq L \subseteq M$ cisimler olsun ve $M/k$ ile $L/k$ sonlu Galois genişlemeleri olsun. $G = \operatorname{Gal}(M/k)$ ve $N = \operatorname{Gal}(M/L)$ koyun. O zaman $N$, $G$'de normaldir ve $Q = G/N$, $\operatorname{Gal}(L/k)$'dir. $G$ grubu $A = M^\times$ üzerinde etki eder ve $A^N = L^\times$'dir. @thm:grco-hilbert-90 gereğince $H^1(N, M^\times)$ grubu $0$'dır. Bu, sayfanın $q = 1$ satırıdır, dolayısıyla $n = 2$ ile @cor:grss-inflation-restriction durumundayız. $\operatorname{Br}(L/k)$'nin, $\operatorname{Br}(k)$ Brauer grubunun, $L$ üzerinde aşikâr olan sınıflardan oluşan alt grubu olduğunu ve @thm:grco-brauer gereğince $H^2(Q, L^\times)$ olduğunu anımsayın.

::: proposition prop:grss-brauer (Bir kulede Brauer grupları) {lean="none: the statement uses the Lyndon Hochschild Serre spectral sequence, which Mathlib does not have"}
Şu tam dizi vardır:
$$ 0 \to \operatorname{Br}(L/k) \to \operatorname{Br}(M/k) \to \operatorname{Br}(M/L)^Q \xrightarrow{\ d_3\ } H^3(Q, L^\times) \to H^3(G, M^\times) . $$ {#eq:grss-brauer}
Birinci dönüşüm içermedir ve ikincisi $B$'nin sınıfını $B \otimes_k L$'nin sınıfına gönderir. Bir $x \in Q$ elemanı $\operatorname{Br}(M/L)$ üzerinde şöyle etki eder: $B$'nin sınıfını, $a \in L$'nin artık $x^{-1}(a)$'nın ettiği gibi etki ettiği aynı $B$ halkasının sınıfına gönderir.
:::

::: proof
Tam dizi, ilk üç teriminde @thm:grco-brauer ile, $n = 2$ için @eq:grss-inflation-restriction dizisidir. Birinci dönüşüm şişirmedir. Bölüm 6'nın sonunda, şişirilmiş bir koçevrimin çaprazlanmış çarpımının sınıfının, koçevrimin çaprazlanmış çarpımının sınıfı olduğunu gördük, dolayısıyla dönüşüm içermedir. İkinci dönüşüm kısıtlamadır ve @exr:grss-brauer-maps bunun $[B] \mapsto [B \otimes_k L]$ olduğunu gösterir.
:::

İlk iki konumdaki tamlık şaşırtıcı değildir: $k$ üzerinde olup $L$ üzerinde aşikâr olan bir sınıf, tanım gereği $\operatorname{Br}(L/k)$'de bir sınıftır. Yeni olan üçüncü konumdur. $L$ üzerindeki hangi sınıflar $k$'den gelir? $\operatorname{Gal}(L/k)$ altında değişmez olmaları gerekir ve $d_3$ transgresyonu karşıtın biricik engelidir.

::: example ex:grss-cyclic-tower (Altta devirli bir adım)
$Q = \operatorname{Gal}(L/k)$ devirli olsun. $2$ periyodu ve Hilbert 90 teoremi gereğince $H^3(Q, L^\times) \cong H^1(Q, L^\times) = 0$'dır. Demek ki $\operatorname{Br}(M/L)^Q$'daki her sınıf, $k$ üzerindeki bir $B$ merkezî basit cebiri için $B \otimes_k L$'nin sınıfıdır. $L = \mathbb{Q}(i)$ ve $k = \mathbb{Q}$ için bu şunu söyler: $\mathbb{Q}(i)$ üzerinde, $\mathbb{Q}$'nun bir $M$ Galois genişlemesinin parçaladığı bir sınıf ancak ve ancak karmaşık eşlenik onu sabit bırakıyorsa $\mathbb{Q}$'dan gelir.
:::

::: check chk:grss-fields
1. $k$ sonlu bir cisim olsun. $H^2(C_n, M^\times) = k^\times/N(M^\times) = 0$ olduğunu biliyorsanız @eq:grss-brauer ne söyler?
2. $[M : L]$ ve $[L : k]$ dereceleri aralarında asal olsun. @prop:grss-coprime ile @eq:grss-brauer içinde $d_3 = 0$ olduğunu gösterin.
:::
