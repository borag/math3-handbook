---
title: "Mackey formülü"
source: content/A8-representations-of-finite-groups/06-mackey-theory/02-mck-formula.md
source_hash: "13d5978e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Frobenius karşılıklılığı, indüklenmiş bir karakterin normunu $\langle \psi, \operatorname{Res}\operatorname{Ind}\psi \rangle_H$'ye dönüştürür. Demek ki indüklenmiş bir karakterin bir alt gruba kısıtlamasına ihtiyacımız vardır. Bu kısım herhangi iki $H$ ve $K$ alt grubu için $\operatorname{Res}_K \operatorname{Ind}_H \psi$'yi, her $KsH$ çift yan kümesi için bir terimle hesaplar.

## Eşlenik temsiller

Bir $s \in G$ elemanı $H$'yi $sHs^{-1}$ alt grubuna taşır ve $H$'nin temsillerini de onunla birlikte taşır.

::: definition def:mck-conjugate (Eşlenik temsil)
$\sigma: H \to \mathrm{GL}(W)$ bir temsil ve $s \in G$ olsun. ${}^s\sigma$ **eşlenik temsil**i (conjugate representation), $sHs^{-1}$'in aynı $W$ uzayı üzerinde şöyle verilen temsilidir:
$$ {}^s\sigma(x) = \sigma(s^{-1}xs) \qquad (x \in sHs^{-1}). $$
Bu etkiyle birlikte $W$ için ${}^sW$ yazarız. $H$ üzerindeki bir $\psi$ sınıf fonksiyonu için ${}^s\psi$ eşleniği, $sHs^{-1}$ üzerindeki $x \mapsto \psi(s^{-1}xs)$ sınıf fonksiyonudur.
:::

::: lean def:mck-conjugate
:::

$x \mapsto s^{-1}xs$ dönüşümü $sHs^{-1}$'den $H$ üzerine bir izomorfizmadır ve ${}^s\sigma$, $\sigma$'nın onunla bileşkesidir. Demek ki ${}^sW$ ancak ve ancak $W$ indirgenemez ise indirgenemezdir ve ${}^s\psi$, ${}^sW$'nin karakteridir. ${}^{st}\psi = {}^s({}^t\psi)$ kuralı geçerlidir, çünkü $(st)^{-1}x(st) = t^{-1}(s^{-1}xs)t$ olur. $h \in H$ için, $\psi$ bir sınıf fonksiyonu olduğundan ${}^h\psi = \psi$'dir. $H$ normal olduğunda $sHs^{-1} = H$'dir; dolayısıyla ${}^s\psi$ yine $H$ üzerinde bir sınıf fonksiyonudur ve $G$, $H$'nin karakterleri üzerinde etki eder.

## Formül

$S$, $K \backslash G / H$ çift yan kümelerinin bir temsilciler kümesi olsun. $s \in S$ için
$$ K_s = K \cap sHs^{-1}, $$
koyalım; bu, $K$'nin bir alt grubudur. ${}^s\psi$ eşleniği $sHs^{-1}$ üzerinde tanımlıdır, dolayısıyla $K_s$'ye kısıtlanır. @fig:mck-formula ilgili grupları gösterir.

::: figure fig:mck-formula {fig=a8-mck-formula width=0.85}
Mackey formülündeki alt gruplar. $K_s = K \cap sHs^{-1}$ grubu, $K$'nin ve $H$'nin $sHs^{-1}$ eşleniğinin içindedir. Formülün yolu $H$'den $sHs^{-1}$'e $s$ ile eşlemeyle gider, sonra kısıtlamayla $K_s$'ye iner ve indüksiyonla $K$'ye çıkar.
:::

::: theorem thm:mck-formula (Mackey formülü) {lean="none: the proof needs the decomposition of a restricted induced representation over the double cosets, which Mathlib does not have, and is left to a later pass"}
$W$, $H$'nin karakteri $\psi$ olan bir temsili olsun. O zaman
$$ \operatorname{Res}^G_K\operatorname{Ind}_H^G W \cong \bigoplus_{s \in S}\operatorname{Ind}_{K_s}^K\operatorname{Res}^{sHs^{-1}}_{K_s}{}^sW. $$
$H$ üzerindeki her $\psi$ sınıf fonksiyonu için
$$ \operatorname{Res}^G_K\operatorname{Ind}_H^G\psi = \sum_{s \in S}\operatorname{Ind}_{K_s}^K\operatorname{Res}_{K_s}{}^s\psi. $$
:::

