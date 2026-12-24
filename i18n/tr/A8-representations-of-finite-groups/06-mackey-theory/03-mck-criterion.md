---
title: "Mackey indirgenemezlik ölçütü"
source: content/A8-representations-of-finite-groups/06-mackey-theory/03-mck-criterion.md
source_hash: "e7f6eae6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İndüklenmiş bir karakter, normu $1$ olduğunda indirgenemezdir. $K = H$ ile @cor:mck-intertwining normu, $HsH$ çift yan kümeleri üzerinden terimlerin toplamı olarak yazar ve her terim en az $0$ olan bir tam sayıdır. Demek ki norm ancak ve ancak terimlerden biri $1$, ötekiler $0$ ise $1$'dir.

## Ölçüt

$s \in G$ için $H_s = H \cap sHs^{-1}$ koyun. Bir grup üzerindeki iki sınıf fonksiyonunun iç çarpımı $0$ ise bunlara ayrık denir. Karakterler için bu, ortak indirgenemez bileşenlerinin olmaması demektir.

::: theorem thm:mck-criterion (Mackey indirgenemezlik ölçütü) {lean="none: the proof needs the decomposition of a restricted induced representation over the double cosets, which Mathlib does not have, and is left to a later pass"}
$\psi$, $H$'nin bir karakteri olsun. O zaman $\operatorname{Ind}_H^G\psi$ ancak ve ancak aşağıdakilerin ikisi de geçerli ise indirgenemezdir:

1. $\psi$ indirgenemezdir;
2. $s \notin H$ olan her $s \in G$ için $\operatorname{Res}_{H_s}{}^s\psi$ ve $\operatorname{Res}_{H_s}\psi$ karakterleri ayrıktır.
:::

