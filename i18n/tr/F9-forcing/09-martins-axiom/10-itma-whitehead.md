---
title: Whitehead grupları
source: content/F9-forcing/09-martins-axiom/10-itma-whitehead.md
source_hash: "b68b8d59"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Cebirin, ZFC'nin yanıtlayamadığı bir sorusu {#sec:itma-whitehead-link link=A10}

Bu kısım, bölümü A10'un homolojik cebirine bağlar ve kitabın geri kalanı bu kısma dayanmaz. Buradaki bütün gruplar değişmelidir ve $+$ ile yazılır. Bir tabanı olan gruba *serbest* denir: her eleman, sonlu sayıda taban elemanının tam sayı katlarının toplamı olarak tek bir biçimde yazılır.

$f: B \to A$, $A$ üzerine örten bir homomorfizma olsun. $f$'nin bir *parçalanışı*, bütün $a \in A$ için $f(g(a)) = a$ olan bir $g: A \to B$ homomorfizmasıdır. $A$ serbest ise böyle her $f$'nin bir parçalanışı vardır: her taban elemanı için bir değer seçin. Çekirdeği $\mathbb{Z}$'ye izomorf olan, $A$ üzerine örten her homomorfizmanın bir parçalanışı varsa $A$ grubuna **Whitehead grubu** (Whitehead group) denir. Demek ki serbest gruplar Whitehead gruplarıdır. Whitehead, bütün Whitehead gruplarının serbest olup olmadığını sordu. Sayılabilir gruplar için yanıt evettir. $\aleph_1$ büyüklüğü için Shelah, bu cildin iki aksiyomunun soruyu farklı yönlerde karara bağladığını gösterdi.

::: theorem thm:itma-shelah-whitehead (Shelah)
1. $\mathbf{V} = \mathbf{L}$ ise $\aleph_1$ büyüklüğündeki her Whitehead grubu serbesttir.
2. $\mathrm{MA}(\aleph_1)$ doğruysa $\aleph_1$ büyüklüğünde olan ve serbest olmayan bir Whitehead grubu vardır.
:::

Bunu ispatsız ifade ediyoruz; bkz. [@shelah1974]. Ama madde 1'in ◊ ile buluştuğu adımı ispatlıyoruz. Bu adım, verilen bir parçalanışı yok eder.

::: lemma lem:itma-whitehead-step (Bir adım)
$A_0 \subseteq A_1$, $A_1 / A_0$ bir Whitehead grubu olmayacak şekilde gruplar olsun. $f_0: B_0 \to A_0$, çekirdeği $Z \cong \mathbb{Z}$ olan, $A_0$ üzerine örten bir homomorfizma ve $g_0$, $f_0$'ın bir parçalanışı olsun. O zaman öyle bir $B_1 \supseteq B_0$ grubu ve $B_1$'den $A_1$ üzerine örten, $f_0$'ı genişleten ve aynı $Z$ çekirdeğine sahip öyle bir $f_1$ homomorfizması vardır ki $f_1$'in hiçbir parçalanışı $g_0$'ı genişletmez.
:::

::: proof
$C = A_1 / A_0$ olsun. $C$ üzerine örten, parçalanışı olmayan ve çekirdeği $\mathbb{Z}$'ye izomorf olan bir $h: E \to C$ homomorfizması vardır. Çekirdeğin $Z$ olduğunu varsayabiliriz. Şöyle tanımlayalım:
$$ B_1 = \{(e, a) \in E \times A_1 : h(e) = a + A_0\}, \qquad f_1(e, a) = a . $$
$h$ örten olduğundan $f_1$, $A_1$ üzerine örtendir. Çekirdeği, $z \in Z$ olmak üzere $(z, 0)$ ikililerinden oluşur.

$B_0$'ın her elemanı, $z \in Z$ ve $a \in A_0$ olmak üzere tek bir $z + g_0(a)$ biçimine sahiptir. $z + g_0(a) \mapsto (z, a)$ dönüşümü, $B_0$'dan $B_1$'in içine birebir bir homomorfizmadır, çünkü $h(z) = 0 = a + A_0$ olur. Bu dönüşümü, $B_0$'ı $B_1$'in bir alt grubu olarak görmek için kullanırız. O zaman $f_1$, $f_0$'ı genişletir ve $g_0(a) = (0, a)$ olur.

$f_1$'in bir $g_1$ parçalanışının $g_0$'ı genişlettiğini varsayalım. O zaman $h(u(a)) = a + A_0$ olan bir $u: A_1 \to E$ homomorfizması için $g_1(a) = (u(a), a)$ olur ve $a \in A_0$ için $u(a) = 0$ olur. Demek ki $u$, $\bar{u}(a + A_0) = u(a)$ ile bir $\bar{u}: C \to E$ homomorfizması tanımlar ve $h(\bar{u}(c)) = c$ olur. Bu, $h$'nin bir parçalanışıdır, oysa böyle bir parçalanış yoktur.
:::

◊ lemmayı şöyle kullanır. $A$, $\alpha < \omega_1$ için sayılabilir serbest $A_\alpha$ gruplarının, limitlerde birleşim alınan artan bir zincirinin birleşimi olsun ve her limit $\alpha$ için $A_{\alpha + 1} / A_\alpha$ grubunun bir Whitehead grubu olmadığını varsayalım. $f_\alpha: B_\alpha \to A_\alpha$ dönüşümlerini adım adım kurarız. Sonuçta elde edilen $f$ dönüşümünün bir parçalanışı $\aleph_1$ büyüklüğünde bir küme olurdu ve $2^{\aleph_1}$ adayın hepsini birbiri ardına yok edemeyiz. Ama ◊, her adayın $\alpha$'nın altındaki parçasını en az bir limit $\alpha$ için tahmin eder ve bu adımda lemma o adayı yok eder. Demek ki $f$'nin parçalanışı yoktur ve $A$ bir Whitehead grubu değildir. Madde 1 için ◊'nin her durağan küme için bir biçimi gerekir ve bu da $\mathbf{L}$ içinde doğrudur.
