---
title: Simetri daha fazlasını görür
source: content/F14-monoidal-categories/09-representation-categories/05-rphf-indicators.md
source_hash: "92775a47"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$D_4$ ve $Q_8$ gruplarının karakter tabloları aynıdır (@prop:ctab-d4-q8). @eq:rphf-fusion gereğince füzyon kuralları da aynıdır: $(\mathbb{Z}/2)^2$'ye izomorf bir grup oluşturan dört doğru ve, her $L$ doğrusu için $L V = V$ ve $V^2$ dört doğrunun toplamı olmak üzere, bir $V$ düzlemi. Demek ki iki temsil halkası izomorftur. Ama @ex:rphf-invariant-line gereğince takas, değişmez tensörü $D_4$ için sabit bırakır, $Q_8$ için ise onun işaretini değiştirir. Şimdi bu işareti karakterden hesaplar ve simetrik monoidal kategorilerin bir denkliğinin onu değiştiremeyeceğini gösteririz.

## Takasın değişmezler üzerindeki işareti

$\sigma \colon V \otimes V \to V \otimes V$ takas olsun. $u \colon \mathbb{C} \to V \otimes V$, $\operatorname{Rep}_{\mathbb{C}}(G)$'nin bir morfizması ise $\sigma \circ u$ da öyledir. Demek ki $u \mapsto \sigma \circ u$, $\operatorname{Hom}_G(\mathbb{C}, V \otimes V)$ uzayının bir doğrusal dönüşümüdür ve karesi 1'dir.

