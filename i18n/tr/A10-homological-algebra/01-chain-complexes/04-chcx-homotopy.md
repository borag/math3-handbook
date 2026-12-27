---
title: "Homotopi"
source: content/A10-homological-algebra/01-chain-complexes/04-chcx-homotopy.md
source_hash: "186e09e8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Homotopiler

$\mathbb{Q}$ üzerinde türevin, formlar üzerinde bir tersi vardır: integral alın. $s(x^n\,dx) = x^{n+1}/(n+1)$ olsun. O zaman $\mathbb{Q}[x]\,dx$ üzerinde $ds = 1$, $\mathbb{Q}[x]$ üzerinde $sd(g) = g - g(0)$'dır. Bu iki formül, bütün dereceler için tek bir eşitliktir ve bu eşitlik geriye yalnızca sabitlerin kaldığını ispatlar.

::: definition def:chcx-homotopy (Homotopi)
$f, g\colon A \to B$ bir toplamsal kategoride komplekslerin morfizmaları olsun. $g$'den $f$'ye bir **kompleks morfizmaları arasında homotopi** (homotopy between morphisms of complexes), bütün $i \in \mathbb{Z}$ için $s^i\colon A^i \to B^{i-1}$ morfizmalarından oluşan ve her $i$ için şunu sağlayan bir ailedir:
$$ f^i - g^i = d_B^{i-1} s^i + s^{i+1} d_A^i $$ {#eq:chcx-homotopy}
Böyle bir homotopi varsa $f$ ile $g$'ye *homotop* denir.
:::

::: lean def:chcx-homotopy
:::

Kısaca $f - g = ds + sd$'dir. $s^i$'ler $d$ ile değişmeli olmayabilir. Bunlar @fig:chcx-homotopy içindeki köşegen oklardır.

::: figure fig:chcx-homotopy {fig=a10-chcx-homotopy width=0.95}
Bir homotopi. $f^i - g^i$ farkı, $A^i$'den $B^i$'ye bir köşegen oktan geçen iki yolun toplamıdır: önce $s^i$ sonra $d$ ya da önce $d$ sonra $s^{i+1}$.
:::

::: proposition prop:chcx-homotopy-cohomology (Homotop morfizmalar kohomolojide aynıdır)
$\mathcal{A}$ bir Abel kategorisi ve $f, g\colon A \to B$ homotop olsun. O zaman her $i$ için $H^i(f) = H^i(g)$ olur.
:::

::: lean prop:chcx-homotopy-cohomology
:::

Bunun nedeni, $sd$'nin bir koçevrim üzerinde $0$ olması ve $ds$'nin değerlerinin kosınırlarda olmasıdır. @exr:chcx-homotopy-cohomology ispatı ister.

::: proposition prop:chcx-homotopy-ideal (Homotopi ve bileşke)
Homotop olmak, $\operatorname{Hom}_{\mathsf{Ch}(\mathcal{A})}(A, B)$ üzerinde bir denklik bağıntısıdır. $f, g\colon A \to B$, $s$ ile homotop ise komplekslerin bütün $e\colon A' \to A$ ve $h\colon B \to B'$ morfizmaları için $hfe$ ile $hge$, $hse$ ile homotoptur. $0$'a homotop olan morfizmalar bir alt grup oluşturur.
:::

::: proof
$f - g = ds + sd$ ve $g - g' = ds' + s'd$ ise $g - f = d(-s) + (-s)d$ ve $f - g' = d(s + s') + (s + s')d$ olur. Ayrıca $f - f = d0 + 0d$'dir. $h$ ve $e$, $d$ ile değişmeli olduğundan $h(ds + sd)e = d(hse) + (hse)d$ olur. $ds + sd$ morfizmaları fark alma altında kapalıdır.
:::

::: lean prop:chcx-homotopy-ideal
:::

## Homotopi kategorisi

::: definition def:chcx-homotopy-category (Homotopi kategorisi)
$\mathsf{K}(\mathcal{A})$ **komplekslerin homotopi kategorisi** (homotopy category of complexes), nesneleri $\mathcal{A}$'daki kompleksler olan kategoridir; $\operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(A, B)$ ise $\operatorname{Hom}_{\mathsf{Ch}(\mathcal{A})}(A, B)$ grubunun, $0$'a homotop olan morfizmalara göre bölüm grubudur. Komplekslerin bir morfizması $\mathsf{K}(\mathcal{A})$'da bir izomorfizma ise ona *homotopi denkliği* denir. $1_C$, $0$'a homotop ise $C$ kompleksine **büzülebilir kompleks** (contractible complex) denir.
:::

::: lean def:chcx-homotopy-category
:::

Bileşke @prop:chcx-homotopy-ideal gereğince iyi tanımlıdır ve $\mathsf{K}(\mathcal{A})$, biçarpımları $\mathsf{Ch}(\mathcal{A})$'nınkiler olan bir toplamsal kategoridir. Demek ki $gf$ ve $fg$ birim morfizmalara homotop olacak biçimde bir $g\colon B \to A$ varsa $f\colon A \to B$ bir homotopi denkliğidir. Bir kompleks, ancak ve ancak $\mathsf{K}(\mathcal{A})$'da $0$'a izomorf ise büzülebilirdir. @prop:chcx-homotopy-cohomology gereğince kohomoloji, $\mathsf{K}(\mathcal{A})$ üzerinde bir funktördür. $\mathsf{Ch}^+$, $\mathsf{Ch}^-$ ve $\mathsf{Ch}^b$ için $\mathsf{K}^+(\mathcal{A})$, $\mathsf{K}^-(\mathcal{A})$ ve $\mathsf{K}^b(\mathcal{A})$ tam alt kategorilerini elde ederiz.

::: example ex:chcx-contractions (İki denklik ve mertebesi iki olan bir sınıf)
1. $C$, $\mathbb{Q}$ üzerindeki türev olsun ve $\mathbb{Q}$, $0$ derecesinde tek bir terimi olan kompleks olsun. $i\colon \mathbb{Q} \to C$ sabitlerin içermesi, $q\colon C \to \mathbb{Q}$ da $0$'daki değer olsun. O zaman $qi = 1$ ve $s$ yukarıdaki integral alma olmak üzere $1 - iq = ds + sd$'dir. Demek ki $C$ ile $\mathbb{Q}$, $\mathsf{K}$'de izomorftur.
2. $C$ üçgen (@eq:exsq-triangle) olsun ve $g\colon C \to C$ her köşeyi $v_0$'a, ayrıtları ve yüzü $0$'a göndersin. $s(v_1) = e_{01}$, $s(v_2) = e_{02}$, $s(e_{12}) = f$ ve öteki taban elemanları üzerinde $s = 0$ alın. O zaman $1 - g = ds + sd$'dir. Örneğin $e_{12}$ üzerinde sağ taraf $d(f) + s(v_2 - v_1) = (e_{12} - e_{02} + e_{01}) + e_{02} - e_{01} = e_{12}$'dir. Homotopi, üçgeni ayrıtları boyunca $v_0$ köşesine çeker.
3. $C$, $0$ ve $1$ derecelerinde $\mathbb{Z} \xrightarrow{2} \mathbb{Z}$ olsun. Bir $C \to C$ morfizması, $2a = 2b$ olan bir $(a, b)$ tam sayı ikilisidir, dolayısıyla tek bir $a$ tam sayısıdır. Bir homotopi, tek bir $s\colon C^1 \to C^0$ tam sayısıdır ve iki derecede de $ds + sd = 2s$'dir. Demek ki $\operatorname{Hom}_{\mathsf{K}(\mathsf{Ab})}(C, C) = \mathbb{Z}/2$'dir.
:::

Bir $F\colon \mathcal{A} \to \mathcal{B}$ toplamsal funktörü bir komplekse terim terim uygulanır. @eq:chcx-homotopy eşitliğini $F(s)$ için olan aynı eşitliğe dönüştürür.

::: proposition prop:chcx-additive-homotopy (Toplamsal funktörler homotopileri korur)
$F\colon \mathcal{A} \to \mathcal{B}$ toplamsal olsun. $f$ ile $g$, $s$ ile homotop ise $F(f)$ ile $F(g)$, $F(s)$ ile homotoptur. Demek ki $F$ bir $\mathsf{K}(\mathcal{A}) \to \mathsf{K}(\mathcal{B})$ funktörü indükler. Bu funktör homotopi denkliklerini ve büzülebilir kompleksleri korur.
:::

::: proof
Bir toplamsal funktör toplamları ve bileşkeleri korur, dolayısıyla $F(f) - F(g) = dF(s) + F(s)d$ olur.
:::

::: lean prop:chcx-additive-homotopy
:::

Bu, @sec:chcx-opening kısmının birinci sorusunu yanıtlar. Kohomolojideki bir eşitliğin nedeni bir homotopi ise eşitlik her toplamsal funktörden sonra kalır. Örneğin üçgeni herhangi bir $M$ değişmeli grubuyla tensörlemek, homolojisi $0$ derecesinde $M$, başka yerlerde $0$ olan bir kompleks verir.

::: check chk:chcx-homotopy
1. @ex:chcx-contractions örneğinin 2. maddesinde $1 - g = ds + sd$ eşitliğini $v_1$ üzerinde ve $f$ yüzü üzerinde kontrol edin.
2. $C$, $\mathbb{Z} \xrightarrow{n} \mathbb{Z}$ olsun. $n = 1$ için ve $n = 0$ için $\operatorname{Hom}_{\mathsf{K}(\mathsf{Ab})}(C, C)$ nedir?
3. Bir Abel kategorisinde büzülebilir bir kompleks asiklik midir?
:::