Sol taraf $S$'nin seçimine bağlı olmadığından sağ taraf da bağlı değildir. Buna **Mackey formülü** (Mackey formula) deriz. Onu iki kez ispatlarız: bir kez sınıf fonksiyonları için, Frobenius'un formülüyle, bir kez de modüller için.

::: proof
Önce indüklenmiş sınıf fonksiyonunu yan kümeler üzerinden bir toplam olarak yazalım. $\psi$, $H$ üzerinde bir sınıf fonksiyonu olduğundan, @def:indr-induced-character tanımında $x$ ve $h \in H$ olmak üzere $xh$ için olan terimler eşittir. Demek ki
$$ \operatorname{Ind}_H^G\psi(g) = \sum_{xH \in G/H,\ gxH = xH}\psi(x^{-1}gx), \qquad (\ast) $$
çünkü $gxH = xH$ ancak ve ancak $x^{-1}gx \in H$ ise geçerlidir.

$k \in K$ olsun. $G/H$'deki $xH$ yan kümeleri $KsH$ çift yan kümelerine dağılır, dolayısıyla $(\ast)$ toplamı her $s \in S$ için bir parçaya ayrılır. $KsH$'nin içindeki yan kümeler, $k' \in K$ olmak üzere $k'sH$ yan kümeleridir. Bunlardan ikisi için $k'sH = k''sH$ eşitliği ancak ve ancak $k''^{-1}k' \in sHs^{-1}$ ise, yani $k''^{-1}k' \in K_s$ ise geçerlidir. Demek ki $k'K_s \mapsto k'sH$, $K/K_s$'den $KsH$'nin içindeki yan kümeler üzerine birebir örten bir dönüşümdür.

