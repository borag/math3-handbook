---
title: "Gerçek grup cebiri ve Schur indeksi"
source: content/A8-representations-of-finite-groups/10-frobenius-schur/06-fsi-real-algebra.md
source_hash: "e1463c0d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Gerçek modüller ve karmaşıklaştırmaları

@thm:msk-maschke gereğince $\mathbb{R}[G]$ yarı basittir. A6, $\mathbb{R}[S_3] \cong \mathbb{R} \times \mathbb{R} \times M_2(\mathbb{R})$ (A6, @prop:artw-cs3) ve $\mathbb{R}[Q_8] \cong \mathbb{R}^4 \times \mathbb{H}$ (A6, @prop:artw-rq8) olduğunu buldu. Üç tip bu çarpanları açıklar.

Gerçek bir $W$ temsili için $W_{\mathbb{C}} = \mathbb{C} \otimes_{\mathbb{R}} W$ alın. $W$'nin gerçek bir tabanı, $W_{\mathbb{C}}$'nin aynı matrisleri veren karmaşık bir tabanıdır, dolayısıyla karakterler aynıdır. $U \to W$ örgüleyen dönüşümleri, katsayıları gerçek olan $f\rho_U(g) = \rho_W(g)f$ doğrusal denklemlerinin çözümleridir. Gerçek bir doğrusal sistemin karmaşık çözümleri, gerçek çözümlerinin karmaşık katsayılı doğrusal bileşimleridir. Demek ki
$$ \operatorname{Hom}_{\mathbb{C}G}(U_{\mathbb{C}}, W_{\mathbb{C}}) \cong \mathbb{C} \otimes_{\mathbb{R}} \operatorname{Hom}_{\mathbb{R}G}(U, W) , $$ {#eq:fsi-hom-complex}
ve $U = W$ için bu bir cebir izomorfizmasıdır.

::: theorem thm:fsi-real-wedderburn (Gerçek grup cebiri) {lean="none: Mathlib has the Wedderburn-Artin theorem but not the decomposition of the real group algebra of a finite group, and the proof is left to a later pass"}
$\chi_1, \dots, \chi_a$, $G$'nin gerçek tipli, $\psi_1, \dots, \psi_b$ ise kuaterniyonik tipli indirgenemez karakterleri olsun; $\{\theta_1, \overline{\theta_1}\}, \dots, \{\theta_c, \overline{\theta_c}\}$ de karmaşık tipli karakterlerin çiftleri olsun. O zaman
$$ \mathbb{R}[G] \cong \prod_{s = 1}^{a} M_{\chi_s(1)}(\mathbb{R}) \times \prod_{t = 1}^{b} M_{\psi_t(1)/2}(\mathbb{H}) \times \prod_{u = 1}^{c} M_{\theta_u(1)}(\mathbb{C}) . $$
:::

::: proof
A6, @thm:artw-artin-wedderburn gereğince $\mathbb{R}[G] \cong \prod_i M_{n_i}(D_i)$ olur; burada $W_i$ basit modülleri tarar, $n_i$, $W_i$'nin $\mathbb{R}[G]$'deki kopyalarının sayısıdır ve $D_i$, $E_i = \operatorname{End}_{\mathbb{R}G}(W_i)$ bölme cebirinin karşıt halkasıdır. A6, @thm:csa-frobenius gereğince $E_i$; $\mathbb{R}$, $\mathbb{C}$ ya da $\mathbb{H}$'dir ve bunların her biri kendi karşıt halkasına izomorftur; $\mathbb{H}$ için izomorfizma eşlenik almadır. $E = \operatorname{End}(W)$ olan basit bir $W$ için @eq:fsi-hom-complex, $\operatorname{End}(W_{\mathbb{C}}) \cong \mathbb{C} \otimes E$ verir. Birbirinden farklı indirgenemez $V_k$'ler için $W_{\mathbb{C}} \cong \bigoplus_k V_k^{m_k}$ ise bu endomorfizma cebirinin boyutu $\sum_k m_k^2$'dir.

$E = \mathbb{R}$ ise $\sum m_k^2 = 1$'dir, dolayısıyla $W_{\mathbb{C}}$ indirgenemezdir. Matrisleri gerçektir, dolayısıyla gerçek tiplidir.

$E = \mathbb{C}$ ise $\sum m_k^2 = 2$'dir, dolayısıyla $V_1 \not\cong V_2$ olmak üzere $W_{\mathbb{C}} = V_1 \oplus V_2$ olur. $c(z \otimes w) = \overline{z} \otimes w$ dönüşümü eşlenik doğrusaldır, $G$ ile değişmelidir ve sabit bıraktığı vektörler tam olarak $W$'nin elemanlarıdır. Demek ki $c(V_1)$, karakteri $\overline{\chi_{V_1}}$ olan bir alt temsildir. $\chi_{V_1}$ gerçek olsaydı $c(V_1) = V_1$ olurdu ve $W \cap V_1$, $W$'nin gerçek bir alt temsili olurdu. Bu alt temsil, $v \in V_1$ için $v + c(v)$ ve $i(v - c(v))$'yi içerir, dolayısıyla $0$ değildir; $W$, $W_{\mathbb{C}}$'yi gerdiğinden $W$ de değildir. $W$ basit olduğundan bu olanaksızdır. Demek ki $V_1$ karmaşık tiplidir ve $\chi_{V_2} = \overline{\chi_{V_1}}$ olur.

$E = \mathbb{H}$ ise A6, @prop:csa-h-tensor-c gereğince $\operatorname{End}(W_{\mathbb{C}}) \cong \mathbb{C} \otimes \mathbb{H} \cong M_2(\mathbb{C})$ olur. Bu cebir değişmeli değildir, dolayısıyla $W_{\mathbb{C}} \cong V \oplus V$'dir ve $V$'nin karakteri, gerçek değerli $\frac{1}{2}\chi_W$ karakteridir.

Her indirgenemez $V$, $\mathbb{C}[G] = \bigoplus_i (W_i)_{\mathbb{C}}^{n_i}$ içinde geçer ve @eq:fsi-hom-complex gereğince yalnızca bir $(W_i)_{\mathbb{C}}$ içinde geçer. $V$ gerçek tipliyse, $U$ basit ve $\operatorname{End}(U) = \mathbb{R}$ olmak üzere $V = U_{\mathbb{C}}$'dir. Demek ki $E = \mathbb{H}$ durumundaki $V$ kuaterniyonik tiplidir ve üç durum üç tipe karşılık gelir. @thm:msk-regular gereğince $V$, $\mathbb{C}[G]$'de $\chi_V(1)$ kez geçer. Demek ki ilk iki durumda $n_i = \chi_V(1)$, üçüncüde $2n_i = \chi_V(1)$ olur.
:::

$Q_8$ için bu, A6'daki gibi $\mathbb{R}[Q_8] \cong \mathbb{R}^4 \times \mathbb{H}$ ve $\mathbb{C}[Q_8] \cong \mathbb{C}^4 \times M_2(\mathbb{C})$ verir (@fig:fsi-real-algebra). Ayrıca $\mathbb{R}[C_3] \cong \mathbb{R} \times \mathbb{C}$'dir; burada $\mathbb{C}$, @fig:fsi-rotation içindeki düzlem üzerinde etki eder. $A_4$ için $\mathbb{R}[A_4] \cong \mathbb{R} \times \mathbb{C} \times M_3(\mathbb{R})$ ve $12 = 1 + 2 + 9$ elde ederiz.

::: figure fig:fsi-real-algebra {fig=a8-fsi-real-algebra width=0.95}
$\mathbb{R}[Q_8] \cong \mathbb{R}^4 \times \mathbb{H}$ (üstte) ve $\mathbb{C}[Q_8] \cong \mathbb{C}^4 \times M_2(\mathbb{C})$ (altta) cebirlerinin blokları. $\mathbb{C}$ üzerinde $\psi$'nin $\mathbb{H}$ bloğu $M_2(\mathbb{C})$'ye dönüşür.
:::

## Gerçek formlar tektir

$V$'nin bir *gerçek formu*, $U_{\mathbb{C}} \cong V$ olan gerçek bir $U$ temsilidir. $V$ gerçek tipli bir indirgenemez temsil, $\rho, \rho' : G \to \mathrm{GL}_n(\mathbb{R})$ de onun iki gerçek formu olsun; bunları $f, f' : \mathbb{R}[G] \to M_n(\mathbb{R})$ cebir homomorfizmalarına genişletin. @thm:chor-central-idempotents teoremindeki $e_\chi$ idempotenti gerçektir, $f$ ve $f'$ de onu $1$'e gönderir. Demek ki $f(x) = f(e_\chi x)$ olur; aynısı $f'$ için de geçerlidir. $A = e_\chi\mathbb{R}[G]$ ideali, @thm:fsi-real-wedderburn teoreminin $\chi$ için verdiği $M_n(\mathbb{R})$ çarpanıdır, çünkü $e_\chi$ ile bu çarpanın birimi her indirgenemez temsil üzerinde aynı biçimde etki eder. $A$ üzerindeki $f$ ve $f'$ için Skolem-Noether teoremi (A6, @thm:csa-skolem-noether) gereğince, $A$ üzerinde $f'(x) = uf(x)u^{-1}$ olan bir $u \in \mathrm{GL}_n(\mathbb{R})$ vardır. $x = e_\chi g$ ile bu, $\rho'(g) = u\rho(g)u^{-1}$ verir.

## Schur indeksi

$\mathbb{C}$'nin bir $F$ alt cismi, bir temsilin karakterinin değerlerini içerse bile, temsil $F$ üzerindeki matrislerle yazılamayabilir. Schur bu engeli bir tam sayıyla ölçtü [@schur1906].

::: definition def:fsi-schur-index (Schur indeksi)
$\chi$, $G$'nin bir indirgenemez karakteri ve $F \subseteq \mathbb{C}$, $\chi$'nin bütün değerlerini içeren bir cisim olsun. $m\chi$'nin $F$ üzerindeki bir temsilin karakteri olduğu en küçük $m \ge 1$ sayısına $\chi$'nin **Schur indeksi** (Schur index) denir ve $m_F(\chi)$ ile gösterilir.
:::

::: lean def:fsi-schur-index
:::

Böyle bir $m$ vardır ve $m_F(\chi) \le \chi(1)$'dir. Gerçekten $\chi(g^{-1}) = \overline{\chi(g)} \in F$, dolayısıyla $e_\chi \in F[G]$ olur. $F[G]e_\chi$ sol ideali $F$ üzerinde bir temsildir. $\mathbb{C}$ üzerinde bu, @thm:chor-central-idempotents ve @thm:msk-regular gereğince $V$'nin $\chi(1)$ kopyasını içeren $\mathbb{C}[G]e_\chi$'ye dönüşür. Schur, $m_F(\chi)$'nin $\chi(1)$'i böldüğünü ispatladı [@schur1906].

Gerçek değerli bir $\chi$ için $m_{\mathbb{R}}(\chi)$, gerçek tipte $1$, $W_{\mathbb{C}} \cong V \oplus V$ olan kuaterniyonik tipte $2$'dir. $F \subseteq \mathbb{R}$ için $m_F(\chi) \ge m_{\mathbb{R}}(\chi)$ olur.

$Q_8$'in $\psi$'sini ve $F = \mathbb{Q}$'yu alın. $\nu(\psi) = -1$ olduğundan $m_{\mathbb{Q}}(\psi) \ge 2$'dir. $a, b, c, d \in \mathbb{Q}$ olan $a + bi + cj + dk$ rasyonel kuaterniyonları, $Q_8$ soldan çarpmayla etki etmek üzere, $Q_8$'in $\mathbb{Q}$ üzerinde boyutu $4$ olan bir temsilini oluşturur. $-1$ ile soldan çarpmanın izi $-4$, $\pm i$, $\pm j$, $\pm k$ ile soldan çarpmanın izi $0$'dır. Demek ki karakteri $2\psi$'dir ve $m_{\mathbb{Q}}(\psi) = 2$ olur. $\mathbb{Q}(i)$ üzerinde @sec:fsi-opening kısmındaki $\sigma$ matrisleri $m_{\mathbb{Q}(i)}(\psi) = 1$ verir.

## Sonlu cisimler

$k$, karakteristiği $|G|$'yi bölmeyen sonlu bir cisim olsun. @thm:msk-maschke ve A6, @thm:artw-artin-wedderburn gereğince, sonlu $D_i$ bölme halkalarıyla $k[G] \cong \prod_i M_{n_i}(D_i)$ olur. Wedderburn'ün küçük teoremi (A6, @thm:csa-little-wedderburn) gereğince her $D_i$ bir cisimdir. Demek ki $\mathbb{H}$'ye benzer hiçbir şey ortaya çıkmaz ve bu anlamda sonlu bir cisim üzerinde her Schur indeksi $1$'dir. Örneğin, kitabın ön sayfalarındaki gibi, $\mathrm{SL}_2(\mathbb{F}_3)$ içindeki $Q_8$'i alın. $1$, $i$, $j$, $k$ matrisleri $M_2(\mathbb{F}_3)$'ü gerer ve $\mathbb{F}_3[Q_8] \cong \mathbb{F}_3^4 \times M_2(\mathbb{F}_3)$ olur.

::: check chk:fsi-real-algebra
1. $\mathbb{R}[C_4]$'ü cisimlerin bir çarpımı olarak yazın.
2. @thm:fsi-real-wedderburn teoreminde boyutların toplamının $|G|$ olduğunu kontrol edin.
3. $Q_8$'in her indirgenemez $\chi$ karakteri için $m_{\mathbb{R}}(\chi)$'yi bulun.
:::