Buna **Mackey indirgenemezlik ölçütü** (Mackey's irreducibility criterion) deriz.

::: proof
$s \notin H$ olsun. O zaman $HsH \ne H$ olur, dolayısıyla $H \backslash G/H$'nin $1 \in S$ ve $s \in S$ olan bir $S$ temsilciler kümesini seçebiliriz. $K = H$ ve $\varphi = \psi$ ile @cor:mck-intertwining gereğince
$$ \langle \operatorname{Ind}\psi, \operatorname{Ind}\psi \rangle_G = \langle \psi, \psi \rangle_H + \sum_{t \in S,\ t \ne 1}\langle \operatorname{Res}_{H_t}{}^t\psi, \operatorname{Res}_{H_t}\psi \rangle_{H_t}. $$
Her terim iki karakterin iç çarpımıdır, dolayısıyla @cor:chor-multiplicity gereğince en az $0$ olan bir tam sayıdır. $\psi \ne 0$ olduğundan birinci terim en az $1$'dir.

$\operatorname{Ind}\psi$'nin indirgenemez olduğunu varsayalım. O zaman toplam $1$'dir (@thm:chor-irreducibility), dolayısıyla $\langle \psi, \psi \rangle = 1$ olur ve $t = s$ terimi dâhil öteki her terim $0$'dır. Bu, madde 1'i ve madde 2'yi verir.

Tersine, madde 1 ve madde 2'nin geçerli olduğunu varsayalım. $1 \in S$ olan bir $S$ kümesini sabitleyin. $t \ne 1$ olan her $t \in S$, $H$'nin dışındadır, dolayısıyla madde 2 gereğince terimi $0$'dır. Madde 1 gereğince birinci terim $1$'dir. Demek ki norm $1$'dir ve $\operatorname{Ind}\psi$ indirgenemezdir.
:::

Uygulamada 2. koşulu, $H$'den başka her çift yan kümeden bir $s$ için kontrol ederiz. İspat bunun yeterli olduğunu gösterir.

İlk örnekte $H$ normal değildir. $S_3$'te $H = \{1, (1\ 2)\}$ olsun ve $\varepsilon$ onun işareti olsun. $s = (1\ 3)$ için $sHs^{-1} = \{1, (2\ 3)\}$, dolayısıyla $H_s = 1$ olur. Aşikâr grup üzerinde her iki kısıtlama da aşikâr karakterdir ve bunlar ayrık değildir. Demek ki, Bölüm 5'in bulduğu gibi, $\operatorname{Ind}\varepsilon$ indirgenebilirdir: $\operatorname{Ind}\varepsilon = \operatorname{sgn} + \chi$. Bir $s \notin H$ için $H_s = 1$ ise her $\psi$ için aynısı olur: indüklenmiş karakter indirgenebilirdir.

## Normal alt gruplar

$H$ normal olduğunda bütün $s$ için $H_s = H$'dir ve ölçüt, $H$'nin karakterleri olan ${}^s\psi$ eşlenikleri üzerinde bir teste dönüşür (Kısım 6.2).

::: proposition prop:mck-normal-criterion (Normal bir alt grup için ölçüt) {lean="none: the proof needs the decomposition of a restricted induced representation over the double cosets, which Mathlib does not have, and is left to a later pass"}
$H$, $G$'nin bir normal alt grubu ve $\psi$, $H$'nin bir karakteri olsun. O zaman $\operatorname{Ind}_H^G\psi$ ancak ve ancak $\psi$ indirgenemez ve $s \notin H$ olan her $s \in G$ için ${}^s\psi \ne \psi$ ise indirgenemezdir.
:::

::: proof
$H$ normal olduğundan $sHs^{-1} = H$ ve $H_s = H$'dir. $\psi$ indirgenemez ise ${}^s\psi$ de indirgenemezdir ve iki indirgenemez karakter ancak ve ancak birbirinden farklı ise ayrıktır (@thm:chor-orthogonality). Demek ki @thm:mck-criterion teoreminin 2. koşulu, $s \notin H$ için ${}^s\psi \ne \psi$ olduğunu söyler.
:::

${}^s\psi = \psi$ olan $s$'lerin kümesi $H$'yi içeren bir alt gruptur; bu, Kısım 6.4'ün eylemsizlik grubudur. Önerme, indirgenemez bir $\psi$ için $\operatorname{Ind}\psi$'nin ancak ve ancak bu alt grup $H$ ise indirgenemez olduğunu söyler. Bu, @exr:indr-normal-restriction alıştırmasının iddiasıdır.

## Üç örnek

Dihedral gruplar. $D_n = \langle r, s \rangle$, $n$-gen üzerinde etki etsin; $C_n = \langle r \rangle$'nin doğrusal karakterleri, $\zeta = e^{2\pi i/n}$ olmak üzere $\lambda_k(r^j) = \zeta^{jk}$'dir. $s^{-1}rs = r^{-1}$ olduğundan
$$ {}^s\lambda_k(r^j) = \lambda_k(r^{-j}) = \lambda_{-k}(r^j), $$
dolayısıyla ${}^s\lambda_k = \lambda_{-k}$ olur. Bu, $\lambda_k$'den ancak ve ancak $2k \not\equiv 0 \pmod n$ ise farklıdır. Demek ki, Bölüm 5'in normunu hesaplayarak bulduğu gibi, $\operatorname{Ind}\lambda_k$ bu $k$'ler için indirgenemezdir. $n = 5$ için yansıma $\lambda_1$ ile $\lambda_4$'ü ve $\lambda_2$ ile $\lambda_3$'ü birbirine gönderir ve yalnızca $\lambda_0$'ı sabit bırakır (@fig:mck-criterion).

::: figure fig:mck-criterion {fig=a8-mck-criterion width=0.8}
$C_5$'in beş doğrusal $\lambda_k$ karakteri, birim çember üzerinde $\lambda_k(r) = \zeta^k$ değerleri olarak çizilmiş. $D_5$'in bir $s$ yansıması $\lambda_k$'yi, gerçek eksene göre ayna görüntüsü olan $\lambda_{-k}$'ye gönderir. $\{\lambda_1, \lambda_4\}$ ve $\{\lambda_2, \lambda_3\}$ çiftleri, derecesi $2$ olan iki indirgenemez karakteri verir; sabit nokta olan $\lambda_0$ ise böyle bir karakter vermez.
:::

Kuaterniyon grubu. $Q_8 = \{\pm 1, \pm i, \pm j, \pm k\}$ ve $H = \langle i \rangle$, mertebesi $4$ olan normal alt grup olsun. $\lambda$, $H$'nin $\lambda(i) = i$ olan sadık karakteri olsun. $j^{-1}ij = -i$ olduğundan
$$ {}^j\lambda(i) = \lambda(-i) = -i \ne \lambda(i). $$
Demek ki $\operatorname{Ind}_H^{Q_8}\lambda$ indirgenemezdir ve derecesi $2$'dir. Bu, $Q_8$'in @prop:ctab-d4-q8 önermesindeki, derecesi $2$ olan karakteridir.

Mertebesi $20$ olan grup. $\mathbb{Z}/5$'in $x \mapsto ax + b$ dönüşümlerinden oluşan $F_{20}$'de $T$ ötelemeler olsun; $\zeta = e^{2\pi i/5}$ olmak üzere $\theta(x \mapsto x + b) = \zeta^b$ olsun. $s$, $x \mapsto 2x$ olsun. O zaman $s^{-1}(x \mapsto x + 1)s$, $x \mapsto x + 3$'tür, çünkü $3 \cdot 2 = 6 \equiv 1$ olur. Demek ki ${}^s\theta(x \mapsto x + 1) = \zeta^3 \ne \zeta$'dır. $a \ne 1$ olan bir $x \mapsto ax + b$ dönüşümü $\theta$'yı, $x \mapsto x + 1$'deki değeri $\zeta^{a^{-1}}$ olan karaktere gönderir; bu, $\theta$'dan farklıdır. Demek ki $\operatorname{Ind}_T^{F_{20}}\theta$ indirgenemezdir ve derecesi $4$'tür; bu, Bölüm 5'teki tablonun son satırıdır.

::: check chk:mck-criterion
1. $H$, $G$'nin indeksi $2$ olan bir alt grubu olsun. $\operatorname{Ind}_H^G\psi$'nin ancak ve ancak $\psi$ indirgenemez ve bir $s \notin H$ için ${}^s\psi \ne \psi$ ise indirgenemez olduğunu gösterin.
2. $D_6$'da $\operatorname{Ind}_{C_6}^{D_6}\lambda_k$ hangi $k$'ler için indirgenemezdir?
3. $H \ne G$ ve $\psi = 1$ olsun. $\operatorname{Ind}_H^G 1$'in hiçbir zaman indirgenemez olmadığını gösterin.
:::