::: proposition prop:rphf-indicator (Gösterge, takasın bir izidir)
$G$ sonlu bir grup, $V$ de $G$'nin, karakteri $\chi$ olan sonlu boyutlu bir karmaşık temsili olsun. $u \mapsto \sigma \circ u$'nun $\operatorname{Hom}_G(\mathbb{C}, V \otimes V)$ üzerindeki izi şudur:
$$ \dim (S^2 V)^G - \dim (\Lambda^2 V)^G = \nu(\chi) , $$ {#eq:rphf-indicator}
burada $\nu(\chi) = \frac{1}{|G|} \sum_g \chi(g^2)$, @def:fsi-indicator içindeki [[frobenius-schur-indicator|Frobenius-Schur göstergesidir]]. Şimdi $V$ indirgenemez olsun. $V \cong V^*$ ise uzay bir doğrudur ve $\nu(\chi) = 1$ ya da $-1$ olmak üzere $\sigma \circ u = \nu(\chi) u$ olur. $V \not\cong V^*$ ise uzay 0'dır ve $\nu(\chi) = 0$ olur.
:::

::: proof
Bir $u \colon \mathbb{C} \to V \otimes V$ morfizması $u(1)$ değişmez vektörüyle verilir. $V \otimes V$ uzayı, üzerinde $\sigma = 1$ olan $S^2 V$ simetrik tensörleri ile üzerinde $\sigma = -1$ olan $\Lambda^2 V$ antisimetrik tensörlerinin direkt toplamıdır. Her ikisi de alt temsildir. Demek ki iz, iki boyutun farkıdır. @prop:chor-sym-alt gereğince $S^2 V$ ve $\Lambda^2 V$'nin $g$'deki karakterleri $\frac{1}{2} (\chi(g)^2 + \chi(g^2))$ ve $\frac{1}{2} (\chi(g)^2 - \chi(g^2))$'dir. Değişmezlerin boyutu karakterin ortalamasıdır (@prop:chor-hom-dim). Demek ki fark, $\chi(g^2)$'nin ortalamasıdır.

$V$ indirgenemez olsun. @prop:rgal-dual-tensor-hom gereğince $\operatorname{Hom}_G(\mathbb{C}, V \otimes V) \cong \operatorname{Hom}_G(V^*, V)$ olur. Schur lemması gereğince bu, $V^* \cong V$ ise bir doğrudur, değilse 0'dır. Bir doğru üzerinde karesi 1 olan dönüşüm $1$ ya da $-1$ ile çarpmadır ve bu sayı onun izidir.
:::

@fig:rphf-invariant iki durumu gösterir.

::: figure fig:rphf-invariant {fig=f14-rphf-invariant width=0.95}
$V$ düzleminin, bir dönüş olarak çizilen değişmez tensörü ve ardından gelen takas. $D_4$ için sonuç bu dönüştür, $Q_8$ için ise bu dönüşün eksi işaretlisidir. Her dönüşün formülü altında yazılıdır.
:::

$D_4$'ün düzlemi için $\chi(1) = 2$, $\chi(r^2) = -2$ ve başka yerde $\chi = 0$'dır. Kareler, mertebesi 4 olan iki eleman için $r^2$, öbür altısı için $1$'dir. Demek ki $\nu = \frac{1}{8} (6 \cdot 2 - 2 \cdot 2) = 1$ olur. $Q_8$ için kareler iki eleman için $1$, altı eleman için $-1$'dir, dolayısıyla $\nu = \frac{1}{8} (2 \cdot 2 - 6 \cdot 2) = -1$ olur. @thm:fsi-indicator teoreminin sözcükleriyle, $D_4$'ün düzlemi gerçek tipli, $Q_8$'in düzlemi kuaterniyonik tiplidir.

## Denk olmayan iki kategori

::: corollary cor:rphf-d4-q8 (Dihedral grup ve kuaterniyon grubu)
$\operatorname{Rep}_{\mathbb{C}}(D_4)$'ten $\operatorname{Rep}_{\mathbb{C}}(Q_8)$'e giden, denklik olan hiçbir örgülü monoidal funktör yoktur. Burada örgüler takaslardır ve funktörün doğrusal olmasını istemiyoruz.
:::

::: proof
$(F, \varphi, \varphi_0)$ böyle bir funktör olsun. $\operatorname{Rep}_{\mathbb{C}}(G)$'nin bir nesnesi, ancak ve ancak boyutu 1 ise $\otimes$ için tersinirdir, çünkü boyutlar çarpılır ve bir $L$ doğrusu için $L \otimes L^* \cong \mathbb{C}$ olur. İndirgenemez bir temsil, alt nesneleri yalnızca 0 ve kendisi olan, sıfırdan farklı bir nesnedir. Bir denklik bu özelliği korur; monoidal bir denklik ayrıca tersinir nesneleri korur ve yansıtır. $V$ düzlemi, izomorfizma farkıyla, $\operatorname{Rep}_{\mathbb{C}}(D_4)$'ün tersinir olmayan tek indirgenemez nesnesidir ve aynısı $Q_8$'in $W$ düzlemi için de geçerlidir. Demek ki $F(V) \cong W$ olur.

$u \colon \mathbb{C} \to V \otimes V$, $D_4$'ün değişmez tensörü olsun. 0 değildir ve $\sigma \circ u = u$'dur. Şöyle tanımlayalım:
$$ w = \varphi_{V, V}^{-1} \circ F(u) \circ \varphi_0 \colon \mathbb{C} \to F(V) \otimes F(V) . $$
$F$ sadık olduğundan ve sıfır morfizmaları sıfır morfizmalara götürdüğünden $w \ne 0$'dır. @eq:brcr-braided-functor gereğince $\sigma \circ \varphi_{V, V}^{-1} = \varphi_{V, V}^{-1} \circ F(\sigma)$ olur. Dolayısıyla $\sigma \circ w = \varphi_{V, V}^{-1} \circ F(\sigma \circ u) \circ \varphi_0 = w$ olur. Takas doğaldır, dolayısıyla bir $F(V) \cong W$ izomorfizması $w$'yi, $\sigma \circ w' = w'$ olan, sıfırdan farklı bir $w' \colon \mathbb{C} \to W \otimes W$ morfizmasına çevirir. Ama @prop:rphf-indicator gereğince böyle her morfizma $\sigma \circ w' = -w'$ eşitliğini sağlar. Bu bir çelişkidir.
:::

İspat yalnızca takası kullanır. Onu unutur ve monoidal denklik olan doğrusal funktörlere bakarsak ne olur? İki sonucu ispatsız ifade ediyoruz. $\mathbb{C}$ üzerindeki temsil kategorileri arasında doğrusal bir monoidal denklik varsa iki sonlu gruba *izokategorik* denir. $D_4$ ve $Q_8$ grupları izokategorik değildir. Demek ki iki kategori takaslar olmadan bile farklıdır. Bu, Tambara ve Yamagami'nin sınıflandırmasından [@tambarayamagami1998] çıkar; Etingof ve Gelaki bunu başka bir yolla ispatlar [@etingofgelaki2001]. Ama genel olarak monoidal kategori grubu belirlemez: Etingof ve Gelaki, izomorf olmayan izokategorik grup çiftleri kurar. Simetriyle birlikte grup geri elde edilebilir. Bu, Bölüm 10 ve 11'in konusudur.

::: check chk:rphf-indicators
1. Sonlu bir grubun boyutu 1 olan bir karakteri için $\nu$ nedir?
2. $S_3$'ün hangi elemanlarının karesi 1'dir? $V$ düzlemi için $\nu$'yü hesaplayın.
3. @cor:rphf-d4-q8 ispatı, $F$'nin örgülü olmasını nerede kullanır?
:::