$x = k's$ için, $g = k$ ile $gxH = xH$ koşulu $s^{-1}k'^{-1}kk's \in H$ olduğunu söyler. $k'^{-1}kk' \in K$ olduğundan bu, $k'^{-1}kk' \in K_s$ demektir. O zaman terim $\psi(s^{-1}(k'^{-1}kk')s) = {}^s\psi(k'^{-1}kk')$'dir. Demek ki $(\ast)$'ın $s$'ye ait parçası şudur:
$$ \sum_{k'K_s \in K/K_s,\ k'^{-1}kk' \in K_s}{}^s\psi(k'^{-1}kk'), $$
$K_s \le K$ için $(\ast)$ gereğince bu, $\operatorname{Ind}_{K_s}^K\operatorname{Res}_{K_s}{}^s\psi(k)$'dir. $s \in S$ üzerinden toplamak sınıf fonksiyonları için formülü verir.
:::

::: proof
Şimdi modüller. A6, @def:hadj-induced-module gereğince $V = \operatorname{Ind}_H^G W = \bigoplus_{xH \in G/H} x \otimes W$ ve $g(x \otimes w) = gx \otimes w$'dir. $s \in S$ için $V_s$, $xH \subseteq KsH$ olan $x \otimes W$ uzaylarının toplamı olsun. O zaman $V = \bigoplus_{s \in S}V_s$ olur. Bir $k \in K$ elemanı $x \otimes W$'yi $kx \otimes W$ üzerine götürür ve $kxH \subseteq KsH$'dir. Demek ki her $V_s$ bir $K$-alt modülüdür ve $\operatorname{Res}_K V = \bigoplus_s V_s$ olur.

$s$'yi sabitleyin ve $W_s = s \otimes W \subseteq V_s$ olsun. $k \in K_s$ için, $h \in H$ olmak üzere $k = shs^{-1}$ yazın. O zaman
$$ k(s \otimes w) = sh \otimes w = s \otimes hw = s \otimes \sigma(s^{-1}ks)w. $$
Demek ki $W_s$ bir $K_s$-alt modülüdür ve $w \mapsto s \otimes w$, $\operatorname{Res}_{K_s}{}^sW$'den $W_s$ üzerine bir izomorfizmadır.
$$ \Phi: \mathbb{C}[K] \otimes_{\mathbb{C}[K_s]} W_s \to V_s, \qquad k \otimes u \mapsto ku, $$
dönüşümü iyi tanımlı ve $K$-doğrusaldır, çünkü $k_0 \in K_s$ için $kk_0 \otimes u$ ile $k \otimes k_0u$'nun görüntüsü aynıdır. Görüntüsü her $k' \in K$ için $k's \otimes W$'yi içerir, dolayısıyla $\Phi$ örtendir. Yukarıdaki yan küme sayımı gereğince iki tarafın da boyutu $[K : K_s]\dim W$'dir. Demek ki $\Phi$ bir izomorfizmadır ve $V_s \cong \operatorname{Ind}_{K_s}^K\operatorname{Res}_{K_s}{}^sW$ olur.
:::

Birinci ispat modül gerektirmez. İkinci ispat daha fazlasını gösterir: toplam terimlerini $\operatorname{Ind}W$'nin içinde, her çift yan küme için bir $V_s$ bloğu olarak bulur.

## Örgüleme sayıları

Karşılıklılık, formülü iç çarpımlar için bir formüle dönüştürür.

::: corollary cor:mck-intertwining (Örgüleme sayıları) {lean="none: the proof needs the decomposition of a restricted induced representation over the double cosets, which Mathlib does not have, and is left to a later pass"}
$\psi$, $H$ üzerinde, $\varphi$ ise $K$ üzerinde bir sınıf fonksiyonu olsun. O zaman
$$ \langle \operatorname{Ind}_H^G\psi, \operatorname{Ind}_K^G\varphi \rangle_G = \sum_{s \in S}\langle \operatorname{Res}_{K_s}{}^s\psi, \operatorname{Res}_{K_s}\varphi \rangle_{K_s}. $$
:::

::: proof
$K$ için @thm:indr-frobenius-reciprocity gereğince sol taraf $\langle \operatorname{Res}_K\operatorname{Ind}_H\psi, \varphi \rangle_K$'dir. Bunu @thm:mck-formula ile açın ve her terime $K_s \le K$ için karşılıklılığı uygulayın.
:::

$\psi = 1$ ve $\varphi = 1$ için her terim $1$'dir. Demek ki $\langle \operatorname{Ind}_H^G 1, \operatorname{Ind}_K^G 1 \rangle = |K \backslash G/H|$, yani çift yan kümelerin sayısıdır. $H = K$ için bu, $G$'nin $G/H$ üzerindeki, Bölüm 5'te tanımlanan rankıdır.

## Yine Young alt grubu

$G = S_4$ ve $H = K = Y = \langle (1\ 2), (3\ 4) \rangle$'yi, Kısım 6.1'in $1$, $(2\ 3)$ ve $(1\ 3)(2\ 4)$ temsilcileriyle alın. $(1\ 3)(2\ 4)$ elemanı $Y$'nin normalleyenindedir, dolayısıyla $s = 1$ ve $s = (1\ 3)(2\ 4)$ için $K_s = Y$ olur. $s = (2\ 3)$ için $K_s = 1$'dir. $\psi = 1$ ile formül, derecesi $1 + 4 + 1 = 6$ olan şu karakteri verir:
$$ \operatorname{Res}_Y\operatorname{Ind}_Y^{S_4}1 = 1 + \operatorname{Ind}_1^Y 1 + 1 = 1 + \chi_{\mathrm{reg}} + 1, $$
$1$, $(1\ 2)$, $(3\ 4)$ ve $(1\ 2)(3\ 4)$'teki değerleri $6, 2, 2, 2$'dir.

$Y$'nin sol yan kümeleri $6$ tane $\{i, j\}$ çiftidir, dolayısıyla $\pi = \operatorname{Ind}_Y^{S_4}1$ çiftler üzerindeki permütasyon karakteridir. $1$, $(1\ 2)$, $(1\ 2)(3\ 4)$, $(1\ 2\ 3)$ ve $(1\ 2\ 3\ 4)$ elemanlarının sınıfları üzerinde $\pi = 6, 2, 2, 0, 0$'dır. $Y$'ye kısıtlaması formülle uyuşur. @cor:mck-intertwining gereğince $\langle \pi, \pi \rangle = 3$'tür; gerçekten de Bölüm 5'in gösterimiyle $\pi = 1 + \chi_2 + \chi_3$ olur. `examples/A8/mackey` paketinin testi, formülü $S_4$'te her iki Young alt grubu $S_2 \times S_2$ ve $S_3 \times S_1$ için, aşikâr karakterler ve işaret karakterleriyle kontrol eder.

::: check chk:mck-formula
1. $H = 1$ olsun. Mackey formülü $\operatorname{Res}_K\chi_{\mathrm{reg}}$ hakkında ne söyler?
2. $K = H$, $G$'de normal olsun. $\operatorname{Res}_H\operatorname{Ind}_H\psi = \sum_{s \in G/H}{}^s\psi$ olduğunu gösterin.
3. $S_3$, $4$ noktasını sabit bırakmak üzere $\langle \operatorname{Ind}_Y^{S_4}1, \operatorname{Ind}_{S_3}^{S_4}1 \rangle$'i @cor:mck-intertwining ile hesaplayın.
:::
